# Lecture 9: SystemVerilog Procedural Blocks II — always_latch, Synthesis Examples, Initial Blocks

## Overview
This lecture continues procedural block coverage: `always_comb` vs `always@(*)` side-by-side comparison, `always_latch` advantages and coding rules, three latch coding approaches, synthesis examples (AND+DFF chain, N-bit counter, pipelined DFFs, accumulator), mixing `always_ff` with `assign` vs `always_comb`, good vs bad FF coding for dissimilar FFs, the multiple-NBA pitfall, and simulation-only `initial` blocks.

## Key Concepts
- **`always_comb` vs `always@(*)`** — comb executes at t=0; comb tracks function internals; otherwise produce same hardware
- **`always_latch`** — auto-infers sensitivity including function call internals; coding rules similar to `always_comb`
- **Three latch approaches** — explicit sensitivity, `always@(*)`, `always_latch` — all synthesize identically
- **Synthesis of non-blocking in `always_ff`** — `t<=a&b; f<=t&c` → two pipelined DFFs (NOT combinational), because NBA semantics capture OLD t
- **N-bit counter** — `cnt<=cnt+1` in `always_ff` → adder + register with feedback; async reset on posedge clr → CLRN pin
- **Dissimilar FFs** — must be in separate `always_ff` blocks; mixing causes reset to act as data enable
- **Multiple NBA to same variable** — last assignment wins at NBA update; earlier assignments have no effect
- **`initial` block** — simulation-only; executes once at time 0; multiple `initial` blocks → race conditions

## Important Details

### always_comb vs always@(*) — Side-by-Side
| Property | `always@(*)` | `always_comb` |
|---|---|---|
| Executes at time 0? | NO (waits for first event) | YES |
| Function internal signals | NOT tracked | Tracked automatically |
| Incomplete case | Warning only | Synthesis ERROR |
| Multiple drivers | No check | Synthesis ERROR |
| Coding rule enforcement | Minimal | Strict |

```systemverilog
// always@(*) MISSES function internals
function automatic logic f(input logic a);
  return a & global_sig;  // global_sig NOT in @(*) sensitivity
endfunction
always @(*) out = f(x);  // only x triggers; global_sig changes ignored

// always_comb CORRECT
always_comb out = f(x);  // both x and global_sig trigger the block
```

### always_latch — Overview
- Automatically infers sensitivity list, including signals inside function calls
- Synthesizes a **level-sensitive latch**
- Coding rules:
  1. No `#`, `@`, or `wait` statements inside the block
  2. Variables assigned inside cannot be assigned in any other block
  3. Best practice for all latch inference (eliminates sim/synth mismatch)

### Three Latch Coding Approaches
All three synthesize to the same hardware (a D latch with enable):
```systemverilog
// Approach A: explicit sensitivity list (Verilog style)
always @(enable or d or clear) begin
  if (!clear) q <= 0;
  else if (enable) q <= d;
end

// Approach B: always@(*) — better but misses function internals
always @(*) begin
  if (!clear) q <= 0;
  else if (enable) q <= d;
end

// Approach C: always_latch — PREFERRED
always_latch begin
  if (!clear) q <= 0;
  else if (enable) q <= d;
end
```
- Approach A/B → synthesis **Warning** (latch inferred)
- Approach C → synthesis **Info** (not Warning; latch explicitly intended)

### always_latch with Async Clear
```systemverilog
always_latch begin
  if (!clear) q <= 0;         // async clear: active-low
  else if (enable) q <= d;    // transparent when enable=1
end
```

### always_latch with Function Call Advantage
```systemverilog
function automatic logic my_func(input logic a);
  return a & internal_sig;
endfunction

// always@(*): WRONG — internal_sig not tracked
always @(*) q = my_func(enable) ? d : q;

// always_latch: CORRECT — internal_sig auto-tracked
always_latch
  if (my_func(enable)) q <= d;
```

### Synthesis Example 1: AND Gate + DFF
```systemverilog
always_ff @(posedge clk) f <= t & c;
// Synthesizes: AND gate (t, c inputs) → DFF (clocked at posedge clk) → f output
// f holds result of (t & c) from previous clock cycle
```

### Synthesis Example 2: N-bit Up Counter with Async Clear
```systemverilog
module counter
  #(parameter N = 4)
  (input  logic clk, clr,
   output logic [N-1:0] q);

  logic [N-1:0] cnt;

  always_ff @(posedge clk or posedge clr) begin
    if (clr) cnt <= 'b0;
    else     cnt <= cnt + 1'b1;
  end

  assign q = cnt;
endmodule
// Synthesizes: N-bit adder (cnt+1) → N-bit register with CLRN (async clear active-high)
// posedge clr in sensitivity list → async clear maps to CLRN pin on FF
```

### Synthesis Example 3: Two Pipelined DFFs (Non-Blocking Semantics)
```systemverilog
always_ff @(posedge clk) begin
  t <= a & b;    // DFF1: captures (a AND b) at posedge
  f <= t & c;    // DFF2: captures (OLD_t AND c) at posedge (NBA: old t used)
end
// Result: two serially connected DFFs (pipeline stage)
// t gets new a&b; f gets OLD t & c (NOT new t — NBA region order-independent)
// This is NOT the same as: f <= (a & b) & c (which would be one level of logic + 1 DFF)
```

### Synthesis Example 4: Add/Subtract Accumulator
```systemverilog
always_ff @(posedge clk, negedge reset_n) begin
  if (!reset_n) dataout <= 4'b0000;   // async active-low reset
  else if (op)  dataout <= dataout + x;
  else          dataout <= dataout - x;
end
// Synthesizes: mux selecting adder or subtractor → DFF with async reset
// op signal selects add vs subtract operation
```

### Mixing always_ff + Continuous Assign vs always_ff + always_comb
```systemverilog
// Style A: always_ff + continuous assign (works, acceptable)
always_ff @(posedge clk) q <= d_next;
assign d_next = a & b;

// Style B: always_ff + always_comb (PREFERRED RTL practice)
always_comb d_next = a & b;
always_ff @(posedge clk) q <= d_next;
// Style B enforces coding rules; better lint and synthesis feedback
```

### Good vs. Bad FF Coding — Dissimilar FFs
```systemverilog
// GOOD: dissimilar FFs in SEPARATE always_ff blocks
always_ff @(posedge clk, negedge reset_n) begin
  if (!reset_n) q1 <= 1'b0;
  else          q1 <= d;
end
always_ff @(posedge clk) begin
  q2 <= q1;   // q2 has no reset — separate block required
end

// BAD: both in SAME always_ff block
// reset_n condition controls q2 as a DATA ENABLE (not a reset!)
always_ff @(posedge clk, negedge reset_n) begin
  if (!reset_n) q1 <= 1'b0;
  else begin
    q1 <= d;
    q2 <= q1;   // q2 only updates in the else branch → reset acts as enable for q2
  end
end
```

### Multiple NBA to Same Variable — Pitfall
```systemverilog
always_ff @(posedge clk) begin
  result <= result + 1;   // schedules result+1 for NBA update
  result <= result + 2;   // schedules result+2 for NBA update (OVERWRITES previous)
end
// At NBA update region: ONLY the last scheduled value applies → result = result+2
// First assignment has NO EFFECT — functionally incorrect if +1 was intended
```
- With non-blocking, the **last** assignment to the same variable in NBA update wins
- Synthesis may also warn or behave unexpectedly — violates design rule 3 (same signal in multiple places)

### Initial Blocks — Simulation Only
```systemverilog
initial begin
  clk = 0;          // initialize signals at t=0
  reset = 1;
  #10 reset = 0;    // advance simulation time with delays
  #50 $stop;        // stop simulation
end
```
- **NOT synthesizable** — simulation testbench use only
- Executes **once** at time 0; never repeats
- `#delay` inside `initial` advances simulation time
- Multiple `initial` blocks start concurrently at t=0 → race conditions if they drive same signals
- Variables driven by `initial` retain their last assigned value after the block finishes

### Multiple Initial Blocks — Race Condition
```systemverilog
initial a = 1;   // Block 1: starts at t=0
initial a = 0;   // Block 2: starts at t=0
// Final value of a is non-deterministic — depends on simulator execution order
// AVOID: multiple initial blocks driving the same signal
```

## Summary: Recommended Always Block Usage
| Logic Type | Recommended Block | Assignment Style |
|---|---|---|
| Combinational | `always_comb` | Blocking `=` |
| Latch | `always_latch` | Non-blocking `<=` |
| Sequential FF | `always_ff @(posedge clk ...)` | Non-blocking `<=` |

**Rule of thumb**: Use the SystemVerilog-specific blocks (`always_comb`, `always_latch`, `always_ff`) everywhere. They provide better synthesis checking and eliminate common sim/synth mismatches.

## Study Questions
1. What are the three differences between `always_comb` and `always@(*)`? Which is preferred and why?
2. State the coding rules for `always_latch`. How does it differ from `always@(*)` when a function is called?
3. Write a D latch with asynchronous active-low clear three ways (explicit sensitivity, `always@(*)`, `always_latch`). What changes in synthesis output or warnings?
4. Given `always_ff@(posedge clk) begin t<=a&b; f<=t&c; end` — how many FFs synthesize? What does each FF store? Why isn't `f` simply `(a&b)&c`?
5. What does `posedge clr` in an `always_ff` sensitivity list synthesize to on a target FF cell?
6. Why must dissimilar FFs (one with reset, one without) be in separate `always_ff` blocks? What goes wrong if they share a block?
7. If `result <= result+1; result <= result+2;` appear in the same `always_ff` block, what is the final value of `result`? Why?
8. What is an `initial` block? Is it synthesizable? What happens if two `initial` blocks drive the same variable?

## Common Pitfalls / Gotchas
- **`always@(*)` does NOT execute at t=0** — outputs are uninitialized before the first event. `always_comb` fixes this.
- **`always@(*)` misses function internals** — only the function arguments are in the sensitivity; signals read inside the function body are not. Use `always_comb`.
- **Two serial non-blocking assignments in always_ff create pipelined FFs** — `t<=a&b; f<=t&c;` gives you two DFFs, not one. The NBA semantics mean `f` sees the OLD value of `t` from the previous cycle.
- **`posedge clr` in sensitivity list → async clear** — the FF gets a CLRN pin that fires immediately when `clr` goes high, independent of the clock.
- **Multiple non-blocking assignments to same variable** — the LAST one wins at NBA update; earlier assignments are silently discarded. This is almost always a bug.
- **Mixing dissimilar FFs in one `always_ff` block** — the `if(reset)` branch acts as a data enable for the non-reset FF, not a reset. This is a subtle functional error that synthesis may not flag.
- **`initial` is testbench-only** — synthesis tools either ignore or error on `initial` blocks; never use in RTL design code.
- **Multiple `initial` blocks → race conditions** — if they drive the same signals, the final value is simulator-dependent. Use one `initial` block for all initialization.
- **Incomplete `case` in `always_comb`** — synthesis error, not just warning. Always provide a `default` case.
- **`always_latch` gives Info, not Warning** — using `always_latch` tells the tool the latch is intentional; using `always@(*)` gives a warning that a latch was inferred (often unintentionally).
