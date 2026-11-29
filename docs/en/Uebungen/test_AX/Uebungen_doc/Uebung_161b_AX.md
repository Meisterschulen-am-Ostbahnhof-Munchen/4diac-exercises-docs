# Uebung_161b_AX: Exercise on logiBUS_ENC_ID: show the position on the ISOBUS VT

This article describes the 4diac IDE sub-application Uebung_161b_AX (Exercise on logiBUS_ENC_ID: show the position on the ISOBUS VT).

----

![Uebung_161b_AX_network](./Uebung_161b_AX_network.svg)

## Objective of the Exercise

The main objective of this exercise is to implement the following requirement: **Exercise on logiBUS_ENC_ID: show the position on the ISOBUS VT**

-----

## Description and Components

The exercise consists of the sub-application Uebung_161b_AX.SUB, which uses the following function block structure:

### Instantiated Function Blocks (FBs)

- **Drehgeber_E1**: Instance of type logiBUS::io::ENC::logiBUS_ENC_ID.
  - Parameter QI = TRUE
  - Parameter Encoder = Encoder_E1
  - Parameter Resolution = 1
  - Parameter TimeDelta = 0
  - Parameter TimeRateLimit = 50
- **Position**: Instance of type iec61131::conversion::F_DWORD_TO_DINT.
- **Positiv**: Instance of type iec61131::comparison::F_GT.
  - Parameter IN2 = DINT#0
- **Positiv_AX**: Instance of type adapter::conversion::unidirectional::AX_BOOL_TO_X.
- **DigitalOutput_Q1**: Instance of type logiBUS::io::DQ::logiBUS_QXA.
  - Parameter QI = TRUE
  - Parameter Output = Output_Q1
- **Als_REAL**: Instance of type iec61131::conversion::F_DINT_TO_REAL.
- **Als_AR**: Instance of type adapter::conversion::unidirectional::AR_REAL_TO_R.
- **Anzeige_N3**: Instance of type isobus::UT::Q::Q_NumericValue_PHYSA.
  - Parameter stObj = OutputNumber_N3_N
- **DigitalInput_CLK_I9**: Instance of type logiBUS::io::DI::logiBUS_IE.
  - Parameter QI = TRUE
  - Parameter Input = Input_I9
  - Parameter InputEvent = BUTTON_SINGLE_CLICK

-----

## Sequence and expected behavior (from the comment in the network)

- Turning: IND with the position in IN (DWORD). F_DWORD_TO_DINT turns it into the signed position (Watch: Position.OUT).
- Q1 on = position greater than 0. I9 click: RST sets the position to 0.
- VT: In the default pool the position is on OutputNumber N3 (offset -100000, 2 decimal places, so e.g. 12.00 and also negative). N1/N2 cannot show negative values.
- Resolution 1 = one step per detent, 2 or 4 = finer. TimeRateLimit 50 ms: at most one IND per 50 ms.
- Other boards report STATUS 'this board has no encoder E1'.

Note: The exercise has not been tested on hardware yet. The description comes from the sub-application and its comment, the behavior is to be read as expected.

-----

## Summary

Exercise Uebung_161b_AX demonstrates the modular IEC 61499 architecture in 4diac IDE.
