

# EXPERIMENT NO. 4

# VERIFICATION OF FLIP FLOPS

### Submitted By

**R.K. Vageesh Ragav**
B.E. Electronics and Communication Engineering (ECE)
Saveetha Engineering College, Chennai

### Course

**EC1801 – Digital Logic Circuits Design Laboratory**

---

## AIM

To verify and study the working of the following Flip-Flops:

* RS Flip-Flop
* D Flip-Flop
* JK Flip-Flop
* T Flip-Flop 

---

## APPARATUS REQUIRED

| S.No | Apparatus        | Specification             | Quantity |
| ---- | ---------------- | ------------------------- | -------- |
| 1    | IC Trainer Kit   | -                         | 1        |
| 2    | Logic Gate ICs   | IC 7408, IC 7402, IC 7400 | 1 each   |
| 3    | Connecting Wires | -                         | 1 Set    |



---

## THEORY

### RS Flip-Flop

RS Flip-Flop is a bistable circuit having Set (S) and Reset (R) inputs. It stores one bit of information. When S=1 and R=0, the output is set. When S=0 and R=1, the output is reset. 

### D Flip-Flop

D Flip-Flop has a single data input D. The output follows the input at the triggering edge of the clock. Hence it is called a data or delay flip-flop. 

### JK Flip-Flop

JK Flip-Flop removes the invalid state of the RS Flip-Flop. When J=K=1, the output toggles. 

### T Flip-Flop

T Flip-Flop changes its state whenever a clock pulse is applied and T=1. It is mainly used in counters. 

---

## TRUTH TABLES

### RS FLIP-FLOP

| R | S | Q(n+1)  |
| - | - | ------- |
| 0 | 0 | Q(n)    |
| 0 | 1 | 1       |
| 1 | 0 | 0       |
| 1 | 1 | Invalid |

Based on the laboratory truth table. 

---

### D FLIP-FLOP

| D | Q(n+1) |
| - | ------ |
| 0 | 0      |
| 1 | 1      |



---

### JK FLIP-FLOP

| J | K | Q(n+1) |
| - | - | ------ |
| 0 | 0 | Q(n)   |
| 0 | 1 | 0      |
| 1 | 0 | 1      |
| 1 | 1 | Q̅(n)  |



---

### T FLIP-FLOP

| T | Q(n+1) |
| - | ------ |
| 0 | Q(n)   |
| 1 | Q̅(n)  |



---

## CIRCUIT DIAGRAMS

### RS Flip-Flop

*(Insert Circuit Diagram)*

### D Flip-Flop

*(Insert Circuit Diagram)*

### JK Flip-Flop

*(Insert Circuit Diagram)*

### T Flip-Flop

*(Insert Circuit Diagram)*

---

## PROCEDURE

1. Make the connections as per the circuit diagram.
2. Apply clock input to the clocked flip-flops.
3. Vary the inputs according to the truth table.
4. Observe the outputs using LEDs on the trainer kit.
5. Verify the truth tables for all flip-flops. 

---

## OBSERVATION

The outputs obtained for various input combinations were observed and compared with the theoretical truth tables.

---

## RESULT

Thus, the RS, D, JK and T Flip-Flops were constructed using logic ICs and their truth tables were successfully verified. 

---

## AUTHOR DETAILS

**Name:** R.K. Vageesh Ragav
**Department:** Electronics and Communication Engineering (ECE)
**College:** Saveetha Engineering College
**Course Code:** EC1801 – Digital Logic Circuits Design Laboratory
**Experiment No.:** 5

---





This experiment should contain **circuit diagrams, truth tables, procedure, observation, and result**, not VHDL code, because it is a hardware verification experiment. 
