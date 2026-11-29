# Uebung_158_AX: Übung zu FsMkDir/FsMove/FsDelete: Ordner anlegen, umbenennen, kopieren, löschen

This article describes the 4diac IDE sub-application Uebung_158_AX (Übung zu FsMkDir/FsMove/FsDelete: Ordner anlegen, umbenennen, kopieren, löschen).

----

![Uebung_158_AX_network](./Uebung_158_AX_network.svg)

## Objective of the Exercise

The main objective of this exercise is to implement the following requirement: **Übung zu FsMkDir/FsMove/FsDelete: Ordner anlegen, umbenennen, kopieren, löschen**

-----

## Description and Components

The exercise consists of the sub-application Uebung_158_AX.SUB, which uses the following function block structure:

### Instantiated Function Blocks (FBs)

- **NmGetCfInfo**: Instance of type isobus::pgn::NmGetCfInfo.
  - Parameter u8CanIdx = NODE1
  - Parameter member = network
  - Parameter address = FS_ADD
  - Parameter mask = FS_FLT
- **NetEv_DEMUX**: Instance of type eclipse4diac::convert::STRUCT_DEMUX.
- **NetEv_Install**: Nested sub-application (SubApp) MyLib::sys::NetEv_Install_Filter.
- **Server_merken**: Instance of type iec61131::selection::F_MOVE.
- **Server_da**: Instance of type adapter::events::unidirectional::AX_SR.
- **Server_da_SPLIT**: Instance of type adapter::events::unidirectional::AX_SPLIT_2.
- **DigitalInput_CLK_I1**: Instance of type logiBUS::io::DI::logiBUS_IE.
  - Parameter QI = TRUE
  - Parameter Input = Input_I1
  - Parameter InputEvent = BUTTON_SINGLE_CLICK
- **Nur_mit_Server**: Instance of type adapter::events::unidirectional::AX_E_PERMIT.
- **Ordner_anlegen**: Instance of type isobus::fs::FsMkDir.
  - Parameter sRemotePath = FS_ORDNER
- **Hochladen**: Instance of type isobus::fs::FsPut.
  - Parameter sLocalPath = FS_LOKAL
  - Parameter sRemotePath = FS_A
  - Parameter bAppend = FALSE
- **Umbenennen**: Instance of type isobus::fs::FsMove.
  - Parameter sSourcePath = FS_A
  - Parameter sDestPath = FS_B
  - Parameter bCopy = FALSE
  - Parameter bForce = FALSE
  - Parameter bRecursive = FALSE
- **Kopieren**: Instance of type isobus::fs::FsMove.
  - Parameter sSourcePath = FS_B
  - Parameter sDestPath = FS_C
  - Parameter bCopy = TRUE
  - Parameter bForce = FALSE
  - Parameter bRecursive = FALSE
- **Namen**: Instance of type eclipse4diac::convert::providers::PROVIDE_ARR_0016_STRING.
- **Groessen**: Instance of type eclipse4diac::convert::providers::PROVIDE_ARR_0016_UDINT.
- **Attribute**: Instance of type eclipse4diac::convert::providers::PROVIDE_ARR_0016_BYTE.
- **Geaendert**: Instance of type eclipse4diac::convert::providers::PROVIDE_ARR_0016_DATE_AND_TIME.
- **Liste**: Instance of type isobus::fs::FsDir.
  - Parameter sRemotePath = FS_ORDNER
  - Parameter bHidden = FALSE
- **DigitalInput_CLK_I2**: Instance of type logiBUS::io::DI::logiBUS_IE.
  - Parameter QI = TRUE
  - Parameter Input = Input_I2
  - Parameter InputEvent = BUTTON_SINGLE_CLICK
- **Aufraeumen_nur_mit_Server**: Instance of type adapter::events::unidirectional::AX_E_PERMIT.
- **Loeschen**: Instance of type isobus::fs::FsDelete.
  - Parameter sRemotePath = FS_ORDNER
  - Parameter bRecursive = TRUE
- **Ergebnis**: Instance of type adapter::events::unidirectional::AX_SR.
- **DigitalOutput_Q1**: Instance of type logiBUS::io::DQ::logiBUS_QXA.
  - Parameter QI = TRUE
  - Parameter Output = Output_Q1

The exercise uses the common pattern with `NmGetCfInfo` (IND/RSP): `IND` triggers `STRUCT_DEMUX`, `NetEv_Install` handles the event and acknowledges with `RSP`.

-----

## Sequence and expected behavior (from the comment in the network)

- File Server: Ordner anlegen, Datei umbenennen und kopieren, aufräumen (FsMkDir, FsPut, FsMove, FsDir, FsDelete)
- NmGetCfInfo (network, Filter FS_ADD/FS_FLT = NAME-Funktion 61) meldet den File Server, z. B. CCI 1200 mit USB-Stick.
- I1 Klick (nur mit Server): 1. FS_ORDNER anlegen, 2. FS_LOKAL nach a.txt, 3. a.txt in b.txt umbenennen, 4. b.txt nach c.txt kopieren, 5. Ordner listen, 6. Ordner löschen.
- Jeder Schritt startet nur nach CNF des vorigen. Bei ERR bleibt die Kette stehen: Q1 aus, s16Status und u16FsError des Schritts im Watch. I2 Klick: nur Ordner löschen.
- Offen am CCI 1200: Ordner anlegen (Schritt 1) und Kopieren (Schritt 4). FS_LOKAL muss es geben (Übung 156b).

Note: The exercise has not been tested on hardware yet. The description comes from the sub-application and its comment, the behavior is to be read as expected.

-----

## Summary

Exercise Uebung_158_AX demonstrates the modular IEC 61499 architecture in 4diac IDE.
