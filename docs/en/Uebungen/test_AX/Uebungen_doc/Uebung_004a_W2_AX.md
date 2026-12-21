# Uebung_004a_W2_AX: Two-way circuit with two switches (IE PRESS_DOWN + PRESS_UP)

This article describes the 4diac IDE sub-application Uebung_004a_W2_AX (Two-way circuit with two switches (IE PRESS_DOWN + PRESS_UP)).

----

![Uebung_004a_W2_AX_network](./Uebung_004a_W2_AX_network.svg)

## Objective of the Exercise

A lamp is switched from two places. Each switch triggers a change on every edge, no matter where the other one is.

-----

## Description and Components

The exercise consists of the sub-application Uebung_004a_W2_AX.SUB, which uses the following function block structure:

### Instantiated Function Blocks (FBs)

- **DigitalOutput_Q1**: Instance of type logiBUS::io::DQ::logiBUS_QXA.
  - Parameter QI = TRUE
  - Parameter Output = Output_Q1
- **Schalter1_DOWN**: Instance of type logiBUS::io::DI::logiBUS_IE.
  - Parameter QI = TRUE
  - Parameter Input = Input_I1
  - Parameter InputEvent = BUTTON_PRESS_DOWN
- **Schalter1_UP**: Instance of type logiBUS::io::DI::logiBUS_IE.
  - Parameter QI = TRUE
  - Parameter Input = Input_I1
  - Parameter InputEvent = BUTTON_PRESS_UP
- **Schalter2_DOWN**: Instance of type logiBUS::io::DI::logiBUS_IE.
  - Parameter QI = TRUE
  - Parameter Input = Input_I2
  - Parameter InputEvent = BUTTON_PRESS_DOWN
- **Schalter2_UP**: Instance of type logiBUS::io::DI::logiBUS_IE.
  - Parameter QI = TRUE
  - Parameter Input = Input_I2
  - Parameter InputEvent = BUTTON_PRESS_UP
- **AX_T_FF**: Instance of type adapter::events::unidirectional::AX_T_FF.

### Connections

**Event connections**

- `Schalter1_DOWN.IND` → `AX_T_FF.CLK`
- `Schalter1_UP.IND` → `AX_T_FF.CLK`
- `Schalter2_DOWN.IND` → `AX_T_FF.CLK`
- `Schalter2_UP.IND` → `AX_T_FF.CLK`

**Adapter connections**

- `AX_T_FF.Q` → `DigitalOutput_Q1.OUT`

-----

## Sequence and expected behavior

- Inputs `I1` and `I2`: each two `logiBUS_IE` with `BUTTON_PRESS_DOWN` and `BUTTON_PRESS_UP` (both edges).
- All edges of both switches go to `CLK` of the same `E_T_FF`, several event connections on `CLK` without `E_MERGE`.
- The output `Q` feeds `DigitalOutput_Q1`.
- AX version: the blocks are connected through adapters (`logiBUS_IXA`, `logiBUS_QXA`, `AX_…`). `logiBUS_IE` has no AX version and stays.

Note: The exercise is built, but not yet tested in the IDE or on hardware. The description comes from the sub-application and its comment, the behavior is to be read as expected.

-----

## Learning objectives

- Electrically a two-way circuit needs two changeover switches and two travelers. In the controller two simple switches and a T flip-flop are enough.
- The state is in the program, not in the switch position. So the switch position does not show whether the lamp is on.
- Several connections to one event input are allowed, as in `Uebung_004a3`.

## See also

- [Uebung_004a_AX](Uebung_004a_AX.md): model with one button
- [Uebung_004a3_AX](Uebung_004a3_AX.md): several connections to one event input

-----

## Summary

Exercise Uebung_004a_W2_AX demonstrates the modular IEC 61499 architecture in 4diac IDE.
