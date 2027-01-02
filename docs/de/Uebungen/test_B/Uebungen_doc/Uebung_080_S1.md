# Uebung_080_S1: Zähler zählt beim Einschalten des Schalters (IX + E_R_TRIG)

Dieser Artikel beschreibt die 4diac IDE Subapplikation Uebung_080_S1 (Zähler zählt beim Einschalten des Schalters (IX + E_R_TRIG)).

----

![Uebung_080_S1_network](./Uebung_080_S1_network.svg)

## Ziel der Übung

Ein `E_CTU` zählt bei jedem Einschalten des Schalters an `I1`. Ein Taster an `I2` setzt zurück.

-----

## Beschreibung und Komponenten

Die Übung besteht aus der Subapplikation Uebung_080_S1.SUB, welche die folgende Bausteinstruktur verwendet:

### Verwendete Funktionsbausteine (FBs)

- **DigitalOutput_Q1**: Instanz des Typs logiBUS::io::DQ::logiBUS_QX.
  - Parameter QI = TRUE
  - Parameter Output = Output_Q1
- **E_CTU**: Instanz des Typs iec61499::events::E_CTU.
  - Parameter PV = UINT#5
- **DigitalInput_CLK_I2**: Instanz des Typs logiBUS::io::DI::logiBUS_IE.
  - Parameter QI = TRUE
  - Parameter Input = Input_I2
  - Parameter InputEvent = BUTTON_SINGLE_CLICK
- **Q_NumericValue**: Instanz des Typs isobus::UT::Q::Q_NumericValue.
  - Parameter u16ObjId = OutputNumber_N1
- **E_MERGE_2**: Instanz des Typs iec61499::events::E_MERGE_2.
- **Schalter_I1**: Instanz des Typs logiBUS::io::DI::logiBUS_IX.
  - Parameter QI = TRUE
  - Parameter Input = Input_I1
- **Schalter_TRIG**: Instanz des Typs iec61499::events::E_R_TRIG.

### Verbindungen

**Ereignisverbindungen**

- `DigitalInput_CLK_I2.IND` → `E_CTU.R`
- `E_CTU.CUO` → `E_MERGE_2.EI1`
- `E_CTU.RO` → `E_MERGE_2.EI2`
- `E_MERGE_2.EO` → `DigitalOutput_Q1.REQ`
- `E_MERGE_2.EO` → `Q_NumericValue.REQ`
- `Schalter_I1.IND` → `Schalter_TRIG.EI`
- `Schalter_TRIG.EO` → `E_CTU.CU`

**Datenverbindungen**

- `E_CTU.Q` → `DigitalOutput_Q1.OUT`
- `E_CTU.CV` → `Q_NumericValue.u32NewValue`
- `Schalter_I1.IN` → `Schalter_TRIG.QI`

-----

## Ablauf und erwartetes Verhalten

- Eingang `I1`: `logiBUS_IX` mit `E_R_TRIG`, die steigende Flanke geht auf `CU`.
- Taster an `I2` (`logiBUS_IE`, `BUTTON_SINGLE_CLICK`) setzt `R` zurück.
- `Q` liegt an `DigitalOutput_Q1`, der Zählerstand `CV` geht an `Q_NumericValue`.

Hinweis: Die Übung ist gebaut, aber noch nicht in der IDE und nicht auf Hardware getestet. Die Beschreibung stammt aus der Subapplikation und ihrem Kommentar, das Verhalten ist als erwartet zu lesen.

-----

## Lernziele

- Gezählt wird nur das Einschalten, nicht das Ausschalten.

## Siehe auch

- [Uebung_080](Uebung_080.md): Vorbild mit Taster

-----

## Zusammenfassung

Die Übung Uebung_080_S1 demonstriert die modulare IEC 61499 Architektur in 4diac IDE.
