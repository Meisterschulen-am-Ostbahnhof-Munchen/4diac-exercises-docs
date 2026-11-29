# Uebung_157_AX: Übung zu FsInfo/FsDir: File Server abfragen und Verzeichnis listen

This article describes the 4diac IDE sub-application Uebung_157_AX (Übung zu FsInfo/FsDir: File Server abfragen und Verzeichnis listen).

----

![Uebung_157_AX_network](./Uebung_157_AX_network.svg)

## Objective of the Exercise

The main objective of this exercise is to implement the following requirement: **Übung zu FsInfo/FsDir: File Server abfragen und Verzeichnis listen**

-----

## Description and Components

The exercise consists of the sub-application Uebung_157_AX.SUB, which uses the following function block structure:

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
- **DigitalInput_CLK_I1**: Instance of type logiBUS::io::DI::logiBUS_IE.
  - Parameter QI = TRUE
  - Parameter Input = Input_I1
  - Parameter InputEvent = BUTTON_SINGLE_CLICK
- **Nur_mit_Server**: Instance of type adapter::events::unidirectional::AX_E_PERMIT.
- **Info**: Instance of type isobus::fs::FsInfo.
  - Parameter sVolume = ''
- **Namen**: Instance of type eclipse4diac::convert::providers::PROVIDE_ARR_0016_STRING.
- **Groessen**: Instance of type eclipse4diac::convert::providers::PROVIDE_ARR_0016_UDINT.
- **Attribute**: Instance of type eclipse4diac::convert::providers::PROVIDE_ARR_0016_BYTE.
- **Geaendert**: Instance of type eclipse4diac::convert::providers::PROVIDE_ARR_0016_DATE_AND_TIME.
- **Liste**: Instance of type isobus::fs::FsDir.
  - Parameter sRemotePath = FS_WURZEL
  - Parameter bHidden = FALSE
- **Ergebnis**: Instance of type adapter::events::unidirectional::AX_SR.
- **DigitalOutput_Q1**: Instance of type logiBUS::io::DQ::logiBUS_QXA.
  - Parameter QI = TRUE
  - Parameter Output = Output_Q1

The exercise uses the common pattern with `NmGetCfInfo` (IND/RSP): `IND` triggers `STRUCT_DEMUX`, `NetEv_Install` handles the event and acknowledges with `RSP`.

-----

## Sequence and expected behavior (from the comment in the network)

- File Server: Eigenschaften abfragen und Verzeichnis listen (FsInfo, FsDir)
- NmGetCfInfo (network, Filter FS_ADD/FS_FLT = NAME-Funktion 61) meldet den File Server, z. B. CCI 1200 mit USB-Stick.
- I1 Klick (nur mit Server): FsInfo, dann FsDir auf FS_WURZEL ('.'). Q1 an = fertig, Q1 aus = Fehler.
- Watch Info: u8Version, u8VolumeStatus (255 = meldet keinen), u32TotalKB, u32FreeKB. Watch Liste: u16Count, asName, au32Size (logibus_test.txt aus Übung 156: 24 Byte).
- Bei ERR s16Status und u16FsError. Mehr als 16 Einträge: ERR mit E_OVERFLOW (-6), die ersten 16 stehen trotzdem drin.

Note: The exercise has not been tested on hardware yet. The description comes from the sub-application and its comment, the behavior is to be read as expected.

-----

## Summary

Exercise Uebung_157_AX demonstrates the modular IEC 61499 architecture in 4diac IDE.
