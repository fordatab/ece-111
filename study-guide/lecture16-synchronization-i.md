# Lecture 16: Timing and Synchronization I — CDC, Synchronizers, FIFO Design

## Overview
This lecture covers Bitcoin blockchain context for the final project (nonce-search hashing), then the core synchronization topics: clock domain crossing (CDC), metastability, 2-FF/3-FF synchronizers for slow→fast CDC, data loss in fast→slow CDC, synchronous FIFO design (circular buffer, wrap-around pointer trick), and asynchronous FIFO design (Gray code pointers + 2-FF synchronizers + 15-step design process).

## Key Concepts
- **Clock Domain Crossing (CDC)** — signal crossing between FFs clocked by different clocks; can cause metastability or data loss
- **Metastability** — FF output oscillates indefinitely when setup/hold time is violated; may not resolve before next clock edge
- **2-FF synchronizer** — two chained FFs on destination clock; gives metastable output time to settle; reduces (not eliminates) failure probability
- **MTBF** — Mean Time Between Failure; metric for synchronizer quality; increases with more sync stages
- **Slow→Fast CDC problem** — metastability; fix: 2-FF or 3-FF synchronizer
- **Fast→Slow CDC problem** — data loss (slow domain misses fast pulses); fix: asynchronous FIFO
- **FIFO** — First-In First-Out queue; circular buffer with wr_ptr and rd_ptr
- **Wrap-around bit** — extra MSB bit in FIFO pointers to distinguish FULL from EMPTY when address bits match
- **Gray code** — only 1 bit changes per count step; used in async FIFO to minimize multi-bit errors crossing clock domains

---

## Important Details

### Bitcoin Hashing Project Context (Final Project)
- Input message: **20 words × 32 bits = 640 bits**; processed as **2 SHA-256 blocks**
- Of 20 words: **19 words = data/metadata**, **1 word = nonce**
- A block is accepted on the blockchain only if its hash starts with N consecutive zeros (e.g., 7 zeros)
- Miners try different nonce values repeatedly until the hash meets the zero-prefix condition
- **Project simplification**: only 16 nonce values (0–15) are tried
  - Block 1 (words 0–15): nonce not in first block → hash computed only **once** (same for all nonces)
  - Block 2 (words 16–19 + padding + length): nonce is in this block → hash computed **16 times**, incrementing nonce by 1 each iteration
- Immutability: corrupt miner must out-compute the entire rest of the network to rewrite history — practically impossible

---

### Clock Domain Crossing (CDC)

**What is a clock domain?**
- A portion of a circuit clocked by a single clock signal
- Modern SoCs have many clock domains: CPU, Memory, GPU, DSP, I/O

**CDC occurs** when a flipflop's input was set by a different clock than the one that captures it.

#### Slow → Fast Clock Domain Crossing
- Signal transitions from FA (slow clock C1) to FB (fast clock C2)
- If C1 transition is close to a C2 edge → **setup or hold violation** at FB → **metastability**
- FB output oscillates and may not resolve before the next C2 clock edge → functional errors

**Fix: 2-FF or 3-FF Synchronizer**

```
[Source FF, clk C1] --> D [FF1, clk C2] Q --> D [FF2, clk C2] Q --> destination logic
```

The extra FF stage gives the oscillation time to settle before the signal is used.

#### Fast → Slow Clock Domain Crossing
- Signal transitions faster than the slow domain can sample → **data loss**
- Example: C1 = 2×C2, signal "00101111" → slow domain sees only "0011"
- **Fix: Asynchronous FIFO** between the two clock domains

---

### Metastability

- Occurs when a FF's setup or hold time is violated
- Output Q oscillates for an indefinite time; **may or may not** converge to 0 or 1 before the next clock edge
- **Cannot be completely eliminated** — only probability can be reduced

**MTBF** = Mean Time Between Failure; estimated by simulation; increases with more synchronizer stages.

---

### 2-FF and 3-FF Synchronizer RTL

Both are structurally identical to a **shift register** clocked by the destination clock.

```systemverilog
// 2-FF synchronizer
module ff_sync_2(input logic clk, reset, d, output logic q);
  logic ff1;
  always_ff @(posedge clk, posedge reset) begin
    if (reset == 1) begin q <= 0; end
    else begin
      ff1 <= d;
      q   <= ff1;
    end
  end
endmodule

// 3-FF synchronizer (higher MTBF)
module ff_sync_3(input logic clk, reset, d, output logic q);
  logic ff1, ff2;
  always_ff @(posedge clk, posedge reset) begin
    if (reset == 1) begin q <= 0; end
    else begin
      ff1 <= d;
      ff2 <= ff1;
      q   <= ff2;
    end
  end
endmodule
```

| Synchronizer | Latency | MTBF | Use case |
|---|---|---|---|
| 2-FF | 2 destination cycles | Good | Standard CDC |
| 3-FF | 3 destination cycles | Better | High-reliability, fast destination clocks |

---

### Synchronous FIFO Design

**What is a FIFO?**
- First-In First-Out queue; buffers data between producer and consumer
- Contains internal memory; enqueue at rear, dequeue from front

**Circular Buffer Implementation**
- `wr_ptr` advances on each write; wraps around to 0 after reaching the end
- `rd_ptr` advances on each read; wraps around similarly

**The Full/Empty Ambiguity Problem**
- When all slots are consumed (FULL) OR when no data exists (EMPTY), `wr_ptr == rd_ptr` for the address bits
- These two conditions are **indistinguishable** using address bits alone

**Solution: Wrap-Around Bit**
- Pointers are `(ADDR_WIDTH+1)` bits wide: MSB = wrap-around bit, lower bits = address
- **FIFO EMPTY**: `wr_ptr[ADDR_WIDTH:0] == rd_ptr[ADDR_WIDTH:0]` (all bits equal, including wrap bit)
- **FIFO FULL**: `(wr_ptr[ADDR_WIDTH] != rd_ptr[ADDR_WIDTH]) && (wr_ptr[ADDR_WIDTH-1:0] == rd_ptr[ADDR_WIDTH-1:0])`
  - Wrap bits differ (one has wrapped, other has not), address bits are equal

**Example — 8-depth FIFO (3-bit address, 4-bit pointers):**
```
EMPTY:  wr_ptr = 4'b0000, rd_ptr = 4'b0000  (both wrap bit 0, addr 000)
FULL:   wr_ptr = 4'b1000, rd_ptr = 4'b0000  (wrap bits differ, addr 000 == 000)
```

---

### Asynchronous FIFO Design (Bonus Assignment 7)

Same structure as synchronous FIFO but **write and read ports use separate independent clocks** (`wr_clk`, `rd_clk`).

**Problem**: wr_ptr lives in write-clock domain; rd_ptr lives in read-clock domain. Comparing them directly across domains risks metastability.

**Solution**: Convert pointers to **Gray code** before crossing clock domains through 2-FF synchronizers. Gray code has only 1 bit change per count step → if the synchronized value is off by 1 count, only 1 bit is wrong → much safer than binary multi-bit glitches.

#### Async FIFO Interface

```
Inputs:  wr_clk, rd_clk, reset, wr_en, rd_en, data_in
Outputs: fifo_full, fifo_empty, fifo_almost_full, fifo_almost_empty, data_out
```

- `fifo_almost_full` — asserted the cycle BEFORE the FIFO becomes full
- `fifo_almost_empty` — asserted the cycle BEFORE the FIFO becomes empty

#### Full and Empty Flag Logic

```systemverilog
// FULL flag (computed in write clock domain using synchronized rd_ptr):
assign fifo_full = ((wr_ptr[ADDR_WIDTH] != rd_ptr_binary2[ADDR_WIDTH])
                 && (wr_ptr[ADDR_WIDTH-1:0] == rd_ptr_binary2[ADDR_WIDTH-1:0])) ? 1 : 0;
// rd_ptr_binary2 = synchronized read pointer converted back from Gray to binary

// EMPTY flag (computed in read clock domain using synchronized wr_ptr):
assign fifo_empty = (wr_ptr_binary2 == rd_ptr) ? 1 : 0;
// wr_ptr_binary2 = synchronized write pointer converted back from Gray to binary
```

#### 15-Step Async FIFO Design Process

| Step | Action |
|---|---|
| 1 | Increment `wr_ptr` (binary counter) on `wr_en = 1` |
| 2 | Convert `wr_ptr` to Gray code; send through 2-FF sync to `rd_clk` domain |
| 3 | Increment `rd_ptr` (binary counter) on `rd_en = 1` |
| 4 | Convert `rd_ptr` to Gray code; send through 2-FF sync to `wr_clk` domain |
| 5 | Generate `t_fifo_empty`: compare `wr_ptr_binary2 == rd_ptr` (in `rd_clk` domain) |
| 6 | Assert `fifo_almost_empty = t_fifo_empty` |
| 7 | Generate `t_fifo_full` using full-flag comparison formula (in `wr_clk` domain) |
| 8 | Assert `fifo_almost_full = t_fifo_full` |
| 9 | Instantiate dual-port RAM (sync write, async read); gate enables: `wr_en & !fifo_full`, `rd_en & !fifo_empty` |
| 10 | Synchronize `wr_ptr` Gray value to `rd_clk` domain via 2-FF sync → `wr_ptr_gray2` |
| 11 | Convert `wr_ptr_gray2` back to binary → `wr_ptr_binary2` |
| 12 | Synchronize `rd_ptr` Gray value to `wr_clk` domain via 2-FF sync → `rd_ptr_gray2` |
| 13 | Convert `rd_ptr_gray2` back to binary → `rd_ptr_binary2` |
| 14 | Delay `t_fifo_empty` by 1 cycle (shift register) → `fifo_empty` output |
| 15 | Delay `t_fifo_full` by 1 cycle (shift register) → `fifo_full` output |

**Why delay full/empty by 1 cycle?**
- `fifo_empty` should assert *after* the last data element has been read out
- `fifo_full` should assert *after* the last location has been written

**Memory used in async FIFO**: simple dual-port, single-clock RAM (write on `wr_clk`, asynchronous read) because read and write happen on different clocks but the RAM itself needs only one clock for writes.

---

### FIFO Depth Calculation (Numerical Problem)

**Given:**
- Burst length = 100 items
- Write frequency fA = 80 MHz (fast)
- Read frequency fB = 40 MHz (slow)
- No idle cycles in either write or read; reader starts immediately on data availability

**Solution:**
```
Time to write all 100 items:    100 / 80 MHz = 1.25 μs
Items read during 1.25 μs:      1.25 μs × 40 MHz = 50 items
Items accumulating in FIFO:     100 − 50 = 50 items
Minimum FIFO depth = 50
```

---

## Study Questions
1. What is Clock Domain Crossing (CDC)? Give an example of where it occurs in a real SoC.
2. What is metastability? When does it occur, and why can it not be completely eliminated?
3. What does a 2-FF synchronizer do, and why does it reduce (not eliminate) metastability?
4. Write the RTL for a 3-FF synchronizer. How does it differ from a 2-FF synchronizer?
5. What is MTBF, and how does adding synchronizer stages affect it?
6. Why does fast-to-slow CDC cause data loss rather than metastability? How is it fixed?
7. In a synchronous FIFO, why does the FULL condition look the same as the EMPTY condition when using only address bits?
8. How does the wrap-around bit solve the FIFO full/empty ambiguity? Write the Boolean expressions for `fifo_full` and `fifo_empty`.
9. Why is Gray code used instead of binary when crossing FIFO pointers between clock domains?
10. In the async FIFO 15-step process, what is the purpose of Steps 14 and 15 (delaying almost-full/empty)?
11. An async FIFO has write clock = 120 MHz, read clock = 40 MHz, burst length = 60. What is the minimum required FIFO depth?
12. In the Bitcoin final project, why is Block 1's hash computed only once while Block 2's hash is computed 16 times?

## Common Pitfalls / Gotchas
- **Synchronizers are for 1-bit signals, not multi-bit buses** — if multiple bits change simultaneously, they may be captured in inconsistent states even with a synchronizer. Use Gray code or handshake protocols for multi-bit CDC.
- **2-FF synchronizer adds 2-cycle latency** — data at the destination is 2 destination-clock cycles behind the source. Account for this in timing analysis.
- **FIFO full/empty logic uses wrap-around bit from ADDR_WIDTH, not ADDR_WIDTH-1** — using the wrong bit index in the comparison is a common code bug.
- **Async FIFO: gate memory enables with full/empty flags** — writing when full or reading when empty causes overflow/underflow. Always AND `wr_en` with `!fifo_full` and `rd_en` with `!fifo_empty` when connecting to the RAM.
- **Gray-to-binary conversion is required after synchronization** — the synchronized output is in Gray code; you cannot compare it directly as a binary address. Convert it back before the full/empty comparison.
- **fifo_almost_empty ≠ fifo_empty** — `fifo_almost_empty` is asserted when the last data element is being read (one cycle early); `fifo_empty` is asserted the cycle after. Do not confuse the two signals.
- **Dual-port RAM for async FIFO uses async read** — sync read would add latency and interfere with the rd_clk domain operation. The RAM write uses wr_clk; read is combinational.
- **FIFO depth calculation**: minimum depth = burst_length × (1 - fRead/fWrite). Works only when reader starts immediately and there are no idle cycles.
- **Blockchain immutability requires majority compute power** — a single attacker cannot rewrite history unless they control >50% of the network's total hash rate.
