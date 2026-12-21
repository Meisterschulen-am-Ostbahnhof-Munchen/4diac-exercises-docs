# Uebung_006_S1: SR-Flip-Flop mit zwei Schaltern (IX + E_RF_TRIG, beide Flanken)

Dieser Artikel beschreibt die 4diac IDE Subapplikation Uebung_006_S1 (SR-Flip-Flop mit zwei Schaltern (IX + E_RF_TRIG, beide Flanken)).

----

![Uebung_006_S1_network](./Uebung_006_S1_network.svg)

## Ziel der Übung

START (`I1`) und STOP (`I2`) setzen und löschen ein SR-Flip-Flop mit einer Flanke statt dem Klick. Eingänge je: `logiBUS_IX` mit `E_RF_TRIG` (steigende und fallende Flanke).

-----

## Beschreibung und Komponenten

Die Übung besteht aus der Subapplikation Uebung_006_S1.SUB, welche die folgende Bausteinstruktur verwendet:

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
- **STOP_TRIG**: Instanz des Typs iec61499::events::E_RF_TRIG.
- **E_SR**: Instanz des Typs iec61499::events::E_SR.

### Verbindungen

**Ereignisverbindungen**

- `START.IND` → `START_TRIG.EI`
- `START_TRIG.ER` → `E_SR.S`
- `START_TRIG.EF` → `E_SR.S`
- `STOP.IND` → `STOP_TRIG.EI`
- `STOP_TRIG.ER` → `E_SR.R`
- `STOP_TRIG.EF` → `E_SR.R`
- `E_SR.EO` → `DigitalOutput_Q1.REQ`

**Datenverbindungen**

- `START.IN` → `START_TRIG.QI`
- `STOP.IN` → `STOP_TRIG.QI`
- `E_SR.Q` → `DigitalOutput_Q1.OUT`

-----

## Ablauf und erwartetes Verhalten

- `START` an `I1` und `STOP` an `I2`: je `logiBUS_IX` mit `E_RF_TRIG` (steigende und fallende Flanke).
- Die steigende und fallende Flanke von `START` setzt `S`, die von `STOP` setzt `R` des `E_SR`.
- Der Ausgang `Q` liegt an `DigitalOutput_Q1`.

Hinweis: Die Übung ist gebaut, aber noch nicht in der IDE und nicht auf Hardware getestet. Die Beschreibung stammt aus der Subapplikation und ihrem Kommentar, das Verhalten ist als erwartet zu lesen.

-----

## Lernziele

- Mit Schaltern setzt schon das Einschalten (S2/S4), das Ausschalten (S3/S5) oder beides (S1/S6).
- Bei S1 und S6 setzt auch das Ausschalten von `START`. Ist schon gesetzt, ändert das nichts mehr.

## Siehe auch

- [Uebung_006](Uebung_006.md): Vorbild mit Klick

-----

## Zusammenfassung

Die Übung Uebung_006_S1 demonstriert die modulare IEC 61499 Architektur in 4diac IDE.
