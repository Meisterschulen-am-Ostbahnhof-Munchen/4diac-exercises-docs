# Uebung_167_AX: Übung zu WIFI_STA: mit einem WLAN verbinden

This article describes the 4diac IDE sub-application Uebung_167_AX (Übung zu WIFI_STA: mit einem WLAN verbinden).

----

![Uebung_167_AX_network](./Uebung_167_AX_network.svg)

## Objective of the Exercise

The main objective of this exercise is to implement the following requirement: **Übung zu WIFI_STA: mit einem WLAN verbinden**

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

- Mit einem WLAN verbinden (WIFI_STA, WIFI_MODE, logiBUS_wifi).
- Vorher SSID und Password am Baustein Station auf das eigene Netz setzen.
- I1 Klick: WIFI_MODE schaltet auf Mode 3 (AP + Station, der Access Point bleibt), dann CONNECT. Q1 an = verbunden und IP erhalten.
- Wiederverbinden läuft endlos (Pause 5 s bis 60 s). I2 Klick: DISCONNECT, danach verbindet die Station nicht mehr von selbst.
- QO = TRUE bei CNF heißt nur: Auftrag angenommen. Ob die Verbindung steht, melden erst IND, Connected und IP.
- CONNECT braucht Mode 1 oder 3. Bei Mode 0 oder 2 zeigt STATUS 'station off'.
- Watch: STATUS (auch Abbruchgrund), IP. Save = TRUE merkt SSID und Passwort in /data/wlan.ini.
- Achtung: Ein Moduswechsel oder DISCONNECT schneidet eine IDE-Verbindung ab, die über dasselbe WLAN läuft.

Note: The exercise has not been tested on hardware yet. The description comes from the sub-application and its comment, the behavior is to be read as expected.

-----

## Summary

Exercise Uebung_167_AX demonstrates the modular IEC 61499 architecture in 4diac IDE.
