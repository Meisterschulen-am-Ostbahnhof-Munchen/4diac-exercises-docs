# Uebung_162: Übung zu DS18B20: Temperatur messen, Q1 über 25 °C

This article describes the 4diac IDE sub-application Uebung_162 (Übung zu DS18B20: Temperatur messen, Q1 über 25 °C).

----

![Uebung_162_network](./Uebung_162_network.svg)

## Objective of the Exercise

The main objective of this exercise is to implement the following requirement: **Übung zu DS18B20: Temperatur messen, Q1 über 25 °C**

-----

## Description and Components

The exercise consists of the sub-application Uebung_162.SUB, which uses the following function block structure:

### Instantiated Function Blocks (FBs)

- **Sensor_1**: Instance of type logiBUS::onewire::DS18B20.
  - Parameter QI = TRUE
  - Parameter ROM = LWORD#0
  - Parameter Index = 0
- **Warm**: Instance of type iec61131::comparison::F_GT.
  - Parameter IN2 = REAL#25.0
- **DigitalOutput_Q1**: Instance of type logiBUS::io::DQ::logiBUS_QX.
  - Parameter QI = TRUE
  - Parameter Output = Output_Q1

-----

## Sequence and expected behavior (from the comment in the network)

- IND nach jeder Messrunde (ca. 1 s, 12 Bit). Q1 an = wärmer als 25 °C (Sensor in der Hand anwärmen).
- Watch: Temp (°C), QO (TRUE = Temp gültig), STATUS, ROMO (ROM-Code des Sensors, für Übung 162b notieren).
- STATUS z. B. 'sensor not found', 'power-on value 85 C' (erste Messung noch nicht fertig), 'no 1-Wire bus on this board'.
- Weiter: Übung 162b (zwei Sensoren, einer per ROM-Code festgehalten).

Note: The exercise has not been tested on hardware yet. The description comes from the sub-application and its comment, the behavior is to be read as expected.

-----

## Summary

Exercise Uebung_162 demonstrates the modular IEC 61499 architecture in 4diac IDE.
