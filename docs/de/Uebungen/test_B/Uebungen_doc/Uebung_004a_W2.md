# Uebung_004a_W2: Wechselschaltung mit zwei Schaltern (IE PRESS_DOWN + PRESS_UP)

Dieser Artikel beschreibt die 4diac IDE Subapplikation Uebung_004a_W2 (Wechselschaltung mit zwei Schaltern (IE PRESS_DOWN + PRESS_UP)).

----

![Uebung_004a_W2_network](./Uebung_004a_W2_network.svg)

## Ziel der Übung

Eine Lampe wird von zwei Stellen aus geschaltet. Jeder Schalter löst an jeder Flanke einen Wechsel aus, egal wie der andere steht.

-----

## Beschreibung und Komponenten

Die Übung besteht aus der Subapplikation Uebung_004a_W2.SUB, welche die folgende Bausteinstruktur verwendet:

### Verwendete Funktionsbausteine (FBs)

- **DigitalOutput_Q1**: Instanz des Typs logiBUS::io::DQ::logiBUS_QX.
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
- **E_T_FF**: Instanz des Typs iec61499::events::E_T_FF.

### Verbindungen

**Ereignisverbindungen**

- `Schalter1_DOWN.IND` → `E_T_FF.CLK`
- `Schalter1_UP.IND` → `E_T_FF.CLK`
- `Schalter2_DOWN.IND` → `E_T_FF.CLK`
- `Schalter2_UP.IND` → `E_T_FF.CLK`
- `E_T_FF.EO` → `DigitalOutput_Q1.REQ`

**Datenverbindungen**

- `E_T_FF.Q` → `DigitalOutput_Q1.OUT`

-----

## Ablauf und erwartetes Verhalten

- Eingänge `I1` und `I2`: je zwei `logiBUS_IE` mit `BUTTON_PRESS_DOWN` und `BUTTON_PRESS_UP` (beide Flanken).
- Alle Flanken beider Schalter gehen auf `CLK` desselben `E_T_FF`, mehrere Ereignisverbindungen auf `CLK` ohne `E_MERGE`.
- Der Ausgang `Q` liegt an `DigitalOutput_Q1`.

Hinweis: Die Übung ist gebaut, aber noch nicht in der IDE und nicht auf Hardware getestet. Die Beschreibung stammt aus der Subapplikation und ihrem Kommentar, das Verhalten ist als erwartet zu lesen.

-----

## Lernziele

- Elektrisch braucht die Wechselschaltung zwei Wechselschalter und zwei Korrespondierende. In der Steuerung genügen zwei einfache Schalter und ein T-Flip-Flop.
- Der Zustand steckt im Programm, nicht in der Schalterstellung. Deshalb verrät die Schalterstellung nicht, ob die Lampe an ist.
- Mehrere Verbindungen auf einen Ereigniseingang sind erlaubt, wie in `Uebung_004a3`.

## Siehe auch

- [Uebung_004a](Uebung_004a.md): Vorbild mit einem Taster
- [Uebung_004a3](Uebung_004a3.md): mehrere Verbindungen auf einen Ereigniseingang

-----

## Zusammenfassung

Die Übung Uebung_004a_W2 demonstriert die modulare IEC 61499 Architektur in 4diac IDE.
