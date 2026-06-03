# Lecture 11: RTL Programming Statements II — Generate, Loops, Tasks, Adders

## Overview
This lecture covers `generate` statements (if/case and for-loop variants), the distinction between procedural and generate constructs, all remaining loop types (repeat, while, do-while, forever, foreach), tasks vs. functions, and adder design: half adder, full adder, ripple carry adder (RCA) built with generate-for, carry lookahead adder (CLA) theory and implementation hint.

## Key Concepts
- **Generate statements** — evaluated at elaboration (not runtime); `generate if/case` selects hardware; `generate for` replicates instances
- **`genvar`** — special integer used only in generate-for loops; not a runtime signal
- **Procedural `for` vs. generate `for`** — procedural is inside `always` (replicates behavior); generate is at module level (replicates hardware instances, can instantiate modules)
- **`repeat`** — fixed-count loop; synthesizable if count is constant; index NOT accessible inside body
- **`while`/`do-while`/`forever`/`foreach`** — non-synthesizable; testbench only
- **Tasks** — no return value; can have time-control (`#`/`@`/`wait`); multiple outputs; both blocking and non-blocking allowed
- **Functions vs. Tasks** — functions: zero-time, ≥1 input, single return value, blocking only; tasks: time-control OK, optional args, multiple outputs
- **Half adder** — S = A⊕B, C = A·B; 2 inputs, no carry-in
- **Full adder** — S = A⊕B⊕Cin, Cout = majority(A,B,Cin); 3 inputs
- **Ripple Carry Adder** — N full adders chained; slow (carry ripples sequentially)
- **Carry Lookahead Adder (CLA)** — carry computed in parallel before FA operation; faster but more gates

## Important Details

### Generate Statements — Overview
```systemverilog
generate
  // generate body — evaluated at elaboration time
endgenerate
```
- Evaluated at **elaboration** (before simulation/synthesis), not at runtime
- Two types: **generate if/case** (select which hardware to build) and **generate for** (replicate hardware)
- Allowed inside generate: module instances, `always`/`initial` blocks, `assign`, net/variable declarations, parameter redefinitions, task/function definitions
- NOT allowed: port declarations, constant declarations, `specify` blocks

### Procedural `if/else` vs. Generate `if/else`
| Property | Procedural `if/else` | Generate `if/else` |
|---|---|---|
| Where | Inside `always`/`initial` | Module level |
| When evaluated | Runtime (creates MUX) | Elaboration (selects which hardware) |
| Result | Hardware MUX | One of N hardware configurations |
| Condition | Signal value | Parameter/constant |

### Generate `if/else` Example — Parameterized Operation
```systemverilog
module alu #(parameter OP_TYPE = 0)(
  input  logic [3:0] a, b,
  output logic [3:0] z);

  generate
    if      (OP_TYPE == 0) begin assign z = a + b;  end
    else if (OP_TYPE == 1) begin assign z = a - b;  end
    else if (OP_TYPE == 2) begin assign z = a ^ b;  end
    else                   begin assign z = a << 1; end
  endgenerate
endmodule
// OP_TYPE=0 → synthesizes an adder; OP_TYPE=1 → subtractor; etc.
// The unselected branches do not exist in the synthesized netlist
```

### `genvar` and Generate `for` Loop
```systemverilog
genvar i;           // declared outside or inside generate
generate
  for (i = 0; i < N; i = i + 1) begin : loop_label
    // hardware replicated N times — can instantiate modules here
    fulladder fa_inst(.a(A[i]), .b(B[i]), .cin(carry[i]), .cout(carry[i+1]), .sum(S[i]));
  end
endgenerate
```
- `genvar` is only valid at elaboration — it is NOT a runtime variable
- Can be declared inside or outside the `generate` region
- Loop must have a label (e.g., `begin : fa_loop`) when instantiating modules
- **Can instantiate submodules** — procedural `for` cannot

### Procedural `for` vs. Generate `for` Comparison
| Property | Procedural `for` | Generate `for` |
|---|---|---|
| Location | Inside `always`/`initial` | Module level |
| Index type | `int`, `integer`, `logic` | `genvar` |
| Can instantiate modules | NO | YES |
| Result | Unrolled behavior in one block | N separate hardware instances |
| Evaluated | Runtime (unrolled at synthesis) | Elaboration time |

### `repeat` Loop
```systemverilog
// Fixed-count loop — synthesizable if count is a constant
always_ff @(posedge clk) begin
  if (E == 0) q <= 1;
  else begin
    q_temp = d;
    repeat (E - 1) begin
      q_temp = q_temp * d;    // computes d^E
    end
    q <= q_temp;
  end
end
```
- Loop count must be a **constant** (or a signal with fixed value at synthesis)
- The iteration **index is not available** inside the body — unlike `for`
- Synthesizable when count is fixed; used to replicate a fixed operation

### `while` Loop
```systemverilog
// Condition at top; body may not execute if condition false immediately
while (condition) begin
  // body
end
```
- Generally **non-synthesizable** — synthesis can't determine iteration count
- Testbench only; can model waiting for a condition

### `do-while` Loop
```systemverilog
do begin
  // body executes at least once
end while (condition);
```
- Body executes **at least once** regardless of condition
- **Non-synthesizable** — testbench only

### `forever` Loop
```systemverilog
// Classic testbench clock generator
initial begin
  clock = 0;
  forever #10 clock = !clock;   // toggles every 10 time units
end
```
- **Never synthesizable** — infinite loop has no hardware equivalent
- Used in testbenches for clock generation and continuous stimulus

### `foreach` Loop
```systemverilog
logic [3:0] arr [0:7];   // unpacked array
foreach (arr[i]) begin
  arr[i] = i;            // control variable auto-declared
end
```
- Iterates through **unpacked array** dimensions automatically
- Auto-declares the control variable (no explicit declaration needed)
- **Non-synthesizable** — testbench and verification only

### Tasks
```systemverilog
task binary_to_gray(input logic [N-1:0] value);
  begin
    gray_value[N-1] = value[N-1];             // drives module-level output
    for (int i = N-1; i > 0; i = i - 1)
      gray_value[i-1] = value[i] ^ value[i-1];
  end
endtask
```
- **No return value** — communicates result via `output` port arguments or direct assignment to global signals
- Can contain **time-control** (`#`, `@`, `wait`) — unlike functions
- Can call other tasks and functions
- Supports both **blocking and non-blocking** assignments
- Multiple `output` arguments allowed

### Functions vs. Tasks — Summary
| Property | Function | Task |
|---|---|---|
| Return value | Single value (via `return`) | None (outputs via args) |
| Time-control (`#`/`@`) | NOT allowed | Allowed |
| Arguments | ≥1 input required | Optional (any direction) |
| Calls tasks | NO | YES |
| Blocking assignments | YES | YES |
| Non-blocking assignments | NO | YES |
| Simulation time | Zero time | Can consume time |
| Synthesizable | YES (combinational) | Depends (avoid time-control) |

---

## Adders

### 1-bit Half Adder
| A | B | C (carry) | S (sum) |
|---|---|---|---|
| 0 | 0 | 0 | 0 |
| 0 | 1 | 0 | 1 |
| 1 | 0 | 0 | 1 |
| 1 | 1 | 1 | 0 |

- **S = A ⊕ B** (XOR gate)
- **C = A · B** (AND gate)
- No carry-in input

### 1-bit Full Adder
| A | B | Cin | Cout | S |
|---|---|---|---|---|
| 0 | 0 | 0 | 0 | 0 |
| 0 | 0 | 1 | 0 | 1 |
| 0 | 1 | 0 | 0 | 1 |
| 0 | 1 | 1 | 1 | 0 |
| 1 | 0 | 0 | 0 | 1 |
| 1 | 0 | 1 | 1 | 0 |
| 1 | 1 | 0 | 1 | 0 |
| 1 | 1 | 1 | 1 | 1 |

- **S = A ⊕ B ⊕ Cin**
- **Cout = A·B + Cin·(A ⊕ B)**
- Synthesizes as: two XOR gates (S), AND/OR gates (Cout)

### Ripple Carry Adder (RCA)
- N full adders cascaded: Cout of stage i feeds Cin of stage i+1
- **Slow**: each FA must wait for carry from previous stage; carry propagates (ripples) through all N stages
- C[0] = CIN (external carry-in); C[N] = final carry-out
- Result = {C[N], S[N-1:0]}

```systemverilog
module ripple_carry_adder #(parameter N = 4)(
  input  logic [N-1:0] A, B,
  input  logic         CIN,
  output logic [N:0]   result);

  logic [N:0]   l_carry;
  logic [N-1:0] l_sum;

  assign l_carry[0] = CIN;

  genvar i;
  generate
    for (i = 0; i < N; i = i + 1) begin : fa_loop
      fulladder fa_inst(
        .a(A[i]),
        .b(B[i]),
        .cin(l_carry[i]),
        .sum(l_sum[i]),
        .cout(l_carry[i+1]));
    end
  endgenerate

  assign result = {l_carry[N], l_sum};
endmodule
// N=4 → synthesizes 4 full adder instances connected in a chain
```

### Carry Lookahead Adder (CLA)
- Same structure as RCA (N full adders) but carry for each FA is **computed before** the FA operation
- **Faster** than RCA (carry paths are parallel, not serial)
- **More logic gates** than RCA (carry lookahead logic block)
- Variants: Manchester, Kogge-Stone, Brent-Kung

**CLA Boolean Expressions:**
- Carry Generate: `G(i) = A[i] · B[i]` (carry generated at bit i regardless of Cin)
- Carry Propagate: `P(i) = A[i] + B[i]` (carry from below propagates through bit i)
- Carry Output: `C[i+1] = G[i] + P[i] · C[i]`

**Expanded carry expressions (eliminating chain dependency):**
```
C[1] = G[0] + P[0]·Cin
C[2] = G[1] + P[1]·G[0] + P[1]·P[0]·Cin
C[3] = G[2] + P[2]·G[1] + P[2]·P[1]·G[0] + P[2]·P[1]·P[0]·Cin
C[4] = G[3] + P[3]·G[2] + P[3]·P[2]·G[1] + P[3]·P[2]·P[1]·G[0]
            + P[3]·P[2]·P[1]·P[0]·Cin
```
All carries can be computed in **one level of logic** from the original inputs — no serial dependency.

**CLA Implementation Hint (HW5):**
```systemverilog
// Step 1: instantiate N full adders (cout unconnected — carry handled externally)
genvar i;
generate
  for (i = 0; i < N; i = i + 1) begin : fa_loop
    fulladder fa_inst(
      .a(A[i]), .b(B[i]),
      .cin(l_carry[i]),
      .sum(l_sum[i]),
      .cout());      // empty () = unconnected port
  end
endgenerate

// Step 2: compute G, P, and carry lookahead
assign l_carry[0] = CIN;
// G(i) = A[i] & B[i]   (& is .)
// P(i) = A[i] | B[i]   (| is +)
// C(i+1) = G(i) + P(i).C(i)
genvar j;
generate
  for (j = 0; j < N; j = j + 1) begin : carry_gen_loop
    // assign G[j] = A[j] & B[j];
    // assign P[j] = A[j] | B[j];
    // assign l_carry[j+1] = G[j] | (P[j] & l_carry[j]);
    // (continuous assign is allowed inside generate-for begin/end)
  end
endgenerate

assign result = {l_carry[N], l_sum};
```

## Study Questions
1. What is the difference between a procedural `if/else` (inside `always`) and a generate `if/else`? When is each evaluated?
2. Why can a generate `for` loop instantiate modules but a procedural `for` loop cannot?
3. What is a `genvar`? How does it differ from `int` or `integer`?
4. Which loop types are synthesizable? What constraint makes `for`/`repeat` synthesizable?
5. Why is `forever` non-synthesizable? Give the canonical testbench use case.
6. State three differences between a function and a task in SystemVerilog.
7. Write a full adder module. What are the Boolean expressions for S and Cout?
8. What is the key structural difference between a ripple carry adder and a carry lookahead adder? What are the trade-offs?
9. Write the expanded expression for C[3] in a CLA. Why does this eliminate the serial carry chain?
10. In the RCA generate-for code, what does `.cout()` (empty parentheses) mean?

## Common Pitfalls / Gotchas
- **Generate `if` condition must be a constant/parameter** — it is evaluated at elaboration; using a runtime signal causes a compile error.
- **`genvar` is elaboration-only** — you cannot read or write it at runtime in `always`/`assign`. Only use it as the loop variable in `generate for`.
- **Generate-for loop requires a label** — `begin : label_name` is mandatory when the loop body contains module instantiations.
- **`repeat` index is inaccessible** — unlike `for`, `repeat(N)` gives you no loop variable inside the body. Use `for` if you need the index.
- **`forever` without `#` in testbench causes infinite loop** — always pair `forever` with a time advance or event trigger.
- **`foreach` is non-synthesizable** — it looks synthesizable but is only for unpacked arrays; synthesis tools generally reject it.
- **Tasks can consume time; functions cannot** — putting a `#delay` inside a function is a syntax error. Move time-control to a task.
- **RCA is slow due to carry ripple** — for timing-critical designs, use CLA or a synthesis-inferred adder (let the tool choose).
- **CLA `cout` of full adder instances is left unconnected** — `.cout()` in the generate loop is intentional; carry is handled by the separate carry lookahead logic, not the FA's own cout.
- **CLA carry expansion** — each C[i+1] expression is one level of AND-OR logic, but grows in width with each bit. This is the area vs. speed trade-off vs. RCA.
- **`assign` inside generate-for is legal** — continuous assignments inside `begin : label end` of a generate loop are allowed and commonly used for CLA carry generation.
