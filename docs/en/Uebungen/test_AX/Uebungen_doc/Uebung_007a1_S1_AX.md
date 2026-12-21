# Uebung_007a1_S1_AX: Blinker runs while the switch is on (IX + E_RF_TRIG)

This article describes the 4diac IDE sub-application Uebung_007a1_S1_AX (Blinker runs while the switch is on (IX + E_RF_TRIG)).

----

![Uebung_007a1_S1_AX_network](./Uebung_007a1_S1_AX_network.svg)

## Objective of the Exercise

A blinker with `E_CYCLE` runs while the switch on `I1` is on. Switching off stops it and switches the output off.

-----

## Description and Components

The exercise consists of the sub-application Uebung_007a1_S1_AX.SUB, which uses the following function block structure:

### Instantiated Function Blocks (FBs)

- **DigitalOutput_Q1**: Instance of type logiBUS::io::DQ::logiBUS_QXA.
  - Parameter QI = TRUE
  - Parameter Output = Output_Q1
- **E_CYCLE**: Instance of type iec61499::events::E_CYCLE.
  - Parameter DT = T#1s
- **AX_T_FF_SR**: Instance of type adapter::events::unidirectional::AX_T_FF_SR.
- **Schalter_I1**: Instance of type logiBUS::io::DI::logiBUS_IXA.
  - Parameter QI = TRUE
  - Parameter Input = Input_I1
- **Schalter_TRIG**: Instance of type adapter::events::unidirectional::AX_RF_TRIG.

### Connections

**Event connections**

- `E_CYCLE.EO` → `AX_T_FF_SR.CLK`
- `Schalter_TRIG.ER` → `E_CYCLE.START`
- `Schalter_TRIG.EF` → `E_CYCLE.STOP`
- `Schalter_TRIG.EF` → `AX_T_FF_SR.R`

**Adapter connections**

- `AX_T_FF_SR.Q` → `DigitalOutput_Q1.OUT`
- `Schalter_I1.IN` → `Schalter_TRIG.QI`

-----

## Sequence and expected behavior

- Input `I1`: `logiBUS_IX` with `E_RF_TRIG`.
- The rising edge starts `E_CYCLE` (`START`). The falling edge stops it (`STOP`) and resets the `E_T_FF_SR` (`R`).
- `E_CYCLE` clocks `CLK` of the `E_T_FF_SR`, `Q` feeds `DigitalOutput_Q1`.
- AX version: the blocks are connected through adapters (`logiBUS_IXA`, `logiBUS_QXA`, `AX_…`). `logiBUS_IE` has no AX version and stays.

Note: The exercise is built, but not yet tested in the IDE or on hardware. The description comes from the sub-application and its comment, the behavior is to be read as expected.

-----

## Learning objectives

- The `E_T_FF_SR` instead of `E_T_FF` makes sure the output is off after switching off, even if the blinker was just on.

## See also

- [Uebung_007a1_AX](Uebung_007a1_AX.md): model with a button

-----

## Summary

Exercise Uebung_007a1_S1_AX demonstrates the modular IEC 61499 architecture in 4diac IDE.
