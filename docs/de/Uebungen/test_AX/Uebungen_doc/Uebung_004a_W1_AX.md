# Uebung_004a_W1_AX: Wechselschaltung mit zwei Schaltern (IX + E_RF_TRIG)

Dieser Artikel beschreibt die 4diac IDE Subapplikation Uebung_004a_W1_AX (Wechselschaltung mit zwei Schaltern (IX + E_RF_TRIG)).

----

![Uebung_004a_W1_AX_network](./Uebung_004a_W1_AX_network.svg)

## Ziel der Übung

Eine Lampe wird von zwei Stellen aus geschaltet. Jeder Schalter löst an jeder Flanke einen Wechsel aus, egal wie der andere steht.

-----

## Beschreibung und Komponenten

Die Übung besteht aus der Subapplikation Uebung_004a_W1_AX.SUB, welche die folgende Bausteinstruktur verwendet:

### Verwendete Funktionsbausteine (FBs)

- **DigitalOutput_Q1**: Instanz des Typs logiBUS::io::DQ::logiBUS_QXA.
  - Parameter QI = TRUE
  - Parameter Output = Output_Q1
- **Schalter1_I1**: Instanz des Typs logiBUS::io::DI::logiBUS_IXA.
  - Parameter QI = TRUE
  - Parameter Input = Input_I1
- **Schalter1_TRIG**: Instanz des Typs adapter::events::unidirectional::AX_RF_TRIG.
- **Schalter2_I2**: Instanz des Typs logiBUS::io::DI::logiBUS_IXA.
  - Parameter QI = TRUE
  - Parameter Input = Input_I2
- **Schalter2_TRIG**: Instanz des Typs adapter::events::unidirectional::AX_RF_TRIG.
- **AX_T_FF**: Instanz des Typs adapter::events::unidirectional::AX_T_FF.

### Verbindungen

**Ereignisverbindungen**

- `Schalter1_TRIG.ER` → `AX_T_FF.CLK`
- `Schalter1_TRIG.EF` → `AX_T_FF.CLK`
- `Schalter2_TRIG.ER` → `AX_T_FF.CLK`
- `Schalter2_TRIG.EF` → `AX_T_FF.CLK`

**Adapterverbindungen**

- `Schalter1_I1.IN` → `Schalter1_TRIG.QI`
- `Schalter2_I2.IN` → `Schalter2_TRIG.QI`
- `AX_T_FF.Q` → `DigitalOutput_Q1.OUT`

-----

## Ablauf und erwartetes Verhalten

- Eingänge `I1` und `I2`: je `logiBUS_IX` mit `E_RF_TRIG` (steigende und fallende Flanke).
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

Die Übung Uebung_004a_W1_AX demonstriert die modulare IEC 61499 Architektur in 4diac IDE.
