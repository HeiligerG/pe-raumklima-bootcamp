# Hands-on: Compose-Broker starten

## Ziel und Voraussetzungen

In etwa 90 Minuten startest du nur Mosquitto aus dem vorhandenen Stack und prüfst Publish/Subscribe; Sensorbeobachtung folgt im Nachmittagsblock. VM-Zugang, Docker/Compose, Checkout, freigegebenes isoliertes Netz und **gültige private `Backend/.env`** sind nötig. [Setup](../start/setup.md#private-laufzeitkonfiguration-vor-dem-ersten-compose-aufruf) vollständig bearbeiten, **bevor** du irgendeinen Compose-Befehl nutzt.

## 1. Richtigen Ort und Konflikte prüfen

**VM, SSH, im bereitgestellten SuvaSense-Root:**

```bash
pwd
git rev-parse --short HEAD
sudo docker ps --format 'table {{.Names}}\t{{.Ports}}\t{{.Status}}'
sudo ss -ltnp '( sport = :1883 or sport = :9001 )'
systemctl is-active mosquitto
systemctl is-enabled mosquitto
```

`inactive`, `disabled` oder «Unit ... not found» können bei nicht installiertem nativen Broker erwartet sein; das ist **kein Installationsauftrag**. Freie Ports oder bereits der bestätigte eigene Compose-Broker sind das Ziel. Existiert ein anderer Container/native Dienst, zuerst Eigentümer/Umgebung ermitteln. Nichts ungefragt beenden.

**Nur wenn ein bestätigter nativer Altbroker auf dieser eigenen VM ersetzt werden darf:** Vorher Status/Konfigurationsort und Freigabe notieren. Dann auf der VM:

```bash
sudo systemctl stop mosquitto
sudo systemctl disable mosquitto
sudo ss -ltnp '( sport = :1883 or sport = :9001 )'
```

Erwartet: Port frei und nativer Autostart deaktiviert. Konfiguration nicht löschen. Ist Port weiter belegt, Prozess mit Trainer identifizieren, nicht «kill auf Verdacht». Wenn stattdessen schon derselbe eigene Compose-Broker läuft, weiterverwenden. Keine zweite Brokerinstallation; `mosquitto-clients` auf der VM liefert nur Tools.

## 2. Konfiguration vor jedem Aufruf sichern, nur Broker starten

Definiere in dieser VM-Shell die [Funktion `dc`](../start/setup.md#sicherer-compose-einstieg-fur-alle-folgenden-tage). Sie prüft **auch vor Status-/Log-/exec-Aufrufen** Dateibestand und Compose-Modell. Gültige private Werte sind schon vorher mit Trainer geprüft; Modellvalidierung allein reicht nicht.

```bash
dc config --quiet
dc up -d mosquitto
dc ps mosquitto
dc logs --tail=50 mosquitto
```

Erwartet: `mosquitto` läuft und veröffentlicht 1883/9001, übrige Dienste sind noch nicht gestartet. Aktuelle `mosquitto.conf` wird read-only eingebunden; sie erlaubt anonymen Zugriff, aktiviert Persistenz und loggt nach stdout. **Nicht** durch eine neu erfundene native Konfiguration ersetzen. Dies ist nur für das freigegebene isolierte Kursnetz; Trainer begrenzt Zugriff, keine Internetfreigabe.

## 3. Jede Person testet Pub/Sub

Auf der **VM** in zwei SSH-Terminals. Falls Clients fehlen: `sudo apt install mosquitto-clients` nach Paketfreigabe; **nicht** `mosquitto` installieren.

Terminal A, Subscriber (den Namespace `PE-A` vom Trainer eindeutig zuweisen lassen):

```bash
mosquitto_sub -h 127.0.0.1 -p 1883 -t 'test/PE-A/#' -v
```

Terminal B, Publisher:

```bash
mosquitto_pub -h 127.0.0.1 -p 1883 -t 'test/PE-A/hello' -m 'Funktioniert!'
```

Erwartet in A:

```text
test/PE-A/hello Funktioniert!
```

`-h` bezeichnet Host, `-p` Port, `-t` Topic, `-m` Nachricht, `-v` zeigt Topic plus Payload. Der Subscriber bleibt bis Ctrl+C offen. **Rollen wechseln**, eigenen Text schicken und erklären. Das `test/`-Topic wird später nicht vom Backend abonniert.

Wenn du einen Toolclient **im Brokercontainer** nutzen willst, erfolgt der Aufruf aus der VM im Root mit definiertem `dc`:

```bash
dc exec mosquitto mosquitto_sub -h 127.0.0.1 -p 1883 -t 'test/PE-A/#' -v
```

Hier ist `127.0.0.1` der **Brokercontainer selbst**. Das ist keine zusätzliche Brokerinstallation.

## 4. Netzweg und Sensornachrichten

Auf einem **zweiten Laptop** mit vorhandenem MQTT-Client denselben Test gegen die **zugewiesene VM-Adresse** wiederholen: Host im Tool/`-h` ist die VM, nicht Laptop-`localhost`. Bei fehlendem Laptopclient kann Trainer die Gegenprobe mit einem vorbereiteten Client machen; PE bedient und erklärt selbst. Portfreigabe/Clientisolation gezielt prüfen lassen.

Nun [Sensor unter Anleitung konfigurieren](hands-on-netzwerk.md#3-sensorverbindung-unter-anleitung-prufen-und-anpassen). Auf der **VM** beobachten:

```bash
mosquitto_sub -h 127.0.0.1 -p 1883 -t 'suva/+/data' -v
```

Erwartet: Nachrichten des zugewiesenen Sensors im gelesenen Intervall, keine bestimmten erfundenen Logtexte. Mindestens zwei Empfangszeiten notieren. Temperatur/Feuchte im `bme680`-Objekt finden, Quelle als real markieren. Keine Backend-/API-Ausgabe verlangen.

## 5. Rückfall ohne echte Hardware

Trainer reserviert eine **freie Testserial**, z. B. `PE-A-TEST-001`; niemals reale Sensorserial verwenden. **VM, zwei Terminals:** Subscriber wie oben offen lassen, dann zwei vollständige **simulierte** Nachrichten schicken:

```bash
mosquitto_pub -h 127.0.0.1 -p 1883 -t 'suva/PE-A-TEST-001/data' \
  -m '{"bme680":{"temp":23.4,"hum":50,"press":1013.2,"gas":145.6}}'
sleep 10
mosquitto_pub -h 127.0.0.1 -p 1883 -t 'suva/PE-A-TEST-001/data' \
  -m '{"bme680":{"temp":23.5,"hum":50,"press":1013.2,"gas":145.6}}'
```

Ohne `-r`, ohne Retain. Erwartet: zwei Zeilen mit identischem Topic und unterschiedlichen Temperaturwerten, rund zehn Sekunden Abstand. Das beweist Broker/Toolclient, nicht Hardware. [U2-Vorlage](../vorlagen.md#verbindungspaket-und-ubergabe) entsprechend beschriften.

## Hilfe nach letzter erfolgreicher Stufe

| Beobachtung | Nächster begrenzter Check |
|---|---|
| env-Datei fehlt/Modell ungültig | Private Vorlage und Verzeichnis mit Trainer prüfen; kein leeres Provisorium |
| Port belegt | `ss`/Containerliste und Eigentümer prüfen; nur bestätigten Altbroker stoppen |
| VM-Toolclient bekommt «refused» | `dc ps mosquitto`, dann Logs und Portmapping prüfen |
| VM klappt, anderer Laptop nicht | Ziel-IP, Router/Clientisolation und gezielte Firewallregel mit Trainer; Firewall nicht abschalten |
| Toolclient klappt, Sensor nicht | Firmwarehost **ohne URL**, Port, WLAN und tatsächliche Serialantworten prüfen |
| Subscriber bleibt leer | Exaktes Topic, gleicher Broker, Subscriber **vor** Publish gestartet? Ohne Retain kein alter Verlauf |

Nicht jeder Fehler ist WLAN oder QoS. Ausgabe lesen und Hypothese prüfen, erst danach gezielte Massnahme. Bei Unsicherheit nach [Hilfestufen](../start/arbeitsweise.md#hilfe-bei-blockaden) Trainer holen.

## Nachweis / nächster Schritt

Jede Person zeigt selbst Pub/Sub und erklärt die Adresswahl. Halte Brokerzustand, Quellen, zwei Nachrichten und Grenzen fest; keine Geheimnisse. Broker läuft für Tag 3 weiter, kein nativer Parallelpfad. **Weiter:** [U2 übergeben](schnittstellen.md) → [Checkpoint](checkpoint.md).
