# Uebung_007a4_AX: Flasher with E_CYCLE and AX_T_FF_SR

[![NotebookLM](media/NotebookLM_logo.png)](https://notebooklm.google.com/notebook/a6872e59-1dfc-4132-a118-aff1bc7bc944)

This article describes the logiBUS® exercise `Uebung_007a4_AX`. It solves the problem of [Uebung_007a1_AX](Uebung_007a1_AX.md) with a single flip-flop block.

----

## Objective of the Exercise

A flasher that is switched on and off with two buttons and always goes to the OFF state after STOP.

-----

## Description and Components

In `Uebung_007a4_AX.SUB` the clock of `E_CYCLE` is fed to a flip-flop with a reset input.

### Function Blocks (FBs)

![Uebung_007a4_AX_network](./Uebung_007a4_AX_network.svg)

  - **`START` (I1)**: Single click (`BUTTON_SINGLE_CLICK`), starts `E_CYCLE`.
  - **`STOP` (I2)**: Single click (`BUTTON_SINGLE_CLICK`), stops `E_CYCLE` and resets the flip-flop.
  - **`E_CYCLE`**: The clock generator, `DT` = `T#1s`.
  - **`AX_T_FF_SR`**: Toggle flip-flop with reset as an adapter block (`CLK` toggles, `R` sets the output to FALSE).
  - **`DigitalOutput_Q1`**: `logiBUS_QXA`, takes the value over the adapter and writes it to output Q1.

-----

## How It Works

`STOP.IND` is connected twice:

```xml
<EventConnections>
    <Connection Source="START.IND" Destination="E_CYCLE.START"/>
    <Connection Source="STOP.IND" Destination="E_CYCLE.STOP"/>
    <Connection Source="E_CYCLE.EO" Destination="AX_T_FF_SR.CLK"/>
    <!-- The decisive connection: -->
    <Connection Source="STOP.IND" Destination="AX_T_FF_SR.R"/>
</EventConnections>
```

1.  **Flashing**: Every clock of `E_CYCLE` toggles the flip-flop, `Q1` changes every second.
2.  **Switching off**: `STOP` halts the clock and resets the flip-flop through `R`. The lamp is always OFF after STOP.

-----

## Comparison with the Predecessors

  - [Uebung_007a1_AX](Uebung_007a1_AX.md): After STOP `E_CYCLE` halts, the flip-flop keeps its last state. The lamp stays ON or OFF by chance.
  - [Uebung_007a3_AX](Uebung_007a3_AX.md): The same behavior with `E_SWITCH` and `E_SR`.
  - `Uebung_007a4_AX`: The same behavior with a single block.
