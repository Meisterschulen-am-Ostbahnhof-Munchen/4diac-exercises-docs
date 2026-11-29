# Uebung_182_AX: Exercise on CTIS_LINK: send a command to the partners

This article describes the 4diac IDE sub-application Uebung_182_AX (Exercise on CTIS_LINK: send a command to the partners).

----

![Uebung_182_AX_network](./Uebung_182_AX_network.svg)

## Objective of the Exercise

The main objective of this exercise is to implement the following requirement: **Exercise on CTIS_LINK: send a command to the partners**

-----

## Description and Components

The exercise consists of the sub-application Uebung_182_AX.SUB, which uses the following function block structure:

### Instantiated Function Blocks (FBs)

- **Link**: Instance of type logiBUS::ctis::CTIS_LINK.
  - Parameter QI = TRUE
- **Split**: Instance of type logiBUS::ctis::CTIS_LINK_SPLIT.
  - Parameter Compressor = FALSE
  - Parameter PumpUp = FALSE
  - Parameter PumpDown = FALSE
  - Parameter DiagPage = FALSE
  - Parameter VtActivated = TRUE
- **DigitalInput_CLK_I1**: Instance of type logiBUS::io::DI::logiBUS_IE.
  - Parameter QI = TRUE
  - Parameter Input = Input_I1
  - Parameter InputEvent = BUTTON_SINGLE_CLICK
- **DigitalInput_CLK_I2**: Instance of type logiBUS::io::DI::logiBUS_IE.
  - Parameter QI = TRUE
  - Parameter Input = Input_I2
  - Parameter InputEvent = BUTTON_SINGLE_CLICK
- **DigitalInput_CLK_I3**: Instance of type logiBUS::io::DI::logiBUS_IE.
  - Parameter QI = TRUE
  - Parameter Input = Input_I3
  - Parameter InputEvent = BUTTON_SINGLE_CLICK
- **Befehl**: Instance of type iec61499::events::E_MUX_4.
- **Command**: Instance of type iec61131::conversion::F_UINT_TO_USINT.
- **DigitalOutput_Q1_AX**: Instance of type adapter::conversion::unidirectional::AX_BOOL_TO_X.
- **DigitalOutput_Q1**: Instance of type logiBUS::io::DQ::logiBUS_QXA.
  - Parameter QI = TRUE
  - Parameter Output = Output_Q1

-----

## Sequence and expected behavior (from the comment in the network)

- Send a command to the partners (CTIS_LINK_SPLIT, logiBUS_ctis).
- After INITO, SET sends the own state once with VtActivated = TRUE. Without it the other side accepts no commands: commands only pass if BOTH sides have VtActivated.
- I1 click: road (Command 1), I2: field (2), I3: stop (3). E_MUX_4 delivers the number as K, every click sends a CMD.
- A command goes out as a pulse in one message (clock 200 ms). If a new command arrives before sending, it replaces the old one.
- Q1 on = partner 1 online. Load exercise 183 on the other board, where the command arrives as RCMD.

Note: The exercise has not been tested on hardware yet. The description comes from the sub-application and its comment, the behavior is to be read as expected.

-----

## Summary

Exercise Uebung_182_AX demonstrates the modular IEC 61499 architecture in 4diac IDE.
