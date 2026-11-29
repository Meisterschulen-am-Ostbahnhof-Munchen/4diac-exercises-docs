# Uebung_162b: Übung zu DS18B20: zwei Sensoren, einer per ROM-Code festgehalten

This article describes the 4diac IDE sub-application Uebung_162b (Übung zu DS18B20: zwei Sensoren, einer per ROM-Code festgehalten).

----

![Uebung_162b_network](./Uebung_162b_network.svg)

## Objective of the Exercise

The main objective of this exercise is to implement the following requirement: **Übung zu DS18B20: zwei Sensoren, einer per ROM-Code festgehalten**

-----

## Description and Components

The exercise consists of the sub-application Uebung_162b.SUB, which uses the following function block structure:

### Instantiated Function Blocks (FBs)

- **Sensor_1**: Instance of type logiBUS::onewire::DS18B20.
  - Parameter QI = TRUE
  - Parameter ROM = LWORD#0
  - Parameter Index = 0
- **Warm_1**: Instance of type iec61131::comparison::F_GT.
  - Parameter IN2 = REAL#25.0
- **DigitalOutput_Q1**: Instance of type logiBUS::io::DQ::logiBUS_QX.
  - Parameter QI = TRUE
  - Parameter Output = Output_Q1
- **Sensor_2**: Instance of type logiBUS::onewire::DS18B20.
  - Parameter QI = TRUE
  - Parameter ROM = LWORD#0
  - Parameter Index = 1
- **Warm_2**: Instance of type iec61131::comparison::F_GT.
  - Parameter IN2 = REAL#25.0
- **DigitalOutput_Q2**: Instance of type logiBUS::io::DQ::logiBUS_QX.
  - Parameter QI = TRUE
  - Parameter Output = Output_Q2

-----

## Sequence and expected behavior (from the comment in the network)

- Sensor_1 nimmt den ersten Sensor der Suche (Index 0), Sensor_2 den zweiten (Index 1). Q1/Q2 an = wärmer als 25 °C.
- Die Suchreihenfolge hängt am ROM-Code. Kommt ein Sensor dazu, kann sich die Zuordnung ändern.
- Festhalten: Sensor_2.ROMO im Watch ablesen und als ROM (LWORD#16#...) bei Sensor_2 eintragen. Dann zählt Index nicht mehr.
- Watch: Temp, QO, STATUS, ROMO je Sensor.

Note: The exercise has not been tested on hardware yet. The description comes from the sub-application and its comment, the behavior is to be read as expected.

-----

## Summary

Exercise Uebung_162b demonstrates the modular IEC 61499 architecture in 4diac IDE.
