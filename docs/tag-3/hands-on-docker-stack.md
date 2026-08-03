# Hands-on: Docker-Stack starten

## :material-target: Ziel

Am Ende des Hands-on läuft der **komplette SuvaSense-Stack** als
4 Docker-Container auf der Debian-Box. Du kannst:

- `docker compose ps` ausführen und siehst 4 laufende Services
- pgAdmin im Browser öffnen und das Schema prüfen
- Eine Test-Message via `mosquitto_pub` schicken und in pgAdmin
  sehen, wie sie persistiert wird

## :material-clock-outline: Dauer

90 Minuten (inkl. erster End-to-End-Test)

## :material-book-open-outline: Voraussetzungen

- Debian-Box läuft (von Tag 1 Hands-on)
- Docker und docker compose installiert
- Du bist per SSH auf der Box (oder direkt am Terminal)
- Theorie-Block: [Docker](theorie-docker.md) und
  [Postgres](theorie-postgres.md) gelesen

## Schritt 1: SuvaSense-Repo auschecken (auf der Debian-Box)

```bash
cd ~
git clone https://github.com/HeiligerG/SuvaSense.git
cd SuvaSense
ls -la
```

Du solltest sehen:

```
Backend/
Firmware/
docker-compose.yml
mosquitto.conf
...
```

## Schritt 2: Stack starten

```bash
# Im SuvaSense-Root-Verzeichnis
docker compose up -d --build
```

Was passiert:

- `--build` baut das `backend`-Image lokal (Go-Code → Binary)
- `-d` startet im Hintergrund
- Die anderen 3 Images (mosquitto, postgres, pgadmin) werden
  aus Docker Hub geladen, falls nicht lokal vorhanden

Dauert beim ersten Mal 1–3 Minuten. Bei späteren Starts nur
Sekunden, weil die Images gecacht sind.

## Schritt 3: Status prüfen

```bash
docker compose ps
```

Erwartete Ausgabe (alle 4 Services `running`):

```
NAME                STATUS              PORTS
suvasense-backend    running             0.0.0.0:8080->8080/tcp
suvasense-mosquitto  running             0.0.0.0:1883->1883/tcp, 0.0.0.0:9001->9001/tcp
suvasense-pgadmin     running             0.0.0.0:5050->80/tcp
suvasense-postgres    running             5432/tcp (kein Host-Mapping)
```

Falls ein Service nicht läuft: `docker compose logs <service-name>` zeigt den Fehler.

## Schritt 4: Backend-Health-Check

```bash
curl http://localhost:8080/health
```

Sollte zeigen: `{"status":"ok"}` (oder ähnliches, je nach
Backend-Implementierung).

Falls die Antwort kommt: **Backend läuft**. Falls nicht: erst
Schritt 7 (Logs).

## Schritt 5: pgAdmin im Browser öffnen

Browser auf deiner Debian-Box (oder per SSH-Tunnel vom
Laptop):

```
http://<debian-box-ip>:5050
```

Default-Login (vom Trainer verteilt):

- Email: `admin@local`
- Passwort: (siehe Trainer-Briefing)

Beim ersten Login: rechtsklick auf "Servers" → "Register" →
"Server...":

- **Tab General:** Name = `SuvaSense Postgres`
- **Tab Connection:**
  - Host: `postgres` (das ist der Docker-Service-Name, nicht `localhost`!)
  - Port: `5432`
  - Maintenance database: `suvasense`
  - Username: `suvasense`
  - Password: (vom Trainer)

Speichern. Du siehst jetzt die DB mit den Tabellen `sensors` und
`readings`.

!!! tip "Warum `postgres` als Hostname?"
    Im Docker-Netz sind die Service-Namen automatisch DNS-Namen
    auflösbar. Aus Sicht von pgAdmin (das im selben Docker-Netz
    läuft) ist `postgres` der Hostname des Postgres-Containers.
    **Nicht `localhost`** – das wäre der pgAdmin-Container selbst.

## Schritt 6: Erste Test-Message schicken

Auf der Debian-Box (in einem Terminal):

```bash
# Test-Message via mosquitto_pub
mosquitto_pub -t suva/SN12345/data \
  -m '{"bme680":{"temp":23.4,"hum":51,"press":1013.2,"gas":145.6}}'
```

Jetzt in pgAdmin (oder direkt im Backend-Log schauen):

```bash
docker compose logs backend | tail -20
```

Du solltest sehen:

```
ingest ok serial=SN12345 topic=suva/SN12345/data
```

In pgAdmin: `sensors` und `readings` Tabellen öffnen → Refresh
Button → eine Zeile sollte da sein.

## Schritt 7: Logs lesen (Debugging-Werkzeug)

Wenn etwas nicht funktioniert, sind die Logs dein Freund:

```bash
# Alle Services gleichzeitig (interleaved)
docker compose logs -f

# Nur ein Service
docker compose logs -f backend
docker compose logs -f postgres
docker compose logs -f mosquitto
docker compose logs -f pgadmin

# Letzte 100 Zeilen (kein follow)
docker compose logs --tail=100 backend
```

Mit `Ctrl+C` brichst du `logs -f` ab.

## Schritt 8: Schema in pgAdmin prüfen

In pgAdmin:

- Links: `Servers` → `SuvaSense Postgres` → `Databases` →
  `suvasense` → `Schemas` → `public` → `Tables`
- Du solltest sehen: `sensors`, `readings`
- Rechtsklick auf `sensors` → "View/Edit Data" → "All Rows"
  → eine Zeile mit `serial_number = 'SN12345'` sollte da sein
- Ebenso für `readings`: eine Zeile mit `sensor_type = 'bme680'`

!!! success "Wenn du das siehst, läuft der Stack"
    Herzlichen Glückwunsch. Der Backend-Service nimmt MQTT-
    Messages entgegen und persistiert sie in Postgres.

## Schritt 9: SQL-Query direkt in pgAdmin

Klicke auf "Query Tool" oben. Probier:

```sql
-- Welche Sensoren sind bekannt?
SELECT serial_number, status, first_seen_at
FROM sensors
ORDER BY first_seen_at DESC;

-- Letzte 10 Messungen
SELECT s.serial_number, r.sensor_type, r.temp_c, r.hum_pct, r.recorded_at
FROM readings r
JOIN sensors s ON r.sensor_id = s.id
ORDER BY r.recorded_at DESC
LIMIT 10;
```

Falls die SQL-Befehle Ergebnisse zeigen: **du verstehst Postgres
und kannst debuggen**.

## Verifikation

Am Ende dieser Hands-on hast du:

- [ ] SuvaSense-Repo auf der Debian-Box geklont
- [ ] `docker compose ps` zeigt 4 laufende Services
- [ ] `curl http://localhost:8080/health` antwortet 200
- [ ] pgAdmin ist im Browser erreichbar
- [ ] Du hast eine Test-Message mit `mosquitto_pub` geschickt
- [ ] In pgAdmin ist die Zeile in `sensors` und `readings` sichtbar
- [ ] Du kannst die wichtigsten SQL-Queries schreiben

## Häufige Probleme

??? failure "Port 8080 already in use"
    Auf der Debian-Box läuft schon was auf 8080. Lösung: in
    `docker-compose.yml` den Port-Mapping auf z. B. `18080:8080`
    ändern, dann `docker compose up -d` neu starten.

??? failure "pgAdmin zeigt 'Connection refused' bei postgres:5432"
    Postgres-Container läuft noch nicht. `docker compose ps` – ist
    postgres `running` oder `health: starting`? Healthcheck in
    `docker-compose.yml` braucht ~10 s nach erstem Start.

??? failure "Test-Message kommt im Backend-Log, aber nicht in pgAdmin"
    Cache-Problem in pgAdmin → rechtsklick auf Tabelle → "View/Edit
    Data" → "All Rows" → nochmal refresh. ODER: Backend-Log zeigt
    einen Fehler beim INSERT (z. B. "duplicate key")?

??? failure "Permission denied beim Klonen des Repos"
    SSH-Keys nicht eingerichtet. Lösung: Git-URL mit Token nutzen
    oder `https://github.com/HeiligerG/SuvaSense.git` mit
    öffentlichem Read-Zugriff (falls aktiviert).

## Was du NICHT machst (heute)

- ❌ Mit echten ESP32 testen – kommt nächste Hands-on
- ❌ API-Endpoints im Detail erkunden – Tag 4

## Nächster Schritt

Zurück zum [Tagesplan](index.md) → [Hands-on: Integration](hands-on-integration.md).