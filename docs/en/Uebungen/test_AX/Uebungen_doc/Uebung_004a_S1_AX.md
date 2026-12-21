# Uebung_004a_S1_AX: Toggle flip-flop with a switch (IX + E_RF_TRIG, both edges)

This article describes the 4diac IDE sub-application Uebung_004a_S1_AX (Toggle flip-flop with a switch (IX + E_RF_TRIG, both edges)).

----

![Uebung_004a_S1_AX_network](./Uebung_004a_S1_AX_network.svg)

## Objective of the Exercise

A toggle flip-flop is clocked by an edge at input `I1`, not by a click. Input: `logiBUS_IX` with `E_RF_TRIG` (rising and falling edge). Q1 changes when switching on and off.

-----

## Description and Components

The exercise consists of the sub-application Uebung_004a_S1_AX.SUB, which uses the following function block structure:

### Instantiated Function Blocks (FBs)

- **DigitalOutput_Q1**: Instance of type logiBUS::io::DQ::logiBUS_QXA.
  - Parameter QI = TRUE
  - Parameter Output = Output_Q1
- **DigitalInput_I1**: Instance of type logiBUS::io::DI::logiBUS_IXA.
  - Parameter QI = TRUE
  - Parameter Input = Input_I1
- **AX_RF_TRIG**: Instance of type adapter::events::unidirectional::AX_RF_TRIG.
- **AX_T_FF**: Instance of type adapter::events::unidirectional::AX_T_FF.

### Connections

**Event connections**

- `AX_RF_TRIG.ER` → `AX_T_FF.CLK`
- `AX_RF_TRIG.EF` → `AX_T_FF.CLK`

**Adapter connections**

- `DigitalInput_I1.IN` → `AX_RF_TRIG.QI`
- `AX_T_FF.Q` → `DigitalOutput_Q1.OUT`

-----

## Sequence and expected behavior

- Input `I1`: `logiBUS_IX` with `E_RF_TRIG` (rising and falling edge).
- Every edge (rising and falling) clocks `CLK` of the `E_T_FF`, Q1 changes when switching on and off.
- The output `Q` of the flip-flop feeds `DigitalOutput_Q1`.
- AX version: the blocks are connected through adapters (`logiBUS_IXA`, `logiBUS_QXA`, `AX_…`). `logiBUS_IE` has no AX version and stays.

Note: The exercise is built, but not yet tested in the IDE or on hardware. The description comes from the sub-application and its comment, the behavior is to be read as expected.

-----

## Learning objectives

- A switch gives two edges per switching cycle. With an edge instead of the click the same exercise works with a switch and with a button.
- Here the output toggles on every edge: with a switch it changes when switching on and off, with a button it is back to its old state after one press.
- The edge is formed in the program (`IX` and a trigger).

## See also

- [Uebung_004a_AX](Uebung_004a_AX.md): model with a click

-----

## Summary

Exercise Uebung_004a_S1_AX demonstrates the modular IEC 61499 architecture in 4diac IDE.
