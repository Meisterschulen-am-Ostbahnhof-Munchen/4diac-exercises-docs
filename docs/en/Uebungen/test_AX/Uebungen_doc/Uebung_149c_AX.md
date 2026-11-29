# Uebung_149c_AX: Exercise on receiving ETP with a buffer that is too small (OVERFLOW)

This article describes the 4diac IDE sub-application Uebung_149c_AX (Exercise on receiving ETP with a buffer that is too small (OVERFLOW)).

----

![Uebung_149c_AX_network](./Uebung_149c_AX_network.svg)

## Objective of the Exercise

The main objective of this exercise is to implement the following requirement: **Exercise on receiving ETP with a buffer that is too small (OVERFLOW)**

-----

## Description and Components

The exercise consists of the sub-application Uebung_149c_AX.SUB, which uses the following function block structure:

### Instantiated Function Blocks (FBs)

- **STRUCT_DEMUX_3**: Instance of type eclipse4diac::convert::STRUCT_DEMUX.
- **NmGetCfInfo_1**: Instance of type isobus::pgn::NmGetCfInfo.
  - Parameter u8CanIdx = NODE1
  - Parameter member = network
  - Parameter address = LOGIBUS_ADD
  - Parameter mask = LOGIBUS_FLT
- **STRUCT_DEMUX_4**: Instance of type eclipse4diac::convert::STRUCT_DEMUX.
- **STRUCT_DEMUX_5**: Instance of type eclipse4diac::convert::STRUCT_DEMUX.
- **INIT_ARR_1785_BYTE**: Instance of type eclipse4diac::convert::providers::PROVIDE_ARR_1785_BYTE.
- **AlPgnRxNew_TP**: Instance of type isobus::pgn::rx::AlPgnRxNew_TP.
  - Parameter u32Pgn = PGN_PDU1_PropA2
  - Parameter u8Priority = 3
- **F_BYTES_TO_STRING**: Instance of type logiBUS::utils::dyn_arr::F_BYTES_TO_STRING.
- **NetEv_Install**: Nested sub-application (SubApp) MyLib::sys::NetEv_Install_Filter.

The exercise uses the common pattern with `NmGetCfInfo` (IND/RSP): `IND` triggers `STRUCT_DEMUX`, `NetEv_Install` handles the event and acknowledges with `RSP`.

-----

## Sequence and expected behavior (from the comment in the network)

- Receive ETP with a buffer that is too small: PGN PropA2 0x1EF00 (sender: exercise 149)
- The partner sends 4000 bytes, the buffer holds only 1785 bytes.
- Watch: u16DaSize = 4000 (real length), OVERFLOW = TRUE, Data is cut off after 1785 bytes.
- Firmware from LOGIBUS 24534469 on BOTH devices.

Note: The exercise has not been tested on hardware yet. The description comes from the sub-application and its comment, the behavior is to be read as expected.

-----

## Summary

Exercise Uebung_149c_AX demonstrates the modular IEC 61499 architecture in 4diac IDE.
