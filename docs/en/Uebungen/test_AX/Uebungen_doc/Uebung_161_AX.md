# Uebung_161_AX: Exercise on logiBUS_ENC_ID: count an incremental encoder, button resets

This article describes the 4diac IDE sub-application Uebung_161_AX (Exercise on logiBUS_ENC_ID: count an incremental encoder, button resets).

----

![Uebung_161_AX_network](./Uebung_161_AX_network.svg)

## Objective of the Exercise

The main objective of this exercise is to implement the following requirement: **Exercise on logiBUS_ENC_ID: count an incremental encoder, button resets**

-----

## Description and Components

The exercise consists of the sub-application Uebung_161_AX.SUB, which uses the following function block structure:

### Instantiated Function Blocks (FBs)

- **Drehgeber_E1**: Instance of type logiBUS::io::ENC::logiBUS_ENC_ID.
  - Parameter QI = TRUE
  - Parameter Encoder = Encoder_E1
  - Parameter Resolution = 2
  - Parameter TimeDelta = 0
  - Parameter TimeRateLimit = 50
- **Position**: Instance of type iec61131::conversion::F_DWORD_TO_DINT.
- **Positiv**: Instance of type iec61131::comparison::F_GT.
  - Parameter IN2 = DINT#0
- **Positiv_AX**: Instance of type adapter::conversion::unidirectional::AX_BOOL_TO_X.
- **DigitalOutput_Q1**: Instance of type logiBUS::io::DQ::logiBUS_QXA.
  - Parameter QI = TRUE
  - Parameter Output = Output_Q1
- **DigitalInput_CLK_I9**: Instance of type logiBUS::io::DI::logiBUS_IE.
  - Parameter QI = TRUE
  - Parameter Input = Input_I9
  - Parameter InputEvent = BUTTON_SINGLE_CLICK

-----

## Sequence and expected behavior (from the comment in the network)

- Turning: IND with the position in IN (DWORD). F_DWORD_TO_DINT turns it into the signed position (Watch: Position.OUT).
- Q1 on = position greater than 0. I9 click: RST sets the position to 0.
- Resolution 1 = one step per detent, 2 or 4 = finer. TimeRateLimit 50 ms: at most one IND per 50 ms.
- Other boards report STATUS 'this board has no encoder E1'.

Note: The exercise has not been tested on hardware yet. The description comes from the sub-application and its comment, the behavior is to be read as expected.

-----

## Summary

Exercise Uebung_161_AX demonstrates the modular IEC 61499 architecture in 4diac IDE.
