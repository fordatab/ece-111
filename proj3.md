# Project 3 Writeup: Demand-Paged Virtual Memory

This document walks through everything the team implemented for Project 3
(demand paging, page replacement, swap, the dirty-bit optimization, and page
pinning). All of the work lives in two files in the `nachos/vm` directory:

- `nachos/vm/VMProcess.java` — extends `UserProcess`
- `nachos/vm/VMKernel.java` — extends `UserKernel`

The starter code shipped with empty stubs (`loadSections` just called
`super`, `handleException` just forwarded to `super`, and the kernel had no
data structures at all). Everything below was added by the team.

## Authorship & timeline (from `git blame`)

| Commit | Author | Contribution |
|---|---|---|
| `9de7afa` "implemented checkpoint 3" | rnalangan | Checkpoint: lazy `loadSections`, demand-paging fault handler, COFF/zero-fill page-in |
| `7d16a9a` "part 2" | Eric | Swap file, inverted page table, clock eviction, rewrote `readVirtualMemory`/`writeVirtualMemory`, global VM lock |
| `e5fafdf` "bug fix in freeing slot" | Eric | Corrected swap-slot freeing on cleanup |
| `4d9c1e8` "preliminary part 3 and 4" | nlormsby | `pinPage`/`unpinPage` + condition variable, dirty-bit eviction optimization in the clock |
| `78f7db4` "page pinning and dirty swap fixes" | nlormsby | `pagingOut[]` flags, pinning inside `readVirtualMemory`/`writeVirtualMemory`, dirty bit set on kernel writes |

Roughly: rnalangan built the **checkpoint/Part 1** demand-paging core, Eric
built **Part 2** (swap + replacement + the multi-process locking rewrite), and
nlormsby added the **Part 3 (dirty)** and **Part 4 (pinning)** optimizations.

---

## VMProcess.java

### `loadSections()` — lazy allocation *(checkpoint `9de7afa`, extended in `7d16a9a`/`78f7db4`)*

```java
protected boolean loadSections() {
    vpnSection      = new CoffSection[numPages];
    vpnSectionIndex = new int[numPages];
    vpnReadOnly     = new boolean[numPages];

    // go through each coff section and record which vpns belong to it
    for (int s = 0; s < coff.getNumSections(); s++) {
        CoffSection section = coff.getSection(s);
        for (int i = 0; i < section.getLength(); i++) {
            int vpn = section.getFirstVPN() + i;
            if (vpn >= numPages) { coff.close(); coff = null; return false; }
            vpnSection[vpn]      = section;
            vpnSectionIndex[vpn] = i;
            vpnReadOnly[vpn]     = section.isReadOnly();
        }
    }

    swapTracker = new int[numPages];   // -1 => not on swap
    Arrays.fill(swapTracker, -1);
    pagingOut = new boolean[numPages];

    pageTable = new TranslationEntry[numPages];   // all translations invalid
    for (int i = 0; i < numPages; i++)
        pageTable[i] = new TranslationEntry(i, 0, false, vpnReadOnly[i], false, false);

    return true;
}
```

This is the core of the checkpoint requirement: **allocate zero physical
pages at exec time.** Instead of loading the COFF and grabbing frames, it:

1. **Records how to fill each page later.** The three parallel arrays
   (`vpnSection`, `vpnSectionIndex`, `vpnReadOnly`) remember, for every vpn,
   which COFF section backs it and at what index — the information the fault
   handler needs to lazily load that page. vpns with no entry in `vpnSection`
   are stack/argument pages that will be zero-filled.
2. **Sets up per-process swap bookkeeping** (`swapTracker`, all `-1`) and the
   `pagingOut` flags (added later in Part 4).
3. **Creates every `TranslationEntry` invalid** (`valid = false`). This is what
   forces the CPU to raise a page fault the first time each page is touched.

### `handlePageFault` / `handlePageFaultInternal` — the fault path *(checkpoint, rewritten for Part 2/3/4)*

```java
private boolean handlePageFault(int faultAddr) {
    VMKernel.vmLock.acquire();
    boolean ok = handlePageFaultInternal(faultAddr);
    VMKernel.vmLock.release();
    return ok;
}
```

`handlePageFault` is the lock wrapper; `handlePageFaultInternal` does the work
and **assumes the caller already holds `vmLock`** (so `readVirtualMemory` can
call it without double-acquiring).

```java
private boolean handlePageFaultInternal(int faultAddr) {
    int vpn = Processor.pageFromAddress(faultAddr);
    if (vpn < 0 || vpn >= numPages) return false;          // bad addr -> kill

    if (pageTable[vpn].valid) return true;                  // someone fixed it
    while (pagingOut[vpn]) VMKernel.pinnedCondition.sleep(); // wait for page-out
    if (pageTable[vpn].valid) return true;

    int ppn = UserKernel.allocatePage();
    if (ppn == -1) ppn = VMKernel.clockEvict();             // memory full -> evict
    else           VMKernel.pinPage(ppn);

    byte[] memory = Machine.processor().getMemory();

    if (swapTracker[vpn] >= 0) {                             // (1) on swap
        VMKernel.vmLock.release();
        VMKernel.swapRead(swapTracker[vpn], ppn);
        VMKernel.vmLock.acquire();
    } else if (vpnSection[vpn] != null) {                    // (2) backed by COFF
        VMKernel.vmLock.release();
        vpnSection[vpn].loadPage(vpnSectionIndex[vpn], ppn);
        VMKernel.vmLock.acquire();
    } else {                                                 // (3) stack/args
        Arrays.fill(memory, ppn * pageSize, (ppn + 1) * pageSize, (byte) 0);
    }

    VMKernel.invertedPageTable[ppn] = new VMKernel.IPTEntry(this, vpn);
    pageTable[vpn].ppn = ppn;  pageTable[vpn].valid = true;
    pageTable[vpn].readOnly = vpnReadOnly[vpn];
    pageTable[vpn].used = true;  pageTable[vpn].dirty = false;
    VMKernel.unpinPage(ppn);
    return true;
}
```

The three-way page-in decides how to initialize the new frame:

1. **Page already in swap** (`swapTracker[vpn] >= 0`) → read it back from disk.
   This is the second half of the Part 2 round-trip: a page evicted to swap is
   restored from swap on the next fault.
2. **Page backed by the COFF file** → `loadPage` the appropriate code/data
   page. This is the Part 1 case (the very first touch of a code page).
3. **Stack or argument page** → zero-fill.

Key details:
- It **drops `vmLock` around the disk/COFF I/O** (Part 4) and re-acquires after.
  The frame is pinned the whole time so eviction can't steal it during the
  window.
- It sets `dirty = false` after page-in even when reading from swap — that's
  the Part 3 setup: a clean page that matches its swap copy never has to be
  re-written.
- It installs the **inverted page table** entry so eviction can later find the
  owner of this frame.
- Returns `false` only for an out-of-range vpn, which the caller turns into a
  process kill.

### `readVirtualMemory` / `writeVirtualMemory` — fault-aware copies *(Part 2 rewrite `7d16a9a`, pinning `78f7db4`)*

In the checkpoint these just called `ensurePagesMapped` then delegated to the
project-2 superclass methods. Part 2 replaced them with hand-written copy loops
because the superclass versions don't know about faulting, pinning, or the lock.

```java
public int readVirtualMemory(int vaddr, byte[] data, int offset, int length) {
    ...
    while (length > 0) {
        int vpn = Processor.pageFromAddress(vaddr);
        int pageOffset = Processor.offsetFromAddress(vaddr);
        if (vpn >= numPages) break;

        VMKernel.vmLock.acquire();
        if (!pageTable[vpn].valid) handlePageFaultInternal(vaddr);   // fault it in
        if (!pageTable[vpn].valid) { VMKernel.vmLock.release(); break; }

        int ppn = pageTable[vpn].ppn;
        int paddr = ppn * pageSize + pageOffset;
        int amount = Math.min(length, pageSize - pageOffset);
        amount = Math.min(amount, memory.length - paddr);

        VMKernel.pinPage(ppn);              // protect during copy
        pageTable[vpn].used = true;
        VMKernel.vmLock.release();

        System.arraycopy(memory, paddr, data, offset, amount);

        VMKernel.vmLock.acquire();
        VMKernel.unpinPage(ppn);
        VMKernel.vmLock.release();

        vaddr += amount; offset += amount; length -= amount; transferred += amount;
    }
    return transferred;
}
```

The per-page loop does four things that the project-2 version could not:
1. **Faults in invalid pages** itself by calling `handlePageFaultInternal`
   under the lock — so a kernel copy across an unmapped page works transparently.
2. **Pins the frame** before releasing the lock to do the `arraycopy`, so the
   page can't be evicted mid-copy (the exact A/B race in the spec). Unpins
   after.
3. **Sets `used = true`** so the clock treats the page as recently referenced.
4. Clamps the copy to a single page and to physical-memory bounds, accumulating
   the transferred count and stopping cleanly on a bad page (returns the partial
   count, not -1).

`writeVirtualMemory` is identical except it (a) refuses read-only pages and
(b) **sets `pageTable[vpn].dirty = true`** — the Part 3 requirement, because a
kernel-side copy bypasses the emulated CPU, so the CPU never sets the dirty bit
for these writes. Without this, a page written only via the `read` syscall
could be evicted without being saved.

### `unloadSections()` — per-process cleanup *(Part 2, with pin/pagingOut waits from Part 4)*

```java
protected void unloadSections() {
    VMKernel.vmLock.acquire();
    if (pageTable != null) {
        for (int i = 0; i < numPages; i++) {
            while (pagingOut != null && pagingOut[i]) VMKernel.pinnedCondition.sleep();
            TranslationEntry te = pageTable[i];
            if (te != null && te.valid) {
                while (VMKernel.pinned[te.ppn]) VMKernel.pinnedCondition.sleep();
                UserKernel.freePage(te.ppn);
                VMKernel.invertedPageTable[te.ppn] = null;
                te.valid = false;
            }
        }
        pageTable = null;
    }
    if (swapTracker != null) {                       // free every swap slot owned
        for (int i = 0; i < numPages; i++)
            if (swapTracker[i] != -1) VMKernel.freeSwap(swapTracker[i]);
        swapTracker = null;
    }
    pagingOut = null;
    VMKernel.vmLock.release();
    if (coff != null) { coff.close(); coff = null; }
    ...
}
```

Implements the spec's two cleanup rules: **only free physical pages actually
allocated to this process** (`te.valid` frames), and **free all swap pages it
allocated** (`swapTracker` slots). It waits out any in-flight page-out
(`pagingOut[i]`) and any pin before reclaiming a frame, so cleanup can't race
with another process's I/O. Clearing the IPT slot prevents the clock from
later dereferencing a dead process.

### `handleException` & `getTranslationEntry` *(checkpoint + Part 2)*

```java
public void handleException(int cause) {
    switch (cause) {
        case Processor.exceptionPageFault:
            int faultAddr = processor.readRegister(Processor.regBadVAddr);
            if (!handlePageFault(faultAddr)) super.handleException(cause); // kill
            break;
        default:
            super.handleException(cause); break;
    }
}

public TranslationEntry getTranslationEntry(int vpn) { return pageTable[vpn]; }
```

The new `exceptionPageFault` case reads the faulting address from `regBadVAddr`
and runs the handler; an out-of-range fault falls through to the base class,
which kills the process. `getTranslationEntry` exists so the kernel's clock
algorithm can read and invalidate a TE that belongs to *another* process —
`pageTable` is `protected` and lives in a different package.

---

## VMKernel.java

### `initialize` & global state *(Part 2 `7d16a9a`, pin arrays Part 4 `4d9c1e8`)*

```java
public void initialize(String[] args) {
    super.initialize(args);
    numPhysPages = Machine.processor().getNumPhysPages();
    invertedPageTable = new IPTEntry[numPhysPages];
    pinned = new boolean[numPhysPages];
    clockHand = 0;
    vmLock = new Lock();
    pinnedCondition = new Condition(vmLock);
    initSwap();
}
```

Sets up everything demand paging depends on: the **inverted page table** (one
slot per physical frame), the **`pinned` array**, the **clock hand**, the single
coarse **`vmLock`**, the **`pinnedCondition`** used to block when every frame is
pinned, and the swap file.

### Inverted page table *(Part 2)*

```java
public static class IPTEntry {
    public VMProcess process; public int vpn;
    public IPTEntry(VMProcess p, int v) { process = p; vpn = v; }
}
public static IPTEntry[] invertedPageTable;
```

`invertedPageTable[ppn]` answers "which `(process, vpn)` owns this frame?" — the
reverse of the per-process page table. Eviction needs this because the clock
picks a *physical* frame and must then find and invalidate the owning process's
page-table entry.

### Pinning + condition variable *(Part 4 `4d9c1e8`)*

```java
public static void pinPage(int ppn)   { pinned[ppn] = true; }
public static void unpinPage(int ppn) { pinned[ppn] = false; pinnedCondition.wake(); }
```

A pinned frame is unevictable. `unpinPage` wakes one waiter, so a process that
blocked because every frame was pinned gets retried as soon as a frame frees up.
Both must be called holding `vmLock`.

### Swap file *(Part 2 `7d16a9a`, free-list fix `e5fafdf`)*

```java
private static void initSwap() {
    swapFile = ThreadedKernel.fileSystem.open("swap", true);
    Lib.assertTrue(swapFile != null, "Could not create swap file");
    swapFreeList = new LinkedList<>();  nextSwapPage = 0;
}
public static int  allocateSwap() { return swapFreeList.isEmpty() ? nextSwapPage++ : swapFreeList.removeFirst(); }
public static void freeSwap(int spn) { swapFreeList.add(spn); }
public static void swapRead (int spn, int ppn) { /* read  page-sized block */ }
public static void swapWrite(int spn, int ppn) { /* write page-sized block */ }
```

A single **global swap file** named `swap`, with swap measured in pages. A free
list (`swapFreeList`) recycles slots freed by terminated processes, and
`nextSwapPage` grows the file when the free list is empty — the same
free-list-plus-bump-pointer scheme used for physical pages. `swapRead`/
`swapWrite` move exactly one page between disk offset `spn * pageSize` and
physical frame `ppn`, asserting the full page transferred.

### `clockEvict` — page replacement *(Part 2 core `7d16a9a`, dirty optimization + pinning `4d9c1e8`/`78f7db4`/`e5fafdf`)*

```java
public static int clockEvict() {
    while (true) {
        boolean sawUnpinned = false;
        for (int scanned = 0; scanned < numPhysPages; scanned++) {
            int ppn = clockHand;
            clockHand = (clockHand + 1) % numPhysPages;
            if (pinned[ppn]) continue;

            IPTEntry entry = invertedPageTable[ppn];
            if (entry == null) { pinPage(ppn); return ppn; }   // genuinely free
            sawUnpinned = true;

            TranslationEntry te = entry.process.getTranslationEntry(entry.vpn);
            if (te.used) { te.used = false; continue; }        // second chance

            pinPage(ppn);                                       // victim
            if (te.dirty) {                                     // Part 3: only if dirty
                int spn = entry.process.swapTracker[entry.vpn];
                if (spn == -1) { spn = allocateSwap(); entry.process.swapTracker[entry.vpn] = spn; }
                entry.process.pagingOut[entry.vpn] = true;
                te.valid = false; te.ppn = 0; te.dirty = false;
                vmLock.release();  swapWrite(spn, ppn);  vmLock.acquire();
                entry.process.pagingOut[entry.vpn] = false;
                pinnedCondition.wakeAll();
            } else {
                te.valid = false; te.ppn = 0; te.dirty = false;
            }
            invertedPageTable[ppn] = null;
            return ppn;
        }
        if (!sawUnpinned) pinnedCondition.sleep();              // all frames pinned
    }
}
```

The full clock (second-chance) algorithm, with every Part 2–4 refinement:

- **Skips pinned frames** so an in-use page is never chosen.
- **`used == true` → clear and advance** (give the page a second chance);
  **`used == false` → victim.**
- **Dirty optimization (Part 3):** only writes the victim to swap if `te.dirty`.
  A clean page already matches its swap/COFF copy, so it's just dropped. Swap
  slots are allocated lazily and **kept until the process terminates** (never
  freed here), so a clean re-eviction needs no write.
- **Invalidates the *victim's* TE** through `getTranslationEntry` — which may
  belong to a different process than the faulting one — exactly as the spec
  warns.
- **Releases `vmLock` around `swapWrite`** and uses `pagingOut[vpn]` so a
  concurrent faulter on that page waits for the page-out to finish instead of
  reading a half-written frame (Part 4).
- **All frames pinned:** if a whole sweep finds nothing evictable, it
  `sleep`s on `pinnedCondition` and retries when someone unpins — the
  end-of-spec "block until a page is unpinned" case.

---

## Spec rules and where they live

| Spec requirement | Where it's implemented |
|---|---|
| `loadSections` allocates no physical pages | `VMProcess.loadSections` — all TEs invalid |
| Pages initialized on demand at fault time | `handlePageFaultInternal` three-way page-in |
| Page fault caught and handled | `VMProcess.handleException` `exceptionPageFault` case |
| COFF page loaded on first touch / stack zero-filled | `handlePageFaultInternal` cases (2) and (3) |
| Clock (second-chance) replacement | `VMKernel.clockEvict` |
| Used bit drives replacement | `clockEvict` `te.used` check; set in fault/rVM/wVM |
| Evict dirty victim to swap, invalidate its TE | `clockEvict` `te.dirty` branch |
| Single global swap file, page-granular, recycled | `VMKernel` swap section + `swapFreeList` |
| Inverted page table tracks owners | `VMKernel.invertedPageTable` / `IPTEntry` |
| Restore evicted page from swap on re-fault | `handlePageFaultInternal` case (1) |
| Update the *victim's* page table, not the faulter's | `clockEvict` via `getTranslationEntry` |
| Coarse lock around fault handling | `vmLock` acquired in `handlePageFault` |
| Free only allocated frames + all swap slots on exit | `VMProcess.unloadSections` |
| Part 3: skip swap write for clean pages | `clockEvict` `if (te.dirty)` |
| Part 3: kernel writes set the dirty bit | `writeVirtualMemory` `dirty = true` |
| Part 4: release lock during I/O | lock dropped around `loadPage`/`swapRead`/`swapWrite` |
| Part 4: pin pages in use by rVM/wVM/I/O | `pinPage`/`unpinPage` in rVM, wVM, fault, clock |
| Part 4: block when all frames pinned | `clockEvict` `pinnedCondition.sleep()` |
