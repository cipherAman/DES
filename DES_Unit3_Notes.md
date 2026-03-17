# UNIT 3: SYNCHRONOUS SEQUENTIAL CIRCUITS, ASYNCHRONOUS CIRCUITS & CMOS LOGIC — Detailed Exam Notes

---

## Table of Contents

### Part A: Synchronous Sequential Circuits
1. [Introduction to Synchronous Sequential Circuits](#1-introduction-to-synchronous-sequential-circuits)
2. [Basic Design Steps](#2-basic-design-steps)
3. [State Assignment Problem](#3-state-assignment-problem)
4. [Mealy and Moore State Models](#4-mealy-and-moore-state-models)
5. [Serial Adders](#5-serial-adders)
6. [State Minimization](#6-state-minimization)

### Part B: Asynchronous Sequential Circuits
7. [Introduction to Asynchronous Sequential Circuits](#7-introduction-to-asynchronous-sequential-circuits)
8. [Analysis of Asynchronous Circuits](#8-analysis-of-asynchronous-circuits)
9. [Design of Asynchronous Circuits](#9-design-of-asynchronous-circuits)
10. [Hazards and Races](#10-hazards-and-races)

### Part C: Introduction to CMOS Logic
11. [MOS Transistor Basics](#11-mos-transistor-basics)
12. [CMOS Logic Gates](#12-cmos-logic-gates)
13. [Complex CMOS Logic](#13-complex-cmos-logic)
14. [CMOS Characteristics and Properties](#14-cmos-characteristics-and-properties)

---

# PART A: SYNCHRONOUS SEQUENTIAL CIRCUITS

---

## 1. Introduction to Synchronous Sequential Circuits

### 1.1 What is a Synchronous Sequential Circuit?

A **synchronous sequential circuit** is one where:
- All state changes occur **only at discrete clock edges**
- All flip-flops share a **common clock signal**
- The circuit has **memory** (stores state in flip-flops)

### 1.2 General Model

```
                ┌─────────────────────────┐
   Inputs ─────→│   Combinational Logic   │─────→ Outputs
                │   (Next State + Output) │
                └──────┬─────────────┬────┘
                       │ Next State  │ Present State
                       ↓             ↑
                ┌──────────────────────────┐
                │    State Register        │
                │    (Flip-Flops)          │
                │        ↑ CLK             │
                └──────────────────────────┘
```

### 1.3 Key Components

| Component | Description |
|-----------|-----------|
| **Inputs (X)** | External signals to the circuit |
| **Outputs (Z)** | Results produced by the circuit |
| **Present State (Q)** | Current state stored in flip-flops |
| **Next State (Q⁺)** | State the circuit will enter at next clock edge |
| **Combinational Logic** | Computes next state and outputs |
| **State Register** | Flip-flops that store the current state |

### 1.4 Representation Methods

| Method | Description |
|--------|-----------|
| **State Diagram** | Graphical: circles for states, arrows for transitions |
| **State Table** | Tabular: lists present state, inputs, next state, outputs |
| **State Equations** | Algebraic: Boolean expressions for next state and outputs |

---

## 2. Basic Design Steps

### 2.1 Complete Design Procedure

The design of a synchronous sequential circuit follows these **systematic steps**:

```
Step 1: Problem Specification
         ↓
Step 2: State Diagram
         ↓
Step 3: State Table
         ↓
Step 4: State Minimization (reduce redundant states)
         ↓
Step 5: State Assignment (assign binary codes to states)
         ↓
Step 6: Choose Flip-Flop Type
         ↓
Step 7: Derive Excitation Equations (using K-maps)
         ↓
Step 8: Derive Output Equations (using K-maps)
         ↓
Step 9: Draw the Circuit
         ↓
Step 10: Verify correctness
```

### 2.2 Step-by-Step Details

#### Step 1: Problem Specification
- Understand the desired behavior of the circuit
- Identify inputs, outputs, and constraints
- Determine if Mealy or Moore model is more suitable

#### Step 2: State Diagram
- Identify all distinct states needed
- Draw circles for each state
- Draw transitions (arrows) with input/output labels
- Mark the **initial state** with an extra arrow

#### Step 3: State Table
Convert the state diagram into a tabular form:

| Present State | Input = 0 | Input = 1 |
|--------------|-----------|-----------|
| | Next State / Output | Next State / Output |

#### Step 4: State Minimization
- Eliminate **equivalent states** (states with identical behavior)
- Methods: Implication table, partitioning (covered in Section 6)

#### Step 5: State Assignment
- Assign binary codes to each state (covered in Section 3)
- Different assignments lead to different circuit complexities

#### Step 6: Choose Flip-Flop Type
- D, T, JK, or SR flip-flops
- Determines the excitation table to use

#### Step 7: Derive Excitation Equations
- Create a **transition table** (binary-coded state table)
- For each flip-flop, determine the required input using the excitation table
- Use **K-maps** to minimize each excitation equation

#### Step 8: Derive Output Equations
- Determine output values from the transition table
- Use K-maps to minimize output equations

#### Step 9: Draw the Circuit
- Implement excitation and output equations using gates
- Connect to flip-flops with common clock

### 2.3 Worked Example: Sequence Detector (detects "101")

![State diagram and state table for a sequence detector that detects the input sequence "101"](state_diagram_example.png)

**Problem:** Design a circuit that outputs 1 whenever the input sequence "101" is detected (overlapping allowed).

**Step 1: Identify states**
- **S0:** Initial state (no part of "101" seen)
- **S1:** "1" has been received
- **S2:** "10" has been received

**Step 2: State Diagram (Mealy model)**

```
S0 --1/0--> S1 --0/0--> S2 --1/1--> S1
S0 --0/0--> S0
S1 --1/0--> S1
S2 --0/0--> S0
```

**Step 3: State Table**

| Present State | x = 0 | x = 1 |
|--------------|-------|-------|
| | Next/Output | Next/Output |
| S0 | S0/0 | S1/0 |
| S1 | S2/0 | S1/0 |
| S2 | S0/0 | S1/1 |

**Step 4: State Assignment** (2 flip-flops needed for 3 states)

| State | y₁ y₀ |
|-------|--------|
| S0    | 0 0    |
| S1    | 0 1    |
| S2    | 1 0    |

**Step 5: Transition Table (with binary encoding)**

| y₁ | y₀ | x | Y₁ | Y₀ | z |
|----|-----|---|-----|-----|---|
| 0  | 0  | 0 | 0  | 0  | 0 |
| 0  | 0  | 1 | 0  | 1  | 0 |
| 0  | 1  | 0 | 1  | 0  | 0 |
| 0  | 1  | 1 | 0  | 1  | 0 |
| 1  | 0  | 0 | 0  | 0  | 0 |
| 1  | 0  | 1 | 0  | 1  | 1 |
| 1  | 1  | 0 | X  | X  | X |
| 1  | 1  | 1 | X  | X  | X |

(y₁y₀ = 11 is unused → don't care)

**Step 6: Excitation Equations (using D flip-flops, D = Q⁺)**

Using K-maps:

```
D₁ = Y₁ = y̅₁ · y₀ · x̅          (from K-map for Y₁)
D₀ = Y₀ = x                    (from K-map for Y₀ — simplified with don't cares)
z  = y₁ · x                    (from K-map for output)
```

**Step 7: Circuit**
- Two D flip-flops (FF₁ and FF₀)
- D₁ = y̅₁ · y₀ · x̅ (requires AND gate with 3 inputs including inverters)
- D₀ = x (directly connected)
- z = y₁ · x (one AND gate)

---

## 3. State Assignment Problem

### 3.1 What is State Assignment?

**State assignment** is the process of assigning **binary codes** to symbolic states. For a machine with **k states**, we need **n = ⌈log₂ k⌉** flip-flops.

With n flip-flops, there are **2ⁿ** possible codes, and the number of distinct assignments is:

```
(2ⁿ)! / (2ⁿ − k)!  possible assignments
```

Many assignments are **equivalent** under variable permutation and complementation, but different assignments still produce circuits with **different costs**.

### 3.2 Why Does State Assignment Matter?

Different binary assignments lead to:
- Different **excitation equations** (from K-maps)
- Different **gate counts** and circuit complexity
- Different **speed** characteristics

**Example:** For 3 states {S0, S1, S2} with 2 flip-flops:

| Assignment A | Assignment B | Assignment C |
|-------------|-------------|-------------|
| S0 = 00 | S0 = 00 | S0 = 00 |
| S1 = 01 | S1 = 01 | S1 = 10 |
| S2 = 10 | S2 = 11 | S2 = 01 |

Each gives different K-map groupings → different circuit cost.

### 3.3 State Assignment Guidelines

**Guideline 1 — Adjacent Codes to States with Same Next State:**
- States that have the **same next state** for a given input should be assigned **adjacent codes** (differ by 1 bit)
- This helps K-map groupings

**Guideline 2 — Adjacent Codes to States that are Next States of Same State:**
- States that are the **next states of the same present state** should be assigned adjacent codes

**Guideline 3 — Adjacent Codes to States with Same Output:**
- States that produce the **same output** for a given input should have adjacent codes

### 3.4 State Assignment Strategies

| Strategy | Method | Quality |
|----------|--------|---------|
| **Sequential** | S0=00, S1=01, S2=10, S3=11 | Simple, may not be optimal |
| **Gray code** | Adjacent states differ by 1 bit | Better for sequential machines |
| **One-hot** | One FF per state (S0=001, S1=010, S2=100) | Fast but uses more FFs |
| **Minimum cost** | Try guidelines, pick lowest cost | Best but requires effort |

### 3.5 One-Hot Encoding

Each state uses **one flip-flop** (only one FF is HIGH at a time):

| State | Encoding (k flip-flops) |
|-------|------------------------|
| S0 | 001 |
| S1 | 010 |
| S2 | 100 |

**Advantages:**
- Very **simple excitation logic** (often just wiring)
- Fast state decoding (each state = one FF output)
- Good for FPGAs (flip-flops are abundant)

**Disadvantages:**
- Uses **k flip-flops** instead of ⌈log₂ k⌉
- Not efficient for many states in ASIC designs

### 3.6 State Assignment Example

For a 4-state machine, compare two assignments:

**Assignment 1 (Binary):** S0=00, S1=01, S2=10, S3=11

**Assignment 2 (Gray):** S0=00, S1=01, S2=11, S3=10

Both use 2 flip-flops, but produce different K-maps. The assignment with more **adjacent groupings** in K-maps yields a simpler circuit.

---

## 4. Mealy and Moore State Models

### 4.1 Overview

![Mealy and Moore state machine block diagrams, with example state diagrams](mealy_moore_models.png)

### 4.2 Moore Machine

**Output depends ONLY on the present state** (not on the current input).

**Notation in State Diagram:** Output is written **inside the state circle** (State/Output).

```
State diagram circle: (S0/Z)
```

**Block Diagram:**

```
Inputs → [Next State Logic] → State Register → [Output Logic] → Outputs
              ↑                     │                ↑
              └─────────────────────┘                │
                  (Present State)                    │
                  (Present State) ───────────────────┘
```

**Moore State Table:**

| Present State | Next State (x=0) | Next State (x=1) | Output |
|--------------|-------------------|-------------------|--------|
| S0 | ... | ... | 0 |
| S1 | ... | ... | 1 |

Note: Output column depends **only on the present state**.

### 4.3 Mealy Machine

**Output depends on BOTH the present state AND the current input**.

**Notation in State Diagram:** Output is written **on the transition arrows** (Input/Output).

```
Transition arrow label: x/Z
```

**Block Diagram:**

```
Inputs → [Next State Logic] → State Register
  │            ↑                     │
  │            └─────────────────────┘
  │                (Present State)
  └──────────→ [Output Logic] → Outputs
                    ↑
                    │ (Present State)
```

**Mealy State Table:**

| Present State | x=0 (Next/Output) | x=1 (Next/Output) |
|--------------|-------------------|-------------------|
| S0 | S0/0 | S1/0 |
| S1 | S2/0 | S1/1 |

### 4.4 Comparison: Mealy vs Moore

| Feature | Moore | Mealy |
|---------|-------|-------|
| **Output depends on** | State only | State + Input |
| **Output labeled on** | State circles | Transition arrows |
| **Number of states** | Generally MORE | Generally FEWER |
| **Output timing** | Changes only at clock edge | Can change between clock edges (asynchronous with input) |
| **Output glitches** | Less prone | More prone (input sensitive) |
| **Latency** | One clock cycle more | Responds faster |
| **Typical use** | When glitch-free output is needed | When fewer states desired |

### 4.5 Conversion Between Models

**Mealy to Moore:**
1. For each Mealy state with **different outputs on incoming transitions**, create **multiple Moore states** (one per distinct output)
2. Assign the output that was on the incoming transition to the new Moore state

**Moore to Mealy:**
1. Move the output of each **destination state** to the **transition arrows** going into that state
2. Merge states that become equivalent

**Example:** Moore machine with S0/0 and S1/1

Equivalent Mealy: Transitions going to S0 get output 0; transitions going to S1 get output 1.

### 4.6 Moore Machine Design Example: Even Parity Checker

**Problem:** Output Z = 1 when the total number of 1s received so far is **even**.

**States:**
- **EVEN:** Even number of 1s seen (output 1)
- **ODD:** Odd number of 1s seen (output 0)

**State Diagram (Moore):**

```
→ (EVEN/1) --1--> (ODD/0) --1--> (EVEN/1)
   ↑    0↗↙                0↗↙     ↑
   └────┘                         └────┘
```

**State Table:**

| Present State | x=0 | x=1 | Output |
|--------------|-----|-----|--------|
| EVEN | EVEN | ODD | 1 |
| ODD | ODD | EVEN | 0 |

**Assignment:** EVEN = 0, ODD = 1 (one flip-flop)

**Excitation (D flip-flop):** D = Q ⊕ x (T flip-flop with T = x would also work)

**Output:** Z = Q̅

---

## 5. Serial Adders

### 5.1 Concept

A **serial adder** adds two n-bit binary numbers **one bit at a time** (LSB first), using:
- One **Full Adder** (combinational)
- One **D flip-flop** (to store the carry between clock cycles)
- **Shift registers** to supply the operand bits serially

This is a classic example of a **synchronous sequential circuit**.

![Serial Adder — Circuit with shift registers, full adder, carry flip-flop, and state diagram](serial_adder_circuit.png)

### 5.2 Operation

At each clock cycle:
1. The LSB of each shift register feeds into the Full Adder
2. The carry from the previous addition (stored in FF) feeds into the Full Adder
3. The Sum output is shifted into the result register
4. The new Carry is stored in the FF for the next cycle
5. Both shift registers shift right

After **n clock cycles**, the complete sum is in the result register.

### 5.3 State Diagram

The serial adder has **2 states** based on the carry:
- **S0:** Carry = 0
- **S1:** Carry = 1

**State/Transition Table (Mealy Model):**

| Present State (Carry) | Input ab | Next State | Sum (s) |
|----------------------|----------|------------|---------|
| S0 (C=0) | 00 | S0 | 0 |
| S0 (C=0) | 01 | S0 | 1 |
| S0 (C=0) | 10 | S0 | 1 |
| S0 (C=0) | 11 | S1 | 0 |
| S1 (C=1) | 00 | S0 | 1 |
| S1 (C=1) | 01 | S1 | 0 |
| S1 (C=1) | 10 | S1 | 0 |
| S1 (C=1) | 11 | S1 | 1 |

### 5.4 Design Equations

Using state variable y (carry) and inputs a, b:

**Next state (new carry):**

```
Y = ab + ay + by = ab + (a + b)·y = ab + (a ⊕ b)·y + ab·y
```

Simplified: **Y = ab + (a ⊕ b)·y** ← This is exactly the Full Adder carry equation!

**Output (sum):**

```
s = a ⊕ b ⊕ y
```

This is exactly the Full Adder sum equation!

### 5.5 Serial Adder vs Parallel Adder

| Feature | Serial Adder | Parallel (Ripple) Adder |
|---------|-------------|------------------------|
| **Hardware** | 1 FA + 1 FF | n FAs |
| **Speed** | n clock cycles | 1 clock cycle (with delay) |
| **Cost** | Very low | Higher (more gates) |
| **Data format** | Serial (bit-by-bit) | Parallel (all bits at once) |
| **Use case** | Low-cost, low-speed | High-speed |

### 5.6 Serial Subtractor

Similar to serial adder but computes A − B = A + (2's complement of B).

**Modification:**
- Complement each bit of B (using XOR gate with control signal)
- Initialize the carry flip-flop to **1** (instead of 0)

---

## 6. State Minimization

### 6.1 Why Minimize States?

- Fewer states → **fewer flip-flops** → simpler circuit
- Fewer states → **simpler combinational logic**
- Remove **redundant/equivalent states** without changing the circuit's behavior

### 6.2 Equivalent States

Two states Sᵢ and Sⱼ are **equivalent** if and only if, for **every possible input sequence**:
1. They produce the **same output sequence**
2. They transition to **equivalent next states**

If Sᵢ ≡ Sⱼ, then one can be eliminated and all transitions to it redirected to the other.

### 6.3 Method 1: Implication Table (Pair Chart)

![State minimization using the implication table — step-by-step process with state table, triangular chart, and result](state_minimization.png)

**Algorithm:**

**Step 1:** Create a **triangular table** with one cell for each pair of states (Sᵢ, Sⱼ) where i < j.

**Step 2: Initial Pass** — For each pair:
- If outputs differ for any input → mark with **✗** (definitely NOT equivalent)
- Otherwise → list the **implied pairs** that must also be equivalent

**Step 3: Iterative Check** — Repeat until no more changes:
- For each unmarked cell, check if any implied pair has been marked ✗
- If yes → mark this cell with ✗ too (because equivalence depends on the implied pair)

**Step 4:** All remaining **unmarked pairs** are equivalent states.

**Step 5:** Merge equivalent states and rewrite the state table.

### 6.4 Worked Example

**Given State Table:**

| Present State | Next State (x=0) | Next State (x=1) | Output (x=0) | Output (x=1) |
|--------------|-------------------|-------------------|---------------|---------------|
| A | B | C | 0 | 0 |
| B | D | E | 0 | 1 |
| C | D | E | 1 | 0 |
| D | D | C | 0 | 0 |
| E | D | E | 0 | 1 |

**Step 1: Build implication table**

Pairs to consider: (A,B), (A,C), (A,D), (A,E), (B,C), (B,D), (B,E), (C,D), (C,E), (D,E)

**Step 2: Initial incompatibility check** (compare outputs)

| Pair | Out(0) | Out(1) | Compatible? | Implied Pairs |
|------|--------|--------|-------------|---------------|
| (A,B) | 0,0 ✓ | 0,1 ✗ | **✗** | — |
| (A,C) | 0,1 ✗ | — | **✗** | — |
| (A,D) | 0,0 ✓ | 0,0 ✓ | Check | (B,D), (C,C) → (B,D) |
| (A,E) | 0,0 ✓ | 0,1 ✗ | **✗** | — |
| (B,C) | 0,1 ✗ | — | **✗** | — |
| (B,D) | 0,0 ✓ | 1,0 ✗ | **✗** | — |
| (B,E) | 0,0 ✓ | 1,1 ✓ | Check | (D,D)✓, (E,E)✓ → **Equivalent!** |
| (C,D) | 1,0 ✗ | — | **✗** | — |
| (C,E) | 1,0 ✗ | — | **✗** | — |
| (D,E) | 0,0 ✓ | 0,1 ✗ | **✗** | — |

**Step 3: Check implied pairs**
- (A,D) requires (B,D) to be equivalent → but (B,D) is ✗ → **Mark (A,D) as ✗**

**Step 4: Results**
- Only **B ≡ E** (equivalent states)

**Step 5: Minimized State Table** (merge B and E into B'):

| Present State | Next State (x=0) | Next State (x=1) | Output (x=0) | Output (x=1) |
|--------------|-------------------|-------------------|---------------|---------------|
| A | B' | C | 0 | 0 |
| B' | D | B' | 0 | 1 |
| C | D | B' | 1 | 0 |
| D | D | C | 0 | 0 |

Reduced from **5 states** to **4 states**!

### 6.5 Method 2: Partition-Based Method

**Step 1:** Create initial partition P₀ based on outputs:
- Group states with **identical outputs** for all inputs together

**Step 2:** Refine the partition:
- For each group, check if all states in the group go to states in the **same group** for each input
- If not, split the group

**Step 3:** Repeat Step 2 until no further splitting occurs. The final partition gives equivalent state groups.

**Example using the same state table:**

```
P₀ = {A, B, D, E} {C}          (grouped by output pattern)
     (outputs: 0,_ ) (outputs: 1,0)

Wait — outputs differ within first group:
  A: 0,0    B: 0,1    D: 0,0    E: 0,1
  
P₀ = {A, D} {B, E} {C}        (grouped by [out(0), out(1)])
```

Check next states:
- {A, D}: A→(B,C), D→(D,C). B is in {B,E}, D is in {A,D}. Different groups → split? 
  - For x=0: A→B (group {B,E}), D→D (group {A,D}) — **different** → split
  
```
P₁ = {A} {D} {B, E} {C}
```

Check {B, E}: B→(D,E), E→(D,E). Same! → **B ≡ E confirmed.**

Final result matches: **B ≡ E**.

### 6.6 Completely Specified vs. Incompletely Specified Machines

| Type | All state/input combos defined? | Minimization |
|------|--------------------------------|-------------|
| Completely specified | Yes | Use implication table or partitioning |
| Incompletely specified | No (some don't cares) | More complex — use compatible pairs |

For incompletely specified machines, states may be **compatible** (not strictly equivalent), and different compatible groupings may yield different results.

---

# PART B: ASYNCHRONOUS SEQUENTIAL CIRCUITS

---

## 7. Introduction to Asynchronous Sequential Circuits

### 7.1 What is an Asynchronous Sequential Circuit?

An **asynchronous sequential circuit** has:
- **No clock signal** — state changes occur when inputs change
- State variables feed back through **delay elements** (gate/wire delays)
- Behavior depends on the **ordering and timing** of input changes

![Asynchronous sequential circuit — General structure and primitive flow table example](async_sequential_circuit.png)

### 7.2 Key Differences from Synchronous Circuits

| Feature | Synchronous | Asynchronous |
|---------|------------|-------------|
| **Clock** | Required | None |
| **State change** | At clock edges only | When inputs change |
| **Timing** | Predictable | Depends on delays |
| **Hazards** | Less critical | Critical concern |
| **Speed** | Limited by clock period | Potentially faster |
| **Design complexity** | Easier | Harder |

### 7.3 Structure

```
Inputs (X) → [Combinational Logic] → Outputs (Z)
                    ↓            ↑
              Excitation (Y)    State (y)
                    ↓            ↑
                 [Delay] ────────┘
```

- **Excitation variables (Y):** Outputs of combinational logic going to delays
- **State variables (y):** Outputs of delays feeding back as inputs
- When **Y = y** (excitation equals state), the circuit is in a **stable state**
- When **Y ≠ y**, the circuit is in a **transitional (unstable) state** and will keep changing until Y = y

### 7.4 Fundamental Mode Assumption

For analysis/design, we assume **fundamental mode**:
- Only **one input** changes at a time
- Inputs don't change until the circuit reaches a **stable state**
- This simplifies analysis by avoiding race conditions

---

## 8. Analysis of Asynchronous Circuits

### 8.1 Analysis Procedure

**Step 1:** Identify feedback loops — where outputs connect back to inputs

**Step 2:** Cut the feedback loops and label:
- **Y** = excitation variables (before delay)
- **y** = state variables (after delay)

**Step 3:** Write Boolean equations for Y (excitation) and Z (output) in terms of inputs and y

**Step 4:** Create the **excitation table/flow table**

**Step 5:** Identify **stable states** (where Y = y) — circle them in the flow table

**Step 6:** Trace transitions: When an input changes from a stable state:
1. Find the new Y value
2. This becomes the new y (after delay)
3. Check if Y = y in the new state → stable? Or continue transitioning

### 8.2 Flow Table (Transition Table)

The flow table for asynchronous circuits shows:
- Rows = State variable combinations (y₁y₀)
- Columns = Input variable combinations (x₁x₀)
- Entries = Next state (Y₁Y₀) — circled if stable (Y = y)

**Example Flow Table:**

| y₁y₀ \ x₁x₀ | 00 | 01 | 11 | 10 |
|--------------|-----|-----|-----|-----|
| 00 | **(00)** | 01 | 11 | **(00)** |
| 01 | 00 | **(01)** | 11 | 00 |
| 11 | 00 | 01 | **(11)** | 10 |
| 10 | 00 | 01 | **(10)** | **(10)** |

Entries in **bold parentheses** are **stable states** (Y = y for that row).

---

## 9. Design of Asynchronous Circuits

### 9.1 Design Steps

1. **Problem specification** → Understand the desired behavior
2. **Primitive flow table** → One stable state per row per input combination
3. **State reduction** → Merge compatible rows
4. **State assignment** → Assign binary codes avoiding critical races
5. **Excitation and output equations** → Derive from the flow table using K-maps
6. **Circuit implementation** → Implement using gates (usually NAND/NOR)
7. **Hazard analysis** → Check and eliminate hazards

### 9.2 Primitive Flow Table

In a **primitive flow table**:
- Each row has **exactly one stable state** (circled)
- Other entries are either next states (transitions) or dashes (don't care)

**Example:** SR latch primitive flow table

| State | S=0,R=0 | S=0,R=1 | S=1,R=0 | S=1,R=1 |
|-------|---------|---------|---------|---------|
| a (Q=0, after Reset) | **(a)** | — | b | — |
| b (Q=1, after Set) | **(b)** | a | — | — |

Wait — this is simplified. A more complete primitive table for an SR latch:

| Row | SR=00 | SR=01 | SR=10 | SR=11 |
|-----|-------|-------|-------|-------|
| 1   | **(1)** | 2 | — | — |
| 2   | — | **(2)** | 3 | — |
| 3   | — | — | **(3)** | 4 |
| 4   | 1 | — | — | **(4)** |

### 9.3 State Reduction for Asynchronous Circuits

Two states are **compatible** if:
1. They have the **same output** for every input where both are specified
2. Their next states are **compatible** (or identical) for every input

Merge compatible states to reduce the flow table.

### 9.4 Critical Race-Free State Assignment

In asynchronous circuits, **races** occur when multiple state variables must change simultaneously during a transition. A race is:

**Non-critical race:** All possible orders of state variable changes lead to the **same final state**.

**Critical race:** Different orders lead to **different final states** → MUST BE AVOIDED!

**State assignment rules to avoid critical races:**
1. Adjacent binary codes for states with **direct transitions** between them
2. If adjacency is impossible, use **intermediate states** (transient states)
3. Use **one-hot encoding** (guarantees no critical races but uses more variables)

---

## 10. Hazards and Races

### 10.1 Static Hazards

A **static hazard** is a momentary glitch in the output when it should remain constant.

**Static-1 Hazard:** Output should stay at 1, but briefly dips to 0.
**Static-0 Hazard:** Output should stay at 0, but briefly spikes to 1.

**Detection (using K-maps):**
- Group all 1s in the K-map
- If two adjacent 1s are covered by **different groups but no single group covering both**, there's a static-1 hazard
- **Fix:** Add a **redundant group** (consensus term) that covers the boundary

**Example:**

```
f = AB + A̅C

K-map with potential hazard when A changes (B=1, C=1):
  - AB covers one region
  - A̅C covers another
  - When A changes, both terms momentarily = 0 → hazard!

Fix: f = AB + A̅C + BC   (added consensus term BC)
```

### 10.2 Dynamic Hazards

A **dynamic hazard** occurs when the output changes **multiple times** during a single transition (e.g., 0→1→0→1 instead of clean 0→1).

- Occurs in **multi-level circuits** (more than 2 levels of logic)
- Fix: Reduce to **two-level logic** (which eliminates dynamic hazards)

### 10.3 Essential Hazards

**Essential hazards** are inherent to the FSM specification itself (not the implementation). They occur when a signal travels through **different path delays**.

- Cannot be fixed by adding redundant terms
- Fixed by ensuring **proper delay balance** in the circuit
- Each essential hazard involves **three consecutive transitions** on the same input leading to different states

### 10.4 Summary of Hazards

| Hazard Type | Description | Fix |
|-------------|-----------|-----|
| Static-1 | Glitch to 0 when output should stay 1 | Add consensus term in K-map |
| Static-0 | Glitch to 1 when output should stay 0 | Add consensus term (POS) |
| Dynamic | Multiple transitions instead of one | Use two-level logic |
| Essential | Wrong state due to unequal delays | Balance signal path delays |

---

# PART C: INTRODUCTION TO CMOS LOGIC

---

## 11. MOS Transistor Basics

### 11.1 What is a MOS Transistor?

A **Metal-Oxide-Semiconductor Field-Effect Transistor (MOSFET)** is the fundamental building block of modern digital circuits. It acts as a **voltage-controlled switch**.

### 11.2 Types of MOSFETs

| Type | Symbol Convention | Turns ON when | Conducts between |
|------|------------------|---------------|-----------------|
| **NMOS** | Arrow into gate | V_GS > V_th (Gate = HIGH) | Drain ↔ Source |
| **PMOS** | Arrow out of gate (or bubble) | V_GS < V_tp (Gate = LOW) | Source ↔ Drain |

### 11.3 MOSFET as a Switch

| Transistor | Gate = 0 (LOW) | Gate = 1 (HIGH) |
|-----------|----------------|-----------------|
| **NMOS** | OFF (open switch) | ON (closed switch) |
| **PMOS** | ON (closed switch) | OFF (open switch) |

> **Key Insight:** NMOS and PMOS are **complementary** — when one is ON, the other is OFF.

### 11.4 NMOS Characteristics

- Good at passing **logic 0** (strong 0, weak 1)
- Connected to **GND (V_SS)** in pull-down networks
- Turns ON when gate voltage is HIGH

### 11.5 PMOS Characteristics

- Good at passing **logic 1** (strong 1, weak 0)
- Connected to **V_DD** in pull-up networks
- Turns ON when gate voltage is LOW

---

## 12. CMOS Logic Gates

### 12.1 CMOS Structure

**CMOS (Complementary MOS)** uses **both PMOS and NMOS** transistors in a complementary arrangement:

```
         V_DD
          │
    ┌─────┴─────┐
    │ Pull-Up    │  ← PMOS network
    │ Network    │
    └─────┬─────┘
          ├────── Output
    ┌─────┴─────┐
    │ Pull-Down  │  ← NMOS network
    │ Network    │
    └─────┬─────┘
          │
         GND
```

**Rules:**
1. **PMOS transistors** form the **pull-up network** (PUN) — connects output to V_DD
2. **NMOS transistors** form the **pull-down network** (PDN) — connects output to GND
3. PUN and PDN are **complementary** — exactly one conducts for every input combination
4. **No static power consumption** — no direct path from V_DD to GND in steady state

### 12.2 CMOS Inverter (NOT Gate)

![CMOS Logic Gates — Inverter, NAND, NOR, and AND gate implementations using PMOS and NMOS transistors](cmos_logic_gates.png)

The simplest CMOS circuit — **one PMOS + one NMOS**:

```
     V_DD
      │
    ┌─┤ PMOS
    │ └─┐
In ─┤   ├── Out
    │ ┌─┘
    └─┤ NMOS
      │
     GND
```

| Input | PMOS | NMOS | Output |
|-------|------|------|--------|
| 0 | ON | OFF | 1 (connected to V_DD) |
| 1 | OFF | ON | 0 (connected to GND) |

**Transistor count:** 2 transistors

### 12.3 CMOS NAND Gate (2-input)

**PDN:** NMOS in **SERIES** (both must be ON to pull down → both inputs HIGH)
**PUN:** PMOS in **PARALLEL** (either ON pulls up → either input LOW)

| A | B | PMOS₁ | PMOS₂ | NMOS₁ | NMOS₂ | Output |
|---|---|-------|-------|-------|-------|--------|
| 0 | 0 | ON | ON | OFF | OFF | 1 |
| 0 | 1 | ON | OFF | OFF | ON | 1 |
| 1 | 0 | OFF | ON | ON | OFF | 1 |
| 1 | 1 | OFF | OFF | ON | ON | 0 |

**Result:** Y = (A·B)̄ = NAND

**Transistor count:** 4 transistors (2 PMOS + 2 NMOS)

### 12.4 CMOS NOR Gate (2-input)

**PDN:** NMOS in **PARALLEL** (either ON pulls down → either input HIGH)
**PUN:** PMOS in **SERIES** (both must be ON to pull up → both inputs LOW)

| A | B | Output |
|---|---|--------|
| 0 | 0 | 1 |
| 0 | 1 | 0 |
| 1 | 0 | 0 |
| 1 | 1 | 0 |

**Result:** Y = (A+B)̄ = NOR

**Transistor count:** 4 transistors (2 PMOS + 2 NMOS)

### 12.5 The Duality Rule for CMOS

| Pull-Down (NMOS) | Pull-Up (PMOS) |
|-----------------|----------------|
| Series connection | Parallel connection |
| Parallel connection | Series connection |

> **Critical Rule:** The PMOS network is the **topological dual** of the NMOS network. If NMOS are in series, PMOS are in parallel, and vice versa.

### 12.6 CMOS AND / OR Gates

CMOS naturally implements **inverted functions** (NAND, NOR). To get non-inverted outputs:

**AND gate = NAND + Inverter** → 6 transistors
**OR gate = NOR + Inverter** → 6 transistors

This is why NAND and NOR are the **natural/preferred gates** in CMOS technology.

### 12.7 Transistor Count Summary

| Gate | NMOS | PMOS | Total |
|------|------|------|-------|
| Inverter (NOT) | 1 | 1 | **2** |
| 2-input NAND | 2 | 2 | **4** |
| 2-input NOR | 2 | 2 | **4** |
| 2-input AND | 3 | 3 | **6** |
| 2-input OR | 3 | 3 | **6** |
| 3-input NAND | 3 | 3 | **6** |
| 3-input NOR | 3 | 3 | **6** |
| n-input NAND | n | n | **2n** |
| n-input NOR | n | n | **2n** |

---

## 13. Complex CMOS Logic

### 13.1 Implementing Complex Functions

Any Boolean function can be implemented as a **single CMOS gate** (in complemented form) using the following rules:

1. **Write the complement** of the function (or implement as NAND/NOR combination)
2. **Build the PDN** (NMOS network) using:
   - AND → NMOS in **series**
   - OR → NMOS in **parallel**
3. **Build the PUN** (PMOS network) as the **dual** of PDN:
   - Series NMOS → Parallel PMOS
   - Parallel NMOS → Series PMOS

### 13.2 Example: f = (A·B + C)̄

**PDN (NMOS):**
- A·B → NMOS_A and NMOS_B in **series**
- +C → NMOS_C in **parallel** with the series pair

```
NMOS PDN:          PMOS PUN (dual):
                   
    ┌── C ──┐          ┌── C̄(PMOS) ──┐
    │       │          │              │
    ├── A ──┤      A(PMOS) ── B(PMOS)
    │       │          │
    └── B ──┘          └──────────────┘
```

**PDN:** C parallel with (A series B)
**PUN:** C̄ series with (Ā parallel B̄) → PMOS_C in series with (PMOS_A parallel PMOS_B)

**Transistor count:** 3 NMOS + 3 PMOS = 6 transistors

### 13.3 Example: f = ((A + B) · (C + D))̄

**PDN:**
- A+B → NMOS_A parallel NMOS_B
- C+D → NMOS_C parallel NMOS_D
- Full PDN: (A‖B) series with (C‖D)

**PUN (dual):**
- (A series B) parallel with (C series D)

**Transistor count:** 4 NMOS + 4 PMOS = 8 transistors

### 13.4 CMOS Transmission Gate

A **transmission gate (TG)** passes a signal in either direction by using NMOS and PMOS in **parallel**:

```
        ┌── NMOS ──┐
In ─────┤          ├──── Out
        └── PMOS ──┘
             │
           Control (C) and C̄
```

- When C = 1: Both transistors ON → signal passes through
- When C = 0: Both transistors OFF → high impedance (disconnected)

**Applications:**
- Multiplexers
- XOR gates (efficient implementation)
- Latch designs

---

## 14. CMOS Characteristics and Properties

### 14.1 Key Advantages of CMOS

| Property | Advantage |
|----------|----------|
| **Zero static power** | No direct V_DD-to-GND path in steady state |
| **Full logic swing** | Output goes fully to V_DD (HIGH) or GND (LOW) |
| **High noise margin** | Clear distinction between 0 and 1 |
| **High input impedance** | Gate draws negligible DC current |
| **Scalability** | Works well at nanometer scales |
| **High density** | Billions of transistors on a chip |

### 14.2 Power Dissipation

**Static Power:**

```
P_static ≈ 0  (ideally — no DC path from V_DD to GND)
```

In reality, small **leakage currents** exist (becoming significant at nanometer scales).

**Dynamic Power (dominant):**

```
P_dynamic = α · C_L · V_DD² · f
```

Where:
- **α** = activity factor (fraction of clock cycles with output transitions)
- **C_L** = load capacitance
- **V_DD** = supply voltage
- **f** = clock frequency

**Short-Circuit Power:**
Brief current flow during transitions when both PMOS and NMOS are momentarily ON.

### 14.3 Propagation Delay

```
t_p = (t_pLH + t_pHL) / 2
```

- **t_pLH:** Delay for output transitioning from LOW to HIGH (PMOS charging C_L)
- **t_pHL:** Delay for output transitioning from HIGH to LOW (NMOS discharging C_L)

**Factors affecting delay:**
- Transistor size (width/length ratio)
- Load capacitance
- Supply voltage
- Number of transistors in series (more series = more resistance = slower)

### 14.4 Noise Margins

```
NM_H = V_OH - V_IH    (High-level noise margin)
NM_L = V_IL - V_OL    (Low-level noise margin)
```

| Parameter | Meaning | Ideal CMOS Value |
|-----------|---------|-----------------|
| V_OH | Output HIGH voltage | V_DD |
| V_OL | Output LOW voltage | 0 V (GND) |
| V_IH | Minimum input recognized as HIGH | V_DD/2 |
| V_IL | Maximum input recognized as LOW | V_DD/2 |

CMOS has **excellent noise margins** because outputs swing to the full supply rails.

### 14.5 Fan-Out

**Fan-out** in CMOS is theoretically **unlimited** for DC (because MOSFET gates draw no current). However, practically limited by:
- **Capacitive loading:** More gates = more capacitance = slower transitions
- **Noise coupling:** Long wires to many gates increase susceptibility

### 14.6 CMOS Logic Families

| Family | Description | Speed | Power |
|--------|-----------|-------|-------|
| **Static CMOS** | Standard complementary design | Moderate | Lowest static |
| **Dynamic CMOS** | Uses precharge/evaluate phases | Faster | Higher |
| **Domino Logic** | Cascadable dynamic CMOS | Fast | Moderate |
| **Pseudo-NMOS** | PMOS always-ON pull-up | Fast | Has static power |
| **Pass-transistor** | Uses TGs for logic | Area-efficient | Moderate |

---

## Quick Reference: Key Formulas & Concepts

### Design Flow Summary

| Step | Task | Tool/Method |
|------|------|-------------|
| 1 | Specification | Word problem analysis |
| 2 | State Diagram | Mealy or Moore model |
| 3 | State Table | Tabulate transitions |
| 4 | State Minimization | Implication table or partitioning |
| 5 | State Assignment | Binary, Gray, one-hot |
| 6 | Transition Table | Binary-coded state table |
| 7 | Excitation Equations | K-maps with flip-flop excitation table |
| 8 | Output Equations | K-maps |
| 9 | Circuit | Gates + flip-flops |

### Mealy vs Moore Quick Check

| Question | If Answer is... | Choose... |
|----------|-----------------|-----------|
| Fewer states needed? | Yes | Mealy |
| Glitch-free outputs? | Yes | Moore |
| Faster response to inputs? | Yes | Mealy |
| Output independent of input? | Yes | Moore |

### CMOS Design Rules

| To implement... | NMOS network | PMOS network |
|----------------|-------------|-------------|
| AND (series) | Series | Parallel |
| OR (parallel) | Parallel | Series |
| Function f | Build PDN for f̄ | Dual of PDN |

### Transistor Count Formula

```
For an n-input CMOS gate: Total transistors = 2n
For AND/OR (with inverter): Total = 2n + 2
```

### Power Equation

```
P_total = P_dynamic + P_static + P_short-circuit
P_dynamic = α · C_L · V_DD² · f    (dominant term)
```

---

## Exam Tips

1. **Design procedure is the most important topic** — memorize all 9 steps and practice worked examples
2. **State assignment:** Try multiple assignments on K-maps; the one with largest groups wins
3. **One-hot encoding:** Great for FPGAs, simple logic but more flip-flops
4. **Mealy vs Moore:** Know the differences cold — exams love comparison questions
5. **Serial adder:** It's just a Full Adder + carry FF — the state diagram has only 2 states
6. **Implication table:** Systematic — follow the algorithm step by step; don't skip the iterative check
7. **Asynchronous circuits:** Always identify **stable states** (Y = y) and circle them
8. **Critical races:** In async circuits, ensure state assignment avoids multiple state variables changing simultaneously to different targets
9. **Hazards:** For static-1 hazard, add the **consensus term**; for dynamic hazards, use 2-level logic
10. **CMOS duality:** If you know the NMOS network, the PMOS is its topological dual — series↔parallel
11. **CMOS power:** P_dynamic = α·C_L·V²_DD·f — reducing V_DD has the biggest impact (quadratic)
12. **CMOS naturally inverts:** NAND and NOR are the primitive gates; AND and OR need extra inverters

---

*End of Unit 3 Notes — Synchronous Sequential Circuits, Asynchronous Circuits & CMOS Logic*
