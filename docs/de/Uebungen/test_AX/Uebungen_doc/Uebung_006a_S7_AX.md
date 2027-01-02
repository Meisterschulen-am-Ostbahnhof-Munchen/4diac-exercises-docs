# Uebung_006a_S7_AX: SR- und T-Flip-Flop, Schalter an I1 setzt und löscht (IX + E_RF_TRIG)

Dieser Artikel beschreibt die 4diac IDE Subapplikation Uebung_006a_S7_AX (SR- und T-Flip-Flop, Schalter an I1 setzt und löscht (IX + E_RF_TRIG)).

----

![Uebung_006a_S7_AX_network](./Uebung_006a_S7_AX_network.svg)

## Ziel der Übung

An `I1` setzt die steigende Flanke, die fallende setzt immer zurück. `I2` (`R`) und `I3` (`CLK`) bleiben mit steigender Flanke.

-----

## Beschreibung und Komponenten

Die Übung besteht aus der Subapplikation Uebung_006a_S7_AX.SUB, welche die folgende Bausteinstruktur verwendet:

### Verwendete Funktionsbausteine (FBs)

- **DigitalOutput_Q1**: Instanz des Typs logiBUS::io::DQ::logiBUS_QXA.
  - Parameter QI = TRUE
  - Parameter Output = Output_Q1
- **DigitalInput_S_I1**: Instanz des Typs logiBUS::io::DI::logiBUS_IXA.
  - Parameter QI = TRUE
  - Parameter Input = Input_I1
- **TRIG_I1**: Instanz des Typs adapter::events::unidirectional::AX_RF_TRIG.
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

- `TRIG_I1.ER` → `AX_T_FF_SR.S`
- `TRIG_I1.EF` → `AX_T_FF_SR.R`
- `TRIG_I2.EO` → `AX_T_FF_SR.R`
- `TRIG_I3.EO` → `AX_T_FF_SR.CLK`

**Adapterverbindungen**

- `DigitalInput_S_I1.IN` → `TRIG_I1.QI`
- `DigitalInput_R_I2.IN` → `TRIG_I2.QI`
- `DigitalInput_CLK_I3.IN` → `TRIG_I3.QI`
- `AX_T_FF_SR.Q` → `DigitalOutput_Q1.OUT`

-----

## Ablauf und erwartetes Verhalten

- `I1`: `logiBUS_IX` mit `E_RF_TRIG` (steigende und fallende Flanke).
- Steigende Flanke an `I1` setzt `S`, fallende setzt `R` des `E_T_FF_SR`. `I2` setzt `R`, `I3` taktet `CLK`.
- Der Ausgang `Q` liegt an `DigitalOutput_Q1`.
- AX-Fassung: Die Bausteine sind über Adapter verbunden (`logiBUS_IXA`, `logiBUS_QXA`, `AX_…`). `logiBUS_IE` hat keine AX-Fassung und bleibt.

Hinweis: Die Übung ist gebaut, aber noch nicht in der IDE und nicht auf Hardware getestet. Die Beschreibung stammt aus der Subapplikation und ihrem Kommentar, das Verhalten ist als erwartet zu lesen.

-----

## Lernziele

- Offene Frage zum Nachdenken: Was gewinnt, wenn der Schalter an `I1` ein ist und an `I3` umgelegt wird?
- Eine Fassung ohne `I2` und `I3` wäre gleich `Uebung_006_S9` bzw. `_S10`.

## Siehe auch

- [Uebung_006a_AX](Uebung_006a_AX.md): Vorbild mit Klick

-----

## Zusammenfassung

Die Übung Uebung_006a_S7_AX demonstriert die modulare IEC 61499 Architektur in 4diac IDE.
