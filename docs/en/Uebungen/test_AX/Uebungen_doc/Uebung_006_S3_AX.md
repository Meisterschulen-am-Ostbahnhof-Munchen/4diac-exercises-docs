# Uebung_006_S3_AX: SR flip-flop with two switches (IX + E_F_TRIG, falling edge)

This article describes the 4diac IDE sub-application Uebung_006_S3_AX (SR flip-flop with two switches (IX + E_F_TRIG, falling edge)).

----

![Uebung_006_S3_AX_network](./Uebung_006_S3_AX_network.svg)

## Objective of the Exercise

START (`I1`) and STOP (`I2`) set and reset an SR flip-flop with an edge instead of the click. Inputs each: `logiBUS_IX` with `E_F_TRIG` (falling edge).

-----

## Description and Components

The exercise consists of the sub-application Uebung_006_S3_AX.SUB, which uses the following function block structure:

### Instantiated Function Blocks (FBs)

- **DigitalOutput_Q1**: Instance of type logiBUS::io::DQ::logiBUS_QXA.
  - Parameter QI = TRUE
  - Parameter Output = Output_Q1
- **START**: Instance of type logiBUS::io::DI::logiBUS_IXA.
  - Parameter QI = TRUE
  - Parameter Input = Input_I1
- **START_TRIG**: Instance of type adapter::events::unidirectional::AX_F_TRIG.
- **STOP**: Instance of type logiBUS::io::DI::logiBUS_IXA.
  - Parameter QI = TRUE
  - Parameter Input = Input_I2
- **STOP_TRIG**: Instance of type adapter::events::unidirectional::AX_F_TRIG.
- **AX_SR**: Instance of type adapter::events::unidirectional::AX_SR.

### Connections

**Event connections**

- `START_TRIG.EO` → `AX_SR.S`
- `STOP_TRIG.EO` → `AX_SR.R`

**Adapter connections**

- `START.IN` → `START_TRIG.QI`
- `STOP.IN` → `STOP_TRIG.QI`
- `AX_SR.Q` → `DigitalOutput_Q1.OUT`

-----

## Sequence and expected behavior

- `START` on `I1` and `STOP` on `I2`: each `logiBUS_IX` with `E_F_TRIG` (falling edge).
- The falling edge of `START` sets `S`, that of `STOP` sets `R` of the `E_SR`.
- The output `Q` feeds `DigitalOutput_Q1`.
- AX version: the blocks are connected through adapters (`logiBUS_IXA`, `logiBUS_QXA`, `AX_…`). `logiBUS_IE` has no AX version and stays.

Note: The exercise is built, but not yet tested in the IDE or on hardware. The description comes from the sub-application and its comment, the behavior is to be read as expected.

-----

## Learning objectives

- With switches, switching on (S2/S4), switching off (S3/S5) or both (S1/S6) already sets.
- With S1 and S6 switching off `START` also sets. If already set, that changes nothing.

## See also

- [Uebung_006_AX](Uebung_006_AX.md): model with a click

-----

## Summary

Exercise Uebung_006_S3_AX demonstrates the modular IEC 61499 architecture in 4diac IDE.
