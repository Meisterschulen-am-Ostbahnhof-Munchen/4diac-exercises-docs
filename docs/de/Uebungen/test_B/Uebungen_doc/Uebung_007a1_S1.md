# Uebung_007a1_S1: Blinker läuft, solange der Schalter ein ist (IX + E_RF_TRIG)

Dieser Artikel beschreibt die 4diac IDE Subapplikation Uebung_007a1_S1 (Blinker läuft, solange der Schalter ein ist (IX + E_RF_TRIG)).

----

![Uebung_007a1_S1_network](./Uebung_007a1_S1_network.svg)

## Ziel der Übung

Ein Blinker mit `E_CYCLE` läuft, solange der Schalter an `I1` ein ist. Ausschalten stoppt ihn und schaltet den Ausgang aus.

-----

## Beschreibung und Komponenten

Die Übung besteht aus der Subapplikation Uebung_007a1_S1.SUB, welche die folgende Bausteinstruktur verwendet:

### Verwendete Funktionsbausteine (FBs)

- **DigitalOutput_Q1**: Instanz des Typs logiBUS::io::DQ::logiBUS_QX.
  - Parameter QI = TRUE
  - Parameter Output = Output_Q1
- **E_CYCLE**: Instanz des Typs iec61499::events::E_CYCLE.
  - Parameter DT = T#1s
- **E_T_FF_SR**: Instanz des Typs iec61499::events::E_T_FF_SR.
- **Schalter_I1**: Instanz des Typs logiBUS::io::DI::logiBUS_IX.
  - Parameter QI = TRUE
  - Parameter Input = Input_I1
- **Schalter_TRIG**: Instanz des Typs iec61499::events::E_RF_TRIG.

### Verbindungen

**Ereignisverbindungen**

- `E_CYCLE.EO` → `E_T_FF_SR.CLK`
- `E_T_FF_SR.EO` → `DigitalOutput_Q1.REQ`
- `Schalter_I1.IND` → `Schalter_TRIG.EI`
- `Schalter_TRIG.ER` → `E_CYCLE.START`
- `Schalter_TRIG.EF` → `E_CYCLE.STOP`
- `Schalter_TRIG.EF` → `E_T_FF_SR.R`

**Datenverbindungen**

- `E_T_FF_SR.Q` → `DigitalOutput_Q1.OUT`
- `Schalter_I1.IN` → `Schalter_TRIG.QI`

-----

## Ablauf und erwartetes Verhalten

- Eingang `I1`: `logiBUS_IX` mit `E_RF_TRIG`.
- Die steigende Flanke startet `E_CYCLE` (`START`). Die fallende Flanke stoppt ihn (`STOP`) und setzt das `E_T_FF_SR` zurück (`R`).
- `E_CYCLE` taktet `CLK` des `E_T_FF_SR`, `Q` liegt an `DigitalOutput_Q1`.

Hinweis: Die Übung ist gebaut, aber noch nicht in der IDE und nicht auf Hardware getestet. Die Beschreibung stammt aus der Subapplikation und ihrem Kommentar, das Verhalten ist als erwartet zu lesen.

-----

## Lernziele

- Das `E_T_FF_SR` statt `E_T_FF` sorgt dafür, dass der Ausgang beim Ausschalten sicher aus ist, auch wenn der Blinker gerade an war.

## Siehe auch

- [Uebung_007a1](Uebung_007a1.md): Vorbild mit Taster

-----

## Zusammenfassung

Die Übung Uebung_007a1_S1 demonstriert die modulare IEC 61499 Architektur in 4diac IDE.
