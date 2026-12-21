# Uebung_004a_S7_AX: Ein/Aus mit Schalter, Grundform mit Pegel (IX)

Dieser Artikel beschreibt die 4diac IDE Subapplikation Uebung_004a_S7_AX (Ein/Aus mit Schalter, Grundform mit Pegel (IX)).

----

![Uebung_004a_S7_AX_network](./Uebung_004a_S7_AX_network.svg)

## Ziel der Übung

Der Ausgang folgt dem Schalterpegel. Beim Start liest `INITO` → `REQ` den Schalter ein, damit auch ein schon eingeschalteter Schalter erkannt wird.

-----

## Beschreibung und Komponenten

Die Übung besteht aus der Subapplikation Uebung_004a_S7_AX.SUB, welche die folgende Bausteinstruktur verwendet:

### Verwendete Funktionsbausteine (FBs)

- **DigitalOutput_Q1**: Instanz des Typs logiBUS::io::DQ::logiBUS_QXA.
  - Parameter QI = TRUE
  - Parameter Output = Output_Q1
- **Schalter_I1**: Instanz des Typs logiBUS::io::DI::logiBUS_IXA.
  - Parameter QI = TRUE
  - Parameter Input = Input_I1

### Verbindungen

**Ereignisverbindungen**

- `Schalter_I1.INITO` → `Schalter_I1.REQ`

**Adapterverbindungen**

- `Schalter_I1.IN` → `DigitalOutput_Q1.OUT`

-----

## Ablauf und erwartetes Verhalten

- Eingang `I1`: `logiBUS_IX`, `IN` ist der Schalterzustand.
- `IN` liegt direkt an `OUT` von `DigitalOutput_Q1`, `IND` und `CNF` lösen `REQ` des Ausgangs aus.
- Nach `INIT` bedeutet `INITO` → `REQ`: Der Schalter wird beim Start einmal gelesen. Ohne diese Verbindung käme bei einem schon eingeschalteten Schalter kein `IND`.
- AX-Fassung: Die Bausteine sind über Adapter verbunden (`logiBUS_IXA`, `logiBUS_QXA`, `AX_…`). `logiBUS_IE` hat keine AX-Fassung und bleibt.

Hinweis: Die Übung ist gebaut, aber noch nicht in der IDE und nicht auf Hardware getestet. Die Beschreibung stammt aus der Subapplikation und ihrem Kommentar, das Verhalten ist als erwartet zu lesen.

-----

## Lernziele

- Der Schalter speichert den Zustand selbst, ein Flip-Flop ist nicht nötig. Der Ausgang folgt dem Schalter auch nach einem Neustart.
- Vergleich: die Variante mit Ereignissen (`IE`) steckt in `Uebung_006_S10`, die universale Fassung in `Uebung_006a5`.

## Siehe auch

- [Uebung_004a_AX](Uebung_004a_AX.md): Vorbild mit Klick
- [Uebung_001_AX](Uebung_001_AX.md): Pegel direkt auf den Ausgang

-----

## Zusammenfassung

Die Übung Uebung_004a_S7_AX demonstriert die modulare IEC 61499 Architektur in 4diac IDE.
