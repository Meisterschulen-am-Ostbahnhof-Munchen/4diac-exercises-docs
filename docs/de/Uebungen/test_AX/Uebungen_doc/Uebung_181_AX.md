# Uebung_181_AX: Übung zu CTIS_LINK: CTIS-Partner anzeigen

Dieser Artikel beschreibt die 4diac IDE Subapplikation Uebung_181_AX (Übung zu CTIS_LINK: CTIS-Partner anzeigen).

----

![Uebung_181_AX_network](./Uebung_181_AX_network.svg)

## Ziel der Übung

Das Ziel dieser Übung ist die Umsetzung folgender Anforderung: **Übung zu CTIS_LINK: CTIS-Partner anzeigen**

-----

## Beschreibung und Komponenten

Die Übung besteht aus der Subapplikation Uebung_181_AX.SUB, welche die folgende Bausteinstruktur verwendet:

### Verwendete Funktionsbausteine (FBs)

- **Link**: Instanz des Typs logiBUS::ctis::CTIS_LINK.
  - Parameter QI = TRUE
- **Split**: Instanz des Typs logiBUS::ctis::CTIS_LINK_SPLIT.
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

- CTIS-Partner anzeigen (CTIS_LINK, CTIS_LINK_SPLIT, logiBUS_ctis).
- CTIS_LINK verbindet die Firmware über den Adapter CTIS mit CTIS_LINK_SPLIT, dort liegt jedes Signal als eigener Pin.
- Q3 an = ctis_link bereit (Link.QO). Bei QO = FALSE steht der Grund im STATUS, z. B. 'disabled ([ctis_link] enabled = 1 in functionalities.ini)'.
- PEER bei jeder Änderung: Q1 an = Partner 1 sendet, Q2 an = Partner 2 sendet (Zeitgrenze 600 ms).
- Watch: SA1/SA2 (Adresse, 255 = nie gesehen), DevClass1/DevClass2 (1 Traktor, 11 Anhänger, 13 CompCon). Ein Partner behält seinen Platz auch nach einem Adresswechsel.
- Weiter: 182 Kommando senden, 183 Kommando empfangen, 184 Kompressor.

Hinweis: Die Übung ist noch nicht auf Hardware getestet. Die Beschreibung stammt aus der Subapplikation und ihrem Kommentar, das Verhalten ist als erwartet zu lesen.

-----

## Zusammenfassung

Die Übung Uebung_181_AX demonstriert die modulare IEC 61499 Architektur in 4diac IDE.
