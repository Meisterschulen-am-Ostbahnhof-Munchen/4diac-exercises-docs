# Uebung_157_AX: Exercise on FsInfo/FsDir: query the file server and list a directory

This article describes the 4diac IDE sub-application Uebung_157_AX (Exercise on FsInfo/FsDir: query the file server and list a directory).

----

![Uebung_157_AX_network](./Uebung_157_AX_network.svg)

## Objective of the Exercise

The main objective of this exercise is to implement the following requirement: **Exercise on FsInfo/FsDir: query the file server and list a directory**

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

- File server: query properties and list a directory (FsInfo, FsDir)
- NmGetCfInfo (network, filter FS_ADD/FS_FLT = NAME function 61) reports the file server, e.g. CCI 1200 with a USB stick.
- I1 click (only with a server): FsInfo, then FsDir on FS_WURZEL ('.'). Q1 on = done, Q1 off = error.
- Watch Info: u8Version, u8VolumeStatus (255 = reports none), u32TotalKB, u32FreeKB. Watch list: u16Count, asName, au32Size (logibus_test.txt from exercise 156: 24 bytes).
- On ERR s16Status and u16FsError. More than 16 entries: ERR with E_OVERFLOW (-6), the first 16 are still included.

Note: The exercise has not been tested on hardware yet. The description comes from the sub-application and its comment, the behavior is to be read as expected.

-----

## Summary

Exercise Uebung_157_AX demonstrates the modular IEC 61499 architecture in 4diac IDE.
