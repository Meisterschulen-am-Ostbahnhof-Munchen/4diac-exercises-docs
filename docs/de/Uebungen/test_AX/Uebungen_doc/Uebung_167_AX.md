# Uebung_167_AX: Übung zu WIFI_STA: mit einem WLAN verbinden

Dieser Artikel beschreibt die 4diac IDE Subapplikation Uebung_167_AX (Übung zu WIFI_STA: mit einem WLAN verbinden).

----

![Uebung_167_AX_network](./Uebung_167_AX_network.svg)

## Ziel der Übung

Das Ziel dieser Übung ist die Umsetzung folgender Anforderung: **Übung zu WIFI_STA: mit einem WLAN verbinden**

-----

## Beschreibung und Komponenten

Die Übung besteht aus der Subapplikation Uebung_167_AX.SUB, welche die folgende Bausteinstruktur verwendet:

### Verwendete Funktionsbausteine (FBs)

- **DigitalInput_CLK_I1**: Instanz des Typs logiBUS::io::DI::logiBUS_IE.
  - Parameter QI = TRUE
  - Parameter Input = Input_I1
  - Parameter InputEvent = BUTTON_SINGLE_CLICK
- **Modus_APSTA**: Instanz des Typs logiBUS::wifi::WIFI_MODE.
  - Parameter QI = TRUE
  - Parameter Mode = 3
  - Parameter Save = FALSE
- **Station**: Instanz des Typs logiBUS::wifi::WIFI_STA.
  - Parameter QI = TRUE
  - Parameter SSID = 'MeinWLAN'
  - Parameter Password = 'MeinPasswort'
  - Parameter Save = FALSE
- **DigitalInput_CLK_I2**: Instanz des Typs logiBUS::io::DI::logiBUS_IE.
  - Parameter QI = TRUE
  - Parameter Input = Input_I2
  - Parameter InputEvent = BUTTON_SINGLE_CLICK
- **DigitalOutput_Q1_AX**: Instanz des Typs adapter::conversion::unidirectional::AX_BOOL_TO_X.
- **DigitalOutput_Q1**: Instanz des Typs logiBUS::io::DQ::logiBUS_QXA.
  - Parameter QI = TRUE
  - Parameter Output = Output_Q1

-----

## Ablauf und erwartetes Verhalten (aus dem Kommentar im Netzwerk)

- Mit einem WLAN verbinden (WIFI_STA, WIFI_MODE, logiBUS_wifi).
- Vorher SSID und Password am Baustein Station auf das eigene Netz setzen.
- I1 Klick: WIFI_MODE schaltet auf Mode 3 (AP + Station, der Access Point bleibt), dann CONNECT. Q1 an = verbunden und IP erhalten.
- Wiederverbinden läuft endlos (Pause 5 s bis 60 s). I2 Klick: DISCONNECT, danach verbindet die Station nicht mehr von selbst.
- QO = TRUE bei CNF heißt nur: Auftrag angenommen. Ob die Verbindung steht, melden erst IND, Connected und IP.
- CONNECT braucht Mode 1 oder 3. Bei Mode 0 oder 2 zeigt STATUS 'station off'.
- Watch: STATUS (auch Abbruchgrund), IP. Save = TRUE merkt SSID und Passwort in /data/wlan.ini.
- Achtung: Ein Moduswechsel oder DISCONNECT schneidet eine IDE-Verbindung ab, die über dasselbe WLAN läuft.

Hinweis: Die Übung ist noch nicht auf Hardware getestet. Die Beschreibung stammt aus der Subapplikation und ihrem Kommentar, das Verhalten ist als erwartet zu lesen.

-----

## Zusammenfassung

Die Übung Uebung_167_AX demonstriert die modulare IEC 61499 Architektur in 4diac IDE.
