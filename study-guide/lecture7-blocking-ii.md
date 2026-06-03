# Lecture 7: Synthesis of Blocking/Non-Blocking, Design Guidelines, Procedural Delays

## Overview
This lecture covers the synthesis implications of blocking vs. non-blocking assignments (what hardware each infers), the four golden design guidelines, two HW3 design examples (Johnson counter, Universal Shift Register), and procedural assignment delays — inter-assignment delay (delays entire statement) vs. intra-assignment delay (delays only the LHS write while capturing RHS immediately).

## Key Concepts
- **Synthesis of blocking/non-blocking** — both can synthesize correct logic, but mixing styles or wrong context causes problems
- **`always_ff`** — SV keyword for synchronous sequential blocks (use non-blocking)
- **`always_comb`** — SV keyword for combinational blocks (use blocking)
- **Johnson counter** — twisted ring counter; N-bit has 2N states; complement of last FF feeds first
- **Universal Shift Register** — bidirectional; supports PIPO, SIPO, PISO, SISO modes
- **Inter-assignment delay** — `#delay` before LHS; entire statement execution is postponed
- **Intra-assignment delay** — `LHS = #delay RHS`; RHS captured immediately, LHS written after delay

## Important Details

### D Flip-Flop: Blocking and Non-Blocking Synthesize the Same
```systemverilog
// Blocking — synthesizes D-FF
always @(posedge clk) q = d;

// Non-blocking — synthesizes same D-FF
always @(posedge clk) q <= d;
```
Both produce identical synthesized hardware for a simple D flip-flop.

### Combinational Logic: Use Blocking with Separate Intermediate Variable
```systemverilog
// CORRECT: blocking with separate intermediate variable
always @(*) begin
  w = a | b;    // w is intermediate
  f = w & c;    // f uses new w → correct gate chain: (a|b)&c
end

// PROBLEM: non-blocking driving same variable twice (NBA region conflict)
always @(*) begin
  f <= a | b;
  f <= f & c;   // f in RHS uses OLD f from before NBA update → ambiguous netlist
end
```

### Shift Register Synthesis
```systemverilog
// Non-blocking: CORRECT 3-FF shift register (order doesn't matter)
always @(posedge clk) begin
  t[0] <= d;
  t[1] <= t[0];   // captures old t[0]
  t[2] <= t[1];
  q    <= t[2];
end

// Reordered non-blocking: still CORRECT 3-FF (NBA is order-independent)
always @(posedge clk) begin
  q    <= t[2];
  t[2] <= t[1];
  t[0] <= d;
  t[1] <= t[0];
end

// Blocking: WRONG — collapses to 1 FF (each assignment sees updated value)
always @(posedge clk) begin
  t[0] = d;      // t[0] = d
  t[1] = t[0];   // t[1] = d (new t[0])
  t[2] = t[1];   // t[2] = d (new t[1])
  q    = t[2];   // q    = d — all get same cycle's d
end
```

### Sequential: `q1<=d; q2<=q1` vs. `q1=d; q2=q1`
```systemverilog
// Non-blocking: shift register (2 chained FFs)
always @(posedge clk) begin
  q1 <= d;    // q1 gets old d
  q2 <= q1;   // q2 gets old q1 (captures before q1 updates)
end

// Blocking: PARALLEL FFs (both get same-cycle d)
always @(posedge clk) begin
  q1 = d;    // q1 immediately = d
  q2 = q1;   // q2 = new q1 = d (NOT a shift register!)
end

// Blocking reordered: CORRECT shift register (order matters!)
always @(posedge clk) begin
  q2 = q1;   // q2 gets old q1 first
  q1 = d;    // then q1 = d
end
```

### Splitting Blocking Across Two `always` Blocks
```systemverilog
always @(posedge clk) q1 = d;
always @(posedge clk) q2 = q1;
// Synthesis: 2-bit shift register (both blocks execute in parallel → correct hardware)
// Simulation: race condition — non-deterministic (may behave as shift reg OR parallel regs)
```

### Summary: Which to Use
| Logic Type | Block Type | Assignment | Reason |
|---|---|---|---|
| Combinational | `always@(*)` / `always_comb` | Blocking `=` | Correct gate order, no race |
| Sequential | `always@(posedge clk)` / `always_ff` | Non-blocking `<=` | Parallel capture, consistent |

### Four Design Guidelines (Harris & Harris)
1. **Use non-blocking** assignments inside `always_ff` blocks for synchronous sequential logic
2. **Use blocking** assignments inside `always_comb` blocks for combinational logic
3. **Do NOT** assign the same signal in more than one `always` statement or continuous assignment
4. **Do NOT mix** blocking and non-blocking assignments in the same `always` block

```systemverilog
// ILLEGAL: same signal driven twice in one block
always @(a, b) begin
  c <= a + b;
  c <= a * b;   // ERROR
end

// ILLEGAL: mixing in same block
always @(a, b) begin
  sum  = a + b;    // blocking
  prod <= a * b;   // non-blocking — DON'T MIX
end
```

### Johnson Counter
- Also called **twisted ring counter**
- **N-bit** Johnson counter has **2N states**, requires **N flip-flops**
- Complement (inverted) output of last FF feeds back to input of first FF
- Circulates a stream of 1s followed by 0s around the ring

**4-bit Johnson counter sequence (starting 0000):**
```
State: 0000 → 1000 → 1100 → 1110 → 1111 → 0111 → 0011 → 0001 → 0000
```
Ports: `clk`, `clear` (async, negedge), `preset` (sync, active-low), `load_cnt` (initial value when !preset), `count[3:0]`

**Design tip:** Use non-blocking assignments for the Johnson counter implementation.

### Shift Register Modes (Universal Shift Register)
| Mode | Name | Description |
|---|---|---|
| PIPO | Parallel In Parallel Out | Load all bits at once, output all bits |
| SIPO-R | Serial In Parallel Out (Right) | Shift in 1 bit at a time from left |
| SIPO-L | Serial In Parallel Out (Left) | Shift in from right |
| PISO-R | Parallel In Serial Out (Right) | Load parallel, shift out right |
| PISO-L | Parallel In Serial Out (Left) | Load parallel, shift out left |
| SISO-R | Serial In Serial Out (Right) | Serial in, serial out (right shift) |
| SISO-L | Serial In Serial Out (Left) | Serial in, serial out (left shift) |

A **4-bit right shift register** propagates serial data: input bit shifts through 4 FFs over 4 clock cycles.

### Procedural Assignment Delays

#### Inter-Assignment Delay (delay on the LHS — before the statement)
```systemverilog
// Syntax: #<delay> LHS = RHS
#5 a = b | c;      // entire statement delayed 5 units
// Equivalent to:
#5;
a = b | c;
```
- **Entire statement execution is postponed** — no code after this runs until delay expires
- Deterministic within a single always block

#### Intra-Assignment Delay (delay on the RHS — after the `=`)
```systemverilog
// Syntax: LHS = #<delay> RHS
b = #4 a + 2;     // RHS (a+2) evaluated NOW; assigned to b after 4 units
// Or non-blocking:
q <= #5 (a & b) | c;   // RHS evaluated now; q updated 5 units later
```
- **RHS captured immediately** at current time; LHS written after delay
- For non-blocking with intra-delay: ALL RHS values captured concurrently at current time

#### Sequential Blocking with Inter-Delay
```systemverilog
always @(posedge clk) begin
  a = 1;       // a assigned immediately at posedge
  #4 b = a+2;  // wait 4 units THEN evaluate a+2 and assign b
end
// @posedge+0: a=1; @posedge+4: b=3
```

#### Sequential Non-Blocking with Inter-Delay
```systemverilog
always @(posedge clk) begin
  a <= 1;      // schedules a=1 at end of time step
  #4 b <= a+2; // delays 4 units, THEN evaluates RHS (using updated a), schedules b
end
// @posedge+0: a=1; @posedge+4: b=3 (same timing result as blocking here)
```

#### Concurrent Blocking with Inter-Delay — RACE CONDITION
```systemverilog
always @(posedge clk) #4 a = a + 2;  // Block 1
always @(posedge clk) #4 b = a + 3;  // Block 2
// Unpredictable: b could use old or new a depending on execution order
```

#### Concurrent Non-Blocking with Inter-Delay — PREDICTABLE
```systemverilog
always @(posedge clk) #4 a <= a + 2;  // Block 1
always @(posedge clk) #4 b <= a + 3;  // Block 2
// Both RHS evaluated at posedge+4 using old values → predictable
// After posedge+4: a = old_a+2, b = old_a+3
```

#### Blocking with Intra-Delay (sequential evaluation)
```systemverilog
always @(posedge clk) begin
  a = 1;          // a=1 immediately
  b = #4 a + 2;   // RHS=a+2=3 evaluated now; b assigned at posedge+4
  c = #2 b + 2;   // RHS=b+2 evaluated after b assigned; c at posedge+6
end
// @posedge: a=1; @posedge+4: b=3; @posedge+6: c=5
```

#### Non-Blocking with Intra-Delay (concurrent RHS evaluation)
```systemverilog
always @(posedge clk) begin
  a <= 1;           // a=1 at end of time step
  b <= #4 a + 2;    // RHS=old_a+2 evaluated NOW; b assigned posedge+4
  c <= #2 b + 2;    // RHS=old_b+2 evaluated NOW; c assigned posedge+2
end
// All RHS captured at same time using current (old) values
// @posedge: a=1; @posedge+2: c=old_b+2; @posedge+4: b=old_a+2
```

## Examples

### 3-FF Shift Register (Non-Blocking, Correct)
```systemverilog
module shift_register(input logic clk, d, output logic q);
  logic [2:0] t;
  always @(posedge clk) begin
    t[0] <= d;
    t[1] <= t[0];
    t[2] <= t[1];
    q    <= t[2];
  end
endmodule
```

### Dual-Edge Triggered FF (HDLBits challenge)
```systemverilog
// Synthesizable approximation: posedge FF + negedge FF with output MUX
module dual_edge(input logic clk, d, output logic q);
  logic q_pos, q_neg;
  always @(posedge clk) q_pos <= d;
  always @(negedge clk) q_neg <= d;
  assign q = clk ? q_pos : q_neg;
endmodule
```

## Study Questions
1. If `t[0]<=d; t[1]<=t[0]; t[2]<=t[1]; q<=t[2]` are reordered, does the synthesis result change? Why?
2. What hardware does `q1=d; q2=q1;` infer vs. `q1<=d; q2<=q1;`? Explain the difference.
3. Why is blocking in separate `always` blocks a race condition in simulation but correct in synthesis?
4. State the four design guidelines for blocking/non-blocking assignments.
5. How many states does an 8-bit Johnson counter have? How many FFs does it require?
6. What is the difference between inter-assignment delay and intra-assignment delay?
7. Given `a<=1; b<=#4 a+2; c<=#2 b+2;` in one always block at posedge: what are the values of a, b, c and when are they assigned?

## Common Pitfalls / Gotchas
- **Blocking in clocked block collapses shift register to 1 FF** — all stages see the same-cycle input because earlier blocking assignments propagate immediately.
- **Reordering non-blocking assignments is safe** — NBA region is order-independent; reordering blocking assignments is NOT safe.
- **Two `always` blocks with blocking on same signals → synthesis = correct, simulation = race** — synthesis treats them in parallel; simulator evaluates one before the other.
- **Do NOT assign same signal in two `always` blocks** (rule 3) — leads to multiple-driver errors or race conditions.
- **Do NOT mix blocking and non-blocking in same `always` block** (rule 4) — one of the most common sources of sim/synth mismatch.
- **Intra-delay captures RHS immediately** — for non-blocking `b <= #4 a+2`, `a`'s value at the point the statement is reached is what gets used, not its value 4 units later.
- **Inter-delay on concurrent blocking** → race condition; inter-delay on concurrent non-blocking → deterministic (both RHS evaluated when the delays expire, using current values, before any NBA update).
- **`always_ff` and `always_comb`** are SystemVerilog improvements over `always@(posedge clk)` and `always@(*)` — they enforce the correct assignment type and enable better lint checking.
