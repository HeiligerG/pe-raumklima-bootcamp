# Theorie: PostgreSQL

## Ziel des Inputs – 30 Minuten

Du liest Tabellen/Spalten, verknüpfst Sensor und Messungen und führst sichere `SELECT`-Abfragen aus. Das vorhandene Schema ist `Backend/schema.sql`; du baust es nicht nach einer erfundenen Skizze neu auf.

## Relationen, Schlüssel und Typen

Eine relationale Datenbank speichert Datensätze als Zeilen in Tabellen. Spalten haben feste Datentypen; optionale Werte können `NULL` sein. Ein **Primärschlüssel** identifiziert eine Zeile, ein **Fremdschlüssel** verweist auf eine andere Tabelle.

```mermaid
erDiagram
    SENSORS ||--o{ READINGS : hat
    SENSORS {
        uuid id PK
        text serial_number UK
        timestamptz first_seen_at
        timestamptz last_seen_at
        text last_topic
    }
    READINGS {
        bigint id PK
        uuid sensor_id FK
        text sensor_type
        timestamptz recorded_at
        double_precision temp_c
        double_precision hum_pct
        jsonb raw
    }
```

Die Skizze zeigt nur tatsächlich vorhandene Kernspalten. `sensors` enthält zusätzlich z. B. Metadaten und Änderungszeiten. **Kein `status`-Feld in dieser DB-Tabelle**: online/offline wird von der API aus letzter Sichtung und Zeitfenster berechnet. `readings_by_type` ist ebenfalls keine gespeicherte Sensorspalte, sondern kann für API-Ausgaben berechnet werden.

| Typ | Beispiel/Zweck |
|---|---|
| `text` | Serial, Topic, Sensortyp |
| `uuid` | Sensor-ID, automatisch erzeugt |
| `bigint` / `bigserial` | Grosse Ganzzahl / fortlaufende Messzeilen-ID |
| `double precision` | Temperatur **und Feuchte** als Fliesskommawerte |
| `integer` | Z. B. RSSI |
| `timestamptz` | Zeitpunkt mit Zeitzonenbezug |
| `jsonb` | Strukturierte JSON-Rohdaten |

## Eine Nachricht, mehrere Zeilen

Das Backend aktualisiert `sensors` per Upsert auf `serial_number`. Danach schreibt es pro vorhandenem `bme680`, `veml7700`, `mpu6050`, `system` eine eigene Messzeile in einer Transaktion. Eine Nachricht mit nur BME680 ergibt eine Zeile; mit vier Typen vier Zeilen. Alle verwenden Transaktionszeit `now()`. Die API gruppiert nach `recorded_at` zu PushBundles.

Diese Zeit entsteht im **Backend-/DB-Pfad**, nicht als gesicherte Geräte-Messzeit. Uptime ist nur beim Systemobjekt eine eigene Spalte. Der aktuelle Schreibpfad enthält **kein** behauptetes `ON CONFLICT DO NOTHING` für Messzeilen und das Schema keinen entsprechenden QoS-Deduplizierungsindex. Eine erneute Zustellung kann zusätzliche Zeilen erzeugen. «MQTT-Anzahl = DB-Zeilen» gilt nicht allgemein.

## JSONB plus typisierte Spalten

Sensortypen haben verschiedene Felder. `raw` bewahrt deren JSON-Objekt, typisierte Spalten wie `temp_c`/`hum_pct` erlauben gezielte Vergleiche. JSONB unterstützt passende Indizes/Abfragen, ist aber nicht in jedem Fall automatisch schneller als Text und validiert keine physikalische Plausibilität. Neue Typen brauchen weiterhin passenden Code/Schema, nicht nur beliebiges JSON.

**SQL** ist die Sprache zum Abfragen. Diese lesenden Beispiele laufen im **pgAdmin Query Tool** der bestätigten DB (Testserial passend ersetzen):

```sql
SELECT serial_number, last_seen_at, last_topic
FROM sensors
ORDER BY last_seen_at DESC;

SELECT s.serial_number, r.sensor_type, r.temp_c, r.hum_pct, r.recorded_at
FROM readings r
JOIN sensors s ON s.id = r.sensor_id
WHERE s.serial_number = 'PE-A-TEST-001'
  AND r.sensor_type = 'bme680'
ORDER BY r.recorded_at DESC
LIMIT 10;

SELECT s.serial_number, r.temp_c, r.recorded_at
FROM readings r
JOIN sensors s ON s.id = r.sensor_id
WHERE r.sensor_type = 'bme680' AND r.temp_c > 25
ORDER BY r.recorded_at DESC
LIMIT 10;
```

`SELECT` wählt Spalten, `FROM` Tabelle, `JOIN` verbindet die IDs, `WHERE` filtert, `ORDER BY ... DESC` sortiert neueste zuerst, `LIMIT` begrenzt Ausgabe. Eine leere Antwort ist möglich und kein Anlass, Daten künstlich direkt in Tabellen einzufügen. Neue Werte kommen im Lernpfad über MQTT, damit Ingest mitgeprüft wird.

`INSERT`, `UPDATE` und `DELETE` verändern Daten; das übernimmt hier der Backendcode. Keine Löschübung auf echter/mitbenutzter DB. Ein Index kann Leseabfragen beschleunigen, benötigt aber Speicher und Schreibarbeit. Vor Optimierung konkrete Abfrage und Last messen.

## pgAdmin und psql

pgAdmin ist eine Browseroberfläche und selbst Container. Auf dem **Laptop** unter `http://VM_ADRESSE:5050` öffnen, Anmeldung lokal geschützt erhalten. Dort DB-Verbindung zu **`postgres:5432`**, nicht `localhost`. [Stack-Hands-on](hands-on-docker-stack.md#3-pgadmin-verbinden-und-schema-lesen) zeigt Registrierung und Alternative `psql` im DB-Container. In psql zeigt `\dt` Tabellen, `\d readings` Spalten, `\q` beendet. Das sind psql-Metabefehle, keine Bash-Befehle.

## Selbstcheck und Diagnose

- Erkläre an einer Zeile Fremdschlüssel, Typ und Zeit. Warum erzeugen drei Sensoren mit vier Typen nicht dieselbe Anzahl Nachrichten und Zeilen?
- «relation does not exist»: richtige DB und Schema prüfen, Backendinitialisierung/Schema-Pfad kontrollieren.
- «column status does not exist»: API-Feld nicht als DB-Spalte verwenden, `Backend/schema.sql` lesen.
- «permission denied»/Loginfehler: vorgesehenen Benutzer und Rechte mit Trainer prüfen; keine pauschalen Grants oder Volume-Löschung.
- Viele Daten: gezielte Spalten/Serial/Zeitraum und `LIMIT`, nicht unbeschränkt `SELECT *` exportieren.

Ein Dump ist erst nach lesbarer Sicherung und **getrennt geprüftem Restore** ein belastbarer Wiederherstellungsnachweis. [Tag 4](../tag-4/hands-on-stresstest.md#6-backup-und-getrennter-restore) führt das vor; Timeshift ersetzt diesen Test nicht.

Vertiefung: [PostgreSQL-Dokumentation](https://www.postgresql.org/docs/), [pgAdmin-Dokumentation](https://www.pgadmin.org/docs/pgadmin4/). **Weiter:** [Stack-Praxis](hands-on-docker-stack.md).
