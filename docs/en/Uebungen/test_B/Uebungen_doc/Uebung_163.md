# Uebung_163: Exercise on logiBUS_ENC_ID and logiBUS_QW_SERVO: set a servo with the rotary encoder

This article describes the 4diac IDE sub-application Uebung_163 (Exercise on logiBUS_ENC_ID and logiBUS_QW_SERVO: set a servo with the rotary encoder).

----

![Uebung_163_network](./Uebung_163_network.svg)

## Objective of the Exercise

The main objective of this exercise is to implement the following requirement: **Exercise on logiBUS_ENC_ID and logiBUS_QW_SERVO: set a servo with the rotary encoder**

-----

## Description and Components

The exercise consists of the sub-application Uebung_163.SUB, which uses the following function block structure:

### Instantiated Function Blocks (FBs)

- **Drehgeber_E1**: Instance of type logiBUS::io::ENC::logiBUS_ENC_ID.
  - Parameter QI = TRUE
  - Parameter Encoder = Encoder_E1
  - Parameter Resolution = 1
  - Parameter TimeDelta = 0
  - Parameter TimeRateLimit = 50
- **Position**: Instance of type iec61131::conversion::F_DWORD_TO_DINT.
- **Mal_5**: Instance of type iec61131::arithmetic::F_MUL.
  - Parameter IN2 = DINT#5
- **Mal_5_DINT**: Instance of type iec61131::selection::F_MOVE.
- **Plus_90**: Instance of type iec61131::arithmetic::F_ADD.
  - Parameter IN2 = DINT#90
- **Plus_90_DINT**: Instance of type iec61131::selection::F_MOVE.
- **Winkel**: Instance of type iec61131::selection::F_LIMIT.
  - Parameter MN = DINT#0
  - Parameter MX = DINT#180
- **Winkel_DINT**: Instance of type iec61131::selection::F_MOVE.
- **Mal_64255**: Instance of type iec61131::arithmetic::F_MUL.
  - Parameter IN2 = DINT#64255
- **Mal_64255_DINT**: Instance of type iec61131::selection::F_MOVE.
- **Durch_180**: Instance of type iec61131::arithmetic::F_DIV.
  - Parameter IN2 = DINT#180
- **Als_WORD**: Instance of type iec61131::conversion::F_DINT_TO_WORD.
- **Servo_Q1**: Instance of type logiBUS::io::DO_SERVO::logiBUS_QW_SERVO.
  - Parameter QI = TRUE
  - Parameter Output = Output_Q1
  - Parameter FREQ = 50
  - Parameter PULSE_MIN = T#500us
  - Parameter PULSE_MAX = T#2500us
- **Winkel_UDINT**: Instance of type iec61131::conversion::F_DINT_TO_UDINT.
- **Anzeige_N1**: Instance of type isobus::UT::Q::Q_NumericValue.
  - Parameter u16ObjId = OutputNumber_N1
- **DigitalInput_CLK_I9**: Instance of type logiBUS::io::DI::logiBUS_IE.
  - Parameter QI = TRUE
  - Parameter Input = Input_I9
  - Parameter InputEvent = BUTTON_SINGLE_CLICK

-----

## Sequence and expected behavior (from the comment in the network)

- Set the servo with the incremental encoder (servo at Q1).
- Position 0 = center 90 degrees. 5 degrees per detent: towards minus toward 0 degrees, towards plus toward 180 degrees. F_LIMIT keeps the angle between 0 and 180 degrees.
- Angle * 64255 / 180 gives OUT (0..16#FAFF) for logiBUS_QW_SERVO. The angle is on OutputNumber N1 at the VT.
- At start INITO asks for the position once, the servo moves to 90 degrees. I9 click: RST, back to 90 degrees.
- Adjust PULSE_MIN/PULSE_MAX (here 500/2500 us for 0/180 degrees) according to the datasheet of the servo. Many servos only travel about 90 degrees with 1000/2000 us.

Note: The exercise has not been tested on hardware yet. The description comes from the sub-application and its comment, the behavior is to be read as expected.

-----

## Summary

Exercise Uebung_163 demonstrates the modular IEC 61499 architecture in 4diac IDE.
