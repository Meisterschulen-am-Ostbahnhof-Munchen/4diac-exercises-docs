# Uebung_162_AX: Exercise on DS18B20: measure temperature, Q1 above 25 °C

This article describes the 4diac IDE sub-application Uebung_162_AX (Exercise on DS18B20: measure temperature, Q1 above 25 °C).

----

![Uebung_162_AX_network](./Uebung_162_AX_network.svg)

## Objective of the Exercise

The main objective of this exercise is to implement the following requirement: **Exercise on DS18B20: measure temperature, Q1 above 25 °C**

-----

## Description and Components

The exercise consists of the sub-application Uebung_162_AX.SUB, which uses the following function block structure:

### Instantiated Function Blocks (FBs)

- **Sensor_1**: Instance of type logiBUS::onewire::DS18B20A.
  - Parameter QI = TRUE
  - Parameter ROM = LWORD#0
  - Parameter Index = 0
- **Grenze**: Instance of type adapter::types::unidirectional::AR::initval::initval_AR.
  - Parameter INIT_VAL = 25.0
- **Warm**: Instance of type adapter::iec61131::comparison::AR_GT.
- **DigitalOutput_Q1**: Instance of type logiBUS::io::DQ::logiBUS_QXA.
  - Parameter QI = TRUE
  - Parameter Output = Output_Q1

-----

## Sequence and expected behavior (from the comment in the network)

- IND after every measurement round (about 1 s, 12 bit). Q1 on = warmer than 25 °C (warm the sensor in your hand).
- Watch: QO (TRUE = Temp valid, only then the plug fires Temp), STATUS, ROMO (ROM code of the sensor, note it for exercise 162b).
- STATUS e.g. 'sensor not found', 'power-on value 85 C' (first measurement not finished yet), 'no 1-Wire bus on this board'.
- Next: exercise 162b (two sensors, one pinned by ROM code).

Note: The exercise has not been tested on hardware yet. The description comes from the sub-application and its comment, the behavior is to be read as expected.

-----

## Summary

Exercise Uebung_162_AX demonstrates the modular IEC 61499 architecture in 4diac IDE.
