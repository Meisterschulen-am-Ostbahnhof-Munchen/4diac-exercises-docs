# Uebung_165_AX: Übung zu WIFI_SCAN: WLAN-Netze suchen

Dieser Artikel beschreibt die 4diac IDE Subapplikation Uebung_165_AX (Übung zu WIFI_SCAN: WLAN-Netze suchen).

----

![Uebung_165_AX_network](./Uebung_165_AX_network.svg)

## Ziel der Übung

Das Ziel dieser Übung ist die Umsetzung folgender Anforderung: **Übung zu WIFI_SCAN: WLAN-Netze suchen**

-----

## Beschreibung und Komponenten

Die Übung besteht aus der Subapplikation Uebung_165_AX.SUB, welche die folgende Bausteinstruktur verwendet:

### Verwendete Funktionsbausteine (FBs)

- **DigitalInput_CLK_I1**: Instanz des Typs logiBUS::io::DI::logiBUS_IE.
  - Parameter QI = TRUE
  - Parameter Input = Input_I1
  - Parameter InputEvent = BUTTON_SINGLE_CLICK
- **Scan**: Instanz des Typs logiBUS::wifi::WIFI_SCAN.
  - Parameter QI = TRUE
- **DigitalInput_CLK_I2**: Instanz des Typs logiBUS::io::DI::logiBUS_IE.
  - Parameter QI = TRUE
  - Parameter Input = Input_I2
  - Parameter InputEvent = BUTTON_SINGLE_CLICK
- **DigitalInput_CLK_I3**: Instanz des Typs logiBUS::io::DI::logiBUS_IE.
  - Parameter QI = TRUE
  - Parameter Input = Input_I3
  - Parameter InputEvent = BUTTON_SINGLE_CLICK
- **Treffer**: Instanz des Typs iec61499::events::E_CTU.
  - Parameter PV = UINT#65535
- **Gefunden**: Instanz des Typs iec61131::comparison::F_GT.
  - Parameter IN2 = UINT#0
- **DigitalOutput_Q1_AX**: Instanz des Typs adapter::conversion::unidirectional::AX_BOOL_TO_X.
- **DigitalOutput_Q1**: Instanz des Typs logiBUS::io::DQ::logiBUS_QXA.
  - Parameter QI = TRUE
  - Parameter Output = Output_Q1

-----

## Ablauf und erwartetes Verhalten (aus dem Kommentar im Netzwerk)

- WLAN-Netze suchen (WIFI_SCAN, logiBUS_wifi).
- I1 Klick: REQ startet den Scan, CNF meldet 'scan started'. Ist der Scan fertig, kommt IND mit Count und dem stärksten Netz.
- Q1 an = mindestens ein Netz gefunden.
- I2 Klick: nächster Treffer (Index 1, 2, ...). I3 Klick: zurück auf Index 0 (stärkstes Netz). GET antwortet mit CNF.
- Watch: Count, SSID, RSSI (dBm), Channel, Auth (wifi_auth_mode_t, 0 = offen).

Hinweis: Die Übung ist noch nicht auf Hardware getestet. Die Beschreibung stammt aus der Subapplikation und ihrem Kommentar, das Verhalten ist als erwartet zu lesen.

-----

## Zusammenfassung

Die Übung Uebung_165_AX demonstriert die modulare IEC 61499 Architektur in 4diac IDE.
