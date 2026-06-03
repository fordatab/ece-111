# Lecture 15: SHA-256 Concepts — Cryptographic Hashing, SHA-256 Algorithm, Bitcoin Application

## Overview
This lecture covers the 6 properties of secure cryptographic hash functions, the SHA family (SHA-1/2/3), the complete SHA-256 algorithm (5 steps: padding, initialization, word expansion, 64-round compression, output), and SHA-256 applications (passwords, file integrity, blockchain). The final project (simplified_sha256 RTL module) is introduced with its FSM design.

## Key Concepts
- **Cryptographic hash function** — maps arbitrary-size message to fixed-size digest; must have 6 security properties
- **6 properties**: Compression, Avalanche Effect, Determinism, One-Way (Pre-Image Resistant), Collision Resistance, Efficient
- **SHA-256** — member of SHA-2 family; designed by NSA/NIST; 256-bit output; processes input in 512-bit blocks
- **SHA-256 Algorithm**: 5 steps — pad message → initialize H0..H7 and k[0..63] → process blocks (word expand + 64 rounds) → update hash → output
- **Word expansion** — first 16 words come directly from message block; words 16..63 computed via rotate/shift/XOR of earlier words
- **64-round compression** — each round uses functions Ch (choose), Σ1, Maj, Σ0 plus round constant K[t] and expanded word W[t]
- **Final project FSM** — 5 states: IDLE→READ→BLOCK→COMPUTE→WRITE

## Important Details

### 6 Properties of Secure Cryptographic Hash Functions

| Property | Definition |
|---|---|
| **Compression** | Output is fixed size regardless of input size |
| **Avalanche Effect** | Tiny change in input → dramatically different output hash |
| **Determinism** | Same input always produces the same output (on any system) |
| **One-Way (Pre-Image Resistant)** | Practically impossible to reverse: cannot get M from hash(M) |
| **Collision Resistance** | Practically impossible to find two different inputs with the same digest |
| **Efficient** | Hash computed quickly |

**SHA-1 Broken**: In 2017 (SHAttered attack by CWI/Google), two different PDF files were produced with the same SHA-1 hash. Required 9.2 × 10^18 SHA-1 compressions. SHA-256 was unaffected — the two PDFs have different SHA-256 hashes.

---

### SHA Family Comparison

| Algorithm | Input limit | Output size | Status |
|---|---|---|---|
| SHA-1 | ≤2^64 bits | 160 bits | **Broken** (collision found) |
| SHA-2 (includes SHA-256) | ≤2^64 bits | 224/256/384/512 bits | Secure |
| SHA-3 | ≤2^128 bits | 512 bits | Secure (different design) |

**SHA-256 general assumptions:**
- Input message must be ≤ 2^64 bits
- Message is processed in **512-bit blocks** sequentially
- Output digest = **256 bits**

---

### SHA-256 Algorithm: 5 Steps

#### Step 1: Pad the Input Message
1. Append a single **"1" bit** immediately after the last message bit
2. Append **"0" bits** until message length ≡ 448 mod 512 (i.e., 64 bits short of the next 512 multiple)
3. Append the **original message length as a 64-bit big-endian integer** in the last 64 bits

Result: padded message is exactly N × 512 bits.

```
[  Message M (L bits)  | 1 | 0...0 | Message length (64 bits) ]
                                    ←————————— P bits ————————→
                        ←—————————— N × 512 bits ——————————————→
```

**Padding worked example**: 640-bit message → requires **2 blocks** (1024 bits total)
- Block 1: first 512 bits (words 0..15)
- Block 2: 4 words of message (128 bits) + "1" bit + **256 padding 0-bits** + 64-bit length (640) = 512 bits

#### Step 2: Not a separate step — see initialization below.

#### Step 3: Initialize Message Digest Buffers
Eight 32-bit initial hash values (fractional parts of square roots of first 8 primes):
```
H0 = 6a09e667    H4 = 510e527f
H1 = bb67ae85    H5 = 9b05688c
H2 = 3c6ef372    H6 = 1f83d9ab
H3 = a54ff53a    H7 = 5be0cd19
```

Sixty-four 32-bit round constants (fractional parts of cube roots of first 64 primes):
```
k[0..63] := 0x428a2f98, 0x71374491, 0xb5c0fbcf, 0xe9b5dba5, 0x3956c25b,
             0x59f111f1, 0x923f82a4, 0xab1c5ed5, ... (64 values total)
```

#### Step 4: Message Processing (per 512-bit block)
For each message block M_j:

**4a. Initialize working variables from current hash:**
```
(A, B, C, D, E, F, G, H) = (H0, H1, H2, H3, H4, H5, H6, H7)
```

**4b. Word Expansion (generate 64 words W[0..63] from 16-word block):**
```
for t = 0 to 63:
  if t < 16:
    W[t] = t-th 32-bit word of block M_j   // directly from message
  else:
    s0   = ROTR(W[t-15], 7) XOR ROTR(W[t-15], 18) XOR SHR(W[t-15], 3)
    s1   = ROTR(W[t-2], 17) XOR ROTR(W[t-2], 19)  XOR SHR(W[t-2], 10)
    W[t] = W[t-16] + s0 + W[t-7] + s1
```

**4c. SHA-256 Operation (64 rounds, t = 0..63):**
```
for t = 0 to 63:
  S0  = ROTR(A, 2)  XOR ROTR(A, 13) XOR ROTR(A, 22)    // Σ0
  maj = (A AND B) XOR (A AND C) XOR (B AND C)            // Majority
  t2  = S0 + maj

  S1  = ROTR(E, 6)  XOR ROTR(E, 11) XOR ROTR(E, 25)    // Σ1
  ch  = (E AND F) XOR ((NOT E) AND G)                    // Choose
  t1  = H + S1 + ch + K[t] + W[t]

  (A, B, C, D, E, F, G, H) = (t1+t2, A, B, C, D+t1, E, F, G)
```

**4d. Update hash values after all 64 rounds:**
```
H0 = H0 + A    H4 = H4 + E
H1 = H1 + B    H5 = H5 + F
H2 = H2 + C    H6 = H6 + G
H3 = H3 + D    H7 = H7 + H
```
Then process next block (return to 4a with updated H0..H7).

#### Step 5: Output
After all blocks are processed, the **256-bit hash = H0 || H1 || H2 || H3 || H4 || H5 || H6 || H7**.

---

### SHA-256 Applications
1. **Password storage**: Databases store `hash(password)`, not plaintext. At login, hash the entered password and compare against stored hash. If passwords are never stored, a stolen database can't reveal them directly.
2. **File integrity**: Publisher releases `hash(goodFile)`. Receiver hashes downloaded file; a match proves no tampering. Relies on collision resistance.
3. **Blockchain (Bitcoin)**: Each block contains the SHA-256 hash of the previous block, chaining them. Tampering with any block invalidates all subsequent block hashes. Miners compete to find a nonce such that `SHA256(SHA256(blockHeader))` starts with enough leading zeros.

---

### Final Project: `simplified_sha256` RTL Module

**Interface:**
```systemverilog
module simplified_sha256(
  input  logic        clk, reset_n,
  input  logic        start,
  input  logic [15:0] message_addr,    // word address in testbench memory
  input  logic [15:0] output_addr,     // word address for output hash
  output logic        done,
  // Memory interface
  output logic        mem_clk,
  output logic [15:0] mem_addr,
  output logic        mem_we,
  output logic [31:0] mem_write_data,
  input  logic [31:0] mem_read_data
);
```
- Message size hardcoded to **20 words (640 bits)**
- Testbench memory: `dpsram[0:16383]` (16K × 32-bit words)
- Final hash H0..H7 written to `output_addr` through `output_addr+7`

**FSM Design — 5 States:**

| State | Description |
|---|---|
| **IDLE** | Wait for `start=1`; initialize H0..H7 to fixed values, A..H, memory pointers |
| **READ** | Read 640-bit message from memory 32 bits at a time (20 reads, incrementing address) |
| **BLOCK** | Create two 512-bit message blocks; block 1 = words 0..15; block 2 = words 16..19 + "1" + padding 0s + length 640; check NUM_OF_BLOCKS < 2 |
| **COMPUTE** | Word expansion (W[0..15] from block, W[16..63] via s0/s1 formula); 64 rounds of SHA-256 operation; add A..H to H0..H7; increment block counter; go back to BLOCK |
| **WRITE** | Write H0..H7 to memory at output_addr..output_addr+7; set done=1; go to IDLE |

```
IDLE → READ (start=1)
READ → BLOCK (after 20 reads)
BLOCK → COMPUTE (NUM_OF_BLOCKS < 2)
BLOCK → WRITE (NUM_OF_BLOCKS ≥ 2, all blocks processed)
COMPUTE → BLOCK (after completing one block's 64 rounds + hash update)
WRITE → IDLE (done=1)
```

**Second message block structure (for 640-bit message):**
```
[ W[16] | W[17] | W[18] | W[19] | 1 | 0...0 (256 bits) | 640 (64 bits) ]
 ←—4 words—→   ←—1 bit—→←—pad 0s—→                    ←—msg length—→
                              ←—————————— 512 bits total ———————————————→
```

---

## Study Questions
1. List the 6 properties of a secure cryptographic hash function and define each in one sentence.
2. What is the avalanche effect? Give an example from the slides.
3. Why is SHA-1 no longer considered secure? What was demonstrated by the SHAttered attack?
4. How does SHA-256 differ from SHA-1 in output size and security status?
5. How is a 640-bit message padded for SHA-256? How many blocks result, and what goes in the last block?
6. What are the 8 initial hash values H0..H7 used in SHA-256? (Name them by hex prefix: 6a09e667, bb67ae85...)
7. In word expansion, how is W[t] computed for t ≥ 16? What operations are used?
8. Write the formula for t1 and t2 in one SHA-256 round. What are the Ch and Maj functions?
9. After all 64 rounds of a block, how are the working variables A..H used to update H0..H7?
10. Describe the 5 FSM states for the simplified_sha256 project and what each does.
11. Why does a 640-bit message require exactly 2 processing blocks in SHA-256?
12. How does Bitcoin use SHA-256? What does a miner try to find?

## Common Pitfalls / Gotchas
- **Padding adds at minimum 1 bit + 64-bit length** — even if the message already ends at a 512-bit boundary, a new block must be added for the padding.
- **Word expansion is per-block** — W[0..15] are reset from each new message block M_j; W[16..63] are recomputed each block. Do not carry W values across blocks.
- **Working variables A..H reset per block** — they are re-initialized from H0..H7 at the start of each block's 64 rounds.
- **H0..H7 accumulate across blocks** — the final H values from block j feed as initial H values into block j+1. Only the final block's H0..H7 is the output.
- **All arithmetic is 32-bit modular (mod 2^32)** — addition of W values, t1, t2 all wrap at 32 bits; no overflow/carry propagated.
- **ROTR vs SHR** — word expansion uses ROTR (circular rotate right) AND SHR (logical shift right, fills zeros). These are NOT interchangeable.
- **K[t] constants are fixed** — derived from cube roots of first 64 primes; they are the same for every message block and every call.
- **Second block structure (640-bit message)** — words 16..19 come from message, then exactly 1 bit set to "1", then 256 zeros, then the 64-bit message length 640. The bit-level layout must be exact.
- **Memory is word-addressed** — `message_addr` and `output_addr` are 32-bit word addresses (not byte addresses). Each read/write moves the pointer by 1 word.
- **SHA-256 is NOT encryption** — it is one-way; you cannot decrypt a hash. It is also NOT a keyed MAC; anyone can compute the hash of any message.
