# Lecture 13: Finite State Machines II — State Encoding, Design Steps, Level-to-Pulse, Vending Machine

## Overview
This lecture covers: whether `always_comb` can model a latch (yes), registering Mealy output to match Moore timing, state encoding options (binary, one-hot, Gray, Johnson) with trade-offs, the 7-step FSM design process, a level-to-pulse converter worked in Moore/Mealy/registered-Mealy styles, and the Vending Machine (HW6a) FSM design.

## Key Concepts
- **`always_comb` can model a latch** — feedback between outputs creates storage; tool synthesizes actual latch gates
- **Registering Mealy output = Moore output** — adding a FF after Mealy output gives same clock-synchronous timing as Moore
- **State encoding choices** — binary (⌈log₂N⌉ bits, fewer FFs), one-hot (N bits, simpler decode, more FFs)
- **Four encoding declaration styles** — `enum`, `parameter`, `localparam`, `typedef enum`
- **One-hot: case uses `state[BIT]` as items** — not numeric values; Quartus won't auto-generate FSM diagram
- **7 FSM design steps** — function→diagram→minimize→table→next-state/output→encoding→implement
- **Level-to-pulse converter** — synchronous rising edge detector; Moore needs 3 states, Mealy needs 2
- **Mealy glitch problem** — unregistered Mealy output may glitch; registered version gives clean 1-cycle pulse

## Important Details

### Can `always_comb` Model a Latch?
**Yes** — feedback between outputs creates real hardware storage:
```systemverilog
module latch_comb(input logic d, en, output logic q, qbar);
  logic a, b;
  always_comb begin
    a    = ~d & en;
    b    = d  & en;
    qbar = ~(b | q);     // q feeds back into qbar computation
    q    = ~(b | qbar);  // qbar feeds back into q computation
  end
endmodule
// Synthesis result: SR-latch structure with cross-coupled NAND gates
// The feedback (q→qbar, qbar→q) is what creates the storage element
```
- Despite `always_comb` being for combinational logic, cross-coupled feedback synthesizes to actual latch hardware
- This is the transistor-level implementation of a D latch — it IS valid but intentional use only

### Registering Mealy Output = Moore Output
**Key insight**: Adding a flip-flop to register the Mealy combinational output produces the same clock-synchronous timing as a Moore machine:
- Mealy OUT: changes immediately when input changes (asynchronous)
- Mealy OUTr (registered): captured at next clock edge = same as Moore timing
- Registered Mealy uses **1 fewer state** than Moore but same number of total FFs (the saved state FF is offset by the added output FF)
- True statements about Moore vs Mealy:
  - Moore output depends only on current state ✓
  - Registering Mealy FSM output is equivalent to Moore FSM output ✓
  - Mealy output depends on both present state and inputs ✓
  - (FALSE: Moore output reacts to inputs immediately — Moore is slower, Mealy is faster)

---

### State Encoding Options
| Encoding | Bits for N states | FFs required | Decode logic | Best use |
|---|---|---|---|---|
| Binary | ⌈log₂N⌉ | Minimum | Complex (slower) | Area-constrained |
| One-hot | N | Maximum | Simple (faster) | Speed/power-optimized |
| Gray | ⌈log₂N⌉ | Minimum | Moderate | Low-power (1 bit changes per transition) |
| Johnson | 2·⌈log₂N⌉/2 | Moderate | Moderate | Special counters |

**Binary vs One-hot trade-offs:**
- **Binary**: 4 states → 2 FFs; fewer registers; slower/complex state-decode combinational logic
- **One-hot**: 4 states → 4 FFs; more registers; simpler/faster state-decode (check exactly one bit)

### State Encoding Declaration Styles (Four Options)
```systemverilog
// 1. Using enum (anonymous type, SV)
enum logic [1:0] {WAIT=2'b00, EDGE=2'b01} present_state, next_state;

// 2. Using parameter (overridable from outside module)
parameter logic [1:0] WAIT = 2'b00, EDGE = 2'b01;
logic [1:0] present_state, next_state;

// 3. Using localparam (module-scoped, NOT overridable — PREFERRED)
localparam logic [1:0] WAIT = 2'b00, EDGE = 2'b01;
logic [1:0] present_state, next_state;

// 4. Using typedef enum (named type, SV only)
typedef enum logic [1:0] {WAIT=2'b00, EDGE=2'b01} e_states;
e_states present_state, next_state;
```

### One-Hot FSM Implementation Pattern
```systemverilog
parameter [3:0] IDLE=4'b0001, BBUSY=4'b0010, BWAIT=4'b0100, BFREE=4'b1000;
reg [3:0] state, next;

// Reset: state=4'b0; then state[IDLE]=1'b1  ← note: index IDLE=0
always @(posedge clk or negedge rst_n) begin
  if (!rst_n) begin
    state       <= 4'b0;
    state[IDLE] <= 1'b1;   // set the IDLE bit
  end
  else state <= next;
end

// Combinational: default all next bits to 0, then set the destination bit
always @(state or ...) begin
  next = 4'b0;           // MUST clear all bits first
  gnt  = 1'b0;
  case (1'b1)            // case expression is always 1'b1
    state[IDLE]:  if (req) next[BBUSY] = 1'b1; else next[IDLE] = 1'b1;
    state[BBUSY]: begin
      gnt = 1'b1;
      if (!done)       next[BBUSY] = 1'b1;
      else if (!dly)   next[BWAIT] = 1'b1;
      else             next[BFREE] = 1'b1;
    end
    // ...
  endcase
end
```
- `case (1'b1)` with `state[BIT]` as case items — routes based on which bit is set
- Must assign `next = 4'b0` before the case block (all bits off by default)
- **Quartus will NOT auto-generate FSM state diagram** for one-hot FSMs, but it functions correctly

---

### FSM Design Steps (7-Step Process)
1. **Specify circuit function** — define inputs, outputs, behavior in words/timing diagram
2. **Draw state transition diagram** — circles = states, arcs = transitions with conditions
3. **Minimize number of states** — equivalent states can be merged (covered in later lecture)
4. **Derive state transition table** — enumerate all present-state + input combinations → next state + output
5. **Determine next state and output function** — derive Boolean expressions from the table
6. **Assign encodings** — choose binary, one-hot, Gray, etc.; assign bit patterns to symbolic names
7. **Implement in SystemVerilog**:
   - Use `localparam`/`enum`/`typedef` for state constants
   - Separate `always_ff` for state register, `always_comb` for next-state + output logic
   - Use `case` statements with `default` in all combinational blocks

---

### Level-to-Pulse Converter Design Example
**Spec**: Output P = single 1-clock-cycle pulse each time input L goes from 0→1 (rising edge). Also called **synchronous rising edge detector**.

#### Moore FSM — 3 States
- **WAIT** (2'b00, P=0): waiting for L to go high → if L=1: go EDGE; else stay WAIT
- **EDGE** (2'b01, P=1): rising edge detected → if L=1: go LEVEL; else go WAIT
- **LEVEL** (2'b11, P=0): L is high, waiting for it to go low → if L=1: stay LEVEL; else go WAIT

```systemverilog
module level_to_pulse_converter_moore(input logic clk, rstn, L, output logic P);
  enum logic [1:0] {WAIT=2'b00, EDGE=2'b01, LEVEL=2'b11} present_state, next_state;

  always_ff @(posedge clk) begin
    if (!rstn) present_state <= WAIT;
    else       present_state <= next_state;
  end

  always_comb begin
    case (present_state)
      WAIT:  begin P=0; if(L==1) next_state=EDGE;  else next_state=WAIT;  end
      EDGE:  begin P=1; if(L==1) next_state=LEVEL; else next_state=WAIT;  end
      LEVEL: begin P=0; if(L==1) next_state=LEVEL; else next_state=WAIT;  end
      default: begin P=0; next_state=WAIT; end
    endcase
  end
endmodule
// Synthesis: 2 FFs (for 3-state binary encoding), 2 ALUTs
// Output P is stable for exactly 1 clock cycle
```

#### Mealy FSM — 2 States (1 fewer than Moore)
- **WAIT**: if L=1→go EDGE, P=1; else stay WAIT, P=0
- **EDGE**: if L=1→stay EDGE, P=0; else go WAIT, P=0

```systemverilog
// 2-block Mealy
always_comb begin
  case (present_state)
    WAIT: begin
      if (L==1) begin next_state=EDGE; P=1; end
      else      begin next_state=WAIT; P=0; end
    end
    EDGE: begin
      if (L==1) begin next_state=EDGE; P=0; end
      else      begin next_state=WAIT; P=0; end
    end
    default: begin P=0; next_state=WAIT; end
  endcase
end
// 1 FF (2 states), 2 ALUTs — but P is NOT a stable 1-cycle pulse!
// Problem: P goes high as soon as L changes (async), not at clock edge
//          → P may have glitches and is NOT guaranteed 1 full clock wide
```

#### Mealy FSM + Registered Output (Best of Both)
```systemverilog
logic r_P;   // combinational output (may glitch)

// Sequential: register the output to produce clean pulse
always_ff @(posedge clk) begin
  if (!rstn) begin present_state <= WAIT; P <= 0; end
  else       begin present_state <= next_state; P <= r_P; end
end

// Combinational: compute r_P and next_state
always_comb begin
  case (present_state)
    WAIT: begin
      if (L==1) begin next_state=EDGE; r_P=1; end
      else      begin next_state=WAIT; r_P=0; end
    end
    EDGE: begin
      if (L==1) begin next_state=EDGE; r_P=0; end
      else      begin next_state=WAIT; r_P=0; end
    end
    default: begin r_P=0; next_state=WAIT; end
  endcase
end
// 2 FFs total: 1 for state, 1 for registered P
// r_P may have glitches; registered P is a clean 1-cycle pulse
// Same timing as Moore but 1 fewer state (2 vs 3)
```

**Comparison of three Level-to-Pulse approaches:**
| Approach | States | FFs | Output timing | Glitch-free? |
|---|---|---|---|---|
| Moore (3-state) | 3 | 2 | Synchronous | Yes |
| Mealy (2-state) | 2 | 1 | Asynchronous | No (unstable pulse) |
| Mealy + registered | 2 | 2 | Synchronous | Yes |

---

### Vending Machine FSM (HW6a)
**Spec**: Dispense candy (open=1) when 15 cents deposited. Accepts nickels (N=5¢) and dimes (D=10¢). No change back. Needs manual reset after dispensing.

**Ports**: `N`, `D`, `clk`, `rstn`, `open`

**4 States** (one-hot encoding):
- `CENTS_0`  (state[0]=1): open=0
- `CENTS_5`  (state[1]=1): open=0
- `CENTS_10` (state[2]=1): open=0
- `CENTS_15` (state[3]=1): open=1

**Transitions:**
- CENTS_0: N=1 → CENTS_5; D=1 → CENTS_10; else stay
- CENTS_5: N=1 → CENTS_10; D=1 → CENTS_15; else stay
- CENTS_10: N=1 OR D=1 → CENTS_15; else stay
- CENTS_15: stays until rstn=0 returns to CENTS_0

**Next-state Boolean functions (one-hot):**
```
next[0] = state[0] · D' · N'
next[1] = state[0]·N + state[1]·D'·N'
next[2] = state[0]·D + state[1]·N + state[2]·D'·N'
next[3] = state[1]·D + state[2]·D + state[2]·N + state[3]
open    = state[3]   (Q3 directly drives output)
```

## Study Questions
1. Can `always_comb` synthesize a latch? Show an example. What makes it a latch vs. combinational logic?
2. What does "registering Mealy output" mean, and why does it give the same timing as Moore output?
3. For N=8 states, how many FFs does binary encoding require? How many for one-hot?
4. What are the four SV ways to declare FSM state encodings? Which is preferred and why?
5. How does `case(1'b1)` work in a one-hot FSM? Why must `next = 4'b0` be assigned before the case?
6. Why does Quartus not auto-generate an FSM state diagram for one-hot encoding?
7. List the 7 FSM design steps in order. Which step is deferred to a later lecture?
8. Draw the Moore state diagram for a level-to-pulse converter. How many states does it need?
9. Why does the basic Mealy level-to-pulse converter fail to produce a stable 1-cycle pulse? How is this fixed?
10. Compare the 3 implementations of the level-to-pulse converter in terms of state count, FF count, and output quality.
11. For the vending machine FSM, write the next-state equation for `next[2]` (CENTS_10) in terms of current state bits and inputs.

## Common Pitfalls / Gotchas
- **`always_comb` with feedback CAN synthesize latches** — the tool follows the combinational logic rules but infers the storage implied by feedback. Only use this intentionally for latch-based designs.
- **Mealy output without registration glitches** — async Mealy output changes with every input toggle; if the output is too short (glitch), it may not meet setup/hold for downstream logic. Always register if a full clock-wide pulse is required.
- **One-hot: always initialize `next = 4'b0`** — before the case block; otherwise undriven bits remain at X or retain old values, causing incorrect state transitions.
- **One-hot: `case(1'b1)` not `case(state)`** — the expression is fixed at 1, and each case item is `state[i]` (which is 1'b0 or 1'b1). This tests which bit is set.
- **Binary state variable width** — 4 states need 2-bit state variable; 5-8 states need 3-bit. Mismatch causes truncation or unused encodings.
- **`localparam` vs `parameter`** — use `localparam` for FSM state encodings; `parameter` can be overridden from outside the module (usually not what you want for FSM state bits).
- **Quartus one-hot limitation** — the synthesizer won't recognize one-hot coding as a state machine and won't display the FSM diagram in Netlist Viewers > State Machine Viewer. Functionally correct, but less visibility.
- **Vending machine reset**: with active-low reset (rstn=0), all states return to CENTS_0. Without this reset arc, the FSM locks in CENTS_15 forever after dispensing.
- **Moore output depends on state only** — putting input signals in the output logic block (3rd always block) is wrong for Moore; output is computed from `present_state` alone.
