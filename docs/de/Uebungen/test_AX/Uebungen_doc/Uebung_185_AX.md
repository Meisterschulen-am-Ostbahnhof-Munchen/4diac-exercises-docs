# Uebung_185_AX: Acht Impulszähler: I1-I4 PI_ID, I5-I8 PI_SLOW_ID

Dieser Artikel beschreibt die 4diac IDE Subapplikation Uebung_185_AX (Acht Impulszähler: I1-I4 PI_ID, I5-I8 PI_SLOW_ID).

----

![Uebung_185_AX_network](./Uebung_185_AX_network.svg)

## Ziel der Übung

Das Ziel dieser Übung ist die Umsetzung folgender Anforderung: **Acht Impulszähler: I1-I4 PI_ID, I5-I8 PI_SLOW_ID**

-----

## Beschreibung und Komponenten

Die Übung besteht aus der Subapplikation Uebung_185_AX.SUB, welche die folgende Bausteinstruktur verwendet:

### Verwendete Funktionsbausteine (FBs)

- **PulseInput_I1**: Instanz des Typs logiBUS::io::PI::logiBUS_PI_ID.
  - Parameter QI = TRUE
  - Parameter Input = PulseInput_I1
  - Parameter ImpulseDelta = 100
  - Parameter TimeDelta = 1000
  - Parameter TimeRateLimit = 100
- **DigitalOutput_Q1_AX**: Instanz des Typs adapter::conversion::unidirectional::AX_BOOL_TO_X.
- **DigitalOutput_Q1**: Instanz des Typs logiBUS::io::DQ::logiBUS_QXA.
  - Parameter QI = TRUE
  - Parameter Output = Output_Q1
- **PulseInput_I2**: Instanz des Typs logiBUS::io::PI::logiBUS_PI_ID.
  - Parameter QI = TRUE
  - Parameter Input = PulseInput_I2
  - Parameter ImpulseDelta = 100
  - Parameter TimeDelta = 1000
  - Parameter TimeRateLimit = 100
- **DigitalOutput_Q2_AX**: Instanz des Typs adapter::conversion::unidirectional::AX_BOOL_TO_X.
- **DigitalOutput_Q2**: Instanz des Typs logiBUS::io::DQ::logiBUS_QXA.
  - Parameter QI = TRUE
  - Parameter Output = Output_Q2
- **PulseInput_I3**: Instanz des Typs logiBUS::io::PI::logiBUS_PI_ID.
  - Parameter QI = TRUE
  - Parameter Input = PulseInput_I3
  - Parameter ImpulseDelta = 100
  - Parameter TimeDelta = 1000
  - Parameter TimeRateLimit = 100
- **DigitalOutput_Q3_AX**: Instanz des Typs adapter::conversion::unidirectional::AX_BOOL_TO_X.
- **DigitalOutput_Q3**: Instanz des Typs logiBUS::io::DQ::logiBUS_QXA.
  - Parameter QI = TRUE
  - Parameter Output = Output_Q3
- **PulseInput_I4**: Instanz des Typs logiBUS::io::PI::logiBUS_PI_ID.
  - Parameter QI = TRUE
  - Parameter Input = PulseInput_I4
  - Parameter ImpulseDelta = 100
  - Parameter TimeDelta = 1000
  - Parameter TimeRateLimit = 100
- **DigitalOutput_Q4_AX**: Instanz des Typs adapter::conversion::unidirectional::AX_BOOL_TO_X.
- **DigitalOutput_Q4**: Instanz des Typs logiBUS::io::DQ::logiBUS_QXA.
  - Parameter QI = TRUE
  - Parameter Output = Output_Q4
- **PulseInput_I5**: Instanz des Typs logiBUS::io::PI::logiBUS_PI_SLOW_ID.
  - Parameter QI = TRUE
  - Parameter Input = PulseInput_I5
  - Parameter ImpulseDelta = 100
  - Parameter TimeDelta = 1000
  - Parameter TimeRateLimit = 100
- **DigitalOutput_Q5_AX**: Instanz des Typs adapter::conversion::unidirectional::AX_BOOL_TO_X.
- **DigitalOutput_Q5**: Instanz des Typs logiBUS::io::DQ::logiBUS_QXA.
  - Parameter QI = TRUE
  - Parameter Output = Output_Q5
- **PulseInput_I6**: Instanz des Typs logiBUS::io::PI::logiBUS_PI_SLOW_ID.
  - Parameter QI = TRUE
  - Parameter Input = PulseInput_I6
  - Parameter ImpulseDelta = 100
  - Parameter TimeDelta = 1000
  - Parameter TimeRateLimit = 100
- **DigitalOutput_Q6_AX**: Instanz des Typs adapter::conversion::unidirectional::AX_BOOL_TO_X.
- **DigitalOutput_Q6**: Instanz des Typs logiBUS::io::DQ::logiBUS_QXA.
  - Parameter QI = TRUE
  - Parameter Output = Output_Q6
- **PulseInput_I7**: Instanz des Typs logiBUS::io::PI::logiBUS_PI_SLOW_ID.
  - Parameter QI = TRUE
  - Parameter Input = PulseInput_I7
  - Parameter ImpulseDelta = 100
  - Parameter TimeDelta = 1000
  - Parameter TimeRateLimit = 100
- **DigitalOutput_Q7_AX**: Instanz des Typs adapter::conversion::unidirectional::AX_BOOL_TO_X.
- **DigitalOutput_Q7**: Instanz des Typs logiBUS::io::DQ::logiBUS_QXA.
  - Parameter QI = TRUE
  - Parameter Output = Output_Q7
- **PulseInput_I8**: Instanz des Typs logiBUS::io::PI::logiBUS_PI_SLOW_ID.
  - Parameter QI = TRUE
  - Parameter Input = PulseInput_I8
  - Parameter ImpulseDelta = 100
  - Parameter TimeDelta = 1000
  - Parameter TimeRateLimit = 100
- **DigitalOutput_Q8_AX**: Instanz des Typs adapter::conversion::unidirectional::AX_BOOL_TO_X.
- **DigitalOutput_Q8**: Instanz des Typs logiBUS::io::DQ::logiBUS_QXA.
  - Parameter QI = TRUE
  - Parameter Output = Output_Q8

-----

## Ablauf und erwartetes Verhalten (aus dem Kommentar im Netzwerk)

- I1-I4: logiBUS_PI_ID, PCNT-Hardwarezähler, schnell (I1/I2 bis ca. 20 kHz).
- I5-I8: logiBUS_PI_SLOW_ID, Zählung per GPIO-Interrupt, nur niedrige Frequenzen (ca. 2 kHz, geschätzt).
- Qn an = Zähler n läuft (QO). Watch: IN = Zählerstand, STATUS bei QO = FALSE.
- Mit logiBUS_PI_ID auf allen acht Eingängen laufen auf ESP32-P4/S3 nur vier (4 PCNT-Units).

Hinweis: Die Übung ist noch nicht auf Hardware getestet. Die Beschreibung stammt aus der Subapplikation und ihrem Kommentar, das Verhalten ist als erwartet zu lesen.

-----

## Zusammenfassung

Die Übung Uebung_185_AX demonstriert die modulare IEC 61499 Architektur in 4diac IDE.
