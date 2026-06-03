# Lecture 1: Introduction

## Overview
ECE 111 (Advanced Digital Design Project, Prof. Yatish Turakhia, Spring 2026) opens by motivating why digital design matters — Moore's Law is ending, so performance gains must come from better circuit design rather than transistor scaling. The lecture introduces the HDL-based design flow, compares VHDL and SystemVerilog, and reviews the prerequisite digital design concepts students must already know.

## Key Concepts
- **Digital design** — the discipline of designing digital circuits (logic, registers, FSMs) that form chips
- **HDL (Hardware Description Language)** — language for describing circuit behavior (VHDL, SystemVerilog)
- **HVL (Hardware Verification Language)** — language for verifying circuit correctness
- **Synthesis** — automated tool flow that converts HDL → gate-level → transistor-level layout
- **Simulator** — software that mimics HDL circuit behavior and generates waveforms
- **ASIC** — Application Specific Integrated Circuit: fixed-function chip designed for one task
- **FPGA** — Field Programmable Gate Array: reconfigurable pre-fabricated device
- **SoC** — System-On-Chip: heterogeneous components (CPU, GPU, memory, I/O) on one die
- **Netlist** — directed graph where vertices = components, edges = interconnections
- **RTL** — Register Transfer Level: the abstraction level ECE 111 focuses on

## Important Details

### Why Digital Design Is Hard
- Hardware has a **clock**: influences latency and throughput (no equivalent in software)
- All hardware operates in **parallel** (unlike sequential software)
- Must optimize three competing resources: **Area**, **Speed**, **Power**
- End of Dennard scaling → transistors smaller but power/mm² rising; can't just shrink to go faster
- Solution: design better circuits at the RTL/logic level

### The Computing Stack (ECE 111 position)
| Layer | Careers | Courses |
|---|---|---|
| Application Software | Software Engineer | CSE 15L, 100, … |
| Architecture | Computer Architect | CSE 30, 141, … |
| **Logic** | **RTL / FPGA / ASIC Engineer** | **ECE 25, 111, 260A** |
| Digital Circuits | Standard Cell / Backend | ECE 108, 165, … |
| Analog / Devices / Physics | … | … |

### Manual vs. HDL-Based Chip Design
**Manual (5 steps):**
1. Draw gate-level schematics
2. Pre-layout circuit simulation
3. Draw transistor-level layout
4. Post-layout simulation
5. Send layout to foundry for fabrication

**HDL-based flow:**
- Write SystemVerilog HDL → **Logic Synthesis** → Gate-level netlist → **Physical Synthesis** → Transistor-level layout
- **Logic simulators** verify HDL before manufacturing

### High-Level Synthesis (HLS)
- Aims to convert C/C++/SystemC → Verilog/VHDL automatically
- HLS tools produce less efficient circuits than manually written RTL; digital design is **hard to automate**

### VHDL vs. SystemVerilog
| | VHDL | SystemVerilog |
|---|---|---|
| Style | Verbose, non-C-like syntax | Concise, C-like |
| Typing | Strongly typed | Not strongly typed; user-defined types |
| Verification | OOP-based verification **not** supported | Unified design + verification language; OOP supported |
| Origin | US DoD, 1981; IEEE 1987 | Verilog 1984 → SV 2005 → IEEE 1800-2009/2012 |

### SystemVerilog Constructs Hierarchy
- **Verilog-1995 (core HDL)**: modules, parameters, always/assign, wire/reg, begin-end, if-else, for/while
- **Verilog-2001 additions**: generate, localparam, signed types, multi-dimensional arrays
- **SystemVerilog additions (synthesizable)**: interfaces, packed arrays, enum, typedef, struct/union, unique/priority case, ++/-- operators
- **SystemVerilog HVL (non-synthesizable)**: assertions, classes, dynamic arrays, mailboxes — ECE 111 does not use these

### VHDL/SV Example: 4-bit down counter with synchronous set
```systemverilog
module counter (
  input logic clock, S,
  output logic [3:0] Q
);
logic [3:0] tmp;
always @(posedge clock)
begin
  if (S)
    tmp = 4'b1111;
  else (S)
    tmp = tmp - 1;
  end
  assign Q = tmp;
end
endmodule
```

### Computing Platform Landscape
| Platform | Key Property | Examples |
|---|---|---|
| CPU | Fixed logic, runs any instruction set, high programmability | Intel Core i9, Qualcomm Snapdragon |
| GPU | CPU-like but specialized for graphics/AI | NVIDIA Ampere A100 |
| FPGA | Reconfigurable hardware logic | AMD/Xilinx Virtex, Intel/Altera Arria 10 |
| ASIC | Fixed-function, most efficient | Google TPU, Apple M-series |

SystemVerilog is used to design **both** ASICs and FPGAs.

### Prerequisite Concepts (from ECE 25 / CSE 140)
- Number systems (binary, hex, two's complement) — e.g., (143)₁₀ = (1000\_1111)₂
- Boolean algebra (truth tables, De Morgan's: A'B' ≠ (A+B)'; (AB)' = A'+B')
- Two-level and multi-level logic optimization (K-maps, prime implicants)
- Combinational circuits: encoders, decoders, multiplexers, adders, subtractors
- Sequential circuits: S-R latch, D flip-flop (latch = level-sensitive; FF = edge-sensitive)
- Sequential circuit design: state machines, state tables, state assignments

### Course Objectives
1. Design synthesizable hardware using SystemVerilog (combinational, sequential, FSMs, RTL)
2. Use CAD tools: ModelSim (simulation) and Altera Quartus Prime Lite (synthesis)
3. Understand FPGA/ASIC architecture and design flow
4. Understand timing and synchronization
5. **Final project**: Bitcoin mining (SHA-256) RTL hardware design and optimization

### Grading
| Component | Weight |
|---|---|
| Lecture Attendance | 5% |
| 6 × Weekly Assignments | 30% |
| Final Project | 35% |
| Final Exam | 30% |
| Bonus | 5% |
- Final exam: open handwritten notes
- Final project (group of 1-3): Bitcoin mining RTL; hard deadline 6/6, no late days

## Examples

### Key Acronym List
- HDL, HVL, ASIC, FPGA, GPU, CPU, SoC, IP (Intellectual Property), FSM, EDA (Electronic Design Automation)

## Study Questions
1. Why is Dennard scaling ending a problem, and how does digital design address it?
2. What are the three resources a designer must optimize, and why are they in tension?
3. What is the difference between a logic simulator and a synthesis tool?
4. Compare VHDL and SystemVerilog: which does ECE 111 use, and why?
5. What is the difference between a latch and a flip-flop? Between combinational and sequential logic?
6. What constructs in SystemVerilog are synthesizable vs. simulation-only (HVL)?

## Common Pitfalls / Gotchas
- A **k-input LUT can implement any Boolean function of k variables** — but it cannot implement any gate-level *netlist* with k variables (False — a netlist with k variables may require multiple gates/LUTs).
- HLS is **not** equivalent to hand-written RTL — HLS-generated circuits are typically less efficient.
- SystemVerilog is a **superset** of Verilog; not all SV features are synthesizable.
