# Uebung_006a_S6_AX: SR and T flip-flop with three switches (IE PRESS_DOWN + PRESS_UP, both edges)

This article describes the 4diac IDE sub-application Uebung_006a_S6_AX (SR and T flip-flop with three switches (IE PRESS_DOWN + PRESS_UP, both edges)).

----

![Uebung_006a_S6_AX_network](./Uebung_006a_S6_AX_network.svg)

## Objective of the Exercise

The inputs `I1` (`S`), `I2` (`R`) and `I3` (`CLK`) of an `E_T_FF_SR` work with an edge instead of the click. Inputs each: two `logiBUS_IE` with `BUTTON_PRESS_DOWN` and `BUTTON_PRESS_UP` (both edges).

-----

## Description and Components

The exercise consists of the sub-application Uebung_006a_S6_AX.SUB, which uses the following function block structure:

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
- **DigitalInput_R_DOWN_I2**: Instance of type logiBUS::io::DI::logiBUS_IE.
  - Parameter QI = TRUE
  - Parameter Input = Input_I2
  - Parameter InputEvent = BUTTON_PRESS_DOWN
- **DigitalInput_R_UP_I2**: Instance of type logiBUS::io::DI::logiBUS_IE.
  - Parameter QI = TRUE
  - Parameter Input = Input_I2
  - Parameter InputEvent = BUTTON_PRESS_UP
- **DigitalInput_CLK_DOWN_I3**: Instance of type logiBUS::io::DI::logiBUS_IE.
  - Parameter QI = TRUE
  - Parameter Input = Input_I3
  - Parameter InputEvent = BUTTON_PRESS_DOWN
- **DigitalInput_CLK_UP_I3**: Instance of type logiBUS::io::DI::logiBUS_IE.
  - Parameter QI = TRUE
  - Parameter Input = Input_I3
  - Parameter InputEvent = BUTTON_PRESS_UP
- **AX_T_FF_SR**: Instance of type adapter::events::unidirectional::AX_T_FF_SR.

### Connections

**Event connections**

- `DigitalInput_S_DOWN_I1.IND` → `AX_T_FF_SR.S`
- `DigitalInput_S_UP_I1.IND` → `AX_T_FF_SR.S`
- `DigitalInput_R_DOWN_I2.IND` → `AX_T_FF_SR.R`
- `DigitalInput_R_UP_I2.IND` → `AX_T_FF_SR.R`
- `DigitalInput_CLK_DOWN_I3.IND` → `AX_T_FF_SR.CLK`
- `DigitalInput_CLK_UP_I3.IND` → `AX_T_FF_SR.CLK`

**Adapter connections**

- `AX_T_FF_SR.Q` → `DigitalOutput_Q1.OUT`

-----

## Sequence and expected behavior

- `I1`, `I2` and `I3`: each two `logiBUS_IE` with `BUTTON_PRESS_DOWN` and `BUTTON_PRESS_UP` (both edges).
- `I1` sets `S` with its rising and falling edge, `I2` sets `R`, `I3` clocks `CLK`.
- The output `Q` feeds `DigitalOutput_Q1`.
- AX version: the blocks are connected through adapters (`logiBUS_IXA`, `logiBUS_QXA`, `AX_…`). `logiBUS_IE` has no AX version and stays.

Note: The exercise is built, but not yet tested in the IDE or on hardware. The description comes from the sub-application and its comment, the behavior is to be read as expected.

-----

## Learning objectives

- A `CLK` switch with both edges (S1/S6) toggles on every flip, as in the two-way circuit.
- In between `S` and `R` can set the output firmly. After that the position of the `CLK` switch no longer matches the output.

## See also

- [Uebung_006a_AX](Uebung_006a_AX.md): model with a click

-----

## Summary

Exercise Uebung_006a_S6_AX demonstrates the modular IEC 61499 architecture in 4diac IDE.
