# Uebung_004a_S1: Toggle Flip-Flop mit Schalter (IX + E_RF_TRIG, beide Flanken)

Dieser Artikel beschreibt die 4diac IDE Subapplikation Uebung_004a_S1 (Toggle Flip-Flop mit Schalter (IX + E_RF_TRIG, beide Flanken)).

----

![Uebung_004a_S1_network](./Uebung_004a_S1_network.svg)

## Ziel der Übung

Ein Toggle-Flip-Flop wird von einer Flanke am Eingang `I1` getaktet, nicht von einem Klick. Eingang: `logiBUS_IX` mit `E_RF_TRIG` (steigende und fallende Flanke). Q1 wechselt beim Ein- und beim Ausschalten.

-----

## Beschreibung und Komponenten

Die Übung besteht aus der Subapplikation Uebung_004a_S1.SUB, welche die folgende Bausteinstruktur verwendet:

### Verwendete Funktionsbausteine (FBs)

- **DigitalOutput_Q1**: Instanz des Typs logiBUS::io::DQ::logiBUS_QX.
  - Parameter QI = TRUE
  - Parameter Output = Output_Q1
- **DigitalInput_I1**: Instanz des Typs logiBUS::io::DI::logiBUS_IX.
  - Parameter QI = TRUE
  - Parameter Input = Input_I1
- **E_RF_TRIG**: Instanz des Typs iec61499::events::E_RF_TRIG.
- **E_T_FF**: Instanz des Typs iec61499::events::E_T_FF.

### Verbindungen

**Ereignisverbindungen**

- `DigitalInput_I1.IND` → `E_RF_TRIG.EI`
- `E_RF_TRIG.ER` → `E_T_FF.CLK`
- `E_RF_TRIG.EF` → `E_T_FF.CLK`
- `E_T_FF.EO` → `DigitalOutput_Q1.REQ`

**Datenverbindungen**

- `DigitalInput_I1.IN` → `E_RF_TRIG.QI`
- `E_T_FF.Q` → `DigitalOutput_Q1.OUT`

-----

## Ablauf und erwartetes Verhalten

- Eingang `I1`: `logiBUS_IX` mit `E_RF_TRIG` (steigende und fallende Flanke).
- Jede Flanke (steigend und fallend) taktet `CLK` des `E_T_FF`, Q1 wechselt beim Ein- und beim Ausschalten.
- Der Ausgang `Q` des Flip-Flops liegt an `DigitalOutput_Q1`.

Hinweis: Die Übung ist gebaut, aber noch nicht in der IDE und nicht auf Hardware getestet. Die Beschreibung stammt aus der Subapplikation und ihrem Kommentar, das Verhalten ist als erwartet zu lesen.

-----

## Lernziele

- Ein Schalter liefert pro Schaltspiel zwei Flanken. Mit einer Flanke statt dem Klick funktioniert dieselbe Übung mit Schalter und Taster.
- Hier toggelt der Ausgang bei jeder Flanke: Beim Schalter wechselt er beim Ein- und beim Ausschalten, bei einem Taster steht er nach einem Tastendruck wieder wie vorher.
- Die Flanke wird im Programm gebildet (`IX` und Trigger).

## Siehe auch

- [Uebung_004a](Uebung_004a.md): Vorbild mit Klick

-----

## Zusammenfassung

Die Übung Uebung_004a_S1 demonstriert die modulare IEC 61499 Architektur in 4diac IDE.
