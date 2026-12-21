# Uebung_061_S1_AX: Schrittkette mit Schalter starten und zurücksetzen (IX + E_RF_TRIG)

Dieser Artikel beschreibt die 4diac IDE Subapplikation Uebung_061_S1_AX (Schrittkette mit Schalter starten und zurücksetzen (IX + E_RF_TRIG)).

----

![Uebung_061_S1_AX_network](./Uebung_061_S1_AX_network.svg)

## Ziel der Übung

Die Zeitsteuerung mit vier Kanälen wird mit einem Schalter an `I1` gesteuert. Einschalten startet die Schrittkette, Ausschalten setzt sie zurück.

-----

## Beschreibung und Komponenten

Die Übung besteht aus der Subapplikation Uebung_061_S1_AX.SUB, welche die folgende Bausteinstruktur verwendet:

### Verwendete Funktionsbausteine (FBs)

- **DigitalOutput_Q1**: Instanz des Typs logiBUS::io::DQ::logiBUS_QXA.
  - Parameter QI = TRUE
  - Parameter Output = Output_Q1
- **DigitalOutput_Q2**: Instanz des Typs logiBUS::io::DQ::logiBUS_QXA.
  - Parameter QI = TRUE
  - Parameter Output = Output_Q2
- **DigitalOutput_Q3**: Instanz des Typs logiBUS::io::DQ::logiBUS_QXA.
  - Parameter QI = TRUE
  - Parameter Output = Output_Q3
- **DigitalOutput_Q4**: Instanz des Typs logiBUS::io::DQ::logiBUS_QXA.
  - Parameter QI = TRUE
  - Parameter Output = Output_Q4
- **E_TimeOut**: Instanz des Typs iec61499::events::E_TimeOut.
- **Q_NumericValue_AUDI**: Instanz des Typs isobus::UT::Q::Q_NumericValue_AUDI.
  - Parameter u16ObjId = OutputNumber_N1
- **AS_TO_AUDI**: Instanz des Typs adapter::conversion::unidirectional::AS_TO_AUDI.
- **sequence_block**: Instanz des Typs logiBUS::utils::sequence::timed::sequence_T_04_AX.
  - Parameter DT_S1_S2 = T#1s
  - Parameter DT_S2_S3 = T#1s
  - Parameter DT_S3_S4 = T#1s
  - Parameter DT_S4_START = T#1s
- **Schalter_I1**: Instanz des Typs logiBUS::io::DI::logiBUS_IXA.
  - Parameter QI = TRUE
  - Parameter Input = Input_I1
- **Schalter_TRIG**: Instanz des Typs adapter::events::unidirectional::AX_RF_TRIG.

### Verbindungen

**Ereignisverbindungen**

- `Schalter_TRIG.ER` → `sequence_block.START_S1`
- `Schalter_TRIG.EF` → `sequence_block.RESET`

**Adapterverbindungen**

- `sequence_block.STATE_NR` → `AS_TO_AUDI.AS_IN`
- `AS_TO_AUDI.AUDI_OUT` → `Q_NumericValue_AUDI.u32NewValue`
- `sequence_block.DO_S1` → `DigitalOutput_Q1.OUT`
- `sequence_block.DO_S2` → `DigitalOutput_Q2.OUT`
- `sequence_block.DO_S3` → `DigitalOutput_Q3.OUT`
- `sequence_block.DO_S4` → `DigitalOutput_Q4.OUT`
- `sequence_block.timeOut` → `E_TimeOut.TimeOutSocket`
- `Schalter_I1.IN` → `Schalter_TRIG.QI`

-----

## Ablauf und erwartetes Verhalten

- Eingang `I1`: `logiBUS_IX` mit `E_RF_TRIG`.
- Die steigende Flanke geht auf `START_S1`, die fallende auf `RESET` von `sequence_T_04`.
- Die Schritte schalten `Q1` bis `Q4`, die Schrittnummer geht an `Q_NumericValue`.
- AX-Fassung: Die Bausteine sind über Adapter verbunden (`logiBUS_IXA`, `logiBUS_QXA`, `AX_…`). `logiBUS_IE` hat keine AX-Fassung und bleibt.

Hinweis: Die Übung ist gebaut, aber noch nicht in der IDE und nicht auf Hardware getestet. Die Beschreibung stammt aus der Subapplikation und ihrem Kommentar, das Verhalten ist als erwartet zu lesen.

-----

## Lernziele

- Die Kette läuft, solange der Schalter „Ein“ ist. „Aus“ setzt zurück. Der vierte Eingang (`I4`) der Taster-Fassung entfällt.

## Siehe auch

- [Uebung_061_AX](Uebung_061_AX.md): Vorbild mit Taster

-----

## Zusammenfassung

Die Übung Uebung_061_S1_AX demonstriert die modulare IEC 61499 Architektur in 4diac IDE.
