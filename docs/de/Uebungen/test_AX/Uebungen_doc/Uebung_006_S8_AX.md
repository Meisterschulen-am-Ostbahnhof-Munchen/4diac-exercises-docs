# Uebung_006_S8_AX: SR-Flip-Flop mit Schalter, fallende Flanke setzt zurück (IE PRESS_DOWN + PRESS_UP, mit STOP)

Dieser Artikel beschreibt die 4diac IDE Subapplikation Uebung_006_S8_AX (SR-Flip-Flop mit Schalter, fallende Flanke setzt zurück (IE PRESS_DOWN + PRESS_UP, mit STOP)).

----

![Uebung_006_S8_AX_network](./Uebung_006_S8_AX_network.svg)

## Ziel der Übung

Ein Schalter an `I1`: Die steigende Flanke setzt, die fallende setzt immer zurück. Der Ausgang folgt damit dem Schalter. Zusätzlich setzt ein `STOP` an `I2` zurück.

-----

## Beschreibung und Komponenten

Die Übung besteht aus der Subapplikation Uebung_006_S8_AX.SUB, welche die folgende Bausteinstruktur verwendet:

### Verwendete Funktionsbausteine (FBs)

- **DigitalOutput_Q1**: Instanz des Typs logiBUS::io::DQ::logiBUS_QXA.
  - Parameter QI = TRUE
  - Parameter Output = Output_Q1
- **START_DOWN**: Instanz des Typs logiBUS::io::DI::logiBUS_IE.
  - Parameter QI = TRUE
  - Parameter Input = Input_I1
  - Parameter InputEvent = BUTTON_PRESS_DOWN
- **START_UP**: Instanz des Typs logiBUS::io::DI::logiBUS_IE.
  - Parameter QI = TRUE
  - Parameter Input = Input_I1
  - Parameter InputEvent = BUTTON_PRESS_UP
- **STOP**: Instanz des Typs logiBUS::io::DI::logiBUS_IE.
  - Parameter QI = TRUE
  - Parameter Input = Input_I2
  - Parameter InputEvent = BUTTON_PRESS_DOWN
- **AX_SR**: Instanz des Typs adapter::events::unidirectional::AX_SR.

### Verbindungen

**Ereignisverbindungen**

- `START_DOWN.IND` → `AX_SR.S`
- `START_UP.IND` → `AX_SR.R`
- `STOP.IND` → `AX_SR.R`

**Adapterverbindungen**

- `AX_SR.Q` → `DigitalOutput_Q1.OUT`

-----

## Ablauf und erwartetes Verhalten

- Eingang `I1`: zwei `logiBUS_IE` mit `BUTTON_PRESS_DOWN` und `BUTTON_PRESS_UP` (beide Flanken).
- Die steigende Flanke setzt `S` des `E_SR`, die fallende setzt `R`. `STOP` an `I2` setzt ebenfalls `R` (steigende Flanke).
- Der Ausgang `Q` liegt an `DigitalOutput_Q1`.
- AX-Fassung: Die Bausteine sind über Adapter verbunden (`logiBUS_IXA`, `logiBUS_QXA`, `AX_…`). `logiBUS_IE` hat keine AX-Fassung und bleibt.

Hinweis: Die Übung ist gebaut, aber noch nicht in der IDE und nicht auf Hardware getestet. Die Beschreibung stammt aus der Subapplikation und ihrem Kommentar, das Verhalten ist als erwartet zu lesen.

-----

## Lernziele

- Erst „steigend setzt, fallend setzt zurück“ macht aus dem SR-Flip-Flop eine Schalter-Auswertung.
- Für einen reinen Schalter braucht man das Flip-Flop nicht (vgl. `Uebung_001`). Es lohnt sich erst, wenn ein zweiter Befehl wie `STOP` dazukommt. Das zeigt der Vergleich von S7/S8 mit S9/S10.

## Siehe auch

- [Uebung_006_AX](Uebung_006_AX.md): Vorbild mit Klick
- [Uebung_001_AX](Uebung_001_AX.md): Pegel direkt auf den Ausgang

-----

## Zusammenfassung

Die Übung Uebung_006_S8_AX demonstriert die modulare IEC 61499 Architektur in 4diac IDE.
