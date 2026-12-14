# Hands-on: Netz und Sensorverbindung prüfen

## Ziel und Reihenfolge

Vormittags prüfst du Netzangaben und seriellen Zugang. **Erst nach dem Brokerstart** folgt die Sensorverbindung; du musst kein MQTT-Publish vor einem laufenden Broker beweisen. Eingerechnet sind 45 Minuten Vorbereitung und 75 Minuten Sensorpraxis im [Tagesplan](index.md). Trainer liefert bekannte Firmware, vorhandene Seriennummer, Kabel und lokale Verbindungsangaben.

## 1. Netzweg erfassen

Auf der **VM**: `ip -br address` und `ip route` ausführen. Auf dem **Laptop** tatsächlichen Adapter/Adresse in den Netzwerkeinstellungen ablesen (Windows zusätzlich `ipconfig`, Linux `ip -br address`; macOS Systemeinstellungen → Netzwerk). Keine ungeprüften Namen wie `wlan0` oder `en0` übernehmen.

Notiere VM-Adresse/Präfix, Gateway und Laptopnetz in `umgebung.md`. Der Sensor benötigt ein passendes **2.4-GHz-WLAN** mit Route zur VM; der Laptop darf auch per Kabel/anderem Band arbeiten, wenn der Netzweg stimmt. Gleiches Subnetz allein schliesst Clientisolation/Firewall nicht aus. AP-/Routerkonfiguration ändert nur die zuständige Betreuung.

## 2. Seriellen Zugang vorbereiten

1. Vorbereitetes Gerät und bestehende Seriennummernkennzeichnung zuordnen. Kein freies Umbenennen.
2. USB-Datenkabel verbinden, tatsächlichen Port im Geräte-Manager/System prüfen. Nur ein Monitor darf den Port belegen.
3. Seriellen Monitor auf **115200 Baud**, Newline je Nachricht einstellen. Ein Befehl ist eine JSON-Zeile. Firmware bleibt unverändert.
4. Vorhandenes Protokoll im freigegebenen lokalen Checkout lesen: `Firmware/SuvaSense_Firmware/SERIAL_PROTOCOL.md`. Bei abweichendem Stand Trainer fragen, nicht Antworten erfinden.

## 3. Sensorverbindung unter Anleitung prüfen und anpassen

Nur **eigener zugewiesener Sensor**, nicht die einzige Referenzdatenquelle. Zugangswerte über geschützten lokalen Weg erhalten, nicht im Beamerterminal oder Nachweis zeigen.

1. Monitor bereits öffnen und Sensor zurücksetzen. **Innerhalb des 5-Sekunden-Fensters** folgende Zeile senden (nicht erst das Fenster abwarten):

    ```json
    {"action":"bootloader"}
    ```

2. Im erreichten Bootloaderzustand bestehende Werte lesen. Diese einzelnen Zeilen nacheinander senden:

    ```json
    {"action":"ping"}
    {"action":"get","target":"serial_num"}
    {"action":"get","target":"ssid"}
    {"action":"get","target":"broker"}
    {"action":"get","target":"port"}
    {"action":"get","target":"topic_prefix"}
    {"action":"get","target":"publish_interval"}
    ```

    Erwartet: JSON-Pong bzw. `type: response` mit `value`, bei Fehler `error`. Kein bestimmter IP-/Logtext wird garantiert. `get`/`set` sind **nur im Bootloader** verfügbar, Runtime akzeptiert `ping`/`reboot`. Fehlt der Zustand, erneut zurücksetzen und rechtzeitig `bootloader` senden.

3. Mit Trainer die bestätigten Werte einsetzen. **Die Texte in Grossbuchstaben sind Platzhalter und müssen vor dem Senden ersetzt werden.** `broker` ist nur VM-Host/IP **ohne `tcp://` und ohne `:1883`**. Firmware ruft `_mqtt.setServer(host, port)` auf, anders als die Backend-URL.

    ```json
    {"action":"set","target":"ssid","value":"ZUGEWIESENE_SSID"}
    {"action":"set","target":"wifi_password","value":"LOKAL_GESCHUETZT_ERHALTEN"}
    {"action":"set","target":"broker","value":"ZUGEWIESENE_VM_ADRESSE"}
    {"action":"set","target":"port","value":"1883"}
    ```

    `topic_prefix` soll zur **bestehenden** Serial passen: `suva/SERIAL/`, mit abschliessendem `/`; nur bei bestätigter Abweichung unter Anleitung korrigieren. `client_id` muss eindeutig sein. MQTT-Zugänge nur falls im tatsächlichen Broker vorgesehen und geschützt setzen, keine erfundenen Pflichtpasswörter.

4. SSID/Broker/Port/Prefix erneut per `get` prüfen, **Passwörter nicht zurücklesen/protokollieren**. Zum optionalen Hardwarecheck im Bootloader unter Anleitung:

    ```json
    {"action":"selftest","target":"bme680"}
    ```

    Erwartet: `selftest_result` mit `ok` oder konkretem Fehler. Zum lokalen Sensorstream dienen `{"action":"stream","target":"start"}` und danach `{"action":"stream","target":"stop"}`. Dieser Stream ist Bootloaderdiagnose, **noch kein MQTT-Nachweis**.

5. Runtime starten:

    ```json
    {"action":"reboot"}
    ```

    Jetzt das Fenster ohne `bootloader` verstreichen lassen. Auf der VM mit `mosquitto_sub` nach [Broker-Praxis](hands-on-broker.md#4-netzweg-und-sensornachrichten) den echten Empfang prüfen. Erfolgreicher serieller Set-Befehl allein belegt keine Verbindung.

`set_serial` ist **Factory-only**. Keine Rohtextzeilen, `factory_reset` oder neue Seriennummern als Reparaturversuch senden; bei Factory-Zustand/fehlender Kennung Trainer holen. Flashen und Hardwaredefekte übernimmt die Betreuung.

## 4. Verbindung beobachten

Mindestens zehn Minuten während Dokumentation/Coaching beobachten: Anzahl und Zeitabstand eingegangener Nachrichten, Unterbrüche, tatsächliche JSON-Logs und ggf. `system.rssi` festhalten. Es gibt keinen zugesicherten `reconnect-count` und keine garantierten dekorativen Logzeilen. RSSI ist ein Diagnosehinweis, kein universeller Bestehensgrenzwert. Näher am AP oder mit anderem Datenkabel unter Anleitung vergleichen; nicht ungefragt Raum-AP/Kanal umstellen.

```mermaid
graph LR
    S[Sensor im 2.4-GHz-WLAN] --> AP[Bestätigter Access Point]
    AP --> V[Zugewiesene Debian-VM]
    V --> M[Compose-Broker Port 1883]
```

## 5. Diagnose und Selbstcheck

| Letzte erfolgreiche Stufe | Nächste Prüfung |
|---|---|
| Kein serieller Zugang | Datenkabel, tatsächlicher Port, Treiber, nur ein Monitor; Trainer |
| JSON wird gesendet, `get` klappt nicht | Baud/Newline und Bootloader **im** Fenster ausgelöst? |
| Konfig gesetzt, keine MQTT-Nachricht | Runtime aktiv? VM-Broker mit Toolclient unabhängig prüfen |
| Broker-Toolclient klappt | Sensorhost ohne URL, Port getrennt, 2.4-GHz-Netz, Prefix/Client-ID prüfen |
| Schwankender Empfang | Empfangszeiten/Logs/Stromversorgung und Netzweg vergleichen, keine pauschale Fehlerursache behaupten |
| Hardware-Selbsttest fehlerhaft | Trainer für Gerätetausch/Diagnose; bezeichnete Simulation für Brokerfortschritt |

DoD: Jede Person kann eine gelesene Einstellung und einen selbst ausgeführten Prüfschritt erklären; mindestens zwei echte oder **als Simulation markierte** Nachrichten sind empfangen. Quelle und Grenzen stehen in U2. Keine Passwörter im Nachweis.

**Weiter:** [Broker](hands-on-broker.md) falls noch offen, sonst [U2](schnittstellen.md) → [Checkpoint](checkpoint.md).
