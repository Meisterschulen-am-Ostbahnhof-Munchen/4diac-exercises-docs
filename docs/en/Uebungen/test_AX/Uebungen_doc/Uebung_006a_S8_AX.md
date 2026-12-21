# Uebung_006a_S8_AX: SR and T flip-flop, switch on I1 sets and resets (IE PRESS_DOWN + PRESS_UP)

This article describes the 4diac IDE sub-application Uebung_006a_S8_AX (SR and T flip-flop, switch on I1 sets and resets (IE PRESS_DOWN + PRESS_UP)).

----

![Uebung_006a_S8_AX_network](./Uebung_006a_S8_AX_network.svg)

## Objective of the Exercise

On `I1` the rising edge sets, the falling edge always resets. `I2` (`R`) and `I3` (`CLK`) stay with the rising edge.

-----

## Description and Components

The exercise consists of the sub-application Uebung_006a_S8_AX.SUB, which uses the following function block structure:

### Instantiated Function Blocks (FBs)

- **DigitalOutput_Q1**: Instance of type logiBUS::io::DQ::logiBUS_QXA.
  - Parameter QI = TRUE
  - Parameter Output = Output_Q1
- **DigitalInput_S_DOWN_I1**: Instance of type logiBUS::io::DI::logiBUS_IE.
  - Parameter QI = TRUE
  - Parameter Input = Input_I1
  - Parameter InputEvent = BUTTON_PRESS_DOWN
- **DigitalInput_S_UP_I1**: Instance of type logiBUS::io::DI::logiBUS_IE.
  - Parameter QI = TRUE
  - Parameter Input = Input_I1
  - Parameter InputEvent = BUTTON_PRESS_UP
- **DigitalInput_R_I2**: Instance of type logiBUS::io::DI::logiBUS_IE.
  - Parameter QI = TRUE
  - Parameter Input = Input_I2
  - Parameter InputEvent = BUTTON_PRESS_DOWN
- **DigitalInput_CLK_I3**: Instance of type logiBUS::io::DI::logiBUS_IE.
  - Parameter QI = TRUE
  - Parameter Input = Input_I3
  - Parameter InputEvent = BUTTON_PRESS_DOWN
- **AX_T_FF_SR**: Instance of type adapter::events::unidirectional::AX_T_FF_SR.

### Connections

**Event connections**

- `DigitalInput_S_DOWN_I1.IND` → `AX_T_FF_SR.S`
- `DigitalInput_S_UP_I1.IND` → `AX_T_FF_SR.R`
- `DigitalInput_R_I2.IND` → `AX_T_FF_SR.R`
- `DigitalInput_CLK_I3.IND` → `AX_T_FF_SR.CLK`

**Adapter connections**

- `AX_T_FF_SR.Q` → `DigitalOutput_Q1.OUT`

-----

## Sequence and expected behavior

- `I1`: two `logiBUS_IE` with `BUTTON_PRESS_DOWN` and `BUTTON_PRESS_UP` (both edges).
- A rising edge on `I1` sets `S`, a falling edge resets `R` of the `E_T_FF_SR`. `I2` sets `R`, `I3` clocks `CLK`.
- The output `Q` feeds `DigitalOutput_Q1`.
- AX version: the blocks are connected through adapters (`logiBUS_IXA`, `logiBUS_QXA`, `AX_…`). `logiBUS_IE` has no AX version and stays.

Note: The exercise is built, but not yet tested in the IDE or on hardware. The description comes from the sub-application and its comment, the behavior is to be read as expected.

-----

## Learning objectives

- Question to think about: what wins if the switch on `I1` is on and the switch on `I3` is flipped?
- A version without `I2` and `I3` would be the same as `Uebung_006_S9` or `_S10`.

## See also

- [Uebung_006a_AX](Uebung_006a_AX.md): model with a click

-----

## Summary

Exercise Uebung_006a_S8_AX demonstrates the modular IEC 61499 architecture in 4diac IDE.
