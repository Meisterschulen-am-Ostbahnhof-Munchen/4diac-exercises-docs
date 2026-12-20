# Uebung_006_S8: SR flip-flop with a switch, falling edge resets (IE PRESS_DOWN + PRESS_UP, with STOP)

This article describes the 4diac IDE sub-application Uebung_006_S8 (SR flip-flop with a switch, falling edge resets (IE PRESS_DOWN + PRESS_UP, with STOP)).

----

![Uebung_006_S8_network](./Uebung_006_S8_network.svg)

## Objective of the Exercise

A switch on `I1`: the rising edge sets, the falling edge always resets. The output therefore follows the switch. In addition a `STOP` on `I2` resets.

-----

## Description and Components

The exercise consists of the sub-application Uebung_006_S8.SUB, which uses the following function block structure:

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
- **STOP**: Instance of type logiBUS::io::DI::logiBUS_IE.
  - Parameter QI = TRUE
  - Parameter Input = Input_I2
  - Parameter InputEvent = BUTTON_PRESS_DOWN
- **E_SR**: Instance of type iec61499::events::E_SR.

### Connections

**Event connections**

- `START_DOWN.IND` → `E_SR.S`
- `START_UP.IND` → `E_SR.R`
- `STOP.IND` → `E_SR.R`
- `E_SR.EO` → `DigitalOutput_Q1.REQ`

**Data connections**

- `E_SR.Q` → `DigitalOutput_Q1.OUT`

-----

## Sequence and expected behavior

- Input `I1`: two `logiBUS_IE` with `BUTTON_PRESS_DOWN` and `BUTTON_PRESS_UP` (both edges).
- The rising edge sets `S` of the `E_SR`, the falling edge resets `R`. `STOP` on `I2` also resets `R` (rising edge).
- The output `Q` feeds `DigitalOutput_Q1`.

Note: The exercise is built, but not yet tested in the IDE or on hardware. The description comes from the sub-application and its comment, the behavior is to be read as expected.

-----

## Learning objectives

- Only “rising sets, falling resets” turns the SR flip-flop into an evaluation of a switch.
- For a plain switch the flip-flop is not needed (see `Uebung_001`). It pays off when a second command such as `STOP` is added. The comparison of S7/S8 with S9/S10 shows this.

## See also

- [Uebung_006](Uebung_006.md): model with a click
- [Uebung_001](Uebung_001.md): level directly on the output

-----

## Summary

Exercise Uebung_006_S8 demonstrates the modular IEC 61499 architecture in 4diac IDE.
