# Uebung_006a_S6: SR- und T-Flip-Flop mit drei Schaltern (IE PRESS_DOWN + PRESS_UP, beide Flanken)

Dieser Artikel beschreibt die 4diac IDE Subapplikation Uebung_006a_S6 (SR- und T-Flip-Flop mit drei Schaltern (IE PRESS_DOWN + PRESS_UP, beide Flanken)).

----

![Uebung_006a_S6_network](./Uebung_006a_S6_network.svg)

## Ziel der Übung

Die Eingänge `I1` (`S`), `I2` (`R`) und `I3` (`CLK`) eines `E_T_FF_SR` arbeiten mit einer Flanke statt dem Klick. Eingänge je: zwei `logiBUS_IE` mit `BUTTON_PRESS_DOWN` und `BUTTON_PRESS_UP` (beide Flanken).

-----

## Beschreibung und Komponenten

Die Übung besteht aus der Subapplikation Uebung_006a_S6.SUB, welche die folgende Bausteinstruktur verwendet:

### Verwendete Funktionsbausteine (FBs)

- **DigitalOutput_Q1**: Instanz des Typs logiBUS::io::DQ::logiBUS_QX.
  - Parameter QI = TRUE
  - Parameter Output = Output_Q1
- **DigitalInput_S_DOWN_I1**: Instanz des Typs logiBUS::io::DI::logiBUS_IE.
  - Parameter QI = TRUE
  - Parameter Input = Input_I1
  - Parameter InputEvent = BUTTON_PRESS_DOWN
- **DigitalInput_S_UP_I1**: Instanz des Typs logiBUS::io::DI::logiBUS_IE.
  - Parameter QI = TRUE
  - Parameter Input = Input_I1
  - Parameter InputEvent = BUTTON_PRESS_UP
- **DigitalInput_R_DOWN_I2**: Instanz des Typs logiBUS::io::DI::logiBUS_IE.
  - Parameter QI = TRUE
  - Parameter Input = Input_I2
  - Parameter InputEvent = BUTTON_PRESS_DOWN
- **DigitalInput_R_UP_I2**: Instanz des Typs logiBUS::io::DI::logiBUS_IE.
  - Parameter QI = TRUE
  - Parameter Input = Input_I2
  - Parameter InputEvent = BUTTON_PRESS_UP
- **DigitalInput_CLK_DOWN_I3**: Instanz des Typs logiBUS::io::DI::logiBUS_IE.
  - Parameter QI = TRUE
  - Parameter Input = Input_I3
  - Parameter InputEvent = BUTTON_PRESS_DOWN
- **DigitalInput_CLK_UP_I3**: Instanz des Typs logiBUS::io::DI::logiBUS_IE.
  - Parameter QI = TRUE
  - Parameter Input = Input_I3
  - Parameter InputEvent = BUTTON_PRESS_UP
- **E_T_FF_SR**: Instanz des Typs iec61499::events::E_T_FF_SR.

### Verbindungen

**Ereignisverbindungen**

- `DigitalInput_S_DOWN_I1.IND` → `E_T_FF_SR.S`
- `DigitalInput_S_UP_I1.IND` → `E_T_FF_SR.S`
- `DigitalInput_R_DOWN_I2.IND` → `E_T_FF_SR.R`
- `DigitalInput_R_UP_I2.IND` → `E_T_FF_SR.R`
- `DigitalInput_CLK_DOWN_I3.IND` → `E_T_FF_SR.CLK`
- `DigitalInput_CLK_UP_I3.IND` → `E_T_FF_SR.CLK`
- `E_T_FF_SR.EO` → `DigitalOutput_Q1.REQ`

**Datenverbindungen**

- `E_T_FF_SR.Q` → `DigitalOutput_Q1.OUT`

-----

## Ablauf und erwartetes Verhalten

- `I1`, `I2` und `I3`: je zwei `logiBUS_IE` mit `BUTTON_PRESS_DOWN` und `BUTTON_PRESS_UP` (beide Flanken).
- `I1` setzt mit seiner steigende und fallende Flanke `S`, `I2` setzt `R`, `I3` taktet `CLK`.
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

Die Übung Uebung_006a_S6 demonstriert die modulare IEC 61499 Architektur in 4diac IDE.
