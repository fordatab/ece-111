# Lecture 8: SystemVerilog Procedural Blocks — always_comb, always_ff

## Overview
This lecture covers the evolution of `always` block types from Verilog-1995 to SystemVerilog-2005, the six `always` block variants, incomplete sensitivity list problems, how `always@(*)` fails with function calls, the three advantages of `always_comb`, its two coding rules, and the six rules for `always_ff`. Includes all D flip-flop coding variants (synchronous reset, async posedge reset, async negedge reset, clock enable).

## Key Concepts
- **6 always block types** — `always@(<level>)`, `always@(<edge>)`, `always@(*)`, `always_comb`, `always_ff`, `always_latch`
- **Incomplete sensitivity list** — missing signal causes sim/synth mismatch; synthesis correct, simulation misses updates
- **`always@(*)`** — wildcard sensitivity; does NOT capture signals inside function bodies
- **`always_comb`** — SV improvement: executes at t=0, sensitive to function internals, enforces coding rules
- **`always_ff`** — SV block for synchronous sequential logic; enforces 6 coding rules
- **`always_latch`** — SV block for level-sensitive latches
- **Synchronous reset** — only `posedge clk` in sensitivity list; reset checked inside body
- **Asynchronous reset** — reset edge added to sensitivity list; fires on reset change, not just clock

## Important Details

### The 6 Always Block Types
| Block Type | Sensitivity | Purpose | Origin |
|---|---|---|---|
| `always@(<level list>)` | Explicit level | Combinational/latch | Verilog-1995 |
| `always@(<edge list>)` | Explicit edge | Sequential (FF) | Verilog-1995 |
| `always@(*)` | Wildcard level | Combinational | Verilog-2001 |
| `always_comb` | Auto level | Combinational | SystemVerilog-2005 |
| `always_ff@(...)` | Explicit edge | Sequential (FF) | SystemVerilog-2005 |
| `always_latch` | Auto level | Latch | SystemVerilog-2005 |

### Incomplete Sensitivity List — Sim/Synth Mismatch
```systemverilog
// PROBLEM: din1 missing from sensitivity list
always @(sel or din0) begin    // din1 NOT listed
  if (sel) mux_out = din1;
  else     mux_out = din0;
end
// Synthesis: correct 2-to-1 MUX (ignores sensitivity list)
// Simulation: does NOT update when din1 changes → mismatch!
```
- Synthesis tools **ignore** sensitivity list and generate correct logic
- Simulator only triggers when listed signals change → wrong simulation behavior

### Incomplete Case → Latch Inference
```systemverilog
// PROBLEM: 2'b11 case missing → latch inferred
always @(*) begin
  case(sel)
    2'b00: mux_out = din0;
    2'b01: mux_out = din1;
    2'b10: mux_out = din2;
    // 2'b11 not covered → mux_out must HOLD → latch inferred
  endcase
end
// FIX: add default: mux_out = 'x; or default: mux_out = din0;
```

### `always@(*)` Limitation with Function Calls
```systemverilog
function automatic logic my_func(input logic a);
  return a & some_global_signal;  // some_global_signal NOT in sensitivity
endfunction

always @(*) f = my_func(x);
// always@(*) only sensitive to x (the argument), NOT some_global_signal
// → sim/synth mismatch if some_global_signal changes
```
**Two fixes:**
1. Add signal explicitly: `always @(*, some_global_signal)`
2. Use `always_comb` — automatically sensitive to ALL signals referenced inside function body

### `always_comb` — Three Advantages Over `always@(*)`
1. **Executes at time zero** — initial evaluation before any signal changes; `always@(*)` waits for first event
2. **Sensitive to function internals** — automatically includes all signals read inside called functions
3. **Enforces coding rules** — Rule 1 and Rule 2 produce synthesis errors, not silent mismatches

### `always_comb` Coding Rule 1: No Incomplete Case
```systemverilog
// ILLEGAL in always_comb — synthesis ERROR
always_comb begin
  case(sel)
    2'b00: out = a;
    2'b01: out = b;
    // missing cases → error: "does not infer purely combinational logic"
  endcase
end
// FIX: add default case
always_comb begin
  case(sel)
    2'b00: out = a;
    2'b01: out = b;
    default: out = 'x;
  endcase
end
```

### `always_comb` Coding Rule 2: No Multiple Drivers (Non-Blocking)
```systemverilog
// ILLEGAL in always_comb — ambiguous netlist
always_comb begin
  result <= a + b;
  result <= a * b;   // ERROR: multiple non-blocking to same variable
end
```

### Latch vs. Flip-Flop Comparison
| Property | Latch | Flip-Flop |
|---|---|---|
| Trigger | Level-sensitive (async) | Edge-sensitive (sync) |
| Storage | Transparent when enable=1 | Captures on clock edge |
| Sensitivity | `always_latch` / `always@(level)` | `always_ff@(posedge/negedge clk)` |
| Typical use | Gated storage, power optimization | Most sequential logic |

### `always_ff` — Six Coding Rules
1. Sensitivity list must use `posedge` or `negedge` (edge-triggered only)
2. Asynchronous reset/set signals must be included in the sensitivity list
3. Cannot mix single-edge and double-edge triggers in same block
4. Data signals (`d`, `en`) must NOT appear in the sensitivity list
5. No external assignment to the same variable elsewhere in the design
6. Do NOT mix blocking and non-blocking assignments in the same block

```systemverilog
// ILLEGAL: mixed single/double edge — violates Rule 3
always_ff @(posedge clk, reset) q <= d;  // 'reset' is level, not edge

// LEGAL: async reset properly specified with negedge/posedge
always_ff @(posedge clk, negedge reset_n) begin
  if (!reset_n) q <= 0;
  else          q <= d;
end
```

### D Flip-Flop Variants

#### Synchronous Active-High Reset
```systemverilog
// Reset checked inside body; only posedge clk in sensitivity list
always_ff @(posedge clk) begin
  if (reset) q <= 0;
  else       q <= d;
end
```

#### Asynchronous Posedge Reset
```systemverilog
// posedge reset in sensitivity list → fires immediately when reset goes high
always_ff @(posedge clk, posedge reset) begin
  if (reset) q <= 0;
  else       q <= d;
end
```

#### Asynchronous Negedge Reset (Active-Low)
```systemverilog
// negedge reset_n in sensitivity list → fires immediately when reset_n goes low
always_ff @(posedge clk, negedge reset_n) begin
  if (!reset_n) q <= 0;
  else          q <= d;
end
```

#### Clock Enable
```systemverilog
// Nested if: reset first, then clock enable gate
always_ff @(posedge clk, posedge reset) begin
  if (reset)    q <= 0;
  else if (ce)  q <= d;
  // if !ce: q holds previous value (infers enable on FF)
end
```

### Dissimilar FFs — Good vs. Bad Coding
```systemverilog
// GOOD: dissimilar FFs in SEPARATE always_ff blocks
always_ff @(posedge clk, negedge reset_n) begin
  if (!reset_n) q1 <= 1'b0;
  else          q1 <= d;
end
always_ff @(posedge clk) begin
  q2 <= q1;   // no reset on this FF
end

// BAD: mixed in same block — reset becomes a DATA ENABLE for q2
always_ff @(posedge clk, negedge reset_n) begin
  if (!reset_n) q1 <= 1'b0;
  else begin
    q1 <= d;
    q2 <= q1;   // q2 only updates when !reset_n is false → wrong behavior
  end
end
```
Dissimilar FFs (some with reset, some without) **must** be in separate `always_ff` blocks.

## Examples

### Simple D-FF (Non-Blocking, Preferred)
```systemverilog
module dff(input logic clk, reset, d, output logic q);
  always_ff @(posedge clk) begin
    if (reset) q <= 0;
    else       q <= d;
  end
endmodule
```

### 2-to-1 MUX with always_comb (Correct)
```systemverilog
module mux2(input logic a, b, sel, output logic y);
  always_comb begin
    if (sel) y = b;
    else     y = a;
  end
endmodule
```

### MUX with Incomplete Sensitivity (Wrong)
```systemverilog
// Simulation bug: misses updates to din1
always @(sel or din0) begin
  if (sel) mux_out = din1;  // din1 not in list!
  else     mux_out = din0;
end
```

## Study Questions
1. List the six `always` block types and state the origin (Verilog-1995, Verilog-2001, or SystemVerilog-2005) of each.
2. What is an incomplete sensitivity list? Why does it cause a sim/synth mismatch but not a synthesis error?
3. Why does `always@(*)` fail when a function is called? How does `always_comb` fix this?
4. State the three advantages of `always_comb` over `always@(*)`.
5. What are the two coding rules for `always_comb`? What happens if you violate each one?
6. State all six rules for `always_ff`. Which rule forbids `always_ff@(posedge clk, reset)`?
7. Write a D flip-flop with asynchronous active-low reset. What changes if the reset is synchronous?
8. Why must dissimilar flip-flops (one with reset, one without) be placed in separate `always_ff` blocks?

## Common Pitfalls / Gotchas
- **Incomplete sensitivity list → sim/synth mismatch** — synthesis ignores the list; simulation doesn't fire when unlisted signals change. Use `always@(*)` or `always_comb` to avoid this.
- **`always@(*)` misses function internals** — only argument signals are tracked, not signals read inside the function body. Use `always_comb` instead.
- **`always_comb` executes at time zero** — unlike `always@(*)` which waits for the first event; this means initial output values are correct in simulation from t=0.
- **Incomplete `case` in `always_comb` is a synthesis ERROR** — not just a warning; all branches must be covered (use `default`).
- **Async reset must be in sensitivity list** — `always_ff@(posedge clk)` with `if(reset)` in body is a SYNCHRONOUS reset; adding `posedge reset` to the list makes it asynchronous.
- **Mixed dissimilar FFs in same `always_ff`** — reset condition becomes a data enable for the FF without reset, creating incorrect behavior that is hard to debug.
- **`always_ff` Rule 3**: mixing single-edge `posedge clk` with a level-sensitive `reset` (no edge keyword) is illegal and causes a synthesis error.
- **Clock enable vs. reset priority** — always check reset FIRST (`if reset`), THEN check enable (`else if ce`), THEN capture data (`else q<=d`). Reversing priority changes the hardware behavior.
