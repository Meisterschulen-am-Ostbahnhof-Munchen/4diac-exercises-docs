# Uebung_186: Frequency in Hz on I5-I8 with PI_FREQ_ID

This article describes the 4diac IDE sub-application Uebung_186 (Frequency in Hz on I5-I8 with PI_FREQ_ID).

----

![Uebung_186_network](./Uebung_186_network.svg)

## Objective of the Exercise

The main objective of this exercise is to implement the following requirement: **Frequency in Hz on I5-I8 with PI_FREQ_ID**

-----

## Description and Components

The exercise consists of the sub-application Uebung_186.SUB, which uses the following function block structure:

### Instantiated Function Blocks (FBs)

- **PulseInput_I5**: Instance of type logiBUS::io::PI::logiBUS_PI_FREQ_ID.
  - Parameter QI = TRUE
  - Parameter Input = PulseInput_I5
  - Parameter ImpulseDelta = 0
  - Parameter TimeDelta = 250
  - Parameter TimeRateLimit = 100
  - Parameter Timeout = 0
- **F_GT_I5**: Instance of type iec61131::comparison::F_GT.
  - Parameter IN2 = REAL#0.0
- **DigitalOutput_Q5**: Instance of type logiBUS::io::DQ::logiBUS_QX.
  - Parameter QI = TRUE
  - Parameter Output = Output_Q5
- **PulseInput_I6**: Instance of type logiBUS::io::PI::logiBUS_PI_FREQ_ID.
  - Parameter QI = TRUE
  - Parameter Input = PulseInput_I6
  - Parameter ImpulseDelta = 0
  - Parameter TimeDelta = 250
  - Parameter TimeRateLimit = 100
  - Parameter Timeout = 0
- **F_GT_I6**: Instance of type iec61131::comparison::F_GT.
  - Parameter IN2 = REAL#0.0
- **DigitalOutput_Q6**: Instance of type logiBUS::io::DQ::logiBUS_QX.
  - Parameter QI = TRUE
  - Parameter Output = Output_Q6
- **PulseInput_I7**: Instance of type logiBUS::io::PI::logiBUS_PI_FREQ_ID.
  - Parameter QI = TRUE
  - Parameter Input = PulseInput_I7
  - Parameter ImpulseDelta = 0
  - Parameter TimeDelta = 250
  - Parameter TimeRateLimit = 100
  - Parameter Timeout = 0
- **F_GT_I7**: Instance of type iec61131::comparison::F_GT.
  - Parameter IN2 = REAL#0.0
- **DigitalOutput_Q7**: Instance of type logiBUS::io::DQ::logiBUS_QX.
  - Parameter QI = TRUE
  - Parameter Output = Output_Q7
- **PulseInput_I8**: Instance of type logiBUS::io::PI::logiBUS_PI_FREQ_ID.
  - Parameter QI = TRUE
  - Parameter Input = PulseInput_I8
  - Parameter ImpulseDelta = 0
  - Parameter TimeDelta = 250
  - Parameter TimeRateLimit = 100
  - Parameter Timeout = 0
- **F_GT_I8**: Instance of type iec61131::comparison::F_GT.
  - Parameter IN2 = REAL#0.0
- **DigitalOutput_Q8**: Instance of type logiBUS::io::DQ::logiBUS_QX.
  - Parameter QI = TRUE
  - Parameter Output = Output_Q8

-----

## Sequence and expected behavior (from the comment in the network)

- I5-I8: logiBUS_PI_FREQ_ID, frequency in Hz (IN, REAL), by GPIO interrupt.
- Qn on = frequency on In greater than 0 Hz. Watch: IN = frequency, STATUS when QO = FALSE.
- Without edges IN falls quickly, after the timeout (0 = 2 x TimeDelta) IN = 0.

Note: The exercise has not been tested on hardware yet. The description comes from the sub-application and its comment, the behavior is to be read as expected.

-----

## Summary

Exercise Uebung_186 demonstrates the modular IEC 61499 architecture in 4diac IDE.
