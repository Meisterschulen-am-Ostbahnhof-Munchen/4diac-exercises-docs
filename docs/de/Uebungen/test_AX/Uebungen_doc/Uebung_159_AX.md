# Uebung_159_AX: Übung zu FsServer: eigener File Server im logiBUS (Gerät B)

Dieser Artikel beschreibt die 4diac IDE Subapplikation Uebung_159_AX (Übung zu FsServer: eigener File Server im logiBUS (Gerät B)).

----

![Uebung_159_AX_network](./Uebung_159_AX_network.svg)

## Ziel der Übung

Das Ziel dieser Übung ist die Umsetzung folgender Anforderung: **Übung zu FsServer: eigener File Server im logiBUS (Gerät B)**

-----

## Beschreibung und Komponenten

Die Übung besteht aus der Subapplikation Uebung_159_AX.SUB, welche die folgende Bausteinstruktur verwendet:

### Verwendete Funktionsbausteine (FBs)

- **Server**: Instanz des Typs isobus::fs_server::FsServer.
- **Laeuft**: Instanz des Typs adapter::conversion::unidirectional::AX_BOOL_TO_X.
- **DigitalOutput_Q1**: Instanz des Typs logiBUS::io::DQ::logiBUS_QXA.
  - Parameter QI = TRUE
  - Parameter Output = Output_Q1
- **Umschalten**: Instanz des Typs adapter::events::unidirectional::AX_T_FF.
- **DigitalOutput_Q2**: Instanz des Typs logiBUS::io::DQ::logiBUS_QXA.
  - Parameter QI = TRUE
  - Parameter Output = Output_Q2

-----

## Ablauf und erwartetes Verhalten (aus dem Kommentar im Netzwerk)

- Eigener File Server im logiBUS (FsServer), Gerät B. Gegenstück: Übung 159b auf Gerät A.
- Einschalten: PART_13_FS = 1 in /data/functionalities.ini, dann Neustart. Optional PART_13_FS_QUOTA_KB (1024) und PART_13_FS_BUS_SHARE (50).
- Volume \\LOGIBUS\ = /data/fs. Server-CF: NAME-Funktion 61, Herstellercode 1116, Adresse 0xF9.
- Q1 an = Server läuft (bRunning). Q2 schaltet bei jeder Datei um, die ein Client geschrieben hat (IND).
- Der Server läuft in der Firmware, auch ohne diesen Baustein. CHG kommt von selbst, wenn sich bRunning, u8Clients oder u8OpenFiles ändert. REQ liest den Status einmal nach INITO und nach jedem IND (u32UsedKB).
- Watch: bei IND sPath (z. B. /data/fs/IMPORT/test.txt) und u16Lost; nach CNF/CHG u8Clients (1, solange A arbeitet), u8OpenFiles, u32UsedKB, u32QuotaKB.
- Nur ein FsServer pro Gerät.

Hinweis: Die Übung ist noch nicht auf Hardware getestet. Die Beschreibung stammt aus der Subapplikation und ihrem Kommentar, das Verhalten ist als erwartet zu lesen.

-----

## Zusammenfassung

Die Übung Uebung_159_AX demonstriert die modulare IEC 61499 Architektur in 4diac IDE.
