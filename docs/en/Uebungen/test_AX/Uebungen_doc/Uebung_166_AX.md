# Uebung_166_AX: Übung zu WIFI_AP und WIFI_MODE: eigener Access Point

This article describes the 4diac IDE sub-application Uebung_166_AX (Übung zu WIFI_AP und WIFI_MODE: eigener Access Point).

----

![Uebung_166_AX_network](./Uebung_166_AX_network.svg)

## Objective of the Exercise

The main objective of this exercise is to implement the following requirement: **Übung zu WIFI_AP und WIFI_MODE: eigener Access Point**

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

- Eigener Access Point (WIFI_AP, WIFI_MODE, logiBUS_wifi).
- I1 Klick: WIFI_AP übernimmt SSID 'logiBUS_Uebung', Passwort, Kanal 1 und max. 4 Geräte, danach schaltet WIFI_MODE auf Mode 2 (AP).
- I2 Klick: WLAN aus (Mode 0). INIT schaltet nichts, erst REQ.
- Achtung: Ein Moduswechsel oder DISCONNECT schneidet eine IDE-Verbindung ab, die über dasselbe WLAN läuft.
- Q1 an = mindestens ein Gerät verbunden (Handy mit 'logiBUS_Uebung' verbinden). Watch Status: ApIP, ApClients.
- Passwort leer = offenes Netz, sonst 8..63 Zeichen. Save = TRUE schreibt nach /data/wlan.ini (bleibt nach Neustart), hier bewusst FALSE.

Note: The exercise has not been tested on hardware yet. The description comes from the sub-application and its comment, the behavior is to be read as expected.

-----

## Summary

Exercise Uebung_166_AX demonstrates the modular IEC 61499 architecture in 4diac IDE.
