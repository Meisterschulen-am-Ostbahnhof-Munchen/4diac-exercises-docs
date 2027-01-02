# Uebung_006_S6: SR flip-flop with two switches (IE PRESS_DOWN + PRESS_UP, both edges)

This article describes the 4diac IDE sub-application Uebung_006_S6 (SR flip-flop with two switches (IE PRESS_DOWN + PRESS_UP, both edges)).

----

![Uebung_006_S6_network](./Uebung_006_S6_network.svg)

## Objective of the Exercise

START (`I1`) and STOP (`I2`) set and reset an SR flip-flop with an edge instead of the click. Inputs each: two `logiBUS_IE` with `BUTTON_PRESS_DOWN` and `BUTTON_PRESS_UP` (both edges).

-----

## Description and Components

The exercise consists of the sub-application Uebung_006_S6.SUB, which uses the following function block structure:

### Instantiated Function Blocks (FBs)

- **DigitalOutput_Q1**: Instance of type logiBUS::io::DQ::logiBUS_QX.
  - Parameter QI = TRUE
  - Parameter Output = Output_Q1
- **START_DOWN**: Instance of type logiBUS::io::DI::logiBUS_IE.
  - Parameter QI = TRUE
  - Parameter Input = Input_I1
  - Parameter InputEvent = BUTTON_PRESS_DOWN
- **START_UP**: Instance of type logiBUS::io::DI::logiBUS_IE.
  - Parameter QI = TRUE
  - Parameter Input = Input_I1
  - Parameter InputEvent = BUTTON_PRESS_UP
- **STOP_DOWN**: Instance of type logiBUS::io::DI::logiBUS_IE.
  - Parameter QI = TRUE
  - Parameter Input = Input_I2
  - Parameter InputEvent = BUTTON_PRESS_DOWN
- **STOP_UP**: Instance of type logiBUS::io::DI::logiBUS_IE.
  - Parameter QI = TRUE
  - Parameter Input = Input_I2
  - Parameter InputEvent = BUTTON_PRESS_UP
- **E_SR**: Instance of type iec61499::events::E_SR.

### Connections

**Event connections**

- `START_DOWN.IND` → `E_SR.S`
- `START_UP.IND` → `E_SR.S`
- `STOP_DOWN.IND` → `E_SR.R`
- `STOP_UP.IND` → `E_SR.R`
- `E_SR.EO` → `DigitalOutput_Q1.REQ`

**Data connections**

- `E_SR.Q` → `DigitalOutput_Q1.OUT`

-----

## Sequence and expected behavior

- `START` on `I1` and `STOP` on `I2`: each two `logiBUS_IE` with `BUTTON_PRESS_DOWN` and `BUTTON_PRESS_UP` (both edges).
- The rising and falling edge of `START` sets `S`, that of `STOP` sets `R` of the `E_SR`.
- The output `Q` feeds `DigitalOutput_Q1`.

Note: The exercise is built, but not yet tested in the IDE or on hardware. The description comes from the sub-application and its comment, the behavior is to be read as expected.

-----

## Learning objectives

- With switches, switching on (S2/S4), switching off (S3/S5) or both (S1/S6) already sets.
- With S1 and S6 switching off `START` also sets. If already set, that changes nothing.

## See also

- [Uebung_006](Uebung_006.md): model with a click

-----

## Summary

Exercise Uebung_006_S6 demonstrates the modular IEC 61499 architecture in 4diac IDE.
