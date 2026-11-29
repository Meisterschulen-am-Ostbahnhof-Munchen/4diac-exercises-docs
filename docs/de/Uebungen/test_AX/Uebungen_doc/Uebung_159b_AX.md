# Uebung_159b_AX: Übung zu FsServer: Datei zum logiBUS-File-Server schicken (Gerät A)

Dieser Artikel beschreibt die 4diac IDE Subapplikation Uebung_159b_AX (Übung zu FsServer: Datei zum logiBUS-File-Server schicken (Gerät A)).

----

![Uebung_159b_AX_network](./Uebung_159b_AX_network.svg)

## Ziel der Übung

Das Ziel dieser Übung ist die Umsetzung folgender Anforderung: **Übung zu FsServer: Datei zum logiBUS-File-Server schicken (Gerät A)**

-----

## Beschreibung und Komponenten

Die Übung besteht aus der Subapplikation Uebung_159b_AX.SUB, welche die folgende Bausteinstruktur verwendet:

### Verwendete Funktionsbausteine (FBs)

- **NmGetCfInfo**: Instanz des Typs isobus::pgn::NmGetCfInfo.
  - Parameter u8CanIdx = NODE1
  - Parameter member = network
  - Parameter address = FS_ADD_LOGIBUS
  - Parameter mask = FS_FLT_LOGIBUS
- **NetEv_DEMUX**: Instanz des Typs eclipse4diac::convert::STRUCT_DEMUX.
- **NetEv_Install**: Untergeordnete Subapplikation (SubApp) MyLib::sys::NetEv_Install_Filter.
- **Server_merken**: Instanz des Typs iec61131::selection::F_MOVE.
- **Server_da**: Instanz des Typs adapter::events::unidirectional::AX_SR.
- **DigitalInput_CLK_I1**: Instanz des Typs logiBUS::io::DI::logiBUS_IE.
  - Parameter QI = TRUE
  - Parameter Input = Input_I1
  - Parameter InputEvent = BUTTON_SINGLE_CLICK
- **Nur_mit_Server**: Instanz des Typs adapter::events::unidirectional::AX_E_PERMIT.
- **Hochladen**: Instanz des Typs isobus::fs::FsPut.
  - Parameter sLocalPath = FS_LOKAL
  - Parameter sRemotePath = FS_LOGIBUS_DATEI
  - Parameter bAppend = FALSE
- **Namen**: Instanz des Typs eclipse4diac::convert::providers::PROVIDE_ARR_0016_STRING.
- **Groessen**: Instanz des Typs eclipse4diac::convert::providers::PROVIDE_ARR_0016_UDINT.
- **Attribute**: Instanz des Typs eclipse4diac::convert::providers::PROVIDE_ARR_0016_BYTE.
- **Geaendert**: Instanz des Typs eclipse4diac::convert::providers::PROVIDE_ARR_0016_DATE_AND_TIME.
- **Liste**: Instanz des Typs isobus::fs::FsDir.
  - Parameter sRemotePath = FS_LOGIBUS_ORDNER
  - Parameter bHidden = FALSE
- **Zurueckholen**: Instanz des Typs isobus::fs::FsGet.
  - Parameter sRemotePath = FS_LOGIBUS_DATEI
  - Parameter sLocalPath = FS_LOKAL_ZURUECK
- **Vergleich**: Instanz des Typs iec61131::comparison::F_EQ.
- **Gleich**: Instanz des Typs iec61499::events::E_SWITCH.
- **Ergebnis**: Instanz des Typs adapter::events::unidirectional::AX_SR.
- **DigitalOutput_Q1**: Instanz des Typs logiBUS::io::DQ::logiBUS_QXA.
  - Parameter QI = TRUE
  - Parameter Output = Output_Q1

Die Übung nutzt das gemeinsame Muster mit `NmGetCfInfo` (IND/RSP): `IND` löst `STRUCT_DEMUX` aus, `NetEv_Install` verarbeitet das Ereignis und quittiert mit `RSP`.

-----

## Ablauf und erwartetes Verhalten (aus dem Kommentar im Netzwerk)

- Datei zum logiBUS-File-Server schicken (FsPut, FsDir, FsGet), Gerät A. Gegenstück: Übung 159 auf Gerät B.
- NmGetCfInfo filtert auf NAME-Funktion 61 UND Herstellercode 1116 (FS_ADD_LOGIBUS/FS_FLT_LOGIBUS), sonst käme der File Server des Terminals.
- I1 Klick (nur mit Server): FS_LOKAL nach \\LOGIBUS\IMPORT\test.txt, Ordner listen, Datei nach FS_LOKAL_ZURUECK zurückholen, Bytes vergleichen. Q1 an = gleich.
- Pfade am Server immer mit Volume: B hat ohne Stick kein Primary Volume, relative Pfade gehen ins Leere. FS_LOKAL muss es geben (Übung 156b).
- Watch: Liste.asName/u16Count, Hochladen.u32Bytes, Zurueckholen.u32Bytes; bei ERR s16Status und u16FsError (8 = Quota voll).

Hinweis: Die Übung ist noch nicht auf Hardware getestet. Die Beschreibung stammt aus der Subapplikation und ihrem Kommentar, das Verhalten ist als erwartet zu lesen.

-----

## Zusammenfassung

Die Übung Uebung_159b_AX demonstriert die modulare IEC 61499 Architektur in 4diac IDE.
