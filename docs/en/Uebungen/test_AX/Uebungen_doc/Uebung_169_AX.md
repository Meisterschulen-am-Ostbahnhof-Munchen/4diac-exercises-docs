# Uebung_169_AX: Exercise on TPMS_SENSOR: four wheels with collective alarm

This article describes the 4diac IDE sub-application Uebung_169_AX (Exercise on TPMS_SENSOR: four wheels with collective alarm).

----

![Uebung_169_AX_network](./Uebung_169_AX_network.svg)

## Objective of the Exercise

The main objective of this exercise is to implement the following requirement: **Exercise on TPMS_SENSOR: four wheels with collective alarm**

-----

## Description and Components

The exercise consists of the sub-application Uebung_169_AX.SUB, which uses the following function block structure:

### Instantiated Function Blocks (FBs)

- **Ble**: Instance of type logiBUS::tpms::BLE_MODE.
  - Parameter QI = TRUE
  - Parameter Enable = TRUE
  - Parameter Save = FALSE
- **Zyklus**: Instance of type iec61499::events::E_CYCLE.
  - Parameter DT = T#5s
- **Rad1**: Instance of type logiBUS::tpms::TPMS_SENSOR.
  - Parameter QI = TRUE
  - Parameter ID = '215338'
- **Druck_1**: Instance of type iec61131::conversion::F_UDINT_TO_REAL.
- **Druck_bar_1**: Instance of type iec61131::arithmetic::F_DIV.
  - Parameter IN2 = REAL#100000.0
- **Verloren_1**: Instance of type iec61131::comparison::F_GT.
  - Parameter IN2 = T#60s
- **Alarm_1**: Instance of type iec61131::booleanOperators::OR_BOOL_2.
- **Rad2**: Instance of type logiBUS::tpms::TPMS_SENSOR.
  - Parameter QI = TRUE
  - Parameter ID = '215426'
- **Druck_2**: Instance of type iec61131::conversion::F_UDINT_TO_REAL.
- **Druck_bar_2**: Instance of type iec61131::arithmetic::F_DIV.
  - Parameter IN2 = REAL#100000.0
- **Verloren_2**: Instance of type iec61131::comparison::F_GT.
  - Parameter IN2 = T#60s
- **Alarm_2**: Instance of type iec61131::booleanOperators::OR_BOOL_2.
- **Rad3**: Instance of type logiBUS::tpms::TPMS_SENSOR.
  - Parameter QI = TRUE
  - Parameter ID = '31530B'
- **Druck_3**: Instance of type iec61131::conversion::F_UDINT_TO_REAL.
- **Druck_bar_3**: Instance of type iec61131::arithmetic::F_DIV.
  - Parameter IN2 = REAL#100000.0
- **Verloren_3**: Instance of type iec61131::comparison::F_GT.
  - Parameter IN2 = T#60s
- **Alarm_3**: Instance of type iec61131::booleanOperators::OR_BOOL_2.
- **Rad4**: Instance of type logiBUS::tpms::TPMS_SENSOR.
  - Parameter QI = TRUE
  - Parameter ID = '415BB3'
- **Druck_4**: Instance of type iec61131::conversion::F_UDINT_TO_REAL.
- **Druck_bar_4**: Instance of type iec61131::arithmetic::F_DIV.
  - Parameter IN2 = REAL#100000.0
- **Verloren_4**: Instance of type iec61131::comparison::F_GT.
  - Parameter IN2 = T#60s
- **Alarm_4**: Instance of type iec61131::booleanOperators::OR_BOOL_2.
- **Sammelalarm**: Instance of type iec61131::booleanOperators::OR_BOOL_4.
- **DigitalOutput_Q1_AX**: Instance of type adapter::conversion::unidirectional::AX_BOOL_TO_X.
- **DigitalOutput_Q1**: Instance of type logiBUS::io::DQ::logiBUS_QXA.
  - Parameter QI = TRUE
  - Parameter Output = Output_Q1
- **DigitalOutput_Q2_AX**: Instance of type adapter::conversion::unidirectional::AX_BOOL_TO_X.
- **DigitalOutput_Q2**: Instance of type logiBUS::io::DQ::logiBUS_QXA.
  - Parameter QI = TRUE
  - Parameter Output = Output_Q2

-----

## Sequence and expected behavior (from the comment in the network)

- Four wheels (TPMS_SENSOR, logiBUS_tpms). Like exercise 168, but with four sensors.
- The first digit of the ID is the wheel position: 1 = front left (215338), 2 = front right (215426), 3 = rear left (31530B), 4 = rear right (415BB3).
- Per wheel: Druck_bar_n.OUT = pressure in bar, Alarm_n.OUT = Leak or no packet for more than 60 s.
- Q1 on = collective alarm, at least one wheel reports an alarm. Q2 on = BLE is scanning. E_CYCLE asks all four sensors every 5 s.

Note: The exercise has not been tested on hardware yet. The description comes from the sub-application and its comment, the behavior is to be read as expected.

-----

## Summary

Exercise Uebung_169_AX demonstrates the modular IEC 61499 architecture in 4diac IDE.
