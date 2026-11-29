# Uebung_158_AX: Übung zu FsMkDir/FsMove/FsDelete: Ordner anlegen, umbenennen, kopieren, löschen

Dieser Artikel beschreibt die 4diac IDE Subapplikation Uebung_158_AX (Übung zu FsMkDir/FsMove/FsDelete: Ordner anlegen, umbenennen, kopieren, löschen).

----

![Uebung_158_AX_network](./Uebung_158_AX_network.svg)

## Ziel der Übung

Das Ziel dieser Übung ist die Umsetzung folgender Anforderung: **Übung zu FsMkDir/FsMove/FsDelete: Ordner anlegen, umbenennen, kopieren, löschen**

-----

## Beschreibung und Komponenten

Die Übung besteht aus der Subapplikation Uebung_158_AX.SUB, welche die folgende Bausteinstruktur verwendet:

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
- **Server_da_SPLIT**: Instanz des Typs adapter::events::unidirectional::AX_SPLIT_2.
- **DigitalInput_CLK_I1**: Instanz des Typs logiBUS::io::DI::logiBUS_IE.
  - Parameter QI = TRUE
  - Parameter Input = Input_I1
  - Parameter InputEvent = BUTTON_SINGLE_CLICK
- **Nur_mit_Server**: Instanz des Typs adapter::events::unidirectional::AX_E_PERMIT.
- **Ordner_anlegen**: Instanz des Typs isobus::fs::FsMkDir.
  - Parameter sRemotePath = FS_ORDNER
- **Hochladen**: Instanz des Typs isobus::fs::FsPut.
  - Parameter sLocalPath = FS_LOKAL
  - Parameter sRemotePath = FS_A
  - Parameter bAppend = FALSE
- **Umbenennen**: Instanz des Typs isobus::fs::FsMove.
  - Parameter sSourcePath = FS_A
  - Parameter sDestPath = FS_B
  - Parameter bCopy = FALSE
  - Parameter bForce = FALSE
  - Parameter bRecursive = FALSE
- **Kopieren**: Instanz des Typs isobus::fs::FsMove.
  - Parameter sSourcePath = FS_B
  - Parameter sDestPath = FS_C
  - Parameter bCopy = TRUE
  - Parameter bForce = FALSE
  - Parameter bRecursive = FALSE
- **Namen**: Instanz des Typs eclipse4diac::convert::providers::PROVIDE_ARR_0016_STRING.
- **Groessen**: Instanz des Typs eclipse4diac::convert::providers::PROVIDE_ARR_0016_UDINT.
- **Attribute**: Instanz des Typs eclipse4diac::convert::providers::PROVIDE_ARR_0016_BYTE.
- **Geaendert**: Instanz des Typs eclipse4diac::convert::providers::PROVIDE_ARR_0016_DATE_AND_TIME.
- **Liste**: Instanz des Typs isobus::fs::FsDir.
  - Parameter sRemotePath = FS_ORDNER
  - Parameter bHidden = FALSE
- **DigitalInput_CLK_I2**: Instanz des Typs logiBUS::io::DI::logiBUS_IE.
  - Parameter QI = TRUE
  - Parameter Input = Input_I2
  - Parameter InputEvent = BUTTON_SINGLE_CLICK
- **Aufraeumen_nur_mit_Server**: Instanz des Typs adapter::events::unidirectional::AX_E_PERMIT.
- **Loeschen**: Instanz des Typs isobus::fs::FsDelete.
  - Parameter sRemotePath = FS_ORDNER
  - Parameter bRecursive = TRUE
- **Ergebnis**: Instanz des Typs adapter::events::unidirectional::AX_SR.
- **DigitalOutput_Q1**: Instanz des Typs logiBUS::io::DQ::logiBUS_QXA.
  - Parameter QI = TRUE
  - Parameter Output = Output_Q1

Die Übung nutzt das gemeinsame Muster mit `NmGetCfInfo` (IND/RSP): `IND` löst `STRUCT_DEMUX` aus, `NetEv_Install` verarbeitet das Ereignis und quittiert mit `RSP`.

-----

## Ablauf und erwartetes Verhalten (aus dem Kommentar im Netzwerk)

- File Server: Ordner anlegen, Datei umbenennen und kopieren, aufräumen (FsMkDir, FsPut, FsMove, FsDir, FsDelete)
- NmGetCfInfo (network, Filter FS_ADD/FS_FLT = NAME-Funktion 61) meldet den File Server, z. B. CCI 1200 mit USB-Stick.
- I1 Klick (nur mit Server): 1. FS_ORDNER anlegen, 2. FS_LOKAL nach a.txt, 3. a.txt in b.txt umbenennen, 4. b.txt nach c.txt kopieren, 5. Ordner listen, 6. Ordner löschen.
- Jeder Schritt startet nur nach CNF des vorigen. Bei ERR bleibt die Kette stehen: Q1 aus, s16Status und u16FsError des Schritts im Watch. I2 Klick: nur Ordner löschen.
- Offen am CCI 1200: Ordner anlegen (Schritt 1) und Kopieren (Schritt 4). FS_LOKAL muss es geben (Übung 156b).

Hinweis: Die Übung ist noch nicht auf Hardware getestet. Die Beschreibung stammt aus der Subapplikation und ihrem Kommentar, das Verhalten ist als erwartet zu lesen.

-----

## Zusammenfassung

Die Übung Uebung_158_AX demonstriert die modulare IEC 61499 Architektur in 4diac IDE.
