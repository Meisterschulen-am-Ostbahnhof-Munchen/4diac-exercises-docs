# Uebung_004a_S6_AX: Toggle Flip-Flop mit Schalter (IE PRESS_DOWN + PRESS_UP, beide Flanken)

Dieser Artikel beschreibt die 4diac IDE Subapplikation Uebung_004a_S6_AX (Toggle Flip-Flop mit Schalter (IE PRESS_DOWN + PRESS_UP, beide Flanken)).

----

![Uebung_004a_S6_AX_network](./Uebung_004a_S6_AX_network.svg)

## Ziel der Übung

Ein Toggle-Flip-Flop wird von einer Flanke am Eingang `I1` getaktet, nicht von einem Klick. Eingang: zwei `logiBUS_IE` mit `BUTTON_PRESS_DOWN` und `BUTTON_PRESS_UP` (beide Flanken). Q1 wechselt beim Ein- und beim Ausschalten.

-----

## Beschreibung und Komponenten

Die Übung besteht aus der Subapplikation Uebung_004a_S6_AX.SUB, welche die folgende Bausteinstruktur verwendet:

### Verwendete Funktionsbausteine (FBs)

- **DigitalOutput_Q1**: Instanz des Typs logiBUS::io::DQ::logiBUS_QXA.
  - Parameter QI = TRUE
  - Parameter Output = Output_Q1
- **DigitalInput_DOWN_I1**: Instanz des Typs logiBUS::io::DI::logiBUS_IE.
  - Parameter QI = TRUE
  - Parameter Input = Input_I1
  - Parameter InputEvent = BUTTON_PRESS_DOWN
- **DigitalInput_UP_I1**: Instanz des Typs logiBUS::io::DI::logiBUS_IE.
  - Parameter QI = TRUE
  - Parameter Input = Input_I1
  - Parameter InputEvent = BUTTON_PRESS_UP
- **AX_T_FF**: Instanz des Typs adapter::events::unidirectional::AX_T_FF.

### Verbindungen

**Ereignisverbindungen**

- `DigitalInput_DOWN_I1.IND` → `AX_T_FF.CLK`
- `DigitalInput_UP_I1.IND` → `AX_T_FF.CLK`

**Adapterverbindungen**

- `AX_T_FF.Q` → `DigitalOutput_Q1.OUT`

-----

## Ablauf und erwartetes Verhalten

- Eingang `I1`: zwei `logiBUS_IE` mit `BUTTON_PRESS_DOWN` und `BUTTON_PRESS_UP` (beide Flanken).
- Jede Flanke (steigend und fallend) taktet `CLK` des `E_T_FF`, Q1 wechselt beim Ein- und beim Ausschalten.
- Der Ausgang `Q` des Flip-Flops liegt an `DigitalOutput_Q1`.
- AX-Fassung: Die Bausteine sind über Adapter verbunden (`logiBUS_IXA`, `logiBUS_QXA`, `AX_…`). `logiBUS_IE` hat keine AX-Fassung und bleibt.

Hinweis: Die Übung ist gebaut, aber noch nicht in der IDE und nicht auf Hardware getestet. Die Beschreibung stammt aus der Subapplikation und ihrem Kommentar, das Verhalten ist als erwartet zu lesen.

-----

## Lernziele

- Ein Schalter liefert pro Schaltspiel zwei Flanken. Mit einer Flanke statt dem Klick funktioniert dieselbe Übung mit Schalter und Taster.
- Hier toggelt der Ausgang bei jeder Flanke: Beim Schalter wechselt er beim Ein- und beim Ausschalten, bei einem Taster steht er nach einem Tastendruck wieder wie vorher.
- Die Flanke meldet der Treiber (`IE`), im Programm ist kein Trigger nötig.

## Siehe auch

- [Uebung_004a_AX](Uebung_004a_AX.md): Vorbild mit Klick

-----

## Zusammenfassung

Die Übung Uebung_004a_S6_AX demonstriert die modulare IEC 61499 Architektur in 4diac IDE.
