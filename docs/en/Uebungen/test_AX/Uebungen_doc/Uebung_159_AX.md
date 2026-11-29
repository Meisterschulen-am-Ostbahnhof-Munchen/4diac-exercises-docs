# Uebung_159_AX: Übung zu FsServer: eigener File Server im logiBUS (Gerät B)

This article describes the 4diac IDE sub-application Uebung_159_AX (Übung zu FsServer: eigener File Server im logiBUS (Gerät B)).

----

![Uebung_159_AX_network](./Uebung_159_AX_network.svg)

## Objective of the Exercise

The main objective of this exercise is to implement the following requirement: **Übung zu FsServer: eigener File Server im logiBUS (Gerät B)**

-----

## Description and Components

The exercise consists of the sub-application Uebung_159_AX.SUB, which uses the following function block structure:

### Instantiated Function Blocks (FBs)

- **Server**: Instance of type isobus::fs_server::FsServer.
- **Laeuft**: Instance of type adapter::conversion::unidirectional::AX_BOOL_TO_X.
- **DigitalOutput_Q1**: Instance of type logiBUS::io::DQ::logiBUS_QXA.
  - Parameter QI = TRUE
  - Parameter Output = Output_Q1
- **Umschalten**: Instance of type adapter::events::unidirectional::AX_T_FF.
- **DigitalOutput_Q2**: Instance of type logiBUS::io::DQ::logiBUS_QXA.
  - Parameter QI = TRUE
  - Parameter Output = Output_Q2

-----

## Sequence and expected behavior (from the comment in the network)

- Eigener File Server im logiBUS (FsServer), Gerät B. Gegenstück: Übung 159b auf Gerät A.
- Einschalten: PART_13_FS = 1 in /data/functionalities.ini, dann Neustart. Optional PART_13_FS_QUOTA_KB (1024) und PART_13_FS_BUS_SHARE (50).
- Volume \\LOGIBUS\ = /data/fs. Server-CF: NAME-Funktion 61, Herstellercode 1116, Adresse 0xF9.
- Q1 an = Server läuft (bRunning). Q2 schaltet bei jeder Datei um, die ein Client geschrieben hat (IND).
- Der Server läuft in der Firmware, auch ohne diesen Baustein. CHG kommt von selbst, wenn sich bRunning, u8Clients oder u8OpenFiles ändert. REQ liest den Status einmal nach INITO und nach jedem IND (u32UsedKB).
- Watch: bei IND sPath (z. B. /data/fs/IMPORT/test.txt) und u16Lost; nach CNF/CHG u8Clients (1, solange A arbeitet), u8OpenFiles, u32UsedKB, u32QuotaKB.
- Nur ein FsServer pro Gerät.

Note: The exercise has not been tested on hardware yet. The description comes from the sub-application and its comment, the behavior is to be read as expected.

-----

## Summary

Exercise Uebung_159_AX demonstrates the modular IEC 61499 architecture in 4diac IDE.
