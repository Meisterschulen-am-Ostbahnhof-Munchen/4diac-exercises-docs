# Uebung_162b_AX: Übung zu DS18B20: zwei Sensoren, einer per ROM-Code festgehalten

Dieser Artikel beschreibt die 4diac IDE Subapplikation Uebung_162b_AX (Übung zu DS18B20: zwei Sensoren, einer per ROM-Code festgehalten).

----

![Uebung_162b_AX_network](./Uebung_162b_AX_network.svg)

## Ziel der Übung

Das Ziel dieser Übung ist die Umsetzung folgender Anforderung: **Übung zu DS18B20: zwei Sensoren, einer per ROM-Code festgehalten**

-----

## Beschreibung und Komponenten

Die Übung besteht aus der Subapplikation Uebung_162b_AX.SUB, welche die folgende Bausteinstruktur verwendet:

### Verwendete Funktionsbausteine (FBs)

- **Sensor_1**: Instanz des Typs logiBUS::onewire::DS18B20A.
  - Parameter QI = TRUE
  - Parameter ROM = LWORD#0
  - Parameter Index = 0
- **Grenze_1**: Instanz des Typs adapter::types::unidirectional::AR::initval::initval_AR.
  - Parameter INIT_VAL = 25.0
- **Warm_1**: Instanz des Typs adapter::iec61131::comparison::AR_GT.
- **DigitalOutput_Q1**: Instanz des Typs logiBUS::io::DQ::logiBUS_QXA.
  - Parameter QI = TRUE
  - Parameter Output = Output_Q1
- **Sensor_2**: Instanz des Typs logiBUS::onewire::DS18B20A.
  - Parameter QI = TRUE
  - Parameter ROM = LWORD#0
  - Parameter Index = 1
- **Grenze_2**: Instanz des Typs adapter::types::unidirectional::AR::initval::initval_AR.
  - Parameter INIT_VAL = 25.0
- **Warm_2**: Instanz des Typs adapter::iec61131::comparison::AR_GT.
- **DigitalOutput_Q2**: Instanz des Typs logiBUS::io::DQ::logiBUS_QXA.
  - Parameter QI = TRUE
  - Parameter Output = Output_Q2

-----

## Ablauf und erwartetes Verhalten (aus dem Kommentar im Netzwerk)

- Sensor_1 nimmt den ersten Sensor der Suche (Index 0), Sensor_2 den zweiten (Index 1). Q1/Q2 an = wärmer als 25 °C.
- Die Suchreihenfolge hängt am ROM-Code. Kommt ein Sensor dazu, kann sich die Zuordnung ändern.
- Festhalten: Sensor_2.ROMO im Watch ablesen und als ROM (LWORD#16#...) bei Sensor_2 eintragen. Dann zählt Index nicht mehr.
- Watch: QO, STATUS, ROMO je Sensor (Temp nur bei QO = TRUE).

Hinweis: Die Übung ist noch nicht auf Hardware getestet. Die Beschreibung stammt aus der Subapplikation und ihrem Kommentar, das Verhalten ist als erwartet zu lesen.

-----

## Zusammenfassung

Die Übung Uebung_162b_AX demonstriert die modulare IEC 61499 Architektur in 4diac IDE.
