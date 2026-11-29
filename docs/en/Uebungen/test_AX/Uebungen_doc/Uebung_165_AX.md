# Uebung_165_AX: Übung zu WIFI_SCAN: WLAN-Netze suchen

This article describes the 4diac IDE sub-application Uebung_165_AX (Übung zu WIFI_SCAN: WLAN-Netze suchen).

----

![Uebung_165_AX_network](./Uebung_165_AX_network.svg)

## Objective of the Exercise

The main objective of this exercise is to implement the following requirement: **Übung zu WIFI_SCAN: WLAN-Netze suchen**

-----

## Description and Components

The exercise consists of the sub-application Uebung_165_AX.SUB, which uses the following function block structure:

### Instantiated Function Blocks (FBs)

- **DigitalInput_CLK_I1**: Instance of type logiBUS::io::DI::logiBUS_IE.
  - Parameter QI = TRUE
  - Parameter Input = Input_I1
  - Parameter InputEvent = BUTTON_SINGLE_CLICK
- **Scan**: Instance of type logiBUS::wifi::WIFI_SCAN.
  - Parameter QI = TRUE
- **DigitalInput_CLK_I2**: Instance of type logiBUS::io::DI::logiBUS_IE.
  - Parameter QI = TRUE
  - Parameter Input = Input_I2
  - Parameter InputEvent = BUTTON_SINGLE_CLICK
- **DigitalInput_CLK_I3**: Instance of type logiBUS::io::DI::logiBUS_IE.
  - Parameter QI = TRUE
  - Parameter Input = Input_I3
  - Parameter InputEvent = BUTTON_SINGLE_CLICK
- **Treffer**: Instance of type iec61499::events::E_CTU.
  - Parameter PV = UINT#65535
- **Gefunden**: Instance of type iec61131::comparison::F_GT.
  - Parameter IN2 = UINT#0
- **DigitalOutput_Q1_AX**: Instance of type adapter::conversion::unidirectional::AX_BOOL_TO_X.
- **DigitalOutput_Q1**: Instance of type logiBUS::io::DQ::logiBUS_QXA.
  - Parameter QI = TRUE
  - Parameter Output = Output_Q1

-----

## Sequence and expected behavior (from the comment in the network)

- WLAN-Netze suchen (WIFI_SCAN, logiBUS_wifi).
- I1 Klick: REQ startet den Scan, CNF meldet 'scan started'. Ist der Scan fertig, kommt IND mit Count und dem stärksten Netz.
- Q1 an = mindestens ein Netz gefunden.
- I2 Klick: nächster Treffer (Index 1, 2, ...). I3 Klick: zurück auf Index 0 (stärkstes Netz). GET antwortet mit CNF.
- Watch: Count, SSID, RSSI (dBm), Channel, Auth (wifi_auth_mode_t, 0 = offen).

Note: The exercise has not been tested on hardware yet. The description comes from the sub-application and its comment, the behavior is to be read as expected.

-----

## Summary

Exercise Uebung_165_AX demonstrates the modular IEC 61499 architecture in 4diac IDE.
