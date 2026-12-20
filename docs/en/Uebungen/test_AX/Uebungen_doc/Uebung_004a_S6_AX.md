# Uebung_004a_S6_AX: Toggle flip-flop with a switch (IE PRESS_DOWN + PRESS_UP, both edges)

This article describes the 4diac IDE sub-application Uebung_004a_S6_AX (Toggle flip-flop with a switch (IE PRESS_DOWN + PRESS_UP, both edges)).

----

![Uebung_004a_S6_AX_network](./Uebung_004a_S6_AX_network.svg)

## Objective of the Exercise

A toggle flip-flop is clocked by an edge at input `I1`, not by a click. Input: two `logiBUS_IE` with `BUTTON_PRESS_DOWN` and `BUTTON_PRESS_UP` (both edges). Q1 changes when switching on and off.

-----

## Description and Components

The exercise consists of the sub-application Uebung_004a_S6_AX.SUB, which uses the following function block structure:

### Instantiated Function Blocks (FBs)

- **DigitalOutput_Q1**: Instance of type logiBUS::io::DQ::logiBUS_QXA.
  - Parameter QI = TRUE
  - Parameter Output = Output_Q1
- **DigitalInput_DOWN_I1**: Instance of type logiBUS::io::DI::logiBUS_IE.
  - Parameter QI = TRUE
  - Parameter Input = Input_I1
  - Parameter InputEvent = BUTTON_PRESS_DOWN
- **DigitalInput_UP_I1**: Instance of type logiBUS::io::DI::logiBUS_IE.
  - Parameter QI = TRUE
  - Parameter Input = Input_I1
  - Parameter InputEvent = BUTTON_PRESS_UP
- **AX_T_FF**: Instance of type adapter::events::unidirectional::AX_T_FF.

### Connections

**Event connections**

- `DigitalInput_DOWN_I1.IND` → `AX_T_FF.CLK`
- `DigitalInput_UP_I1.IND` → `AX_T_FF.CLK`

**Adapter connections**

- `AX_T_FF.Q` → `DigitalOutput_Q1.OUT`

-----

## Sequence and expected behavior

- Input `I1`: two `logiBUS_IE` with `BUTTON_PRESS_DOWN` and `BUTTON_PRESS_UP` (both edges).
- Every edge (rising and falling) clocks `CLK` of the `E_T_FF`, Q1 changes when switching on and off.
- The output `Q` of the flip-flop feeds `DigitalOutput_Q1`.
- AX version: the blocks are connected through adapters (`logiBUS_IXA`, `logiBUS_QXA`, `AX_…`). `logiBUS_IE` has no AX version and stays.

Note: The exercise is built, but not yet tested in the IDE or on hardware. The description comes from the sub-application and its comment, the behavior is to be read as expected.

-----

## Learning objectives

- A switch gives two edges per switching cycle. With an edge instead of the click the same exercise works with a switch and with a button.
- Here the output toggles on every edge: with a switch it changes when switching on and off, with a button it is back to its old state after one press.
- The driver reports the edge (`IE`), no trigger is needed in the program.

## See also

- [Uebung_004a_AX](Uebung_004a_AX.md): model with a click

-----

## Summary

Exercise Uebung_004a_S6_AX demonstrates the modular IEC 61499 architecture in 4diac IDE.
