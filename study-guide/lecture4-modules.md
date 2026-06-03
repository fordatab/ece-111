# Lecture 4: SystemVerilog Modules

## Overview
This lecture covers the complete anatomy of a SystemVerilog module: name, parameters, ports (direction, data type, width), local variables, concurrent statements, and sub-module instances. It then covers the SV 4-value logic set, hierarchical module design, all four port connection styles (positional, explicit named, dot-name, dot-star), and parameterized modules (parameter vs. localparam, defparam).

## Key Concepts
- **Module** — the fundamental building block of SV design; encapsulates logic
- **Port** — interface signal; direction: `input`/`output`/`inout`; type: `wire`/`reg`/`logic`
- **4-value logic** — `0`, `1`, `Z` (high-impedance), `X` (unknown/don't-care)
- **Tristate** — output driven to `Z` using `bufif1`/`bufif0`; synthesizable for FPGA I/O only
- **Hierarchical design** — parent module instantiates child modules
- **Module instantiation** — placing a child module inside a parent
- **Positional connection** — port mapping by declaration order
- **Explicit named connection** — `.port_name(signal_name)` — recommended
- **Dot-name connection** — `.port_name` — auto-connects to same-named local signal
- **Dot-star connection** — `.*` — auto-connects ALL ports to same-named locals
- **`parameter`** — runtime constant, externally overridable at instantiation
- **`localparam`** — runtime constant, set internally, cannot be overridden
- **`defparam`** — alternative syntax to override a parameter at instantiation time

## Important Details

### The 4-Value Logic Set
| Value | Meaning | Synthesizable? |
|---|---|---|
| `0` | Logic low | Yes |
| `1` | Logic high | Yes |
| `Z` | High-impedance (tristate / undriven) | Limited (FPGA I/O pads) |
| `X` | Unknown / uninitialized / contention | Simulation only |

- `X` is **never synthesized** — it appears in simulation when a signal has no driver or multiple conflicting drivers.
- `Z` represents a disconnected/floating node; useful for tri-state bus structures.

### Module Anatomy
```
module <name>
  #(<parameter list>)    // optional
  (<port list>);         // direction + type + width + name

  // 1. Local variable declarations
  // 2. Concurrent assignment statements (assign)
  // 3. Procedural blocks (always)
  // 4. Sub-module instantiations
endmodule
```

**Minimal module skeleton:**
```systemverilog
module adder
  #(parameter N = 8)
  (input  logic [N-1:0] a, b,
   output logic [N-1:0] sum,
   output logic         cout);

  assign {cout, sum} = a + b;
endmodule
```

### Port Directions
| Direction | Meaning | Default driver |
|---|---|---|
| `input` | Driven from outside; read inside | External |
| `output` | Driven inside; read outside | Internal |
| `inout` | Bidirectional | Either side |

### Port Data Types
| Type | Category | Description |
|---|---|---|
| `wire` | Net | 4-state; represents physical connection; driven by `assign` or module output |
| `reg` | Variable | 4-state; holds last assigned value; driven by `always`/`initial` |
| `logic` | Variable | 4-state; can be used as net OR variable; **best practice: use everywhere** |

**Port defaults if unspecified:**
- Direction → `input`
- Type → `wire`
- Width → 1 bit

### Tristate Buffers
```systemverilog
bufif1 b1(out, in, enable);  // out = in when enable=1, else Z
bufif0 b2(out, in, enable);  // out = in when enable=0, else Z
```
`assign out = enable ? in : 'z;`  — dataflow equivalent.  
**Only synthesizable at I/O pads in FPGA** — not for internal logic.

### Hierarchical Modules and Instantiation
A parent module includes child modules as instances. Each instance is a separate copy.

**Instantiation syntax:** `module_name instance_name (port_connections);`

```systemverilog
// Three child modules: reduction_and, reduction_or, mux_2to1
module toplevel_design(
  input  wire [7:0] operand1, operand2,
  input  wire       select,
  output wire       result
);
  wire c1, c2;

  reduction_and inst1(operand1, c1);          // positional
  reduction_or  inst2(operand2, c2);
  mux_2to1      inst3(c1, c2, select, result);
endmodule
```

### Port Connection Styles (4 types)

#### 1. Positional (Connect by Port Order)
Map signals by position matching the child module's port declaration order.
```systemverilog
reduction_and inst1(operand1, c1);  // operand1→port1(a), c1→port2(y)
```
- Advantage: concise
- Disadvantages: error-prone (wrong order), breaks if port list changes, hard to debug

#### 2. Explicit Named — RECOMMENDED
`.port_name(connected_signal)` — order doesn't matter.
```systemverilog
reduction_and inst1(
  .y(c1),
  .a(operand1)   // any order fine
);
```
- Unused ports can be left out or written as `.port_name()` (connected to nothing)
- Self-documenting; prevents wiring errors

#### 3. Dot-Name
Only write `.port_name` — SV infers connection to local signal of **same name and same width**.
```systemverilog
wire operand1;   // local signal must exist with exact same name
reduction_and inst1(.y(c1), .operand1);  // .operand1 infers .operand1(operand1)
```
- Can mix dot-name with explicit named
- Both parent and child must have port of same name and compatible type/width

#### 4. Dot-Star (`.*`)
Auto-connects ALL ports to local signals of matching names.
```systemverilog
circuit inst1(.*);
```
- Most concise but least explicit; risky if name mismatches go unnoticed

### N-bit ALU with Parameterized Instantiation (Full Example)
```systemverilog
// Child: ALU module
module alu
  #(parameter N=1)
  ( input  logic [N-1:0] opnd1, opnd2,
    input  logic [1:0]   operation,
    output logic [N-1:0] out
  );
  always @(opnd1 or opnd2 or operation)
    case(operation)
      2'b00: out = opnd1 + opnd2;
      2'b01: out = opnd1 - opnd2;
      2'b10: out = opnd1 & opnd2;
      2'b11: out = opnd1 | opnd2;
    endcase
endmodule

// Parent: registers ALU output on clock
module alu_top
  #(parameter N=1)
  ( input  logic clk, reset,
    input  logic [N-1:0] operand1, operand2,
    input  logic [1:0]   operation,
    output logic [N-1:0] result
  );
  logic [N-1:0] alu_out;

  alu #(.N(N)) alu_instance(   // parameter override inline
    .opnd1(operand1),
    .opnd2(operand2),
    .operation(operation),
    .out(alu_out)
  );

  always @(posedge clk or posedge reset)
    if (reset == 1) result = 0;
    else            result = alu_out;
endmodule
```

### Parameterized Modules
```systemverilog
module half_adder
  #(parameter N=1)   // N is externally overridable
  ( input  logic [N-1:0] a, b,
    output logic [N-1:0] sum );
  assign sum = a + b;
endmodule

// Instantiate with N=4
module top;
  input logic [3:0] in1, in2;
  output logic [3:0] sum;
  half_adder #(.N(4)) ha_instance(.a(in1), .b(in2), .sum(sum));
endmodule
```

**Parameter types:**
| Type | Description |
|---|---|
| `parameter` | Runtime constant; can be overridden externally at instantiation |
| `localparam` | Runtime constant; set internally; cannot be overridden externally |

**Syntax:**
```
parameter  data_type signedness size name = value_expression;
localparam data_type signedness size name = value_expression;
```

**Useful system function:** `$clog2(N)` — ceiling of log₂(N); used for bit-width calculations.

**`defparam` — alternative parameter override:**
```systemverilog
// Override before or after instantiation statement
defparam ha_instance.W = 4;
half_adder ha_instance(.a(in1), .b(in2), .c(sum));
defparam ha_instance.N = 4;   // can also appear after instantiation
```
- `defparam` order in file doesn't matter; does not require maintaining parameter order

## Examples

### Parameterized Module with localparam
```systemverilog
module example2;
  parameter         N  = 8;
  parameter integer Y  = 4;       // integer type
  parameter real    PI = 3.14;
  parameter string  NAME = "usb";
  localparam        P  = $clog2(N);   // derived; not overridable
  localparam [1:0]  STATE_IDLE = 2'b00,
                    STATE_REQ  = 2'b01,
                    STATE_ACK  = 2'b10,
                    STATE_GNT  = 2'b11;
endmodule
```

## Study Questions
1. What are the three port data types? Why is `logic` preferred over `wire` or `reg`?
2. List the four port connection styles. Which is recommended, and why?
3. What are the rules for dot-name connections? When can you NOT use dot-name?
4. What is the difference between `parameter` and `localparam`? Give an example where `localparam` is the right choice.
5. Given a child module with ports `a`, `b`, `y` — write the instantiation three ways: positional, explicit named, and dot-star.
6. What does `X` mean in simulation? Can it appear in synthesized hardware?
7. When is tristate (`Z`) synthesizable in FPGA? Where does it map physically?

## Common Pitfalls / Gotchas
- **`X` is simulation-only** — synthesis tools never produce an X value; seeing X at simulation time means an uninitialized or multiply-driven signal.
- **Positional connections break silently** when a port is added/reordered in the child module — explicit named connections are far safer.
- **Dot-name requires an exact name match in the parent scope** — if the parent doesn't have a declared wire/logic with the same name and width, it's a compile error.
- **`localparam` cannot be overridden** by `defparam` or `#()` syntax — use it for derived/internal constants that should never change per-instance.
- **`inout` port type must use `wire`** (or `logic` behaving as net) — you cannot use a variable/reg for `inout`.
- **Parameters default to `logic signed [31:0]`** if no type is specified; this can cause sign-extension surprises in width calculations.
