# Hands-on: Netzwerk vorbereiten

## :material-target: Ziel

Am Ende des Hands-on ist das Schulungs-LAN **stabil genug**, dass
10+ ESP32-Sensoren gleichzeitig MQTT-Publishes an den Broker
schicken können, ohne Verbindungsabbrüche. Du kennst die
Schritte, um ein Problem zu diagnostizieren.

## :material-clock-outline: Dauer

60 Minuten (in zwei 30-Min-Blöcken mit Sensoren-Input dazwischen)

## :material-book-open-outline: Voraussetzungen

- Theorie-Block: [Netzwerk](theorie-netzwerk.md) und [Sensoren](theorie-sensoren.md) gelesen
- ESP32-Board vom Trainer (geflasht mit Seriennummer)
- Laptop mit WLAN

## Schritt 1: WLAN auf dem Laptop prüfen

```bash
# macOS:
# WiFi-Symbol oben rechts → das Schulungs-WLAN ist aktiv?
# Alternativ: System Settings → Network → Wi-Fi

# Linux:
nmcli connection show --active
iwconfig wlan0 | grep -E "Signal|ESSID"

# Windows:
# Win+R → ncpa.cpl → Wi-Fi-Adapter ist aktiv und verbunden?
```

Was du wissen willst:

- **SSID:** der WLAN-Name (vom Trainer)
- **Signal:** mindestens 3 von 5 Balken am Laptop
- **Band:** 2.4 GHz (im Router-UI prüfen, falls unsicher)

## Schritt 2: ESP32 mit WLAN verbinden

Auf dem ESP32 ist die WLAN-Konfiguration im **NVS-Speicher**.
Sie wurde beim Flashen einmalig gesetzt. Falls du sie ändern
willst (anderes WLAN, anderes Passwort):

Im Arduino IDE → Serial Monitor (115200) → **5-Sekunden-Fenster
nach Reset** abwarten → dann schnell tippen:

```
{"action":"set","target":"ssid","value":"SCHULUNGS_WLAN"}
{"action":"set","target":"wifi_password","value":"passwort123"}
{"action":"reboot"}
```

Nach dem Reboot sollte der ESP32 im WLAN sein. Im Serial
Monitor siehst du:

```
[WiFi] Connecting to SCHULUNGS_WLAN.......... connected!
[WiFi] IP: 192.168.1.105, RSSI: -52 dBm
```

!!! tip "5-Sekunden-Fenster"
    Das Fenster ist kurz. Wenn du zu langsam bist, mach den ESP32
    nochmal aus und ein und probiere es nochmal. Übung macht den
    Meister.

## Schritt 3: Erste MQTT-Test-Message vom ESP

Falls die Firmware bereits so konfiguriert ist, dass sie auf
einen Broker publishen soll:

Im Serial Monitor solltest du alle 10 Sekunden eine Zeile sehen:

```
[MQTT] Connecting to 192.168.1.50:1883...... connected!
[MQTT] Published to suva/SN12345/data (487 bytes)
```

Falls **nicht** – erst Sensor- und Broker-Konfiguration
sicherstellen, bevor du weiter machst. Die nächste Hands-on-
Seite (Broker aufsetzen) ist erst sinnvoll, wenn dein ESP32
bereit ist zu publishen.

## Schritt 4: WLAN-Stabilität testen

10 Minuten warten. Während du wartest, schaust du alle 60
Sekunden auf den Serial Monitor:

```bash
[WiFi] RSSI: -52 dBm, reconnect-count: 0
[WiFi] RSSI: -54 dBm, reconnect-count: 0
[WiFi] RSSI: -85 dBm, reconnect-count: 0   ← schwach!
[WiFi] RSSI: -49 dBm, reconnect-count: 1   ← reconnect
```

Zähle die `reconnect-count`-Werte. Mehr als 2 pro 10 Minuten
heisst: das WLAN ist instabil. Trainer informieren, AP-Position
prüfen.

## Schritt 5: AP-Position evaluieren (im Team)

Im Schulungsraum gibt es typisch **einen** oder **zwei** APs.

**Wenn ein AP pro Team:** der AP steht auf eurem Tisch oder in
der Nähe. Prüft, ob alle ESPs in Reichweite sind (RSSI >
-70 dBm).

**Wenn ein AP für alle:** der AP muss den **ganzen Raum**
abdecken. Wenn der ESP am entferntesten Tisch RSSI -85 dBm
hat, braucht ihr entweder:

- einen zweiten AP (vom Trainer)
- einen ESP mit externer Antenne (SuvaSense-Board hat eine
  **onboard** Antenne, also nicht änderbar – das ist die
  Grenze)
- den Sensor **näher** am AP platzieren

```mermaid
graph LR
    AP[AP zentral im Raum]
    A[ESP Tisch 1<br/>RSSI -45]
    B[ESP Tisch 5<br/>RSSI -60]
    C[ESP am Rand<br/>RSSI -82]
    AP --- A
    AP --- B
    AP --- C
```

## Schritt 6: Test mit `mosquitto_sub` (Vorbereitung Broker-Hands-on)

Falls der Mosquitto-Broker schon läuft (vom Trainer
vorbereitet), kannst du jetzt testen, ob dein ESP32
ankommt:

```bash
# Auf der Debian-Box mit dem Broker:
mosquitto_sub -t 'suva/+/data' -v

# Du solltest alle 10 Sekunden eine Zeile sehen wie:
# suva/SN12345/data {"bme680":{"temp":23.4,"hum":51,"press":1013.2,"gas":145.6},...}
```

Falls **nichts** ankommt: erst Schritt 7.

## Schritt 7: Diagnose-Checkliste bei Problemen

Gehe diese Liste der Reihe nach durch, bis das Problem gefunden ist:

| Schritt | Frage | Wie prüfen? |
|---|---|---|
| 1 | Läuft der ESP32? | Serial Monitor zeigt Output? |
| 2 | Ist das WLAN verbunden? | `RSSI` im Serial Monitor, nicht `reconnect-count: 999` |
| 3 | Hat der ESP eine IP? | `IP: 192.168.1.X` im Serial Monitor |
| 4 | Ist der Broker erreichbar? | `ping 192.168.1.50` auf der VM |
| 5 | Läuft der Broker? | `docker ps \| grep mosquitto` |
| 6 | Passt das Topic? | Genau `suva/<serial>/data` (kein Tippfehler) |
| 7 | Passt der Port? | `1883` (nicht 8883 für TLS) |
| 8 | Wird die Message wirklich gesendet? | `mosquitto_sub -t 'suva/+/data' -v` (zeigt Publishes) |

Wenn nach Schritt 8 immer noch nichts kommt: **Trainer holen**.

## Verifikation

Am Ende dieser Hands-on hast du:

- [ ] Laptop ist im Schulungs-WLAN (2.4 GHz)
- [ ] ESP32 ist im WLAN und hat eine IP bekommen
- [ ] Serial Monitor zeigt `RSSI: <Wert> dBm` mit
      `reconnect-count` ≤ 2
- [ ] Falls der Broker schon läuft: `mosquitto_sub` zeigt
      Messages vom ESP

## Was du NICHT machst (heute)

- ❌ Mosquitto installieren/starten – kommt nächste Hands-on
- ❌ Backend starten – kommt Tag 3
- ❌ Eigene MQTT-Topics definieren – das macht die Joint-Session
  mit den AE-Teams

## Häufige Probleme

??? failure "ESP32 verbindet sich nicht mit WLAN"
    Passwort falsch? SSID exakt gleich (Gross-/Kleinschreibung)?
    2.4 GHz aktiv? Versuche es mit dem **5-Sekunden-Fenster**-
    Workflow (Schritt 2).

??? failure "RSSI ist sehr schwach (-80 dBm oder schlechter)"
    AP zu weit weg. Verschiebe den Sensor näher zum AP, oder
    platziere einen AP-Sekundär in der Nähe des Sensors.

??? failure "ESP32 verbindet sich, verliert aber nach 30 s die Verbindung"
    Spannungsversorgung zu schwach (USB-Hub ohne eigenes Netzteil)
    oder WLAN-Kanal-Überlastung. Versuche andere Kanäle (1, 6, 11).

## Nächster Schritt

Zurück zum [Tagesplan](index.md) → [Hands-on: Broker aufsetzen](hands-on-broker.md).