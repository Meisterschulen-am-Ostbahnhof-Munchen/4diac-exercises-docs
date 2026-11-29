# Uebung_169_AX: Übung zu TPMS_SENSOR: vier Räder mit Sammelalarm

Dieser Artikel beschreibt die 4diac IDE Subapplikation Uebung_169_AX (Übung zu TPMS_SENSOR: vier Räder mit Sammelalarm).

----

![Uebung_169_AX_network](./Uebung_169_AX_network.svg)

## Ziel der Übung

Das Ziel dieser Übung ist die Umsetzung folgender Anforderung: **Übung zu TPMS_SENSOR: vier Räder mit Sammelalarm**

-----

## Beschreibung und Komponenten

Die Übung besteht aus der Subapplikation Uebung_169_AX.SUB, welche die folgende Bausteinstruktur verwendet:

### Verwendete Funktionsbausteine (FBs)

- **Ble**: Instanz des Typs logiBUS::tpms::BLE_MODE.
  - Parameter QI = TRUE
  - Parameter Enable = TRUE
  - Parameter Save = FALSE
- **Zyklus**: Instanz des Typs iec61499::events::E_CYCLE.
  - Parameter DT = T#5s
- **Rad1**: Instanz des Typs logiBUS::tpms::TPMS_SENSOR.
  - Parameter QI = TRUE
  - Parameter ID = '215338'
- **Druck_1**: Instanz des Typs iec61131::conversion::F_UDINT_TO_REAL.
- **Druck_bar_1**: Instanz des Typs iec61131::arithmetic::F_DIV.
  - Parameter IN2 = REAL#100000.0
- **Verloren_1**: Instanz des Typs iec61131::comparison::F_GT.
  - Parameter IN2 = T#60s
- **Alarm_1**: Instanz des Typs iec61131::booleanOperators::OR_BOOL_2.
- **Rad2**: Instanz des Typs logiBUS::tpms::TPMS_SENSOR.
  - Parameter QI = TRUE
  - Parameter ID = '215426'
- **Druck_2**: Instanz des Typs iec61131::conversion::F_UDINT_TO_REAL.
- **Druck_bar_2**: Instanz des Typs iec61131::arithmetic::F_DIV.
  - Parameter IN2 = REAL#100000.0
- **Verloren_2**: Instanz des Typs iec61131::comparison::F_GT.
  - Parameter IN2 = T#60s
- **Alarm_2**: Instanz des Typs iec61131::booleanOperators::OR_BOOL_2.
- **Rad3**: Instanz des Typs logiBUS::tpms::TPMS_SENSOR.
  - Parameter QI = TRUE
  - Parameter ID = '31530B'
- **Druck_3**: Instanz des Typs iec61131::conversion::F_UDINT_TO_REAL.
- **Druck_bar_3**: Instanz des Typs iec61131::arithmetic::F_DIV.
  - Parameter IN2 = REAL#100000.0
- **Verloren_3**: Instanz des Typs iec61131::comparison::F_GT.
  - Parameter IN2 = T#60s
- **Alarm_3**: Instanz des Typs iec61131::booleanOperators::OR_BOOL_2.
- **Rad4**: Instanz des Typs logiBUS::tpms::TPMS_SENSOR.
  - Parameter QI = TRUE
  - Parameter ID = '415BB3'
- **Druck_4**: Instanz des Typs iec61131::conversion::F_UDINT_TO_REAL.
- **Druck_bar_4**: Instanz des Typs iec61131::arithmetic::F_DIV.
  - Parameter IN2 = REAL#100000.0
- **Verloren_4**: Instanz des Typs iec61131::comparison::F_GT.
  - Parameter IN2 = T#60s
- **Alarm_4**: Instanz des Typs iec61131::booleanOperators::OR_BOOL_2.
- **Sammelalarm**: Instanz des Typs iec61131::booleanOperators::OR_BOOL_4.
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

- Vier Räder (TPMS_SENSOR, logiBUS_tpms). Wie Übung 168, aber mit vier Sensoren.
- Die erste Ziffer der ID ist die Radposition: 1 = vorn links (215338), 2 = vorn rechts (215426), 3 = hinten links (31530B), 4 = hinten rechts (415BB3).
- Pro Rad: Druck_bar_n.OUT = Druck in bar, Alarm_n.OUT = Leak oder seit über 60 s kein Paket.
- Q1 an = Sammelalarm, mindestens ein Rad meldet Alarm. Q2 an = BLE scannt. E_CYCLE fragt alle 5 s alle vier Sensoren ab.

Hinweis: Die Übung ist noch nicht auf Hardware getestet. Die Beschreibung stammt aus der Subapplikation und ihrem Kommentar, das Verhalten ist als erwartet zu lesen.

-----

## Zusammenfassung

Die Übung Uebung_169_AX demonstriert die modulare IEC 61499 Architektur in 4diac IDE.
