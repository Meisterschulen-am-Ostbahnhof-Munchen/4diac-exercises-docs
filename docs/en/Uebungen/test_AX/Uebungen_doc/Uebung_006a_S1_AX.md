# Uebung_006a_S1_AX: SR and T flip-flop with three switches (IX + E_RF_TRIG, both edges)

This article describes the 4diac IDE sub-application Uebung_006a_S1_AX (SR and T flip-flop with three switches (IX + E_RF_TRIG, both edges)).

----

![Uebung_006a_S1_AX_network](./Uebung_006a_S1_AX_network.svg)

## Objective of the Exercise

The inputs `I1` (`S`), `I2` (`R`) and `I3` (`CLK`) of an `E_T_FF_SR` work with an edge instead of the click. Inputs each: `logiBUS_IX` with `E_RF_TRIG` (rising and falling edge).

-----

## Description and Components

The exercise consists of the sub-application Uebung_006a_S1_AX.SUB, which uses the following function block structure:

### Instantiated Function Blocks (FBs)

- **DigitalOutput_Q1**: Instance of type logiBUS::io::DQ::logiBUS_QXA.
  - Parameter QI = TRUE
  - Parameter Output = Output_Q1
- **DigitalInput_S_I1**: Instance of type logiBUS::io::DI::logiBUS_IXA.
  - Parameter QI = TRUE
  - Parameter Input = Input_I1
- **TRIG_I1**: Instance of type adapter::events::unidirectional::AX_RF_TRIG.
- **DigitalInput_R_I2**: Instance of type logiBUS::io::DI::logiBUS_IXA.
  - Parameter QI = TRUE
  - Parameter Input = Input_I2
- **TRIG_I2**: Instance of type adapter::events::unidirectional::AX_RF_TRIG.
- **DigitalInput_CLK_I3**: Instance of type logiBUS::io::DI::logiBUS_IXA.
  - Parameter QI = TRUE
  - Parameter Input = Input_I3
- **TRIG_I3**: Instance of type adapter::events::unidirectional::AX_RF_TRIG.
- **AX_T_FF_SR**: Instance of type adapter::events::unidirectional::AX_T_FF_SR.

### Connections

**Event connections**

- `TRIG_I1.ER` → `AX_T_FF_SR.S`
- `TRIG_I1.EF` → `AX_T_FF_SR.S`
- `TRIG_I2.ER` → `AX_T_FF_SR.R`
- `TRIG_I2.EF` → `AX_T_FF_SR.R`
- `TRIG_I3.ER` → `AX_T_FF_SR.CLK`
- `TRIG_I3.EF` → `AX_T_FF_SR.CLK`

**Adapter connections**

- `DigitalInput_S_I1.IN` → `TRIG_I1.QI`
- `DigitalInput_R_I2.IN` → `TRIG_I2.QI`
- `DigitalInput_CLK_I3.IN` → `TRIG_I3.QI`
- `AX_T_FF_SR.Q` → `DigitalOutput_Q1.OUT`

-----

## Sequence and expected behavior

- `I1`, `I2` and `I3`: each `logiBUS_IX` with `E_RF_TRIG` (rising and falling edge).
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

Exercise Uebung_006a_S1_AX demonstrates the modular IEC 61499 architecture in 4diac IDE.
