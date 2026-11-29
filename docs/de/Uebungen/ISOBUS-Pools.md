# ISOBUS-Pools und Übungen

Das Trainingsprojekt hat 18 ISOBUS-Pools (ISO-Designer-Projekte unter `Ventilsteuerung/ISO-DesignerProjects`). Diese Seite zeigt, welche Übung welchen Pool braucht.

!!! note "So ist die Zuordnung entstanden"
    Die Zuordnung ist **abgeleitet**, nicht festgelegt. Ich habe in den Übungen (`.SUB`) nach Verweisen auf die Pool-Konstanten gesucht (`Uebungen::const::UT::<Pool>::...`), auch über eingebundene Sub-Applikationen. Der Pool ergibt sich aus dem Ordnernamen der Konstantendatei. Übungen ohne solchen Verweis benutzen kein VT-Objekt und stehen nicht in der Tabelle. Die Quelle ist `origin/develop` von 4diac_training1.

    Die Zuordnung ist nicht von der Entwicklung bestätigt. Ein Pool, den keine Übung nennt, kann trotzdem für Versuche gebraucht werden (siehe Spalte „Sonstiges“).

## Übersicht

| Pool | Titel | Projekte | Übungen | Sonstiges |
| --- | --- | --- | --- | --- |
| `Workspace` | Standard-Bedienoberfläche (**Standard**) | test_AX, test_B | 368 | `GcfFunctionCall`, `OPC_UA_Lokal` |
| `Workspace_AI` | Analogeingang | test_AX | 0 | `InputOutputTester/Button_AI_MV_OPC_UA`, `InputOutputTester/Button_AI_OPC_UA`, `InputOutputTester/Button_AI_Scaled_OPC_UA` |
| `Workspace_AI_Calibrate_2P` | Analogeingang, 2-Punkt-Kalibrierung | test_AX | 0 | `InputOutputTester/Button_AI_Calibrate_2P_OPC_UA`, `InputOutputTester/Button_AI_Calibrate_3P_OPC_UA` |
| `Workspace_AI_Calibrate_3P` | Analogeingang, 3-Punkt-Kalibrierung | test_AX | 0 | `InputOutputTester/Button_AI_Calibrate_3P_OPC_UA` |
| `Workspace_DIDO` | Digitale Ein- und Ausgänge | test_AX | 0 | `InputOutputTester/Button`, `InputOutputTester/Button_DIDO_OPC_UA`, `InputOutputTester/SoftKey` |
| `Workspace_Dialog` | Dialog | test_AX | 4 | – |
| `Workspace_Dreieck` | Dreieck | test_AX, test_B | 9 | – |
| `Workspace_Empty` | Leerer Pool | – | 0 | – |
| `Workspace_Horse` | Pferd | test_AX, test_B | 3 | – |
| `Workspace_Hysterese_Horizontal` | Hysterese, horizontal | test_AX | 0 | `Uebung_HystereseHorizontal_AX_simple`, `Uebung_HystereseHorizontal_AX_withAnalog` |
| `Workspace_Hysterese_Vertikal` | Hysterese, vertikal | test_AX | 0 | `Uebung_HystereseVertikal_AX_simple`, `Uebung_HystereseVertikal_AX_withAnalog` |
| `Workspace_Joystick` | Joystick | – | 0 | – |
| `Workspace_PI` | PI-Regler | test_AX | 0 | `InputOutputTester/Button_PI_OPC_UA` |
| `Workspace_PWM` | PWM | test_AX, test_B | 11 | – |
| `Workspace_PWM12` | PWM 12 Bit | test_AX | 0 | `InputOutputTester/Button_PWM_OPC_UA` |
| `Workspace_Scroll` | Scrollliste | test_AX | 0 | `Scroll` |
| `Workspace_TC_SC` | Task Controller / Sequence Control | – | 0 | – |
| `Workspace_TECU` | TECU (Traktordaten) | test_AX, test_B | 39 | – |

## Der Standard-Pool `Workspace`

Fast alle Übungen mit Bedienoberfläche benutzen den Standard-Pool: 217 in `test_AX`, 151 in `test_B`. Die vollständige Liste steht im Manifest `pools.json` (Entwurf), nicht hier.

## Übungen mit eigenem Pool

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

## Pools ohne Übung

- `Workspace_AI`: keine nummerierte Übung, verwendet von `InputOutputTester/Button_AI_MV_OPC_UA`, `InputOutputTester/Button_AI_OPC_UA`, `InputOutputTester/Button_AI_Scaled_OPC_UA`.
- `Workspace_AI_Calibrate_2P`: keine nummerierte Übung, verwendet von `InputOutputTester/Button_AI_Calibrate_2P_OPC_UA`, `InputOutputTester/Button_AI_Calibrate_3P_OPC_UA`.
- `Workspace_AI_Calibrate_3P`: keine nummerierte Übung, verwendet von `InputOutputTester/Button_AI_Calibrate_3P_OPC_UA`.
- `Workspace_DIDO`: keine nummerierte Übung, verwendet von `InputOutputTester/Button`, `InputOutputTester/Button_DIDO_OPC_UA`, `InputOutputTester/SoftKey`.
- `Workspace_Empty`: kein Verweis in den `.SUB` gefunden.
- `Workspace_Hysterese_Horizontal`: keine nummerierte Übung, verwendet von `Uebung_HystereseHorizontal_AX_simple`, `Uebung_HystereseHorizontal_AX_withAnalog`.
- `Workspace_Hysterese_Vertikal`: keine nummerierte Übung, verwendet von `Uebung_HystereseVertikal_AX_simple`, `Uebung_HystereseVertikal_AX_withAnalog`.
- `Workspace_Joystick`: kein Verweis in den `.SUB` gefunden.
- `Workspace_PI`: keine nummerierte Übung, verwendet von `InputOutputTester/Button_PI_OPC_UA`.
- `Workspace_PWM12`: keine nummerierte Übung, verwendet von `InputOutputTester/Button_PWM_OPC_UA`.
- `Workspace_Scroll`: keine nummerierte Übung, verwendet von `Scroll`.
- `Workspace_TC_SC`: kein Verweis in den `.SUB` gefunden.

## Offene Punkte

- `Uebung_060` und `Uebung_060_AX` verwenden `Uebungen::const::TC::TCPool`. Das ist **kein** VT-Pool, sondern eine von Hand geschriebene Konstantendatei für den Task Controller (DDOP). Diese Übungen gehören deshalb zu keinem Pool.
- `Button_AI_Calibrate_3P_OPC_UA` nutzt auch Konstanten von `Workspace_AI_Calibrate_2P`. Beide Skripte schreiben in dasselbe Paket `UT::AIC`, die Unterscheidung läuft über die Namen der Konstanten.
- Die Spalte „Projekte“ nennt die Projekte, in denen eine `.SUB` den Pool nutzt. Die Konstanten werden laut den `RunSkript_*.bat` in mehr Projekten erzeugt (zum Beispiel für `Workspace_DIDO`, `_Scroll`, `_Joystick` und `_TC_SC` in `test_AX` und `test_B`).
- `Workspace_Empty`, `Workspace_Joystick` und `Workspace_TC_SC` werden in den `.SUB` von keiner Übung genannt.
- Die Titel der Pools sind aus den Ordnernamen abgeleitet und nicht von der Entwicklung bestätigt.
