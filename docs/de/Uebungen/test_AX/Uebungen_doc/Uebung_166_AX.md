# Uebung_166_AX: Übung zu WIFI_AP und WIFI_MODE: eigener Access Point

Dieser Artikel beschreibt die 4diac IDE Subapplikation Uebung_166_AX (Übung zu WIFI_AP und WIFI_MODE: eigener Access Point).

----

![Uebung_166_AX_network](./Uebung_166_AX_network.svg)

## Ziel der Übung

Das Ziel dieser Übung ist die Umsetzung folgender Anforderung: **Übung zu WIFI_AP und WIFI_MODE: eigener Access Point**

-----

## Beschreibung und Komponenten

Die Übung besteht aus der Subapplikation Uebung_166_AX.SUB, welche die folgende Bausteinstruktur verwendet:

### Verwendete Funktionsbausteine (FBs)

- **DigitalInput_CLK_I1**: Instanz des Typs logiBUS::io::DI::logiBUS_IE.
  - Parameter QI = TRUE
  - Parameter Input = Input_I1
  - Parameter InputEvent = BUTTON_SINGLE_CLICK
- **AccessPoint**: Instanz des Typs logiBUS::wifi::WIFI_AP.
  - Parameter QI = TRUE
  - Parameter SSID = 'logiBUS_Uebung'
  - Parameter Password = 'logibus2026'
  - Parameter Channel = 1
  - Parameter MaxClients = 4
  - Parameter Save = FALSE
- **Modus_AP**: Instanz des Typs logiBUS::wifi::WIFI_MODE.
  - Parameter QI = TRUE
  - Parameter Mode = 2
  - Parameter Save = FALSE
- **DigitalInput_CLK_I2**: Instanz des Typs logiBUS::io::DI::logiBUS_IE.
  - Parameter QI = TRUE
  - Parameter Input = Input_I2
  - Parameter InputEvent = BUTTON_SINGLE_CLICK
- **Modus_Aus**: Instanz des Typs logiBUS::wifi::WIFI_MODE.
  - Parameter QI = TRUE
  - Parameter Mode = 0
  - Parameter Save = FALSE
- **Status**: Instanz des Typs logiBUS::wifi::WIFI_STATUS.
  - Parameter QI = TRUE
- **AP_belegt**: Instanz des Typs iec61131::comparison::F_GT.
  - Parameter IN2 = USINT#0
- **DigitalOutput_Q1_AX**: Instanz des Typs adapter::conversion::unidirectional::AX_BOOL_TO_X.
- **DigitalOutput_Q1**: Instanz des Typs logiBUS::io::DQ::logiBUS_QXA.
  - Parameter QI = TRUE
  - Parameter Output = Output_Q1

-----

## Ablauf und erwartetes Verhalten (aus dem Kommentar im Netzwerk)

- Eigener Access Point (WIFI_AP, WIFI_MODE, logiBUS_wifi).
- I1 Klick: WIFI_AP übernimmt SSID 'logiBUS_Uebung', Passwort, Kanal 1 und max. 4 Geräte, danach schaltet WIFI_MODE auf Mode 2 (AP).
- I2 Klick: WLAN aus (Mode 0). INIT schaltet nichts, erst REQ.
- Achtung: Ein Moduswechsel oder DISCONNECT schneidet eine IDE-Verbindung ab, die über dasselbe WLAN läuft.
- Q1 an = mindestens ein Gerät verbunden (Handy mit 'logiBUS_Uebung' verbinden). Watch Status: ApIP, ApClients.
- Passwort leer = offenes Netz, sonst 8..63 Zeichen. Save = TRUE schreibt nach /data/wlan.ini (bleibt nach Neustart), hier bewusst FALSE.

Hinweis: Die Übung ist noch nicht auf Hardware getestet. Die Beschreibung stammt aus der Subapplikation und ihrem Kommentar, das Verhalten ist als erwartet zu lesen.

-----

## Zusammenfassung

Die Übung Uebung_166_AX demonstriert die modulare IEC 61499 Architektur in 4diac IDE.
