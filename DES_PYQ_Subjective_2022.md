# DES — Previous Year Subjective Questions with Solutions (2022)

---

## Q2: Boolean Laws, XOR using NOR, K-map

### (a) Boolean Algebra Laws

| Law | OR Form | AND Form |
|-----|---------|----------|
| **Identity** | A + 0 = A | A · 1 = A |
| **Null** | A + 1 = 1 | A · 0 = 0 |
| **Idempotent** | A + A = A | A · A = A |
| **Complement** | A + A̅ = 1 | A · A̅ = 0 |
| **Involution** | (A̅)̅ = A | (A̅)̅ = A |
| **Commutative** | A + B = B + A | A·B = B·A |
| **Associative** | (A+B)+C = A+(B+C) | (AB)C = A(BC) |
| **Distributive** | A(B+C) = AB+AC | A+BC = (A+B)(A+C) |
| **Absorption** | A + AB = A | A(A+B) = A |
| **De Morgan's** | (A+B)̅ = A̅·B̅ | (AB)̅ = A̅+B̅ |
| **Consensus** | AB+A̅C+BC = AB+A̅C | (A+B)(A̅+C)(B+C) = (A+B)(A̅+C) |

### (b) XOR using NOR Gates (5 NOR gates)

```
A ⊕ B = AB̅ + A̅B

Using NOR:
Gate 1: P = A NOR B = (A+B)̅
Gate 2: Q = A NOR A = A̅
Gate 3: R = B NOR B = B̅
Gate 4: S = Q NOR R = (A̅+B̅)̅ = AB    ← De Morgan's
Gate 5: Y = P NOR S = ((A+B)̅ + AB)̅
       = (A+B) · (AB)̅                ← De Morgan's
       = (A+B)(A̅+B̅)
       = A⊕B  ✓
```

### (c) K-map Simplification

**Example:** f(A,B,C,D) = Σm(0,2,5,7,8,10,13,15)

```
        CD
AB\   00  01  11  10
00 |  1   0   0   1
01 |  0   1   1   0
11 |  0   1   1   0
10 |  1   0   0   1

Groups:
{0,2,8,10} → B̅D̅
{5,7,13,15} → BD

f = B̅D̅ + BD = B ⊙ D = (B ⊕ D)̅
```

---

## Q3: Subtractor & Adder, MUX

### (a) Full Subtractor

Computes **Difference** and **Borrow** for A − B − Bᵢₙ.

| A | B | Bᵢₙ | Diff | Bₒᵤₜ |
|---|---|------|------|-------|
| 0 | 0 | 0 | 0 | 0 |
| 0 | 0 | 1 | 1 | 1 |
| 0 | 1 | 0 | 1 | 1 |
| 0 | 1 | 1 | 0 | 1 |
| 1 | 0 | 0 | 1 | 0 |
| 1 | 0 | 1 | 0 | 0 |
| 1 | 1 | 0 | 0 | 0 |
| 1 | 1 | 1 | 1 | 1 |

**Equations:**
```
Difference = A ⊕ B ⊕ Bᵢₙ
Borrow_out = A̅·B + A̅·Bᵢₙ + B·Bᵢₙ = A̅·Bᵢₙ + A̅·B + B·Bᵢₙ
```

### (b) Full Adder using Half Adders

A **Full Adder = 2 Half Adders + 1 OR gate**:

```
Half Adder 1: S₁ = A ⊕ B,     C₁ = A·B
Half Adder 2: Sum = S₁ ⊕ Cᵢₙ,  C₂ = S₁·Cᵢₙ
Carry_out = C₁ OR C₂ = A·B + (A⊕B)·Cᵢₙ
```

### (c) MUX Implementation of Boolean Function

Same method as 2023 Q2(b) — use Shannon's expansion. Choose n−1 variables as select lines, express function in terms of the remaining variable for each select combination.

---

## Q4: K-map & Quine-McCluskey

### (a) K-map Simplification

Standard K-map procedure:
1. Place 1s/0s/don't-cares in the map
2. Group 1s in powers of 2 (largest possible)
3. Each group → one product term
4. OR all product terms → minimized SOP

### (b) Quine-McCluskey Method

**Example:** f = Σm(0,1,2,5,6,7,8,9,10,14)

**Step 1:** Group by number of 1s

| Group | Minterm | Binary |
|-------|---------|--------|
| 0 | 0 | 0000 |
| 1 | 1,2,8 | 0001,0010,1000 |
| 2 | 5,6,9,10 | 0101,0110,1001,1010 |
| 3 | 7,14 | 0111,1110 |

**Step 2:** Combine adjacent groups (differ by 1 bit), mark combined terms ✓

**Step 3:** Repeat until no more combinations

**Step 4:** Unchecked terms = **Prime Implicants**

**Step 5:** Build PI chart, find **Essential PIs** (columns with single ×)

**Step 6:** Select minimum cover → Final expression

---

## Q5: JK Race Condition, T→D, SR Excitation

### (a) Race Condition in JK Flip-Flop

When J=K=1 (toggle mode), if the FF is **level-triggered**:
- While Clock=1, Q toggles → Q̅ toggles → Q toggles again... **oscillation!**
- The output **races** between 0 and 1 during the entire HIGH phase

**Solutions:**
1. **Master-Slave JK FF** — samples only once per clock cycle
2. **Edge-triggered JK FF** — responds only at the clock edge
3. Make clock pulse width < propagation delay (impractical)

### (b) T Flip-Flop → D Flip-Flop Conversion

**Goal:** Make a T FF behave like a D FF.

**D FF characteristic:** Q⁺ = D
**T FF characteristic:** Q⁺ = T ⊕ Q

Set them equal: **D = T ⊕ Q** → solve for T:

```
T = D ⊕ Q
```

**Circuit:** XOR gate with inputs D and Q (feedback), output to T input.

### (c) SR Flip-Flop Excitation Table

| Q | Q⁺ | S | R |
|---|-----|---|---|
| 0 | 0  | 0 | X |
| 0 | 1  | 1 | 0 |
| 1 | 0  | 0 | 1 |
| 1 | 1  | X | 0 |

**Usage:** In sequential circuit design, given desired Q→Q⁺ transition, read needed S and R values.

---

## Q6: Shift Register & Counters

### (a) Universal Shift Register

4 operations using 2 mode bits (S₁S₀) and 4:1 MUX per FF:

| S₁S₀ | Operation |
|------|-----------|
| 00 | Hold (Qᵢ → Dᵢ) |
| 01 | Shift Right (Qᵢ₊₁ → Dᵢ) |
| 10 | Shift Left (Qᵢ₋₁ → Dᵢ) |
| 11 | Parallel Load (Pᵢ → Dᵢ) |

### (b) Ripple Counter (Asynchronous)

- Chain of T FFs (T=1) or JK FFs (J=K=1)
- Q of each FF → CLK of next FF
- FF₀ toggles at CLK frequency, FF₁ at CLK/2, FF₂ at CLK/4...

**4-bit ripple counter** counts 0000 → 1111 (mod-16).

**Disadvantage:** Cumulative delay (n × t_prop). Decoded outputs may **glitch**.

### (c) Up/Down Counter

Uses mode control M:
```
T₀ = 1
T₁ = M·Q₀ + M̅·Q̅₀
T₂ = M·Q₀Q₁ + M̅·Q̅₀Q̅₁
```

---

## Q7: Short Answers (All Five Answered)

### (a) RAM (Random Access Memory)

- **Read/Write** memory — data can be stored and retrieved
- **Volatile** — data lost when power is removed
- **Structure:** Array of storage cells addressed by address decoder
- **Types:** SRAM (flip-flop based, fast), DRAM (capacitor based, dense)
- **Organization:** 2ⁿ × m (n address bits, m data bits)

### (b) PLA (Programmable Logic Array)

- **Both AND and OR arrays are programmable**
- Implements multiple Boolean functions in minimized SOP form
- More flexible than ROM (only needed product terms are implemented)
- Fewer gates than ROM but more complex to program

**Comparison:** ROM = fixed AND + programmable OR | PAL = programmable AND + fixed OR | PLA = both programmable

### (c) CMOS Characteristics

- **Zero static power** (no DC path V_DD → GND)
- **Full rail output** swing (V_DD or GND)
- **High noise margins**
- **Dynamic power:** P = α·C_L·V²_DD·f
- **NAND:** PMOS parallel + NMOS series (4 transistors)
- **NOR:** PMOS series + NMOS parallel (4 transistors)

### (d) Ring Counter

- Shift register with **direct feedback** (Q_last → D_first)
- **n states** using n FFs (one-hot encoding)
- Initial state: only one FF = 1
- **No decoding needed** — each FF output = one state

**4-bit sequence:** 1000 → 0100 → 0010 → 0001 → 1000

### (e) ECL (Emitter Coupled Logic)

- **Fastest bipolar logic** family
- Uses **differential amplifier** (emitter-coupled pair)
- Transistors operate in **active region** (never saturate → no storage delay)
- Output: **emitter follower** (low impedance)
- Small voltage swing (~0.8V) → fast switching
- **Disadvantage:** High power consumption, low noise margin

---

*End of 2022 Subjective Solutions*
