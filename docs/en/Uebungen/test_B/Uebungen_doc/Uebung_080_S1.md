# Uebung_080_S1: Counter counts when the switch is switched on (IX + E_R_TRIG)

This article describes the 4diac IDE sub-application Uebung_080_S1 (Counter counts when the switch is switched on (IX + E_R_TRIG)).

----

![Uebung_080_S1_network](./Uebung_080_S1_network.svg)

## Objective of the Exercise

An `E_CTU` counts every time the switch on `I1` is switched on. A button on `I2` resets.

-----

## Description and Components

The exercise consists of the sub-application Uebung_080_S1.SUB, which uses the following function block structure:

### Instantiated Function Blocks (FBs)

- **DigitalOutput_Q1**: Instance of type logiBUS::io::DQ::logiBUS_QX.
  - Parameter QI = TRUE
  - Parameter Output = Output_Q1
- **E_CTU**: Instance of type iec61499::events::E_CTU.
  - Parameter PV = UINT#5
- **DigitalInput_CLK_I2**: Instance of type logiBUS::io::DI::logiBUS_IE.
  - Parameter QI = TRUE
  - Parameter Input = Input_I2
  - Parameter InputEvent = BUTTON_SINGLE_CLICK
- **Q_NumericValue**: Instance of type isobus::UT::Q::Q_NumericValue.
  - Parameter u16ObjId = OutputNumber_N1
- **E_MERGE_2**: Instance of type iec61499::events::E_MERGE_2.
- **Schalter_I1**: Instance of type logiBUS::io::DI::logiBUS_IX.
  - Parameter QI = TRUE
  - Parameter Input = Input_I1
- **Schalter_TRIG**: Instance of type iec61499::events::E_R_TRIG.

### Connections

**Event connections**

- `DigitalInput_CLK_I2.IND` → `E_CTU.R`
- `E_CTU.CUO` → `E_MERGE_2.EI1`
- `E_CTU.RO` → `E_MERGE_2.EI2`
- `E_MERGE_2.EO` → `DigitalOutput_Q1.REQ`
- `E_MERGE_2.EO` → `Q_NumericValue.REQ`
- `Schalter_I1.IND` → `Schalter_TRIG.EI`
- `Schalter_TRIG.EO` → `E_CTU.CU`

**Data connections**

- `E_CTU.Q` → `DigitalOutput_Q1.OUT`
- `E_CTU.CV` → `Q_NumericValue.u32NewValue`
- `Schalter_I1.IN` → `Schalter_TRIG.QI`

-----

## Sequence and expected behavior

- Input `I1`: `logiBUS_IX` with `E_R_TRIG`, the rising edge goes to `CU`.
- A button on `I2` (`logiBUS_IE`, `BUTTON_SINGLE_CLICK`) resets `R`.
- `Q` feeds `DigitalOutput_Q1`, the count `CV` goes to `Q_NumericValue`.

Note: The exercise is built, but not yet tested in the IDE or on hardware. The description comes from the sub-application and its comment, the behavior is to be read as expected.

-----

## Learning objectives

- Only switching on is counted, not switching off.

## See also

- [Uebung_080](Uebung_080.md): model with a button

-----

## Summary

Exercise Uebung_080_S1 demonstrates the modular IEC 61499 architecture in 4diac IDE.
