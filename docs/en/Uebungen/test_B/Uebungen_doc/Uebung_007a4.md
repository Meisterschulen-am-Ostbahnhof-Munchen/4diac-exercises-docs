# Uebung_007a4: Flasher with E_CYCLE and E_T_FF_SR

[![NotebookLM](media/NotebookLM_logo.png)](https://notebooklm.google.com/notebook/a6872e59-1dfc-4132-a118-aff1bc7bc944)

This article describes the logiBUS® exercise `Uebung_007a4`. It solves the problem of [Uebung_007a1](Uebung_007a1.md) with a single flip-flop block.

----

## Objective of the Exercise

A flasher that is switched on and off with two buttons and always goes to the OFF state after STOP.

-----

## Description and Components

In `Uebung_007a4.SUB` the clock of `E_CYCLE` is fed to a flip-flop with a reset input.

### Function Blocks (FBs)

![Uebung_007a4_network](./Uebung_007a4_network.svg)

  - **`START` (I1)**: Single click (`BUTTON_SINGLE_CLICK`), starts `E_CYCLE`.
  - **`STOP` (I2)**: Single click (`BUTTON_SINGLE_CLICK`), stops `E_CYCLE` and resets the flip-flop.
  - **`E_CYCLE`**: The clock generator, `DT` = `T#1s`.
  - **`E_T_FF_SR`**: Toggle flip-flop with reset (`CLK` toggles, `R` sets `Q` to FALSE).
  - **`DigitalOutput_Q1`**: `logiBUS_QX`, writes `Q` to output Q1.

-----

## How It Works

`STOP.IND` is connected twice:

```xml
<EventConnections>
    <Connection Source="START.IND" Destination="E_CYCLE.START"/>
    <Connection Source="STOP.IND" Destination="E_CYCLE.STOP"/>
    <Connection Source="E_CYCLE.EO" Destination="E_T_FF_SR.CLK"/>
    <!-- The decisive connection: -->
    <Connection Source="STOP.IND" Destination="E_T_FF_SR.R"/>
</EventConnections>
```

1.  **Flashing**: Every clock of `E_CYCLE` toggles the flip-flop, `Q1` changes every second.
2.  **Switching off**: `STOP` halts the clock and resets the flip-flop through `R`. The lamp is always OFF after STOP.

-----

## Comparison with the Predecessors

  - [Uebung_007a1](Uebung_007a1.md): After STOP `E_CYCLE` halts, the flip-flop keeps its last state. The lamp stays ON or OFF by chance.
  - [Uebung_007a3](Uebung_007a3.md): The same behavior with `E_SWITCH` and `E_SR`.
  - `Uebung_007a4`: The same behavior with a single block.
