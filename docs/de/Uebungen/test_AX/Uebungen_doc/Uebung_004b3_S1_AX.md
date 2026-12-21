# Uebung_004b3_S1_AX: Zwei verriegelte Ausgänge mit zwei Schaltern (IX + E_RF_TRIG)

Dieser Artikel beschreibt die 4diac IDE Subapplikation Uebung_004b3_S1_AX (Zwei verriegelte Ausgänge mit zwei Schaltern (IX + E_RF_TRIG)).

----

![Uebung_004b3_S1_AX_network](./Uebung_004b3_S1_AX_network.svg)

## Ziel der Übung

Zwei Schalter steuern zwei gegenseitig verriegelte Ausgänge. Einschalten setzt den eigenen Ausgang und setzt den anderen zurück, Ausschalten setzt den eigenen zurück.

-----

## Beschreibung und Komponenten

Die Übung besteht aus der Subapplikation Uebung_004b3_S1_AX.SUB, welche die folgende Bausteinstruktur verwendet:

### Verwendete Funktionsbausteine (FBs)

- **DigitalOutput_Q1**: Instanz des Typs logiBUS::io::DQ::logiBUS_QXA.
  - Parameter QI = TRUE
  - Parameter Output = Output_Q1
- **E_SR_I1**: Instanz des Typs adapter::events::unidirectional::AX_SR.
- **DigitalOutput_Q2**: Instanz des Typs logiBUS::io::DQ::logiBUS_QXA.
  - Parameter QI = TRUE
  - Parameter Output = Output_Q2
- **E_SR_I2**: Instanz des Typs adapter::events::unidirectional::AX_SR.
- **Schalter1_I1**: Instanz des Typs logiBUS::io::DI::logiBUS_IXA.
  - Parameter QI = TRUE
  - Parameter Input = Input_I1
- **Schalter1_TRIG**: Instanz des Typs adapter::events::unidirectional::AX_RF_TRIG.
- **Schalter2_I2**: Instanz des Typs logiBUS::io::DI::logiBUS_IXA.
  - Parameter QI = TRUE
  - Parameter Input = Input_I2
- **Schalter2_TRIG**: Instanz des Typs adapter::events::unidirectional::AX_RF_TRIG.

### Verbindungen

**Ereignisverbindungen**

- `Schalter1_TRIG.ER` → `E_SR_I1.S`
- `Schalter1_TRIG.ER` → `E_SR_I2.R`
- `Schalter1_TRIG.EF` → `E_SR_I1.R`
- `Schalter2_TRIG.ER` → `E_SR_I2.S`
- `Schalter2_TRIG.ER` → `E_SR_I1.R`
- `Schalter2_TRIG.EF` → `E_SR_I2.R`

**Adapterverbindungen**

- `E_SR_I1.Q` → `DigitalOutput_Q1.OUT`
- `E_SR_I2.Q` → `DigitalOutput_Q2.OUT`
- `Schalter1_I1.IN` → `Schalter1_TRIG.QI`
- `Schalter2_I2.IN` → `Schalter2_TRIG.QI`

-----

## Ablauf und erwartetes Verhalten

- Je Schalter ein `logiBUS_IX` (`I1`, `I2`) mit `E_RF_TRIG` und ein `E_SR`.
- Einschalten von Schalter 1: `S` von `E_SR_I1` und `R` von `E_SR_I2`. Ausschalten: `R` von `E_SR_I1`. Schalter 2 umgekehrt.
- Sind beide Schalter ein, gewinnt der zuletzt eingeschaltete.
- AX-Fassung: Die Bausteine sind über Adapter verbunden (`logiBUS_IXA`, `logiBUS_QXA`, `AX_…`). `logiBUS_IE` hat keine AX-Fassung und bleibt.

Hinweis: Die Übung ist gebaut, aber noch nicht in der IDE und nicht auf Hardware getestet. Die Beschreibung stammt aus der Subapplikation und ihrem Kommentar, das Verhalten ist als erwartet zu lesen.

-----

## Lernziele

- Die Verriegelung steckt im Programm. Die Frage „beide ein, was dann?“ wird hier mit „der zuletzt eingeschaltete gewinnt“ beantwortet.

## Siehe auch

- [Uebung_004b3_AX](Uebung_004b3_AX.md): Vorbild mit Tastern

-----

## Zusammenfassung

Die Übung Uebung_004b3_S1_AX demonstriert die modulare IEC 61499 Architektur in 4diac IDE.
