# Lecture 14: Memory Modeling — Packed/Unpacked Arrays, Distributed vs Block RAM, Dual-Port RAM

## Overview
This lecture covers packed vs. unpacked array declarations, indexing rules, memory modeling choices (distributed RAM vs. embedded Block RAM), single-port RAM inference patterns, the impact of reset on RAM type, and dual-port RAM: simple dual-port single/dual-clock and true dual-port configurations.

## Key Concepts
- **Packed array** — dimensions declared **before** variable name; contiguous bits; supports vector operations
- **Unpacked array** — dimensions declared **after** variable name; separate elements; models RAM
- **Distributed RAM** — built from flipflops/ALUTs; async read possible; slower, smaller capacity
- **Block RAM** — embedded memory IP (M9K/M10K/M20K etc.); requires synchronous read; no reset on output
- **Sync read → Block RAM**: registered read address or `read_data <= mem[addr]` inside `always_ff`
- **Async read → Distributed RAM**: `assign read_data = mem[addr]` forces distributed
- **Reset on read_data → Distributed only**: Block RAM cannot support output reset
- **Simple dual-port**: separate read/write ports (PortA=write, PortB=read)
- **True dual-port**: both ports can independently read OR write; watch for data collisions

## Important Details

### Packed vs. Unpacked Arrays
```systemverilog
// Packed array — dimensions BEFORE variable name
bit [2:0][7:0] A;        // 3×8 = 24 contiguous bits; A[2][7:0], A[1][7:0], A[0][7:0]
bit [23:0]     A_flat;   // equivalent flat vector (same bits)

// Unpacked array — dimensions AFTER variable name
bit [7:0] B [2:0];       // 3 separate 8-bit elements: B[0], B[1], B[2]

// 2D memory array (unpacked rows, packed columns)
logic [DATA_WIDTH-1:0] mem [2**ADDR_WIDTH-1:0];
// mem[addr] selects a row (unpacked), then bit-slicing selects within that row (packed)
```

**Indexing rule**: unpacked dimensions indexed first (left side), then packed dimensions:
```systemverilog
logic [3:0] C [7:0];   // 8 elements, each 4 bits wide
C[3]        // element 3 (unpacked index) — gives logic [3:0]
C[3][1]     // bit 1 of element 3 (unpacked then packed)
```

**Operations:**
- Packed: supports shift, arithmetic, `&`, `|`, concatenation on all bits as a vector
- Unpacked: element-by-element access only; cannot do `B = B + 1` on the whole array

---

### Memory Modeling: Distributed RAM vs. Block RAM

| Property | Distributed RAM | Block RAM |
|---|---|---|
| Storage | Flipflops / ALUT LUTs | Embedded IP (M9K/M20K etc.) |
| Read type | Asynchronous (combinational) | Synchronous (registered) |
| Reset on output | Supported | NOT supported |
| Capacity | Small (wastes logic) | Large (up to 144Kb per block) |
| Power | Higher (logic switches) | Lower |
| Tool behavior | "Uninferred RAM logic" warning | Inferred as Block RAM (no warning) |

**Altera/Intel embedded block types:**

| Type | Capacity | Notes |
|---|---|---|
| MLAB | 640 bits | Small, fast; within LAB |
| M9K | 9 Kbits | Common Cyclone/Arria |
| M10K | 10 Kbits | Stratix |
| M20K | 20 Kbits | Arria/Cyclone 10 |
| M144K | 144 Kbits | Stratix high-end |

---

### Single-Port RAM — Four Inference Patterns

#### Pattern 1: Distributed RAM (Async Read)
```systemverilog
module distributed_ram #(parameter DATA_WIDTH=8, ADDR_WIDTH=4)(
  input  logic                    clk, wr_en,
  input  logic [DATA_WIDTH-1:0]   write_data,
  input  logic [ADDR_WIDTH-1:0]   addr,
  output logic [DATA_WIDTH-1:0]   read_data);

  logic [DATA_WIDTH-1:0] mem [2**ADDR_WIDTH-1:0];

  always_ff @(posedge clk) begin
    if (wr_en) mem[addr] <= write_data;
  end
  assign read_data = mem[addr];   // async read → DISTRIBUTED RAM
  // Synthesis warns: "uninferred RAM logic"
endmodule
```

#### Pattern 2: Block RAM (Registered Read Address)
```systemverilog
logic [ADDR_WIDTH-1:0] read_addr_t;

always_ff @(posedge clk) begin
  if (wr_en) mem[addr] <= write_data;
  read_addr_t <= addr;             // register the read address
end
assign read_data = mem[read_addr_t];  // address is now registered → Block RAM inferred
```

#### Pattern 3: Block RAM (Synchronous Read — Cleanest)
```systemverilog
always_ff @(posedge clk) begin
  if (wr_en) mem[addr] <= write_data;
  read_data <= mem[addr];          // sync read inside always_ff → Block RAM
end
// Cleanest Block RAM inference; read_data is registered output
```

#### Pattern 4: Distributed RAM with Reset (CANNOT use Block RAM)
```systemverilog
always_ff @(posedge clk) begin
  if (wr_en) mem[addr] <= write_data;
  if (!rstn) read_data <= 0;       // reset on read_data → forces Distributed RAM
  else       read_data <= mem[addr];
end
// Block RAM does NOT support output register reset → synthesizer uses distributed RAM
```

---

### Simple Dual-Port Single-Clock RAM
Separate read and write ports sharing one clock. Write maps to **PortA**, read maps to **PortB** of Block RAM.

```systemverilog
module simple_dual_port_block_ram_model5 #(
  parameter DATA_WIDTH=4, parameter ADDR_WIDTH=4)(
  input  logic                    clk,
  // Write port
  input  logic                    wr_en,
  input  logic [DATA_WIDTH-1:0]   write_data,
  input  logic [ADDR_WIDTH-1:0]   write_addr,
  // Read port
  input  logic                    rd_en,
  input  logic [ADDR_WIDTH-1:0]   read_addr,
  output logic [DATA_WIDTH-1:0]   read_data);

  logic [DATA_WIDTH-1:0] mem [2**ADDR_WIDTH-1:0];

  always_ff @(posedge clk) begin
    if (wr_en) mem[write_addr] <= write_data;
    if (rd_en) read_data       <= mem[read_addr];
  end
endmodule
// Simultaneous read and write to DIFFERENT addresses: works correctly
// Simultaneous read and write to SAME address: older (pre-write) data returned on read port
```

**Same-address collision behavior**: when `write_addr == read_addr` and both `wr_en` and `rd_en` are asserted simultaneously, write takes priority — the old value is returned on `read_data` (read sees pre-write data).

---

### Simple Dual-Port Dual-Clock RAM
Write and read ports use **separate clocks**. Two independent `always_ff` blocks.

```systemverilog
module simple_dual_port_block_ram_model6 #(
  parameter DATA_WIDTH=4, parameter ADDR_WIDTH=4)(
  // Write port (wr_clk domain)
  input  logic                    wr_clk, wr_en,
  input  logic [DATA_WIDTH-1:0]   write_data,
  input  logic [ADDR_WIDTH-1:0]   write_addr,
  // Read port (rd_clk domain)
  input  logic                    rd_en, rd_clk,
  input  logic [ADDR_WIDTH-1:0]   read_addr,
  output logic [DATA_WIDTH-1:0]   read_data);

  logic [DATA_WIDTH-1:0] mem [2**ADDR_WIDTH-1:0];

  always_ff @(posedge wr_clk) begin
    if (wr_en) mem[write_addr] <= write_data;
  end

  always_ff @(posedge rd_clk) begin
    if (rd_en) read_data <= mem[read_addr];
  end
endmodule
// Typical use: Asynchronous FIFO for clock domain crossing
// wr_clk and rd_clk are independent frequencies
```

---

### True Dual-Port Dual-Clock RAM
Both ports can **read or write** independently. Maximum flexibility; maximum collision risk.

```systemverilog
module true_dual_port_block_ram_model7 #(
  parameter DATA_WIDTH=4, parameter ADDR_WIDTH=4)(
  // Port A
  input  logic [DATA_WIDTH-1:0]   data_a,
  input  logic [ADDR_WIDTH-1:0]   addr_a,
  input  logic                    we_a, rd_a, clk_a,
  output logic [DATA_WIDTH-1:0]   q_a,
  // Port B
  input  logic [DATA_WIDTH-1:0]   data_b,
  input  logic [ADDR_WIDTH-1:0]   addr_b,
  input  logic                    we_b, rd_b, clk_b,
  output logic [DATA_WIDTH-1:0]   q_b);

  logic [DATA_WIDTH-1:0] mem [2**ADDR_WIDTH-1:0];

  always_ff @(posedge clk_a) begin
    if (we_a)      mem[addr_a] <= data_a;
    else if (rd_a) q_a         <= mem[addr_a];
  end

  always_ff @(posedge clk_b) begin
    if (we_b)      mem[addr_b] <= data_b;
    else if (rd_b) q_b         <= mem[addr_b];
  end
endmodule
// Capabilities:
//   - Simultaneous write + read from different ports (different addresses)
//   - Simultaneous two reads from different ports
//   - Simultaneous two writes from different ports
// WARNING: Data collisions occur when both ports access the same address simultaneously
```

**RAM type summary by port configuration:**

| RAM Type | IP Name (Altera) | Ports | Clocks |
|---|---|---|---|
| Single-port | RAM:1-PORT | 1 RW | 1 |
| Simple dual-port | RAM:2-PORT (simple) | 1 W + 1 R | 1 or 2 |
| True dual-port | RAM:2-PORT (true) | 2 RW | 1 or 2 |
| ROM | ROM:1-PORT / ROM:2-PORT | Read only | 1 or 2 |

---

## Study Questions
1. What is the difference between a packed and unpacked array in SystemVerilog? How are dimensions declared for each?
2. For `logic [3:0] C [7:0]`, what does `C[5]` evaluate to? What about `C[5][2]`?
3. What determines whether a RAM synthesizes as distributed or Block RAM? Give two coding patterns that produce Block RAM.
4. Why does adding a reset to the `read_data` output force distributed RAM instead of Block RAM?
5. Write a synchronous single-port Block RAM with DATA_WIDTH=8 and ADDR_WIDTH=6 using the cleanest Block RAM inference pattern.
6. What is the difference between simple dual-port and true dual-port RAM?
7. In a simple dual-port single-clock RAM, what happens when `wr_en` and `rd_en` are both asserted with the same address? Which value appears on `read_data`?
8. Why is simple dual-port dual-clock RAM commonly used for asynchronous FIFO designs?
9. What does "true dual-port" mean in terms of what each port can do? What hazard must the designer manage?
10. List the four Altera RAM IP types and briefly describe each.

## Common Pitfalls / Gotchas
- **Packed dimension order matters** — `bit[2:0][7:0]` is NOT the same as `bit[7:0][2:0]`; the rightmost packed dimension is the least significant.
- **Unpacked indexing first** — `mem[addr][3:0]` accesses bits of a single element; `mem[3:0]` is an illegal slice of the unpacked dimension.
- **`assign read_data = mem[addr]` → distributed RAM** — async read prevents Block RAM inference even if write is synchronous.
- **Reset on read_data → distributed only** — adding `if(!rstn) read_data <= 0;` forces the tool to use distributed RAM; Block RAM has no output reset capability.
- **Missing `rd_en` in dual-port** — without a read enable guard, the registered read address updates every cycle, potentially reading unintended locations.
- **Same-address write+read in dual-port** — write takes priority; the read port returns old data (read-before-write semantics). Plan data-flow accordingly.
- **True dual-port data collision** — if both ports write to the same address in the same cycle with different data, the result is undefined. Use arbitration logic to prevent this.
- **Dual-clock RAM metastability** — dual-clock RAM itself is synchronous on each clock domain, but control signals crossing clock domains (e.g., FIFO full/empty flags) still need synchronizers.
- **Block RAM inference requires no combinational logic between mem and output** — adding logic (e.g., `read_data = mem[addr] | mask`) after the registered read may break Block RAM inference.
- **MLAB vs M9K/M20K** — MLAB is small (640 bits) and lives inside the logic array; M9K/M20K are dedicated embedded blocks. Synthesis tool chooses automatically based on size and port configuration unless constrained.
