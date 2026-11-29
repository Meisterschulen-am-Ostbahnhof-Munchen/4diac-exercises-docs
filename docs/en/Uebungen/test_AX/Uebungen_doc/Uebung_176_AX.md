# Uebung_176_AX: Übung zu TPMS_LEARN: Sensor anlernen

This article describes the 4diac IDE sub-application Uebung_176_AX (Übung zu TPMS_LEARN: Sensor anlernen).

----

![Uebung_176_AX_network](./Uebung_176_AX_network.svg)

## Objective of the Exercise

The main objective of this exercise is to implement the following requirement: **Übung zu TPMS_LEARN: Sensor anlernen**

-----

## Description and Components

The exercise consists of the sub-application Uebung_176_AX.SUB, which uses the following function block structure:

### Instantiated Function Blocks (FBs)

- **Ble**: Instance of type logiBUS::tpms::BLE_MODE.
  - Parameter QI = TRUE
  - Parameter Enable = TRUE
  - Parameter Save = FALSE
- **DigitalInput_CLK_I1**: Instance of type logiBUS::io::DI::logiBUS_IE.
  - Parameter QI = TRUE
  - Parameter Input = Input_I1
  - Parameter InputEvent = BUTTON_SINGLE_CLICK
- **Lernen**: Instance of type logiBUS::tpms::TPMS_LEARN.
  - Parameter QI = TRUE
  - Parameter Seconds = 60
- **DigitalInput_CLK_I2**: Instance of type logiBUS::io::DI::logiBUS_IE.
  - Parameter QI = TRUE
  - Parameter Input = Input_I2
  - Parameter InputEvent = BUTTON_SINGLE_CLICK
- **DigitalInput_CLK_I3**: Instance of type logiBUS::io::DI::logiBUS_IE.
  - Parameter QI = TRUE
  - Parameter Input = Input_I3
  - Parameter InputEvent = BUTTON_SINGLE_CLICK
- **Nummer**: Instance of type iec61499::events::E_CTU.
  - Parameter PV = UINT#255
- **Nr_USINT**: Instance of type iec61131::conversion::F_UINT_TO_USINT.
- **Gefunden**: Instance of type iec61131::comparison::F_GT.
  - Parameter IN2 = USINT#0
- **Laeuft**: Instance of type iec61131::comparison::F_GT.
  - Parameter IN2 = UINT#0
- **Druck**: Instance of type iec61131::conversion::F_UDINT_TO_REAL.
- **Druck_bar**: Instance of type iec61131::arithmetic::F_DIV.
  - Parameter IN2 = REAL#100000.0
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

- Sensor anlernen (TPMS_LEARN, logiBUS_tpms).
- I1 Klick: REQ startet das Anlernen für Seconds = 60 s. Q2 an = Anlernen läuft (Remaining > 0).
- IND bei jedem neuen, unbekannten Sensor: Count, dazu ID, Pressure, Battery und RSSI des neuesten Sensors. Q1 an = mindestens ein Sensor gefunden.
- I2 Klick: nächster Sensor (Index 1, 2, ...), I3 Klick: zurück auf Index 0 (zuerst gesehen). GET antwortet mit CNF.
- Druck_bar.OUT = Druck in bar. Die angezeigte ID dann in Übung 168 bei TPMS_SENSOR eintragen.

Note: The exercise has not been tested on hardware yet. The description comes from the sub-application and its comment, the behavior is to be read as expected.

-----

## Summary

Exercise Uebung_176_AX demonstrates the modular IEC 61499 architecture in 4diac IDE.
