# Uebung_004a_S7_AX: On/off with a switch, basic form with level (IX)

This article describes the 4diac IDE sub-application Uebung_004a_S7_AX (On/off with a switch, basic form with level (IX)).

----

![Uebung_004a_S7_AX_network](./Uebung_004a_S7_AX_network.svg)

## Objective of the Exercise

The output follows the switch level. At start `INITO` → `REQ` reads the switch so that a switch that is already on is recognized.

-----

## Description and Components

The exercise consists of the sub-application Uebung_004a_S7_AX.SUB, which uses the following function block structure:

### Instantiated Function Blocks (FBs)

- **DigitalOutput_Q1**: Instance of type logiBUS::io::DQ::logiBUS_QXA.
  - Parameter QI = TRUE
  - Parameter Output = Output_Q1
- **Schalter_I1**: Instance of type logiBUS::io::DI::logiBUS_IXA.
  - Parameter QI = TRUE
  - Parameter Input = Input_I1

### Connections

**Event connections**

- `Schalter_I1.INITO` → `Schalter_I1.REQ`

**Adapter connections**

- `Schalter_I1.IN` → `DigitalOutput_Q1.OUT`

-----

## Sequence and expected behavior

- Input `I1`: `logiBUS_IX`, `IN` is the switch state.
- `IN` feeds `OUT` of `DigitalOutput_Q1` directly, `IND` and `CNF` trigger `REQ` of the output.
- After `INIT`, `INITO` → `REQ` means: the switch is read once at start. Without this connection no `IND` would come for a switch that is already on.
- AX version: the blocks are connected through adapters (`logiBUS_IXA`, `logiBUS_QXA`, `AX_…`). `logiBUS_IE` has no AX version and stays.

Note: The exercise is built, but not yet tested in the IDE or on hardware. The description comes from the sub-application and its comment, the behavior is to be read as expected.

-----

## Learning objectives

- The switch stores the state itself, no flip-flop is needed. The output follows the switch even after a restart.
- Comparison: the variant with events (`IE`) is in `Uebung_006_S10`, the universal version in `Uebung_006a5`.

## See also

- [Uebung_004a_AX](Uebung_004a_AX.md): model with a click
- [Uebung_001_AX](Uebung_001_AX.md): level directly on the output

-----

## Summary

Exercise Uebung_004a_S7_AX demonstrates the modular IEC 61499 architecture in 4diac IDE.
