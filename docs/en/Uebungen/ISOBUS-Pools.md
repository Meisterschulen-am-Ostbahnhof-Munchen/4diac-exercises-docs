# ISOBUS pools and exercises

The training project has 18 ISOBUS pools (ISO Designer projects under `Ventilsteuerung/ISO-DesignerProjects`). This page shows which exercise needs which pool.

!!! note "How the assignment was derived"
    The assignment is **derived**, not defined. I searched the exercises (`.SUB`) for references to the pool constants (`Uebungen::const::UT::<pool>::...`), also through nested sub-applications. The pool follows from the folder name of the constants file. Exercises without such a reference use no VT object and are not in the table. The source is `origin/develop` of 4diac_training1.

    The assignment is not confirmed by the development. A pool that no exercise names may still be needed for experiments (see column "Other").

## Overview

| Pool | Title | Projects | Exercises | Other |
| --- | --- | --- | --- | --- |
| `Workspace` | Standard UI (**default**) | test_AX, test_B | 368 | `GcfFunctionCall`, `OPC_UA_Lokal` |
| `Workspace_AI` | Analog input | test_AX | 0 | `InputOutputTester/Button_AI_MV_OPC_UA`, `InputOutputTester/Button_AI_OPC_UA`, `InputOutputTester/Button_AI_Scaled_OPC_UA` |
| `Workspace_AI_Calibrate_2P` | Analog input, 2-point calibration | test_AX | 0 | `InputOutputTester/Button_AI_Calibrate_2P_OPC_UA`, `InputOutputTester/Button_AI_Calibrate_3P_OPC_UA` |
| `Workspace_AI_Calibrate_3P` | Analog input, 3-point calibration | test_AX | 0 | `InputOutputTester/Button_AI_Calibrate_3P_OPC_UA` |
| `Workspace_DIDO` | Digital inputs and outputs | test_AX | 0 | `InputOutputTester/Button`, `InputOutputTester/Button_DIDO_OPC_UA`, `InputOutputTester/SoftKey` |
| `Workspace_Dialog` | Dialog | test_AX | 4 | – |
| `Workspace_Dreieck` | Triangle | test_AX, test_B | 9 | – |
| `Workspace_Empty` | Empty pool | – | 0 | – |
| `Workspace_Horse` | Horse | test_AX, test_B | 3 | – |
| `Workspace_Hysterese_Horizontal` | Hysteresis, horizontal | test_AX | 0 | `Uebung_HystereseHorizontal_AX_simple`, `Uebung_HystereseHorizontal_AX_withAnalog` |
| `Workspace_Hysterese_Vertikal` | Hysteresis, vertical | test_AX | 0 | `Uebung_HystereseVertikal_AX_simple`, `Uebung_HystereseVertikal_AX_withAnalog` |
| `Workspace_Joystick` | Joystick | – | 0 | – |
| `Workspace_PI` | PI controller | test_AX | 0 | `InputOutputTester/Button_PI_OPC_UA` |
| `Workspace_PWM` | PWM | test_AX, test_B | 11 | – |
| `Workspace_PWM12` | PWM 12 bit | test_AX | 0 | `InputOutputTester/Button_PWM_OPC_UA` |
| `Workspace_Scroll` | Scroll list | test_AX | 0 | `Scroll` |
| `Workspace_TC_SC` | Task controller / sequence control | – | 0 | – |
| `Workspace_TECU` | TECU (tractor data) | test_AX, test_B | 39 | – |

## The default pool `Workspace`

Almost all exercises with a user interface use the default pool: 217 in `test_AX`, 151 in `test_B`. The full list is in the manifest `pools.json` (draft), not here.

## Exercises with their own pool

### `Workspace_Dialog`

- **test_AX:** `Uebung_269_AX`, `Uebung_270_AX`, `Uebung_271_AX`, `Uebung_272_AX`

### `Workspace_Dreieck`

- **test_AX:** `Uebung_225_AX`, `Uebung_225b_AX`, `Uebung_226_AX`, `Uebung_227_AX`, `Uebung_228_AX`, `Uebung_235_AX`
- **test_B:** `Uebung_225`, `Uebung_225b`, `Uebung_226`

### `Workspace_Horse`

- **test_AX:** `Uebung_080f_AX`
- **test_B:** `Uebung_080f`, `Uebung_213c`

### `Workspace_PWM`

- **test_AX:** `Uebung_028b2_AR`, `Uebung_028b_AR`, `Uebung_028c2_AR`, `Uebung_028c3_AR`, `Uebung_028c_AR`, `Uebung_034a1_Q1_AX`, `Uebung_034a1_Q2_AX`, `Uebung_034a1_Q4_AX`
- **test_B:** `Uebung_034a1_Q1`, `Uebung_034a1_Q2`, `Uebung_034a1_Q4`

### `Workspace_TECU`

- **test_AX:** `Uebung_070_AUI`, `Uebung_070_AX`, `Uebung_070c_AUI`, `Uebung_070d_AUI`, `Uebung_071_AUI`, `Uebung_071a_AUI`, `Uebung_071b_AUI`, `Uebung_072_AUI`, `Uebung_072c_AUI`, `Uebung_072d_AUI`, `Uebung_073_AUI`, `Uebung_073c_AUI`, `Uebung_073d_AUI`, `Uebung_074_AUI`, `Uebung_074a_AUI`, `Uebung_074b_AUI`, `Uebung_074c_AUI`, `Uebung_075a_AUI`, `Uebung_076_AUI`, `Uebung_076a_AUI`, `Uebung_076b_AUI`, `Uebung_076c_AUI`, `Uebung_077_AUI`, `Uebung_078_AUI`, `Uebung_079a_AUI`
- **test_B:** `Uebung_070`, `Uebung_070b`, `Uebung_070c`, `Uebung_071`, `Uebung_071a`, `Uebung_071b`, `Uebung_072`, `Uebung_072b`, `Uebung_072c`, `Uebung_072d`, `Uebung_073`, `Uebung_074`, `Uebung_074b`, `Uebung_076`

## Pools without an exercise

- `Workspace_AI`: no numbered exercise, used by `InputOutputTester/Button_AI_MV_OPC_UA`, `InputOutputTester/Button_AI_OPC_UA`, `InputOutputTester/Button_AI_Scaled_OPC_UA`.
- `Workspace_AI_Calibrate_2P`: no numbered exercise, used by `InputOutputTester/Button_AI_Calibrate_2P_OPC_UA`, `InputOutputTester/Button_AI_Calibrate_3P_OPC_UA`.
- `Workspace_AI_Calibrate_3P`: no numbered exercise, used by `InputOutputTester/Button_AI_Calibrate_3P_OPC_UA`.
- `Workspace_DIDO`: no numbered exercise, used by `InputOutputTester/Button`, `InputOutputTester/Button_DIDO_OPC_UA`, `InputOutputTester/SoftKey`.
- `Workspace_Empty`: no reference found in the `.SUB` files.
- `Workspace_Hysterese_Horizontal`: no numbered exercise, used by `Uebung_HystereseHorizontal_AX_simple`, `Uebung_HystereseHorizontal_AX_withAnalog`.
- `Workspace_Hysterese_Vertikal`: no numbered exercise, used by `Uebung_HystereseVertikal_AX_simple`, `Uebung_HystereseVertikal_AX_withAnalog`.
- `Workspace_Joystick`: no reference found in the `.SUB` files.
- `Workspace_PI`: no numbered exercise, used by `InputOutputTester/Button_PI_OPC_UA`.
- `Workspace_PWM12`: no numbered exercise, used by `InputOutputTester/Button_PWM_OPC_UA`.
- `Workspace_Scroll`: no numbered exercise, used by `Scroll`.
- `Workspace_TC_SC`: no reference found in the `.SUB` files.

## Open points

- `Uebung_060` and `Uebung_060_AX` use `Uebungen::const::TC::TCPool`. That is **not** a VT pool but a hand-written constants file for the task controller (DDOP). These exercises therefore belong to no pool.
- `Button_AI_Calibrate_3P_OPC_UA` also uses constants of `Workspace_AI_Calibrate_2P`. Both scripts write into the same package `UT::AIC`, the distinction is made through the names of the constants.
- The column "Projects" names the projects in which a `.SUB` uses the pool. According to the `RunSkript_*.bat` the constants are generated in more projects (for example for `Workspace_DIDO`, `_Scroll`, `_Joystick` and `_TC_SC` in `test_AX` and `test_B`).
- `Workspace_Empty`, `Workspace_Joystick` and `Workspace_TC_SC` are not named by any exercise in the `.SUB` files.
- The pool titles are derived from the folder names and not confirmed by the development.
