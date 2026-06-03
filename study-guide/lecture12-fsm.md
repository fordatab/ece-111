# Lecture 12: Finite State Machines — Moore, Mealy, Coding Styles

## Overview
This lecture covers FSM fundamentals (Moore vs. Mealy), a sequence detector design example worked in all coding styles (Moore 2-block, Moore 3-block, Mealy 2-block, 1 always block), simulation comparisons between styles, and the Booth multiplier FSM (HW5b hint).

## Key Concepts
- **FSM** — finite set of states; one state active at a time; transitions triggered by conditions; modeled as Moore or Mealy
- **Moore machine** — output depends only on **present state**; synchronous output; slower to react (next cycle)
- **Mealy machine** — output depends on **present state AND inputs**; asynchronous output; faster to react (same cycle)
- **2 always block (Moore)** — block 1: sequential state register; block 2: combinational next-state + output
- **3 always block (Moore)** — block 1: state register; block 2: next-state logic; block 3: output logic (all separate)
- **1 always block** — single `always_ff`; inputs sampled only on clock; output FFs inferred; Mealy CANNOT use this style
- **Booth multiplier FSM** — 6 states: IDLE, INITIALIZE, TEST, ADD, SHIFT_AND_COUNT, DONE; implements signed multiply

## Important Details

### Sequential Circuit Structure
- Sequential circuits: output = f(current inputs, **previous inputs/state**)
- Require **memory devices (FFs)** to hold state
- **Asynchronous**: state transitions immediately on input change (no clock)
- **Synchronous**: state transitions governed by clock edge
- Structure: External Inputs → Combinational Logic → Next State FFs → (state feedback + External Outputs)

### Moore vs. Mealy FSM
| Property | Moore | Mealy |
|---|---|---|
| Output depends on | Present state only | Present state + inputs |
| Output associated with | State (labeled inside node) | Transition (labeled on arc) |
| Number of states | Generally more | Generally fewer |
| Output reacts to input | Next clock cycle (slower) | Same cycle (faster) |
| Output timing | Synchronous (clock-driven) | Asynchronous (combinational) |
| State diagram notation | `state/output` in node | `input/output` on arc |

### FSM Design Example: Sequence Detector
**Spec**: Output = 1 when three or more consecutive 1s seen in serial input stream.

**4 States:**
- `IDLE`: reset state (0 consecutive 1s)
- `S1`: one 1 detected
- `S2`: two 1s detected
- `S3`: three or more 1s detected

**State encoding** (binary, using `localparam`):
```systemverilog
localparam [1:0] IDLE = 2'b00,
                 S1   = 2'b01,
                 S2   = 2'b10,
                 S3   = 2'b11;
```

**Moore Transitions**: on input=0, return to IDLE from any state; on input=1, advance (S3 self-loops on 1).
**Moore Outputs**: IDLE/out=0, S1/out=0, S2/out=0, S3/out=1.
**Mealy Transitions**: same structure but output placed on arc (e.g., S2→S3 labeled `in=1/out=1`).

**State Transition Table (Mealy):**
| rstn | present_state | in | next_state | out |
|---|---|---|---|---|
| 0 | — | — | IDLE | 0 |
| 1 | IDLE | 0 | IDLE | 0 |
| 1 | IDLE | 1 | S1 | 0 |
| 1 | S1 | 0 | IDLE | 0 |
| 1 | S1 | 1 | S2 | 0 |
| 1 | S2 | 0 | IDLE | 0 |
| 1 | S2 | 1 | S3 | 1 |
| 1 | S3 | 0 | IDLE | 0 |
| 1 | S3 | 1 | S3 | 1 |

---

### Moore FSM: 2 Always Block Approach
Two blocks: (1) sequential state register, (2) combinational next-state **and** output logic combined.

```systemverilog
module sequence_detector_moore(
  input  logic clk, rstn, in,
  output logic out);

  localparam [1:0] IDLE=2'b00, S1=2'b01, S2=2'b10, S3=2'b11;
  logic [1:0] present_state, next_state;

  // Block 1: Sequential — present state register
  always_ff @(posedge clk) begin
    if (!rstn) present_state <= IDLE;
    else       present_state <= next_state;
  end

  // Block 2: Combinational — next state AND output
  always @(present_state, in) begin
    case (present_state)
      IDLE: begin out = 0; if (in==1) next_state = S1;   else next_state = IDLE; end
      S1:   begin out = 0; if (in==1) next_state = S2;   else next_state = IDLE; end
      S2:   begin out = 0; if (in==1) next_state = S3;   else next_state = IDLE; end
      S3:   begin out = 1; if (in==1) next_state = S3;   else next_state = IDLE; end
      default: begin out = 0; next_state = IDLE; end   // bad-state recovery
    endcase
  end
endmodule
// Notes: Block 2 uses BLOCKING assignments; sensitivity list includes both present_state and in
// default case handles any illegal state encoding
```

---

### Moore FSM: 3 Always Block Approach
Three separate blocks: state register, next-state logic, output logic.

```systemverilog
// Block 1: state register (same as 2-block)
always_ff @(posedge clk) begin
  if (!rstn) present_state <= IDLE;
  else       present_state <= next_state;
end

// Block 2: Next-state logic only (no output here)
always @(present_state, in) begin
  case (present_state)
    IDLE: if (in==1) next_state = S1;   else next_state = IDLE;
    S1:   if (in==1) next_state = S2;   else next_state = IDLE;
    S2:   if (in==1) next_state = S3;   else next_state = IDLE;
    S3:   if (in==1) next_state = S3;   else next_state = IDLE;
    default: next_state = IDLE;
  endcase
end

// Block 3: Output logic only (sensitive to present_state only — Moore)
always @(present_state) begin
  case (present_state)
    S3:      out = 1;
    default: out = 0;
  endcase
end
```
- 2-block and 3-block approaches produce **equivalent hardware** (True)
- 3-block is preferred in large designs: each block has a single clear purpose, easier to read/verify

---

### Mealy FSM: 2 Always Block Approach
Same structure as Moore 2-block, but **output is set inside the `if(in==1)` branch** (depends on both state and input).

```systemverilog
// Block 2: Combinational — next state AND output (Mealy style)
always @(present_state, in) begin
  case (present_state)
    IDLE: begin
      if (in==1) begin next_state = S1; out = 0; end
      else       begin next_state = IDLE; out = 0; end
    end
    S1: begin
      if (in==1) begin next_state = S2; out = 0; end
      else       begin next_state = IDLE; out = 0; end
    end
    S2: begin
      if (in==1) begin next_state = S3; out = 1; end  // output=1 on transition to S3
      else       begin next_state = IDLE; out = 0; end
    end
    S3: begin
      if (in==1) begin next_state = S3; out = 1; end
      else       begin next_state = IDLE; out = 0; end
    end
    default: begin out = 0; next_state = IDLE; end
  endcase
end
// CRITICAL: out=0 must appear in EVERY else branch — missing it infers a LATCH on out
// In Moore: out is set once outside the if(in==1) check (only depends on state)
// In Mealy: out is set inside the if(in==1) check (depends on state AND input)
```

---

### Moore vs. Mealy Simulation Comparison
- **Moore**: output changes only after clock edge (synchronous); output does NOT immediately react to input change mid-cycle
- **Mealy**: output reacts **immediately** when input changes (asynchronous), even between clock edges
- Correct answer: Moore output is **clock-synchronous and less reactive** than Mealy

---

### 1 Always Block Approach
Everything in one `always_ff` — no separate `next_state` variable; state and output both use non-blocking assignments.

```systemverilog
module sequence_detector_one_always_block(
  input  logic clk, rstn, in,
  output logic out);

  localparam [1:0] IDLE=2'b00, S1=2'b01, S2=2'b10, S3=2'b11;
  logic [1:0] state;    // only ONE state variable (no next_state)

  always_ff @(posedge clk) begin
    if (!rstn) begin state <= IDLE; out <= 0; end
    else begin
      case (state)
        IDLE: begin out <= 0; if (in==1) state <= S1;   else state <= IDLE; end
        S1:   begin out <= 0; if (in==1) state <= S2;   else state <= IDLE; end
        S2:   begin out <= 0; if (in==1) state <= S3;   else state <= IDLE; end
        S3:   begin out <= 1; if (in==1) state <= S3;   else state <= IDLE; end
        default: begin out <= 0; state <= IDLE; end
      endcase
    end
  end
endmodule
// Non-blocking assignments used throughout — state and out are both registered
// Inputs only examined on posedge clk (not asynchronously between edges)
```

**1 always block disadvantages:**
1. **Harder to debug** — sequential and combinational logic mixed in one block
2. **Output flip-flops inferred** — output registered → late availability (extra cycle latency)
3. **Mealy FSM CANNOT be modeled** with 1 always block (Mealy needs async output on input change)

**Key timing difference**: 1-block output stays asserted **one extra clock cycle** longer than 2/3-block approach, because the output is captured by a register on the same clock edge the state transitions back.

---

### Booth Multiplier FSM (HW5b)
Multiplies two N-bit signed integers using shift-and-add.

**Module ports:**
- `clock`, `reset` (async posedge), `start` (1-cycle pulse)
- `multiplicand[N-1:0]`, `multiplier[N-1:0]`
- `product[(2*N)-1:0]` (includes carry bit as MSB)
- `done` (1-cycle pulse when result ready)

**Booth Algorithm (m = multiplicand, r = multiplier, x = bits in m, y = bits in r):**
1. **INITIALIZE** — Create A, S, P (all length x+y+2):
   - A = sign-extended m in MSBs, (y+1) zeros in LSBs
   - S = sign-extended (-m) in MSBs, (y+1) zeros in LSBs
   - P = x zeros, then r, then one 0 in LSB
2. **TEST** — Examine 2 LSBs of P:
   - `01` → go to ADD (P = P + A)
   - `10` → go to ADD (P = P + S)
   - `00` or `11` → skip ADD, go to SHIFT_AND_COUNT
3. **ADD** — add A or S to P (ignore overflow); go to SHIFT_AND_COUNT
4. **SHIFT_AND_COUNT** — arithmetic right-shift P by 1; increment count; if count < y go to TEST, else go to DONE
5. **DONE** — drop LSB and MSB of P; this is the product; assert `done`

**FSM State Transitions:**
| Source | Destination | Condition |
|---|---|---|
| IDLE | IDLE | !start |
| IDLE | INITIALIZE | start |
| INITIALIZE | TEST | always |
| TEST | ADD | shift_reg[1:0]==01 \|\| 10 |
| TEST | SHIFT_AND_COUNT | shift_reg[1:0]==00 \|\| 11 |
| ADD | SHIFT_AND_COUNT | always |
| SHIFT_AND_COUNT | TEST | count != N-1 |
| SHIFT_AND_COUNT | DONE | count == N-1 |
| DONE | IDLE | always |

**HW5b Recommendations:**
- Use **single always block** with non-blocking assignments
- Instantiate (N+1)-bit carry lookahead adder
- Tie CIN to 0; ignore carry-out overflow
- FSM framework with comments provided in lab folder

## Study Questions
1. What are the six defining properties of a Finite State Machine?
2. What is the structural difference between Moore and Mealy machines? Which reacts faster to inputs?
3. Why does Moore output appear on the state node but Mealy output appears on the transition arc?
4. Draw the state diagram for a 3-consecutive-1s sequence detector (Moore). Label each state's output.
5. Write the 2 always block Moore FSM. Which assignment style does each block use and why?
6. What is the advantage of the 3 always block approach over 2 always blocks for large FSMs?
7. In the Mealy 2-block implementation, why must `out=0` appear in the `else` branch? What happens if it's missing?
8. State three disadvantages of the 1 always block FSM approach. Why can't it model a Mealy FSM?
9. What timing difference appears in simulation between 1-block and 2/3-block implementations?
10. Describe the 5 steps of the Booth multiplication algorithm. What are the 6 FSM states?

## Common Pitfalls / Gotchas
- **Moore output in 2-block: set outside `if(in==1)`** — output is state-only; in Mealy it must be inside the transition condition
- **Missing `out=0` in else branch of Mealy → latch** — if any branch doesn't assign `out`, the tool must hold the previous value, inferring a latch. Always assign output in every branch.
- **`default` case is mandatory** — FSMs can reach illegal encodings due to reset or metastability; the default returns to IDLE and prevents lockup
- **2-block combinational block sensitivity list** — must include both `present_state` AND `in` (and any other inputs that affect next state or output)
- **3-block output block sensitivity list** — Moore output block only needs `present_state` (not `in`); Mealy would also need `in`
- **1 always block infers output FFs** — output registered through a FF, arriving one cycle late; this is a design consideration for pipelined systems
- **Mealy FSM cannot use 1 always block** — Mealy output is asynchronous (combinational), but 1-block approach registers everything; you get Mealy semantics lost
- **2-block vs. 3-block are equivalent in hardware** — both synthesize to the same gates; 3-block is a style choice for clarity
- **`localparam` for state encoding** — use `localparam` (module-scoped constant), not `parameter` (which is overridable from outside). Changing encoding only requires updating the `localparam` declarations.
- **Non-blocking in state register, blocking in combinational** — standard rule applies: `always_ff` → `<=`; `always@(...)` combinational → `=`
