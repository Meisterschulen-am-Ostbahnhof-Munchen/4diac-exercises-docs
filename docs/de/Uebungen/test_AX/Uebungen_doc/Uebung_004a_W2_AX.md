# Uebung_004a_W2_AX: Wechselschaltung mit zwei Schaltern (IE PRESS_DOWN + PRESS_UP)

Dieser Artikel beschreibt die 4diac IDE Subapplikation Uebung_004a_W2_AX (Wechselschaltung mit zwei Schaltern (IE PRESS_DOWN + PRESS_UP)).

----

![Uebung_004a_W2_AX_network](./Uebung_004a_W2_AX_network.svg)

## Ziel der Übung

Eine Lampe wird von zwei Stellen aus geschaltet. Jeder Schalter löst an jeder Flanke einen Wechsel aus, egal wie der andere steht.

-----

## Beschreibung und Komponenten

Die Übung besteht aus der Subapplikation Uebung_004a_W2_AX.SUB, welche die folgende Bausteinstruktur verwendet:

### Verwendete Funktionsbausteine (FBs)

- **DigitalOutput_Q1**: Instanz des Typs logiBUS::io::DQ::logiBUS_QXA.
  - Parameter QI = TRUE
  - Parameter Output = Output_Q1
- **Schalter1_DOWN**: Instanz des Typs logiBUS::io::DI::logiBUS_IE.
  - Parameter QI = TRUE
  - Parameter Input = Input_I1
  - Parameter InputEvent = BUTTON_PRESS_DOWN
- **Schalter1_UP**: Instanz des Typs logiBUS::io::DI::logiBUS_IE.
  - Parameter QI = TRUE
  - Parameter Input = Input_I1
  - Parameter InputEvent = BUTTON_PRESS_UP
- **Schalter2_DOWN**: Instanz des Typs logiBUS::io::DI::logiBUS_IE.
  - Parameter QI = TRUE
  - Parameter Input = Input_I2
  - Parameter InputEvent = BUTTON_PRESS_DOWN
- **Schalter2_UP**: Instanz des Typs logiBUS::io::DI::logiBUS_IE.
  - Parameter QI = TRUE
  - Parameter Input = Input_I2
  - Parameter InputEvent = BUTTON_PRESS_UP
- **AX_T_FF**: Instanz des Typs adapter::events::unidirectional::AX_T_FF.

### Verbindungen

**Ereignisverbindungen**

- `Schalter1_DOWN.IND` → `AX_T_FF.CLK`
- `Schalter1_UP.IND` → `AX_T_FF.CLK`
- `Schalter2_DOWN.IND` → `AX_T_FF.CLK`
- `Schalter2_UP.IND` → `AX_T_FF.CLK`

**Adapterverbindungen**

- `AX_T_FF.Q` → `DigitalOutput_Q1.OUT`

-----

## Ablauf und erwartetes Verhalten

- Eingänge `I1` und `I2`: je zwei `logiBUS_IE` mit `BUTTON_PRESS_DOWN` und `BUTTON_PRESS_UP` (beide Flanken).
- Alle Flanken beider Schalter gehen auf `CLK` desselben `E_T_FF`, mehrere Ereignisverbindungen auf `CLK` ohne `E_MERGE`.
- Der Ausgang `Q` liegt an `DigitalOutput_Q1`.
- AX-Fassung: Die Bausteine sind über Adapter verbunden (`logiBUS_IXA`, `logiBUS_QXA`, `AX_…`). `logiBUS_IE` hat keine AX-Fassung und bleibt.

Hinweis: Die Übung ist gebaut, aber noch nicht in der IDE und nicht auf Hardware getestet. Die Beschreibung stammt aus der Subapplikation und ihrem Kommentar, das Verhalten ist als erwartet zu lesen.

-----

## Lernziele

- Elektrisch braucht die Wechselschaltung zwei Wechselschalter und zwei Korrespondierende. In der Steuerung genügen zwei einfache Schalter und ein T-Flip-Flop.
- Der Zustand steckt im Programm, nicht in der Schalterstellung. Deshalb verrät die Schalterstellung nicht, ob die Lampe an ist.
- Mehrere Verbindungen auf einen Ereigniseingang sind erlaubt, wie in `Uebung_004a3`.

## Siehe auch

- [Uebung_004a_AX](Uebung_004a_AX.md): Vorbild mit einem Taster
- [Uebung_004a3_AX](Uebung_004a3_AX.md): mehrere Verbindungen auf einen Ereigniseingang

-----

## Zusammenfassung

Die Übung Uebung_004a_W2_AX demonstriert die modulare IEC 61499 Architektur in 4diac IDE.
