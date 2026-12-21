# Uebung_006_S2_AX: SR-Flip-Flop mit zwei Schaltern (IX + E_R_TRIG, steigende Flanke)

Dieser Artikel beschreibt die 4diac IDE Subapplikation Uebung_006_S2_AX (SR-Flip-Flop mit zwei Schaltern (IX + E_R_TRIG, steigende Flanke)).

----

![Uebung_006_S2_AX_network](./Uebung_006_S2_AX_network.svg)

## Ziel der Übung

START (`I1`) und STOP (`I2`) setzen und löschen ein SR-Flip-Flop mit einer Flanke statt dem Klick. Eingänge je: `logiBUS_IX` mit `E_R_TRIG` (steigende Flanke).

-----

## Beschreibung und Komponenten

Die Übung besteht aus der Subapplikation Uebung_006_S2_AX.SUB, welche die folgende Bausteinstruktur verwendet:

### Verwendete Funktionsbausteine (FBs)

- **DigitalOutput_Q1**: Instanz des Typs logiBUS::io::DQ::logiBUS_QXA.
  - Parameter QI = TRUE
  - Parameter Output = Output_Q1
- **START**: Instanz des Typs logiBUS::io::DI::logiBUS_IXA.
  - Parameter QI = TRUE
  - Parameter Input = Input_I1
- **START_TRIG**: Instanz des Typs adapter::events::unidirectional::AX_R_TRIG.
- **STOP**: Instanz des Typs logiBUS::io::DI::logiBUS_IXA.
  - Parameter QI = TRUE
  - Parameter Input = Input_I2
- **STOP_TRIG**: Instanz des Typs adapter::events::unidirectional::AX_R_TRIG.
- **AX_SR**: Instanz des Typs adapter::events::unidirectional::AX_SR.

### Verbindungen

**Ereignisverbindungen**

- `START_TRIG.EO` → `AX_SR.S`
- `STOP_TRIG.EO` → `AX_SR.R`

**Adapterverbindungen**

- `START.IN` → `START_TRIG.QI`
- `STOP.IN` → `STOP_TRIG.QI`
- `AX_SR.Q` → `DigitalOutput_Q1.OUT`

-----

## Ablauf und erwartetes Verhalten

- `START` an `I1` und `STOP` an `I2`: je `logiBUS_IX` mit `E_R_TRIG` (steigende Flanke).
- Die steigende Flanke von `START` setzt `S`, die von `STOP` setzt `R` des `E_SR`.
- Der Ausgang `Q` liegt an `DigitalOutput_Q1`.
- AX-Fassung: Die Bausteine sind über Adapter verbunden (`logiBUS_IXA`, `logiBUS_QXA`, `AX_…`). `logiBUS_IE` hat keine AX-Fassung und bleibt.

Hinweis: Die Übung ist gebaut, aber noch nicht in der IDE und nicht auf Hardware getestet. Die Beschreibung stammt aus der Subapplikation und ihrem Kommentar, das Verhalten ist als erwartet zu lesen.

-----

## Lernziele

- Mit Schaltern setzt schon das Einschalten (S2/S4), das Ausschalten (S3/S5) oder beides (S1/S6).
- Bei S1 und S6 setzt auch das Ausschalten von `START`. Ist schon gesetzt, ändert das nichts mehr.

## Siehe auch

- [Uebung_006_AX](Uebung_006_AX.md): Vorbild mit Klick

-----

## Zusammenfassung

Die Übung Uebung_006_S2_AX demonstriert die modulare IEC 61499 Architektur in 4diac IDE.
