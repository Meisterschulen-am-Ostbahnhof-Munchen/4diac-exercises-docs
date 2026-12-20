# Uebung_004b3_S1: Zwei verriegelte Ausgänge mit zwei Schaltern (IX + E_RF_TRIG)

Dieser Artikel beschreibt die 4diac IDE Subapplikation Uebung_004b3_S1 (Zwei verriegelte Ausgänge mit zwei Schaltern (IX + E_RF_TRIG)).

----

![Uebung_004b3_S1_network](./Uebung_004b3_S1_network.svg)

## Ziel der Übung

Zwei Schalter steuern zwei gegenseitig verriegelte Ausgänge. Einschalten setzt den eigenen Ausgang und setzt den anderen zurück, Ausschalten setzt den eigenen zurück.

-----

## Beschreibung und Komponenten

Die Übung besteht aus der Subapplikation Uebung_004b3_S1.SUB, welche die folgende Bausteinstruktur verwendet:

### Verwendete Funktionsbausteine (FBs)

- **DigitalOutput_Q1**: Instanz des Typs logiBUS::io::DQ::logiBUS_QX.
  - Parameter QI = TRUE
  - Parameter Output = Output_Q1
- **E_SR_I1**: Instanz des Typs iec61499::events::E_SR.
- **DigitalOutput_Q2**: Instanz des Typs logiBUS::io::DQ::logiBUS_QX.
  - Parameter QI = TRUE
  - Parameter Output = Output_Q2
- **E_SR_I2**: Instanz des Typs iec61499::events::E_SR.
- **Schalter1_I1**: Instanz des Typs logiBUS::io::DI::logiBUS_IX.
  - Parameter QI = TRUE
  - Parameter Input = Input_I1
- **Schalter1_TRIG**: Instanz des Typs iec61499::events::E_RF_TRIG.
- **Schalter2_I2**: Instanz des Typs logiBUS::io::DI::logiBUS_IX.
  - Parameter QI = TRUE
  - Parameter Input = Input_I2
- **Schalter2_TRIG**: Instanz des Typs iec61499::events::E_RF_TRIG.

### Verbindungen

**Ereignisverbindungen**

- `E_SR_I1.EO` → `DigitalOutput_Q1.REQ`
- `E_SR_I2.EO` → `DigitalOutput_Q2.REQ`
- `Schalter1_I1.IND` → `Schalter1_TRIG.EI`
- `Schalter1_TRIG.ER` → `E_SR_I1.S`
- `Schalter1_TRIG.ER` → `E_SR_I2.R`
- `Schalter1_TRIG.EF` → `E_SR_I1.R`
- `Schalter2_I2.IND` → `Schalter2_TRIG.EI`
- `Schalter2_TRIG.ER` → `E_SR_I2.S`
- `Schalter2_TRIG.ER` → `E_SR_I1.R`
- `Schalter2_TRIG.EF` → `E_SR_I2.R`

**Datenverbindungen**

- `E_SR_I1.Q` → `DigitalOutput_Q1.OUT`
- `E_SR_I2.Q` → `DigitalOutput_Q2.OUT`
- `Schalter1_I1.IN` → `Schalter1_TRIG.QI`
- `Schalter2_I2.IN` → `Schalter2_TRIG.QI`

-----

## Ablauf und erwartetes Verhalten

- Je Schalter ein `logiBUS_IX` (`I1`, `I2`) mit `E_RF_TRIG` und ein `E_SR`.
- Einschalten von Schalter 1: `S` von `E_SR_I1` und `R` von `E_SR_I2`. Ausschalten: `R` von `E_SR_I1`. Schalter 2 umgekehrt.
- Sind beide Schalter ein, gewinnt der zuletzt eingeschaltete.

Hinweis: Die Übung ist gebaut, aber noch nicht in der IDE und nicht auf Hardware getestet. Die Beschreibung stammt aus der Subapplikation und ihrem Kommentar, das Verhalten ist als erwartet zu lesen.

-----

## Lernziele

- Die Verriegelung steckt im Programm. Die Frage „beide ein, was dann?“ wird hier mit „der zuletzt eingeschaltete gewinnt“ beantwortet.

## Siehe auch

- [Uebung_004b3](Uebung_004b3.md): Vorbild mit Tastern

-----

## Zusammenfassung

Die Übung Uebung_004b3_S1 demonstriert die modulare IEC 61499 Architektur in 4diac IDE.
