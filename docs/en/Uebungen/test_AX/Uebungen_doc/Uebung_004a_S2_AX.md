# Uebung_004a_S2_AX: Toggle flip-flop with a switch (IX + E_R_TRIG, rising edge)

This article describes the 4diac IDE sub-application Uebung_004a_S2_AX (Toggle flip-flop with a switch (IX + E_R_TRIG, rising edge)).

----

![Uebung_004a_S2_AX_network](./Uebung_004a_S2_AX_network.svg)

## Objective of the Exercise

A toggle flip-flop is clocked by an edge at input `I1`, not by a click. Input: `logiBUS_IX` with `E_R_TRIG` (rising edge). Q1 changes when switching on.

-----

## Description and Components

The exercise consists of the sub-application Uebung_004a_S2_AX.SUB, which uses the following function block structure:

### Instantiated Function Blocks (FBs)

- **DigitalOutput_Q1**: Instance of type logiBUS::io::DQ::logiBUS_QXA.
  - Parameter QI = TRUE
  - Parameter Output = Output_Q1
- **DigitalInput_I1**: Instance of type logiBUS::io::DI::logiBUS_IXA.
  - Parameter QI = TRUE
  - Parameter Input = Input_I1
- **AX_R_TRIG**: Instance of type adapter::events::unidirectional::AX_R_TRIG.
- **AX_T_FF**: Instance of type adapter::events::unidirectional::AX_T_FF.

### Connections

**Event connections**

- `AX_R_TRIG.EO` → `AX_T_FF.CLK`

**Adapter connections**

- `DigitalInput_I1.IN` → `AX_R_TRIG.QI`
- `AX_T_FF.Q` → `DigitalOutput_Q1.OUT`

-----

## Sequence and expected behavior

- Input `I1`: `logiBUS_IX` with `E_R_TRIG` (rising edge).
- Every rising edge clocks `CLK` of the `E_T_FF`, Q1 changes when switching on.
- The output `Q` of the flip-flop feeds `DigitalOutput_Q1`.
- AX version: the blocks are connected through adapters (`logiBUS_IXA`, `logiBUS_QXA`, `AX_…`). `logiBUS_IE` has no AX version and stays.

Note: The exercise is built, but not yet tested in the IDE or on hardware. The description comes from the sub-application and its comment, the behavior is to be read as expected.

-----

## Learning objectives

- A switch gives two edges per switching cycle. With an edge instead of the click the same exercise works with a switch and with a button.
- The edge is formed in the program (`IX` and a trigger).

## See also

- [Uebung_004a_AX](Uebung_004a_AX.md): model with a click
- [Uebung_005_AX](Uebung_005_AX.md): corresponds to this exercise in `test_B` (`IX` + `E_R_TRIG` on `E_T_FF`)

-----

## Summary

Exercise Uebung_004a_S2_AX demonstrates the modular IEC 61499 architecture in 4diac IDE.
