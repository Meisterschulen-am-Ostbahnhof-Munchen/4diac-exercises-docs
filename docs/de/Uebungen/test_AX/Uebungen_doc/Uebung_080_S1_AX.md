# Uebung_080_S1_AX: Zähler zählt beim Einschalten des Schalters (IX + E_R_TRIG)

Dieser Artikel beschreibt die 4diac IDE Subapplikation Uebung_080_S1_AX (Zähler zählt beim Einschalten des Schalters (IX + E_R_TRIG)).

----

![Uebung_080_S1_AX_network](./Uebung_080_S1_AX_network.svg)

## Ziel der Übung

Ein `E_CTU` zählt bei jedem Einschalten des Schalters an `I1`. Ein Taster an `I2` setzt zurück.

-----

## Beschreibung und Komponenten

Die Übung besteht aus der Subapplikation Uebung_080_S1_AX.SUB, welche die folgende Bausteinstruktur verwendet:

### Verwendete Funktionsbausteine (FBs)

- **DigitalOutput_Q1**: Instanz des Typs logiBUS::io::DQ::logiBUS_QXA.
  - Parameter QI = TRUE
  - Parameter Output = Output_Q1
- **AUI_CTU**: Instanz des Typs adapter::events::unidirectional::AUI_CTU.
- **DigitalInput_CLK_I2**: Instanz des Typs logiBUS::io::DI::logiBUS_IE.
  - Parameter QI = TRUE
  - Parameter Input = Input_I2
  - Parameter InputEvent = BUTTON_SINGLE_CLICK
- **AUI_TO_AUDI**: Instanz des Typs adapter::conversion::unidirectional::AUI_TO_AUDI.
- **Q_NumericValue_AUDI**: Instanz des Typs isobus::UT::Q::Q_NumericValue_AUDI.
  - Parameter u16ObjId = OutputNumber_N1
- **Schalter_I1**: Instanz des Typs logiBUS::io::DI::logiBUS_IXA.
  - Parameter QI = TRUE
  - Parameter Input = Input_I1
- **Schalter_TRIG**: Instanz des Typs adapter::events::unidirectional::AX_R_TRIG.

### Verbindungen

**Ereignisverbindungen**

- `DigitalInput_CLK_I2.IND` → `AUI_CTU.R`
- `Schalter_TRIG.EO` → `AUI_CTU.CU`

**Adapterverbindungen**

- `AUI_CTU.Q` → `DigitalOutput_Q1.OUT`
- `AUI_CTU.CV` → `AUI_TO_AUDI.AUI_IN`
- `AUI_TO_AUDI.AUDI_OUT` → `Q_NumericValue_AUDI.u32NewValue`
- `Schalter_I1.IN` → `Schalter_TRIG.QI`

-----

## Ablauf und erwartetes Verhalten

- Eingang `I1`: `logiBUS_IX` mit `E_R_TRIG`, die steigende Flanke geht auf `CU`.
- Taster an `I2` (`logiBUS_IE`, `BUTTON_SINGLE_CLICK`) setzt `R` zurück.
- `Q` liegt an `DigitalOutput_Q1`, der Zählerstand `CV` geht an `Q_NumericValue`.
- AX-Fassung: Die Bausteine sind über Adapter verbunden (`logiBUS_IXA`, `logiBUS_QXA`, `AX_…`). `logiBUS_IE` hat keine AX-Fassung und bleibt.

Hinweis: Die Übung ist gebaut, aber noch nicht in der IDE und nicht auf Hardware getestet. Die Beschreibung stammt aus der Subapplikation und ihrem Kommentar, das Verhalten ist als erwartet zu lesen.

-----

## Lernziele

- Gezählt wird nur das Einschalten, nicht das Ausschalten.

## Siehe auch

- [Uebung_080_AX](Uebung_080_AX.md): Vorbild mit Taster

-----

## Zusammenfassung

Die Übung Uebung_080_S1_AX demonstriert die modulare IEC 61499 Architektur in 4diac IDE.
