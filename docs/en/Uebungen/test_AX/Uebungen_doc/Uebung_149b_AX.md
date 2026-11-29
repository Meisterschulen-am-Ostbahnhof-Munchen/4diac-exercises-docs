# Uebung_149b_AX: Exercise on receiving ETP (PGN 0x1EF00, 4000 bytes), display in the watch

This article describes the 4diac IDE sub-application Uebung_149b_AX (Exercise on receiving ETP (PGN 0x1EF00, 4000 bytes), display in the watch).

----

![Uebung_149b_AX_network](./Uebung_149b_AX_network.svg)

## Objective of the Exercise

The main objective of this exercise is to implement the following requirement: **Exercise on receiving ETP (PGN 0x1EF00, 4000 bytes), display in the watch**

-----

## Description and Components

The exercise consists of the sub-application Uebung_149b_AX.SUB, which uses the following function block structure:

### Instantiated Function Blocks (FBs)

- **STRUCT_DEMUX_3**: Instance of type eclipse4diac::convert::STRUCT_DEMUX.
- **NmGetCfInfo_1**: Instance of type isobus::pgn::NmGetCfInfo.
  - Parameter u8CanIdx = NODE1
  - Parameter member = network
  - Parameter address = LOGIBUS_ADD
  - Parameter mask = LOGIBUS_FLT
- **STRUCT_DEMUX_4**: Instance of type eclipse4diac::convert::STRUCT_DEMUX.
- **STRUCT_DEMUX_5**: Instance of type eclipse4diac::convert::STRUCT_DEMUX.
- **INIT_ARR_4000_BYTE**: Instance of type eclipse4diac::convert::providers::PROVIDE_ARR_4000_BYTE.
- **AlPgnRxNew_TP**: Instance of type isobus::pgn::rx::AlPgnRxNew_TP.
  - Parameter u32Pgn = PGN_PDU1_PropA2
  - Parameter u8Priority = 3
- **F_BYTES_TO_STRING**: Instance of type logiBUS::utils::dyn_arr::F_BYTES_TO_STRING.
- **NetEv_Install**: Nested sub-application (SubApp) MyLib::sys::NetEv_Install_Filter.

The exercise uses the common pattern with `NmGetCfInfo` (IND/RSP): `IND` triggers `STRUCT_DEMUX`, `NetEv_Install` handles the event and acknowledges with `RSP`.

-----

## Sequence and expected behavior (from the comment in the network)

- Receive ETP: PGN PropA2 0x1EF00, 4000 bytes from the other logiBUS (exercise 149 or 149d)
- More than 1785 bytes go via ETP (Extended Transport Protocol), to a single receiver only.
- Partner: NmGetCfInfo with network + filter LOGIBUS_ADD/LOGIBUS_FLT. Buffer 4000 bytes.
- Watch: u16DaSize = 4000, OVERFLOW = FALSE, Text = ETP-Test 4000 Byte.
- Firmware from LOGIBUS 24534469 on BOTH devices.

Note: The exercise has not been tested on hardware yet. The description comes from the sub-application and its comment, the behavior is to be read as expected.

-----

## Summary

Exercise Uebung_149b_AX demonstrates the modular IEC 61499 architecture in 4diac IDE.
