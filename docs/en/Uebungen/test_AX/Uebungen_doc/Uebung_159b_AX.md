# Uebung_159b_AX: Exercise on FsServer: send a file to the logiBUS file server (device A)

This article describes the 4diac IDE sub-application Uebung_159b_AX (Exercise on FsServer: send a file to the logiBUS file server (device A)).

----

![Uebung_159b_AX_network](./Uebung_159b_AX_network.svg)

## Objective of the Exercise

The main objective of this exercise is to implement the following requirement: **Exercise on FsServer: send a file to the logiBUS file server (device A)**

-----

## Description and Components

The exercise consists of the sub-application Uebung_159b_AX.SUB, which uses the following function block structure:

### Instantiated Function Blocks (FBs)

- **NmGetCfInfo**: Instance of type isobus::pgn::NmGetCfInfo.
  - Parameter u8CanIdx = NODE1
  - Parameter member = network
  - Parameter address = FS_ADD_LOGIBUS
  - Parameter mask = FS_FLT_LOGIBUS
- **NetEv_DEMUX**: Instance of type eclipse4diac::convert::STRUCT_DEMUX.
- **NetEv_Install**: Nested sub-application (SubApp) MyLib::sys::NetEv_Install_Filter.
- **Server_merken**: Instance of type iec61131::selection::F_MOVE.
- **Server_da**: Instance of type adapter::events::unidirectional::AX_SR.
- **DigitalInput_CLK_I1**: Instance of type logiBUS::io::DI::logiBUS_IE.
  - Parameter QI = TRUE
  - Parameter Input = Input_I1
  - Parameter InputEvent = BUTTON_SINGLE_CLICK
- **Nur_mit_Server**: Instance of type adapter::events::unidirectional::AX_E_PERMIT.
- **Hochladen**: Instance of type isobus::fs::FsPut.
  - Parameter sLocalPath = FS_LOKAL
  - Parameter sRemotePath = FS_LOGIBUS_DATEI
  - Parameter bAppend = FALSE
- **Namen**: Instance of type eclipse4diac::convert::providers::PROVIDE_ARR_0016_STRING.
- **Groessen**: Instance of type eclipse4diac::convert::providers::PROVIDE_ARR_0016_UDINT.
- **Attribute**: Instance of type eclipse4diac::convert::providers::PROVIDE_ARR_0016_BYTE.
- **Geaendert**: Instance of type eclipse4diac::convert::providers::PROVIDE_ARR_0016_DATE_AND_TIME.
- **Liste**: Instance of type isobus::fs::FsDir.
  - Parameter sRemotePath = FS_LOGIBUS_ORDNER
  - Parameter bHidden = FALSE
- **Zurueckholen**: Instance of type isobus::fs::FsGet.
  - Parameter sRemotePath = FS_LOGIBUS_DATEI
  - Parameter sLocalPath = FS_LOKAL_ZURUECK
- **Vergleich**: Instance of type iec61131::comparison::F_EQ.
- **Gleich**: Instance of type iec61499::events::E_SWITCH.
- **Ergebnis**: Instance of type adapter::events::unidirectional::AX_SR.
- **DigitalOutput_Q1**: Instance of type logiBUS::io::DQ::logiBUS_QXA.
  - Parameter QI = TRUE
  - Parameter Output = Output_Q1

The exercise uses the common pattern with `NmGetCfInfo` (IND/RSP): `IND` triggers `STRUCT_DEMUX`, `NetEv_Install` handles the event and acknowledges with `RSP`.

-----

## Sequence and expected behavior (from the comment in the network)

- Send a file to the logiBUS file server (FsPut, FsDir, FsGet), device A. Counterpart: exercise 159 on device B.
- NmGetCfInfo filters on NAME function 61 AND manufacturer code 1116 (FS_ADD_LOGIBUS/FS_FLT_LOGIBUS), otherwise the file server of the terminal would answer.
- I1 click (only with a server): FS_LOKAL to \\LOGIBUS\IMPORT\test.txt, list the folder, fetch the file back to FS_LOKAL_ZURUECK, compare bytes. Q1 on = equal.
- Paths on the server always with a volume: B has no primary volume without a stick, relative paths lead nowhere. FS_LOKAL must exist (exercise 156b).
- Watch: Liste.asName/u16Count, Hochladen.u32Bytes, Zurueckholen.u32Bytes; on ERR s16Status and u16FsError (8 = quota full).

Note: The exercise has not been tested on hardware yet. The description comes from the sub-application and its comment, the behavior is to be read as expected.

-----

## Summary

Exercise Uebung_159b_AX demonstrates the modular IEC 61499 architecture in 4diac IDE.
