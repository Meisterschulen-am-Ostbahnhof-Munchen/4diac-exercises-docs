# Uebung_168_AX: Übung zu TPMS_SENSOR: ein Reifendrucksensor

This article describes the 4diac IDE sub-application Uebung_168_AX (Übung zu TPMS_SENSOR: ein Reifendrucksensor).

----

![Uebung_168_AX_network](./Uebung_168_AX_network.svg)

## Objective of the Exercise

The main objective of this exercise is to implement the following requirement: **Übung zu TPMS_SENSOR: ein Reifendrucksensor**

-----

## Description and Components

The exercise consists of the sub-application Uebung_168_AX.SUB, which uses the following function block structure:

### Instantiated Function Blocks (FBs)

- **Ble**: Instance of type logiBUS::tpms::BLE_MODE.
  - Parameter QI = TRUE
  - Parameter Enable = TRUE
  - Parameter Save = FALSE
- **Zyklus**: Instance of type iec61499::events::E_CYCLE.
  - Parameter DT = T#5s
- **Sensor**: Instance of type logiBUS::tpms::TPMS_SENSOR.
  - Parameter QI = TRUE
  - Parameter ID = '215338'
- **Druck**: Instance of type iec61131::conversion::F_UDINT_TO_REAL.
- **Druck_bar**: Instance of type iec61131::arithmetic::F_DIV.
  - Parameter IN2 = REAL#100000.0
- **Verloren**: Instance of type iec61131::comparison::F_GT.
  - Parameter IN2 = T#60s
- **Alarm**: Instance of type iec61131::booleanOperators::OR_BOOL_2.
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

- Ein Reifendrucksensor (TPMS_SENSOR, BLE_MODE, logiBUS_tpms).
- BLE_MODE schaltet nach INITO das BLE an. TPMS_SENSOR hört auf den Sensor mit der ID vom Aufkleber (hier 215338).
- IND bei jedem Paket des Sensors. E_CYCLE fragt alle 5 s mit REQ nach, damit Age auch ohne Paket weiterläuft.
- Druck_bar.OUT = Druck in bar (Pressure in Pa / 100000). Watch: Temp (°C), Battery (%), RSSI (dBm), Age.
- Q1 an = Alarm: Leak gemeldet oder seit über 60 s kein Paket (verloren). Nicht kürzer als 60 s, Pausen von 40-50 s sind normal.
- Q2 an = BLE scannt. Watch STATUS an Ble und Sensor, dort stehen z. B. 'no license' oder 'BLE is off'.
- Weiter: 169 vier Räder, 176 Sensor anlernen.

Note: The exercise has not been tested on hardware yet. The description comes from the sub-application and its comment, the behavior is to be read as expected.

-----

## Summary

Exercise Uebung_168_AX demonstrates the modular IEC 61499 architecture in 4diac IDE.
