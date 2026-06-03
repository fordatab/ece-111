# Lecture 18: FSM State Minimization

## Overview
This lecture covers FSM state minimization — the process of reducing the number of states in an FSM to the minimum needed to preserve the same input/output behavior. Two techniques are presented: **Row Matching** (simpler, may miss some equivalences) and **Implication Chart** (more complex, guaranteed optimal). Both are demonstrated on a sequence-detector case study, and the implication chart achieves better reduction (7→4 states vs 15→7 with row matching on a different example).

## Key Concepts
- **State minimization** — find and merge equivalent states to reduce FF count, ALUT usage, and power
- **Equivalent states** — two states are equivalent if, for all input combinations, they produce the same outputs AND their next states are also equivalent
- **Row matching** — compare rows of the state transition table; merge states with identical outputs and identical next-state destinations; iterative; may miss opportunities
- **Implication chart** — triangular grid of all state pairs; mark non-equivalent pairs with X; propagate X marks; uncrossed pairs are equivalent; guaranteed optimal

---

## Important Details

### Why Minimize FSM States?

1. **Fewer flipflops and gates** → simpler, less complex final circuit
2. **Reduced ALUT count on FPGAs** → better performance (more logic fits in fewer tiles)
3. **Lower power** → fewer gates switching per cycle

| Technique | Complexity | Optimality |
|---|---|---|
| Row Matching | Simple (iterative table comparison) | Suboptimal — can miss merges |
| Implication Chart | More complex | **Guaranteed** minimum state count |

---

### Row Matching Technique

**Goal:** Identify states with equivalent behavior and merge them.

**Two states are equivalent if**, for every input combination:
- They produce the **same output**
- They transition to the **same next state** (or to states that are themselves equivalent)

**Algorithm:**
1. Start with the original state transition table
2. Identify pairs of present states that have the same outputs AND transition to the same next states
3. Merge each such pair into a single renamed state; update all references in the table
4. Repeat until no further merges are possible

---

### Row Matching Case Study: Detect "1010" or "0110" (Mealy FSM)

**Original FSM:** 15 states (S0–S14), single input X, single output Z; Z=1 when "1010" or "0110" has just been received.

**Iteration 1:** Scan depth-3 states (S7–S14):
- S10 and S12: same output (X=0→Z=1, X=1→Z=0), both transition to S0 for both inputs → **S10 ≡ S12** → merge to S'10
- S7, S8, S9, S11, S13, S14: all have output (0,0) and both transition to S0 → all equivalent → merge to S'7

**Iteration 2:** After merging, S3/S4/S5/S6 rows simplify further. Continue until stable.

**Final result (Row Matching):** **7 states** from original 15

| Final States | Description |
|---|---|
| S0 | Reset/start |
| S1 | Seen "0" |
| S2 | Seen "1" |
| S3' | Seen "00" or "11" |
| S4' | Seen "01" or "10" |
| S7' | Non-detecting depth-3 (not "011" or "101") |
| S10' | Detecting depth-3 ("011" or "101") → Z=1 |

**Detection paths in reduced FSM:**
- "1010": S0→S2(1)→S4'(0)→S10'(1) → Z=1
- "0110": S0→S1(0)→S4'(1)→S10'(0) → Z=1

---

### Implication Chart Technique

**Goal:** Systematically find ALL equivalent state pairs, guaranteed optimal.

**Algorithm:**

**Step 1:** Construct a lower-triangular grid with one cell for each unique pair (Si, Sj), i ≠ j. For N states, there are N(N-1)/2 cells.

```
        S0  S1  S2  S3  S4  S5
S1  [      ]
S2  [      ][      ]
S3  [      ][      ][      ]
S4  [      ][      ][      ][      ]
S5  [      ][      ][      ][      ][      ]
S6  [      ][      ][      ][      ][      ][      ]
```

**Step 2:** For each cell (Si, Sj):
- If Si and Sj have **different outputs** for any input → mark cell with **X** (not equivalent)
- Otherwise → write the **implied next-state pairs** for all input values:
  - For input 0: write pair (next_state_of_Si, next_state_of_Sj)
  - For input 1: write pair (next_state_of_Si, next_state_of_Sj)

**Step 3:** Advance top-to-bottom, left-to-right through the chart. For each cell (Si, Sj) containing implied pair (Sm, Sn): if cell (Sm, Sn) is already marked X → mark (Si, Sj) as X too. Repeat until no new X marks are added.

**Step 4:** All remaining **uncrossed cells** (Si, Sj) → Si and Sj are **equivalent states**. Merge them.

---

### Implication Chart Case Study: Detect "010" or "110" (Mealy FSM)

**Original FSM:** 7 states (S0–S6)

**State transition table:**

| Input Seq | Present State | Next (X=0) | Next (X=1) | Out (X=0) | Out (X=1) |
|---|---|---|---|---|---|
| Reset | S0 | S1 | S2 | 0 | 0 |
| 0 | S1 | S3 | S4 | 0 | 0 |
| 1 | S2 | S5 | S6 | 0 | 0 |
| 00 | S3 | S0 | S0 | 0 | 0 |
| 01 | S4 | S0 | S0 | 1 | 0 |
| 10 | S5 | S0 | S0 | 0 | 0 |
| 11 | S6 | S0 | S0 | 1 | 0 |

**Step 2 key observations:**
- S4 and S6 have output (1,0); all others in {S3,S5} have output (0,0); states in {S0,S1,S2} have output (0,0)
- Cells where outputs differ → marked X immediately (e.g., S0–S4, S0–S6, S1–S4, S1–S6, S2–S4, S2–S6, S3–S4, S3–S6, S4–S5, S5–S6)

**Cells NOT immediately X:**
- **S3–S5**: both output (0,0); implied pairs = (S0–S0, S0–S0) → same state paired with itself → trivially uncrossed → **S3 ≡ S5**
- **S4–S6**: both output (1,0); implied pairs = (S0–S0, S0–S0) → uncrossed → **S4 ≡ S6**
- **S1–S2**: both output (0,0); implied pairs for X=0: (S3,S5); for X=1: (S4,S6). Cell S3–S5 is uncrossed, S4–S6 is uncrossed → **S1 ≡ S2**
- All other cells with same outputs contain implied pairs that reference already-X cells → those cells are marked X

**Step 4 result — equivalences:**
- S1 ≡ S2 → merge to S1
- S3 ≡ S5 → merge to S3
- S4 ≡ S6 → merge to S4

**Reduced FSM: 4 states** (S0, S1, S3, S4) from original 7

**Reduced state transition table:**

| Input Seq | Present State | Next (X=0) | Next (X=1) | Out (X=0) | Out (X=1) |
|---|---|---|---|---|---|
| Reset | S0 | S1 | S1 | 0 | 0 |
| 0 or 1 | S1 | S3 | S4 | 0 | 0 |
| 00 or 10 | S3 | S0 | S0 | 0 | 0 |
| 01 or 11 | S4 | S0 | S0 | 1 | 0 |

**Detection paths:**
- "010": S0→S1(0)→S4(1)→S0(0) → Z=1 ✓
- "110": S0→S1(1)→S4(1)→S0(0) → Z=1 ✓

---

### Row Matching vs Implication Chart: Comparison

| Aspect | Row Matching | Implication Chart |
|---|---|---|
| Approach | Compare table rows; merge identical ones | Grid of all state pairs; propagate X marks |
| Optimality | May miss merges (suboptimal) | Guaranteed fewest states |
| Effort | Low (easy to do by hand) | Higher (more bookkeeping) |
| Miss scenario | Indirect equivalences (A≡B because A→C≡D) | Cannot miss — propagation catches all indirect cases |

**Example where Row Matching fails:** If Si and Sj produce the same outputs and transition to Sk and Sl respectively, but Sk ≡ Sl (from a prior merge that wasn't yet reflected in the table), row matching may not find Si ≡ Sj in the same pass. The implication chart propagates this automatically.

---

### Student Activity (Implication Chart Exercise)

Given FSM with states A–H, single input X, present-state output (Moore-style):

| Present State | Next (X=0) | Next (X=1) | Output |
|---|---|---|---|
| A | G | C | 0 |
| B | F | H | 0 |
| C | E | D | 1 |
| D | A | C | 0 |
| E | C | A | 1 |
| F | F | B | 1 |
| G | A | C | 0 |
| H | C | G | 1 |

**Approach hint:** Group by output first: output-0 states = {A, B, D, G}; output-1 states = {C, E, F, H}. Any pair from different groups is immediately X. Then apply implication chart or row matching within each group.

**Key observation:** D and G both have output=0 and both transition to (A, C) for (X=0, X=1) → **D ≡ G** (row matching finds this directly). Then check if further merges follow.

---

## Study Questions
1. What is FSM state minimization, and why is it useful on FPGAs?
2. What does it mean for two states to be equivalent? Give the formal definition.
3. Describe the Row Matching algorithm in 4 steps.
4. Why might Row Matching miss some state equivalences that the Implication Chart would find?
5. Describe the 4 steps of the Implication Chart algorithm.
6. In the Implication Chart, when is a cell immediately marked X? When do implied pairs cause an X to propagate?
7. For the "010"/"110" detector example: which pairs were immediately X? Which were found equivalent by propagation?
8. Why do S3 and S5 in the "010"/"110" detector always end up equivalent? What property of their next states causes this?
9. How many states does the "1010"/"0110" detector have after Row Matching? How does this compare to the implication chart's possible result?
10. In the student activity FSM (states A–H), which states are immediately non-equivalent due to different outputs?

## Common Pitfalls / Gotchas
- **Equivalent states require BOTH same output AND same (or equivalent) next states** — sharing only one is not enough. Many students forget to check next-state equivalence.
- **Row matching is iterative** — a single pass is rarely sufficient. You must repeat until the table stabilizes. Stopping after one pass often misses further reductions.
- **In the implication chart, X propagation continues until fixed point** — even after filling in Step 2, keep re-scanning Step 3 until no new X marks appear. Stopping early produces wrong results.
- **Same state paired with itself is trivially equivalent** — when an implied pair is (Sm, Sm), it is uncrossed and imposes no constraint. Do not accidentally treat (S0–S0) as a cross.
- **Row matching suboptimality example** — if Si→Sk and Sj→Sl, and Sk≡Sl was discovered in a later iteration, Si and Sj can only be merged in a subsequent iteration. If you only run one pass, you miss it.
- **After merging, replace ALL references** — when states S10 and S12 are merged to S'10, every occurrence of S10 and S12 in the next-state columns must be replaced. Missing even one reference corrupts the table.
- **Moore vs. Mealy output in equivalence check** — for Mealy FSMs, outputs depend on both state and input; check outputs for each input combination. For Moore FSMs, just check the state output.
- **The number of cells in an implication chart** = N(N-1)/2 for N states. For 7 states: 21 cells. Easy to miss a cell or mislabel a row/column — draw carefully.
