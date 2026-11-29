# Uebung_159_AX: Exercise on FsServer: own file server in the logiBUS (device B)

This article describes the 4diac IDE sub-application Uebung_159_AX (Exercise on FsServer: own file server in the logiBUS (device B)).

----

![Uebung_159_AX_network](./Uebung_159_AX_network.svg)

## Objective of the Exercise

The main objective of this exercise is to implement the following requirement: **Exercise on FsServer: own file server in the logiBUS (device B)**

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

- Own file server in the logiBUS (FsServer), device B. Counterpart: exercise 159b on device A.
- Enable: PART_13_FS = 1 in /data/functionalities.ini, then restart. Optional PART_13_FS_QUOTA_KB (1024) and PART_13_FS_BUS_SHARE (50).
- Volume \\LOGIBUS\ = /data/fs. Server CF: NAME function 61, manufacturer code 1116, address 0xF9.
- Q1 on = server is running (bRunning). Q2 toggles for every file a client has written (IND).
- The server runs in the firmware, even without this block. CHG comes by itself when bRunning, u8Clients or u8OpenFiles change. REQ reads the status once after INITO and after every IND (u32UsedKB).
- Watch: on IND sPath (e.g. /data/fs/IMPORT/test.txt) and u16Lost; after CNF/CHG u8Clients (1 while A is working), u8OpenFiles, u32UsedKB, u32QuotaKB.
- Only one FsServer per device.

Note: The exercise has not been tested on hardware yet. The description comes from the sub-application and its comment, the behavior is to be read as expected.

-----

## Summary

Exercise Uebung_159_AX demonstrates the modular IEC 61499 architecture in 4diac IDE.
