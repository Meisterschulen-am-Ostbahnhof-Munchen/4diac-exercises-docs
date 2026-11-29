# Uebung_161b_AX: Übung zu logiBUS_ENC_ID: Position am ISOBUS-VT anzeigen

This article describes the 4diac IDE sub-application Uebung_161b_AX (Übung zu logiBUS_ENC_ID: Position am ISOBUS-VT anzeigen).

----

![Uebung_161b_AX_network](./Uebung_161b_AX_network.svg)

## Objective of the Exercise

The main objective of this exercise is to implement the following requirement: **Übung zu logiBUS_ENC_ID: Position am ISOBUS-VT anzeigen**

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

- Drehen: IND mit der Position in IN (DWORD). F_DWORD_TO_DINT macht daraus die vorzeichenbehaftete Position (Watch: Position.OUT).
- Q1 an = Position größer 0. I9 Klick: RST setzt die Position auf 0.
- VT: Die Position steht im Default-Pool auf OutputNumber N3 (Offset -100000, 2 Nachkommastellen, daher z. B. 12,00 und auch negativ). N1/N2 können keine negativen Werte.
- Resolution 1 = ein Schritt je Raste, 2 oder 4 = feiner. TimeRateLimit 50 ms: höchstens ein IND je 50 ms.
- Andere Boards melden STATUS 'this board has no encoder E1'.

Note: The exercise has not been tested on hardware yet. The description comes from the sub-application and its comment, the behavior is to be read as expected.

-----

## Summary

Exercise Uebung_161b_AX demonstrates the modular IEC 61499 architecture in 4diac IDE.
