# DES — Previous Year Subjective Questions with Solutions (2023)

---

## Q2: CLA & MUX Implementation

### (a) Carry Look-Ahead Adder (CLA)

**Generate & Propagate signals:**
```
Gᵢ = Aᵢ · Bᵢ       (carry generated when both bits = 1)
Pᵢ = Aᵢ ⊕ Bᵢ       (carry propagated when one bit = 1)
```

**Expanded carry equations (4-bit CLA):**
```
C₁ = G₀ + P₀·C₀
C₂ = G₁ + P₁·G₀ + P₁·P₀·C₀
C₃ = G₂ + P₂·G₁ + P₂·P₁·G₀ + P₂·P₁·P₀·C₀
C₄ = G₃ + P₃·G₂ + P₃·P₂·G₁ + P₃·P₂·P₁·G₀ + P₃·P₂·P₁·P₀·C₀
```

**Sum:** Sᵢ = Pᵢ ⊕ Cᵢ

**Advantage over Ripple Carry:** All carries computed in **O(1)** — just 2 gate delays, vs O(n) for ripple carry.

### (b) Implement f(A,B,C) using MUX

**Example:** f = Σm(1, 2, 6, 7) using 4:1 MUX

Use A, B as select lines; express in terms of C:

| A | B | Minterms | f in terms of C | MUX Input |
|---|---|----------|-----------------|-----------|
| 0 | 0 | m₀=0, m₁=1 | C | I₀ = C |
| 0 | 1 | m₂=1, m₃=0 | C̅ | I₁ = C̅ |
| 1 | 0 | m₄=0, m₅=0 | 0 | I₂ = 0 |
| 1 | 1 | m₆=1, m₇=1 | 1 | I₃ = 1 |

Connect: S₁=A, S₀=B, I₀=C, I₁=C̅, I₂=GND, I₃=VCC

---

## Q3: Mealy vs Moore, Full Adder, Gray Code Counter

### (a) Mealy vs Moore

| Feature | Moore | Mealy |
|---------|-------|-------|
| Output depends on | State only | State + Input |
| Output notation | Inside state circle | On transition arrows |
| States needed | More (typically) | Fewer |
| Output timing | Synchronized to clock | Can change asynchronously with input |
| Glitches | Less prone | More prone |
| Response speed | Slower (1 clock delay) | Faster |

**Moore example:** Even parity checker — output depends only on whether state is EVEN or ODD.

**Mealy example:** Sequence detector "101" — output depends on current state AND the current input bit.

### (b) Full Adder (VHDL)

```vhdl
library IEEE;
use IEEE.STD_LOGIC_1164.ALL;

entity full_adder is
    Port ( A    : in  STD_LOGIC;
           B    : in  STD_LOGIC;
           Cin  : in  STD_LOGIC;
           Sum  : out STD_LOGIC;
           Cout : out STD_LOGIC);
end full_adder;

architecture Behavioral of full_adder is
begin
    Sum  <= A XOR B XOR Cin;
    Cout <= (A AND B) OR (Cin AND (A XOR B));
end Behavioral;
```

### (c) Gray Code Counter (3-bit)

**Sequence:** 000 → 001 → 011 → 010 → 110 → 111 → 101 → 100 → 000

**Design:** Use D flip-flops. Create state table and derive D₂, D₁, D₀ using K-maps.

| Present (G₂G₁G₀) | Next (G₂G₁G₀) |
|-------|------|
| 000 | 001 |
| 001 | 011 |
| 011 | 010 |
| 010 | 110 |
| 110 | 111 |
| 111 | 101 |
| 101 | 100 |
| 100 | 000 |

Use K-maps for each Dᵢ = f(G₂, G₁, G₀) to get minimized excitation equations.

---

## Q4: K-map & State Diagram with T FF

### (a) K-map + NAND Implementation

**Example:** f(A,B,C,D) = Σm(0,1,2,4,5,6,8,9,12,13,14)

**Step 1:** Fill K-map and group:
```
        CD
AB\   00  01  11  10
00 |  1   1   0   1
01 |  1   1   0   1
11 |  1   1   0   1
10 |  1   1   0   0
```

**Simplified:** f = C̅ + A̅D̅ (or similar based on groupings)

**NAND-NAND conversion:**
```
f = C̅ + A̅D̅
  = ((C̅)̄ · (A̅D̅)̄)̄           (double complement + De Morgan's)
  = NAND(NAND(C̅, C̅), NAND(A̅, D̅))
```

### (b) State Diagram → T Flip-Flop Circuit

**Steps:**
1. From state diagram, create state table (present state, input, next state, output)
2. Assign binary codes and fill transition table
3. For each FF, find T using: **T = Q ⊕ Q⁺**
4. Use K-maps to minimize T equations
5. Draw circuit

---

## Q5: Universal Shift Register & Counter

### (a) Universal Shift Register

Uses **4:1 MUX** at each FF input with 2 mode bits (S₁, S₀):

| S₁ | S₀ | Operation | MUX Input |
|----|-----|-----------|-----------|
| 0  | 0  | Hold | Qᵢ (own output) |
| 0  | 1  | Shift Right | Qᵢ₊₁ (from left neighbor) |
| 1  | 0  | Shift Left | Qᵢ₋₁ (from right neighbor) |
| 1  | 1  | Parallel Load | Dᵢ (external data) |

### (b) Up/Down Counter

```
T₀ = 1                                  (always toggles)
T₁ = M·Q₀ + M̅·Q̅₀                      (M=1: up, M=0: down)
T₂ = M·Q₀·Q₁ + M̅·Q̅₀·Q̅₁
```

### (c) Boolean Simplification

**Example:** Simplify f = A̅BC + AB̅C + ABC̅ + ABC

```
f = A̅BC + AB̅C + ABC̅ + ABC
  = A̅BC + AB̅C + AB(C̅ + C)
  = A̅BC + AB̅C + AB
  = A̅BC + A(B̅C + B)
  = A̅BC + A(B + C)              (Simplification: B̅C + B = B + C)
  = A̅BC + AB + AC
  = BC(A̅ + A) + AC... wait, let me redo:
  
f = A̅BC + AB̅C + ABC̅ + ABC
  = BC(A̅ + A) + AB(C̅ + C)... no, AB is from ABC̅+ABC, and A̅BC is separate
  
f = A̅BC + AB̅C + ABC̅ + ABC
Group: (A̅BC + ABC) = BC,  (ABC̅ + ABC) = AB,  (AB̅C + ABC) = AC
f = AB + AC + BC
```

---

## Q6: Universal Gates & 2's Complement

### (a) Why NAND and NOR are Universal Gates

Any logic function can be built using **NAND only** or **NOR only**:

**Using NAND:**
```
NOT A     = A NAND A
A AND B   = (A NAND B) NAND (A NAND B)
A OR B    = (A NAND A) NAND (B NAND B)
```

**Using NOR:**
```
NOT A     = A NOR A
A OR B    = (A NOR B) NOR (A NOR B)
A AND B   = (A NOR A) NOR (B NOR B)
```

### (b) 2's Complement Subtraction

**Rule:** A − B = A + (2's complement of B)

**Example:** 25 − 12 (8-bit)
```
25  = 00011001
12  = 00001100
-12 = 11110100  (flip bits: 11110011, add 1: 11110100)

  00011001
+ 11110100
----------
1 00001101 = 13   (discard carry)  ✓
```

**Example:** 12 − 25 (8-bit)
```
 12 = 00001100
-25 = 11100111  (flip: 11100110, +1: 11100111)

  00001100
+ 11100111
----------
  11110011 → negative (MSB=1)
  2's comp of result: 00001101 = 13
  Answer: −13 ✓
```

---

## Q7: Short Answers (All Four Answered)

### (a) CMOS NAND Gate

```
     VDD
      │
  A─┤ PMOS ├─┐
      │       ├── Y = (AB)̄
  B─┤ PMOS ├─┘
      │
  A─┤ NMOS ├
      │
  B─┤ NMOS ├
      │
     GND
```

- **PMOS in parallel** (pull-up): Either A=0 OR B=0 → Y = 1
- **NMOS in series** (pull-down): Both A=1 AND B=1 → Y = 0
- **Transistor count:** 4 (2 PMOS + 2 NMOS)

### (b) Half Adder using ROM

A ROM with **2 address lines** (A, B) and **2 data lines** (Sum, Carry):

| Address (AB) | Sum | Carry |
|------|-----|-------|
| 00 | 0 | 0 |
| 01 | 1 | 0 |
| 10 | 1 | 0 |
| 11 | 0 | 1 |

**ROM size:** 4 × 2 ROM (2 address bits, 2 data bits)

### (c) XOR using Universal Gates

**XOR using NAND only (4 NAND gates):**
```
A ⊕ B = [(A NAND (A NAND B)) NAND (B NAND (A NAND B))]

Gate 1: P = A NAND B
Gate 2: Q = A NAND P
Gate 3: R = B NAND P
Gate 4: Y = Q NAND R  → A ⊕ B
```

### (d) Twisted Ring (Johnson) Counter

Feedback: **Q̅ of last FF → D of first FF**

**4-bit Johnson counter sequence (8 states):**
```
0000 → 1000 → 1100 → 1110 → 1111 → 0111 → 0011 → 0001 → 0000
```

**Properties:** 2n states for n FFs; each state decoded with a single 2-input AND gate.

---

*End of 2023 Subjective Solutions*
