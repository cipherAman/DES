# UNIT 1: INTRODUCTION TO LOGIC CIRCUITS — Detailed Exam Notes

---

## Table of Contents

1. [Variables and Functions, Inversion](#1-variables-and-functions-inversion)
2. [Truth Tables](#2-truth-tables)
3. [Logic Gates and Networks](#3-logic-gates-and-networks)
4. [Boolean Algebra](#4-boolean-algebra)
5. [Synthesis Using Gates](#5-synthesis-using-gates)
6. [Design Examples](#6-design-examples)
7. [Optimized Implementation — Karnaugh Map](#7-optimized-implementation-of-logic-functions-karnaugh-map)
8. [Strategy for Minimization](#8-strategy-for-minimization)
9. [Minimization of Product-of-Sums Forms](#9-minimization-of-product-of-sums-forms)
10. [Incompletely Specified Functions](#10-incompletely-specified-functions)
11. [Multiple Output Circuits](#11-multiple-output-circuits)
12. [Tabular Method for Minimization (Quine-McCluskey)](#12-tabular-method-for-minimization-quine-mccluskey)
13. [Number Representation and Arithmetic Circuits](#13-number-representation-and-arithmetic-circuits)
14. [Addition of Unsigned Numbers](#14-addition-of-unsigned-numbers)
15. [Signed Numbers](#15-signed-numbers)
16. [Fast Adders](#16-fast-adders)

---

## 1. Variables and Functions, Inversion

### 1.1 Logic Variables

A **logic variable** (also called a **Boolean variable**) is a variable that can take only one of two values:

| Value | Meaning |
|-------|---------|
| **0** | LOW / FALSE / OFF |
| **1** | HIGH / TRUE / ON |

Variables are typically denoted by letters: `x`, `y`, `z`, `A`, `B`, `C`, etc.

### 1.2 Logic Functions

A **logic function** (Boolean function) maps one or more logic variables to a single logic output.

**General Form:**

```
f(x₁, x₂, ..., xₙ) → {0, 1}
```

For `n` input variables, there are **2ⁿ** possible input combinations, and therefore **2^(2ⁿ)** possible distinct Boolean functions.

**Example:** For 2 variables (A, B):
- Possible input combinations = 2² = **4**
- Possible distinct functions = 2⁴ = **16**

### 1.3 Inversion (NOT / Complement)

The **NOT** operation (inversion/complement) flips the value of a variable.

**Notation:**

```
x̄  or  x'  or  ¬x  or  NOT x
```

**Definition:**

| x | x̄ |
|---|---|
| 0 | 1 |
| 1 | 0 |

**Key Properties of Inversion:**

| Property | Expression |
|----------|-----------|
| Double Complement | (x̄)̄ = x |
| AND with Complement | x · x̄ = 0 |
| OR with Complement | x + x̄ = 1 |

---

## 2. Truth Tables

A **truth table** is a systematic listing of all possible combinations of input values and their corresponding output values for a logic function.

### 2.1 Structure

For a function with `n` inputs:
- The table has **2ⁿ rows**
- Each row represents one unique input combination
- Input combinations are listed in **binary counting order** (0 to 2ⁿ − 1)

### 2.2 Example: 2-Input AND Function

| A | B | f = A · B |
|---|---|-----------|
| 0 | 0 | 0 |
| 0 | 1 | 0 |
| 1 | 0 | 0 |
| 1 | 1 | 1 |

### 2.3 Example: 3-Input Majority Function

The output is 1 when the **majority** (2 or more) of the inputs are 1.

| Row | A | B | C | f(A,B,C) |
|-----|---|---|---|----------|
| 0   | 0 | 0 | 0 | 0 |
| 1   | 0 | 0 | 1 | 0 |
| 2   | 0 | 1 | 0 | 0 |
| 3   | 0 | 1 | 1 | 1 |
| 4   | 1 | 0 | 0 | 0 |
| 5   | 1 | 0 | 1 | 1 |
| 6   | 1 | 1 | 0 | 1 |
| 7   | 1 | 1 | 1 | 1 |

**Canonical SOP expression:**

```
f(A,B,C) = Σm(3, 5, 6, 7) = A̅BC + AB̅C + ABC̅ + ABC
```

### 2.4 Minterms and Maxterms

**Minterm (mᵢ):** A product term in which every variable appears exactly once (in either complemented or uncomplemented form). A minterm is **1 for exactly one** input combination.

| Row | A | B | Minterm | Symbol |
|-----|---|---|---------|--------|
| 0   | 0 | 0 | A̅·B̅    | m₀     |
| 1   | 0 | 1 | A̅·B    | m₁     |
| 2   | 1 | 0 | A·B̅    | m₂     |
| 3   | 1 | 1 | A·B    | m₃     |

**Maxterm (Mᵢ):** A sum term in which every variable appears exactly once. A maxterm is **0 for exactly one** input combination.

| Row | A | B | Maxterm | Symbol |
|-----|---|---|---------|--------|
| 0   | 0 | 0 | A + B   | M₀     |
| 1   | 0 | 1 | A + B̅   | M₁     |
| 2   | 1 | 0 | A̅ + B   | M₂     |
| 3   | 1 | 1 | A̅ + B̅   | M₃     |

> **Important Relationship:** mᵢ = M̅ᵢ (A minterm is the complement of the maxterm with the same index)

### 2.5 Canonical Forms

**Sum of Minterms (Canonical SOP):**

```
f = Σm(list of minterm indices where f = 1)
```

**Product of Maxterms (Canonical POS):**

```
f = ΠM(list of maxterm indices where f = 0)
```

**Example:** If f(A,B) = 1 for rows 1 and 3:
- **SOP:** f = Σm(1, 3) = A̅B + AB = B
- **POS:** f = ΠM(0, 2) = (A + B)(A̅ + B) = B

---

## 3. Logic Gates and Networks

### 3.1 Basic Logic Gates

![Logic Gates - AND, OR, NOT, NAND, NOR, XOR, XNOR with symbols and truth tables](logic_gates.png)

### 3.2 Gate Descriptions

| Gate | Symbol | Expression | Output is 1 when... |
|------|--------|-----------|---------------------|
| **AND** | — | Y = A · B | ALL inputs are 1 |
| **OR** | — | Y = A + B | ANY input is 1 |
| **NOT** | Triangle+bubble | Y = A̅ | Input is 0 |
| **NAND** | AND+bubble | Y = (A·B)̄ | NOT all inputs are 1 |
| **NOR** | OR+bubble | Y = (A+B)̄ | NO input is 1 |
| **XOR** | — | Y = A ⊕ B | Inputs are DIFFERENT |
| **XNOR** | — | Y = A ⊙ B | Inputs are SAME |

### 3.3 Universal Gates

**NAND** and **NOR** gates are called **universal gates** because any Boolean function can be implemented using only NAND gates or only NOR gates.

**Implementing basic gates using NAND only:**

| Function | NAND Implementation |
|----------|-------------------|
| NOT A | A NAND A = (A·A)̄ = A̅ |
| A AND B | [(A NAND B) NAND (A NAND B)] |
| A OR B | [(A NAND A) NAND (B NAND B)] |

**Implementing basic gates using NOR only:**

| Function | NOR Implementation |
|----------|-------------------|
| NOT A | A NOR A = (A+A)̄ = A̅ |
| A OR B | [(A NOR B) NOR (A NOR B)] |
| A AND B | [(A NOR A) NOR (B NOR B)] |

### 3.4 Logic Networks (Circuits)

A **logic network** is an interconnection of logic gates. Key terminology:

- **Fan-in:** Number of inputs to a gate
- **Fan-out:** Number of gate inputs driven by a single gate output
- **Depth/Levels:** The maximum number of gates on any path from input to output
- **Cost:** Total number of gates and their inputs (used as a complexity measure)

---

## 4. Boolean Algebra

### 4.1 Axioms (Postulates) of Boolean Algebra

| Axiom | OR Form | AND Form |
|-------|---------|----------|
| Identity | x + 0 = x | x · 1 = x |
| Null | x + 1 = 1 | x · 0 = 0 |
| Idempotent | x + x = x | x · x = x |
| Complement | x + x̄ = 1 | x · x̄ = 0 |
| Involution | (x̄)̄ = x | (x̄)̄ = x |

### 4.2 Theorems of Boolean Algebra

| Theorem | OR Form | AND Form |
|---------|---------|----------|
| **Commutative** | x + y = y + x | x · y = y · x |
| **Associative** | (x+y)+z = x+(y+z) | (x·y)·z = x·(y·z) |
| **Distributive** | x·(y+z) = x·y + x·z | x+(y·z) = (x+y)·(x+z) |
| **Absorption** | x + x·y = x | x·(x+y) = x |
| **Simplification** | x + x̅·y = x + y | x·(x̅+y) = x·y |
| **Consensus** | x·y + x̅·z + y·z = x·y + x̅·z | (x+y)·(x̅+z)·(y+z) = (x+y)·(x̅+z) |

### 4.3 De Morgan's Theorems

These are **extremely important** for gate conversions:

```
Theorem 1:  (x + y)̄ = x̄ · ȳ     (complement of OR = AND of complements)
Theorem 2:  (x · y)̄ = x̄ + ȳ     (complement of AND = OR of complements)
```

**Generalized De Morgan's:**

```
(x₁ + x₂ + ... + xₙ)̄ = x̄₁ · x̄₂ · ... · x̄ₙ
(x₁ · x₂ · ... · xₙ)̄ = x̄₁ + x̄₂ + ... + x̄ₙ
```

### 4.4 Duality Principle

Every Boolean algebraic identity has a **dual** obtained by:
- Swapping AND (·) and OR (+)
- Swapping 0 and 1

If an identity is valid, its dual is also valid.

**Example:**
- Original: x + 0 = x
- Dual: x · 1 = x ✓

### 4.5 Simplification Examples

**Example 1:** Simplify f = AB + AB̅

```
f = AB + AB̅
  = A(B + B̅)      (Distributive law)
  = A(1)           (Complement law)
  = A              (Identity law)
```

**Example 2:** Simplify f = A̅BC + A̅BC̅ + AB̅C + ABC

```
f = A̅BC + A̅BC̅ + AB̅C + ABC
  = A̅B(C + C̅) + AC(B̅ + B)    (Distributive)
  = A̅B(1) + AC(1)              (Complement)
  = A̅B + AC                    (Identity)
```

**Example 3:** Prove x + xy = x (Absorption)

```
x + xy = x·1 + x·y        (Identity)
       = x(1 + y)          (Distributive)
       = x·1               (Null: 1 + y = 1)
       = x                 (Identity)
```

---

## 5. Synthesis Using Gates

### 5.1 From Truth Table to Logic Circuit

**Step-by-step process:**

1. **Write the truth table** for the given problem
2. **Derive the SOP expression** by identifying all rows where output = 1
3. **Write the minterm** for each such row (uncomplemented variable for 1, complemented for 0)
4. **OR all the minterms** together
5. **Simplify** using Boolean algebra or Karnaugh map
6. **Draw the circuit** using available gates

### 5.2 SOP Implementation (AND-OR Network)

For the function f = AB + CD:
- **First level:** AND gates compute each product term
- **Second level:** OR gate combines all product terms
- This is a **two-level AND-OR** circuit

### 5.3 POS Implementation (OR-AND Network)

For the function f = (A+B)(C+D):
- **First level:** OR gates compute each sum term
- **Second level:** AND gate combines all sum terms
- This is a **two-level OR-AND** circuit

### 5.4 NAND-NAND Implementation

Any SOP expression can be implemented using **only NAND gates**:

```
f = AB + CD
  = (AB + CD)̿           (Double complement)
  = ((AB)̄ · (CD)̄)̄       (De Morgan's)
```

**Rule:** Replace the AND-OR two-level network with all NAND gates.

### 5.5 NOR-NOR Implementation

Any POS expression can be implemented using **only NOR gates**:

```
f = (A+B)(C+D)
  = ((A+B)(C+D))̿           (Double complement)
  = ((A+B)̄ + (C+D)̄)̄        (De Morgan's)
```

**Rule:** Replace the OR-AND two-level network with all NOR gates.

---

## 6. Design Examples

### 6.1 Example 1: 2-to-1 Multiplexer (MUX)

**Problem:** Design a circuit that selects one of two inputs (I₀, I₁) based on a select line (S).

**Truth Table:**

| S | Output |
|---|--------|
| 0 | I₀ |
| 1 | I₁ |

**Boolean Expression:**

```
f = S̅·I₀ + S·I₁
```

**Circuit:** Uses 1 NOT gate, 2 AND gates, and 1 OR gate.

---

### 6.2 Example 2: 3-Input Majority Circuit

**Problem:** Output is 1 when 2 or more of the 3 inputs are 1.

**Truth Table:**

| A | B | C | f |
|---|---|---|---|
| 0 | 0 | 0 | 0 |
| 0 | 0 | 1 | 0 |
| 0 | 1 | 0 | 0 |
| 0 | 1 | 1 | 1 |
| 1 | 0 | 0 | 0 |
| 1 | 0 | 1 | 1 |
| 1 | 1 | 0 | 1 |
| 1 | 1 | 1 | 1 |

**SOP Expression:**

```
f = A̅BC + AB̅C + ABC̅ + ABC
```

**Simplified (using K-map or algebra):**

```
f = AB + AC + BC
```

**Circuit:** Uses 3 AND gates and 1 OR gate (two-level AND-OR).

---

### 6.3 Example 3: BCD-to-Seven-Segment Decoder (Segment 'a')

A BCD-to-Seven-Segment decoder takes a 4-bit BCD input (0–9) and drives 7 segment outputs. For **segment 'a'**:

Segment 'a' is ON for digits: 0, 2, 3, 5, 6, 7, 8, 9

```
a = Σm(0, 2, 3, 5, 6, 7, 8, 9) + d(10, 11, 12, 13, 14, 15)
```

(BCD inputs 10–15 are don't cares)

---

## 7. Optimized Implementation of Logic Functions: Karnaugh Map

### 7.1 What is a Karnaugh Map?

A **Karnaugh map (K-map)** is a graphical method for simplifying Boolean expressions. It arranges the minterms of a function in a grid such that **adjacent cells differ by exactly one variable** (Gray code ordering).

![Karnaugh Map examples — 2-variable, 3-variable, and 4-variable K-maps](karnaugh_maps.png)

### 7.2 K-Map Sizes

| Variables | Grid Size | Total Cells |
|-----------|-----------|-------------|
| 2 | 2 × 2 | 4 |
| 3 | 2 × 4 | 8 |
| 4 | 4 × 4 | 16 |
| 5 | 4 × 8 (or two 4×4) | 32 |

### 7.3 Adjacency Rules

Two cells are adjacent if they differ in **exactly one variable**. Important adjacencies:
- Adjacent cells in the same row/column
- **The map wraps around:** leftmost ↔ rightmost, topmost ↔ bottommost (for 4-variable maps)

### 7.4 Grouping Rules

Groups (also called **subcubes** or **implicants**) must follow these rules:

1. Groups must contain **2ᵏ** cells (1, 2, 4, 8, 16, ...)
2. Groups must be **rectangular** (including wrap-around rectangles)
3. All cells in a group must contain **1** (or don't care)
4. Groups should be as **large as possible**
5. Every **1** in the map must be covered by **at least one group**
6. Fewer groups = fewer product terms = simpler circuit

### 7.5 Reading the Simplified Expression

For each group:
- Variables that are **always 1** in the group → appear uncomplemented
- Variables that are **always 0** in the group → appear complemented
- Variables that **change** within the group → are eliminated

**Relationship:**
- A group of **2ᵏ** cells eliminates **k** variables from the product term

| Group Size | Variables Eliminated | Product Term Has |
|------------|---------------------|-----------------|
| 1 cell     | 0                   | n variables (minterm) |
| 2 cells    | 1                   | n−1 variables |
| 4 cells    | 2                   | n−2 variables |
| 8 cells    | 3                   | n−3 variables |
| 16 cells   | 4                   | output = 1 (constant) |

### 7.6 K-Map Example: 3-Variable Function

**Given:** f(A, B, C) = Σm(1, 2, 5, 6, 7)

**Step 1:** Draw a 3-variable K-map and place 1s in positions 1, 2, 5, 6, 7.

```
         BC
         00  01  11  10
    A=0 | 0 | 1 | 0 | 1 |
    A=1 | 0 | 1 | 1 | 1 |
```

**Step 2:** Form groups:
- Group 1: cells {1, 5} → A changes, B=0, C=1 → Product term: B̅C
- Group 2: cells {2, 6} → A changes, B=1, C=0 → Product term: BC̅
- Group 3: cells {5, 7} → C changes... wait, let's re-examine.

Actually cells {5, 7, 6} — let's group:
- Group 1: cells {5, 7} (m5=101, m7=111) → B changes → AC
- Group 2: cells {6, 7} (m6=110, m7=111) → C changes → AB
- Group 3: cells {1, 5} (m1=001, m5=101) → A changes → B̅C
- Group 4: cells {2, 6} (m2=010, m6=110) → A changes → BC̅

**Minimal cover:** f = B̅C + BC̅ + AB = **B ⊕ C + AB**

### 7.7 K-Map Example: 4-Variable Function

**Given:** f(A, B, C, D) = Σm(0, 1, 2, 5, 8, 9, 10)

**Step 1:** Draw 4-variable K-map:

```
          CD
AB \    00   01   11   10
 00  |  1  |  1  |  0  |  1  |
 01  |  0  |  1  |  0  |  0  |
 11  |  0  |  0  |  0  |  0  |
 10  |  1  |  1  |  0  |  1  |
```

**Step 2:** Form groups:
- Group 1 (4 cells): {0, 2, 8, 10} → B̅D̅ (B=0, D=0 are constant; A and C change)
- Group 2 (4 cells): {0, 1, 8, 9} → B̅C̅ (B=0, C=0 are constant; A and D change)
- Group 3 (1 cell): {5} → A̅BC̅D

**Result:** f = B̅D̅ + B̅C̅ + A̅BC̅D

---

## 8. Strategy for Minimization

### 8.1 Terminology

- **Implicant:** Any product term that covers one or more minterms of the function
- **Prime Implicant (PI):** An implicant that **cannot be enlarged** further (cannot be combined with another implicant to form a bigger group)
- **Essential Prime Implicant (EPI):** A prime implicant that covers at least one minterm **not covered by any other prime implicant**

### 8.2 Minimization Algorithm

**Step 1:** Identify **all prime implicants** (largest possible groups in K-map)

**Step 2:** Identify **essential prime implicants** — these MUST be included

**Step 3:** Check if all minterms are covered by EPIs
- If yes → done
- If no → select additional PIs to cover remaining minterms (use minimum number)

### 8.3 Example

**Given:** f = Σm(0, 1, 2, 5, 6, 7, 8, 9, 10, 14)

**All Prime Implicants identified from K-map:**
- PI₁: {0, 1, 8, 9} = B̅C̅
- PI₂: {0, 2, 8, 10} = B̅D̅
- PI₃: {2, 6, 10, 14} = C D̅
- PI₄: {5, 7} = A̅BD
- PI₅: {6, 7} = A̅BC

**Essential Prime Implicants:**
- PI₁ is essential (only PI covering m₁ and m₉)
- PI₃ is essential (only PI covering m₁₄)
- PI₄ is essential (only PI covering m₅)

**After EPIs:** Minterms {0,1,2,5,8,9,10,14} covered. Remaining: {6, 7}
- PI₅ covers both m₆ and m₇

**Final result:** f = B̅C̅ + CD̅ + A̅BD + A̅BC

---

## 9. Minimization of Product-of-Sums Forms

### 9.1 Concept

To get a minimized **POS expression** from a K-map:

1. **Group the 0s** in the K-map (instead of 1s)
2. Each group of 0s gives a **sum term** (maxterm-based term)
3. The POS expression is the AND of all these sum terms

### 9.2 Alternative Method

1. Get the complement of f̄ by grouping the 0s
2. Apply De Morgan's theorem to get f in POS form

### 9.3 Steps

**Step 1:** Mark all cells with 0 in the K-map

**Step 2:** Group the 0s following the same K-map grouping rules

**Step 3:** For each group, write the **sum term**:
- Variable = 1 throughout the group → variable appears **complemented** in sum term
- Variable = 0 throughout the group → variable appears **uncomplemented** in sum term
- Variable changes → variable is **eliminated**

### 9.4 Example

**Given:** f(A,B,C) = Σm(0, 2, 3, 4, 5)

**0s are at:** m₁, m₆, m₇

K-map:
```
         BC
         00  01  11  10
    A=0 | 1 | 0 | 1 | 1 |
    A=1 | 1 | 1 | 0 | 0 |
```

**Grouping 0s:**
- Group 1: {m₆, m₇} → A=1, B=1 → sum term: (A̅ + B̅)
- Group 2: {m₁} → A=0, B=0, C=1 → sum term: (A + B + C̅)

**POS Result:** f = (A̅ + B̅)(A + B + C̅)

### 9.5 When to Use SOP vs. POS?

| Criterion | Use SOP | Use POS |
|-----------|---------|---------|
| More 1s than 0s | Less efficient | More efficient |
| More 0s than 1s | More efficient | Less efficient |
| Implementation | AND-OR / NAND-NAND | OR-AND / NOR-NOR |

---

## 10. Incompletely Specified Functions

### 10.1 What are Don't Care Conditions?

In some cases, certain input combinations **never occur** or the output for those combinations **doesn't matter**. These are called **don't care** conditions, denoted by **d** or **X** or **φ**.

**Common sources of don't cares:**
- **BCD codes:** Inputs 1010 through 1111 (10-15) never occur
- **Physical constraints:** Certain sensor combinations are impossible
- **Output irrelevance:** The output isn't used for certain inputs

### 10.2 Using Don't Cares in K-Maps

**Rule:** Treat don't cares as **either 0 or 1** — whichever helps create **larger groups** and a simpler expression.

- Include a don't care in a group if it helps enlarge the group
- Leave a don't care out if it doesn't help

### 10.3 Example

**Given:** f(A,B,C,D) = Σm(1, 3, 5, 7, 9) + d(6, 12, 13)

```
          CD
AB \    00   01   11   10
 00  |  0  |  1  |  1  |  0  |
 01  |  0  |  1  |  1  |  X  |
 11  |  X  |  X  |  0  |  0  |
 10  |  0  |  1  |  0  |  0  |
```

**Without don't cares:** f = A̅B̅D + A̅BD + AB̅C̅D (3 terms)

**With don't cares:** 
- d(6) → treat as 1: helps group {5,7,6} → but 6 is at AB=01,CD=10... 
- Better grouping: {1,3,5,7} can form a group of 4 if we include don't care (treat them as 1): C̅D or just D
- Group {1,3,5,7} → B̅D... let's verify: m1=0001, m3=0011, m5=0101, m7=0111 → A=0, C and B change, D=1 → A̅D

Actually: {1,3,5,7} → A=0 constant, D=1 constant, B and C change → A̅D
And {9} alone → AB̅C̅D. But if we use d(13)=1101: {9,13} → B̅C̅D

**With don't cares:** f = A̅D + B̅C̅D (2 terms — simpler!)

> **Key Exam Tip:** Don't cares can SIGNIFICANTLY reduce the complexity of your circuit. Always look for opportunities to include them in your groups!

---

## 11. Multiple Output Circuits

### 11.1 Concept

When a circuit has **multiple outputs** that share the same inputs, we can **share product terms** between outputs to reduce the total gate count.

### 11.2 Approach

1. Create a **separate K-map** for each output
2. Find prime implicants for each output individually
3. Look for **shared prime implicants** — product terms that appear in multiple outputs
4. Choose a combination that minimizes the **total number of unique gates**

### 11.3 Example

**Given:** Two functions with the same 3 inputs (A, B, C):

```
f₁(A,B,C) = Σm(0, 2, 3, 4, 5, 6)
f₂(A,B,C) = Σm(1, 2, 4, 6, 7)
```

**If minimized independently:**
- f₁ = A̅B + C̅ + AB̅C̅ (separate gates needed)
- f₂ = A̅C + BC + AB̅ (separate gates needed)

**If terms shared:**
- Common term: some product terms might be reusable
- f₁ = C̅ + A̅B (after simplification)
- f₂ = AC̅ + B (after simplification, sharing C̅ with an AND gate)

> **Exam Tip:** The goal is to minimize the **total cost** (gates + inputs), not to minimize each function independently.

---

## 12. Tabular Method for Minimization (Quine-McCluskey)

### 12.1 Why Tabular Method?

K-maps are practical only for ≤ 5 variables. The **Quine-McCluskey (QM) method** is a systematic, tabular approach that:
- Works for **any number of variables**
- Can be **programmed on a computer**
- Guarantees finding **all prime implicants**

### 12.2 Step-by-Step Algorithm

#### Step 1: List All Minterms in Binary

Group minterms by the **number of 1s** in their binary representation.

#### Step 2: Combine Adjacent Groups

Compare minterms in adjacent groups (groups differing by one 1). Two minterms can be combined if they differ in **exactly one bit position**.

- Replace the differing bit with a **dash (—)**
- Mark both original minterms as "checked" (✓)

#### Step 3: Repeat Combining

Continue combining terms from the new table using the same rule.

#### Step 4: Identify Prime Implicants

All **unchecked terms** (terms that could not be combined further) are **prime implicants**.

#### Step 5: Create Prime Implicant Chart

Create a table with:
- Rows = Prime Implicants
- Columns = Original Minterms
- Mark an × where a PI covers a minterm

#### Step 6: Find Essential PIs and Minimum Cover

- **Essential PI:** A PI that is the **only one** covering a particular minterm (column with a single ×)
- Select all essential PIs
- Cover remaining minterms with minimum additional PIs

### 12.3 Worked Example

**Given:** f(A,B,C,D) = Σm(0, 1, 2, 5, 6, 7, 8, 9, 10, 14)

**Step 1: Group by number of 1s**

| Group | Minterm | A B C D |
|-------|---------|---------|
| 0     | m₀      | 0 0 0 0 |
| 1     | m₁      | 0 0 0 1 |
|       | m₂      | 0 0 1 0 |
|       | m₈      | 1 0 0 0 |
| 2     | m₅      | 0 1 0 1 |
|       | m₆      | 0 1 1 0 |
|       | m₉      | 1 0 0 1 |
|       | m₁₀     | 1 0 1 0 |
| 3     | m₇      | 0 1 1 1 |
|       | m₁₄     | 1 1 1 0 |

**Step 2: First combination**

| Combined | Minterms | A B C D | Diff Bit |
|----------|----------|---------|----------|
| (0,1)    | 0,1      | 0 0 0 — | D        |
| (0,2)    | 0,2      | 0 0 — 0 | C        |
| (0,8)    | 0,8      | — 0 0 0 | A        |
| (1,5)    | 1,5      | 0 — 0 1 | B        |
| (1,9)    | 1,9      | — 0 0 1 | A        |
| (2,6)    | 2,6      | 0 — 1 0 | B        |
| (2,10)   | 2,10     | — 0 1 0 | A        |
| (8,9)    | 8,9      | 1 0 0 — | D        |
| (8,10)   | 8,10     | 1 0 — 0 | C        |
| (5,7)    | 5,7      | 0 1 — 1 | C        |
| (6,7)    | 6,7      | 0 1 1 — | D        |
| (6,14)   | 6,14     | — 1 1 0 | A        |
| (10,14)  | 10,14    | 1 — 1 0 | B        |

**Step 3: Second combination**

| Combined | Minterms | A B C D |
|----------|----------|---------|
| (0,1,8,9) | 0,1,8,9 | — 0 0 — | ← PI: B̅C̅ |
| (0,2,8,10) | 0,2,8,10 | — 0 — 0 | ← PI: B̅D̅ |
| (2,6,10,14) | 2,6,10,14 | — — 1 0 | ← PI: CD̅ |

Uncombined from Step 2: (1,5), (5,7), (6,7) remain unchecked:
- (1,5) = 0—01 → PI: A̅B̅D... wait, let me recheck.
- (5,7) = 01—1 → PI: A̅BD... no. A=0, B=1, D=1, C changes → A̅BD
- (6,7) = 011— → PI: A̅BC

**Prime Implicants:**

| PI | Expression | Covers Minterms |
|----|-----------|-----------------|
| P₁ | B̅C̅ | 0, 1, 8, 9 |
| P₂ | B̅D̅ | 0, 2, 8, 10 |
| P₃ | CD̅ | 2, 6, 10, 14 |
| P₄ | A̅C̅D | 1, 5 |
| P₅ | A̅BD | 5, 7 |
| P₆ | A̅BC | 6, 7 |

**Step 5: Prime Implicant Chart**

| PI | 0 | 1 | 2 | 5 | 6 | 7 | 8 | 9 | 10 | 14 |
|----|---|---|---|---|---|---|---|---|----|----|
| P₁ (B̅C̅) | × | × | | | | | × | × | | |
| P₂ (B̅D̅) | × | | × | | | | × | | × | |
| P₃ (CD̅) | | | × | | × | | | | × | × |
| P₄ (A̅C̅D) | | × | | × | | | | | | |
| P₅ (A̅BD) | | | | × | | × | | | | |
| P₆ (A̅BC) | | | | | × | × | | | | |

**Step 6: Essential PIs**
- m₉ is covered ONLY by P₁ → **P₁ is essential**
- m₁₄ is covered ONLY by P₃ → **P₃ is essential**
- m₅ is covered ONLY by P₄ or P₅

After selecting P₁ and P₃: Covered = {0,1,2,6,8,9,10,14}. Remaining = {5, 7}
- P₅ covers both {5, 7}

**Final Result:** f = B̅C̅ + CD̅ + A̅BD

---

## 13. Number Representation and Arithmetic Circuits

### 13.1 Number Systems

![Number representation systems — Unsigned binary, Sign-magnitude, One's complement, Two's complement](number_representation.png)

### 13.2 Positional Number System

A number N in base (radix) **r** with n integer digits:

```
N = dₙ₋₁ × rⁿ⁻¹ + dₙ₋₂ × rⁿ⁻² + ... + d₁ × r¹ + d₀ × r⁰
```

**Common bases:**

| Base | Name | Digits Used |
|------|------|-------------|
| 2 | Binary | 0, 1 |
| 8 | Octal | 0–7 |
| 10 | Decimal | 0–9 |
| 16 | Hexadecimal | 0–9, A–F |

### 13.3 Binary-Decimal Conversions

**Binary to Decimal:**

```
(1011)₂ = 1×2³ + 0×2² + 1×2¹ + 1×2⁰ = 8 + 0 + 2 + 1 = (11)₁₀
```

**Decimal to Binary (Repeated Division):**

```
13 ÷ 2 = 6  remainder 1  (LSB)
 6 ÷ 2 = 3  remainder 0
 3 ÷ 2 = 1  remainder 1
 1 ÷ 2 = 0  remainder 1  (MSB)

Result: (13)₁₀ = (1101)₂
```

### 13.4 Unsigned Numbers

An **n-bit unsigned number** represents values from **0** to **2ⁿ − 1**.

| Bits | Range |
|------|-------|
| 4    | 0 to 15 |
| 8    | 0 to 255 |
| 16   | 0 to 65,535 |
| 32   | 0 to 4,294,967,295 |

---

## 14. Addition of Unsigned Numbers

### 14.1 Binary Addition Rules

```
  0 + 0 = 0
  0 + 1 = 1
  1 + 0 = 1
  1 + 1 = 10  (sum=0, carry=1)
1 + 1 + 1 = 11  (sum=1, carry=1)
```

### 14.2 Example: 4-bit Addition

```
     1 1 1     ← carries
      1 0 1 1  (11)
    + 0 1 1 0  ( 6)
    ---------
    1 0 0 0 1  (17)
```

The carry out of the MSB indicates the result needs **more bits** (overflow for fixed-width).

### 14.3 Half Adder

Adds two single-bit numbers. No carry input.

![Arithmetic Circuits — Half Adder, Full Adder, and Ripple Carry Adder](arithmetic_circuits.png)

**Equations:**

```
Sum   = A ⊕ B       (XOR)
Carry = A · B       (AND)
```

**Truth Table:**

| A | B | Sum | Carry |
|---|---|-----|-------|
| 0 | 0 | 0   | 0     |
| 0 | 1 | 1   | 0     |
| 1 | 0 | 1   | 0     |
| 1 | 1 | 0   | 1     |

### 14.4 Full Adder

Adds two bits **plus a carry-in** from the previous stage.

**Equations:**

```
Sum  = A ⊕ B ⊕ Cᵢₙ
Cₒᵤₜ = A·B + Cᵢₙ·(A ⊕ B)
```

Alternatively:

```
Cₒᵤₜ = A·B + A·Cᵢₙ + B·Cᵢₙ  (majority function)
```

**Truth Table:**

| A | B | Cᵢₙ | Sum | Cₒᵤₜ |
|---|---|------|-----|-------|
| 0 | 0 | 0    | 0   | 0     |
| 0 | 0 | 1    | 1   | 0     |
| 0 | 1 | 0    | 1   | 0     |
| 0 | 1 | 1    | 0   | 1     |
| 1 | 0 | 0    | 1   | 0     |
| 1 | 0 | 1    | 0   | 1     |
| 1 | 1 | 0    | 0   | 1     |
| 1 | 1 | 1    | 1   | 1     |

### 14.5 Ripple Carry Adder (RCA)

An **n-bit ripple carry adder** is constructed by **cascading n full adders**. The carry output of each stage connects to the carry input of the next stage.

**For a 4-bit adder (adding A₃A₂A₁A₀ + B₃B₂B₁B₀):**

```
Stage 0: S₀ = A₀ ⊕ B₀ ⊕ C₀       C₁ = A₀B₀ + C₀(A₀ ⊕ B₀)
Stage 1: S₁ = A₁ ⊕ B₁ ⊕ C₁       C₂ = A₁B₁ + C₁(A₁ ⊕ B₁)
Stage 2: S₂ = A₂ ⊕ B₂ ⊕ C₂       C₃ = A₂B₂ + C₂(A₂ ⊕ B₂)
Stage 3: S₃ = A₃ ⊕ B₃ ⊕ C₃       C₄ = A₃B₃ + C₃(A₃ ⊕ B₃)
```

**Disadvantage:** The carry must **ripple through** all stages sequentially. For an n-bit adder, the worst-case delay is proportional to **n** (specifically, 2n gate delays for carry propagation).

### 14.6 Overflow Detection in Unsigned Addition

**Overflow** occurs when the result cannot be represented in the given number of bits.

For unsigned numbers: **Overflow = Carry out of the MSB (Cₙ = 1)**

---

## 15. Signed Numbers

### 15.1 Sign-Magnitude Representation

- **MSB** = sign bit (0 = positive, 1 = negative)
- Remaining bits = magnitude

| Number | 8-bit Sign-Magnitude |
|--------|---------------------|
| +45    | 0 0101101 |
| −45    | 1 0101101 |
| +0     | 0 0000000 |
| −0     | 1 0000000 |

**Range with n bits:** −(2ⁿ⁻¹ − 1) to +(2ⁿ⁻¹ − 1)

**Problem:** Two representations of zero; addition/subtraction logic is complex.

### 15.2 One's Complement

- **Positive numbers:** Same as unsigned binary
- **Negative numbers:** Complement (flip) all bits of the positive number

| Number | 8-bit 1's Complement |
|--------|---------------------|
| +45    | 00101101 |
| −45    | 11010010 |
| +0     | 00000000 |
| −0     | 11111111 |

**Range with n bits:** −(2ⁿ⁻¹ − 1) to +(2ⁿ⁻¹ − 1)

**Problem:** Still two representations of zero.

### 15.3 Two's Complement (Most Widely Used)

- **Positive numbers:** Same as unsigned binary
- **Negative numbers:** Flip all bits and add 1

```
To find 2's complement of a number:
Step 1: Find the 1's complement (flip all bits)
Step 2: Add 1

Example: -45 in 8-bit 2's complement
+45 = 00101101
Flip = 11010010
+1  = 11010011  ← This is -45
```

**Range with n bits:** **−2ⁿ⁻¹** to **+(2ⁿ⁻¹ − 1)**

| Bits | Range |
|------|-------|
| 4    | −8 to +7 |
| 8    | −128 to +127 |
| 16   | −32,768 to +32,767 |

**Advantages:**
- Only **one representation of zero**
- Addition and subtraction use the **same hardware**
- No need for separate subtraction circuits

### 15.4 Two's Complement Addition/Subtraction

**Addition:** Simply add the two numbers (including sign bits). Discard any carry out beyond n bits.

```
Example: 5 + (-3) in 4-bit 2's complement
  0101  (+5)
+ 1101  (-3)
------
 10010  → Discard carry → 0010 = +2 ✓
```

**Subtraction:** A − B = A + (−B) = A + (2's complement of B)

```
Example: 5 - 3 in 4-bit 2's complement
A - B = A + (-B)
  0101  (+5)
+ 1101  (-3)     ← 2's complement of 3 (0011 → 1100+1 = 1101)
------
 10010  → Discard carry → 0010 = +2 ✓
```

### 15.5 Overflow Detection in Two's Complement

Overflow occurs when adding two numbers of the **same sign** produces a result of the **opposite sign**.

```
Overflow = Cₙ ⊕ Cₙ₋₁
```

(XOR of the carry INTO the sign bit and the carry OUT of the sign bit)

| Case | Cₙ₋₁ (into MSB) | Cₙ (out of MSB) | Overflow? |
|------|------------------|------------------|-----------|
| 0    | 0                | 0                | No        |
| 1    | 0                | 1                | **Yes**   |
| 2    | 1                | 0                | **Yes**   |
| 3    | 1                | 1                | No        |

**Example of Overflow:**
```
  0111  (+7)
+ 0001  (+1)
------
  1000  = -8 ← WRONG! Overflow occurred (two positives, negative result)
```

---

## 16. Fast Adders

### 16.1 Problem with Ripple Carry Adder

The ripple carry adder has a delay proportional to **n** (the number of bits). For a 32-bit adder, this means 64 gate delays — **too slow** for high-speed applications.

### 16.2 Carry Lookahead Adder (CLA)

The CLA **computes all carries simultaneously** using combinational logic, instead of waiting for them to ripple.

![Carry Lookahead Adder — Signal equations, expanded carry equations, and block diagram](carry_lookahead_adder.png)

#### Generate and Propagate Signals

For each bit position i, define:

```
Generate:   Gᵢ = Aᵢ · Bᵢ         (carry is GENERATED when both inputs are 1)
Propagate:  Pᵢ = Aᵢ ⊕ Bᵢ         (carry is PROPAGATED when exactly one input is 1)
```

**Key Insight:** A carry is produced at position i if:
- It is **generated** at position i, OR
- It is **propagated** from position i−1

```
Cᵢ₊₁ = Gᵢ + Pᵢ · Cᵢ
```

#### Expanded Carry Equations (4-bit CLA)

By recursively expanding, all carries depend **only on G, P, and C₀**:

```
C₁ = G₀ + P₀·C₀

C₂ = G₁ + P₁·G₀ + P₁·P₀·C₀

C₃ = G₂ + P₂·G₁ + P₂·P₁·G₀ + P₂·P₁·P₀·C₀

C₄ = G₃ + P₃·G₂ + P₃·P₂·G₁ + P₃·P₂·P₁·G₀ + P₃·P₂·P₁·P₀·C₀
```

**Sum bits:**

```
Sᵢ = Pᵢ ⊕ Cᵢ
```

#### Delay Analysis

| Adder Type | Carry Delay | Total Delay (n-bit) |
|------------|-------------|---------------------|
| Ripple Carry | 2n gate delays | O(n) |
| Carry Lookahead | 2 gate delays (constant) | O(1) for carry, O(1) for sum |

The CLA computes all carries in just **2 levels of logic** (AND-OR), regardless of the number of bits!

#### Practical Limitation

For large n, the carry equations become very complex (fan-in grows). Practical CLAs are built using **4-bit CLA blocks** cascaded with higher-level lookahead.

### 16.3 Carry-Select Adder (CSA)

**Idea:** Compute the sum for **both carry-in = 0 and carry-in = 1** simultaneously, then select the correct result when the actual carry-in arrives.

**Structure (for 8-bit, split into two 4-bit halves):**

```
Lower 4 bits: Standard 4-bit adder (C₀ known)
Upper 4 bits: TWO 4-bit adders running in parallel
  - Adder A: assumes Cᵢₙ = 0
  - Adder B: assumes Cᵢₙ = 1
MUX: When carry from lower half arrives, select the correct upper result
```

**Delay:** O(√n) — faster than ripple, simpler than full CLA.

### 16.4 Carry-Skip Adder

**Idea:** If a group of bits all have Pᵢ = 1 (propagate), then the carry simply "skips" through the entire group.

**Group Propagate:**

```
P_group = P₀ · P₁ · P₂ · P₃
```

If P_group = 1, then:
```
C_out_group = C_in_group  (carry skips through)
```

The skip path bypasses the ripple chain, reducing worst-case delay.

**Delay:** O(√n) — a good compromise between speed and hardware cost.

### 16.5 Comparison of Adder Architectures

| Adder Type | Delay | Hardware Cost | Complexity |
|------------|-------|---------------|------------|
| Ripple Carry | O(n) | O(n) — lowest | Simplest |
| Carry Lookahead | O(log n) | O(n log n) — highest | Most complex |
| Carry Select | O(√n) | O(n) — moderate | Moderate |
| Carry Skip | O(√n) | O(n) — moderate | Moderate |

---

## Quick Reference: Key Formulas

| Topic | Formula |
|-------|---------|
| Minterms for n vars | 2ⁿ minterms |
| K-map group of 2ᵏ | Eliminates k variables |
| Half Adder Sum | S = A ⊕ B |
| Half Adder Carry | C = A · B |
| Full Adder Sum | S = A ⊕ B ⊕ Cᵢₙ |
| Full Adder Carry | Cₒᵤₜ = AB + Cᵢₙ(A⊕B) |
| CLA Generate | Gᵢ = Aᵢ · Bᵢ |
| CLA Propagate | Pᵢ = Aᵢ ⊕ Bᵢ |
| CLA Carry | Cᵢ₊₁ = Gᵢ + Pᵢ·Cᵢ |
| 2's Complement | Flip all bits + 1 |
| n-bit unsigned range | 0 to 2ⁿ − 1 |
| n-bit 2's comp range | −2ⁿ⁻¹ to 2ⁿ⁻¹ − 1 |
| Overflow (2's comp) | Cₙ ⊕ Cₙ₋₁ |
| De Morgan's 1 | (A+B)̄ = Ā·B̄ |
| De Morgan's 2 | (A·B)̄ = Ā+B̄ |

---

## Exam Tips

1. **Always simplify** using K-maps before drawing circuits — saves time and marks
2. **Don't cares are your friend** — always check if don't care conditions can enlarge your groups
3. **Universal gates:** Be ready to convert any circuit to NAND-only or NOR-only
4. **Two's complement** is the most important number system — practice conversions and addition
5. **CLA equations:** Memorize the generate, propagate, and expanded carry formulas
6. **POS vs SOP:** Choose the form with fewer terms (count 0s vs 1s in truth table)
7. **Quine-McCluskey:** Follow the algorithm step-by-step; don't skip grouping stages
8. **Check your K-map groupings:** Ensure every 1 is covered and groups are powers of 2

---

*End of Unit 1 Notes — Introduction to Logic Circuits*
