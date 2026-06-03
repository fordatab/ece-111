# Lecture 3: SystemVerilog Abstraction Levels

## Overview
This lecture defines the five abstraction levels for SystemVerilog modeling (Behavioral, Dataflow, Gate, Switch, RTL) and walks through all of them with a 2-to-1 MUX as the running example. For each level it covers syntax, primitives, and trade-offs. RTL is clarified as a combination of behavioral and dataflow — not a separate level — and is the synthesizable style used throughout ECE 111.

## Key Concepts
- **Abstraction** — hiding implementation details; higher = more detail hidden
- **Behavioral level** — describes WHAT the circuit does; uses `always`/`initial`, `if/else`, `case`
- **Dataflow level** — describes HOW data flows; uses continuous `assign` statements
- **Gate level** — describes circuit as logic gate primitives (and, or, nand, xor…)
- **Switch level** — describes circuit as MOSFET transistors; slowest, most accurate; NOT used for FPGA
- **RTL (Register Transfer Level)** — behavioral + dataflow combined; cycle-accurate; always synthesizable
- **Transport delay** — input-to-output propagation delay modeled with `#n` in gate instantiation
- **`timescale`** directive — sets simulation time unit and precision

## Important Details

### The 5 Abstraction Levels
| Level | Description | Speed | Accuracy |
|---|---|---|---|
| Behavioral | always/initial blocks, if/case | Fastest sim | Lower (no timing) |
| Dataflow | assign statements | Fast sim | Medium |
| Gate | Logic gate primitives | Slower | High |
| Switch | MOS transistors | Slowest | Highest |
| RTL | behavioral + dataflow | Fast sim | Cycle-accurate, always synthesizable |

### Combinational vs. Sequential (quick recap)
- **Combinational**: output depends only on current inputs (no memory)
- **Sequential**: output depends on current inputs AND past state (has memory/flip-flops)

### Behavioral Level Modeling
Uses `always` and `initial` procedural blocks with sequential statements:
```systemverilog
// 2-to-1 MUX: if/else style
module mux_2x1_behavioral(input in0, in1, sel, output logic out);
  always @(in0 or in1 or sel)  // sensitivity list
    if (sel == 0) out = in0;
    else out = in1;
endmodule

// 2-to-1 MUX: case style
always @(in0 or in1 or sel)
  case(sel)
    0: out = in0;
    1: out = in1;
  endcase
```

**Synthesizable behavioral constructs:** `always`, `if/else`, `case`, `for`, `begin/end`, blocking/non-blocking assignments  
**Non-synthesizable:** `initial`, `#delay`, `$display`, `fork/join`

### Dataflow Level Modeling
Uses `assign` (continuous assignment) — always active, re-evaluates when RHS changes:
```systemverilog
// 2-to-1 MUX dataflow
module mux_2x1_dataflow(input in0, in1, sel, output out);
  assign out = (!sel && in0) || (sel && in1);
endmodule
```
- RHS is a Boolean expression; can use arithmetic, reduction, conditional operators
- `assign` cannot be placed inside `always`/`initial` blocks

### Gate Level Modeling
Uses built-in gate primitives — instantiated with `gate_type [name] (outputs, inputs...)`:

| Primitive | Function |
|---|---|
| `and`, `or`, `nand`, `nor`, `xor`, `xnor` | Logic gates (first port = output) |
| `buf`, `not` | Buffer / inverter |
| `bufif1`, `notif1` | Tri-state buffer/inverter, active-high enable |
| `bufif0`, `notif0` | Tri-state buffer/inverter, active-low enable |

```systemverilog
// 2-to-1 MUX gate level
module mux_2x1_gatelevel(input in0, in1, sel, output out);
  wire nsel, w0, w1;
  not  g0(nsel, sel);
  and  g1(w0, in0, nsel);
  and  g2(w1, in1, sel);
  or   g3(out, w0, w1);
endmodule
```

**Gate delay syntax:** `#(rise_delay, fall_delay, turn_off_delay)`
```systemverilog
and #(2, 3)    g1(out, a, b);   // rise=2, fall=3
and #(2, 3, 4) g2(out, a, b);   // + turn-off=4 (for tristate)
```

**Transport delay:** `#10` is input-to-output delay.  
**`timescale` directive:** `\`timescale 1ns/1ns` — sets time unit / precision. Default is unit-less.

### Switch Level Modeling
Design is implemented using transistors, switches, and storage nodes.
- **Slowest to simulate**, most accurate
- **NOT used in FPGA flows**
- Only digital (not analog) systems can be modeled; simulator approximations apply

**Switch Primitive Types:**
| Category | Primitives |
|---|---|
| Ideal MOS | `pmos`, `nmos`, `cmos` |
| Resistive MOS (signal strength decreases) | `rpmos`, `rnmos`, `rcmos` |
| Ideal Bidirectional | `tran`, `tranif0`, `tranif1` |
| Resistive Bidirectional | `rtran`, `rtanif0`, `rtranif1` |
| Power / Ground nets | `supply1`, `supply0` |
| Weak pull | `pullup`, `pulldown` |

Resistive primitives start with **r** — signal strength degrades when passing through them.

**nmos/pmos/cmos syntax:**
```
nmos <name> (out, in, ncontrol);
pmos <name> (out, in, pcontrol);
cmos <name> (out, in, ncontrol);   // nmos-control = n, pmos-control = p (complementary)
```

**nMOS behavior:** control=1 → switch ON (conducts); control=0 → switch OFF (Z)  
**pMOS behavior:** control=0 → switch ON; control=1 → switch OFF

**MUX switch level example:**
```systemverilog
module mux_2x1_switchlevel(input in0, in1, sel, output out);
  wire w;
  inv  G1(w, sel);          // inverter: sw model
  cmos C1(out, in0, w, sel);  // sel=0: w=1 → C1 ON
  cmos C2(out, in1, sel, w);  // sel=1: w=0 → C2 ON
endmodule

// Inverter using switch primitives
module inv(output out, input in);
  supply1 pwr;
  supply0 gnd;
  pmos (out, pwr, in);   // pMOS pull-up
  nmos (out, gnd, in);   // nMOS pull-down
endmodule
```

### Register Transfer Level (RTL) Modeling
RTL is **not a separate abstraction level** — it combines behavioral and dataflow:
- **Register**: storage elements (flip-flops, latches)
- **Transfer**: data movement between I/O and registers via combinational logic
- **Level**: abstraction modeled in HDL

Properties:
- **Cycle-accurate**: correct per clock cycle
- **Always synthesizable** — the primary style for ECE 111
- Simulates faster than gate/switch level
- Primary constructs: `assign` (dataflow) + `always` (behavioral)

### Full Adder Across Three Levels
```systemverilog
// Behavioral
module fulladder_behavioral(input logic a, b, cin, output logic sum, cout);
  assign {cout, sum} = a + b + cin;
endmodule

// Dataflow
module fulladder_dataflow(input logic a, b, cin, output logic sum, cout);
  logic p, q;
  assign p = a ^ b;
  assign q = a & b;
  assign sum = p ^ cin;
  assign cout = q || (p && cin);
endmodule

// Gate level
module fulladder_gatelevel(input logic a, b, cin, output logic sum, cout);
  wire w0, w1, w2;
  xor x0(w0, b, a);
  and a0(w1, b, a);
  and a1(w2, w0, cin);
  or  r0(cout, w2, w1);
  xor x1(sum, w0, cin);
endmodule
```

## Examples

### MUX Simulation Trace (switch level, ModelSim)
```
time=0,   in=00 sel=0 out=0
time=150, in=01 sel=0 out=1   ← in0 propagates (sel=0)
time=200, in=10 sel=0 out=0
time=250, in=00 sel=1 out=0
time=350, in=10 sel=1 out=1   ← in1 propagates (sel=1)
```

## Study Questions
1. What are the five abstraction levels? Order them from fastest to slowest simulation.
2. Why is RTL not a "separate" abstraction level? What two styles does it combine?
3. Write a 2-to-1 MUX using all three synthesizable levels (behavioral, dataflow, gate).
4. What is the difference between `bufif1` and `buf`? When would you use a tristate buffer?
5. Which abstraction level is produced immediately after the "Translation" step in ASIC logic synthesis? (Answer: Gate level — synthesis maps RTL to a gate-level netlist)
6. What is a transport delay, and how is it specified? What `timescale` directive sets 1 ns resolution?
7. Why is switch-level modeling not used in FPGA design flows?

## Common Pitfalls / Gotchas
- **RTL is NOT a 5th level** distinct from behavioral/dataflow — it is their synthesizable combination.
- **`initial` blocks are NOT synthesizable** — simulation only; never use in RTL design code.
- **Gate primitive port order**: first port is always the output(s), then inputs. Getting this backwards silently compiles but produces wrong logic.
- **Switch-level is slowest, not fastest** — counterintuitive since it's the lowest level, but more detail = more computation per simulation step.
- **Transport delay `#n`** applies to the entire gate — it is input-to-output delay, not a `timescale` multiplier.
- After ASIC "Translation" step → **Gate level** (GTECH), NOT behavioral.
