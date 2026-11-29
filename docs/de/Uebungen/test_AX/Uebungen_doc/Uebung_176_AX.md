# Uebung_176_AX: Übung zu TPMS_LEARN: Sensor anlernen

Dieser Artikel beschreibt die 4diac IDE Subapplikation Uebung_176_AX (Übung zu TPMS_LEARN: Sensor anlernen).

----

![Uebung_176_AX_network](./Uebung_176_AX_network.svg)

## Ziel der Übung

Das Ziel dieser Übung ist die Umsetzung folgender Anforderung: **Übung zu TPMS_LEARN: Sensor anlernen**

-----

## Beschreibung und Komponenten

Die Übung besteht aus der Subapplikation Uebung_176_AX.SUB, welche die folgende Bausteinstruktur verwendet:

### Verwendete Funktionsbausteine (FBs)

- **Ble**: Instanz des Typs logiBUS::tpms::BLE_MODE.
  - Parameter QI = TRUE
  - Parameter Enable = TRUE
  - Parameter Save = FALSE
- **DigitalInput_CLK_I1**: Instanz des Typs logiBUS::io::DI::logiBUS_IE.
  - Parameter QI = TRUE
  - Parameter Input = Input_I1
  - Parameter InputEvent = BUTTON_SINGLE_CLICK
- **Lernen**: Instanz des Typs logiBUS::tpms::TPMS_LEARN.
  - Parameter QI = TRUE
  - Parameter Seconds = 60
- **DigitalInput_CLK_I2**: Instanz des Typs logiBUS::io::DI::logiBUS_IE.
  - Parameter QI = TRUE
  - Parameter Input = Input_I2
  - Parameter InputEvent = BUTTON_SINGLE_CLICK
- **DigitalInput_CLK_I3**: Instanz des Typs logiBUS::io::DI::logiBUS_IE.
  - Parameter QI = TRUE
  - Parameter Input = Input_I3
  - Parameter InputEvent = BUTTON_SINGLE_CLICK
- **Nummer**: Instanz des Typs iec61499::events::E_CTU.
  - Parameter PV = UINT#255
- **Nr_USINT**: Instanz des Typs iec61131::conversion::F_UINT_TO_USINT.
- **Gefunden**: Instanz des Typs iec61131::comparison::F_GT.
  - Parameter IN2 = USINT#0
- **Laeuft**: Instanz des Typs iec61131::comparison::F_GT.
  - Parameter IN2 = UINT#0
- **Druck**: Instanz des Typs iec61131::conversion::F_UDINT_TO_REAL.
- **Druck_bar**: Instanz des Typs iec61131::arithmetic::F_DIV.
  - Parameter IN2 = REAL#100000.0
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

- Sensor anlernen (TPMS_LEARN, logiBUS_tpms).
- I1 Klick: REQ startet das Anlernen für Seconds = 60 s. Q2 an = Anlernen läuft (Remaining > 0).
- IND bei jedem neuen, unbekannten Sensor: Count, dazu ID, Pressure, Battery und RSSI des neuesten Sensors. Q1 an = mindestens ein Sensor gefunden.
- I2 Klick: nächster Sensor (Index 1, 2, ...), I3 Klick: zurück auf Index 0 (zuerst gesehen). GET antwortet mit CNF.
- Druck_bar.OUT = Druck in bar. Die angezeigte ID dann in Übung 168 bei TPMS_SENSOR eintragen.

Hinweis: Die Übung ist noch nicht auf Hardware getestet. Die Beschreibung stammt aus der Subapplikation und ihrem Kommentar, das Verhalten ist als erwartet zu lesen.

-----

## Zusammenfassung

Die Übung Uebung_176_AX demonstriert die modulare IEC 61499 Architektur in 4diac IDE.
