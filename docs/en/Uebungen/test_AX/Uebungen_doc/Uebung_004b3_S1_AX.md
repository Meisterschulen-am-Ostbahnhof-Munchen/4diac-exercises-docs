# Uebung_004b3_S1_AX: Two interlocked outputs with two switches (IX + E_RF_TRIG)

This article describes the 4diac IDE sub-application Uebung_004b3_S1_AX (Two interlocked outputs with two switches (IX + E_RF_TRIG)).

----

![Uebung_004b3_S1_AX_network](./Uebung_004b3_S1_AX_network.svg)

## Objective of the Exercise

Two switches control two mutually interlocked outputs. Switching on sets its own output and resets the other one, switching off resets its own.

-----

## Description and Components

The exercise consists of the sub-application Uebung_004b3_S1_AX.SUB, which uses the following function block structure:

### Instantiated Function Blocks (FBs)

- **DigitalOutput_Q1**: Instance of type logiBUS::io::DQ::logiBUS_QXA.
  - Parameter QI = TRUE
  - Parameter Output = Output_Q1
- **E_SR_I1**: Instance of type adapter::events::unidirectional::AX_SR.
- **DigitalOutput_Q2**: Instance of type logiBUS::io::DQ::logiBUS_QXA.
  - Parameter QI = TRUE
  - Parameter Output = Output_Q2
- **E_SR_I2**: Instance of type adapter::events::unidirectional::AX_SR.
- **Schalter1_I1**: Instance of type logiBUS::io::DI::logiBUS_IXA.
  - Parameter QI = TRUE
  - Parameter Input = Input_I1
- **Schalter1_TRIG**: Instance of type adapter::events::unidirectional::AX_RF_TRIG.
- **Schalter2_I2**: Instance of type logiBUS::io::DI::logiBUS_IXA.
  - Parameter QI = TRUE
  - Parameter Input = Input_I2
- **Schalter2_TRIG**: Instance of type adapter::events::unidirectional::AX_RF_TRIG.

### Connections

**Event connections**

- `Schalter1_TRIG.ER` → `E_SR_I1.S`
- `Schalter1_TRIG.ER` → `E_SR_I2.R`
- `Schalter1_TRIG.EF` → `E_SR_I1.R`
- `Schalter2_TRIG.ER` → `E_SR_I2.S`
- `Schalter2_TRIG.ER` → `E_SR_I1.R`
- `Schalter2_TRIG.EF` → `E_SR_I2.R`

**Adapter connections**

- `E_SR_I1.Q` → `DigitalOutput_Q1.OUT`
- `E_SR_I2.Q` → `DigitalOutput_Q2.OUT`
- `Schalter1_I1.IN` → `Schalter1_TRIG.QI`
- `Schalter2_I2.IN` → `Schalter2_TRIG.QI`

-----

## Sequence and expected behavior

- One `logiBUS_IX` (`I1`, `I2`) with `E_RF_TRIG` and one `E_SR` per switch.
- Switching on switch 1: `S` of `E_SR_I1` and `R` of `E_SR_I2`. Switching off: `R` of `E_SR_I1`. Switch 2 the other way round.
- If both switches are on, the one switched on last wins.
- AX version: the blocks are connected through adapters (`logiBUS_IXA`, `logiBUS_QXA`, `AX_…`). `logiBUS_IE` has no AX version and stays.

Note: The exercise is built, but not yet tested in the IDE or on hardware. The description comes from the sub-application and its comment, the behavior is to be read as expected.

-----

## Learning objectives

- The interlock is in the program. The question “both on, what then?” is answered here with “the one switched on last wins”.

## See also

- [Uebung_004b3_AX](Uebung_004b3_AX.md): model with buttons

-----

## Summary

Exercise Uebung_004b3_S1_AX demonstrates the modular IEC 61499 architecture in 4diac IDE.
