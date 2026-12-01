# Uebung_186_AX: Frequency in Hz on I5-I8 with PI_FREQ_IDA

This article describes the 4diac IDE sub-application Uebung_186_AX (Frequency in Hz on I5-I8 with PI_FREQ_IDA).

----

![Uebung_186_AX_network](./Uebung_186_AX_network.svg)

## Objective of the Exercise

The main objective of this exercise is to implement the following requirement: **Frequency in Hz on I5-I8 with PI_FREQ_IDA**

-----

## Description and Components

The exercise consists of the sub-application Uebung_186_AX.SUB, which uses the following function block structure:

### Instantiated Function Blocks (FBs)

- **PulseInput_I5**: Instance of type logiBUS::io::PI::logiBUS_PI_FREQ_IDA.
  - Parameter QI = TRUE
  - Parameter Input = PulseInput_I5
  - Parameter ImpulseDelta = 0
  - Parameter TimeDelta = 250
  - Parameter TimeRateLimit = 100
  - Parameter Timeout = 0
- **GT_0_I5**: Instance of type MyLib::sys::AR_GT_0.
- **DigitalOutput_Q5**: Instance of type logiBUS::io::DQ::logiBUS_QXA.
  - Parameter QI = TRUE
  - Parameter Output = Output_Q5
- **PulseInput_I6**: Instance of type logiBUS::io::PI::logiBUS_PI_FREQ_IDA.
  - Parameter QI = TRUE
  - Parameter Input = PulseInput_I6
  - Parameter ImpulseDelta = 0
  - Parameter TimeDelta = 250
  - Parameter TimeRateLimit = 100
  - Parameter Timeout = 0
- **GT_0_I6**: Instance of type MyLib::sys::AR_GT_0.
- **DigitalOutput_Q6**: Instance of type logiBUS::io::DQ::logiBUS_QXA.
  - Parameter QI = TRUE
  - Parameter Output = Output_Q6
- **PulseInput_I7**: Instance of type logiBUS::io::PI::logiBUS_PI_FREQ_IDA.
  - Parameter QI = TRUE
  - Parameter Input = PulseInput_I7
  - Parameter ImpulseDelta = 0
  - Parameter TimeDelta = 250
  - Parameter TimeRateLimit = 100
  - Parameter Timeout = 0
- **GT_0_I7**: Instance of type MyLib::sys::AR_GT_0.
- **DigitalOutput_Q7**: Instance of type logiBUS::io::DQ::logiBUS_QXA.
  - Parameter QI = TRUE
  - Parameter Output = Output_Q7
- **PulseInput_I8**: Instance of type logiBUS::io::PI::logiBUS_PI_FREQ_IDA.
  - Parameter QI = TRUE
  - Parameter Input = PulseInput_I8
  - Parameter ImpulseDelta = 0
  - Parameter TimeDelta = 250
  - Parameter TimeRateLimit = 100
  - Parameter Timeout = 0
- **GT_0_I8**: Instance of type MyLib::sys::AR_GT_0.
- **DigitalOutput_Q8**: Instance of type logiBUS::io::DQ::logiBUS_QXA.
  - Parameter QI = TRUE
  - Parameter Output = Output_Q8

-----

## Sequence and expected behavior (from the comment in the network)

- I5-I8: logiBUS_PI_FREQ_IDA, frequency in Hz (adapter IN, AR), by GPIO interrupt.
- Qn on = frequency on In greater than 0 Hz. Watch: IN = frequency, STATUS when QO = FALSE.
- Without edges IN falls quickly, after the timeout (0 = 2 x TimeDelta) IN = 0.

Note: The exercise has not been tested on hardware yet. The description comes from the sub-application and its comment, the behavior is to be read as expected.

-----

## Summary

Exercise Uebung_186_AX demonstrates the modular IEC 61499 architecture in 4diac IDE.
