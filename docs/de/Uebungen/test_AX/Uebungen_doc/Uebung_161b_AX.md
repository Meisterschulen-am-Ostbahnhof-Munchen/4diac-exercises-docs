# Uebung_161b_AX: Übung zu logiBUS_ENC_ID: Position am ISOBUS-VT anzeigen

Dieser Artikel beschreibt die 4diac IDE Subapplikation Uebung_161b_AX (Übung zu logiBUS_ENC_ID: Position am ISOBUS-VT anzeigen).

----

![Uebung_161b_AX_network](./Uebung_161b_AX_network.svg)

## Ziel der Übung

Das Ziel dieser Übung ist die Umsetzung folgender Anforderung: **Übung zu logiBUS_ENC_ID: Position am ISOBUS-VT anzeigen**

-----

## Beschreibung und Komponenten

Die Übung besteht aus der Subapplikation Uebung_161b_AX.SUB, welche die folgende Bausteinstruktur verwendet:

### Verwendete Funktionsbausteine (FBs)

- **Drehgeber_E1**: Instanz des Typs logiBUS::io::ENC::logiBUS_ENC_ID.
  - Parameter QI = TRUE
  - Parameter Encoder = Encoder_E1
  - Parameter Resolution = 1
  - Parameter TimeDelta = 0
  - Parameter TimeRateLimit = 50
- **Position**: Instanz des Typs iec61131::conversion::F_DWORD_TO_DINT.
- **Positiv**: Instanz des Typs iec61131::comparison::F_GT.
  - Parameter IN2 = DINT#0
- **Positiv_AX**: Instanz des Typs adapter::conversion::unidirectional::AX_BOOL_TO_X.
- **DigitalOutput_Q1**: Instanz des Typs logiBUS::io::DQ::logiBUS_QXA.
  - Parameter QI = TRUE
  - Parameter Output = Output_Q1
- **Als_REAL**: Instanz des Typs iec61131::conversion::F_DINT_TO_REAL.
- **Als_AR**: Instanz des Typs adapter::conversion::unidirectional::AR_REAL_TO_R.
- **Anzeige_N3**: Instanz des Typs isobus::UT::Q::Q_NumericValue_PHYSA.
  - Parameter stObj = OutputNumber_N3_N
- **DigitalInput_CLK_I9**: Instanz des Typs logiBUS::io::DI::logiBUS_IE.
  - Parameter QI = TRUE
  - Parameter Input = Input_I9
  - Parameter InputEvent = BUTTON_SINGLE_CLICK

-----

## Ablauf und erwartetes Verhalten (aus dem Kommentar im Netzwerk)

- Drehen: IND mit der Position in IN (DWORD). F_DWORD_TO_DINT macht daraus die vorzeichenbehaftete Position (Watch: Position.OUT).
- Q1 an = Position größer 0. I9 Klick: RST setzt die Position auf 0.
- VT: Die Position steht im Default-Pool auf OutputNumber N3 (Offset -100000, 2 Nachkommastellen, daher z. B. 12,00 und auch negativ). N1/N2 können keine negativen Werte.
- Resolution 1 = ein Schritt je Raste, 2 oder 4 = feiner. TimeRateLimit 50 ms: höchstens ein IND je 50 ms.
- Andere Boards melden STATUS 'this board has no encoder E1'.

Hinweis: Die Übung ist noch nicht auf Hardware getestet. Die Beschreibung stammt aus der Subapplikation und ihrem Kommentar, das Verhalten ist als erwartet zu lesen.

-----

## Zusammenfassung

Die Übung Uebung_161b_AX demonstriert die modulare IEC 61499 Architektur in 4diac IDE.
