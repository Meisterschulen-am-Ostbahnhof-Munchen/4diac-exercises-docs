# Uebung_166_AX: Exercise on WIFI_AP and WIFI_MODE: own access point

This article describes the 4diac IDE sub-application Uebung_166_AX (Exercise on WIFI_AP and WIFI_MODE: own access point).

----

![Uebung_166_AX_network](./Uebung_166_AX_network.svg)

## Objective of the Exercise

The main objective of this exercise is to implement the following requirement: **Exercise on WIFI_AP and WIFI_MODE: own access point**

-----

## Description and Components

The exercise consists of the sub-application Uebung_166_AX.SUB, which uses the following function block structure:

### Instantiated Function Blocks (FBs)

- **DigitalInput_CLK_I1**: Instance of type logiBUS::io::DI::logiBUS_IE.
  - Parameter QI = TRUE
  - Parameter Input = Input_I1
  - Parameter InputEvent = BUTTON_SINGLE_CLICK
- **AccessPoint**: Instance of type logiBUS::wifi::WIFI_AP.
  - Parameter QI = TRUE
  - Parameter SSID = 'logiBUS_Uebung'
  - Parameter Password = 'logibus2026'
  - Parameter Channel = 1
  - Parameter MaxClients = 4
  - Parameter Save = FALSE
- **Modus_AP**: Instance of type logiBUS::wifi::WIFI_MODE.
  - Parameter QI = TRUE
  - Parameter Mode = 2
  - Parameter Save = FALSE
- **DigitalInput_CLK_I2**: Instance of type logiBUS::io::DI::logiBUS_IE.
  - Parameter QI = TRUE
  - Parameter Input = Input_I2
  - Parameter InputEvent = BUTTON_SINGLE_CLICK
- **Modus_Aus**: Instance of type logiBUS::wifi::WIFI_MODE.
  - Parameter QI = TRUE
  - Parameter Mode = 0
  - Parameter Save = FALSE
- **Status**: Instance of type logiBUS::wifi::WIFI_STATUS.
  - Parameter QI = TRUE
- **AP_belegt**: Instance of type iec61131::comparison::F_GT.
  - Parameter IN2 = USINT#0
- **DigitalOutput_Q1_AX**: Instance of type adapter::conversion::unidirectional::AX_BOOL_TO_X.
- **DigitalOutput_Q1**: Instance of type logiBUS::io::DQ::logiBUS_QXA.
  - Parameter QI = TRUE
  - Parameter Output = Output_Q1

-----

## Sequence and expected behavior (from the comment in the network)

- Own access point (WIFI_AP, WIFI_MODE, logiBUS_wifi).
- I1 click: WIFI_AP takes over SSID 'logiBUS_Uebung', password, channel 1 and max. 4 devices, then WIFI_MODE switches to mode 2 (AP).
- I2 click: WiFi off (mode 0). INIT switches nothing, only REQ does.
- Caution: A mode change or DISCONNECT cuts off an IDE connection that runs over the same WiFi.
- Q1 on = at least one device connected (connect a phone to 'logiBUS_Uebung'). Watch Status: ApIP, ApClients.
- Empty password = open network, otherwise 8..63 characters. Save = TRUE writes to /data/wlan.ini (stays after a restart), deliberately FALSE here.

Note: The exercise has not been tested on hardware yet. The description comes from the sub-application and its comment, the behavior is to be read as expected.

-----

## Summary

Exercise Uebung_166_AX demonstrates the modular IEC 61499 architecture in 4diac IDE.
