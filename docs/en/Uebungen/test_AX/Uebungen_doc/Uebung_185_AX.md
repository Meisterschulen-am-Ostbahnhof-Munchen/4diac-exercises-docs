# Uebung_185_AX: Eight pulse counters: I1-I4 PI_ID, I5-I8 PI_SLOW_ID

This article describes the 4diac IDE sub-application Uebung_185_AX (Eight pulse counters: I1-I4 PI_ID, I5-I8 PI_SLOW_ID).

----

![Uebung_185_AX_network](./Uebung_185_AX_network.svg)

## Objective of the Exercise

The main objective of this exercise is to implement the following requirement: **Eight pulse counters: I1-I4 PI_ID, I5-I8 PI_SLOW_ID**

-----

## Description and Components

The exercise consists of the sub-application Uebung_185_AX.SUB, which uses the following function block structure:

### Instantiated Function Blocks (FBs)

- **PulseInput_I1**: Instance of type logiBUS::io::PI::logiBUS_PI_ID.
  - Parameter QI = TRUE
  - Parameter Input = PulseInput_I1
  - Parameter ImpulseDelta = 100
  - Parameter TimeDelta = 1000
  - Parameter TimeRateLimit = 100
- **DigitalOutput_Q1_AX**: Instance of type adapter::conversion::unidirectional::AX_BOOL_TO_X.
- **DigitalOutput_Q1**: Instance of type logiBUS::io::DQ::logiBUS_QXA.
  - Parameter QI = TRUE
  - Parameter Output = Output_Q1
- **PulseInput_I2**: Instance of type logiBUS::io::PI::logiBUS_PI_ID.
  - Parameter QI = TRUE
  - Parameter Input = PulseInput_I2
  - Parameter ImpulseDelta = 100
  - Parameter TimeDelta = 1000
  - Parameter TimeRateLimit = 100
- **DigitalOutput_Q2_AX**: Instance of type adapter::conversion::unidirectional::AX_BOOL_TO_X.
- **DigitalOutput_Q2**: Instance of type logiBUS::io::DQ::logiBUS_QXA.
  - Parameter QI = TRUE
  - Parameter Output = Output_Q2
- **PulseInput_I3**: Instance of type logiBUS::io::PI::logiBUS_PI_ID.
  - Parameter QI = TRUE
  - Parameter Input = PulseInput_I3
  - Parameter ImpulseDelta = 100
  - Parameter TimeDelta = 1000
  - Parameter TimeRateLimit = 100
- **DigitalOutput_Q3_AX**: Instance of type adapter::conversion::unidirectional::AX_BOOL_TO_X.
- **DigitalOutput_Q3**: Instance of type logiBUS::io::DQ::logiBUS_QXA.
  - Parameter QI = TRUE
  - Parameter Output = Output_Q3
- **PulseInput_I4**: Instance of type logiBUS::io::PI::logiBUS_PI_ID.
  - Parameter QI = TRUE
  - Parameter Input = PulseInput_I4
  - Parameter ImpulseDelta = 100
  - Parameter TimeDelta = 1000
  - Parameter TimeRateLimit = 100
- **DigitalOutput_Q4_AX**: Instance of type adapter::conversion::unidirectional::AX_BOOL_TO_X.
- **DigitalOutput_Q4**: Instance of type logiBUS::io::DQ::logiBUS_QXA.
  - Parameter QI = TRUE
  - Parameter Output = Output_Q4
- **PulseInput_I5**: Instance of type logiBUS::io::PI::logiBUS_PI_SLOW_ID.
  - Parameter QI = TRUE
  - Parameter Input = PulseInput_I5
  - Parameter ImpulseDelta = 100
  - Parameter TimeDelta = 1000
  - Parameter TimeRateLimit = 100
- **DigitalOutput_Q5_AX**: Instance of type adapter::conversion::unidirectional::AX_BOOL_TO_X.
- **DigitalOutput_Q5**: Instance of type logiBUS::io::DQ::logiBUS_QXA.
  - Parameter QI = TRUE
  - Parameter Output = Output_Q5
- **PulseInput_I6**: Instance of type logiBUS::io::PI::logiBUS_PI_SLOW_ID.
  - Parameter QI = TRUE
  - Parameter Input = PulseInput_I6
  - Parameter ImpulseDelta = 100
  - Parameter TimeDelta = 1000
  - Parameter TimeRateLimit = 100
- **DigitalOutput_Q6_AX**: Instance of type adapter::conversion::unidirectional::AX_BOOL_TO_X.
- **DigitalOutput_Q6**: Instance of type logiBUS::io::DQ::logiBUS_QXA.
  - Parameter QI = TRUE
  - Parameter Output = Output_Q6
- **PulseInput_I7**: Instance of type logiBUS::io::PI::logiBUS_PI_SLOW_ID.
  - Parameter QI = TRUE
  - Parameter Input = PulseInput_I7
  - Parameter ImpulseDelta = 100
  - Parameter TimeDelta = 1000
  - Parameter TimeRateLimit = 100
- **DigitalOutput_Q7_AX**: Instance of type adapter::conversion::unidirectional::AX_BOOL_TO_X.
- **DigitalOutput_Q7**: Instance of type logiBUS::io::DQ::logiBUS_QXA.
  - Parameter QI = TRUE
  - Parameter Output = Output_Q7
- **PulseInput_I8**: Instance of type logiBUS::io::PI::logiBUS_PI_SLOW_ID.
  - Parameter QI = TRUE
  - Parameter Input = PulseInput_I8
  - Parameter ImpulseDelta = 100
  - Parameter TimeDelta = 1000
  - Parameter TimeRateLimit = 100
- **DigitalOutput_Q8_AX**: Instance of type adapter::conversion::unidirectional::AX_BOOL_TO_X.
- **DigitalOutput_Q8**: Instance of type logiBUS::io::DQ::logiBUS_QXA.
  - Parameter QI = TRUE
  - Parameter Output = Output_Q8

-----

## Sequence and expected behavior (from the comment in the network)

- I1-I4: logiBUS_PI_ID, PCNT hardware counter, fast (I1/I2 up to about 20 kHz).
- I5-I8: logiBUS_PI_SLOW_ID, counting by GPIO interrupt, low frequencies only (about 2 kHz, estimated).
- Qn on = counter n is running (QO). Watch: IN = counter value, STATUS when QO = FALSE.
- With logiBUS_PI_ID on all eight inputs only four run on ESP32-P4/S3 (4 PCNT units).

Note: The exercise has not been tested on hardware yet. The description comes from the sub-application and its comment, the behavior is to be read as expected.

-----

## Summary

Exercise Uebung_185_AX demonstrates the modular IEC 61499 architecture in 4diac IDE.
