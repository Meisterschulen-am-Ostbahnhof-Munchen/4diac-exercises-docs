# Uebung_168_AX: Übung zu TPMS_SENSOR: ein Reifendrucksensor

Dieser Artikel beschreibt die 4diac IDE Subapplikation Uebung_168_AX (Übung zu TPMS_SENSOR: ein Reifendrucksensor).

----

![Uebung_168_AX_network](./Uebung_168_AX_network.svg)

## Ziel der Übung

Das Ziel dieser Übung ist die Umsetzung folgender Anforderung: **Übung zu TPMS_SENSOR: ein Reifendrucksensor**

-----

## Beschreibung und Komponenten

Die Übung besteht aus der Subapplikation Uebung_168_AX.SUB, welche die folgende Bausteinstruktur verwendet:

### Verwendete Funktionsbausteine (FBs)

- **Ble**: Instanz des Typs logiBUS::tpms::BLE_MODE.
  - Parameter QI = TRUE
  - Parameter Enable = TRUE
  - Parameter Save = FALSE
- **Zyklus**: Instanz des Typs iec61499::events::E_CYCLE.
  - Parameter DT = T#5s
- **Sensor**: Instanz des Typs logiBUS::tpms::TPMS_SENSOR.
  - Parameter QI = TRUE
  - Parameter ID = '215338'
- **Druck**: Instanz des Typs iec61131::conversion::F_UDINT_TO_REAL.
- **Druck_bar**: Instanz des Typs iec61131::arithmetic::F_DIV.
  - Parameter IN2 = REAL#100000.0
- **Verloren**: Instanz des Typs iec61131::comparison::F_GT.
  - Parameter IN2 = T#60s
- **Alarm**: Instanz des Typs iec61131::booleanOperators::OR_BOOL_2.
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

- Ein Reifendrucksensor (TPMS_SENSOR, BLE_MODE, logiBUS_tpms).
- BLE_MODE schaltet nach INITO das BLE an. TPMS_SENSOR hört auf den Sensor mit der ID vom Aufkleber (hier 215338).
- IND bei jedem Paket des Sensors. E_CYCLE fragt alle 5 s mit REQ nach, damit Age auch ohne Paket weiterläuft.
- Druck_bar.OUT = Druck in bar (Pressure in Pa / 100000). Watch: Temp (°C), Battery (%), RSSI (dBm), Age.
- Q1 an = Alarm: Leak gemeldet oder seit über 60 s kein Paket (verloren). Nicht kürzer als 60 s, Pausen von 40-50 s sind normal.
- Q2 an = BLE scannt. Watch STATUS an Ble und Sensor, dort stehen z. B. 'no license' oder 'BLE is off'.
- Weiter: 169 vier Räder, 176 Sensor anlernen.

Hinweis: Die Übung ist noch nicht auf Hardware getestet. Die Beschreibung stammt aus der Subapplikation und ihrem Kommentar, das Verhalten ist als erwartet zu lesen.

-----

## Zusammenfassung

Die Übung Uebung_168_AX demonstriert die modulare IEC 61499 Architektur in 4diac IDE.
