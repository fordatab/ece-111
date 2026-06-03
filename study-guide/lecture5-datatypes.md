# Lecture 5: SystemVerilog Data Types, Continuous Assignment, and Conditional Operators

## Overview
This lecture covers the full SystemVerilog data type system (data kind vs. data type, 2-state vs. 4-state, net types, variable types), the rules for continuous `assign` statements (syntax, concurrency, multiple-driver errors, synthesis implications), and the conditional (ternary) operator `?:` — including how its false branch determines whether synthesis infers a MUX or a tristate buffer.

## Key Concepts
- **Data kind** — usage: `net` (connection-based, continuously driven) or `variable` (storage-based, holds last value)
- **Data type** — value range: 2-state (0, 1) or 4-state (0, 1, X, Z)
- **`wire`** — data kind (net); most common net type
- **`logic`** — data type; can behave as net or variable depending on context; **use everywhere in design code**
- **`reg`** — data type; variable; LHS of always blocks only
- **Continuous assignment** — `assign lhs = rhs;` — re-evaluates whenever RHS changes; models combinational logic
- **Ternary/conditional operator** — `cond ? true_expr : false_expr`; hardware MUX (or tristate if false = `'bz`)
- **Multiple-driver error** — synthesis error when same net driven by more than one `assign` or from both `assign` and `always`

## Important Details

### Data Kind vs. Data Type
```
Data → Data Kind → Nets:      wire, wor, wand, tri, trior, triand, tri0, supply0/1, ...
     → Data Kind → Variables: var (logic, reg, bit, ...)
     → Data Type → 4-State:   reg, logic
     → Data Type → 2-State:   bit, byte, shortint, int, longint
     → Data Type → Real:      real, shortreal, realtime (NOT synthesizable)
```

**Syntax:** `<data_kind> <data_type> <name>`  
Example: `var logic carry_out;` or `wire logic [2:0] sum;`

### Net Types
A **net** represents a physical wire — continuously driven, value comes from driver(s). Does not store value.

| Net Type | Multi-driver resolution |
|---|---|
| `wire` / `tri` | Conflict → X |
| `wand` / `triand` | Wired-AND of all drivers |
| `wor` / `trior` | Wired-OR of all drivers |
| `tri0` | Resolves to 0 when no driver |
| `supply0` / `supply1` | Constant 0 / constant 1 |

**Key:** Driving a `wire` from two `assign` statements → synthesis error. Use `wand` if wired-AND behavior is desired.

### Variables
A **variable** holds the last assigned value until the next assignment (simulation storage; not necessarily actual silicon).

- `reg` default value = **X**
- Synthesizable variables: `logic`, `reg`, `bit`, `byte`, `integer`, `shortint`, `int`, `longint`
- Non-synthesizable: `real`, `shortreal`, `time`, `realtime` (testbench only)

### Complete Data Type Reference Table
| Type | State | Size | Sign | Synthesizable |
|---|---|---|---|---|
| `reg` | 4-state | user-defined | unsigned | Yes |
| `logic` | 4-state | user-defined | unsigned | Yes |
| `bit` | 2-state | user-defined | unsigned | Yes |
| `byte` | 2-state | 8-bit | signed | Yes |
| `integer` | 4-state | 32-bit | signed | Yes |
| `shortint` | 2-state | 16-bit | signed | Yes |
| `int` | 2-state | 32-bit | signed | Yes |
| `longint` | 2-state | 64-bit | signed | Yes |
| `real` | 2-state | — | — | **No** |
| `shortreal` | 2-state | — | — | **No** |
| `realtime` / `time` | — | 64-bit | — | **No** |

### Avoid 2-State Types in RTL Design
- **2-state hides design bugs** — X/Z values collapse to 0, masking uninitialized signals
- **Sim/synth mismatch**: synthesis treats 2-state as 4-state reg; simulation treats as 2-state → different power-up behavior
- **Exception**: use `int` (2-state) for loop iterator variables where X/Z are irrelevant

### `wire` vs. `reg` vs. `logic` — The Rules

| | `wire` | `reg` | `logic` |
|---|---|---|---|
| LHS of `assign` | YES | NO (Verilog); OK via logic in SV | YES |
| LHS of `always`/`initial` (`=`, `<=`) | NO | YES | YES |
| As `input` port | YES | NO | YES (infers net) |
| As `output` port | YES | YES | YES |
| As `inout` port | YES | NO | YES (infers net) |

**Rule of thumb**: Use `logic` for everything in SystemVerilog design code. The compiler infers whether it acts as a net or variable from context.

### Logic Inference Rules
- `logic` on `input` or `inout` port → inferred as **net** (`wire logic`)
- `logic` on `output` port → inferred as **variable** (`var logic`)
- `logic` in internal signal declaration (without `wire`) → inferred as **variable**
- `wire logic` → explicitly a net of logic type

### Continuous Assignment (`assign`)
**Syntax:** `assign #(delay) target = expression;`
- Drives RHS expression onto LHS net/variable continuously
- Re-evaluates automatically whenever any RHS signal changes
- Synthesis **ignores the `#delay`** — always synthesizes as zero-delay
- Verilog: LHS must be a net; **SystemVerilog: LHS can be net or variable**
- Two forms:
  - **Explicit:** `assign sum = a + b;`
  - **Implicit:** `wire [2:0] sum = a + b;` (inline net declaration with assignment)

**What can appear on LHS:**
- Scalar or vector net/variable (packed arrays)
- If LHS narrower than RHS: MSBs of RHS **truncated**
- If LHS wider than RHS: MSBs of LHS **zero-extended**
- **Cannot** be unpacked array

**What can appear on RHS:**
- Any expression: nets, variables, function calls, concatenation, bit/part selects

**Concurrency:** Multiple `assign` statements in a module all execute concurrently — order is irrelevant.

**Multiple-driver errors (synthesis):**
```systemverilog
// ERROR: two assign statements driving same wire 'c'
assign c = a ^ b;
assign c = b | q;

// ERROR: c driven from both assign and always block
assign c = a ^ b;
always @(a, b) c = a + b;
```

**Cannot** use `assign` inside `always` or `initial` blocks:
```systemverilog
always @(a, b)
  assign sum = a + b;  // ILLEGAL
```

**Behavioral equivalent** — `always` block that behaves like continuous assign:
```systemverilog
always @(a or b) sum = a + b;   // same as: assign sum = a + b;
```

**Synthesis implication of RHS indexing:**
```systemverilog
assign out = address[select];  // variable index → synthesizes a MUX
assign out = address[1];       // constant index → synthesizes just a wire
```

### Conditional (Ternary) Operator `?:`
**Syntax:** `condition ? true_expression : false_expression`

- Equivalent to `if/else` in hardware behavior
- Synthesizes as a **MUX** (generally)
- Can appear in `assign` or inside `always`
- Also known as the **ternary operator**

**When condition evaluates to X:** bit-by-bit comparison of both branches:
- Both bits same (0 or 1) → that value returned
- Bits differ or either is X/Z → **X** returned for that bit

**MUX vs. tristate — determined by the false branch value:**
```systemverilog
// FALSE branch = 'bz → synthesizes TRISTATE BUFFER
assign result = enable ? (op1 + op2) : 4'bz;

// FALSE branch = 'b0 → synthesizes MUX
assign result = enable ? (op1 + op2) : 4'b0;
```

**Conditional operator evaluation example:**
```
assign mux_out = (sel & mode) ? a : b;

sel=1, mode=1 → condition True(1) → mux_out = a = 4'b0101
sel=0, mode=1 → condition False(0) → mux_out = b = 4'b1110
sel=1, mode=x → condition Unknown(x) → bit-by-bit → mux_out = 4'bx1xx
```

## Examples

### Half Adder with Multiple Concurrent Assign Statements
```systemverilog
module half_adder(input logic a, b, output logic sum, cout);
  assign sum  = a ^ b;   // XOR
  assign cout = a & b;   // AND
endmodule
// Both assign statements run concurrently; order does not matter
```

### MUX Using Tristate Buffers (multi-driver circuit)
```systemverilog
module tristate(input logic [3:0] a, input logic en, output tri [3:0] y);
  assign y = en ? a : 4'bz;
endmodule

module mux_2_to_1(input logic [3:0] din0, din1, input logic sel,
                  output tri [3:0] dout);
  tristate t0(din0, ~sel, dout);   // sel=0 → t0 ON; t1 OFF
  tristate t1(din1,  sel, dout);   // sel=1 → t1 ON; t0 OFF
endmodule
```

### Nets and Variables Inference Code Example
```systemverilog
module top(
  input       in1,        // 4-state net (wire inferred)
  input logic in2,        // 4-state net (logic on input → wire logic)
  input bit   in3,        // 2-state variable
  output      out1,       // 4-state net (wire inferred)
  output logic out2,      // 4-state variable (logic on output → var logic)
  output reg  out4        // 4-state variable
);
  bit   fault;            // 2-state variable
  logic d1;               // 4-state variable
  logic [3:0] d2;         // 4-state variable
  wire [2:0]  w1;         // 4-state net
  wire logic [2:0] w2;    // explicit 4-state net
  var [3:0]   d3;         // variable, infers logic
endmodule
```

## Study Questions
1. What is the difference between data **kind** and data **type**? Give one example of each.
2. What net type resolves multiple drivers using a wired-AND? When would you use it instead of `wire`?
3. Explain the rule: `wire` on LHS of `assign` is legal, but `reg` is not. How does `logic` simplify this?
4. Why should you avoid 2-state data types (`bit`, `int`, etc.) in RTL design code?
5. When does a continuous `assign` using a conditional operator synthesize as a tristate buffer vs. a MUX?
6. If `a = 3'b101` and `b = 3'b1z0`, what is the result of `~b`, `a & b`, `&b`, and `b << 2`?
7. What synthesis error occurs when the same `logic` signal is driven by both an `assign` and an `always` block?

## Common Pitfalls / Gotchas
- **`wire` is a data KIND, not a data type** — `logic` is the data type. `wire logic` uses both together.
- **Declaring `reg` does NOT create a hardware register** — the name is misleading; it just means "variable" in the language. A register is inferred from an `always @(posedge clk)` block.
- **`assign` inside `always` is ILLEGAL** — you can get the same behavior by using a blocking assignment (`=`) inside `always @(*)`.
- **`assign` delay (`#2`) is ignored by synthesis** — never rely on it for circuit behavior.
- **Single net driven by two `assign` statements is a synthesis error** (with `wire`) — it is NOT silently resolved; use `wand`/`wor` or redesign.
- **`?:` false branch of `'bz` → tristate buffer; false branch of `'b0` → MUX** — this distinction controls what hardware is synthesized.
- **Variable index in RHS array reference → MUX** — `address[select]` generates a multiplexer; `address[1]` is just a wire.
- **2-state `int` is the only acceptable 2-state type in design code** — only as a for-loop iterator where X/Z cannot occur.
