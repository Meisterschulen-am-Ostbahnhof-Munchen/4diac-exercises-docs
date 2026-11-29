# Uebung_163: Übung zu logiBUS_ENC_ID und logiBUS_QW_SERVO: Servo mit dem Drehgeber stellen

Dieser Artikel beschreibt die 4diac IDE Subapplikation Uebung_163 (Übung zu logiBUS_ENC_ID und logiBUS_QW_SERVO: Servo mit dem Drehgeber stellen).

----

![Uebung_163_network](./Uebung_163_network.svg)

## Ziel der Übung

Das Ziel dieser Übung ist die Umsetzung folgender Anforderung: **Übung zu logiBUS_ENC_ID und logiBUS_QW_SERVO: Servo mit dem Drehgeber stellen**

-----

## Beschreibung und Komponenten

Die Übung besteht aus der Subapplikation Uebung_163.SUB, welche die folgende Bausteinstruktur verwendet:

### Verwendete Funktionsbausteine (FBs)

- **Drehgeber_E1**: Instanz des Typs logiBUS::io::ENC::logiBUS_ENC_ID.
  - Parameter QI = TRUE
  - Parameter Encoder = Encoder_E1
  - Parameter Resolution = 1
  - Parameter TimeDelta = 0
  - Parameter TimeRateLimit = 50
- **Position**: Instanz des Typs iec61131::conversion::F_DWORD_TO_DINT.
- **Mal_5**: Instanz des Typs iec61131::arithmetic::F_MUL.
  - Parameter IN2 = DINT#5
- **Mal_5_DINT**: Instanz des Typs iec61131::selection::F_MOVE.
- **Plus_90**: Instanz des Typs iec61131::arithmetic::F_ADD.
  - Parameter IN2 = DINT#90
- **Plus_90_DINT**: Instanz des Typs iec61131::selection::F_MOVE.
- **Winkel**: Instanz des Typs iec61131::selection::F_LIMIT.
  - Parameter MN = DINT#0
  - Parameter MX = DINT#180
- **Winkel_DINT**: Instanz des Typs iec61131::selection::F_MOVE.
- **Mal_64255**: Instanz des Typs iec61131::arithmetic::F_MUL.
  - Parameter IN2 = DINT#64255
- **Mal_64255_DINT**: Instanz des Typs iec61131::selection::F_MOVE.
- **Durch_180**: Instanz des Typs iec61131::arithmetic::F_DIV.
  - Parameter IN2 = DINT#180
- **Als_WORD**: Instanz des Typs iec61131::conversion::F_DINT_TO_WORD.
- **Servo_Q1**: Instanz des Typs logiBUS::io::DO_SERVO::logiBUS_QW_SERVO.
  - Parameter QI = TRUE
  - Parameter Output = Output_Q1
  - Parameter FREQ = 50
  - Parameter PULSE_MIN = T#500us
  - Parameter PULSE_MAX = T#2500us
- **Winkel_UDINT**: Instanz des Typs iec61131::conversion::F_DINT_TO_UDINT.
- **Anzeige_N1**: Instanz des Typs isobus::UT::Q::Q_NumericValue.
  - Parameter u16ObjId = OutputNumber_N1
- **DigitalInput_CLK_I9**: Instanz des Typs logiBUS::io::DI::logiBUS_IE.
  - Parameter QI = TRUE
  - Parameter Input = Input_I9
  - Parameter InputEvent = BUTTON_SINGLE_CLICK

-----

## Ablauf und erwartetes Verhalten (aus dem Kommentar im Netzwerk)

- Servo mit dem Inkrementalgeber stellen (Servo an Q1).
- Position 0 = Mitte 90 Grad. Je Raste 5 Grad: ins Minus Richtung 0 Grad, ins Plus Richtung 180 Grad. F_LIMIT hält den Winkel zwischen 0 und 180 Grad.
- Winkel * 64255 / 180 ergibt OUT (0..16#FAFF) für logiBUS_QW_SERVO. Der Winkel steht am VT auf OutputNumber N1.
- Beim Start fragt INITO die Position einmal ab, der Servo fährt auf 90 Grad. I9 Klick: RST, zurück auf 90 Grad.
- PULSE_MIN/PULSE_MAX (hier 500/2500 us für 0/180 Grad) laut Datenblatt des Servos anpassen. Viele Servos machen mit 1000/2000 us nur etwa 90 Grad Weg.

Hinweis: Die Übung ist noch nicht auf Hardware getestet. Die Beschreibung stammt aus der Subapplikation und ihrem Kommentar, das Verhalten ist als erwartet zu lesen.

-----

## Zusammenfassung

Die Übung Uebung_163 demonstriert die modulare IEC 61499 Architektur in 4diac IDE.
