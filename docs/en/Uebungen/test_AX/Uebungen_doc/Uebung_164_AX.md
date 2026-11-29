# Uebung_164_AX: Übung zu WIFI_STATUS: WLAN-Zustand anzeigen

This article describes the 4diac IDE sub-application Uebung_164_AX (Übung zu WIFI_STATUS: WLAN-Zustand anzeigen).

----

![Uebung_164_AX_network](./Uebung_164_AX_network.svg)

## Objective of the Exercise

The main objective of this exercise is to implement the following requirement: **Übung zu WIFI_STATUS: WLAN-Zustand anzeigen**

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

- WLAN-Zustand anzeigen (WIFI_STATUS, logiBUS_wifi).
- IND bei jeder Änderung von Modus, Station, IP, AP-Clients oder Scan. I1 Klick: REQ liest den Stand neu.
- Q1 an = Station verbunden (StaConnected). Q2 an = mindestens ein Gerät am Access Point (ApClients > 0).
- Watch: Mode (0 aus, 1 STA, 2 AP, 3 APSTA), SSID, IP, RSSI (dBm), ApClients, ApIP.
- Weiter: 165 Netze suchen, 166 eigener Access Point, 167 mit einem WLAN verbinden.

Note: The exercise has not been tested on hardware yet. The description comes from the sub-application and its comment, the behavior is to be read as expected.

-----

## Summary

Exercise Uebung_164_AX demonstrates the modular IEC 61499 architecture in 4diac IDE.
