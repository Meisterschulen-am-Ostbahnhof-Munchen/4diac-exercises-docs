# Uebung_167_AX: Exercise on WIFI_STA: connect to a WiFi

This article describes the 4diac IDE sub-application Uebung_167_AX (Exercise on WIFI_STA: connect to a WiFi).

----

![Uebung_167_AX_network](./Uebung_167_AX_network.svg)

## Objective of the Exercise

The main objective of this exercise is to implement the following requirement: **Exercise on WIFI_STA: connect to a WiFi**

-----

## Description and Components

The exercise consists of the sub-application Uebung_167_AX.SUB, which uses the following function block structure:

### Instantiated Function Blocks (FBs)

- **DigitalInput_CLK_I1**: Instance of type logiBUS::io::DI::logiBUS_IE.
  - Parameter QI = TRUE
  - Parameter Input = Input_I1
  - Parameter InputEvent = BUTTON_SINGLE_CLICK
- **Modus_APSTA**: Instance of type logiBUS::wifi::WIFI_MODE.
  - Parameter QI = TRUE
  - Parameter Mode = 3
  - Parameter Save = FALSE
- **Station**: Instance of type logiBUS::wifi::WIFI_STA.
  - Parameter QI = TRUE
  - Parameter SSID = 'MeinWLAN'
  - Parameter Password = 'MeinPasswort'
  - Parameter Save = FALSE
- **DigitalInput_CLK_I2**: Instance of type logiBUS::io::DI::logiBUS_IE.
  - Parameter QI = TRUE
  - Parameter Input = Input_I2
  - Parameter InputEvent = BUTTON_SINGLE_CLICK
- **DigitalOutput_Q1_AX**: Instance of type adapter::conversion::unidirectional::AX_BOOL_TO_X.
- **DigitalOutput_Q1**: Instance of type logiBUS::io::DQ::logiBUS_QXA.
  - Parameter QI = TRUE
  - Parameter Output = Output_Q1

-----

## Sequence and expected behavior (from the comment in the network)

- Connect to a WiFi (WIFI_STA, WIFI_MODE, logiBUS_wifi).
- First set SSID and Password at the Station block to your own network.
- I1 click: WIFI_MODE switches to mode 3 (AP + station, the access point stays), then CONNECT. Q1 on = connected and IP received.
- Reconnecting runs endlessly (pause 5 s to 60 s). I2 click: DISCONNECT, afterwards the station no longer connects by itself.
- QO = TRUE at CNF only means: request accepted. Whether the connection is up is only reported by IND, Connected and IP.
- CONNECT needs mode 1 or 3. With mode 0 or 2, STATUS shows 'station off'.
- Watch: STATUS (also the reason for an abort), IP. Save = TRUE stores SSID and password in /data/wlan.ini.
- Caution: A mode change or DISCONNECT cuts off an IDE connection that runs over the same WiFi.

Note: The exercise has not been tested on hardware yet. The description comes from the sub-application and its comment, the behavior is to be read as expected.

-----

## Summary

Exercise Uebung_167_AX demonstrates the modular IEC 61499 architecture in 4diac IDE.
