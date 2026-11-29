# Uebung_181_AX: Exercise on CTIS_LINK: show the CTIS partners

This article describes the 4diac IDE sub-application Uebung_181_AX (Exercise on CTIS_LINK: show the CTIS partners).

----

![Uebung_181_AX_network](./Uebung_181_AX_network.svg)

## Objective of the Exercise

The main objective of this exercise is to implement the following requirement: **Exercise on CTIS_LINK: show the CTIS partners**

-----

## Description and Components

The exercise consists of the sub-application Uebung_181_AX.SUB, which uses the following function block structure:

### Instantiated Function Blocks (FBs)

- **Link**: Instance of type logiBUS::ctis::CTIS_LINK.
  - Parameter QI = TRUE
- **Split**: Instance of type logiBUS::ctis::CTIS_LINK_SPLIT.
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

- Show the CTIS partners (CTIS_LINK, CTIS_LINK_SPLIT, logiBUS_ctis).
- CTIS_LINK connects the firmware through the adapter CTIS to CTIS_LINK_SPLIT, where every signal is a pin of its own.
- Q3 on = ctis_link ready (Link.QO). With QO = FALSE the reason is in STATUS, e.g. 'disabled ([ctis_link] enabled = 1 in functionalities.ini)'.
- PEER on every change: Q1 on = partner 1 is sending, Q2 on = partner 2 is sending (timeout 600 ms).
- Watch: SA1/SA2 (address, 255 = never seen), DevClass1/DevClass2 (1 tractor, 11 trailer, 13 CompCon). A partner keeps its slot even after an address change.
- Next: 182 send a command, 183 receive a command, 184 compressor.

Note: The exercise has not been tested on hardware yet. The description comes from the sub-application and its comment, the behavior is to be read as expected.

-----

## Summary

Exercise Uebung_181_AX demonstrates the modular IEC 61499 architecture in 4diac IDE.
