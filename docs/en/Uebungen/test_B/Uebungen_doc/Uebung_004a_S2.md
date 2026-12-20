# Uebung_004a_S2: Toggle flip-flop with a switch (IX + E_R_TRIG, rising edge)

This article describes the 4diac IDE sub-application Uebung_004a_S2 (Toggle flip-flop with a switch (IX + E_R_TRIG, rising edge)).

----

![Uebung_004a_S2_network](./Uebung_004a_S2_network.svg)

## Objective of the Exercise

A toggle flip-flop is clocked by an edge at input `I1`, not by a click. Input: `logiBUS_IX` with `E_R_TRIG` (rising edge). Q1 changes when switching on.

-----

## Description and Components

The exercise consists of the sub-application Uebung_004a_S2.SUB, which uses the following function block structure:

### Instantiated Function Blocks (FBs)

- **DigitalOutput_Q1**: Instance of type logiBUS::io::DQ::logiBUS_QX.
  - Parameter QI = TRUE
  - Parameter Output = Output_Q1
- **DigitalInput_I1**: Instance of type logiBUS::io::DI::logiBUS_IX.
  - Parameter QI = TRUE
  - Parameter Input = Input_I1
- **E_R_TRIG**: Instance of type iec61499::events::E_R_TRIG.
- **E_T_FF**: Instance of type iec61499::events::E_T_FF.

### Connections

**Event connections**

- `DigitalInput_I1.IND` → `E_R_TRIG.EI`
- `E_R_TRIG.EO` → `E_T_FF.CLK`
- `E_T_FF.EO` → `DigitalOutput_Q1.REQ`

**Data connections**

- `DigitalInput_I1.IN` → `E_R_TRIG.QI`
- `E_T_FF.Q` → `DigitalOutput_Q1.OUT`

-----

## Sequence and expected behavior

- Input `I1`: `logiBUS_IX` with `E_R_TRIG` (rising edge).
- Every rising edge clocks `CLK` of the `E_T_FF`, Q1 changes when switching on.
- The output `Q` of the flip-flop feeds `DigitalOutput_Q1`.

Note: The exercise is built, but not yet tested in the IDE or on hardware. The description comes from the sub-application and its comment, the behavior is to be read as expected.

-----

## Learning objectives

- A switch gives two edges per switching cycle. With an edge instead of the click the same exercise works with a switch and with a button.
- The edge is formed in the program (`IX` and a trigger).

## See also

- [Uebung_004a](Uebung_004a.md): model with a click
- [Uebung_005](Uebung_005.md): corresponds to this exercise in `test_B` (`IX` + `E_R_TRIG` on `E_T_FF`)

-----

## Summary

Exercise Uebung_004a_S2 demonstrates the modular IEC 61499 architecture in 4diac IDE.
