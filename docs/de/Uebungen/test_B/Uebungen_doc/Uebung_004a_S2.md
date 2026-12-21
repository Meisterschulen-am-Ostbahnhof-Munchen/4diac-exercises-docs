# Uebung_004a_S2: Toggle Flip-Flop mit Schalter (IX + E_R_TRIG, steigende Flanke)

Dieser Artikel beschreibt die 4diac IDE Subapplikation Uebung_004a_S2 (Toggle Flip-Flop mit Schalter (IX + E_R_TRIG, steigende Flanke)).

----

![Uebung_004a_S2_network](./Uebung_004a_S2_network.svg)

## Ziel der Übung

Ein Toggle-Flip-Flop wird von einer Flanke am Eingang `I1` getaktet, nicht von einem Klick. Eingang: `logiBUS_IX` mit `E_R_TRIG` (steigende Flanke). Q1 wechselt beim Einschalten.

-----

## Beschreibung und Komponenten

Die Übung besteht aus der Subapplikation Uebung_004a_S2.SUB, welche die folgende Bausteinstruktur verwendet:

### Verwendete Funktionsbausteine (FBs)

- **DigitalOutput_Q1**: Instanz des Typs logiBUS::io::DQ::logiBUS_QX.
  - Parameter QI = TRUE
  - Parameter Output = Output_Q1
- **DigitalInput_I1**: Instanz des Typs logiBUS::io::DI::logiBUS_IX.
  - Parameter QI = TRUE
  - Parameter Input = Input_I1
- **E_R_TRIG**: Instanz des Typs iec61499::events::E_R_TRIG.
- **E_T_FF**: Instanz des Typs iec61499::events::E_T_FF.

### Verbindungen

**Ereignisverbindungen**

- `DigitalInput_I1.IND` → `E_R_TRIG.EI`
- `E_R_TRIG.EO` → `E_T_FF.CLK`
- `E_T_FF.EO` → `DigitalOutput_Q1.REQ`

**Datenverbindungen**

- `DigitalInput_I1.IN` → `E_R_TRIG.QI`
- `E_T_FF.Q` → `DigitalOutput_Q1.OUT`

-----

## Ablauf und erwartetes Verhalten

- Eingang `I1`: `logiBUS_IX` mit `E_R_TRIG` (steigende Flanke).
- Jede steigende Flanke taktet `CLK` des `E_T_FF`, Q1 wechselt beim Einschalten.
- Der Ausgang `Q` des Flip-Flops liegt an `DigitalOutput_Q1`.

Hinweis: Die Übung ist gebaut, aber noch nicht in der IDE und nicht auf Hardware getestet. Die Beschreibung stammt aus der Subapplikation und ihrem Kommentar, das Verhalten ist als erwartet zu lesen.

-----

## Lernziele

- Ein Schalter liefert pro Schaltspiel zwei Flanken. Mit einer Flanke statt dem Klick funktioniert dieselbe Übung mit Schalter und Taster.
- Die Flanke wird im Programm gebildet (`IX` und Trigger).

## Siehe auch

- [Uebung_004a](Uebung_004a.md): Vorbild mit Klick
- [Uebung_005](Uebung_005.md): entspricht in `test_B` dieser Übung (`IX` + `E_R_TRIG` auf `E_T_FF`)

-----

## Zusammenfassung

Die Übung Uebung_004a_S2 demonstriert die modulare IEC 61499 Architektur in 4diac IDE.
