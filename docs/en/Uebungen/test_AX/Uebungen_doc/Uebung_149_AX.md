# Uebung_149_AX: Exercise on sending ETP (PGN 0x1EF00, 4000 bytes to the other logiBUS)

This article describes the 4diac IDE sub-application Uebung_149_AX (Exercise on sending ETP (PGN 0x1EF00, 4000 bytes to the other logiBUS)).

----

![Uebung_149_AX_network](./Uebung_149_AX_network.svg)

## Objective of the Exercise

The main objective of this exercise is to implement the following requirement: **Exercise on sending ETP (PGN 0x1EF00, 4000 bytes to the other logiBUS)**

-----

## Description and Components

The exercise consists of the sub-application Uebung_149_AX.SUB, which uses the following function block structure:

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
- **F_LEN_ARRAY**: Instance of type eclipse4diac::utils::arrays::F_LEN_ARRAY.
- **F_STRING_TO_BYTES_TERM**: Instance of type logiBUS::utils::dyn_arr::F_STRING_TO_BYTES_TERM.
  - Parameter IN = STRING#'ETP-Test 4000 Byte'
- **AlPgnTxNew_TP**: Instance of type isobus::pgn::tx::AlPgnTxNew_TP.
  - Parameter u32Pgn = PGN_PDU1_PropA2
  - Parameter u8Priority = 3
- **DigitalInput_CLK_I1**: Instance of type logiBUS::io::DI::logiBUS_IE.
  - Parameter QI = TRUE
  - Parameter Input = Input_I1
  - Parameter InputEvent = BUTTON_SINGLE_CLICK
- **NetEv_Install**: Nested sub-application (SubApp) MyLib::sys::NetEv_Install_Filter.

The exercise uses the common pattern with `NmGetCfInfo` (IND/RSP): `IND` triggers `STRUCT_DEMUX`, `NetEv_Install` handles the event and acknowledges with `RSP`.

-----

## Sequence and expected behavior (from the comment in the network)

- Send ETP: PGN PropA2 0x1EF00, 4000 bytes to the other logiBUS
- More than 1785 bytes go via ETP (Extended Transport Protocol). This only works to ONE receiver, not globally.
- Partner: NmGetCfInfo with network + filter LOGIBUS_ADD/LOGIBUS_FLT (manufacturer 1116, function 128).
- An I1 click sends: text ETP-Test 4000 Byte, then 16#00, the rest 16#FF. The stack chooses TP or ETP by itself.
- Counterpart: exercise 149b (or 149c with a buffer that is too small). Not 0x1F000-0x1FFFF: that is Fast Packet.
- Firmware from LOGIBUS 24534469 on BOTH devices.

Note: The exercise has not been tested on hardware yet. The description comes from the sub-application and its comment, the behavior is to be read as expected.

-----

## Summary

Exercise Uebung_149_AX demonstrates the modular IEC 61499 architecture in 4diac IDE.
