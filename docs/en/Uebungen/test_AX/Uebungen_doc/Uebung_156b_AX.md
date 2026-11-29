# Uebung_156b_AX: Exercise on FsGet/FsPut: fetch a file from the file server and write it back as a copy

This article describes the 4diac IDE sub-application Uebung_156b_AX (Exercise on FsGet/FsPut: fetch a file from the file server and write it back as a copy).

----

![Uebung_156b_AX_network](./Uebung_156b_AX_network.svg)

## Objective of the Exercise

The main objective of this exercise is to implement the following requirement: **Exercise on FsGet/FsPut: fetch a file from the file server and write it back as a copy**

-----

## Description and Components

The exercise consists of the sub-application Uebung_156b_AX.SUB, which uses the following function block structure:

### Instantiated Function Blocks (FBs)

- **NmGetCfInfo**: Instance of type isobus::pgn::NmGetCfInfo.
  - Parameter u8CanIdx = NODE1
  - Parameter member = network
  - Parameter address = FS_ADD
  - Parameter mask = FS_FLT
- **NetEv_DEMUX**: Instance of type eclipse4diac::convert::STRUCT_DEMUX.
- **NetEv_Install**: Nested sub-application (SubApp) MyLib::sys::NetEv_Install_Filter.
- **Server_merken**: Instance of type iec61131::selection::F_MOVE.
- **Server_da**: Instance of type iec61499::events::E_SR.
- **DigitalInput_CLK_I1**: Instance of type logiBUS::io::DI::logiBUS_IE.
  - Parameter QI = TRUE
  - Parameter Input = Input_I1
  - Parameter InputEvent = BUTTON_SINGLE_CLICK
- **Nur_mit_Server**: Instance of type iec61499::events::E_PERMIT.
- **Holen**: Instance of type isobus::fs::FsGet.
  - Parameter sRemotePath = FS_DATEI
  - Parameter sLocalPath = FS_LOKAL
- **Zurueck**: Instance of type isobus::fs::FsPut.
  - Parameter sLocalPath = FS_LOKAL
  - Parameter sRemotePath = FS_DATEI_2
  - Parameter bAppend = FALSE
- **Ergebnis**: Instance of type iec61499::events::E_SR.
- **DigitalOutput_Q1**: Instance of type logiBUS::io::DQ::logiBUS_QX.
  - Parameter QI = TRUE
  - Parameter Output = Output_Q1

The exercise uses the common pattern with `NmGetCfInfo` (IND/RSP): `IND` triggers `STRUCT_DEMUX`, `NetEv_Install` handles the event and acknowledges with `RSP`.

-----

## Sequence and expected behavior (from the comment in the network)

- File server: fetch a file and write it back as a copy (FsGet, FsPut)
- NmGetCfInfo (network, filter FS_ADD/FS_FLT = NAME function 61) reports the file server, e.g. CCI 1200 with a USB stick.
- I1 click (only with a server): fetch FS_DATEI to FS_LOKAL (/data/fs/), then write it back as FS_DATEI_2. Q1 on = done, Q1 off = error.
- Watch: u32Bytes (PROG while fetching), on ERR s16Status and u16FsError. FS_DATEI must exist, e.g. from exercise 156.
- Paths: FS_DATEI has no volume (`logibus_test.txt`, current directory of the file server). Missing directories under `/data/` are created by FsGet itself.

Note: On hardware only FsGet has been tested so far (CCI 1200 with USB stick, 2026-11-26, 24 bytes). FsPut and the complete sequence of this exercise are not tested yet, the behavior is to be read as expected.

-----

## Summary

Exercise Uebung_156b_AX demonstrates the modular IEC 61499 architecture in 4diac IDE.
