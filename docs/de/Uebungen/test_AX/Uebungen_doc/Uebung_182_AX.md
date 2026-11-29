# Uebung_182_AX: Übung zu CTIS_LINK: Kommando an die Partner senden

Dieser Artikel beschreibt die 4diac IDE Subapplikation Uebung_182_AX (Übung zu CTIS_LINK: Kommando an die Partner senden).

----

![Uebung_182_AX_network](./Uebung_182_AX_network.svg)

## Ziel der Übung

Das Ziel dieser Übung ist die Umsetzung folgender Anforderung: **Übung zu CTIS_LINK: Kommando an die Partner senden**

-----

## Beschreibung und Komponenten

Die Übung besteht aus der Subapplikation Uebung_182_AX.SUB, welche die folgende Bausteinstruktur verwendet:

### Verwendete Funktionsbausteine (FBs)

- **Link**: Instanz des Typs logiBUS::ctis::CTIS_LINK.
  - Parameter QI = TRUE
- **Split**: Instanz des Typs logiBUS::ctis::CTIS_LINK_SPLIT.
  - Parameter Compressor = FALSE
  - Parameter PumpUp = FALSE
  - Parameter PumpDown = FALSE
  - Parameter DiagPage = FALSE
  - Parameter VtActivated = TRUE
- **DigitalInput_CLK_I1**: Instanz des Typs logiBUS::io::DI::logiBUS_IE.
  - Parameter QI = TRUE
  - Parameter Input = Input_I1
  - Parameter InputEvent = BUTTON_SINGLE_CLICK
- **DigitalInput_CLK_I2**: Instanz des Typs logiBUS::io::DI::logiBUS_IE.
  - Parameter QI = TRUE
  - Parameter Input = Input_I2
  - Parameter InputEvent = BUTTON_SINGLE_CLICK
- **DigitalInput_CLK_I3**: Instanz des Typs logiBUS::io::DI::logiBUS_IE.
  - Parameter QI = TRUE
  - Parameter Input = Input_I3
  - Parameter InputEvent = BUTTON_SINGLE_CLICK
- **Befehl**: Instanz des Typs iec61499::events::E_MUX_4.
- **Command**: Instanz des Typs iec61131::conversion::F_UINT_TO_USINT.
- **DigitalOutput_Q1_AX**: Instanz des Typs adapter::conversion::unidirectional::AX_BOOL_TO_X.
- **DigitalOutput_Q1**: Instanz des Typs logiBUS::io::DQ::logiBUS_QXA.
  - Parameter QI = TRUE
  - Parameter Output = Output_Q1

-----

## Ablauf und erwartetes Verhalten (aus dem Kommentar im Netzwerk)

- Kommando an die Partner senden (CTIS_LINK_SPLIT, logiBUS_ctis).
- Nach INITO schickt SET einmal den eigenen Stand mit VtActivated = TRUE. Ohne das nimmt die Gegenseite keine Befehle an: Befehle gehen nur durch, wenn BEIDE Seiten VtActivated haben.
- I1 Klick: Straße (Command 1), I2: Feld (2), I3: Stopp (3). E_MUX_4 liefert die Nummer als K, jeder Klick schickt ein CMD.
- Ein Befehl geht als Impuls in einer Nachricht raus (Takt 200 ms). Kommt vor dem Senden ein neuer Befehl, ersetzt er den alten.
- Q1 an = Partner 1 online. Auf dem anderen Board Übung 183 laden, dort kommt der Befehl als RCMD an.

Hinweis: Die Übung ist noch nicht auf Hardware getestet. Die Beschreibung stammt aus der Subapplikation und ihrem Kommentar, das Verhalten ist als erwartet zu lesen.

-----

## Zusammenfassung

Die Übung Uebung_182_AX demonstriert die modulare IEC 61499 Architektur in 4diac IDE.
