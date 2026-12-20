# Uebung_004a_S1_AX: Toggle Flip-Flop mit Schalter (IX + E_RF_TRIG, beide Flanken)

Dieser Artikel beschreibt die 4diac IDE Subapplikation Uebung_004a_S1_AX (Toggle Flip-Flop mit Schalter (IX + E_RF_TRIG, beide Flanken)).

----

![Uebung_004a_S1_AX_network](./Uebung_004a_S1_AX_network.svg)

## Ziel der Übung

Ein Toggle-Flip-Flop wird von einer Flanke am Eingang `I1` getaktet, nicht von einem Klick. Eingang: `logiBUS_IX` mit `E_RF_TRIG` (steigende und fallende Flanke). Q1 wechselt beim Ein- und beim Ausschalten.

-----

## Beschreibung und Komponenten

Die Übung besteht aus der Subapplikation Uebung_004a_S1_AX.SUB, welche die folgende Bausteinstruktur verwendet:

### Verwendete Funktionsbausteine (FBs)

- **DigitalOutput_Q1**: Instanz des Typs logiBUS::io::DQ::logiBUS_QXA.
  - Parameter QI = TRUE
  - Parameter Output = Output_Q1
- **DigitalInput_I1**: Instanz des Typs logiBUS::io::DI::logiBUS_IXA.
  - Parameter QI = TRUE
  - Parameter Input = Input_I1
- **AX_RF_TRIG**: Instanz des Typs adapter::events::unidirectional::AX_RF_TRIG.
- **AX_T_FF**: Instanz des Typs adapter::events::unidirectional::AX_T_FF.

### Verbindungen

**Ereignisverbindungen**

- `AX_RF_TRIG.ER` → `AX_T_FF.CLK`
- `AX_RF_TRIG.EF` → `AX_T_FF.CLK`

**Adapterverbindungen**

- `DigitalInput_I1.IN` → `AX_RF_TRIG.QI`
- `AX_T_FF.Q` → `DigitalOutput_Q1.OUT`

-----

## Ablauf und erwartetes Verhalten

- Eingang `I1`: `logiBUS_IX` mit `E_RF_TRIG` (steigende und fallende Flanke).
- Jede Flanke (steigend und fallend) taktet `CLK` des `E_T_FF`, Q1 wechselt beim Ein- und beim Ausschalten.
- Der Ausgang `Q` des Flip-Flops liegt an `DigitalOutput_Q1`.
- AX-Fassung: Die Bausteine sind über Adapter verbunden (`logiBUS_IXA`, `logiBUS_QXA`, `AX_…`). `logiBUS_IE` hat keine AX-Fassung und bleibt.

Hinweis: Die Übung ist gebaut, aber noch nicht in der IDE und nicht auf Hardware getestet. Die Beschreibung stammt aus der Subapplikation und ihrem Kommentar, das Verhalten ist als erwartet zu lesen.

-----

## Lernziele

- Ein Schalter liefert pro Schaltspiel zwei Flanken. Mit einer Flanke statt dem Klick funktioniert dieselbe Übung mit Schalter und Taster.
- Hier toggelt der Ausgang bei jeder Flanke: Beim Schalter wechselt er beim Ein- und beim Ausschalten, bei einem Taster steht er nach einem Tastendruck wieder wie vorher.
- Die Flanke wird im Programm gebildet (`IX` und Trigger).

## Siehe auch

- [Uebung_004a_AX](Uebung_004a_AX.md): Vorbild mit Klick

-----

## Zusammenfassung

Die Übung Uebung_004a_S1_AX demonstriert die modulare IEC 61499 Architektur in 4diac IDE.
