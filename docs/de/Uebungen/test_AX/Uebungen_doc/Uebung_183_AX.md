# Uebung_183_AX: Übung zu CTIS_LINK: Kommando der Partner empfangen

Dieser Artikel beschreibt die 4diac IDE Subapplikation Uebung_183_AX (Übung zu CTIS_LINK: Kommando der Partner empfangen).

----

![Uebung_183_AX_network](./Uebung_183_AX_network.svg)

## Ziel der Übung

Das Ziel dieser Übung ist die Umsetzung folgender Anforderung: **Übung zu CTIS_LINK: Kommando der Partner empfangen**

-----

## Beschreibung und Komponenten

Die Übung besteht aus der Subapplikation Uebung_183_AX.SUB, welche die folgende Bausteinstruktur verwendet:

### Verwendete Funktionsbausteine (FBs)

- **Link**: Instanz des Typs logiBUS::ctis::CTIS_LINK.
  - Parameter QI = TRUE
- **Split**: Instanz des Typs logiBUS::ctis::CTIS_LINK_SPLIT.
  - Parameter Compressor = FALSE
  - Parameter DiagPage = FALSE
  - Parameter VtActivated = TRUE
- **RCommand**: Instanz des Typs iec61131::conversion::F_USINT_TO_UINT.
- **Verteilen**: Instanz des Typs iec61499::events::E_DEMUX_4.
- **Strasse**: Instanz des Typs iec61499::events::E_SR.
- **Feld**: Instanz des Typs iec61499::events::E_SR.
- **Stopp**: Instanz des Typs iec61499::events::E_SR.
- **DigitalOutput_Q1_AX**: Instanz des Typs adapter::conversion::unidirectional::AX_BOOL_TO_X.
- **DigitalOutput_Q1**: Instanz des Typs logiBUS::io::DQ::logiBUS_QXA.
  - Parameter QI = TRUE
  - Parameter Output = Output_Q1
- **DigitalOutput_Q2_AX**: Instanz des Typs adapter::conversion::unidirectional::AX_BOOL_TO_X.
- **DigitalOutput_Q2**: Instanz des Typs logiBUS::io::DQ::logiBUS_QXA.
  - Parameter QI = TRUE
  - Parameter Output = Output_Q2
- **DigitalOutput_Q3_AX**: Instanz des Typs adapter::conversion::unidirectional::AX_BOOL_TO_X.
- **DigitalOutput_Q3**: Instanz des Typs logiBUS::io::DQ::logiBUS_QXA.
  - Parameter QI = TRUE
  - Parameter Output = Output_Q3

-----

## Ablauf und erwartetes Verhalten (aus dem Kommentar im Netzwerk)

- Kommando der Partner empfangen (CTIS_LINK_SPLIT, logiBUS_ctis). Gegenstück zu Übung 182 auf dem anderen Board.
- RCMD kommt nur bei einem geprüften Befehl (Flanke, beide Seiten VtActivated). RCommand: 1 Straße, 2 Feld, 3 Stopp. RSlot (Watch) = Partner 1 oder 2.
- E_DEMUX_4 verteilt den Befehl, je ein E_SR merkt ihn: Q1 an = Straße, Q2 an = Feld, Q3 an = Stopp.
- Den eigenen Zustand meldet SET bei jeder Änderung: PumpUp = Straße, PumpDown = Feld. Die Firmware sendet den letzten Stand alle 200 ms weiter, die Gegenseite sieht ihn in PumpUp1/PumpDown1.
- Nach INITO schickt SET einmal VtActivated = TRUE.

Hinweis: Die Übung ist noch nicht auf Hardware getestet. Die Beschreibung stammt aus der Subapplikation und ihrem Kommentar, das Verhalten ist als erwartet zu lesen.

-----

## Zusammenfassung

Die Übung Uebung_183_AX demonstriert die modulare IEC 61499 Architektur in 4diac IDE.
