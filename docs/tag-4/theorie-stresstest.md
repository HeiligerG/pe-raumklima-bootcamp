# Theorie: Stresstest

## :material-target: Ziel dieses Input-Blocks (30 Min)

Du verstehst, **warum** wir einen Stresstest machen, **was genau
wir testen** und **welche Metriken** wir beobachten. Nach diesem
Block kannst du den Stresstest-Hands-on zielgerichtet durchführen
und am Abend die Live-Demo mit Zuversicht präsentieren.

## Warum Stresstest?

Im Bootcamp haben wir seit Tag 1 einzelne Sensoren live
geschaltet. Das beweist, dass die **einzelne Kette** funktioniert:
ESP → MQTT → Backend → DB.

Aber für die **echte Demo** müssen wir zeigen, dass die Plattform
**mit mehreren Sensoren gleichzeitig** läuft, **längere Zeit
stabil** bleibt und **auf Probleme vorbereitet** ist.

```mermaid
graph TB
    subgraph "Stresstest"
        E1[ESP #1<br/>SN12345] -->|MQTT| B[Broker]
        E2[ESP #2<br/>SN67890] -->|MQTT| B
        E3[ESP #3<br/>DEMO-001] -->|MQTT| B
        E4[ESP #4<br/>TEST-01] -->|MQTT| B
        E5[ESP #5<br/>TEST-02] -->|MQTT| B
        B -->|subscribe| BE[Backend]
        BE -->|INSERT| DB[(Postgres)]
    end

    DB --> RA[REST API]
    RA --> A1[AE-App 1]
    RA --> A2[AE-App 2]
```

**Was wir NICHT testen** (für Produktion, nicht Bootcamp):

- Last-Tests (1000+ Sensoren)
- Sicherheit (TLS, Auth, Rate-Limiting)
- Hochverfügbarkeit (Cluster, Failover)
- Disaster Recovery (Backups, Wiederherstellung)

## Was testen wir konkret?

### 1. Mehrere Sensoren parallel

- Mindestens **3–5 ESPs** publishen gleichzeitig
- Backend persistiert alle Messages
- pgAdmin zeigt mehrere `sensors`-Zeilen
- REST-API listet alle

**Erwartet:** Alle Sensoren liefern Werte, keine gehen verloren.

### 2. Lange Laufzeit

- Plattform läuft **1 Stunde** am Stück ohne Eingriff
- Keine Speicher-Leaks im Backend (`docker stats` zeigt
  konstanten RAM)
- Keine DB-Connection-Timeouts (`pg_stat_activity`)

**Erwartet:** Backend-RAM bleibt unter 200 MB, Postgres-Connections
stabil bei < 5.

### 3. Verbindungsabbrüche

- Einen ESP kurz **vom Strom trennen** (10 s)
- Beobachten: was passiert mit der DB?
- Wieder einstecken: kommt der ESP zurück?

**Erwartet:** Backend-Log zeigt `ingest error` für die fehlenden
Messages, dann `ingest ok` beim Reconnect. KEINE doppelten Einträge
(dank `ON CONFLICT DO NOTHING`).

### 4. Backend-Restart

- `docker compose restart backend`
- Beobachten: laufen die anderen Services weiter?

**Erwartet:** Mosquitto und Postgres laufen weiter. Backend ist
kurz nicht erreichbar (~5 s), dann wieder normal. Keine
Messages verloren (Mosquitto speichert sie im RAM, bis Backend
wieder subscribed).

### 5. Last auf der REST-API

- Die AE-Apps machen viele parallele Requests
- Beobachten: antwortet die API weiterhin in < 100 ms?

**Erwartet:** Backend ist nicht der Bottleneck. Bei 10 parallelen
Requests bleibt die Antwortzeit unter 100 ms.

### 6. Daten-Integrität

- Nach 1 Stunde Laufzeit: stimmen die Counts in DB?
- Soll: Anzahl Messages in `readings` ≈ Anzahl Publishes
  (kann 1–2 % abweichen, wegen QoS-1-Redelivery)

```sql
-- Wie viele Readings pro Sensor?
SELECT s.serial_number, r.sensor_type, COUNT(*) as count
FROM readings r
JOIN sensors s ON r.sensor_id = s.id
GROUP BY s.serial_number, r.sensor_type
ORDER BY s.serial_number, r.sensor_type;

-- Erwartung: bei 5 Sensoren × 6 Messages/Min × 60 Min = 1800
-- Readings pro Sensor-Typ. Plus etwas Redelivery.
```

## Was musst du beobachten?

### Backend-Metriken (Live-Überwachung)

```bash
# Container-Ressourcen anzeigen
docker stats
# RAM, CPU, Netzwerk pro Container

# Backend-Logs live
docker compose logs -f backend | grep -E "ingest|error|ERROR"
```

| Metrik | Erwartung | Problem-Zeichen |
|---|---|---|
| Backend-RAM | < 200 MB | > 500 MB |
| Backend-CPU | < 5 % im Leerlauf | > 20 % |
| Postgres-RAM | < 500 MB | > 1 GB |
| Postgres-Connections | < 5 | > 20 |
| MQTT-Messages/s | Sensoren × 0.1 | Plötzlich 0 oder Spitzen |

### DB-Metriken

```bash
# In pgAdmin Query Tool:
SELECT
  COUNT(*) AS total_readings,
  COUNT(DISTINCT sensor_id) AS distinct_sensors,
  MIN(recorded_at) AS oldest,
  MAX(recorded_at) AS newest,
  MAX(recorded_at) - MIN(recorded_at) AS timespan
FROM readings;

-- Erwartet: total_readings steigt kontinuierlich, timespan
-- wächst proportional zur Laufzeit
```

## Häufige Probleme

1. **Backend-RAM wächst** – Memory-Leak. Container restarten
   (`docker compose restart backend`). Wenn es wiederkommt:
   Bug im Backend, Trainer informieren.
2. **Postgres "too many connections"** – Backend öffnet zu viele
   Connections. Default-Limit ist 100. Beim Bootcamp unrealistisch,
   aber Symptom kennen.
3. **Mosquitto dropped messages** – Broker kann mit Publish-Rate
   nicht mithalten. Symptom: `mosquitto_sub` zeigt weniger
   Messages als ESPs senden. Lösung: Publish-Intervall
   vergrössern (nicht 10 s, sondern 20 s).
4. **REST-API langsam** – Backend-CPU hoch. Oder Postgres
   braucht einen Index auf einer Spalte, die oft gefiltert wird.
5. **Zeit-Inkonsistenzen** – Verschiedene ESPs haben verschiedene
   `recorded_at`-Werte. Akzeptabel (jeder Sensor hat seine eigene
   Zeit), aber dokumentieren.

## Was nach dem Stresstest passiert

- **Snapshot der VM** (vor der Demo)
- **Daten sichern** (`pg_dump` für den Notfall)
- **Demo-Skript finalisieren** (siehe [Hands-on Demo-Skript](hands-on-demo-skript.md))

## Weiterführend

- [Hands-on: Stresstest](hands-on-stresstest.md) – der nächste
  praktische Schritt
- [Hands-on: Demo-Skript](hands-on-demo-skript.md) – was am
  Abend zeigen
- [Gemeinsame Demo-Show](gemeinsame-demo.md) – die Demo mit
  AE-Teams um 16:30