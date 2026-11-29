# Uebung_164_AX: Exercise on WIFI_STATUS: show the WiFi state

This article describes the 4diac IDE sub-application Uebung_164_AX (Exercise on WIFI_STATUS: show the WiFi state).

----

![Uebung_164_AX_network](./Uebung_164_AX_network.svg)

## Objective of the Exercise

The main objective of this exercise is to implement the following requirement: **Exercise on WIFI_STATUS: show the WiFi state**

-----

## Description and Components

The exercise consists of the sub-application Uebung_164_AX.SUB, which uses the following function block structure:

### Instantiated Function Blocks (FBs)

- **Status**: Instance of type logiBUS::wifi::WIFI_STATUS.
  - Parameter QI = TRUE
- **DigitalInput_CLK_I1**: Instance of type logiBUS::io::DI::logiBUS_IE.
  - Parameter QI = TRUE
  - Parameter Input = Input_I1
  - Parameter InputEvent = BUTTON_SINGLE_CLICK
- **AP_belegt**: Instance of type iec61131::comparison::F_GT.
  - Parameter IN2 = USINT#0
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

- Show the WiFi state (WIFI_STATUS, logiBUS_wifi).
- IND on every change of mode, station, IP, AP clients or scan. I1 click: REQ reads the state again.
- Q1 on = station connected (StaConnected). Q2 on = at least one device at the access point (ApClients > 0).
- Watch: Mode (0 off, 1 STA, 2 AP, 3 APSTA), SSID, IP, RSSI (dBm), ApClients, ApIP.
- Next: 165 search networks, 166 own access point, 167 connect to a WiFi.

Note: The exercise has not been tested on hardware yet. The description comes from the sub-application and its comment, the behavior is to be read as expected.

-----

## Summary

Exercise Uebung_164_AX demonstrates the modular IEC 61499 architecture in 4diac IDE.
