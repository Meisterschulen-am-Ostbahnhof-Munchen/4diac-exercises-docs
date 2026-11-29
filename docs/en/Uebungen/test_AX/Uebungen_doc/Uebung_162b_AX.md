# Uebung_162b_AX: Exercise on DS18B20: two sensors, one pinned by ROM code

This article describes the 4diac IDE sub-application Uebung_162b_AX (Exercise on DS18B20: two sensors, one pinned by ROM code).

----

![Uebung_162b_AX_network](./Uebung_162b_AX_network.svg)

## Objective of the Exercise

The main objective of this exercise is to implement the following requirement: **Exercise on DS18B20: two sensors, one pinned by ROM code**

-----

## Description and Components

The exercise consists of the sub-application Uebung_162b_AX.SUB, which uses the following function block structure:

### Instantiated Function Blocks (FBs)

- **Sensor_1**: Instance of type logiBUS::onewire::DS18B20A.
  - Parameter QI = TRUE
  - Parameter ROM = LWORD#0
  - Parameter Index = 0
- **Grenze_1**: Instance of type adapter::types::unidirectional::AR::initval::initval_AR.
  - Parameter INIT_VAL = 25.0
- **Warm_1**: Instance of type adapter::iec61131::comparison::AR_GT.
- **DigitalOutput_Q1**: Instance of type logiBUS::io::DQ::logiBUS_QXA.
  - Parameter QI = TRUE
  - Parameter Output = Output_Q1
- **Sensor_2**: Instance of type logiBUS::onewire::DS18B20A.
  - Parameter QI = TRUE
  - Parameter ROM = LWORD#0
  - Parameter Index = 1
- **Grenze_2**: Instance of type adapter::types::unidirectional::AR::initval::initval_AR.
  - Parameter INIT_VAL = 25.0
- **Warm_2**: Instance of type adapter::iec61131::comparison::AR_GT.
- **DigitalOutput_Q2**: Instance of type logiBUS::io::DQ::logiBUS_QXA.
  - Parameter QI = TRUE
  - Parameter Output = Output_Q2

-----

## Sequence and expected behavior (from the comment in the network)

- Sensor_1 takes the first sensor of the search (index 0), Sensor_2 the second (index 1). Q1/Q2 on = warmer than 25 °C.
- The search order depends on the ROM code. If a sensor is added, the assignment can change.
- To pin it down: read Sensor_2.ROMO in the watch and enter it as ROM (LWORD#16#...) at Sensor_2. Then Index no longer counts.
- Watch: QO, STATUS, ROMO per sensor (Temp only with QO = TRUE).

Note: The exercise has not been tested on hardware yet. The description comes from the sub-application and its comment, the behavior is to be read as expected.

-----

## Summary

Exercise Uebung_162b_AX demonstrates the modular IEC 61499 architecture in 4diac IDE.
