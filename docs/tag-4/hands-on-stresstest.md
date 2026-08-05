# Hands-on: Stresstest

## :material-target: Ziel

Am Ende des Hands-on ist die Plattform **mit 3–5 Sensoren
parallel** stabil gelaufen (mindestens 30 Min, besser 1 h). Du
hast die Metriken dokumentiert und kannst am Abend die
Stabilität in der Live-Demo demonstrieren.

## :material-clock-outline: Dauer

90 Minuten (theoretisch; je nach Sensor-Anzahl auch länger)

## :material-book-open-outline: Voraussetzungen

- Docker-Stack läuft (von Tag 3)
- Mindestens **3 ESP32** mit geflashter SuvaSense-Firmware
- Theorie-Block: [Stresstest](theorie-stresstest.md) gelesen
- [Demo-Skript](hands-on-demo-skript.md) überflogen (für den
  Abend)

## Schritt 1: Mehrere Sensoren vorbereiten

Im Idealfall hast du 3–5 ESPs vom Trainer. Jeder braucht eine
**eigene Seriennummer** (z. B. `SN12345`, `SN67890`, `DEMO-001`,
`TEST-01`, `TEST-02`).

Falls du weniger ESPs hast: simuliere die anderen mit
`mosquitto_pub` (siehe Schritt 2).

## Schritt 2: Test-Sensoren via mosquitto_pub simulieren

Auf der Debian-Box (oder mehrere Terminals/Sessions):

```bash
# In je einem Terminal – simulierte Sensoren
mosquitto_pub -t suva/SIM-001/data -r -m \
  '{"bme680":{"temp":22.5,"hum":50,"press":1013,"gas":145}}'

mosquitto_pub -t suva/SIM-002/data -r -m \
  '{"bme680":{"temp":17.8,"hum":68,"press":1015,"gas":160}}'

mosquitto_pub -t suva/SIM-003/data -r -m \
  '{"bme680":{"temp":25.3,"hum":42,"press":1010,"gas":130}}'
```

**Hinweis:** `-r` setzt `retained = true`, das heisst der Broker
behält die letzte Message. Für echte Sensoren ist das **falsch**
(siehe [MQTT-Vertrag](../projekt/mqtt-vertrag.md)), aber für
Test-Sensoren ist es OK.

## Schritt 3: Subscriber starten (Monitor)

In einem Terminal:

```bash
# Alle Sensoren beobachten
mosquitto_sub -t 'suva/+/data' -v

# Du solltest Messages von allen Sensoren sehen, alle 10 s
# (oder einmalig für retained SIM-Sensoren)
```

Zähle die Messages pro Minute. Bei 3 echten Sensoren: 3 × 6 = 18
pro Minute. Plus 3 retained SIM-Sensoren = 3 sofort beim Start.

## Schritt 4: Backend live überwachen

In einem weiteren Terminal:

```bash
cd ~/SuvaSense
docker stats
```

Du siehst eine Live-Tabelle mit RAM/CPU/Netzwerk pro Container.
**Wichtig zu beobachten:**

- Backend-RAM: < 200 MB (sonst Memory-Leak)
- Postgres-RAM: < 500 MB
- CPU: niedrig (Idle: < 5 % pro Container)

In einem weiteren Terminal:

```bash
docker compose logs -f backend | grep -E "ingest|error"
```

Du solltest alle 10 s `ingest ok serial=...` sehen.

## Schritt 5: DB-Counts prüfen

In pgAdmin (oder `psql`):

```sql
-- Total Messages pro Sensor-Typ
SELECT s.serial_number, r.sensor_type, COUNT(*) as readings
FROM readings r
JOIN sensors s ON r.sensor_id = s.id
GROUP BY s.serial_number, r.sensor_type
ORDER BY s.serial_number, r.sensor_type;

-- Erwartung: Bei 3 echten Sensoren, 30 Min Laufzeit:
-- readings = 3 Sensoren × 6 Messages/Min × 30 Min = 540
-- Plus Redelivery-Schwankungen, also 530-560 ist normal.
```

## Schritt 6: Verbindungsabbruch simulieren

**Test:** Was passiert, wenn ein ESP kurz vom Strom getrennt wird?

1. Nimm einen ESP aus der Steckdose
2. Warte 30 Sekunden
3. Stecke ihn wieder ein

Beobachte:

- **mosquitto_sub** (Schritt 3): Message-Lücke von ~3 Messages
- **Backend-Log** (Schritt 4): keine Fehler (ESP war nicht da, ist
  erwartet)
- **DB-Counts** (Schritt 5): sobald der ESP zurück ist, sollte
  der Count wieder steigen

Falls nach dem Wiedereinstecken **keine neuen Messages** kommen:

- Serial Monitor checken – ist die Firmware bereit?
- WLAN noch verbunden? `RSSI`-Wert sichtbar?
- Im Notfall: Trainer informieren (Firmware wird vom Trainer konfiguriert)

## Schritt 7: Backend-Restart

**Test:** Plattform bleibt stabil, wenn das Backend kurz weg ist.

1. `docker compose restart backend`
2. Beobachte:
   - Andere Services (mosquitto, postgres, pgadmin) laufen weiter
   - Mosquitto **speichert** die Messages der ESPs im RAM
   - Wenn Backend zurück ist, holt es die **verpassten Messages** nach
3. Backend-Log nach Restart: `ingest ok` für die verpassten
   Messages

!!! tip "Wichtig"
    Der Mosquitto-Broker ist **persistent** (default `persistence true`).
    Selbst wenn der Broker neu startet, gehen die noch nicht
    zugestellten Messages nicht verloren (sie werden in der
    `mosquitto.db`-Datei gespeichert).

## Schritt 8: REST-API-Last testen (mit den AE-Teams)

Fragt die AE-Teams, ob sie ihre App auf eure API-URL
umstellen können. Falls ja:

- Mehrere AE-Apps parallel die API abfragen
- Beobachte: antwortet das Backend weiterhin in < 100 ms?

Falls keine AE-Teams verfügbar (z. B. weil sie selbst Stresstest
machen): simuliere Last mit `curl`:

```bash
# 20 parallele Anfragen
for i in {1..20}; do
  curl -s "http://localhost:8080/api/v1/sensors/SN12345/readings?page=1&page_size=10" > /dev/null &
done
wait
```

## Schritt 9: 30-Min-Laufzeit-Timer starten

Falls du den Stresstest richtig durchziehen willst (und nicht
nur Smoke-Test):

```bash
# Timer starten
echo "Stresstest gestartet um $(date)" > /tmp/stresstest.log
date
echo "Stresstest laeuft 30 Min. Beobachte: docker stats, Backend-Log, pgAdmin"
echo "Nach 30 Min: DB-Counts pruefen, Snapshot der VM, Demo-Skript finalisieren"
```

Nutze die Zeit für:
- Andere Aufgaben
- Oder einfach nur zuschauen, dass alles läuft (didaktisch wertvoll
  für die AE-Teams: "schaut mal, 30 Min ohne Probleme")

## Verifikation

Am Ende dieser Hands-on hast du:

- [ ] Mindestens 3 Sensoren publishen parallel (echt oder
      simuliert)
- [ ] Backend-RAM < 200 MB nach 30 Min Laufzeit
- [ ] DB-Counts entsprechen der Erwartung (Anzahl Messages
      ≈ Anzahl Publishes)
- [ ] Backend-Restart überlebt ohne Datenverlust
- [ ] REST-API antwortet in < 100 ms auch unter Last
- [ ] Snapshot der VM existiert
- [ ] `pg_dump` der DB existiert (Backup)

## Häufige Probleme

??? failure "Backend-RAM wächst kontinuierlich"
    Memory-Leak im Backend. Sofort restart
    (`docker compose restart backend`). Wenn es wiederkommt:
    Trainer informieren, ist ein bekannter Bugfix nötig.

??? failure "Mosquitto loggt 'no subscribers for topic'"
    Backend ist nicht subscribed. Backend-Container
    neustarten oder Stack neu starten.

??? failure "Doppelte Einträge in DB"
    `ON CONFLICT DO NOTHING` greift nicht. Wahrscheinlich
    unterschiedliche `device_uptime_s`-Werte. Akzeptabel für
    Bootcamp, in Produktion härtere Constraint.

??? failure "REST-API antwortet mit 500"
    Backend-Log zeigt Stacktrace. Häufig: Postgres-Connection
    verloren. Backend restart.

## Nach dem Stresstest

1. **Snapshot der Debian-Box** machen (mit Timeshift oder
   Docker-Volume-Backup)
2. **`pg_dump`** für Notfall-Backup:
   ```bash
   docker compose -f SuvaSense/docker-compose.yml exec postgres \
     pg_dump -U suvasense suvasense > /tmp/backup.sql
   ```
3. **Demo-Skript** finalisieren (siehe nächste Hands-on)

## Nächster Schritt

Zurück zum [Tagesplan](index.md) → [Hands-on: Demo-Skript](hands-on-demo-skript.md).