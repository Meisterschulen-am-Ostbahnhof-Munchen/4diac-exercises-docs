# Uebung_007a4: Blinker mit E_CYCLE und E_T_FF_SR

[![NotebookLM](media/NotebookLM_logo.png)](https://notebooklm.google.com/notebook/a6872e59-1dfc-4132-a118-aff1bc7bc944)

Dieser Artikel beschreibt die logiBUS®-Übung `Uebung_007a4`. Sie löst das Problem von [Uebung_007a1](Uebung_007a1.md) mit einem einzigen Flip-Flop-Baustein.

----

## Ziel der Übung

Ein Blinker, der über zwei Taster ein- und ausgeschaltet wird und nach STOP immer in den Zustand AUS geht.

-----

## Beschreibung und Komponenten

In `Uebung_007a4.SUB` wird der Takt von `E_CYCLE` auf ein Flip-Flop mit Reset-Eingang gegeben.

### Funktionsbausteine (FBs)

![Uebung_007a4_network](./Uebung_007a4_network.svg)

  - **`START` (I1)**: Einfachklick (`BUTTON_SINGLE_CLICK`), startet `E_CYCLE`.
  - **`STOP` (I2)**: Einfachklick (`BUTTON_SINGLE_CLICK`), stoppt `E_CYCLE` und setzt das Flip-Flop zurück.
  - **`E_CYCLE`**: Der Taktgeber, `DT` = `T#1s`.
  - **`E_T_FF_SR`**: Toggle-Flip-Flop mit Reset (`CLK` kippt, `R` setzt `Q` auf FALSE).
  - **`DigitalOutput_Q1`**: `logiBUS_QX`, schreibt `Q` auf Ausgang Q1.

-----

## Funktionsweise

`STOP.IND` ist doppelt belegt:

```xml
<EventConnections>
    <Connection Source="START.IND" Destination="E_CYCLE.START"/>
    <Connection Source="STOP.IND" Destination="E_CYCLE.STOP"/>
    <Connection Source="E_CYCLE.EO" Destination="E_T_FF_SR.CLK"/>
    <!-- Die entscheidende Verbindung: -->
    <Connection Source="STOP.IND" Destination="E_T_FF_SR.R"/>
</EventConnections>
```

1.  **Blinkbetrieb**: Jeder Takt von `E_CYCLE` kippt das Flip-Flop, `Q1` wechselt im Sekundentakt.
2.  **Ausschalten**: `STOP` hält den Takt an und setzt das Flip-Flop über `R` zurück. Die Lampe ist nach STOP immer AUS.

-----

## Vergleich mit den Vorgängern

  - [Uebung_007a1](Uebung_007a1.md): Nach STOP hält `E_CYCLE` an, das Flip-Flop behält seinen letzten Zustand. Die Lampe bleibt zufällig AN oder AUS.
  - [Uebung_007a3](Uebung_007a3.md): Dasselbe Verhalten mit `E_SWITCH` und `E_SR`.
  - `Uebung_007a4`: Dasselbe Verhalten mit einem einzigen Baustein.
