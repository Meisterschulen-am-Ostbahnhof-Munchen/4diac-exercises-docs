# Uebung_007a1_S1: Blinker runs while the switch is on (IX + E_RF_TRIG)

This article describes the 4diac IDE sub-application Uebung_007a1_S1 (Blinker runs while the switch is on (IX + E_RF_TRIG)).

----

![Uebung_007a1_S1_network](./Uebung_007a1_S1_network.svg)

## Objective of the Exercise

A blinker with `E_CYCLE` runs while the switch on `I1` is on. Switching off stops it and switches the output off.

-----

## Description and Components

The exercise consists of the sub-application Uebung_007a1_S1.SUB, which uses the following function block structure:

### Instantiated Function Blocks (FBs)

- **DigitalOutput_Q1**: Instance of type logiBUS::io::DQ::logiBUS_QX.
  - Parameter QI = TRUE
  - Parameter Output = Output_Q1
- **E_CYCLE**: Instance of type iec61499::events::E_CYCLE.
  - Parameter DT = T#1s
- **E_T_FF_SR**: Instance of type iec61499::events::E_T_FF_SR.
- **Schalter_I1**: Instance of type logiBUS::io::DI::logiBUS_IX.
  - Parameter QI = TRUE
  - Parameter Input = Input_I1
- **Schalter_TRIG**: Instance of type iec61499::events::E_RF_TRIG.

### Connections

**Event connections**

- `E_CYCLE.EO` → `E_T_FF_SR.CLK`
- `E_T_FF_SR.EO` → `DigitalOutput_Q1.REQ`
- `Schalter_I1.IND` → `Schalter_TRIG.EI`
- `Schalter_TRIG.ER` → `E_CYCLE.START`
- `Schalter_TRIG.EF` → `E_CYCLE.STOP`
- `Schalter_TRIG.EF` → `E_T_FF_SR.R`

**Data connections**

- `E_T_FF_SR.Q` → `DigitalOutput_Q1.OUT`
- `Schalter_I1.IN` → `Schalter_TRIG.QI`

-----

## Sequence and expected behavior

- Input `I1`: `logiBUS_IX` with `E_RF_TRIG`.
- The rising edge starts `E_CYCLE` (`START`). The falling edge stops it (`STOP`) and resets the `E_T_FF_SR` (`R`).
- `E_CYCLE` clocks `CLK` of the `E_T_FF_SR`, `Q` feeds `DigitalOutput_Q1`.

Note: The exercise is built, but not yet tested in the IDE or on hardware. The description comes from the sub-application and its comment, the behavior is to be read as expected.

-----

## Learning objectives

- The `E_T_FF_SR` instead of `E_T_FF` makes sure the output is off after switching off, even if the blinker was just on.

## See also

- [Uebung_007a1](Uebung_007a1.md): model with a button

-----

## Summary

Exercise Uebung_007a1_S1 demonstrates the modular IEC 61499 architecture in 4diac IDE.
