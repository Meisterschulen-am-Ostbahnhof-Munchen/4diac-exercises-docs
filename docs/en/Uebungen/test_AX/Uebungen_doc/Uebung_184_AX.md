# Uebung_184_AX: Exercise on CTIS_LINK: request the compressor (CompCon)

This article describes the 4diac IDE sub-application Uebung_184_AX (Exercise on CTIS_LINK: request the compressor (CompCon)).

----

![Uebung_184_AX_network](./Uebung_184_AX_network.svg)

## Objective of the Exercise

The main objective of this exercise is to implement the following requirement: **Exercise on CTIS_LINK: request the compressor (CompCon)**

-----

## Description and Components

The exercise consists of the sub-application Uebung_184_AX.SUB, which uses the following function block structure:

### Instantiated Function Blocks (FBs)

- **Link**: Instance of type logiBUS::ctis::CTIS_LINK.
  - Parameter QI = TRUE
- **Split**: Instance of type logiBUS::ctis::CTIS_LINK_SPLIT.
  - Parameter PumpUp = FALSE
  - Parameter PumpDown = FALSE
  - Parameter DiagPage = FALSE
  - Parameter VtActivated = TRUE
- **DigitalInput_CLK_I4**: Instance of type logiBUS::io::DI::logiBUS_IE.
  - Parameter QI = TRUE
  - Parameter Input = Input_I4
  - Parameter InputEvent = BUTTON_SINGLE_CLICK
- **Anfordern**: Instance of type iec61499::events::E_T_FF.
- **Kompressor**: Instance of type iec61131::booleanOperators::OR_BOOL_2.
- **Ist_CompCon**: Instance of type iec61131::comparison::F_EQ.
  - Parameter IN2 = USINT#13
- **DigitalOutput_Q1_AX**: Instance of type adapter::conversion::unidirectional::AX_BOOL_TO_X.
- **DigitalOutput_Q1**: Instance of type logiBUS::io::DQ::logiBUS_QXA.
  - Parameter QI = TRUE
  - Parameter Output = Output_Q1
- **DigitalOutput_Q2_AX**: Instance of type adapter::conversion::unidirectional::AX_BOOL_TO_X.
- **DigitalOutput_Q2**: Instance of type logiBUS::io::DQ::logiBUS_QXA.
  - Parameter QI = TRUE
  - Parameter Output = Output_Q2

-----

## Sequence and expected behavior (from the comment in the network)

- Request the compressor (CompCon, logiBUS_ctis). The same exercise on both boards, the role comes from device.ini.
- Board A as CompCon (Device_class = 13): Q1 on = run the compressor as soon as partner 1 or 2 reports Compressor.
- Board B as valve node (Device_class 1 or 11): an I4 click toggles the own request (SET.Compressor). Q2 on = partner 1 is the CompCon (DevClass1 = 13).
- There is no separate compressor message: CompCon is a normal CTIS partner with Device Class 13.

Note: The exercise has not been tested on hardware yet. The description comes from the sub-application and its comment, the behavior is to be read as expected.

-----

## Summary

Exercise Uebung_184_AX demonstrates the modular IEC 61499 architecture in 4diac IDE.
