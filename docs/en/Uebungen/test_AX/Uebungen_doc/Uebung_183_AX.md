# Uebung_183_AX: Exercise on CTIS_LINK: receive the command of the partners

This article describes the 4diac IDE sub-application Uebung_183_AX (Exercise on CTIS_LINK: receive the command of the partners).

----

![Uebung_183_AX_network](./Uebung_183_AX_network.svg)

## Objective of the Exercise

The main objective of this exercise is to implement the following requirement: **Exercise on CTIS_LINK: receive the command of the partners**

-----

## Description and Components

The exercise consists of the sub-application Uebung_183_AX.SUB, which uses the following function block structure:

### Instantiated Function Blocks (FBs)

- **Link**: Instance of type logiBUS::ctis::CTIS_LINK.
  - Parameter QI = TRUE
- **Split**: Instance of type logiBUS::ctis::CTIS_LINK_SPLIT.
  - Parameter Compressor = FALSE
  - Parameter DiagPage = FALSE
  - Parameter VtActivated = TRUE
- **RCommand**: Instance of type iec61131::conversion::F_USINT_TO_UINT.
- **Verteilen**: Instance of type iec61499::events::E_DEMUX_4.
- **Strasse**: Instance of type iec61499::events::E_SR.
- **Feld**: Instance of type iec61499::events::E_SR.
- **Stopp**: Instance of type iec61499::events::E_SR.
- **DigitalOutput_Q1_AX**: Instance of type adapter::conversion::unidirectional::AX_BOOL_TO_X.
- **DigitalOutput_Q1**: Instance of type logiBUS::io::DQ::logiBUS_QXA.
  - Parameter QI = TRUE
  - Parameter Output = Output_Q1
- **DigitalOutput_Q2_AX**: Instance of type adapter::conversion::unidirectional::AX_BOOL_TO_X.
- **DigitalOutput_Q2**: Instance of type logiBUS::io::DQ::logiBUS_QXA.
  - Parameter QI = TRUE
  - Parameter Output = Output_Q2
- **DigitalOutput_Q3_AX**: Instance of type adapter::conversion::unidirectional::AX_BOOL_TO_X.
- **DigitalOutput_Q3**: Instance of type logiBUS::io::DQ::logiBUS_QXA.
  - Parameter QI = TRUE
  - Parameter Output = Output_Q3

-----

## Sequence and expected behavior (from the comment in the network)

- Receive the command of the partners (CTIS_LINK_SPLIT, logiBUS_ctis). Counterpart to exercise 182 on the other board.
- RCMD only comes with a checked command (edge, both sides VtActivated). RCommand: 1 road, 2 field, 3 stop. RSlot (watch) = partner 1 or 2.
- E_DEMUX_4 distributes the command, one E_SR each remembers it: Q1 on = road, Q2 on = field, Q3 on = stop.
- SET reports the own state on every change: PumpUp = road, PumpDown = field. The firmware keeps sending the last state every 200 ms, the other side sees it in PumpUp1/PumpDown1.
- After INITO, SET sends VtActivated = TRUE once.

Note: The exercise has not been tested on hardware yet. The description comes from the sub-application and its comment, the behavior is to be read as expected.

-----

## Summary

Exercise Uebung_183_AX demonstrates the modular IEC 61499 architecture in 4diac IDE.
