# Uebung_006a_S2: SR- und T-Flip-Flop mit drei Schaltern (IX + E_R_TRIG, steigende Flanke)

Dieser Artikel beschreibt die 4diac IDE Subapplikation Uebung_006a_S2 (SR- und T-Flip-Flop mit drei Schaltern (IX + E_R_TRIG, steigende Flanke)).

----

![Uebung_006a_S2_network](./Uebung_006a_S2_network.svg)

## Ziel der Übung

Die Eingänge `I1` (`S`), `I2` (`R`) und `I3` (`CLK`) eines `E_T_FF_SR` arbeiten mit einer Flanke statt dem Klick. Eingänge je: `logiBUS_IX` mit `E_R_TRIG` (steigende Flanke).

-----

## Beschreibung und Komponenten

Die Übung besteht aus der Subapplikation Uebung_006a_S2.SUB, welche die folgende Bausteinstruktur verwendet:

### Verwendete Funktionsbausteine (FBs)

- **DigitalOutput_Q1**: Instanz des Typs logiBUS::io::DQ::logiBUS_QX.
  - Parameter QI = TRUE
  - Parameter Output = Output_Q1
- **DigitalInput_S_I1**: Instanz des Typs logiBUS::io::DI::logiBUS_IX.
  - Parameter QI = TRUE
  - Parameter Input = Input_I1
- **TRIG_I1**: Instanz des Typs iec61499::events::E_R_TRIG.
- **DigitalInput_R_I2**: Instanz des Typs logiBUS::io::DI::logiBUS_IX.
  - Parameter QI = TRUE
  - Parameter Input = Input_I2
- **TRIG_I2**: Instanz des Typs iec61499::events::E_R_TRIG.
- **DigitalInput_CLK_I3**: Instanz des Typs logiBUS::io::DI::logiBUS_IX.
  - Parameter QI = TRUE
  - Parameter Input = Input_I3
- **TRIG_I3**: Instanz des Typs iec61499::events::E_R_TRIG.
- **E_T_FF_SR**: Instanz des Typs iec61499::events::E_T_FF_SR.

### Verbindungen

**Ereignisverbindungen**

- `DigitalInput_S_I1.IND` → `TRIG_I1.EI`
- `TRIG_I1.EO` → `E_T_FF_SR.S`
- `DigitalInput_R_I2.IND` → `TRIG_I2.EI`
- `TRIG_I2.EO` → `E_T_FF_SR.R`
- `DigitalInput_CLK_I3.IND` → `TRIG_I3.EI`
- `TRIG_I3.EO` → `E_T_FF_SR.CLK`
- `E_T_FF_SR.EO` → `DigitalOutput_Q1.REQ`

**Datenverbindungen**

- `DigitalInput_S_I1.IN` → `TRIG_I1.QI`
- `DigitalInput_R_I2.IN` → `TRIG_I2.QI`
- `DigitalInput_CLK_I3.IN` → `TRIG_I3.QI`
- `E_T_FF_SR.Q` → `DigitalOutput_Q1.OUT`

-----

## Ablauf und erwartetes Verhalten

- `I1`, `I2` und `I3`: je `logiBUS_IX` mit `E_R_TRIG` (steigende Flanke).
- `I1` setzt mit seiner steigende Flanke `S`, `I2` setzt `R`, `I3` taktet `CLK`.
- Der Ausgang `Q` liegt an `DigitalOutput_Q1`.

Hinweis: Die Übung ist gebaut, aber noch nicht in der IDE und nicht auf Hardware getestet. Die Beschreibung stammt aus der Subapplikation und ihrem Kommentar, das Verhalten ist als erwartet zu lesen.

-----

## Lernziele

- Ein `CLK`-Schalter mit beiden Flanken (S1/S6) toggelt bei jedem Umlegen, wie bei der Wechselschaltung.
- Dazwischen können `S` und `R` den Ausgang fest setzen. Danach passt die Stellung des `CLK`-Schalters nicht mehr zum Ausgang.

## Siehe auch

- [Uebung_006a](Uebung_006a.md): Vorbild mit Klick

-----

## Zusammenfassung

Die Übung Uebung_006a_S2 demonstriert die modulare IEC 61499 Architektur in 4diac IDE.
