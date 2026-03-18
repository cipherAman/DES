# Digital Logic Design (DES) - Detailed Definitions of All Topics

This document provides a comprehensive glossary and detailed definitions of all major topics covered in the Digital Logic Design (DES) syllabus (Units 1, 2, and 3).

---

## Unit 1: Number Systems, Boolean Algebra & Combinational Circuits

### 1. Digital vs. Analog Systems
*   **Analog System:** A system that processes or operates on continuous signals (e.g., voltage or current) that can take any value within a range.
*   **Digital System:** A system that processes discrete values, typically binary (0s and 1s), to represent information. It is more immune to noise and easier to design using logic gates.

### 2. Number Systems
*   **Binary System (Base 2):** Uses only two digits, 0 and 1. It is the fundamental language of computers.
*   **Octal System (Base 8):** Uses digits 0-7. Used as a shorthand for binary (each octal digit represents 3 binary bits).
*   **Hexadecimal System (Base 16):** Uses digits 0-9 and letters A-F. Widely used in computing to represent memory addresses and color codes (each hex digit represents 4 binary bits).
*   **Radix (Base):** The number of unique digits used in a positional numeral system.

### 3. Complements
*   **r's Complement:** Defined as $r^n - N$, where `r` is the base, `n` is the number of digits, and `N` is the number. For binary, this is the 2's complement, obtained by taking the 1's complement and adding 1 to the LSB. It is primarily used for signed number representation and subtraction.
*   **(r-1)'s Complement:** Defined as $(r^n - 1) - N$. In binary, this is the 1's complement, obtained by flipping all 0s to 1s and 1s to 0s. 

### 4. Binary Codes
*   **BCD (Binary Coded Decimal):** A class of binary encodings where each decimal digit (0-9) is represented by a fixed number of bits, usually four. (e.g., 9 is 1001).
*   **Excess-3 Code:** An unweighted, self-complementing code derived by adding 3 (0011) to the BCD equivalent of a decimal digit.
*   **Gray Code:** An unweighted code where two successive values differ in only one bit (unit distance code). Useful in K-maps, error correction, and rotary encoders to prevent spurious output during state transitions.
*   **ASCII Code:** American Standard Code for Information Interchange. A 7-bit character encoding standard for electronic communication.

### 5. Boolean Algebra & Logic Gates
*   **Boolean Algebra:** A branch of algebraic logic where variables hold truth values (true/false or 1/0), used to analyze and simplify digital circuits.
*   **Logic Gate:** A physical electronic device or idealized model implementing a Boolean function, performing a logical operation on one or more binary inputs to produce a single binary output.
*   **Universal Gates (NAND & NOR):** Gates that can be used to implement any Boolean function or any other logic gate without needing any other type of gate.
*   **De Morgan's Theorems:** Two fundamental theorems in Boolean algebra:
    1.  The complement of a product is the sum of the complements: $(A \cdot B)' = A' + B'$
    2.  The complement of a sum is the product of the complements: $(A + B)' = A' \cdot B'$

### 6. Canonical Forms
*   **Minterm:** A product term in which all variables appear exactly once, either complemented or uncomplemented (results in logic 1). Used in Sum of Products (SOP).
*   **Maxterm:** A sum term in which all variables appear exactly once, either complemented or uncomplemented (results in logic 0). Used in Product of Sums (POS).
*   **SOP (Sum of Products):** A boolean expression formed by ORing together multiple AND terms (minterms).
*   **POS (Product of Sums):** A boolean expression formed by ANDing together multiple OR terms (maxterms).

### 7. Boolean Function Simplification
*   **Karnaugh Map (K-Map):** a graphical method used to minimize Boolean expressions. It utilizes Gray code ordering to group adjacent cells (representing minterms/maxterms) differing by just one variable.
*   **Quine-McCluskey Method (Tabulation Method):** A systematic, tabular algorithm for minimizing Boolean functions, particularly useful when the number of variables exceeds 4, as it can be easily programmed into a computer.

### 8. Combinational Circuits
*   **Combinational Circuit:** A digital logic circuit whose present output depends *only* on the present input continuously. They have no memory elements.
*   **Half Adder:** A combinational circuit that adds two single-bit binary numbers, producing a Sum and a Carry.
*   **Full Adder:** A combinational circuit that adds three single-bit binary numbers (two bits plus a carry-in), producing a Sum and a Carry-out.
*   **Half/Full Subtractor:** Combinational circuits designed to subtract binary numbers, producing a Difference and a Borrow.
*   **Multiplexer (MUX):** A digital switch (Data Selector) that selects one of many analog or digital input signals and forwards the selected input into a single line based on select lines.
*   **Demultiplexer (DEMUX):** A circuit that takes a single input signal and routes it to one of several separate output lines, based on select lines.
*   **Decoder:** A circuit that converts binary information from $n$ input lines to a maximum of $2^n$ unique output lines. If the $n$-bit decoded information has unused combinations, the decoder may have fewer than $2^n$ outputs.
*   **Encoder:** A digital circuit that performs the inverse operation of a decoder, generating a unique binary code from active input lines.
*   **Priority Encoder:** An encoder that includes a priority function. If multiple inputs are active, the output is the binary code corresponding to the input with the highest priority.
*   **Magnitude Comparator:** A logic circuit that compares two binary numbers $A$ and $B$, determining if $A > B$, $A < B$, or $A = B$.

---

## Unit 2: Sequential Circuits, Latches, Flip-Flops & Registers/Counters

### 9. Sequential Circuits
*   **Sequential Circuit:** A logical circuit whose output depends not only on the present value of its input signals but also on the sequence of past inputs (i.e., it has memory). It consists of a combinational circuit combined with memory elements (like flip-flops) in a feedback loop.

### 10. Memory Elements: Latches & Flip-Flops
*   **Latch:** An asynchronous, level-sensitive memory element whose outputs can change continuously as long as the clock/enable signal is active (high or low).
*   **Flip-Flop:** A synchronous, edge-triggered memory element that samples inputs and changes outputs only at a specific edge (rising or falling) of a clock cycle.
*   **SR (Set-Reset) Latch/Flip-Flop:** Has two inputs: S (Set to 1) and R (Reset to 0). It has an invalid/forbidden state when both S and R are 1.
*   **D (Data or Delay) Flip-Flop:** Has one input (D). The output $Q$ simply tracks the input $D$ at the clock edge. It eliminates the forbidden state of the SR flip-flop.
*   **JK Flip-Flop:** A refinement of the SR flip-flop where the forbidden state (J=1, K=1) is utilized to toggle (invert) the current state.
*   **T (Toggle) Flip-Flop:** A single-input version of the JK flip-flop (where J and K are tied together). If T=1, the state toggles; if T=0, it holds the current state. Useful in constructing counters.
*   **Characteristic Equation:** An algebraic expression that specifies the next state $Q(t+1)$ of a flip-flop in terms of its current state $Q(t)$ and its inputs.
*   **Excitation Table:** A table that lists the required inputs for a given state transition (from current state to next state). Essential for designing sequential circuits.
*   **Master-Slave Flip-Flop:** A combination of two latches (a master and a slave) driven by inverse clocks to prevent the "transparency" problem and ensure edge-triggering.

### 11. Timing Parameters
*   **Setup Time ($t_s$):** The minimum time the input data must be stable *before* the active clock edge.
*   **Hold Time ($t_h$):** The minimum time the input data must remain stable *after* the active clock edge.
*   **Propagation Delay:** The time required for the input signal to effect a change in the output.

### 12. Registers
*   **Register:** A group of flip-flops used to store multiple bits of binary data. An $n$-bit register has $n$ flip-flops and can store $n$ bits.
*   **Shift Register:** A register capable of shifting its stored binary data serially left or right by one position with each clock pulse.
*   **SISO / SIPO / PISO / PIPO:** Classification of registers based on Serial (S) or Parallel (P) Input (I) and Output (O). 
*   **Universal Shift Register:** A versatile register capable of shifting data in both directions (left and right) and supporting parallel loading of data.

### 13. Counters
*   **Counter:** A sequential circuit that goes through a prescribed sequence of states upon the application of input pulses (clock). Overwhelmingly used for counting events, dividing frequencies, and timing.
*   **Asynchronous (Ripple) Counter:** The clock is applied only to the first flip-flop; the output of one flip-flop serves as the clock for the next. It suffers from cumulative propagation delay.
*   **Synchronous Counter:** All flip-flops in the counter share the same clock signal and trigger simultaneously. They are faster but require more complex combinational logic to determine next states.
*   **Modulo-N Counter:** A counter that loops back to 0 after reaching $N-1$. It implies the counter has $N$ distinct states. A standard 3-bit binary counter is Modulo-8.
*   **Ring Counter:** A circular shift register with only one flip-flop set to '1' and the rest to '0'. The '1' circulates around the register. It has $N$ states for $N$ flip-flops.
*   **Johnson Counter (Twisted Ring Counter):** A shift register where the inverted output of the last flip-flop is fed back to the input of the first. It provides $2N$ states for $N$ flip-flops.
*   **Linear Feedback Shift Register (LFSR):** A shift register whose input bit is a linear function (usually XOR) of its previous state. Used for pseudo-random number generation and cyclic redundancy checks.

---

## Unit 3: Synchronous & Asynchronous Sequential Circuits, CMOS Logic

### 14. Synchronous Sequential Circuit Design
*   **State Diagram:** A graphical representation of a sequential circuit using circles (states) and directed arrows (transitions) labeled with input/output conditions.
*   **State Table:** A tabular representation of the state diagram showing Present State, Next State, and Outputs for various inputs.
*   **State Minimization:** The process of reducing the number of states in a sequential machine without altering its input/output behavior, usually by finding and merging equivalent states. This leads to fewer flip-flops.
*   **State Assignment:** The process of assigning binary codes to the abstract states (like $S_0, S_1$). Optimized state assignment (e.g., using One-Hot encoding or Gray codes) simplifies the combinational logic.
*   **One-Hot Encoding:** A state assignment technique where only one bit is '1' (or 'hot') for any given state, and all others are '0'. Number of bits equals number of states.

### 15. Finite State Machine (FSM) Models
*   **Moore Machine:** A finite state machine whose outputs are determined strictly by the present state *only*. Outputs are synchronous with state transitions.
*   **Mealy Machine:** A finite state machine whose outputs are determined by the present state *and* the current inputs. Outputs can change immediately if inputs change, making it generally faster and using fewer states than a Moore machine.

### 16. Sequence Detectors & Serial Adders
*   **Sequence Detector:** A sequential circuit designed to output '1' upon detecting a specific pre-defined pattern (sequence) of bits in a serial input stream (e.g., detecting "1011").
*   **Serial Adder:** A sequential circuit that adds two numbers bit-by-bit (serially) using a single Full Adder and a D flip-flop to store the carry for the next clock cycle. It is slower but hardware-efficient compared to parallel adders.

### 17. Asynchronous Sequential Circuits
*   **Asynchronous Sequential Circuit:** A circuit that does not use a global clock. State transitions are triggered directly by changes in input signals. They are faster but much harder to design due to timing issues.
*   **Fundamental Mode Assumption:** The assumption made in asynchronous design that only one input variable changes at a time, and the next input change occurs only after the circuit has reached a stable state.
*   **Flow Table (Transition Table):** The asynchronous equivalent of a state table, tracking stable states (where next state equals present state) and unstable states.

### 18. Races and Hazards
*   **Race Condition:** Occurs in asynchronous circuits when two or more state variables must change simultaneously in response to an input change. Due to unequal delays, one variable might change faster, leading the circuit to an unintended state.
    *   **Non-Critical Race:** The final stable state reached is the correct one, regardless of the order of variable changes.
    *   **Critical Race:** The final state depends on which variable changes first, leading to a faulty state.
*   **Hazard:** A temporary, unwanted glitch or spike in the output of a combinational circuit caused by unequal propagation delays along different logical paths.
    *   **Static-1 Hazard:** The output momentarily dips to 0 when it should remain steady at 1.
    *   **Static-0 Hazard:** The output momentarily jumps to 1 when it should remain steady at 0.
    *   **Dynamic Hazard:** The output bounces multiple times (e.g., 0 $\rightarrow$ 1 $\rightarrow$ 0 $\rightarrow$ 1) during what should be a single transition.
    *   **Essential Hazard:** A timing problem inherent in the flow table of an asynchronous circuit, independent of gate delays.

### 19. CMOS Logic Definitions
*   **MOSFET (Metal-Oxide-Semiconductor Field-Effect Transistor):** A type of transistor used as an electronic switch. The fundamental building block of modern digital ICs.
*   **NMOS:** An N-channel MOSFET that conducts (turns ON) when a logic HIGH ('1') is applied to its gate. Good at passing a strong '0'.
*   **PMOS:** A P-channel MOSFET that conducts (turns ON) when a logic LOW ('0') is applied to its gate. Good at passing a strong '1'.
*   **CMOS (Complementary Metal-Oxide-Semiconductor):** A logic family that uses both NMOS and PMOS transistors in complementary push-pull pairs. 
*   **Transmission Gate:** An electronic switch composed of one PMOS and one NMOS transistor in parallel, capable of passing both a strong '0' and a strong '1' perfectly bidirectionally.
*   **Power Dissipation:** The electrical energy consumed by the circuit and converted into heat. CMOS has incredibly low static power dissipation since there is no direct path from Vdd to ground in steady state.
*   **Propagation Delay:** The time required for a signal change at the input to propagate through the gate and cause a corresponding change at the output.
*   **Noise Margin:** The maximum amount of random voltage noise that can be superimposed on an input signal without causing the gate output to change its intended logic state.
*   **Fan-Out:** The maximum number of standard gate inputs that the output of a given logic gate can reliably drive without compromising logic levels.

---

## Important Theoretical Questions & Key Differences

### 1. Key Differences

| Feature | Combinational Circuits | Sequential Circuits |
| :--- | :--- | :--- |
| **Output Dependence** | Output depends only on present inputs. | Output depends on present inputs and past states. |
| **Memory** | No memory elements required. | Memory elements (latches/flip-flops) are required. |
| **Clock/Timing** | Unclocked. Changes happen continuously. | Usually clocked (synchronous). |
| **Complexity & Speed** | Simpler to design and generally faster. | Harder to design and operation is limited by clock speed. |
| **Examples** | Adders, Multiplexers, Encoders, Decoders. | Registers, Counters, FSMs. |

| Feature | Latches | Flip-Flops |
| :--- | :--- | :--- |
| **Triggering** | Level-triggered (active during high/low level). | Edge-triggered (active only on rising/falling edge). |
| **Sensitivity** | Output changes continuously as long as the enable is active. | Output changes only once per clock cycle (at the edge). |
| **Component Nature** | Asynchronous in nature by themselves. | Fundamental building blocks for synchronous circuits. |
| **Design Use** | Fast, require fewer gates, but suffer from transparency. | Used in registers, counters, to prevent race conditions. |

| Feature | Synchronous Counters | Asynchronous (Ripple) Counters |
| :--- | :--- | :--- |
| **Clock Signal** | All flip-flops share the same clock signal. | Clock is applied only to the first LSB flip-flop. |
| **Delay** | Low propagation delay (delay of one FF + combinational logic). | High cumulative delay (sum of all flip-flop delays). |
| **Speed/Frequency** | Higher maximum operating frequency. | Lower maximum operating frequency. |
| **Design Complexity** | More complex; requires logic gates for next states. | Simplest design; no extra logic gates required. |

| Feature | Mealy Machine | Moore Machine |
| :--- | :--- | :--- |
| **Output Dependence** | Outputs depend on present state AND present inputs. | Outputs depend strictly on the present state. |
| **State Count** | Generally requires fewer states. | Generally requires more states. |
| **Output Timing** | Outputs can change asynchronously with inputs (glitches possible). | Outputs are synchronous with the clock. |
| **Hardware** | Might require more combinational logic for outputs. | Safer for pipelined architectures. |

| Feature | Multiplexer (MUX) | Demultiplexer (DEMUX) |
| :--- | :--- | :--- |
| **Function** | Data Selector (Many-to-One). | Data Distributor (One-to-Many). |
| **Inputs/Outputs** | $2^n$ inputs, 1 output, $n$ select lines. | 1 input, $2^n$ outputs, $n$ select lines. |
| **Operation** | Selects one input and routes it to the output. | Routes the single input to one of the output lines. |

---

### 2. Frequently Asked Theoretical Questions

**Q1: Explain the transparency problem in Latches. How does a Master-Slave Flip-Flop solve it?**
*Answer:* In a level-triggered latch, when the clock/enable is high, the output $Q$ faithfully follows the input $D$. If the input changes multiple times while the clock is high, the output will also change continuously. This is the "transparency problem," and it can cause unpredictable feedback loops in sequential circuits. A Master-Slave Flip-Flop solves this by cascading two latches. The master latch catches the input on one clock level (e.g., high), while the slave latch is disabled. When the clock transitions to the other level (low), the master is locked, and the slave transfers the master's captured state to the output. This guarantees the output changes only once per clock edge.

**Q2: What are Setup time, Hold time, and Propagation delay? What is metastability?**
*Answer:* 
*   **Setup Time ($t_s$):** The minimum time data must be stable *before* the clock edge.
*   **Hold Time ($t_h$):** The minimum time data must remain stable *after* the clock edge.
*   **Metastability:** If setup or hold times are violated, the flip-flop may enter an unstable intermediate voltage state (neither 0 nor 1) called metastability. The time it takes to resolve to a stable state is unpredictable and can cause system failure.

**Q3: Explain the difference between Critical and Non-Critical Races in Asynchronous Circuits.**
*Answer:* A race condition happens when two or more state variables change simultaneously. Since varying gate delays prevent perfectly simultaneous changes, one variable changes first. 
*   **Non-Critical Race:** Regardless of the order in which variables change, the circuit eventually reaches the intended correct stable state.
*   **Critical Race:** The final stable state reached depends on which variable changes first, resulting in the circuit settling into an incorrect, unintended state. This is a fatal flaw in asynchronous design.

**Q4: What is a Static Hazard? How can it be eliminated?**
*Answer:* A static hazard is a transient glitch in a combinational output. For example, a Static-1 Hazard occurs when an output should remain at '1' during an input transition but momentarily drops to '0'. It is caused by unequal propagation delays in different logic paths. Static hazards can be eliminated by adding redundant bridging terms (consensus terms) in the Karnaugh Map to cover transitions between adjacent prime implicant loops.

**Q5: Why is CMOS logic predominantly used in modern digital ICs?**
*Answer:* CMOS is preferred due to:
1.  **Near-Zero Static Power Dissipation:** Current only flows during switching transitions because NMOS and PMOS are never both ON simultaneously in steady state.
2.  **High Noise Margin:** It is highly resilient against electrical noise.
3.  **High Packing Density:** Transistors can be scaled down effectively, allowing billions of gates on a single chip.
4.  **Full Voltage Swing:** Logic levels swing fully from GND (0V) to VDD.
