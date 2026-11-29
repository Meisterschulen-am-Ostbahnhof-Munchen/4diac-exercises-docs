# Uebung_162_AX: Übung zu DS18B20: Temperatur messen, Q1 über 25 °C

Dieser Artikel beschreibt die 4diac IDE Subapplikation Uebung_162_AX (Übung zu DS18B20: Temperatur messen, Q1 über 25 °C).

----

![Uebung_162_AX_network](./Uebung_162_AX_network.svg)

## Ziel der Übung

Das Ziel dieser Übung ist die Umsetzung folgender Anforderung: **Übung zu DS18B20: Temperatur messen, Q1 über 25 °C**

-----

## Beschreibung und Komponenten

Die Übung besteht aus der Subapplikation Uebung_162_AX.SUB, welche die folgende Bausteinstruktur verwendet:

### Verwendete Funktionsbausteine (FBs)

- **Sensor_1**: Instanz des Typs logiBUS::onewire::DS18B20A.
  - Parameter QI = TRUE
  - Parameter ROM = LWORD#0
  - Parameter Index = 0
- **Grenze**: Instanz des Typs adapter::types::unidirectional::AR::initval::initval_AR.
  - Parameter INIT_VAL = 25.0
- **Warm**: Instanz des Typs adapter::iec61131::comparison::AR_GT.
- **DigitalOutput_Q1**: Instanz des Typs logiBUS::io::DQ::logiBUS_QXA.
  - Parameter QI = TRUE
  - Parameter Output = Output_Q1

-----

## Ablauf und erwartetes Verhalten (aus dem Kommentar im Netzwerk)

- IND nach jeder Messrunde (ca. 1 s, 12 Bit). Q1 an = wärmer als 25 °C (Sensor in der Hand anwärmen).
- Watch: QO (TRUE = Temp gültig, nur dann feuert der Plug Temp), STATUS, ROMO (ROM-Code des Sensors, für Übung 162b notieren).
- STATUS z. B. 'sensor not found', 'power-on value 85 C' (erste Messung noch nicht fertig), 'no 1-Wire bus on this board'.
- Weiter: Übung 162b (zwei Sensoren, einer per ROM-Code festgehalten).

Hinweis: Die Übung ist noch nicht auf Hardware getestet. Die Beschreibung stammt aus der Subapplikation und ihrem Kommentar, das Verhalten ist als erwartet zu lesen.

-----

## Zusammenfassung

Die Übung Uebung_162_AX demonstriert die modulare IEC 61499 Architektur in 4diac IDE.
