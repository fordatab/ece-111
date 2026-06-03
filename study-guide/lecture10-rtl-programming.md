# Lecture 10: RTL Programming Statements I — if/else, case, for, Functions

## Overview
This lecture covers the RTL statement taxonomy (decision, looping, jump), the synthesis rules for `if/else` and `case` variants (including `casez`, `casex`, `priority`, `unique`), synthesizable `for` loops and the `$clog2` system function, and SystemVerilog functions (static vs. automatic, return styles, void functions). Culminates in a Binary-to-Gray code function design example.

## Key Concepts
- **RTL decision statements** — `if/else`, `case`/`casez`/`casex`, `generate if/case` — select hardware paths
- **RTL looping** — `for`, `repeat`, `generate for` = synthesizable; `while`/`do-while`/`foreach`/`forever` = testbench only
- **RTL jump** — `continue`/`break` = synthesizable; `disable` = non-synthesizable
- **`if/else` → MUX** — missing `else` infers latch; logical vs. bitwise operator hazard in conditions
- **`case` uses `===` equality** — exact 4-state match (X/Z literal matching); implied break; incomplete case → latch
- **`casez`** — z/Z/? treated as don't care in pattern; `casex` — x/X/z/Z/? treated as don't care
- **`priority`/`unique` modifiers** — `priority` allows overlap, first match wins; `unique` requires no overlap, enables parallel decode
- **`for` loop synthesis** — unrolled at elaboration; iteration count must be fixed; index must be `reg`/`logic`/`int`
- **`$clog2(N)`** — ceiling of log₂(N); used to size output buses
- **Functions** — synthesize to combinational logic; zero-time execution; static (default) vs. automatic (fresh stack)
- **Tasks** — can contain time-control; multiple outputs; testbench and design use

## Important Details

### RTL Statement Taxonomy
| Category | Synthesizable | Non-Synthesizable (TB Only) |
|---|---|---|
| Decision | `if/else`, `case`, `casez`, `casex`, `generate if/case` | — |
| Looping | `for`, `repeat`, `generate for` | `while`, `do-while`, `foreach`, `forever` |
| Jump | `continue`, `break` | `disable` |

### `if/else` — Synthesis Rules
```systemverilog
// Synthesizes as a MUX
always @(a, b, sel) begin
  if (sel == 1) y = a & b;
  else          y = a | b;
end

// Missing else → LATCH inferred (y must hold when none of the conditions match)
always_comb begin
  if (sel) y = a;   // no else → latch on y
end
// FIX: add else y = <default>;
```
- `if` condition: True = `'1'`; False = `'0'`, `'X'`, or `'Z'`
- **Logical vs. bitwise hazard**: for vector conditions use logical (`&&`, `||`) not bitwise (`&`, `|`):
  - `if (a & b)` — bitwise AND of all bits, then truth-test → may give unexpected result
  - `if (a && b)` — logical AND, evaluates each operand as true/false → correct intent

### `case` Statement
```systemverilog
case (sel)
  2'b00: out = a;
  2'b01: out = b;
  2'b10: out = c;
  default: out = 'x;   // covers 2'b11 and any X/Z values
endcase
```
- Uses **`===`** (case equality): X and Z in the expression match X and Z in the case label literally
- **Implied break** — only matching branch executes; no fall-through
- **Incomplete case** → latch inferred; `default` prevents this
- In `always_comb`: incomplete case → **synthesis ERROR** (not just a warning)

### `casez` — Don't-Care on Z/?
```systemverilog
// Priority encoder: ? = wildcard don't care
priority casez (irq)
  8'b1???????: highest_pri = 4'h8;
  8'b01??????: highest_pri = 4'h7;
  8'b001?????: highest_pri = 4'h6;
  8'b0001????: highest_pri = 4'h5;
  8'b00001???: highest_pri = 4'h4;
  8'b000001??: highest_pri = 4'h3;
  8'b0000001?: highest_pri = 4'h2;
  8'b00000001: highest_pri = 4'h1;
  default:     highest_pri = 4'h0;
endpriority
```
- `z`, `Z`, and `?` in **case labels** are don't cares (match either 0 or 1)
- Overlapping patterns: **first match wins**
- Use `?` (preferred alias for `z` in patterns) for readability

### `casex` — Don't-Care on X/Z/?
- `x`, `X`, `z`, `Z`, and `?` in case labels are all don't cares
- More aggressive: also ignores X values in expression — **avoid in synthesis** (masks uninitialized signal bugs)
- Prefer `casez` over `casex` for RTL

### Case Modifiers: `priority` and `unique`
| Modifier | Behavior | Synthesis hint | Simulation check |
|---|---|---|---|
| `priority` | First matching branch taken; unlisted → don't cares | Can simplify logic (priority encoder) | Warns if no branch matches |
| `unique` | Exactly one branch matches; all values covered, no overlap | Enables parallel decode (`parallel_case`) | Error if 0 or >1 branches match |

```systemverilog
// unique case: all 4 combinations covered, non-overlapping → parallel decode
unique case ({a, b})
  2'b00: y = 0;
  2'b01: y = 1;
  2'b10: y = 2;
  2'b11: y = 3;
endcase
```

### `for` Loop — Synthesis by Unrolling
```systemverilog
// 8-bit shift register using for loop
always_ff @(posedge clk) begin
  q[0] <= din;
  for (int i = 0; i < 7; i = i + 1) begin
    q[i+1] <= q[i];
  end
end
// Elaboration unrolls to 8 separate non-blocking assignments → 8-FF shift register
```
- **Must have fixed iteration count** — loop bound cannot depend on runtime signal
- Loop index variable: use `int` (inside `always`/`initial`), `integer`, or `logic`; `genvar` is for generate-for only
- Used inside `always`/`initial` blocks (not at module level — use `generate for` there)

### `$clog2(N)` System Function
- Returns ⌈log₂(N)⌉ — ceiling of base-2 logarithm
- Used to automatically size output buses:
```systemverilog
module count_ones #(parameter SIZE = 4)(
  input  logic [SIZE-1:0]        bitstream,
  output logic [$clog2(SIZE):0]  countones);  // enough bits to hold max count
  always_comb begin
    countones = 0;
    for (int index = 0; index < SIZE; index++)
      countones = countones + bitstream[index];
  end
endmodule
// SIZE=4 → $clog2(4)=2 → output is 3 bits wide (can hold 0–4)
```

### Functions — Combinational Logic
```systemverilog
// Syntax
function [automatic] <return_type> <name>(<port_list>);
  begin
    // body
  end
endfunction
```
- Synthesizes to **combinational logic** — executes in zero simulation time
- No `#`, `@`, or `wait` inside a function (no time-control)
- Must have **at least one input**
- **Return styles**:
  1. `return <expr>;` — explicit return
  2. Assign to implicit variable with same name as function: `my_func = value;`
- **Static (default)**: single copy of local variables — shared across all calls; retains state between calls
- **Automatic**: fresh local storage allocated on each call — required for recursive functions
- **Void function**: no return value; result passed via `output` argument

```systemverilog
// Static function example (default)
function logic [3:0] add4(input logic [3:0] a, b);
  return a + b;
endfunction

// Automatic function (for recursion or reentrant calls)
function automatic integer factorial(input integer n);
  if (n <= 1) return 1;
  else return n * factorial(n-1);
endfunction
```

### Binary to Gray Code — Function Implementation
```
Formula: G[N-1] = B[N-1]
         G[i]   = B[i] XOR B[i-1]   for i = N-2 down to 0
```
```systemverilog
function automatic logic [N-1:0] binary_to_gray(input logic [N-1:0] value);
  begin
    binary_to_gray[N-1] = value[N-1];          // MSB unchanged
    for (int i = N-1; i > 0; i = i - 1)
      binary_to_gray[i-1] = value[i] ^ value[i-1];  // XOR adjacent bits
  end
endfunction
```

## Study Questions
1. Which looping constructs are synthesizable? Which are testbench-only? Why is `forever` never synthesizable?
2. When does `if/else` infer a latch vs. a MUX? How do you prevent the latch?
3. What equality operator does `case` use internally? How does this differ from `==`?
4. What is the difference between `casez` and `casex`? Why is `casex` discouraged in RTL?
5. What do the `priority` and `unique` modifiers do in simulation vs. synthesis?
6. Write a 4-bit priority encoder using `priority casez`. What happens if no input bit is set?
7. What is `$clog2(8)`? `$clog2(9)`? How does it size the output of a `count_ones` module with SIZE=16?
8. What are the three differences between a `static` and `automatic` function? When must you use `automatic`?
9. Implement Binary-to-Gray conversion as a function for an 8-bit input.

## Common Pitfalls / Gotchas
- **Missing `else` → latch** — in `always_comb`, incomplete `if` (no `else`) synthesizes a latch and raises an error. Always cover all branches.
- **Bitwise vs. logical operator in condition** — `if (a & b)` on vectors ANDs all bits then tests truth; `if (a && b)` tests each as boolean. Use `&&`/`||` in conditions.
- **`case` uses `===` not `==`** — X and Z in case labels match literally; in `==`, any X/Z comparison yields X.
- **`casex` masks X values** — X in the expression is treated as don't care, hiding uninitialized signals. Avoid in RTL; prefer `casez`.
- **`for` loop must have fixed bounds** — if the loop count depends on a signal that varies at runtime, it is not synthesizable.
- **`int` loop index is 2-state** — X/Z collapses to 0; this is acceptable for loop iterators but not for design signals.
- **`$clog2` at elaboration** — it is a compile-time constant function; safe to use for parameter/bus sizing.
- **Static function retains state** — calling a static function twice in the same simulation may see leftover values from the previous call. Use `automatic` if state must be fresh.
- **Void function has no return** — result communicated via `output` port argument, not a `return` expression.
- **Functions cannot call tasks** — tasks may contain time-control which is illegal inside a function.
