# Uebung_186_AX: Frequenz in Hz an I5-I8 mit PI_FREQ_IDA

Dieser Artikel beschreibt die 4diac IDE Subapplikation Uebung_186_AX (Frequenz in Hz an I5-I8 mit PI_FREQ_IDA).

----

![Uebung_186_AX_network](./Uebung_186_AX_network.svg)

## Ziel der Übung

Das Ziel dieser Übung ist die Umsetzung folgender Anforderung: **Frequenz in Hz an I5-I8 mit PI_FREQ_IDA**

-----

## Beschreibung und Komponenten

Die Übung besteht aus der Subapplikation Uebung_186_AX.SUB, welche die folgende Bausteinstruktur verwendet:

### Verwendete Funktionsbausteine (FBs)

- **PulseInput_I5**: Instanz des Typs logiBUS::io::PI::logiBUS_PI_FREQ_IDA.
  - Parameter QI = TRUE
  - Parameter Input = PulseInput_I5
  - Parameter ImpulseDelta = 0
  - Parameter TimeDelta = 250
  - Parameter TimeRateLimit = 100
  - Parameter Timeout = 0
- **GT_0_I5**: Instanz des Typs MyLib::sys::AR_GT_0.
- **DigitalOutput_Q5**: Instanz des Typs logiBUS::io::DQ::logiBUS_QXA.
  - Parameter QI = TRUE
  - Parameter Output = Output_Q5
- **PulseInput_I6**: Instanz des Typs logiBUS::io::PI::logiBUS_PI_FREQ_IDA.
  - Parameter QI = TRUE
  - Parameter Input = PulseInput_I6
  - Parameter ImpulseDelta = 0
  - Parameter TimeDelta = 250
  - Parameter TimeRateLimit = 100
  - Parameter Timeout = 0
- **GT_0_I6**: Instanz des Typs MyLib::sys::AR_GT_0.
- **DigitalOutput_Q6**: Instanz des Typs logiBUS::io::DQ::logiBUS_QXA.
  - Parameter QI = TRUE
  - Parameter Output = Output_Q6
- **PulseInput_I7**: Instanz des Typs logiBUS::io::PI::logiBUS_PI_FREQ_IDA.
  - Parameter QI = TRUE
  - Parameter Input = PulseInput_I7
  - Parameter ImpulseDelta = 0
  - Parameter TimeDelta = 250
  - Parameter TimeRateLimit = 100
  - Parameter Timeout = 0
- **GT_0_I7**: Instanz des Typs MyLib::sys::AR_GT_0.
- **DigitalOutput_Q7**: Instanz des Typs logiBUS::io::DQ::logiBUS_QXA.
  - Parameter QI = TRUE
  - Parameter Output = Output_Q7
- **PulseInput_I8**: Instanz des Typs logiBUS::io::PI::logiBUS_PI_FREQ_IDA.
  - Parameter QI = TRUE
  - Parameter Input = PulseInput_I8
  - Parameter ImpulseDelta = 0
  - Parameter TimeDelta = 250
  - Parameter TimeRateLimit = 100
  - Parameter Timeout = 0
- **GT_0_I8**: Instanz des Typs MyLib::sys::AR_GT_0.
- **DigitalOutput_Q8**: Instanz des Typs logiBUS::io::DQ::logiBUS_QXA.
  - Parameter QI = TRUE
  - Parameter Output = Output_Q8

-----

## Ablauf und erwartetes Verhalten (aus dem Kommentar im Netzwerk)

- I5-I8: logiBUS_PI_FREQ_IDA, Frequenz in Hz (Adapter IN, AR), per GPIO-Interrupt.
- Qn an = Frequenz an In größer 0 Hz. Watch: IN = Frequenz, STATUS bei QO = FALSE.
- Ohne Flanken fällt IN schnell ab, nach Timeout (0 = 2 x TimeDelta) ist IN = 0.

Hinweis: Die Übung ist noch nicht auf Hardware getestet. Die Beschreibung stammt aus der Subapplikation und ihrem Kommentar, das Verhalten ist als erwartet zu lesen.

-----

## Zusammenfassung

Die Übung Uebung_186_AX demonstriert die modulare IEC 61499 Architektur in 4diac IDE.
