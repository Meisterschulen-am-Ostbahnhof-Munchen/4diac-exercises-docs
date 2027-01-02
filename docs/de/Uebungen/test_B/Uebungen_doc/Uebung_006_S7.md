# Uebung_006_S7: SR-Flip-Flop mit Schalter, fallende Flanke setzt zurück (IX + E_RF_TRIG, mit STOP)

Dieser Artikel beschreibt die 4diac IDE Subapplikation Uebung_006_S7 (SR-Flip-Flop mit Schalter, fallende Flanke setzt zurück (IX + E_RF_TRIG, mit STOP)).

----

![Uebung_006_S7_network](./Uebung_006_S7_network.svg)

## Ziel der Übung

Ein Schalter an `I1`: Die steigende Flanke setzt, die fallende setzt immer zurück. Der Ausgang folgt damit dem Schalter. Zusätzlich setzt ein `STOP` an `I2` zurück.

-----

## Beschreibung und Komponenten

Die Übung besteht aus der Subapplikation Uebung_006_S7.SUB, welche die folgende Bausteinstruktur verwendet:

### Verwendete Funktionsbausteine (FBs)

- **DigitalOutput_Q1**: Instanz des Typs logiBUS::io::DQ::logiBUS_QX.
  - Parameter QI = TRUE
  - Parameter Output = Output_Q1
- **START**: Instanz des Typs logiBUS::io::DI::logiBUS_IX.
  - Parameter QI = TRUE
  - Parameter Input = Input_I1
- **START_TRIG**: Instanz des Typs iec61499::events::E_RF_TRIG.
- **STOP**: Instanz des Typs logiBUS::io::DI::logiBUS_IX.
  - Parameter QI = TRUE
  - Parameter Input = Input_I2
- **STOP_TRIG**: Instanz des Typs iec61499::events::E_R_TRIG.
- **E_SR**: Instanz des Typs iec61499::events::E_SR.

### Verbindungen

**Ereignisverbindungen**

- `START.IND` → `START_TRIG.EI`
- `START_TRIG.ER` → `E_SR.S`
- `START_TRIG.EF` → `E_SR.R`
- `STOP.IND` → `STOP_TRIG.EI`
- `STOP_TRIG.EO` → `E_SR.R`
- `E_SR.EO` → `DigitalOutput_Q1.REQ`

**Datenverbindungen**

- `START.IN` → `START_TRIG.QI`
- `STOP.IN` → `STOP_TRIG.QI`
- `E_SR.Q` → `DigitalOutput_Q1.OUT`

-----

## Ablauf und erwartetes Verhalten

- Eingang `I1`: `logiBUS_IX` mit `E_RF_TRIG` (steigende und fallende Flanke).
- Die steigende Flanke setzt `S` des `E_SR`, die fallende setzt `R`. `STOP` an `I2` setzt ebenfalls `R` (steigende Flanke).
- Der Ausgang `Q` liegt an `DigitalOutput_Q1`.

Hinweis: Die Übung ist gebaut, aber noch nicht in der IDE und nicht auf Hardware getestet. Die Beschreibung stammt aus der Subapplikation und ihrem Kommentar, das Verhalten ist als erwartet zu lesen.

-----

## Lernziele

- Erst „steigend setzt, fallend setzt zurück“ macht aus dem SR-Flip-Flop eine Schalter-Auswertung.
- Für einen reinen Schalter braucht man das Flip-Flop nicht (vgl. `Uebung_001`). Es lohnt sich erst, wenn ein zweiter Befehl wie `STOP` dazukommt. Das zeigt der Vergleich von S7/S8 mit S9/S10.

## Siehe auch

- [Uebung_006](Uebung_006.md): Vorbild mit Klick
- [Uebung_001](Uebung_001.md): Pegel direkt auf den Ausgang

-----

## Zusammenfassung

Die Übung Uebung_006_S7 demonstriert die modulare IEC 61499 Architektur in 4diac IDE.
