# Uebung_006_S7_AX: SR flip-flop with a switch, falling edge resets (IX + E_RF_TRIG, with STOP)

This article describes the 4diac IDE sub-application Uebung_006_S7_AX (SR flip-flop with a switch, falling edge resets (IX + E_RF_TRIG, with STOP)).

----

![Uebung_006_S7_AX_network](./Uebung_006_S7_AX_network.svg)

## Objective of the Exercise

A switch on `I1`: the rising edge sets, the falling edge always resets. The output therefore follows the switch. In addition a `STOP` on `I2` resets.

-----

## Description and Components

The exercise consists of the sub-application Uebung_006_S7_AX.SUB, which uses the following function block structure:

### Instantiated Function Blocks (FBs)

- **DigitalOutput_Q1**: Instance of type logiBUS::io::DQ::logiBUS_QXA.
  - Parameter QI = TRUE
  - Parameter Output = Output_Q1
- **START**: Instance of type logiBUS::io::DI::logiBUS_IXA.
  - Parameter QI = TRUE
  - Parameter Input = Input_I1
- **START_TRIG**: Instance of type adapter::events::unidirectional::AX_RF_TRIG.
- **STOP**: Instance of type logiBUS::io::DI::logiBUS_IXA.
  - Parameter QI = TRUE
  - Parameter Input = Input_I2
- **STOP_TRIG**: Instance of type adapter::events::unidirectional::AX_R_TRIG.
- **AX_SR**: Instance of type adapter::events::unidirectional::AX_SR.

### Connections

**Event connections**

- `START_TRIG.ER` → `AX_SR.S`
- `START_TRIG.EF` → `AX_SR.R`
- `STOP_TRIG.EO` → `AX_SR.R`

**Adapter connections**

- `START.IN` → `START_TRIG.QI`
- `STOP.IN` → `STOP_TRIG.QI`
- `AX_SR.Q` → `DigitalOutput_Q1.OUT`

-----

## Sequence and expected behavior

- Input `I1`: `logiBUS_IX` with `E_RF_TRIG` (rising and falling edge).
- The rising edge sets `S` of the `E_SR`, the falling edge resets `R`. `STOP` on `I2` also resets `R` (rising edge).
- The output `Q` feeds `DigitalOutput_Q1`.
- AX version: the blocks are connected through adapters (`logiBUS_IXA`, `logiBUS_QXA`, `AX_…`). `logiBUS_IE` has no AX version and stays.

Note: The exercise is built, but not yet tested in the IDE or on hardware. The description comes from the sub-application and its comment, the behavior is to be read as expected.

-----

## Learning objectives

- Only “rising sets, falling resets” turns the SR flip-flop into an evaluation of a switch.
- For a plain switch the flip-flop is not needed (see `Uebung_001`). It pays off when a second command such as `STOP` is added. The comparison of S7/S8 with S9/S10 shows this.

## See also

- [Uebung_006_AX](Uebung_006_AX.md): model with a click
- [Uebung_001_AX](Uebung_001_AX.md): level directly on the output

-----

## Summary

Exercise Uebung_006_S7_AX demonstrates the modular IEC 61499 architecture in 4diac IDE.
