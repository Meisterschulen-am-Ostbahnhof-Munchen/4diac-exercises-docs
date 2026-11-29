# Uebung_168_AX: Exercise on TPMS_SENSOR: one tire pressure sensor

This article describes the 4diac IDE sub-application Uebung_168_AX (Exercise on TPMS_SENSOR: one tire pressure sensor).

----

![Uebung_168_AX_network](./Uebung_168_AX_network.svg)

## Objective of the Exercise

The main objective of this exercise is to implement the following requirement: **Exercise on TPMS_SENSOR: one tire pressure sensor**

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

- One tire pressure sensor (TPMS_SENSOR, BLE_MODE, logiBUS_tpms).
- BLE_MODE switches BLE on after INITO. TPMS_SENSOR listens to the sensor with the ID from the sticker (here 215338).
- IND with every packet of the sensor. E_CYCLE asks with REQ every 5 s so that Age keeps running even without a packet.
- Druck_bar.OUT = pressure in bar (Pressure in Pa / 100000). Watch: Temp (°C), Battery (%), RSSI (dBm), Age.
- Q1 on = alarm: Leak reported or no packet for more than 60 s (lost). Not shorter than 60 s, pauses of 40-50 s are normal.
- Q2 on = BLE is scanning. Watch STATUS at Ble and Sensor, it shows e.g. 'no license' or 'BLE is off'.
- Next: 169 four wheels, 176 learn a sensor.

Note: The exercise has not been tested on hardware yet. The description comes from the sub-application and its comment, the behavior is to be read as expected.

-----

## Summary

Exercise Uebung_168_AX demonstrates the modular IEC 61499 architecture in 4diac IDE.
