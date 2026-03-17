# UNIT 2: COMBINATIONAL & SEQUENTIAL CIRCUIT BUILDING BLOCKS — Detailed Exam Notes

---

## Table of Contents

### Part A: Combinational Circuit Building Blocks
1. [Multiplexers (MUX)](#1-multiplexers-mux)
2. [Decoders](#2-decoders)
3. [Encoders](#3-encoders)
4. [Code Converters](#4-code-converters)
5. [Arithmetic Comparison Circuits (Comparators)](#5-arithmetic-comparison-circuits-comparators)

### Part B: Sequential Circuit Building Blocks
6. [Introduction to Sequential Circuits](#6-introduction-to-sequential-circuits)
7. [Basic Latch (SR Latch)](#7-basic-latch-sr-latch)
8. [Gated SR Latch](#8-gated-sr-latch)
9. [Gated D Latch](#9-gated-d-latch)
10. [Master-Slave and Edge-Triggered Flip-Flops](#10-master-slave-and-edge-triggered-flip-flops)
11. [D Flip-Flop](#11-d-flip-flop)
12. [T Flip-Flop](#12-t-flip-flop)
13. [JK Flip-Flop](#13-jk-flip-flop)
14. [Registers](#14-registers)
15. [Counters](#15-counters)
16. [Reset Synchronization](#16-reset-synchronization)
17. [Other Types of Counters](#17-other-types-of-counters)

---

# PART A: COMBINATIONAL CIRCUIT BUILDING BLOCKS

> **Combinational circuits** are circuits whose outputs depend **only on the current inputs** — they have no memory. The output is a pure function of the present inputs.

---

## 1. Multiplexers (MUX)

### 1.1 What is a Multiplexer?

A **multiplexer (MUX)** is a combinational circuit that selects **one of many inputs** and directs it to a single output, based on **select lines**.

- Also called a **data selector**
- A **2ⁿ-to-1 MUX** has:
  - **2ⁿ data inputs** (I₀ to I₂ⁿ₋₁)
  - **n select lines** (S₀ to Sₙ₋₁)
  - **1 output** (Y)

![Multiplexer and Decoder — Block diagrams, gate-level implementations, and function tables](multiplexer_decoder.png)

### 1.2 2-to-1 Multiplexer

| S | Y |
|---|---|
| 0 | I₀ |
| 1 | I₁ |

**Boolean Expression:**

```
Y = S̅·I₀ + S·I₁
```

**Implementation:** 1 NOT gate + 2 AND gates + 1 OR gate

### 1.3 4-to-1 Multiplexer

| S₁ | S₀ | Y |
|----|-----|---|
| 0  | 0  | I₀ |
| 0  | 1  | I₁ |
| 1  | 0  | I₂ |
| 1  | 1  | I₃ |

**Boolean Expression:**

```
Y = S̅₁·S̅₀·I₀ + S̅₁·S₀·I₁ + S₁·S̅₀·I₂ + S₁·S₀·I₃
```

### 1.4 8-to-1 Multiplexer

Has **8 data inputs** (I₀–I₇), **3 select lines** (S₂, S₁, S₀), and **1 output**.

```
Y = S̅₂·S̅₁·S̅₀·I₀ + S̅₂·S̅₁·S₀·I₁ + S̅₂·S₁·S̅₀·I₂ + S̅₂·S₁·S₀·I₃
  + S₂·S̅₁·S̅₀·I₄ + S₂·S̅₁·S₀·I₅ + S₂·S₁·S̅₀·I₆ + S₂·S₁·S₀·I₇
```

### 1.5 Implementing Boolean Functions Using MUX

**Any Boolean function of n variables** can be implemented using a **2ⁿ⁻¹-to-1 MUX** (one fewer select line than variables).

**Method (Shannon's Expansion):**

1. Choose one variable as the **remaining input** (usually the one appearing most often)
2. Use the other (n−1) variables as **select lines**
3. For each select combination, determine what the output should be in terms of the remaining variable (0, 1, the variable, or its complement)
4. Connect 0, 1, the variable, or its complement to the corresponding MUX data input

**Example:** Implement f(A,B,C) = Σm(1, 2, 6, 7) using a 4-to-1 MUX

Use A, B as select lines; express f in terms of C:

| A | B | f | In terms of C |
|---|---|---|---------------|
| 0 | 0 | f(0,0,C): m₀=0, m₁=1 → f = C | I₀ = C |
| 0 | 1 | f(0,1,C): m₂=1, m₃=0 → f = C̅ | I₁ = C̅ |
| 1 | 0 | f(1,0,C): m₄=0, m₅=0 → f = 0 | I₂ = 0 |
| 1 | 1 | f(1,1,C): m₆=1, m₇=1 → f = 1 | I₃ = 1 |

**Result:** Connect S₁=A, S₀=B, I₀=C, I₁=C̅, I₂=0, I₃=1

### 1.6 MUX Tree (Larger MUX from Smaller)

A **2ⁿ-to-1 MUX** can be built from multiple smaller MUXes:

- **8-to-1** = Two 4-to-1 MUXes feeding into one 2-to-1 MUX
- **16-to-1** = Two 8-to-1 MUXes feeding into one 2-to-1 MUX

### 1.7 Demultiplexer (DEMUX)

A **DEMUX** performs the opposite function — routes a **single input** to **one of many outputs** based on select lines.

- A **1-to-2ⁿ DEMUX** has: 1 input, n select lines, 2ⁿ outputs
- A decoder with an enable input acts as a DEMUX

---

## 2. Decoders

### 2.1 What is a Decoder?

A **decoder** is a combinational circuit that converts an **n-bit binary input** into **2ⁿ output lines**, where **exactly one output** is active (HIGH) at any time.

### 2.2 2-to-4 Decoder

| A₁ | A₀ | D₀ | D₁ | D₂ | D₃ |
|----|-----|-----|-----|-----|-----|
| 0  | 0  | 1  | 0  | 0  | 0  |
| 0  | 1  | 0  | 1  | 0  | 0  |
| 1  | 0  | 0  | 0  | 1  | 0  |
| 1  | 1  | 0  | 0  | 0  | 1  |

**Boolean Expressions:**

```
D₀ = A̅₁ · A̅₀
D₁ = A̅₁ · A₀
D₂ = A₁ · A̅₀
D₃ = A₁ · A₀
```

> **Key Observation:** Each decoder output corresponds to a **minterm** of the input variables!

### 2.3 3-to-8 Decoder

- 3 inputs (A₂, A₁, A₀), 8 outputs (D₀–D₇)
- Each output Dᵢ represents minterm mᵢ
- Uses 3 NOT gates + 8 AND gates (3-input each)

### 2.4 Decoder with Enable

Adding an **Enable (E)** input:
- When E = 1: decoder operates normally
- When E = 0: all outputs are 0 (disabled)

```
D₀ = E · A̅₁ · A̅₀
D₁ = E · A̅₁ · A₀
D₂ = E · A₁ · A̅₀
D₃ = E · A₁ · A₀
```

### 2.5 Building Larger Decoders from Smaller Ones

A **3-to-8 decoder** from two **2-to-4 decoders**:
- Use the MSB (A₂) as the enable for one decoder and its complement for the other
- The remaining bits (A₁, A₀) go to both decoders as inputs

### 2.6 Implementing Boolean Functions Using Decoders

Since each decoder output is a **minterm**, any Boolean function can be implemented using:

```
Decoder + OR gate(s)
```

**Method:**
1. Use an n-to-2ⁿ decoder for n input variables
2. OR together the decoder outputs corresponding to the minterms where f = 1

**Example:** f(A,B,C) = Σm(1, 2, 6, 7)

```
f = D₁ + D₂ + D₆ + D₇
```

Use a 3-to-8 decoder and a 4-input OR gate.

---

## 3. Encoders

### 3.1 What is an Encoder?

An **encoder** performs the **reverse operation** of a decoder. It converts **2ⁿ input lines** into an **n-bit binary code**.

- At any time, **only one input** should be active (HIGH)
- The output is the **binary code** of the active input line

### 3.2 4-to-2 Encoder

| D₃ | D₂ | D₁ | D₀ | A₁ | A₀ |
|----|-----|-----|-----|-----|-----|
| 0  | 0  | 0  | 1  | 0  | 0  |
| 0  | 0  | 1  | 0  | 0  | 1  |
| 0  | 1  | 0  | 0  | 1  | 0  |
| 1  | 0  | 0  | 0  | 1  | 1  |

**Boolean Expressions:**

```
A₁ = D₂ + D₃
A₀ = D₁ + D₃
```

### 3.3 8-to-3 Encoder

- 8 inputs (D₀–D₇), 3 outputs (A₂, A₁, A₀)

```
A₂ = D₄ + D₅ + D₆ + D₇
A₁ = D₂ + D₃ + D₆ + D₇
A₀ = D₁ + D₃ + D₅ + D₇
```

### 3.4 Priority Encoder

A **priority encoder** handles the case where **multiple inputs may be active simultaneously**. It encodes the **highest-priority** (highest-numbered) active input.

![Priority Encoder and Magnitude Comparator — Block diagrams, truth tables, and Boolean expressions](encoder_comparator.png)

**4-to-2 Priority Encoder:**

| D₃ | D₂ | D₁ | D₀ | A₁ | A₀ | V (Valid) |
|----|-----|-----|-----|-----|-----|-----------|
| 0  | 0  | 0  | 0  | X  | X  | 0 |
| 0  | 0  | 0  | 1  | 0  | 0  | 1 |
| 0  | 0  | 1  | X  | 0  | 1  | 1 |
| 0  | 1  | X  | X  | 1  | 0  | 1 |
| 1  | X  | X  | X  | 1  | 1  | 1 |

**Boolean Expressions:**

```
A₁ = D₃ + D₂
A₀ = D₃ + D₁·D̅₂
V  = D₃ + D₂ + D₁ + D₀
```

**Valid bit (V):** Indicates at least one input is active. This distinguishes between "no input active" and "input D₀ active" (both would give A₁A₀ = 00).

---

## 4. Code Converters

### 4.1 What are Code Converters?

Code converters transform data from **one binary code** to another. Common conversions:

| Conversion | Application |
|-----------|-------------|
| BCD to Excess-3 | Arithmetic operations |
| BCD to Gray Code | Rotary encoders, reducing errors |
| Binary to Gray | Position encoders |
| Gray to Binary | Decoding Gray encoded signals |
| BCD to 7-Segment | Display drivers |

### 4.2 Binary to Gray Code Conversion

**Rule:** Each Gray code bit is the XOR of adjacent binary bits.

```
G₃ = B₃
G₂ = B₃ ⊕ B₂
G₁ = B₂ ⊕ B₁
G₀ = B₁ ⊕ B₀
```

**General formula:** Gᵢ = Bᵢ₊₁ ⊕ Bᵢ (and G_MSB = B_MSB)

**Example:**

```
Binary:  1 0 1 1
         │ ↘↗ ↘↗ ↘↗
Gray:    1  1  1  0

G₃ = B₃ = 1
G₂ = B₃ ⊕ B₂ = 1 ⊕ 0 = 1
G₁ = B₂ ⊕ B₁ = 0 ⊕ 1 = 1
G₀ = B₁ ⊕ B₀ = 1 ⊕ 1 = 0
```

**4-bit Binary vs Gray Code Table:**

| Decimal | Binary | Gray |
|---------|--------|------|
| 0 | 0000 | 0000 |
| 1 | 0001 | 0001 |
| 2 | 0010 | 0011 |
| 3 | 0011 | 0010 |
| 4 | 0100 | 0110 |
| 5 | 0101 | 0111 |
| 6 | 0110 | 0101 |
| 7 | 0111 | 0100 |
| 8 | 1000 | 1100 |
| 9 | 1001 | 1101 |
| 10 | 1010 | 1111 |
| 11 | 1011 | 1110 |
| 12 | 1100 | 1010 |
| 13 | 1101 | 1011 |
| 14 | 1110 | 1001 |
| 15 | 1111 | 1000 |

> **Key Property of Gray Code:** Adjacent codes differ by exactly **one bit** — this minimizes errors in position encoders.

### 4.3 Gray Code to Binary Conversion

**Rule:** Each binary bit is the XOR of all Gray code bits from the MSB down to that position.

```
B₃ = G₃
B₂ = G₃ ⊕ G₂ = B₃ ⊕ G₂
B₁ = G₃ ⊕ G₂ ⊕ G₁ = B₂ ⊕ G₁
B₀ = G₃ ⊕ G₂ ⊕ G₁ ⊕ G₀ = B₁ ⊕ G₀
```

**General formula:** Bᵢ = Bᵢ₊₁ ⊕ Gᵢ (and B_MSB = G_MSB)

### 4.4 BCD to Excess-3 Conversion

**Excess-3** = BCD + 3 (add 0011 to each BCD digit)

| BCD (B₃B₂B₁B₀) | Excess-3 (E₃E₂E₁E₀) |
|------------------|----------------------|
| 0000 (0) | 0011 (3) |
| 0001 (1) | 0100 (4) |
| 0010 (2) | 0101 (5) |
| 0011 (3) | 0110 (6) |
| 0100 (4) | 0111 (7) |
| 0101 (5) | 1000 (8) |
| 0110 (6) | 1001 (9) |
| 0111 (7) | 1010 (10) |
| 1000 (8) | 1011 (11) |
| 1001 (9) | 1100 (12) |

Can be designed using K-maps for each output bit, with don't cares for BCD inputs 10–15.

### 4.5 BCD to 7-Segment Decoder

Converts 4-bit BCD to 7 outputs (a–g) for driving a 7-segment display.

**Segment Map:**

```
   ─a─
  |   |
  f   b
  |   |
   ─g─
  |   |
  e   c
  |   |
   ─d─
```

Each segment is an independent Boolean function of the 4 BCD inputs, designed using K-maps with don't cares for 10–15.

**Example — Segment 'a':**
```
a = Σm(0, 2, 3, 5, 6, 7, 8, 9) + d(10, 11, 12, 13, 14, 15)
```

---

## 5. Arithmetic Comparison Circuits (Comparators)

### 5.1 What is a Comparator?

A **magnitude comparator** compares two binary numbers A and B and produces three outputs:
- **A > B**
- **A = B**
- **A < B**

### 5.2 1-Bit Comparator

For single bits A and B:

```
(A > B) = A · B̅
(A = B) = A ⊙ B = A·B + A̅·B̅     (XNOR)
(A < B) = A̅ · B
```

| A | B | A>B | A=B | A<B |
|---|---|-----|-----|-----|
| 0 | 0 | 0   | 1   | 0   |
| 0 | 1 | 0   | 0   | 1   |
| 1 | 0 | 1   | 0   | 0   |
| 1 | 1 | 0   | 1   | 0   |

### 5.3 2-Bit Comparator

Comparing A = A₁A₀ and B = B₁B₀:

**Equality:**

```
(A = B) = (A₁ ⊙ B₁) · (A₀ ⊙ B₀)
```

Both bit positions must be equal.

**Greater than:**

```
(A > B) = A₁·B̅₁ + (A₁ ⊙ B₁)·A₀·B̅₀
```

A > B if:
- A₁ > B₁ (MSB of A is 1, MSB of B is 0), OR
- A₁ = B₁ AND A₀ > B₀

**Less than:**

```
(A < B) = A̅₁·B₁ + (A₁ ⊙ B₁)·A̅₀·B₀
```

### 5.4 n-Bit Comparator (Cascading)

For comparing n-bit numbers, comparison starts from the **MSB** and proceeds downward:

```
(A = B) = (Aₙ₋₁ ⊙ Bₙ₋₁) · (Aₙ₋₂ ⊙ Bₙ₋₂) · ... · (A₀ ⊙ B₀)
```

**Cascaded comparators** have cascade inputs (A>B, A=B, A<B from previous stage) for extending to larger bit widths.

**IC 7485:** A 4-bit magnitude comparator with cascade inputs.

- To compare 8-bit numbers: cascade two 7485 chips
  - Lower chip's cascade inputs: A>B=0, A=B=1, A<B=0
  - Lower chip's outputs connect to upper chip's cascade inputs

### 5.5 Comparator Using Subtraction

An alternative approach: compute A − B using an adder
- If result is **positive** (MSB = 0, result ≠ 0): A > B
- If result is **zero**: A = B
- If result is **negative** (MSB = 1 in 2's complement): A < B

---

# PART B: SEQUENTIAL CIRCUIT BUILDING BLOCKS

> **Sequential circuits** are circuits whose outputs depend on **both the current inputs AND the past history** (stored state). They contain **memory elements** (latches or flip-flops).

### Key Difference from Combinational Circuits:

| Property | Combinational | Sequential |
|----------|--------------|------------|
| Memory | No | Yes |
| Output depends on | Current inputs only | Current inputs + stored state |
| Feedback | No | Yes |
| Examples | MUX, decoder, adder | Latch, flip-flop, counter |

---

## 6. Introduction to Sequential Circuits

### 6.1 Types of Sequential Circuits

| Type | Clock | State Change |
|------|-------|-------------|
| **Asynchronous** | No clock | Immediately when inputs change |
| **Synchronous** | Has clock | Only at clock edges/levels |

### 6.2 Sequential Circuit Components

A general sequential circuit consists of:
1. **Combinational logic:** Computes outputs and next state
2. **Memory elements:** Store the current state (flip-flops/latches)
3. **Feedback paths:** Connect memory outputs back to combinational inputs

### 6.3 Latch vs Flip-Flop

| Property | Latch | Flip-Flop |
|----------|-------|-----------|
| Triggering | Level-sensitive | Edge-sensitive |
| Transparent | Yes (when enabled) | No |
| When output changes | Entire time enable is active | Only at clock edge |
| Usage | Less common in synchronous design | Preferred for synchronous design |

---

## 7. Basic Latch (SR Latch)

### 7.1 SR Latch Using NOR Gates

![Latches — SR NOR, SR NAND, Gated SR, and Gated D Latch circuits with characteristic tables and timing diagrams](latches_diagram.png)

Two cross-coupled NOR gates create the most basic memory element.

**Characteristic Table:**

| S | R | Q(next) | Action |
|---|---|---------|--------|
| 0 | 0 | Q (no change) | **Hold** — retains previous state |
| 0 | 1 | 0 | **Reset** — forces Q to 0 |
| 1 | 0 | 1 | **Set** — forces Q to 1 |
| 1 | 1 | **Undefined** | **Forbidden** — both Q and Q̅ go to 0 |

**Characteristic Equation:**

```
Q(next) = S + R̅ · Q     (with constraint: S · R = 0)
```

### 7.2 SR Latch Using NAND Gates

Two cross-coupled NAND gates with **active-LOW** inputs (S̅ and R̅).

**Characteristic Table:**

| S̅ | R̅ | Q(next) | Action |
|----|-----|---------|--------|
| 1  | 1  | Q (no change) | **Hold** |
| 1  | 0  | 0 | **Reset** |
| 0  | 1  | 1 | **Set** |
| 0  | 0  | **Undefined** | **Forbidden** |

> **Note:** The NAND SR latch is the complement of the NOR SR latch — the forbidden condition occurs when **both inputs are 0** (active).

### 7.3 Timing Analysis

- **Propagation delay:** Time from input change to output stabilization
- **Setup time:** Minimum time inputs must be stable before trigger
- **Hold time:** Minimum time inputs must remain stable after trigger
- **Metastability:** If S and R change simultaneously, the latch may enter an unstable state

---

## 8. Gated SR Latch

### 8.1 Structure

A gated SR latch adds an **Enable (E)** or **Clock (Clk)** input that controls when the latch responds to S and R:

- When **E = 1:** The latch operates normally (transparent)
- When **E = 0:** The latch holds its current state regardless of S and R

### 8.2 Implementation

Add AND gates before the SR latch:

```
S' = S · E
R' = R · E
```

These gated signals feed into a regular NOR-based SR latch.

### 8.3 Characteristic Table

| E | S | R | Q(next) |
|---|---|---|---------|
| 0 | X | X | Q (hold) |
| 1 | 0 | 0 | Q (hold) |
| 1 | 0 | 1 | 0 (reset) |
| 1 | 1 | 0 | 1 (set) |
| 1 | 1 | 1 | Undefined |

### 8.4 Problem

The gated SR latch is **transparent** while E = 1 — any input changes during this window will immediately affect the output. This can cause problems in synchronous circuits.

---

## 9. Gated D Latch

### 9.1 Motivation

The D latch solves **two problems** of the SR latch:
1. **Eliminates the forbidden state** (S=R=1 can never occur)
2. **Simplifies the interface** to a single data input

### 9.2 Structure

The D latch uses a **single data input (D)** and derives S and R internally:

```
S = D
R = D̅
```

This ensures S and R are always complementary → **S·R = 0** is always satisfied!

### 9.3 Characteristic Table

| E (Enable) | D | Q(next) |
|------------|---|---------|
| 0 | X | Q (hold) |
| 1 | 0 | 0 |
| 1 | 1 | 1 |

**When enabled:** Q follows D (transparent)
**When disabled:** Q holds its value

### 9.4 Characteristic Equation

```
Q(next) = D    (when E = 1)
Q(next) = Q    (when E = 0)
```

Or equivalently:

```
Q(next) = E·D + E̅·Q
```

### 9.5 Problem: Transparency

While the enable is HIGH, the output continuously follows the input. For synchronous design, we need the output to change **only at specific instants** — this leads to **flip-flops**.

---

## 10. Master-Slave and Edge-Triggered Flip-Flops

### 10.1 The Transparency Problem

In a gated D latch, while Enable = 1, any change in D immediately affects Q. This is problematic because:
- Feedback paths can cause **race conditions**
- State may change **multiple times** during one clock period

**Solution:** Use either **master-slave** or **edge-triggered** configurations.

![Master-Slave D Flip-Flop and Positive Edge-Triggered D Flip-Flop — Structures and timing diagrams](master_slave_ff.png)

### 10.2 Master-Slave D Flip-Flop

**Structure:** Two gated D latches connected in series with **inverted clock signals**.

```
┌─────────────┐      ┌─────────────┐
│   MASTER    │      │    SLAVE    │
D ──→│ D Latch    │──Qm──→│ D Latch    │──→ Q
│ Enable=CLK  │      │ Enable=CLK̅  │
└─────────────┘      └─────────────┘
        ↑  CLK              ↑  CLK̅
```

**Operation:**

| Clock Phase | Master | Slave | Result |
|-------------|--------|-------|--------|
| CLK = 1 (HIGH) | Transparent (captures D) | Locked (holds) | Input sampled |
| CLK = 0 (LOW) | Locked (holds) | Transparent (passes Qm to Q) | Output updated |
| **Net effect:** | Output changes on **falling edge** of clock |

**Timing Sequence:**
1. When CLK goes HIGH → Master captures D input
2. When CLK goes LOW → Slave transfers Master's value to output Q
3. Output Q changes only at the **negative (falling) edge** of CLK

### 10.3 Positive Edge-Triggered D Flip-Flop

Uses **three SR NAND latches** (6 NAND gates total) to capture the input value **only at the rising edge** of the clock.

**Behavior:**
- Output Q samples and holds the value of D at the **positive (rising) edge** of CLK
- Changes in D while CLK is stable (HIGH or LOW) are **ignored**
- Output changes **only at the instant** CLK transitions from 0 → 1

### 10.4 Negative Edge-Triggered D Flip-Flop

Same concept, but captures D at the **falling edge** (1 → 0 transition) of CLK. The clock input has a **bubble** on the schematic symbol.

### 10.5 Setup and Hold Times

| Parameter | Definition |
|-----------|-----------|
| **Setup time (tₛᵤ)** | Minimum time D must be stable **BEFORE** the clock edge |
| **Hold time (tₕ)** | Minimum time D must be stable **AFTER** the clock edge |
| **Clock-to-Q delay (tₑq)** | Time from clock edge to output change |

Violating setup/hold times causes **metastability** — the flip-flop enters an unstable state and the output may oscillate before settling.

### 10.6 Comparison

| Feature | Master-Slave | Edge-Triggered |
|---------|-------------|----------------|
| When D is sampled | During entire CLK=1 phase | Only at clock edge instant |
| 1s catching problem | Yes (in SR master-slave) | No |
| Preferred for | Simple designs | Modern synchronous design |
| Number of latches | 2 | 3 NAND latches (6 gates) |

---

## 11. D Flip-Flop

### 11.1 Operation

The **D (Data/Delay) flip-flop** captures the value of D at the **active clock edge** and holds it until the next active edge.

![Flip-Flops — D, JK, and T flip-flop symbols, characteristic tables, excitation tables, and timing diagrams](flipflops_diagram.png)

### 11.2 Characteristic Table

| D | Q(next) |
|---|---------|
| 0 | 0 |
| 1 | 1 |

**Characteristic Equation:**

```
Q(next) = D
```

### 11.3 Excitation Table

(Used in sequential circuit design — given Q and Q(next), what D is needed?)

| Q | Q(next) | D |
|---|---------|---|
| 0 | 0 | 0 |
| 0 | 1 | 1 |
| 1 | 0 | 0 |
| 1 | 1 | 1 |

**Rule: D = Q(next)** — just set D to whatever you want the next state to be!

### 11.4 D Flip-Flop with Preset and Clear

Most practical D flip-flops have **asynchronous** control inputs:
- **Preset (PRE):** Forces Q = 1 regardless of clock (active LOW)
- **Clear (CLR):** Forces Q = 0 regardless of clock (active LOW)

These override normal operation and are used for initialization/reset.

---

## 12. T Flip-Flop

### 12.1 Operation

The **T (Toggle) flip-flop** either **holds** or **toggles** its output at each clock edge.

### 12.2 Characteristic Table

| T | Q(next) | Action |
|---|---------|--------|
| 0 | Q | **Hold** (no change) |
| 1 | Q̅ | **Toggle** (complement) |

**Characteristic Equation:**

```
Q(next) = T ⊕ Q = T·Q̅ + T̅·Q
```

### 12.3 Excitation Table

| Q | Q(next) | T |
|---|---------|---|
| 0 | 0 | 0 |
| 0 | 1 | 1 |
| 1 | 0 | 1 |
| 1 | 1 | 0 |

**Rule: T = Q ⊕ Q(next)** — T = 1 when you need the state to change, T = 0 when you need it to stay.

### 12.4 Building a T Flip-Flop

**From a D flip-flop:**

```
D = T ⊕ Q
```

Connect the XOR of T and Q(feedback) to the D input.

**From a JK flip-flop:**

```
J = K = T
```

Simply tie J and K together.

### 12.5 Applications

- **Frequency division:** A T flip-flop with T=1 divides the clock frequency by 2
- **Binary counters:** Chain of T flip-flops (all with T=1) creates a ripple counter

---

## 13. JK Flip-Flop

### 13.1 Operation

The **JK flip-flop** is the most versatile flip-flop. It is like an SR flip-flop but with the **forbidden state replaced by toggle**.

### 13.2 Characteristic Table

| J | K | Q(next) | Action |
|---|---|---------|--------|
| 0 | 0 | Q | **Hold** |
| 0 | 1 | 0 | **Reset** |
| 1 | 0 | 1 | **Set** |
| 1 | 1 | Q̅ | **Toggle** |

**Characteristic Equation:**

```
Q(next) = J·Q̅ + K̅·Q
```

### 13.3 Excitation Table

| Q | Q(next) | J | K |
|---|---------|---|---|
| 0 | 0 | 0 | X |
| 0 | 1 | 1 | X |
| 1 | 0 | X | 1 |
| 1 | 1 | X | 0 |

> **Exam Advantage:** The don't cares (X) in the JK excitation table often lead to **simpler combinational logic** in sequential circuit design compared to D flip-flops.

### 13.4 Building Other Flip-Flops from JK

**D Flip-Flop from JK:**

```
J = D,  K = D̅
```

**T Flip-Flop from JK:**

```
J = K = T
```

**SR Flip-Flop from JK:**

```
J = S,  K = R    (with S·R = 0 constraint)
```

### 13.5 Flip-Flop Conversion Summary

| From → To | Connections |
|-----------|-----------|
| JK → D | J = D, K = D̅ |
| JK → T | J = K = T |
| JK → SR | J = S, K = R |
| D → T | D = T ⊕ Q |
| D → JK | D = J·Q̅ + K̅·Q |
| T → D | T = D ⊕ Q |
| T → JK | Complex (not recommended) |

---

## 14. Registers

### 14.1 What is a Register?

A **register** is a group of flip-flops (usually D flip-flops) that stores a multi-bit binary value. An n-bit register uses **n flip-flops** with a **common clock**.

![Registers and Counters — Parallel load register, shift register, and ripple counter with timing diagram](registers_counters.png)

### 14.2 Types of Registers

| Type | Data In | Data Out | Shift Direction |
|------|---------|----------|-----------------|
| **Parallel (PIPO)** | Parallel | Parallel | None |
| **SISO** | Serial | Serial | Left or Right |
| **SIPO** | Serial | Parallel | Left or Right |
| **PISO** | Parallel | Serial | Left or Right |

### 14.3 Parallel Load Register

- All flip-flops load data **simultaneously** on the clock edge
- A **Load** control signal determines whether new data is loaded or current data is held

```
D_input of FFᵢ = Load · Dᵢ + Load̅ · Qᵢ
```

When Load = 1: FFᵢ loads Dᵢ
When Load = 0: FFᵢ retains Qᵢ (hold)

### 14.4 Shift Register

Data moves one position per clock cycle. A **4-bit SISO shift register:**

```
Clock edge 1: D_in → FF₃
Clock edge 2: FF₃ → FF₂, D_in → FF₃
Clock edge 3: FF₂ → FF₁, FF₃ → FF₂, D_in → FF₃
Clock edge 4: FF₁ → FF₀ (output), FF₂ → FF₁, FF₃ → FF₂, D_in → FF₃
```

**Connections:**

```
Serial_In → D₃    Q₃ → D₂    Q₂ → D₁    Q₁ → D₀    Q₀ → Serial_Out
```

### 14.5 Bidirectional Shift Register

Can shift data **left or right** based on a direction control signal.

```
If Direction = RIGHT:  Dᵢ = Qᵢ₊₁
If Direction = LEFT:   Dᵢ = Qᵢ₋₁
```

Implementation uses 2-to-1 MUX at each flip-flop input.

### 14.6 Universal Shift Register

A register that can perform **all four operations:**
1. **Hold** (no change)
2. **Shift Left**
3. **Shift Right**
4. **Parallel Load**

Uses a **4-to-1 MUX** at each flip-flop input with 2 mode control bits:

| S₁ | S₀ | Operation |
|----|-----|-----------|
| 0  | 0  | Hold |
| 0  | 1  | Shift Right |
| 1  | 0  | Shift Left |
| 1  | 1  | Parallel Load |

### 14.7 Applications of Registers

- **Data storage** and buffering
- **Serial-to-parallel** and **parallel-to-serial** conversion
- **Delay lines** (data delayed by n clock cycles)
- **Ring counters** and **Johnson counters** (shift register with feedback)
- **Sequence generators** (Linear Feedback Shift Registers — LFSR)

---

## 15. Counters

### 15.1 What is a Counter?

A **counter** is a sequential circuit that goes through a **predetermined sequence of states** on successive clock pulses. An n-bit counter has **n flip-flops** and counts through up to **2ⁿ states**.

### 15.2 Types of Counters

| Type | Clocking | Speed | Complexity |
|------|----------|-------|-----------|
| **Asynchronous (Ripple)** | Cascaded (each FF clocks the next) | Slower | Simpler |
| **Synchronous** | Common clock to all FFs | Faster | More complex |

### 15.3 Asynchronous (Ripple) Binary Counter

**Structure:**
- Chain of T flip-flops (or JK with J=K=1), each with T=1
- The output Q of each FF connects to the **clock input** of the next FF
- First FF is clocked by the external clock

**4-bit Up Counter counting sequence:** 0 → 1 → 2 → 3 → 4 → ... → 15 → 0 → ...

**How it works:**
- FF₀ toggles on every clock pulse (frequency = CLK/2)
- FF₁ toggles on every falling edge of Q₀ (frequency = CLK/4)
- FF₂ toggles on every falling edge of Q₁ (frequency = CLK/8)
- FF₃ toggles on every falling edge of Q₂ (frequency = CLK/16)

**Advantage:** Simple design — just chain flip-flops

**Disadvantage:** **Ripple delay** — each FF adds its propagation delay. For n bits, total delay = n × t_prop. This causes **glitches** in decoded outputs and limits maximum speed.

### 15.4 Synchronous Binary Counter

**Structure:**
- All flip-flops share the **same clock**
- Combinational logic determines **when each FF should toggle**

**Toggle condition for each bit:**

```
T₀ = 1                          (always toggles)
T₁ = Q₀                         (toggle when Q₀ = 1)
T₂ = Q₀ · Q₁                   (toggle when Q₀ = Q₁ = 1)
T₃ = Q₀ · Q₁ · Q₂              (toggle when Q₀ = Q₁ = Q₂ = 1)
...
Tₙ = Q₀ · Q₁ · ... · Qₙ₋₁
```

**General rule:** Bit i toggles when **all lower bits are 1**.

**Advantage:** All FFs change simultaneously — no ripple delay, faster operation

**Disadvantage:** More combinational logic needed (AND gates grow with counter size)

### 15.5 Up/Down Counters

A counter that can count in **either direction** based on a control signal.

```
If UP/DOWN̅ = 1 (Count UP):    Tᵢ = Q₀ · Q₁ · ... · Qᵢ₋₁
If UP/DOWN̅ = 0 (Count DOWN):  Tᵢ = Q̅₀ · Q̅₁ · ... · Q̅ᵢ₋₁
```

Use MUXes to select between up-count and down-count toggle logic.

### 15.6 Modulo-N Counters (Truncated Counters)

A **mod-N counter** counts from 0 to N−1 and then resets to 0.

**Design approaches:**

1. **Asynchronous Reset Method:**
   - Use a standard binary counter
   - Detect count N with an AND gate
   - Use the AND gate output to **asynchronously clear** all flip-flops
   - **Problem:** Brief glitch at count N before reset

2. **Synchronous (Pre-load) Method:**
   - Use synchronous logic to detect count N−1
   - Load 0 on the **next clock edge** — no glitch

**Example: Mod-10 Counter (BCD Counter / Decade Counter)**

Counts: 0, 1, 2, 3, 4, 5, 6, 7, 8, 9, 0, 1, ...

- Detect state 1001 (9)
- On next clock: reset to 0000

---

## 16. Reset Synchronization

### 16.1 Asynchronous Reset

The flip-flop is forced to a known state **immediately** when the reset signal is asserted, regardless of the clock.

```
if (Reset = 1) then Q ← 0    (asynchronous — immediate)
else Q ← D at clock edge     (normal operation)
```

**Advantages:**
- **Guaranteed initialization** — works even without a clock
- Simpler for power-on reset

**Disadvantages:**
- **Metastability risk** — if reset is released near a clock edge, the FF may enter an unstable state
- **Glitch sensitivity** — any noise on the reset line can falsely reset the circuit

### 16.2 Synchronous Reset

The reset is treated as another **synchronous input** — it takes effect only at the **next clock edge**.

```
D = Data_in · Reset̅    (when Reset = 1, D is forced to 0)
```

The FF only loads 0 at the next clock edge.

**Advantages:**
- **No metastability** from reset release
- More predictable timing
- Better for FPGA and ASIC design

**Disadvantages:**
- Requires a running clock to take effect
- Slightly more logic (reset must go through combinational path)

### 16.3 Reset Synchronizer Circuit

When an **asynchronous reset** must be used (e.g., power-on), a **reset synchronizer** converts it to a clean synchronous de-assertion:

```
Async_Reset → D-FF₁ → D-FF₂ → Synchronized_Reset
              (CLK)    (CLK)
```

**How it works:**
1. Assertion (reset going active) is **asynchronous** — immediate effect
2. De-assertion (reset going inactive) passes through **two flip-flops** before reaching the circuit
3. This ensures the reset release is **synchronized** to the clock, preventing metastability

> **Industry Standard:** Use **asynchronous assertion, synchronous de-assertion** for reset signals.

---

## 17. Other Types of Counters

### 17.1 Ring Counter

A **shift register with feedback** where the serial output is connected back to the serial input.

**n-bit Ring Counter:**
- Uses n flip-flops
- Only **one flip-flop is HIGH** at any time (one-hot encoding)
- Initial state: 1000...0
- Counts through **n states** (not 2ⁿ)

**4-bit Ring Counter Sequence:**

| Clock | Q₃ | Q₂ | Q₁ | Q₀ |
|-------|-----|-----|-----|-----|
| Init  | 1   | 0   | 0   | 0   |
| 1     | 0   | 1   | 0   | 0   |
| 2     | 0   | 0   | 1   | 0   |
| 3     | 0   | 0   | 0   | 1   |
| 4     | 1   | 0   | 0   | 0   |

**Advantages:** No decoding needed — each FF directly represents a state
**Disadvantage:** Inefficient — n FFs for only n states (vs 2ⁿ for binary counter)

### 17.2 Johnson Counter (Twisted Ring Counter)

A shift register where the **complement** of the last FF output feeds back to the first FF input.

**n-bit Johnson Counter:**
- Uses n flip-flops
- Counts through **2n states**

**4-bit Johnson Counter Sequence:**

| Clock | Q₃ | Q₂ | Q₁ | Q₀ |
|-------|-----|-----|-----|-----|
| Init  | 0   | 0   | 0   | 0   |
| 1     | 1   | 0   | 0   | 0   |
| 2     | 1   | 1   | 0   | 0   |
| 3     | 1   | 1   | 1   | 0   |
| 4     | 1   | 1   | 1   | 1   |
| 5     | 0   | 1   | 1   | 1   |
| 6     | 0   | 0   | 1   | 1   |
| 7     | 0   | 0   | 0   | 1   |
| 8     | 0   | 0   | 0   | 0   |

**Advantages:**
- Each state can be decoded with a **single 2-input gate**
- More states than ring counter (2n vs n)
- Glitch-free decoding

**State Decoding for 4-bit Johnson Counter:**

| State | Decoding Logic |
|-------|---------------|
| 0 (0000) | Q̅₃ · Q̅₀ |
| 1 (1000) | Q₃ · Q̅₂ |
| 2 (1100) | Q₂ · Q̅₁ |
| 3 (1110) | Q₁ · Q̅₀ |
| 4 (1111) | Q₃ · Q₀ |
| 5 (0111) | Q̅₃ · Q₂ |
| 6 (0011) | Q̅₂ · Q₁ |
| 7 (0001) | Q̅₁ · Q₀ |

### 17.3 Gray Code Counter

A counter that sequences through **Gray code** instead of binary.

**Advantage:** Adjacent states differ by **only one bit** — eliminates glitches in decoded outputs.

### 17.4 Linear Feedback Shift Register (LFSR)

- A shift register with **XOR feedback** from selected bit positions
- Generates a **pseudo-random sequence** of states
- An n-bit LFSR with proper feedback taps cycles through **2ⁿ − 1** states (all states except all-zeros)

**Example: 4-bit LFSR** (taps at positions 3 and 0):

```
Feedback = Q₃ ⊕ Q₀
```

Produces a 15-state pseudo-random sequence.

**Applications:** 
- Pseudo-random number generation
- Error detection (CRC)
- Encryption
- Built-in self-test (BIST)

### 17.5 Comparison of Counter Types

| Counter Type | n-bit States | FFs Needed | Decoding | Speed |
|-------------|-------------|------------|----------|-------|
| **Binary (Sync)** | 2ⁿ | n | Complex (n-input gates) | Fast |
| **Binary (Ripple)** | 2ⁿ | n | Complex + glitchy | Slow |
| **Ring** | n | n | None (direct) | Fast |
| **Johnson** | 2n | n | Simple (2-input gates) | Fast |
| **LFSR** | 2ⁿ − 1 | n | Complex | Fast |
| **Gray Code** | 2ⁿ | n | Moderate | Fast |

---

## Quick Reference: Key Formulas & Tables

### Combinational Building Blocks

| Component | Inputs | Outputs | Key Use |
|-----------|--------|---------|---------|
| 2ⁿ:1 MUX | 2ⁿ data + n select | 1 | Data selection, function implementation |
| n:2ⁿ Decoder | n inputs + enable | 2ⁿ | Minterm generation, address decoding |
| 2ⁿ:n Encoder | 2ⁿ inputs | n + valid | Input identification |
| n-bit Comparator | Two n-bit numbers | 3 (>,=,<) | Magnitude comparison |

### Flip-Flop Summary

| FF Type | Inputs | Characteristic Equation | Key Behavior |
|---------|--------|------------------------|-------------|
| **D** | D | Q⁺ = D | Captures input |
| **T** | T | Q⁺ = T ⊕ Q | Hold/Toggle |
| **JK** | J, K | Q⁺ = JQ̅ + K̅Q | Set/Reset/Toggle/Hold |
| **SR** | S, R | Q⁺ = S + R̅Q (S·R=0) | Set/Reset/Hold |

### Excitation Table Summary

| Q → Q⁺ | D | T | J | K | S | R |
|---------|---|---|---|---|---|---|
| 0 → 0 | 0 | 0 | 0 | X | 0 | X |
| 0 → 1 | 1 | 1 | 1 | X | 1 | 0 |
| 1 → 0 | 0 | 1 | X | 1 | 0 | 1 |
| 1 → 1 | 1 | 0 | X | 0 | X | 0 |

### Counter Formulas

| Formula | Expression |
|---------|-----------|
| Sync counter toggle | Tᵢ = Q₀·Q₁·...·Qᵢ₋₁ |
| Mod-N reset detect | Detect state N → Clear/Load |
| Ring counter states | n states for n FFs |
| Johnson counter states | 2n states for n FFs |
| LFSR states | 2ⁿ − 1 states for n FFs |
| Frequency division | f_out = f_clk / 2ⁿ |

---

## Exam Tips

1. **MUX function implementation:** Use Shannon's expansion — assign n−1 variables to select lines and express f in terms of the remaining variable
2. **Decoder function implementation:** Simply OR the minterm outputs together
3. **Priority encoder:** Remember the Valid bit — it distinguishes "no input" from "D₀ active"
4. **Gray code:** Adjacent codes differ by exactly 1 bit — the key formula is Gᵢ = Bᵢ₊₁ ⊕ Bᵢ
5. **Latch vs flip-flop:** Latch = level-sensitive (transparent), flip-flop = edge-sensitive (not transparent)
6. **SR forbidden state:** NOR-based: S=R=1 is forbidden; NAND-based: S̅=R̅=0 is forbidden
7. **D latch advantage:** Eliminates the forbidden state by ensuring S and R are always complementary
8. **Excitation tables** are essential for sequential circuit design — memorize the JK table especially (has don't cares)
9. **Synchronous counters** are faster because all FFs share the same clock (no ripple delay)
10. **Johnson counter decoding:** Each state needs only a **2-input AND gate** — much simpler than binary
11. **Reset:** Use **asynchronous assertion, synchronous de-assertion** with a 2-FF synchronizer
12. **T flip-flop from D:** Connect D = T ⊕ Q; JK → T: tie J = K = T

---

*End of Unit 2 Notes — Combinational & Sequential Circuit Building Blocks*
