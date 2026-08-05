# Hands-on: Integration (End-to-End mit echten Sensoren)

## :material-target: Ziel

Am Ende des Hands-on ist die **komplette Datenkette** einmal
End-to-End durchgelaufen: **ESP32 → MQTT → Backend → DB →
REST-API**. Du hast eine echte Sensor-Message im Postgres
gesehen und über die REST-API abgefragt.

Diese Session ist die **Joint-Session** mit den AE-Teams: sie
können ihre Apps live testen, ihr liefert die echten Daten.

## :material-clock-outline: Dauer

90 Minuten (Joint-Session mit AE-Teams)

## :material-book-open-outline: Voraussetzungen

- Docker-Stack läuft (von [vorheriger Hands-on](hands-on-docker-stack.md))
- ESP32-Board vom Trainer mit geflashter SuvaSense-Firmware
  und Seriennummer
- **Datenvertrag** mit den AE-Teams ist am Tag 2 fixiert worden
  (siehe [Schnittstellen](../tag-2/schnittstellen.md))

## Schritt 1: Sensor ist im WLAN und im Serial Monitor sichtbar

Auf deinem Laptop (mit USB-Kabel zum ESP32):

```bash
# Arduino IDE öffnen, Serial Monitor starten (115200 baud)
# Du solltest alle 10 Sekunden eine Zeile sehen:
#
# === Boot 47s, free heap 198432, RSSI -54 dBm ===
# BME680:   temp=23.4  hum=51  press=1013.2  gas=145
# [MQTT] Published to suva/SN12345/data (487 bytes)
```

Falls nicht: zurück zu [Hands-on Netzwerk](../tag-2/hands-on-netzwerk.md).

## Schritt 2: mosquitto_sub im Hintergrund

In einem Terminal auf der Debian-Box:

```bash
mosquitto_sub -t 'suva/+/data' -v
```

Du solltest alle 10 Sekunden eine Zeile sehen:

```
suva/SN12345/data {"bme680":{"temp":23.4,"hum":51,...}}
```

Falls **nichts** ankommt, aber der Serial Monitor zeigt
`Published to suva/SN12345/data`: Broker-Adresse auf dem ESP
falsch konfiguriert. Im 5-Sekunden-Fenster nach Reset:

```
{"action":"set","target":"broker","value":"tcp://<deine-debian-ip>:1883"}
{"action":"reboot"}
```

## Schritt 3: Backend-Log live beobachten

In einem **zweiten** Terminal:

```bash
cd ~/SuvaSense
docker compose logs -f backend | grep --color=always -E "ingest|error|ERROR"
```

Du solltest alle 10 Sekunden sehen:

```
backend_1  | ingest ok serial=SN12345 topic=suva/SN12345/data
```

Falls `ingest error`: `docker compose logs --tail=50 backend` für Details.

## Schritt 4: pgAdmin prüfen

Browser → `http://<debian-ip>:5050` → Servers → SuvaSense
Postgres → Databases → suvasense → Tables.

Rechtsklick auf `sensors` → View/Edit Data → All Rows. Spalte
`serial_number` zeigt deine Sensoren. Spalte `last_seen_at`
sollte vor wenigen Sekunden sein.

Rechtsklick auf `readings` → View/Edit Data → All Rows. Du
solltest pro Sensortyp eine Zeile pro MQTT-Message sehen
(also alle 10 s eine neue Zeile für `bme680`).

## Schritt 5: REST-API prüfen

In einem dritten Terminal:

```bash
# Liste aller Sensoren
curl -s http://localhost:8080/api/v1/sensors | python3 -m json.tool | head -30

# Letzte 10 Messungen des ersten Sensors
SERIAL=$(curl -s http://localhost:8080/api/v1/sensors | python3 -c "import sys,json; print(json.load(sys.stdin)['items'][0]['serial_number'])")
echo "Teste Sensor: $SERIAL"
curl -s "http://localhost:8080/api/v1/sensors/$SERIAL/readings?page=1&page_size=3" | python3 -m json.tool
```

Die JSON-Antwort sollte eine `items`-Liste mit deinen Push-Bundles
enthalten. Die AE-Apps sehen **exakt diese Daten**.

## Schritt 6: AE-Apps live testen

Die AE-Teams öffnen ihre Web-Apps (von ihrem Lernenden-Code)
und richten die API-URL ein:

- **API-Base-URL:** `http://<deine-debian-ip>:8080/api/v1`
- **Demo-Seriennummer:** die SN, die euer Sensor hat

Was die AE-Apps sehen sollten:

- Liste der Sensoren (mindestens deiner)
- Aktueller Temperatur/Feuchte-Wert
- Verlauf der letzten 10 Messungen

!!! success "Wenn die AE-Apps Daten zeigen, läuft alles"
    Die Plattform ist live. Die AE-Teams können ihre Apps
    fertigbauen, ihr könnt euch auf den Stresstest (Tag 4)
    konzentrieren.

## Schritt 7: Häufige Probleme im Live-Betrieb

| Symptom | Ursache | Lösung |
|---|---|---|
| Serial Monitor zeigt Publish, aber nichts kommt in DB | ESP-Broker-Adresse falsch | Trainer informieren (Firmware ist im Notfall neu zu konfigurieren) |
| DB hat Einträge, aber REST-API gibt leere Liste | Backend hat andere Datenbank-Connection | `docker compose logs backend` zeigt Fehler |
| AE-Apps zeigen "Network Error" | Falsche API-URL oder Firewall | `curl` vom AE-Laptop zur API; ggf. `iptables -L` |
| Backend schreibt langsam (>1 s pro Message) | Container-Overhead oder DB-Last | `docker stats` zeigt Ressourcenverbrauch |

## Schritt 8: Mehrere Sensoren parallel (Stresstest light)

Falls ihr mehrere geflashte ESPs habt, schaltet sie parallel ein.
Beobachtet:

- `mosquitto_sub` zeigt Messages von **allen** Sensoren
- pgAdmin `sensors`-Tabelle hat mehrere Zeilen
- REST-API `/api/v1/sensors` listet alle

Wenn ihr nur einen ESP habt: Pech, der Stresstest kommt am
**Tag 4** (mit den AE-Teams zusammen, mehrere ESPs werden vom
Trainer verteilt).

## Schritt 9: Demo-Skript vorbereiten

Für Tag 4 Abend (16:30–17:30 gemeinsame Demo-Show mit AE):

- [ ] Ein Sensor läuft stabil (RSSI > -70 dBm)
- [ ] Backend schreibt jede 10 s eine neue Reading
- [ ] AE-Apps zeigen Live-Daten
- [ ] Peinlich sauberer Code-State (`git status` clean,
      master hat alle Commits)

## Verifikation

Am Ende dieser Hands-on hast du:

- [ ] Sensor publiziert alle 10 s (Serial Monitor)
- [ ] Broker empfängt (mosquitto_sub)
- [ ] Backend persistiert (docker logs backend)
- [ ] DB speichert (pgAdmin sensors + readings)
- [ ] REST-API liefert Daten (curl)
- [ ] Mindestens eine AE-App zeigt Live-Daten

## Häufige Fehler

1. **AE-Apps können die IP nicht erreichen** – Firewall auf der
   Debian-Box? `iptables -L` zeigt Regeln. Für Bootcamp-LAN
   ist iptables normalerweise leer (alles ACCEPT).

2. **Backend-Log zeigt "MQTT subscribe failed"** – Der Backend-
   Container kann den Mosquitto-Container nicht erreichen.
   Beide müssen im selben Docker-Netz sein. `docker compose ps`
   zeigt das Netzwerk.

3. **DB hat eine Zeile, dann nichts mehr** – Vermutlich
   `ON CONFLICT DO NOTHING` greift, weil `recorded_at` + `device_uptime_s`
   identisch sind. Das ist eigentlich gut (Deduplizierung), aber
   wenn du jede Message sehen willst, prüfe `device_uptime_s`.

## Was du NICHT machst (heute)

- ❌ Echte Hardware-Probleme debuggen (z. B. falsch verdrahtet)
  → Trainer fragen
- ❌ TLS / Auth einrichten → out of scope

## Nächster Schritt

Zurück zum [Tagesplan](index.md) → [Checkpoint](checkpoint.md).