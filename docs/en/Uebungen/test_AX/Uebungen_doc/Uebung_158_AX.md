# Uebung_158_AX: Exercise on FsMkDir/FsMove/FsDelete: create, rename, copy and delete a folder

This article describes the 4diac IDE sub-application Uebung_158_AX (Exercise on FsMkDir/FsMove/FsDelete: create, rename, copy and delete a folder).

----

![Uebung_158_AX_network](./Uebung_158_AX_network.svg)

## Objective of the Exercise

The main objective of this exercise is to implement the following requirement: **Exercise on FsMkDir/FsMove/FsDelete: create, rename, copy and delete a folder**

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

- File server: create a folder, rename and copy a file, clean up (FsMkDir, FsPut, FsMove, FsDir, FsDelete)
- NmGetCfInfo (network, filter FS_ADD/FS_FLT = NAME function 61) reports the file server, e.g. CCI 1200 with a USB stick.
- I1 click (only with a server): 1. create FS_ORDNER, 2. FS_LOKAL to a.txt, 3. rename a.txt to b.txt, 4. copy b.txt to c.txt, 5. list the folder, 6. delete the folder.
- Each step starts only after CNF of the previous one. On ERR the chain stops: Q1 off, s16Status and u16FsError of the step in the watch. I2 click: only delete the folder.
- Open on the CCI 1200: create folder (step 1) and copy (step 4). FS_LOKAL must exist (exercise 156b).

Note: The exercise has not been tested on hardware yet. The description comes from the sub-application and its comment, the behavior is to be read as expected.

-----

## Summary

Exercise Uebung_158_AX demonstrates the modular IEC 61499 architecture in 4diac IDE.
