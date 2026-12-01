# Uebung_186: Frequenz in Hz an I5-I8 mit PI_FREQ_ID

Dieser Artikel beschreibt die 4diac IDE Subapplikation Uebung_186 (Frequenz in Hz an I5-I8 mit PI_FREQ_ID).

----

![Uebung_186_network](./Uebung_186_network.svg)

## Ziel der Übung

Das Ziel dieser Übung ist die Umsetzung folgender Anforderung: **Frequenz in Hz an I5-I8 mit PI_FREQ_ID**

-----

## Beschreibung und Komponenten

Die Übung besteht aus der Subapplikation Uebung_186.SUB, welche die folgende Bausteinstruktur verwendet:

### Verwendete Funktionsbausteine (FBs)

- **PulseInput_I5**: Instanz des Typs logiBUS::io::PI::logiBUS_PI_FREQ_ID.
  - Parameter QI = TRUE
  - Parameter Input = PulseInput_I5
  - Parameter ImpulseDelta = 0
  - Parameter TimeDelta = 250
  - Parameter TimeRateLimit = 100
  - Parameter Timeout = 0
- **F_GT_I5**: Instanz des Typs iec61131::comparison::F_GT.
  - Parameter IN2 = REAL#0.0
- **DigitalOutput_Q5**: Instanz des Typs logiBUS::io::DQ::logiBUS_QX.
  - Parameter QI = TRUE
  - Parameter Output = Output_Q5
- **PulseInput_I6**: Instanz des Typs logiBUS::io::PI::logiBUS_PI_FREQ_ID.
  - Parameter QI = TRUE
  - Parameter Input = PulseInput_I6
  - Parameter ImpulseDelta = 0
  - Parameter TimeDelta = 250
  - Parameter TimeRateLimit = 100
  - Parameter Timeout = 0
- **F_GT_I6**: Instanz des Typs iec61131::comparison::F_GT.
  - Parameter IN2 = REAL#0.0
- **DigitalOutput_Q6**: Instanz des Typs logiBUS::io::DQ::logiBUS_QX.
  - Parameter QI = TRUE
  - Parameter Output = Output_Q6
- **PulseInput_I7**: Instanz des Typs logiBUS::io::PI::logiBUS_PI_FREQ_ID.
  - Parameter QI = TRUE
  - Parameter Input = PulseInput_I7
  - Parameter ImpulseDelta = 0
  - Parameter TimeDelta = 250
  - Parameter TimeRateLimit = 100
  - Parameter Timeout = 0
- **F_GT_I7**: Instanz des Typs iec61131::comparison::F_GT.
  - Parameter IN2 = REAL#0.0
- **DigitalOutput_Q7**: Instanz des Typs logiBUS::io::DQ::logiBUS_QX.
  - Parameter QI = TRUE
  - Parameter Output = Output_Q7
- **PulseInput_I8**: Instanz des Typs logiBUS::io::PI::logiBUS_PI_FREQ_ID.
  - Parameter QI = TRUE
  - Parameter Input = PulseInput_I8
  - Parameter ImpulseDelta = 0
  - Parameter TimeDelta = 250
  - Parameter TimeRateLimit = 100
  - Parameter Timeout = 0
- **F_GT_I8**: Instanz des Typs iec61131::comparison::F_GT.
  - Parameter IN2 = REAL#0.0
- **DigitalOutput_Q8**: Instanz des Typs logiBUS::io::DQ::logiBUS_QX.
  - Parameter QI = TRUE
  - Parameter Output = Output_Q8

-----

## Ablauf und erwartetes Verhalten (aus dem Kommentar im Netzwerk)

- I5-I8: logiBUS_PI_FREQ_ID, Frequenz in Hz (IN, REAL), per GPIO-Interrupt.
- Qn an = Frequenz an In größer 0 Hz. Watch: IN = Frequenz, STATUS bei QO = FALSE.
- Ohne Flanken fällt IN schnell ab, nach Timeout (0 = 2 x TimeDelta) ist IN = 0.

Hinweis: Die Übung ist noch nicht auf Hardware getestet. Die Beschreibung stammt aus der Subapplikation und ihrem Kommentar, das Verhalten ist als erwartet zu lesen.

-----

## Zusammenfassung

Die Übung Uebung_186 demonstriert die modulare IEC 61499 Architektur in 4diac IDE.
