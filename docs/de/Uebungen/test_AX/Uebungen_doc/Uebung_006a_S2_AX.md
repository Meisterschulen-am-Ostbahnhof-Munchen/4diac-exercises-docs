# Uebung_006a_S2_AX: SR- und T-Flip-Flop mit drei Schaltern (IX + E_R_TRIG, steigende Flanke)

Dieser Artikel beschreibt die 4diac IDE Subapplikation Uebung_006a_S2_AX (SR- und T-Flip-Flop mit drei Schaltern (IX + E_R_TRIG, steigende Flanke)).

----

![Uebung_006a_S2_AX_network](./Uebung_006a_S2_AX_network.svg)

## Ziel der Übung

Die Eingänge `I1` (`S`), `I2` (`R`) und `I3` (`CLK`) eines `E_T_FF_SR` arbeiten mit einer Flanke statt dem Klick. Eingänge je: `logiBUS_IX` mit `E_R_TRIG` (steigende Flanke).

-----

## Beschreibung und Komponenten

Die Übung besteht aus der Subapplikation Uebung_006a_S2_AX.SUB, welche die folgende Bausteinstruktur verwendet:

### Verwendete Funktionsbausteine (FBs)

- **DigitalOutput_Q1**: Instanz des Typs logiBUS::io::DQ::logiBUS_QXA.
  - Parameter QI = TRUE
  - Parameter Output = Output_Q1
- **DigitalInput_S_I1**: Instanz des Typs logiBUS::io::DI::logiBUS_IXA.
  - Parameter QI = TRUE
  - Parameter Input = Input_I1
- **TRIG_I1**: Instanz des Typs adapter::events::unidirectional::AX_R_TRIG.
- **DigitalInput_R_I2**: Instanz des Typs logiBUS::io::DI::logiBUS_IXA.
  - Parameter QI = TRUE
  - Parameter Input = Input_I2
- **TRIG_I2**: Instanz des Typs adapter::events::unidirectional::AX_R_TRIG.
- **DigitalInput_CLK_I3**: Instanz des Typs logiBUS::io::DI::logiBUS_IXA.
  - Parameter QI = TRUE
  - Parameter Input = Input_I3
- **TRIG_I3**: Instanz des Typs adapter::events::unidirectional::AX_R_TRIG.
- **AX_T_FF_SR**: Instanz des Typs adapter::events::unidirectional::AX_T_FF_SR.

### Verbindungen

**Ereignisverbindungen**

- `TRIG_I1.EO` → `AX_T_FF_SR.S`
- `TRIG_I2.EO` → `AX_T_FF_SR.R`
- `TRIG_I3.EO` → `AX_T_FF_SR.CLK`

**Adapterverbindungen**

- `DigitalInput_S_I1.IN` → `TRIG_I1.QI`
- `DigitalInput_R_I2.IN` → `TRIG_I2.QI`
- `DigitalInput_CLK_I3.IN` → `TRIG_I3.QI`
- `AX_T_FF_SR.Q` → `DigitalOutput_Q1.OUT`

-----

## Ablauf und erwartetes Verhalten

- `I1`, `I2` und `I3`: je `logiBUS_IX` mit `E_R_TRIG` (steigende Flanke).
- `I1` setzt mit seiner steigende Flanke `S`, `I2` setzt `R`, `I3` taktet `CLK`.
- Der Ausgang `Q` liegt an `DigitalOutput_Q1`.
- AX-Fassung: Die Bausteine sind über Adapter verbunden (`logiBUS_IXA`, `logiBUS_QXA`, `AX_…`). `logiBUS_IE` hat keine AX-Fassung und bleibt.

Hinweis: Die Übung ist gebaut, aber noch nicht in der IDE und nicht auf Hardware getestet. Die Beschreibung stammt aus der Subapplikation und ihrem Kommentar, das Verhalten ist als erwartet zu lesen.

-----

## Lernziele

- Ein `CLK`-Schalter mit beiden Flanken (S1/S6) toggelt bei jedem Umlegen, wie bei der Wechselschaltung.
- Dazwischen können `S` und `R` den Ausgang fest setzen. Danach passt die Stellung des `CLK`-Schalters nicht mehr zum Ausgang.

## Siehe auch

- [Uebung_006a_AX](Uebung_006a_AX.md): Vorbild mit Klick

-----

## Zusammenfassung

Die Übung Uebung_006a_S2_AX demonstriert die modulare IEC 61499 Architektur in 4diac IDE.
