# Uebung_061_S1: Start and reset a step sequence with a switch (IX + E_RF_TRIG)

This article describes the 4diac IDE sub-application Uebung_061_S1 (Start and reset a step sequence with a switch (IX + E_RF_TRIG)).

----

![Uebung_061_S1_network](./Uebung_061_S1_network.svg)

## Objective of the Exercise

The four-channel time control is operated with a switch on `I1`. Switching on starts the step sequence, switching off resets it.

-----

## Description and Components

The exercise consists of the sub-application Uebung_061_S1.SUB, which uses the following function block structure:

### Instantiated Function Blocks (FBs)

- **DigitalOutput_Q1**: Instance of type logiBUS::io::DQ::logiBUS_QX.
  - Parameter QI = TRUE
  - Parameter Output = Output_Q1
- **DigitalOutput_Q2**: Instance of type logiBUS::io::DQ::logiBUS_QX.
  - Parameter QI = TRUE
  - Parameter Output = Output_Q2
- **DigitalOutput_Q3**: Instance of type logiBUS::io::DQ::logiBUS_QX.
  - Parameter QI = TRUE
  - Parameter Output = Output_Q3
- **DigitalOutput_Q4**: Instance of type logiBUS::io::DQ::logiBUS_QX.
  - Parameter QI = TRUE
  - Parameter Output = Output_Q4
- **E_TimeOut**: Instance of type iec61499::events::E_TimeOut.
- **Q_NumericValue**: Instance of type isobus::UT::Q::Q_NumericValue.
  - Parameter u16ObjId = OutputNumber_N1
- **F_SINT_TO_UINT**: Instance of type iec61131::conversion::F_SINT_TO_UINT.
- **sequence_block**: Instance of type logiBUS::utils::sequence::timed::sequence_T_04.
  - Parameter DT_S1_S2 = T#1s
  - Parameter DT_S2_S3 = T#1s
  - Parameter DT_S3_S4 = T#1s
  - Parameter DT_S4_START = T#1s
- **Schalter_I1**: Instance of type logiBUS::io::DI::logiBUS_IX.
  - Parameter QI = TRUE
  - Parameter Input = Input_I1
- **Schalter_TRIG**: Instance of type iec61499::events::E_RF_TRIG.

### Connections

**Event connections**

- `F_SINT_TO_UINT.CNF` → `Q_NumericValue.REQ`
- `sequence_block.CNF` → `F_SINT_TO_UINT.REQ`
- `sequence_block.EO_S1` → `DigitalOutput_Q1.REQ`
- `sequence_block.EO_S2` → `DigitalOutput_Q2.REQ`
- `sequence_block.EO_S3` → `DigitalOutput_Q3.REQ`
- `sequence_block.EO_S4` → `DigitalOutput_Q4.REQ`
- `Schalter_I1.IND` → `Schalter_TRIG.EI`
- `Schalter_TRIG.ER` → `sequence_block.START_S1`
- `Schalter_TRIG.EF` → `sequence_block.RESET`

**Data connections**

- `F_SINT_TO_UINT.OUT` → `Q_NumericValue.u32NewValue`
- `sequence_block.STATE_NR` → `F_SINT_TO_UINT.IN`
- `sequence_block.DO_S1` → `DigitalOutput_Q1.OUT`
- `sequence_block.DO_S2` → `DigitalOutput_Q2.OUT`
- `sequence_block.DO_S3` → `DigitalOutput_Q3.OUT`
- `sequence_block.DO_S4` → `DigitalOutput_Q4.OUT`
- `Schalter_I1.IN` → `Schalter_TRIG.QI`

**Adapter connections**

- `sequence_block.timeOut` → `E_TimeOut.TimeOutSocket`

-----

## Sequence and expected behavior

- Input `I1`: `logiBUS_IX` with `E_RF_TRIG`.
- The rising edge goes to `START_S1`, the falling edge to `RESET` of `sequence_T_04`.
- The steps switch `Q1` to `Q4`, the step number goes to `Q_NumericValue`.

Note: The exercise is built, but not yet tested in the IDE or on hardware. The description comes from the sub-application and its comment, the behavior is to be read as expected.

-----

## Learning objectives

- The sequence runs while the switch is on. Off resets it. The fourth input (`I4`) of the button version is not needed.

## See also

- [Uebung_061](Uebung_061.md): model with a button

-----

## Summary

Exercise Uebung_061_S1 demonstrates the modular IEC 61499 architecture in 4diac IDE.
