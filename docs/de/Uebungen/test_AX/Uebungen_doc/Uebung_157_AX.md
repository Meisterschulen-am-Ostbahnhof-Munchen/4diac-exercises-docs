# Uebung_157_AX: Übung zu FsInfo/FsDir: File Server abfragen und Verzeichnis listen

Dieser Artikel beschreibt die 4diac IDE Subapplikation Uebung_157_AX (Übung zu FsInfo/FsDir: File Server abfragen und Verzeichnis listen).

----

![Uebung_157_AX_network](./Uebung_157_AX_network.svg)

## Ziel der Übung

Das Ziel dieser Übung ist die Umsetzung folgender Anforderung: **Übung zu FsInfo/FsDir: File Server abfragen und Verzeichnis listen**

-----

## Beschreibung und Komponenten

Die Übung besteht aus der Subapplikation Uebung_157_AX.SUB, welche die folgende Bausteinstruktur verwendet:

### Verwendete Funktionsbausteine (FBs)

- **NmGetCfInfo**: Instanz des Typs isobus::pgn::NmGetCfInfo.
  - Parameter u8CanIdx = NODE1
  - Parameter member = network
  - Parameter address = FS_ADD
  - Parameter mask = FS_FLT
- **NetEv_DEMUX**: Instanz des Typs eclipse4diac::convert::STRUCT_DEMUX.
- **NetEv_Install**: Untergeordnete Subapplikation (SubApp) MyLib::sys::NetEv_Install_Filter.
- **Server_merken**: Instanz des Typs iec61131::selection::F_MOVE.
- **Server_da**: Instanz des Typs adapter::events::unidirectional::AX_SR.
- **DigitalInput_CLK_I1**: Instanz des Typs logiBUS::io::DI::logiBUS_IE.
  - Parameter QI = TRUE
  - Parameter Input = Input_I1
  - Parameter InputEvent = BUTTON_SINGLE_CLICK
- **Nur_mit_Server**: Instanz des Typs adapter::events::unidirectional::AX_E_PERMIT.
- **Info**: Instanz des Typs isobus::fs::FsInfo.
  - Parameter sVolume = ''
- **Namen**: Instanz des Typs eclipse4diac::convert::providers::PROVIDE_ARR_0016_STRING.
- **Groessen**: Instanz des Typs eclipse4diac::convert::providers::PROVIDE_ARR_0016_UDINT.
- **Attribute**: Instanz des Typs eclipse4diac::convert::providers::PROVIDE_ARR_0016_BYTE.
- **Geaendert**: Instanz des Typs eclipse4diac::convert::providers::PROVIDE_ARR_0016_DATE_AND_TIME.
- **Liste**: Instanz des Typs isobus::fs::FsDir.
  - Parameter sRemotePath = FS_WURZEL
  - Parameter bHidden = FALSE
- **Ergebnis**: Instanz des Typs adapter::events::unidirectional::AX_SR.
- **DigitalOutput_Q1**: Instanz des Typs logiBUS::io::DQ::logiBUS_QXA.
  - Parameter QI = TRUE
  - Parameter Output = Output_Q1

Die Übung nutzt das gemeinsame Muster mit `NmGetCfInfo` (IND/RSP): `IND` löst `STRUCT_DEMUX` aus, `NetEv_Install` verarbeitet das Ereignis und quittiert mit `RSP`.

-----

## Ablauf und erwartetes Verhalten (aus dem Kommentar im Netzwerk)

- File Server: Eigenschaften abfragen und Verzeichnis listen (FsInfo, FsDir)
- NmGetCfInfo (network, Filter FS_ADD/FS_FLT = NAME-Funktion 61) meldet den File Server, z. B. CCI 1200 mit USB-Stick.
- I1 Klick (nur mit Server): FsInfo, dann FsDir auf FS_WURZEL ('.'). Q1 an = fertig, Q1 aus = Fehler.
- Watch Info: u8Version, u8VolumeStatus (255 = meldet keinen), u32TotalKB, u32FreeKB. Watch Liste: u16Count, asName, au32Size (logibus_test.txt aus Übung 156: 24 Byte).
- Bei ERR s16Status und u16FsError. Mehr als 16 Einträge: ERR mit E_OVERFLOW (-6), die ersten 16 stehen trotzdem drin.

Hinweis: Die Übung ist noch nicht auf Hardware getestet. Die Beschreibung stammt aus der Subapplikation und ihrem Kommentar, das Verhalten ist als erwartet zu lesen.

-----

## Zusammenfassung

Die Übung Uebung_157_AX demonstriert die modulare IEC 61499 Architektur in 4diac IDE.
