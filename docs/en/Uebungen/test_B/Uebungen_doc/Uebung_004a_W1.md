# Uebung_004a_W1: Two-way circuit with two switches (IX + E_RF_TRIG)

This article describes the 4diac IDE sub-application Uebung_004a_W1 (Two-way circuit with two switches (IX + E_RF_TRIG)).

----

![Uebung_004a_W1_network](./Uebung_004a_W1_network.svg)

## Objective of the Exercise

A lamp is switched from two places. Each switch triggers a change on every edge, no matter where the other one is.

-----

## Description and Components

The exercise consists of the sub-application Uebung_004a_W1.SUB, which uses the following function block structure:

### Instantiated Function Blocks (FBs)

- **DigitalOutput_Q1**: Instance of type logiBUS::io::DQ::logiBUS_QX.
  - Parameter QI = TRUE
  - Parameter Output = Output_Q1
- **Schalter1_I1**: Instance of type logiBUS::io::DI::logiBUS_IX.
  - Parameter QI = TRUE
  - Parameter Input = Input_I1
- **Schalter1_TRIG**: Instance of type iec61499::events::E_RF_TRIG.
- **Schalter2_I2**: Instance of type logiBUS::io::DI::logiBUS_IX.
  - Parameter QI = TRUE
  - Parameter Input = Input_I2
- **Schalter2_TRIG**: Instance of type iec61499::events::E_RF_TRIG.
- **E_T_FF**: Instance of type iec61499::events::E_T_FF.

### Connections

**Event connections**

- `Schalter1_I1.IND` → `Schalter1_TRIG.EI`
- `Schalter1_TRIG.ER` → `E_T_FF.CLK`
- `Schalter1_TRIG.EF` → `E_T_FF.CLK`
- `Schalter2_I2.IND` → `Schalter2_TRIG.EI`
- `Schalter2_TRIG.ER` → `E_T_FF.CLK`
- `Schalter2_TRIG.EF` → `E_T_FF.CLK`
- `E_T_FF.EO` → `DigitalOutput_Q1.REQ`

**Data connections**

- `Schalter1_I1.IN` → `Schalter1_TRIG.QI`
- `Schalter2_I2.IN` → `Schalter2_TRIG.QI`
- `E_T_FF.Q` → `DigitalOutput_Q1.OUT`

-----

## Sequence and expected behavior

- Inputs `I1` and `I2`: each `logiBUS_IX` with `E_RF_TRIG` (rising and falling edge).
- All edges of both switches go to `CLK` of the same `E_T_FF`, several event connections on `CLK` without `E_MERGE`.
- The output `Q` feeds `DigitalOutput_Q1`.

Note: The exercise is built, but not yet tested in the IDE or on hardware. The description comes from the sub-application and its comment, the behavior is to be read as expected.

-----

## Learning objectives

- Electrically a two-way circuit needs two changeover switches and two travelers. In the controller two simple switches and a T flip-flop are enough.
- The state is in the program, not in the switch position. So the switch position does not show whether the lamp is on.
- Several connections to one event input are allowed, as in `Uebung_004a3`.

## See also

- [Uebung_004a](Uebung_004a.md): model with one button
- [Uebung_004a3](Uebung_004a3.md): several connections to one event input

-----

## Summary

Exercise Uebung_004a_W1 demonstrates the modular IEC 61499 architecture in 4diac IDE.
