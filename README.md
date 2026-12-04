## EXPERIMENT NO. 1 – VERIFICATION OF KIRCHHOFF'S LAWS

| **Name:** | DHARUN VIJAY RV | **Reg. No.:** | 26019647 |
|---|---|---|---|
| **Date:** | 04-12-2026| **Batch / Section:** | 19EE305|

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

<img width="1280" height="1023" alt="KVL" src="https://github.com/user-attachments/assets/30b825d4-a1c1-4f3e-84df-4bb95ca1103f" />


**Figure 1:** KVL verification circuit

### B. KCL circuit diagram

<img width="1280" height="1276" alt="KCL" src="https://github.com/user-attachments/assets/eb5a9434-11fb-4a33-bdc7-e32ba64f6e0f" />


**Figure 2:** KCL verification circuit

## SIMULATION USING PROTEUS

Build the KVL and KCL circuits in Proteus using the same resistor values and supply voltage as the hardware circuit. Place DC voltmeters and DC ammeters from the Virtual Instruments mode, run the simulation, and paste a screenshot showing the meter readings for each circuit.

### A. KVL simulation

<img width="934" height="621" alt="KVLP" src="https://github.com/user-attachments/assets/3e063f42-0b43-49e7-9392-e004212440af" />


**Figure 3:** Proteus simulation of KVL circuit

### B. KCL simulation

<img width="891" height="664" alt="Screenshot 2026-10-08 155529" src="https://github.com/user-attachments/assets/835abd76-ccce-4189-84c6-068541e8af0f" />


**Figure 4:** Proteus simulation of KCL circuit

## OBSERVATION AND TABULATION

### A. KVL – Voltage measurements

| S. No. | Supply voltage Vs (V) | VR1 (V) | VR2 (V) | VR3 (V) | VR1 + VR2 + VR3 (V) |
|:---:|:---:|:---:|:---:|:---:|:---:|
| Theoritical | 100 |16.68  |  27.8|55.6 |100.05 |
| Practical | 100|16.7 |27.8 |55.6 |100.01 |

### B. KCL – Current measurements

| S. No. | Supply voltage Vs (V) | Total current It (A) | Branch current I1 (A) | Branch current I2 (A) | Branch current I3 (A) | I1 + I2 + I3 (A) |
|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
| Theoritical 52.63 |3.89 | 1.48| 1.85| |0.56 | 0|
| Practical |52.6 |3.16 |1.58 |1.05 |0.53 | 0|

## CALCULATIONS

### A. KVL

According to KVL, **Vs = VR1 + VR2 + VR3**.

Substitute the observed values and verify that the algebraic sum of the voltage drops is approximately equal to the supply voltage.

<img width="960" height="1280" alt="KCLCAL1" src="https://github.com/user-attachments/assets/c7d378e1-9434-4df8-b44f-ce2e119bb6c7" />
<img width="960" height="1280" alt="KCLCAL2" src="https://github.com/user-attachments/assets/4ce7e460-973e-427e-8cba-5255d6399173" />



**Figure 5:** KVL calculation

### B. KCL

According to KCL, **It = I1 + I2 + I3**.

Substitute the observed values and verify that the total current entering the node is approximately equal to the sum of the branch currents.

<img width="960" height="1280" alt="KCLCAL1" src="https://github.com/user-attachments/assets/5bec8075-aeeb-46cf-9328-971425047465" />
<img width="960" height="1280" alt="KCLCAL2" src="https://github.com/user-attachments/assets/25d248bc-7a21-43f1-b276-f9bbb36fce5c" />



**Figure 6:** KCL calculation
TABULATION:
<img width="1280" height="581" alt="T1" src="https://github.com/user-attachments/assets/1ea84eca-6a25-483a-bff5-db37c1c0cd11" />
<img width="1280" height="375" alt="T2" src="https://github.com/user-attachments/assets/7e945c1b-e0c0-4331-b4b8-fdd8c10ab5ac" />



## RESULT

Thus, Kirchhoff's Voltage Law (KVL) and Kirchhoff's Current Law (KCL) were verified experimentally and through Proteus simulation for the given circuits.
