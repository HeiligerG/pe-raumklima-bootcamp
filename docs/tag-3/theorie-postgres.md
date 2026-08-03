# Theorie: PostgreSQL

## :material-target: Ziel dieses Input-Blocks (30 Min)

Du verstehst, **wie eine relationale Datenbank funktioniert**,
**warum wir Postgres gewählt haben**, und **wie das SuvaSense-
Schema aussieht**. Nach diesem Block kannst du im Hands-on in
pgAdmin navigieren und einfache SQL-Queries schreiben.

## Was ist eine relationale Datenbank?

Eine **relationale Datenbank** speichert Daten in **Tabellen**
(Relationen), die miteinander in Beziehung stehen. Jede Zeile
ist ein **Datensatz**, jede Spalte ist ein **Feld** mit fester
Typ-Vorgabe.

```mermaid
erDiagram
    SENSORS ||--o{ READINGS : "hat"
    SENSORS {
        uuid id PK
        text serial_number UK
        timestamptz first_seen_at
        timestamptz last_seen_at
        text status
    }
    READINGS {
        bigint id PK
        uuid sensor_id FK
        text sensor_type
        timestamptz recorded_at
        double_precision temp_c
        integer hum_pct
        jsonb raw
    }
```

Eine Tabelle hat:

- **Spalten** mit fester **Reihenfolge** und Typ-Vorgabe
- **Zeilen** (Datensätze), die alle Spalten befüllen
- Einen **Primärschlüssel** (PK) – eine Spalte (oder Kombination)
  mit eindeutigen Werten, die jeden Datensatz identifiziert
- Optional **Fremdschlüssel** (FK) – Verweis auf eine andere
  Tabelle

## Wichtige SQL-Befehle

```sql
-- Alle Sensoren anzeigen
SELECT * FROM sensors;

-- Nur bestimmte Spalten
SELECT serial_number, status, last_seen_at FROM sensors;

-- Mit Filter
SELECT * FROM sensors WHERE status = 'online';

-- Neue Zeile einfügen
INSERT INTO sensors (serial_number, first_seen_at, last_seen_at, status)
VALUES ('SN12345', NOW(), NOW(), 'online')
RETURNING *;

-- Aktualisieren
UPDATE sensors SET last_seen_at = NOW() WHERE serial_number = 'SN12345';

-- Löschen
DELETE FROM sensors WHERE serial_number = 'OLD-001';
```

Im Bootcamp nutzen wir fast nur `SELECT` und schauen in
pgAdmin nach. `INSERT` macht das Backend automatisch, wenn
eine MQTT-Message reinkommt.

## Datentypen in Postgres

| Typ | Wofür | Beispiel |
|---|---|---|
| `text` | Beliebige Strings | `'SN12345'` |
| `bigint` | Grosse Ganzzahlen | `1234567890` |
| `double precision` | Fliesskomma (64-bit) | `23.4567` |
| `integer` | Ganzzahl (32-bit) | `51` |
| `boolean` | Wahr/Falsch | `true` |
| `timestamptz` | Zeitstempel mit Zeitzone | `'2026-08-06T10:30:00Z'` |
| `jsonb` | Strukturierte JSON-Daten | `'{"temp":23.4,"hum":51}'` |
| `uuid` | 16-Byte Universally Unique ID | `'a1b2c3d4-...'` |

## Warum `jsonb` für Sensordaten?

Sensor-Daten sind **heterogen**: BME680 hat andere Felder als
VEML7700. Wir haben zwei Möglichkeiten:

| Ansatz | Vorteil | Nachteil |
|---|---|---|
| Eine Tabelle pro Sensortyp | Stark typisiert, klare Struktur | 3–4 Tabellen, viele Joins |
| Eine Tabelle mit JSONB | Eine Tabelle, flexibel | Typen muss man in der App prüfen |

Wir nutzen **JSONB** (binäres JSON) für die Roh-Daten
(`raw`-Spalte). Das gibt uns:

- **Flexibilität** – neue Sensortypen ohne Schema-Änderung
- **Effizienz** – JSONB ist indexierbar, schneller als TEXT
- **Validierung** – Postgres prüft, dass es gültiges JSON ist

Die **typisierten** Spalten (`temp_c`, `hum_pct`, ...) sind
separat, damit man gezielt danach filtern/aggregieren kann:

```sql
-- Alle Sensoren mit Temperatur > 25 °C
SELECT s.serial_number, r.temp_c, r.recorded_at
FROM readings r
JOIN sensors s ON r.sensor_id = s.id
WHERE r.sensor_type = 'bme680'
  AND r.temp_c > 25
ORDER BY r.recorded_at DESC
LIMIT 10;
```

## Unser Schema (vereinfacht)

```sql
-- Tabelle: alle bekannten Sensoren
CREATE TABLE sensors (
    id            UUID PRIMARY KEY,
    serial_number TEXT UNIQUE NOT NULL,
    first_seen_at TIMESTAMPTZ NOT NULL,
    last_seen_at  TIMESTAMPTZ NOT NULL,
    last_topic    TEXT,
    publish_interval_ms INTEGER,
    metadata      JSONB,
    status        TEXT,                 -- 'online' | 'offline'
    created_at    TIMESTAMPTZ,
    updated_at    TIMESTAMPTZ,
    readings_by_type JSONB              -- { "bme680": 412, ... }
);

-- Tabelle: jede einzelne Messung
CREATE TABLE readings (
    id              BIGSERIAL PRIMARY KEY,
    sensor_id       UUID NOT NULL REFERENCES sensors(id),
    sensor_type     TEXT NOT NULL,       -- 'bme680' | 'veml7700' | ...
    recorded_at     TIMESTAMPTZ NOT NULL,
    device_uptime_s BIGINT,
    source_topic    TEXT,
    raw             JSONB NOT NULL,
    -- typisierte Spalten pro Sensortyp:
    temp_c          DOUBLE PRECISION,    -- bme680
    hum_pct         INTEGER,             -- bme680
    press_hpa       DOUBLE PRECISION,    -- bme680
    gas_kohm        DOUBLE PRECISION,    -- bme680
    lux             DOUBLE PRECISION,    -- veml7700
    white_raw       DOUBLE PRECISION,    -- veml7700
    cpu_temp_c      DOUBLE PRECISION,    -- system
    free_heap_bytes BIGINT,              -- system
    rssi_dbm        INTEGER,             -- system
    -- ... (weitere pro Sensortyp)
    created_at      TIMESTAMPTZ NOT NULL
);

-- Indizes für häufige Queries
CREATE INDEX idx_readings_sensor_id ON readings(sensor_id);
CREATE INDEX idx_readings_recorded_at ON readings(recorded_at DESC);
CREATE INDEX idx_sensors_serial ON sensors(serial_number);
CREATE UNIQUE INDEX idx_readings_unique
  ON readings(sensor_id, sensor_type, recorded_at, device_uptime_s);
```

Die `UNIQUE`-Constraint auf `(sensor_id, sensor_type, recorded_at, device_uptime_s)`
verhindert doppelte Einträge bei QoS-1-Redelivery.

## Was musst du verstehen?

1. **Tabellen haben Spalten mit festen Typen** – `text`, `integer`,
   `double precision`, `timestamptz`, `jsonb`, `uuid`.
2. **Primärschlüssel (PK)** identifiziert eine Zeile eindeutig.
3. **Fremdschlüssel (FK)** verbindet Tabellen. `readings.sensor_id
   → sensors.id`.
4. **JSONB** ist binäres JSON, schneller und indexierbar als TEXT.
5. **`ON CONFLICT DO NOTHING`** verhindert Duplikate (QoS-1).
6. **Indizes** beschleunigen Queries, kosten aber Schreib-Performance.

## pgAdmin – dein Hauptwerkzeug

[pgAdmin 4](https://www.pgadmin.org/) ist die **Web-UI für
Postgres**. Im Bootcamp läuft es als Docker-Container auf
`http://localhost:5050`.

Du kannst damit:

- **Daten** in Tabellen anzeigen (sortiert, gefiltert)
- **SQL-Queries** ausführen
- **Schemas** durchblättern
- **ER-Diagramme** anzeigen
- **Backups** erstellen (`pg_dump`)

**Default-Login im Bootcamp:**

- Email: `admin@local`
- Passwort: (vom Trainer verteilt)

## Häufige Fehler

1. **"relation does not exist"** – du bist mit der falschen DB
   verbunden. In pgAdmin: links die DB auswählen.
2. **"permission denied"** – du hast nicht die richtigen Rechte.
   Default-User `suvasense` hat in der Bootcamp-DB alle Rechte.
3. **"value too long for type character varying(255)"** – String
   zu lang. Lösung: größere Spalte oder TEXT statt VARCHAR.
4. **`SELECT *` ist langsam** – nur die Spalten anzeigen, die du
   brauchst. Bei großen Tabellen kostet `SELECT *` viel
   Speicher.
5. **`NOW()` vs. `CURRENT_TIMESTAMP`** – in Postgres beides
   equivalent, aber `NOW()` gibt immer den **Transaktionsstart**
   zurück. Für exakte Zeit pro Zeile: `clock_timestamp()`.

## Werkzeuge

```bash
# Im Container (Terminal oder docker exec)
docker compose -f SuvaSense/docker-compose.yml exec postgres \
  psql -U suvasense -d suvasense

# In psql:
\dt                     -- alle Tabellen anzeigen
\d readings            -- Schema der Tabelle anzeigen
SELECT COUNT(*) FROM readings;
\q                     -- psql beenden
```

In pgAdmin: links die DB auswählen → "Query Tool" → SQL
schreiben → F5 zum Ausführen.

## Was als nächstes

Im Hands-on danach:

- [Hands-on: Docker-Stack starten](hands-on-docker-stack.md) –
  Postgres-Container starten, pgAdmin öffnen, Schema prüfen
- [Hands-on: Integration](hands-on-integration.md) – End-to-End
  Sensor → DB prüfen

## Weiterführend

- [PostgreSQL-Dokumentation](https://www.postgresql.org/docs/) – offiziell
- [pgAdmin 4 Docs](https://www.pgadmin.org/docs/pgadmin4/) – Web-UI
- [Architektur](../projekt/architektur.md) – wo Postgres in der
  4-Schichten-Architektur sitzt
- [Hands-on: Docker-Stack starten](hands-on-docker-stack.md) –
  der nächste praktische Schritt