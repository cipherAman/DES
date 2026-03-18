# DES — Previous Year Subjective Questions with Solutions (2024)

---

## Q2: Number Representation & Boolean Maxterms

### (a) Represent (587)₁₀ in BCD, Excess-3, and 2421 codes

**BCD Code** (each digit → 4-bit standard binary):
```
5 → 0101    8 → 1000    7 → 0111
BCD: 0101 1000 0111
```

**Excess-3 Code** (each digit + 3):
```
5+3=8 → 1000    8+3=11 → 1011    7+3=10 → 1010
Excess-3: 1000 1011 1010
```

**2421 Code** (weighted code with weights 2,4,2,1):

| Digit | 2421 Code |
|-------|-----------|
| 5 | 1011 |
| 8 | 1110 |
| 7 | 1101 |

```
2421: 1011 1110 1101
```

### (b) Express f(A,B,C) = A̅B + AC̅ as Product of Maxterms

**Step 1:** Build truth table:

| A | B | C | A̅B | AC̅ | f = A̅B + AC̅ |
|---|---|---|-----|-----|--------------|
| 0 | 0 | 0 | 0 | 0 | 0 |
| 0 | 0 | 1 | 0 | 0 | 0 |
| 0 | 1 | 0 | 1 | 0 | 1 |
| 0 | 1 | 1 | 1 | 0 | 1 |
| 1 | 0 | 0 | 0 | 1 | 1 |
| 1 | 0 | 1 | 0 | 0 | 0 |
| 1 | 1 | 0 | 0 | 1 | 1 |
| 1 | 1 | 1 | 0 | 0 | 0 |

**f = 0 at rows:** 0, 1, 5, 7

**Product of Maxterms:** f = ΠM(0, 1, 5, 7)

```
f = (A+B+C)(A+B+C̅)(A̅+B+C̅)(A̅+B̅+C̅)
```

---

## Q3: Comparator & Sequential Circuit

### (a) 4-bit Comparator Design

**Equality:** Compare each bit position using XNOR:
```
Eᵢ = Aᵢ ⊙ Bᵢ     (1 if equal)
(A = B) = E₃ · E₂ · E₁ · E₀
```

**Greater than (A > B):** Check MSB first, proceed to LSB:
```
(A > B) = A₃B̅₃ + E₃·A₂B̅₂ + E₃·E₂·A₁B̅₁ + E₃·E₂·E₁·A₀B̅₀
```

**Less than:**
```
(A < B) = A̅₃B₃ + E₃·A̅₂B₂ + E₃·E₂·A̅₁B₁ + E₃·E₂·E₁·A̅₀B₀
```

Or simply: **(A < B) = (A > B)̄ · (A = B)̄**

### (b) Sequential Circuit Design with JK Flip-Flops

Given inputs E, F and JK flip-flop:

**Design steps:**
1. Create state table from specification
2. Assign states (binary encoding)
3. Fill JK excitation using excitation table:

| Q → Q⁺ | J | K |
|---------|---|---|
| 0 → 0  | 0 | X |
| 0 → 1  | 1 | X |
| 1 → 0  | X | 1 |
| 1 → 1  | X | 0 |

4. Use K-maps to derive J and K as functions of present state and inputs E, F
5. Draw circuit with JK flip-flops and combinational logic

---

## Q4: Decoder & Priority Encoder

### (a) 2-to-4 Decoder with Enable

**Circuit equations:**
```
D₀ = E · A̅₁ · A̅₀
D₁ = E · A̅₁ · A₀
D₂ = E · A₁ · A̅₀
D₃ = E · A₁ · A₀
```

**Truth Table:**

| E | A₁ | A₀ | D₀ | D₁ | D₂ | D₃ |
|---|-----|-----|-----|-----|-----|-----|
| 0 | X  | X  | 0  | 0  | 0  | 0  |
| 1 | 0  | 0  | 1  | 0  | 0  | 0  |
| 1 | 0  | 1  | 0  | 1  | 0  | 0  |
| 1 | 1  | 0  | 0  | 0  | 1  | 0  |
| 1 | 1  | 1  | 0  | 0  | 0  | 1  |

**Implementation:** 2 NOT gates + 4 three-input AND gates

### (b) Priority Encoder (4-to-2)

Highest active input gets priority. Includes **Valid (V)** bit.

| D₃ | D₂ | D₁ | D₀ | A₁ | A₀ | V |
|----|-----|-----|-----|-----|-----|---|
| 0  | 0  | 0  | 0  | X  | X  | 0 |
| 0  | 0  | 0  | 1  | 0  | 0  | 1 |
| 0  | 0  | 1  | X  | 0  | 1  | 1 |
| 0  | 1  | X  | X  | 1  | 0  | 1 |
| 1  | X  | X  | X  | 1  | 1  | 1 |

**Equations:**
```
A₁ = D₃ + D₂
A₀ = D₃ + D₁·D̅₂
V  = D₃ + D₂ + D₁ + D₀
```

---

## Q5: Shift Register & Counter

### (a) Shift Register with Parallel Load

Uses **4 D flip-flops + 2:1 MUX** at each input:
```
Dᵢ = LOAD · Pᵢ + LOAD̅ · Qᵢ₋₁     (shift mode: serial data from previous FF)
```

| LOAD | SHIFT | Operation |
|------|-------|-----------|
| 1 | X | Parallel load: Qᵢ ← Pᵢ |
| 0 | 1 | Shift right: Qᵢ ← Qᵢ₋₁ |

### (b) Up/Down Synchronous Counter (3-bit)

**Using T flip-flops:**

Up-count toggle: Tᵢ = Q₀·Q₁·...·Qᵢ₋₁
Down-count toggle: Tᵢ = Q̅₀·Q̅₁·...·Q̅ᵢ₋₁

**With UP/DOWN̅ control (M):**
```
T₀ = 1
T₁ = M·Q₀ + M̅·Q̅₀
T₂ = M·Q₀·Q₁ + M̅·Q̅₀·Q̅₁
```

---

## Q6: PLA & ROM

### (a) PLA Implementation

A **PLA (Programmable Logic Array)** has:
- Programmable AND array (creates product terms)
- Programmable OR array (sums the product terms)

**Design steps:**
1. Write minimized SOP expressions for all outputs
2. Identify shared product terms
3. Program AND array for each product term
4. Program OR array to connect product terms to outputs

**Example:** f₁ = AB + AC, f₂ = AB + BC

Shared term: AB → program once in AND array, connect to both OR outputs.

### (b) ROM-based Square Generator

A **ROM** stores the square values as a lookup table.

For 4-bit input (0–15), output = input²:

| Address (Input) | Data (Output = Input²) |
|---------|---------|
| 0000 (0) | 00000000 (0) |
| 0001 (1) | 00000001 (1) |
| 0010 (2) | 00000100 (4) |
| 0011 (3) | 00001001 (9) |
| 0100 (4) | 00010000 (16) |
| ... | ... |
| 1111 (15) | 11100001 (225) |

**ROM size:** 16 words × 8 bits = **16 × 8 ROM** (4 address lines, 8 data lines)

---

## Q7: Short Answers (All Five Answered)

### (a) NOR Realization of f = AB + CD

```
f = AB + CD
  = (A̅+B̅)̄ + (C̅+D̅)̄        (De Morgan's: AB = (A̅+B̅)̄)

Using NOR:
Step 1: NOR(A,A) = A̅
Step 2: NOR(B,B) = B̅  
Step 3: NOR(A̅,B̅) = (A̅+B̅)̄ = AB
Similarly for CD
Step 4: Get A̅B̅ and C̅D̅ using NOR, then apply De Morgan's

f = ((AB + CD)̄)̄ = NOR(NOR(AB), NOR(CD))... 

Simplified: f = ((AB)̅ · (CD)̅)̅ — apply NOR-NOR two-level implementation.
```

### (b) 9's and 10's Complement

For decimal number **N** with **n** digits:

```
9's complement = (10ⁿ − 1) − N      (subtract each digit from 9)
10's complement = (10ⁿ) − N = 9's complement + 1
```

**Example:** N = 3456 (4 digits)
```
9's complement = 9999 − 3456 = 6543
10's complement = 6543 + 1 = 6544
```

### (c) K-map Simplification

**Example:** f(A,B,C,D) = Σm(0,1,2,5,8,9,10)

```
K-map:
        CD
AB\   00  01  11  10
00 |  1   1   0   1
01 |  0   1   0   0
11 |  0   0   0   0
10 |  1   1   0   1

Groups:
- {0,1,8,9} → B̅C̅
- {0,2,8,10} → B̅D̅
- {5} → A̅BC̅D

f = B̅C̅ + B̅D̅ + A̅BC̅D
```

### (d) Register Design

An **n-bit register** using D flip-flops:
- n D flip-flops with common clock
- Parallel data inputs D₀ to Dₙ₋₁
- Parallel outputs Q₀ to Qₙ₋₁
- Optional: LOAD enable, asynchronous CLEAR

```
With LOAD control:
  D_input of FFᵢ = LOAD · Dataᵢ + LOAD̅ · Qᵢ
```

### (e) NAND Realization of f = AB + CD

**Step 1:** Start with SOP expression:
```
f = AB + CD
```

**Step 2:** Apply double complement:
```
f = (AB + CD)̿
```

**Step 3:** Apply De Morgan's on the inner complement:
```
f = ((AB)̄ · (CD)̄)̄
```

**Step 4:** This is NAND of NANDs — a **two-level NAND-NAND** circuit!

```
Gate 1: P = A NAND B = (AB)̄
Gate 2: Q = C NAND D = (CD)̄
Gate 3: f = P NAND Q = ((AB)̄ · (CD)̄)̄ = AB + CD  ✓
```

**Total: 3 NAND gates**

**General Rule:** Any SOP expression → NAND-NAND implementation:
- **First level:** One NAND gate per product term (replace AND gates)
- **Second level:** One NAND gate combining all first-level outputs (replace OR gate)
- Single-variable terms need a NAND inverter (e.g., A alone → NAND(A,A) = A̅, then feed to second level)

---

*End of 2024 Subjective Solutions*
