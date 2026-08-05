# Hands-on: MQTT-Broker aufsetzen

## :material-target: Ziel

Am Ende des Hands-on läuft auf der **Debian-Desktop-Box** ein
**Mosquitto-Broker**, der von den ESP32-Sensoren im LAN
erreichbar ist. Du kannst mit `mosquitto_pub` und
`mosquitto_sub` testen.

## :material-clock-outline: Dauer

90 Minuten (inkl. Test mit echten Sensoren, falls verfügbar)

## :material-book-open-outline: Voraussetzungen

- Debian-Box läuft (vom Trainer bereitgestellt)
- Du bist per SSH auf der Box eingeloggt
- Theorie-Block: [MQTT](theorie-mqtt.md) gelesen

## Schritt 1: Mosquitto installieren

Auf der VM (per SSH):

```bash
# System aktualisieren
sudo apt update

# Mosquitto installieren (Broker + Clients)
sudo apt install -y mosquitto mosquitto-clients

# Version prüfen
mosquitto -h
mosquitto_pub --help | head -5
```

Die Installation erstellt automatisch einen systemd-Service.

## Schritt 2: Minimale Konfiguration

Die Default-Konfiguration ist sicher, aber für den Bootcamp
etwas restriktiv. Eigene Config anlegen:

```bash
sudo nano /etc/mosquitto/conf.d/bootcamp.conf
```

Inhalt:

```conf
# Standard-Listener auf Port 1883 für alle Interfaces
listener 1883 0.0.0.0
allow_anonymous true

# Persistenz aus (reicht für Bootcamp, spart Disk-I/O)
persistence false

# Log nur Warnings und höher (default ist "information" = sehr gesprächig)
log_type warning
log_type error

# Logging-Destination: stdout (Docker-kompatibel) und Syslog
log_dest stdout
log_dest syslog
```

!!! tip "Speichern in nano"
    `Ctrl+O` → Enter (speichern) → `Ctrl+X` (beenden).

## Schritt 3: Service starten und prüfen

```bash
# Service neu starten
sudo systemctl restart mosquitto
sudo systemctl status mosquitto

# Sollte zeigen: active (running)
# Mit 'q' raus aus dem Status-Viewer
```

Test, ob der Broker auf Port 1883 hört:

```bash
sudo ss -tlnp | grep 1883
# Sollte zeigen: LISTEN 0  100  *:1883  *:*  users:(("mosquitto",...))
```

## Schritt 4: Erste Test-Messages

In **zwei** SSH-Sessions auf der VM (oder einem Terminal + einer
zweiten SSH-Session):

**Session 1: Subscriber**

```bash
mosquitto_sub -t 'test/#' -v
```

(Subscripe auf alles unter `test/`.)

**Session 2: Publisher**

```bash
mosquitto_pub -t test/hello -m 'Funktioniert!'
```

Du solltest in Session 1 sehen:

```
test/hello Funktioniert!
```

!!! success "Wenn du das siehst, läuft der Broker"
    Herzlichen Glückwunsch. Dein Mosquitto-Broker ist
    funktionsfähig.

## Schritt 5: Test mit echten ESP32-Daten (falls verfügbar)

Falls du schon einen ESP32 mit der SuvaSense-Firmware geflasht
hast, sollte er nach WLAN-Verbindung automatisch auf
`suva/<serial>/data` publishen.

Im Subscriber:

```bash
mosquitto_sub -t 'suva/+/data' -v

# Du solltest alle 10 Sekunden eine Zeile sehen:
# suva/SN12345/data {"bme680":{"temp":23.4,"hum":51,"press":1013.2,"gas":145.6}}
```

Falls **nichts** ankommt: zurück zur
[Diagnose-Checkliste in Hands-on Netzwerk](hands-on-netzwerk.md#schritt-7-diagnose-checkliste-bei-problemen).

## Schritt 6: Sicherheits-Check

Der Broker ist aktuell **komplett offen** (`allow_anonymous
true`, kein Passwort). Für den Bootcamp akzeptabel (im LAN
isoliert), für Produktion **nicht**.

Für den Bootcamp:

- [ ] Broker läuft auf Port 1883
- [ ] `allow_anonymous true` (jeder im LAN darf publishen und
      subscriben)
- [ ] Logging auf `warning` (nicht zu viel Output)
- [ ] Service ist `enabled` (startet nach Reboot automatisch)

```bash
# Auto-Start prüfen
sudo systemctl is-enabled mosquitto
# Sollte zeigen: enabled
```

## Schritt 7: Mehrere Sensoren parallel testen (Stresstest light)

Falls ihr mehrere ESPs habt, lasst sie alle parallel laufen
und beobachtet mit `mosquitto_sub`:

```bash
mosquitto_sub -t 'suva/+/data' -v

# Zähle die Messages pro Minute
# 3 Sensoren → 3 × 6 = 18 Messages pro Minute (alle 10 s)
# 6 Sensoren → 6 × 6 = 36 Messages pro Minute
```

Wenn Messages **ausbleiben** oder **deutlich langsamer** als
erwartet kommen: einer der Sensoren hat ein WLAN-Problem.

## Schritt 8: Snapshot der VM

Wenn alles läuft: **Snapshot machen** (mit **Timeshift** oder
einem Docker-Volume-Backup), damit du bei Problemen morgen
in 10 Sekunden zum frischen Stand zurückrollen kannst.

## Verifikation

Am Ende dieser Hands-on hast du:

- [ ] Mosquitto läuft als systemd-Service
- [ ] `mosquitto_sub` zeigt Messages von `mosquitto_pub` an
- [ ] `mosquitto_sub` zeigt Messages von echten ESP32 (falls vorhanden)
- [ ] Service ist `enabled` (startet nach Reboot)
- [ ] VM-Snapshot existiert
- [ ] Du weisst, wie du den Broker stoppst (`sudo systemctl stop mosquitto`)

## Häufige Probleme

??? failure "Port 1883 ist nicht in `ss`-Output"
    Mosquitto läuft nicht. `sudo systemctl status mosquitto`
    zeigt den Fehler. Häufig: Syntaxfehler in `bootcamp.conf`.

??? failure "Connection refused beim Subscriber"
    Firewall? `sudo iptables -L` sollte leer sein (oder ACCEPT
    für Port 1883). Häufig: UFW aktiv → `sudo ufw allow 1883`.

??? failure "Publisher sieht Messages, aber Subscriber nicht"
    Auf dem falschen Topic subscribed? Oder QoS-Mismatch? Mit
    `-v` und `-t` exakt prüfen.

??? failure "Broker läuft, aber ESP32 connected nicht"
    Hat der ESP32 die **richtige Broker-IP**? Im Serial Monitor
    schauen, was als `mqtt_server` konfiguriert ist. Wenn dort
    `localhost` steht → das geht **nur** wenn der ESP32 selbst
    der Broker ist. Für unseren Fall: `tcp://<vm-ip>:1883`.

## Was du NICHT machst (heute)

- ❌ TLS / Authentifizierung – out of scope für Bootcamp
- ❌ Backend-Integration – kommt Tag 3 (Docker-Stack)
- ❌ Persistenz / QoS 2 – nicht nötig

## Nächster Schritt

Zurück zum [Tagesplan](index.md) → [Schnittstellen klären](schnittstellen.md)
(13:00–15:00, Joint-Session mit AE-Teams).