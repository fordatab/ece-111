# Lecture 6: Procedural Blocks, Blocking vs. Non-Blocking Assignments

## Overview
This lecture covers `initial` and `always` procedural blocks, sensitivity lists, posedge/negedge event triggers, and the distinction between blocking (`=`) and non-blocking (`<=`) assignments. It walks through the SV event scheduling model (Active → Inactive → NBA Update → delta cycle) and uses simulation examples to show how each assignment type affects evaluation order, race conditions, and what hardware gets synthesized.

## Key Concepts
- **`initial` block** — runs once at time 0; simulation only; NOT synthesizable
- **`always` block** — repeats forever; synthesizable when sensitivity list is correct
- **Sensitivity list** — list of signals/events that trigger the block to re-execute
- **`posedge`** — rising edge trigger; fires on 0→1, 0→X, X→1, 0→Z, Z→1
- **`negedge`** — falling edge trigger; fires on 1→0, 1→X, X→0, 1→Z, Z→0
- **`always@(*)`** — wildcard; auto-generates sensitivity list; use for combinational logic
- **Blocking assignment (`=`)** — evaluates and assigns immediately; sequential execution within block
- **Non-blocking assignment (`<=`)** — evaluates now, assigns at end of time step; order-independent
- **NBA Update region** — where non-blocking LHS updates are written after all RHS evaluations
- **Race condition** — two `always` blocks driving shared signals with blocking → non-deterministic

## Important Details

### `initial` vs. `always`
| Feature | `initial` | `always` |
|---|---|---|
| Runs at | Time 0, once | Repeatedly, forever |
| Synthesizable | NO | YES (with correct sensitivity) |
| Use | Testbenches, simulation setup | Design logic |

### Sensitivity List Rules
```systemverilog
always @(a or b or c)   // explicit: fires when a, b, or c changes
always @(*)             // wildcard: auto-infers all RHS signals
always @(posedge clk)   // edge-sensitive: fires on rising edge of clk
always @(posedge clk or negedge reset)  // clocked FF with async reset
```

**posedge fires on:** 0→1, 0→X, X→1, 0→Z, Z→1  
**negedge fires on:** 1→0, 1→X, X→0, 1→Z, Z→0

### Combinational vs. Sequential `always` Blocks
```systemverilog
// Combinational (level-sensitive)
always @(a or b)
  sum = a + b;    // blocking — correct for comb logic

// Sequential flip-flop (edge-sensitive)
always @(posedge clk)
  q <= d;         // non-blocking — correct for seq logic

// Sequential with async reset
always @(posedge clk or negedge reset)
  if (!reset) q <= 0;
  else        q <= d;
```

### Blocking Assignment (`=`)
- RHS evaluated **immediately**; result assigned to LHS **immediately**
- Next statement executes only after this assignment completes
- Execution is **sequential** — order matters

```systemverilog
// Blocking: sequential execution
a = 5;       // a = 5
b = a + 1;   // b = 6 (uses new a = 5)
```

### Non-Blocking Assignment (`<=`)
- RHS evaluated at **current time**; LHS update deferred to **end of time step** (NBA Update region)
- All RHS values captured simultaneously before any LHS is written
- Execution is effectively **parallel** — order does NOT matter

```systemverilog
// Non-blocking: parallel evaluation
a <= 5;       // RHS=5 scheduled for a
b <= a + 1;   // RHS=old_a+1 scheduled for b (uses old value of a)
// At NBA Update region: a and b both updated simultaneously
```

### SV Event Scheduling Model
```
Active Events Region:
  - Continuous assignments re-evaluate
  - Blocking assignment: evaluate RHS + update LHS
  - Non-blocking assignment: evaluate RHS only (schedule LHS update)
  - $display executes

Inactive Region (#0 blocking):
  - #0 blocking assignments execute here (deferred)

NBA Update Region:
  - Non-blocking LHS values are written

→ After NBA update, if new active events generated → repeat (delta cycle)
→ Advance simulation time when no more events at current time
```

**`#0` trick:** placing `#0` before a blocking assignment moves it to the Inactive region, so it executes after all current Active events.

### Numerical Example: Blocking vs. Non-Blocking
```
Initial: a=3, b=5

// Blocking
always @(posedge clk) begin
  sum  = a + b;    // sum = 8 (immediately)
  prod = sum * b;  // prod = 8*5 = 40 (uses new sum)
end
// Result: sum=8, prod=40

// Non-blocking
always @(posedge clk) begin
  sum  <= a + b;    // schedules sum = 8 (RHS=3+5)
  prod <= sum * b;  // schedules prod = old_sum*5 (uses OLD sum)
end
// Result: sum=8, prod=old_sum*5 (uses previous value of sum)
```

Another key example:
```systemverilog
// Blocking: b gets NEW a
a = 1; b = a;   // b = 1

// Non-blocking: b gets OLD a
a <= 1; b <= a; // b = old_a (both RHS evaluated with pre-update values)
```

### Swap Example
```systemverilog
// Blocking swap — FAILS (no temp var, both get same value)
always @(posedge clk) begin
  a = b;   // a gets old_b
  b = a;   // b gets new a (= old_b) — NOT a swap!
end

// Blocking swap with temp var — WORKS
always @(posedge clk) begin
  tmp = a;
  a = b;
  b = tmp;
end

// Non-blocking swap — WORKS (no temp needed)
always @(posedge clk) begin
  a <= b;   // both RHS evaluated simultaneously with old values
  b <= a;
end
// Result: a gets old_b, b gets old_a — correct swap, infers 2 FFs
```

### Race Conditions
```systemverilog
// RACE: two always blocks, blocking assignments, shared signals
always @(posedge clk) p = q;   // Block 1
always @(posedge clk) q = p;   // Block 2
// Result: non-deterministic — depends on which block executes first
// → not a swap in simulation; may produce latch in synthesis

// Same-block blocking: NOT a swap
always @(posedge clk) begin
  p = q;   // p gets old_q
  q = p;   // q gets new p (= old_q) — both end up as old_q
end

// Non-blocking in same block: correct swap
always @(posedge clk) begin
  p <= q;
  q <= p;
end
```

**Splitting blocking across two `always` blocks for sequential:** synthesis gives a 2-FF shift register (parallel execution), but simulation may give race-condition results (either shift reg or parallel reg depending on evaluation order).

## Examples

### D Flip-Flop with Synchronous Reset
```systemverilog
module dff(input logic clk, reset, d, output logic q);
  always @(posedge clk)
    if (reset) q <= 0;
    else       q <= d;
endmodule
```

### Combinational AND Gate
```systemverilog
module comb(input logic a, b, output logic y);
  always @(*) y = a & b;
endmodule
```

### Shift Register with Non-Blocking (Correct)
```systemverilog
always @(posedge clk) begin
  t[0] <= d;
  t[1] <= t[0];
  t[2] <= t[1];
  q    <= t[2];
end
// All RHS captured simultaneously → correct 3-FF chain
```

## Study Questions
1. What is the difference between `initial` and `always`? Which is synthesizable?
2. List all 5 signal transitions that trigger `posedge`. Which do NOT trigger it?
3. Given `a=3, b=5`, what are the final values of `sum` and `prod` with blocking? With non-blocking?
4. Why does a non-blocking swap work without a temp variable but a blocking swap does not?
5. What is a race condition? Give an example with two `always` blocks using blocking assignments.
6. Describe the three regions of the SV event scheduling model and what happens in each.
7. What does `#0` do when placed before a blocking assignment in an `always` block?

## Common Pitfalls / Gotchas
- **`initial` is NOT synthesizable** — simulation-only; never use in RTL design code.
- **`always@(*)` vs. `always@(posedge clk)`**: `*` → combinational; `posedge` → sequential. Wrong choice causes latches or missing clock sensitivity.
- **Non-blocking captures OLD values** — `b <= a; a <= 1;` means b gets the value of a *before* this time step.
- **Blocking in clocked block: order matters** — `q1=d; q2=q1;` puts `d` in BOTH q1 and q2 (parallel, not shift).
- **Race condition with blocking across two `always` blocks** — simulator can execute them in any order; use non-blocking to get deterministic results.
- **Never mix blocking and non-blocking in the same `always` block** — leads to ambiguous synthesis and simulation mismatches.
- **`posedge` also fires on X/Z transitions** — 0→X, X→1, 0→Z, Z→1 all trigger posedge; relevant for uninitialized signal debugging.
