## EXPERIMENT NO. 1 – VERIFICATION OF KIRCHHOFF'S LAWS

| **Name:PRIYARITHANYA M** |  | **Reg. No.: 212225240108** |  |
|---|---|---|---|
| **Date: 2/12/26** | | **Batch / Section: B.Tech AIML** | |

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
<img width="1194" height="913" alt="Screenshot (298)" src="https://github.com/user-attachments/assets/e5d59494-7555-4cb0-a9f8-13f81eb01632" />

### B. KCL circuit diagram

<img width="1430" height="925" alt="Screenshot (299)" src="https://github.com/user-attachments/assets/60de1dcf-90c7-48c3-8936-fdc987d84467" />



## SIMULATION USING PROTEUS

Build the KVL and KCL circuits in Proteus using the same resistor values and supply voltage as the hardware circuit. Place DC voltmeters and DC ammeters from the Virtual Instruments mode, run the simulation, and paste a screenshot showing the meter readings for each circuit.

### A. KVL simulation

<img width="1200" height="1600" alt="image" src="https://github.com/user-attachments/assets/9c48e5f7-0a97-4560-8857-6815816b6002" />


**Figure 3:** Proteus simulation of KVL circuit

### B. KCL simulation
<img width="1200" height="1600" alt="image" src="https://github.com/user-attachments/assets/0fc2a59b-bcaf-4553-8be5-a9451e70ba61" />


<img width="1200" height="1600" alt="image" src="https://github.com/user-attachments/assets/83273eac-f0f4-419d-9871-70acb0fddf2e" />


**Figure 4:** Proteus simulation of KCL circuit

## OBSERVATION AND TABULATION


## CALCULATIONS

### A. KVL

According to KVL, **Vs = VR1 + VR2 + VR3**.

Substitute the observed values and verify that the algebraic sum of the voltage drops is approximately equal to the supply voltage.

<img width="1200" height="1600" alt="image" src="https://github.com/user-attachments/assets/41852e6d-43cd-4b19-be03-d4cdf1d78fb0" />


**Figure 5:** KVL calculation

### B. KCL

According to KCL, **It = I1 + I2 + I3**.

Substitute the observed values and verify that the total current entering the node is approximately equal to the sum of the branch currents.
<img width="1200" height="1600" alt="image" src="https://github.com/user-attachments/assets/d69d29c0-55c0-4ca1-b6a3-72881a9e3de6" />


**Figure 6:** KCL calculation

## RESULT

Thus, Kirchhoff's Voltage Law (KVL) and Kirchhoff's Current Law (KCL) were verified experimentally and through Proteus simulation for the given circuits.
