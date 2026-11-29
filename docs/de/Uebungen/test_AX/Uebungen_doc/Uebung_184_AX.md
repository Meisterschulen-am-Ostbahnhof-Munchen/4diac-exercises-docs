# Uebung_184_AX: Übung zu CTIS_LINK: Kompressor anfordern (CompCon)

Dieser Artikel beschreibt die 4diac IDE Subapplikation Uebung_184_AX (Übung zu CTIS_LINK: Kompressor anfordern (CompCon)).

----

![Uebung_184_AX_network](./Uebung_184_AX_network.svg)

## Ziel der Übung

Das Ziel dieser Übung ist die Umsetzung folgender Anforderung: **Übung zu CTIS_LINK: Kompressor anfordern (CompCon)**

-----

## Beschreibung und Komponenten

Die Übung besteht aus der Subapplikation Uebung_184_AX.SUB, welche die folgende Bausteinstruktur verwendet:

### Verwendete Funktionsbausteine (FBs)

- **Link**: Instanz des Typs logiBUS::ctis::CTIS_LINK.
  - Parameter QI = TRUE
- **Split**: Instanz des Typs logiBUS::ctis::CTIS_LINK_SPLIT.
  - Parameter PumpUp = FALSE
  - Parameter PumpDown = FALSE
  - Parameter DiagPage = FALSE
  - Parameter VtActivated = TRUE
- **DigitalInput_CLK_I4**: Instanz des Typs logiBUS::io::DI::logiBUS_IE.
  - Parameter QI = TRUE
  - Parameter Input = Input_I4
  - Parameter InputEvent = BUTTON_SINGLE_CLICK
- **Anfordern**: Instanz des Typs iec61499::events::E_T_FF.
- **Kompressor**: Instanz des Typs iec61131::booleanOperators::OR_BOOL_2.
- **Ist_CompCon**: Instanz des Typs iec61131::comparison::F_EQ.
  - Parameter IN2 = USINT#13
- **DigitalOutput_Q1_AX**: Instanz des Typs adapter::conversion::unidirectional::AX_BOOL_TO_X.
- **DigitalOutput_Q1**: Instanz des Typs logiBUS::io::DQ::logiBUS_QXA.
  - Parameter QI = TRUE
  - Parameter Output = Output_Q1
- **DigitalOutput_Q2_AX**: Instanz des Typs adapter::conversion::unidirectional::AX_BOOL_TO_X.
- **DigitalOutput_Q2**: Instanz des Typs logiBUS::io::DQ::logiBUS_QXA.
  - Parameter QI = TRUE
  - Parameter Output = Output_Q2

-----

## Ablauf und erwartetes Verhalten (aus dem Kommentar im Netzwerk)

- Kompressor anfordern (CompCon, logiBUS_ctis). Dieselbe Übung auf beiden Boards, die Rolle kommt aus device.ini.
- Board A als CompCon (Device_class = 13): Q1 an = Kompressor laufen lassen, sobald Partner 1 oder 2 Compressor meldet.
- Board B als Ventilknoten (Device_class 1 oder 11): I4 Klick schaltet die eigene Anforderung um (SET.Compressor). Q2 an = Partner 1 ist das CompCon (DevClass1 = 13).
- Es gibt keine eigene Kompressor-Nachricht: CompCon ist ein normaler CTIS-Partner mit Device Class 13.

Hinweis: Die Übung ist noch nicht auf Hardware getestet. Die Beschreibung stammt aus der Subapplikation und ihrem Kommentar, das Verhalten ist als erwartet zu lesen.

-----

## Zusammenfassung

Die Übung Uebung_184_AX demonstriert die modulare IEC 61499 Architektur in 4diac IDE.
