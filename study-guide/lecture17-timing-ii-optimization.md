# Lecture 17: Timing and Synchronization II & Optimization Techniques

## Overview
This lecture covers the formal timing model for synchronous circuits: gate delay, clock skew, setup/hold times, the critical path equations for max-path (setup) and min-path (hold) constraints, Fmax calculation, and the effect of clock skew on violations. The second half covers 7 key optimization strategies for digital designers: parallelism, pipelining, speculation, locality, amortization, specialization, and focus on the common case — with application examples to the final Bitcoin-hashing project.

## Key Concepts
- **Gate delay** — time from stable input to stable output; caused by capacitance; measured as propagation delay t_p
- **Clock skew (T_skew)** — variation in clock edge arrival time at different FFs; caused by wire and buffer delays
- **Setup time (T_setup)** — D must be stable this long BEFORE the active clock edge
- **Hold time (T_hold)** — D must be stable this long AFTER the active clock edge
- **Critical path** — longest combinational delay path between two FFs; determines Fmax
- **Max path constraint** — ensures data arrives at FF2 before it must be stable: `T >= T_clk→Q + T_CL_max + T_setup - T_skew`
- **Min path constraint** — ensures data does not arrive at FF2 too early: `T_clk→Q + T_CL_min >= T_skew + T_hold`
- **Fmax = 1/T** — maximum clock frequency determined by critical path
- **Hold violations cannot be fixed by slowing the clock** — only setup violations can

---

## Important Details

### Circuit Delays

**Gate delay** = time from input becoming stable to output becoming stable.
- Caused by inherent capacitance of logic gates and interconnects
- `t_p = (t_pHL + t_pLH) / 2` (average of falling and rising propagation delays)
- Measured at 50% signal crossing points

---

### Clock Skew

**Clock skew** = the difference in clock edge arrival time between two FFs driven by the same notional clock.

**Causes:**
- Clock wires have delay (longer wire → more delay)
- Different number of clock buffers along different paths
- Unequal buffer delays

**Fix:** Equalize path delays by balancing wire lengths and buffer counts in the clock distribution network (clock tree synthesis).

---

### FlipFlop Setup and Hold Times

| Parameter | Definition |
|---|---|
| **Setup time (T_setup)** | D input must be stable for at least T_setup BEFORE the active clock edge |
| **Hold time (T_hold)** | D input must remain stable for at least T_hold AFTER the active clock edge |

- Violating either → **metastability** (output oscillates, may not resolve)
- Every FF has specific T_setup and T_hold values (from datasheet / synthesis library)

---

### Clock Speed and the Timing Constraints

Between FF1 and FF2 separated by combinational logic:

```
FF1 (clk=Clk1) --[T_clk→Q]--> [combinational logic, delay T_CL] --> FF2 (clk=Clk2)
                                                                    ← T_skew →
```

#### Max-Path Timing Constraint (Setup: data must not arrive too late)
```
T >= T_clk→Q + T_CL_max + T_setup - T_skew
```
- T = clock period
- Violation: data arrives at FF2's D input too late → **setup violation**
- Fix: slow the clock (increase T), OR reduce T_CL_max (shorten critical path)

#### Min-Path Timing Constraint (Hold: data must not arrive too early)
```
T_clk→Q + T_CL_min >= T_skew + T_hold
```
- Violation: data propagates through the path so fast that FF2 sees new data before hold time expires → **hold violation**
- **Cannot be fixed by slowing the clock** — T does not appear in this inequality
- Fix: insert delay buffers in the short data path to increase T_CL_min

#### Maximum Frequency
```
Fmax = 1 / T_min
where T_min = T_clk→Q + T_CL_max + T_setup - T_skew  (solve for minimum valid T)
```

---

### Effect of Clock Skew on Timing Violations

Analyze from the two constraint inequalities:

| Clock Skew | Effect on Setup Violation | Effect on Hold Violation |
|---|---|---|
| Higher T_skew | **Decreases** chance (T_skew appears with negative sign in max-path → more slack) | **Increases** chance (T_skew appears with positive sign in min-path → less slack) |
| Lower T_skew | Increases chance of setup violation | Decreases chance of hold violation |

**Remember:** from `T >= T_clk→Q + T_CL_max + T_setup - T_skew`, larger T_skew means the right side is smaller → easier to satisfy → fewer setup violations. From `T_clk→Q + T_CL_min >= T_skew + T_hold`, larger T_skew means the right side is larger → harder to satisfy → more hold violations.

---

### In-Class Problem: Finding Valid T_skew Range

**Given:** 125 MHz circuit (T = 8 ns), T_clk→Q = 0.5 ns, T_CL_max = 6.0 ns, T_CL_min = 1.0 ns, T_setup = 0.8 ns, T_hold = 0.4 ns

**Setup constraint:**
```
T >= T_clk→Q + T_CL_max + T_setup - T_skew
8 >= 0.5 + 6.0 + 0.8 - T_skew
8 >= 7.3 - T_skew
T_skew >= 7.3 - 8 = -0.7 ns  → T_skew >= 0 ns (non-negative physical constraint)
```

**Hold constraint:**
```
T_clk→Q + T_CL_min >= T_skew + T_hold
0.5 + 1.0 >= T_skew + 0.4
1.5 >= T_skew + 0.4
T_skew <= 1.1 ns
```

**Valid range:** `0 <= T_skew <= 1.1 ns`

---

## Optimization Techniques

### 7 Key Strategies for Digital Designers

| # | Strategy | Core Idea |
|---|---|---|
| 1 | **Parallelism** | Execute multiple independent tasks simultaneously |
| 2 | **Pipelining** | Divide task into stages; operate like an assembly line |
| 3 | **Speculation** | Guess outcome early; verify and undo if wrong |
| 4 | **Locality** | Keep related modules physically close; exploit data locality |
| 5 | **Amortization** | Spread high-overhead operations over many outputs |
| 6 | **Specialization** | Use specialized hardware for bottleneck operations |
| 7 | **Focus on common case** | Optimize the most frequent/critical operation |

---

### 1. Parallelism

Execute two or more tasks simultaneously using multiple hardware units.

**Requirements:** Tasks must be **independent** (no data dependency between them).

**Types:**
- **Data parallelism** — same operation on different data (e.g., run SHA-256 on nonce=0 and nonce=15 at the same time)
- **Task parallelism** — different operations running concurrently

**Levels:** bit-level, word-level, instruction level, inner/outer loop

**Final project application:** Run Phase-2 and Phase-3 SHA-256 computations for different nonce values in parallel → reduces total hashing time from 16× sequential to potentially 1× with 16 parallel units.

---

### 2. Pipelining

Divide a task into N stages with registers between stages; operate like a factory assembly line.

**Key trade-off:**
- **Latency increases** (a single item takes more cycles to complete — passes through N stages)
- **Throughput increases** (new item completes every cycle instead of every N cycles)

**Effect on timing:**
- Adding pipeline registers to the critical path splits T_CL_max into smaller pieces
- Each piece is now the new T_CL_max → smaller T required → **higher Fmax**

```
Without pipeline: T >= T_clk→Q + T_CL_max + T_setup - T_skew
With pipeline:    T >= T_clk→Q + T_CL_max/N + T_setup - T_skew (N = number of stages)
```

**Final project example — pipelined memory reads:**
```systemverilog
// Without pipelining: address and read data in same state
// With pipelining: set address in state S0, read data in state S1
case (state)
  S0: begin mem_we <= 0; mem_addr <= 100; state <= S1; end
  S1: begin mem_we <= 0; mem_addr <= 101; state <= S2; end
  S2: begin value <= mem_read_data; state <= S3; end  // data for addr 100
  S3: begin value <= mem_read_data; state <= S4; end  // data for addr 101
```

---

### 3. Speculation

**Guess** the result of an operation before fully computing it, based on inputs. Then **check** and either keep or **undo** the guess.

**Examples:**
- **Circuit level**: Carry select adder — compute result for both carry_in=0 AND carry_in=1 in parallel; select the correct result once carry_in is known → eliminates carry ripple delay
- **Architecture level**: Branch prediction in CPUs — speculatively execute instructions; flush pipeline on misprediction

---

### 4. Locality

**In digital circuits:** Place physically connected modules close together to minimize wire length and reduce routing delay.

**In computer architecture:** Programs exhibit **spatial locality** (nearby addresses accessed together) and **temporal locality** (same address accessed repeatedly) — exploit with caches.

---

### 5. Amortization

If an operation has **high overhead**, spread that overhead across many outputs by reusing the output.

**Example (NVIDIA tensor core):** A single DRAM fetch costs 640 pJ/word. By fetching once and using the data in many multiply-accumulate operations (128× reuse), the effective per-operation memory cost drops to 5 pJ/word (local SRAM level).

**Memory hierarchy energy costs:**
```
LPDDR DRAM:    640 pJ/word
On-Chip SRAM:   50 pJ/word
Local SRAM:      5 pJ/word
```

---

### 6. Specialization

Use dedicated hardware (rather than general-purpose logic) for the most common operations.

**Examples:**
- FPGA hard IP blocks: DSP blocks (for multiply-accumulate), embedded Block RAM
- ALU with built-in adder paths
- Adders within ALUTs on Intel FPGAs

**Logic:** Specialization → efficiency → higher performance per unit area/power.

**Final project question:** The most common operation in SHA-256 is 32-bit modular addition — this is the bottleneck to specialize.

---

### 7. Focus on the Common Case

Optimizing the most frequent operation gives the largest overall speedup (Amdahl's Law intuition).

Combining with specialization: design specialized hardware for the common/bottleneck case; fall back to slower general logic for rare cases.

---

## Study Questions
1. What causes gate delay? What is the propagation delay formula in terms of t_pHL and t_pLH?
2. What is clock skew? List two causes of clock skew in a real circuit.
3. Define setup time and hold time. What happens when either is violated?
4. Write the max-path timing constraint. Which variable is the critical path delay? What is Fmax?
5. Write the min-path timing constraint. Why can a hold violation not be fixed by slowing the clock?
6. How does increasing T_skew affect setup violations? How does it affect hold violations? Justify from the timing equations.
7. A circuit runs at 200 MHz (T = 5 ns) with T_clk→Q = 0.3 ns, T_CL_max = 3.5 ns, T_setup = 0.6 ns, T_hold = 0.3 ns, T_CL_min = 0.8 ns. Find the valid range of T_skew.
8. List the 7 optimization strategies. Give one concrete example of each from the final project or a digital design context.
9. What is the latency/throughput trade-off in pipelining? How does adding pipeline stages to a critical path affect Fmax?
10. What is speculation? How does a carry select adder use speculation?
11. What is amortization? Give the NVIDIA tensor core example with numbers.
12. Why is specialization most effective when applied to the common case?

## Common Pitfalls / Gotchas
- **Hold violations cannot be fixed by slowing the clock** — the min-path constraint has no T in it. The only fix is adding delay buffers (or extra logic) on the short data path to increase T_CL_min.
- **Higher T_skew helps setup but hurts hold** — this is counterintuitive. T_skew appears with opposite signs in the two constraints. Do not assume reducing skew is always better.
- **Fmax is determined by T_min from the max-path constraint** — solve for T, then invert: Fmax = 1/T. Don't forget to subtract T_skew on the right side.
- **Pipelining adds registers = adds latency** — a 4-stage pipeline has 4-cycle latency for one result, even though throughput is 1 result/cycle. Never confuse throughput with latency.
- **Parallelism requires independence** — two SHA-256 computations for different nonces are independent (no data dependency), so they can be parallelized. The two phases within one nonce computation have a dependency (Phase-2 output feeds Phase-3).
- **Propagation delay measured at 50% crossing** — not at the beginning or end of the transition; t_pHL and t_pLH are measured from 50% input to 50% output.
- **Clock skew = static variation** — this is not jitter (which is dynamic/random cycle-to-cycle variation). Skew is a fixed offset in clock arrival time between two specific FFs.
- **Adding pipeline stages to non-critical paths wastes registers** — only split the critical (longest) path; splitting a short path gives no Fmax benefit.
