# Uebung_006a_S4: SR and T flip-flop with three switches (IE PRESS_DOWN, rising edge)

This article describes the 4diac IDE sub-application Uebung_006a_S4 (SR and T flip-flop with three switches (IE PRESS_DOWN, rising edge)).

----

![Uebung_006a_S4_network](./Uebung_006a_S4_network.svg)

## Objective of the Exercise

The inputs `I1` (`S`), `I2` (`R`) and `I3` (`CLK`) of an `E_T_FF_SR` work with an edge instead of the click. Inputs each: `logiBUS_IE` with `BUTTON_PRESS_DOWN` (rising edge).

-----

## Description and Components

The exercise consists of the sub-application Uebung_006a_S4.SUB, which uses the following function block structure:

### Instantiated Function Blocks (FBs)

- **DigitalOutput_Q1**: Instance of type logiBUS::io::DQ::logiBUS_QX.
  - Parameter QI = TRUE
  - Parameter Output = Output_Q1
- **DigitalInput_S_I1**: Instance of type logiBUS::io::DI::logiBUS_IE.
  - Parameter QI = TRUE
  - Parameter Input = Input_I1
  - Parameter InputEvent = BUTTON_PRESS_DOWN
- **DigitalInput_R_I2**: Instance of type logiBUS::io::DI::logiBUS_IE.
  - Parameter QI = TRUE
  - Parameter Input = Input_I2
  - Parameter InputEvent = BUTTON_PRESS_DOWN
- **DigitalInput_CLK_I3**: Instance of type logiBUS::io::DI::logiBUS_IE.
  - Parameter QI = TRUE
  - Parameter Input = Input_I3
  - Parameter InputEvent = BUTTON_PRESS_DOWN
- **E_T_FF_SR**: Instance of type iec61499::events::E_T_FF_SR.

### Connections

**Event connections**

- `DigitalInput_S_I1.IND` → `E_T_FF_SR.S`
- `DigitalInput_R_I2.IND` → `E_T_FF_SR.R`
- `DigitalInput_CLK_I3.IND` → `E_T_FF_SR.CLK`
- `E_T_FF_SR.EO` → `DigitalOutput_Q1.REQ`

**Data connections**

- `E_T_FF_SR.Q` → `DigitalOutput_Q1.OUT`

-----

## Sequence and expected behavior

- `I1`, `I2` and `I3`: each `logiBUS_IE` with `BUTTON_PRESS_DOWN` (rising edge).
- `I1` sets `S` with its rising edge, `I2` sets `R`, `I3` clocks `CLK`.
- The output `Q` feeds `DigitalOutput_Q1`.

Note: The exercise is built, but not yet tested in the IDE or on hardware. The description comes from the sub-application and its comment, the behavior is to be read as expected.

-----

## Learning objectives

- A `CLK` switch with both edges (S1/S6) toggles on every flip, as in the two-way circuit.
- In between `S` and `R` can set the output firmly. After that the position of the `CLK` switch no longer matches the output.

## See also

- [Uebung_006a](Uebung_006a.md): model with a click

-----

## Summary

Exercise Uebung_006a_S4 demonstrates the modular IEC 61499 architecture in 4diac IDE.
