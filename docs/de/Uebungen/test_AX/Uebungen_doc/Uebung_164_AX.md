# Uebung_164_AX: Übung zu WIFI_STATUS: WLAN-Zustand anzeigen

Dieser Artikel beschreibt die 4diac IDE Subapplikation Uebung_164_AX (Übung zu WIFI_STATUS: WLAN-Zustand anzeigen).

----

![Uebung_164_AX_network](./Uebung_164_AX_network.svg)

## Ziel der Übung

Das Ziel dieser Übung ist die Umsetzung folgender Anforderung: **Übung zu WIFI_STATUS: WLAN-Zustand anzeigen**

-----

## Beschreibung und Komponenten

Die Übung besteht aus der Subapplikation Uebung_164_AX.SUB, welche die folgende Bausteinstruktur verwendet:

### Verwendete Funktionsbausteine (FBs)

- **Status**: Instanz des Typs logiBUS::wifi::WIFI_STATUS.
  - Parameter QI = TRUE
- **DigitalInput_CLK_I1**: Instanz des Typs logiBUS::io::DI::logiBUS_IE.
  - Parameter QI = TRUE
  - Parameter Input = Input_I1
  - Parameter InputEvent = BUTTON_SINGLE_CLICK
- **AP_belegt**: Instanz des Typs iec61131::comparison::F_GT.
  - Parameter IN2 = USINT#0
- **DigitalOutput_Q1_AX**: Instanz des Typs adapter::conversion::unidirectional::AX_BOOL_TO_X.
- **DigitalOutput_Q1**: Instanz des Typs logiBUS::io::DQ::logiBUS_QXA.
  - Parameter QI = TRUE
  - Parameter Output = Output_Q1
- **DigitalOutput_Q2_AX**: Instanz des Typs adapter::conversion::unidirectional::AX_BOOL_TO_X.
- **DigitalOutput_Q2**: Instanz des Typs logiBUS::io::DQ::logiBUS_QXA.
  - Parameter QI = TRUE
  - Parameter Output = Output_Q2

-----

## Ablauf und erwartetes Verhalten (aus dem Kommentar im Netzwerk)

- WLAN-Zustand anzeigen (WIFI_STATUS, logiBUS_wifi).
- IND bei jeder Änderung von Modus, Station, IP, AP-Clients oder Scan. I1 Klick: REQ liest den Stand neu.
- Q1 an = Station verbunden (StaConnected). Q2 an = mindestens ein Gerät am Access Point (ApClients > 0).
- Watch: Mode (0 aus, 1 STA, 2 AP, 3 APSTA), SSID, IP, RSSI (dBm), ApClients, ApIP.
- Weiter: 165 Netze suchen, 166 eigener Access Point, 167 mit einem WLAN verbinden.

Hinweis: Die Übung ist noch nicht auf Hardware getestet. Die Beschreibung stammt aus der Subapplikation und ihrem Kommentar, das Verhalten ist als erwartet zu lesen.

-----

## Zusammenfassung

Die Übung Uebung_164_AX demonstriert die modulare IEC 61499 Architektur in 4diac IDE.
