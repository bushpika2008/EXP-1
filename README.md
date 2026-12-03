## EXPERIMENT NO. 1 – VERIFICATION OF KIRCHHOFF'S LAWS

| **Name: BUSHPIKA C** |  | **Reg. No.: 212225230038** |  |
|---|---|---|---|
| **Date: 03.12.2026** | | **Batch / Section:** | |

---

## AIM

a. To verify Kirchhoff's Voltage Law (KVL) for the given circuit.

b. To verify Kirchhoff's Current Law (KCL) for the given circuit.

## APPARATUS REQUIRED

| S. No. | Component | Range / Rating | Quantity |
|:---:|:---:|:---:|:---:|
| 1 | Resistor | 1 kΩ | 3 |
| 2 | DC Voltmeter | 0–30 V | 3 |
| 3 | DC Ammeter | 0–0.2 A | 3 |
| 4 | Breadboard | — | 1 |
| 5 | Regulated Power Supply (RPS) | 0–30 V | 1 |
| 6 | Connecting wires | As required | As required |
| 7 | Simulation software | Proteus Design Suite | 1 |

## THEORY

**Kirchhoff's Voltage Law (KVL):** The algebraic sum of all voltage rises and voltage drops around any closed loop in an electrical circuit is zero.

**Kirchhoff's Current Law (KCL):** The algebraic sum of currents at any node is zero. In other words, the total current entering a node is equal to the total current leaving the node.

## PROCEDURE

### A. Verification of KVL

1. Connect the circuit as shown in the KVL circuit diagram.
2. Ensure that the RPS output is set to zero volts before switching it on.
3. Check that all meters are correctly connected and set to their zero positions.
4. Switch on the RPS and gradually set the required input voltage within the specified range.
5. Measure and record the voltage across each resistor using the voltmeters.
6. Repeat the measurements for different input-voltage values and tabulate the readings.

### B. Verification of KCL

7. Connect the circuit as shown in the KCL circuit diagram.
8. Ensure that the RPS output is set to zero volts before switching it on.
9. Check that all meters are correctly connected and set to their zero positions.
10. Switch on the RPS and gradually set the required input voltage within the specified range.
11. Measure and record the current in each branch using the ammeters.
12. Repeat the measurements for different input-voltage values and tabulate the readings.

## CIRCUIT DIAGRAMS

### A. KVL circuit diagram

<img width="1387" height="1600" alt="WhatsApp Image 2026-12-03 at 20 37 57" src="https://github.com/user-attachments/assets/f873ae8c-14bf-4756-beec-3866742ab4f6" />

**Figure 1:** KVL verification circuit

### B. KCL circuit diagram

<img width="1352" height="1600" alt="WhatsApp Image 2026-12-03 at 20 38 15" src="https://github.com/user-attachments/assets/aecdad33-ebf9-4545-baa0-02de7246250f" />

**Figure 2:** KCL verification circuit

## SIMULATION USING PROTEUS

Build the KVL and KCL circuits in Proteus using the same resistor values and supply voltage as the hardware circuit. Place DC voltmeters and DC ammeters from the Virtual Instruments mode, run the simulation, and paste a screenshot showing the meter readings for each circuit.

### A. KVL simulation

<img width="973" height="665" alt="image" src="https://github.com/user-attachments/assets/a68c9c1c-6f7e-498f-8eff-a65cfcd8b8ec" />


**Figure 3:** Proteus simulation of KVL circuit

### B. KCL simulation

<img width="875" height="568" alt="image" src="https://github.com/user-attachments/assets/b1050f9c-2100-4f2e-98f3-818088c876e7" />

**Figure 4:** Proteus simulation of KCL circuit

## OBSERVATION AND TABULATION

### A. KVL – Voltage measurements

| S. No. | Supply voltage Vs (V) | VR1 (V) | VR2 (V) | VR3 (V) | VR1 + VR2 + VR3 (V) |
|:---:|:---:|:---:|:---:|:---:|:---:|
| Theoritical | 100 | 16.68V | 27.8V | 55.6V|100.05 |
| Practical | 100|16.7V |27.8V |55.6V |100.1 |

### B. KCL – Current measurements

| S. No. | Branch current I1 (A) | Branch current I2 (A) | Branch current I3 (A) | V(A) |
|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
| Theoritical |-1.48A |1.85A |0.56A |52.63V | 
| Practical | 1.58A| 1.05A| 0.53A|52.6V | 

## CALCULATIONS

### A. KVL

According to KVL, **Vs = VR1 + VR2 + VR3**.

Substitute the observed values and verify that the algebraic sum of the voltage drops is approximately equal to the supply voltage.

<img width="1057" height="1600" alt="WhatsApp Image 2026-12-03 at 20 34 48" src="https://github.com/user-attachments/assets/4ad50cea-7f1a-4ae9-9c9e-f1f8634096cc" />

<img width="1587" height="1600" alt="WhatsApp Image 2026-12-03 at 20 34 57" src="https://github.com/user-attachments/assets/c0fb27f3-98b4-4c96-b33c-ed5127b32ceb" />

**Figure 5:** KVL calculation

### B. KCL

According to KCL, **It = I1 + I2 + I3**.

Substitute the observed values and verify that the total current entering the node is approximately equal to the sum of the branch currents.

<img width="1102" height="1280" alt="WhatsApp Image 2026-12-03 at 20 35 04" src="https://github.com/user-attachments/assets/8cf7fd8d-9c6a-4ad4-b3b0-61eb4611392c" />

<img width="1305" height="799" alt="WhatsApp Image 2026-12-03 at 20 35 15" src="https://github.com/user-attachments/assets/446fa065-7d34-47b2-80e8-e5ac639ff3b1" />


**Figure 6:** KCL calculation

## RESULT

Thus, Kirchhoff's Voltage Law (KVL) and Kirchhoff's Current Law (KCL) were verified experimentally and through Proteus simulation for the given circuits.
