# Uebung_080_S1_AX: Counter counts when the switch is switched on (IX + E_R_TRIG)

This article describes the 4diac IDE sub-application Uebung_080_S1_AX (Counter counts when the switch is switched on (IX + E_R_TRIG)).

----

![Uebung_080_S1_AX_network](./Uebung_080_S1_AX_network.svg)

## Objective of the Exercise

An `E_CTU` counts every time the switch on `I1` is switched on. A button on `I2` resets.

-----

## Description and Components

The exercise consists of the sub-application Uebung_080_S1_AX.SUB, which uses the following function block structure:

### Instantiated Function Blocks (FBs)

- **DigitalOutput_Q1**: Instance of type logiBUS::io::DQ::logiBUS_QXA.
  - Parameter QI = TRUE
  - Parameter Output = Output_Q1
- **AUI_CTU**: Instance of type adapter::events::unidirectional::AUI_CTU.
- **DigitalInput_CLK_I2**: Instance of type logiBUS::io::DI::logiBUS_IE.
  - Parameter QI = TRUE
  - Parameter Input = Input_I2
  - Parameter InputEvent = BUTTON_SINGLE_CLICK
- **AUI_TO_AUDI**: Instance of type adapter::conversion::unidirectional::AUI_TO_AUDI.
- **Q_NumericValue_AUDI**: Instance of type isobus::UT::Q::Q_NumericValue_AUDI.
  - Parameter u16ObjId = OutputNumber_N1
- **Schalter_I1**: Instance of type logiBUS::io::DI::logiBUS_IXA.
  - Parameter QI = TRUE
  - Parameter Input = Input_I1
- **Schalter_TRIG**: Instance of type adapter::events::unidirectional::AX_R_TRIG.

### Connections

**Event connections**

- `DigitalInput_CLK_I2.IND` → `AUI_CTU.R`
- `Schalter_TRIG.EO` → `AUI_CTU.CU`

**Adapter connections**

- `AUI_CTU.Q` → `DigitalOutput_Q1.OUT`
- `AUI_CTU.CV` → `AUI_TO_AUDI.AUI_IN`
- `AUI_TO_AUDI.AUDI_OUT` → `Q_NumericValue_AUDI.u32NewValue`
- `Schalter_I1.IN` → `Schalter_TRIG.QI`

-----

## Sequence and expected behavior

- Input `I1`: `logiBUS_IX` with `E_R_TRIG`, the rising edge goes to `CU`.
- A button on `I2` (`logiBUS_IE`, `BUTTON_SINGLE_CLICK`) resets `R`.
- `Q` feeds `DigitalOutput_Q1`, the count `CV` goes to `Q_NumericValue`.
- AX version: the blocks are connected through adapters (`logiBUS_IXA`, `logiBUS_QXA`, `AX_…`). `logiBUS_IE` has no AX version and stays.

Note: The exercise is built, but not yet tested in the IDE or on hardware. The description comes from the sub-application and its comment, the behavior is to be read as expected.

-----

## Learning objectives

- Only switching on is counted, not switching off.

## See also

- [Uebung_080_AX](Uebung_080_AX.md): model with a button

-----

## Summary

Exercise Uebung_080_S1_AX demonstrates the modular IEC 61499 architecture in 4diac IDE.
