# Hands-on: Denselben Stack ergänzen

## Ziel und Voraussetzungen

Du ergänzt den Tag-2-Broker um Backend, DB und pgAdmin. Geplant: 30 Minuten Vorprüfung, 90 Minuten Start/erste Speicherung und anschliessende Gegenprobe im Tagesplan. SSH-Zugang, freigegebener Commit, Docker/Compose, Paket-/Imagezugriff und **gültige private `Backend/.env`** sind Voraussetzung.

Alle `dc`-Befehle laufen auf der **VM im SuvaSense-Root**, mit [frisch definierter Funktion](../start/setup.md#sicherer-compose-einstieg-fur-alle-folgenden-tage). Sie validiert vor jedem Aufruf das Modell. Keine env-Inhalte oder aufgelöste Compose-Konfiguration in Terminalaufnahmen zeigen.

## 1. Bestand und private Werte gegenprüfen

1. Nicht erneut klonen: vorhandenen Pfad und freigegebenen Commit prüfen, kein unbesprochenes Update.
2. `Backend/.env` im privaten Editor mit Trainer prüfen: `DATABASE_URL` zu **`postgres:5432`** mit passenden lokalen Zugangswerten, `MQTT_BROKER_URL=tcp://mosquitto:1883`, `DB_SCHEMA_PATH=/app/schema.sql`. Dockerfile verwendet `/app` und kopiert das Schema dorthin. HTTP-Bind/Port müssen zum Mapping passen. Details: [Konfiguration](../start/setup.md#private-laufzeitkonfiguration-vor-dem-ersten-compose-aufruf).
3. `git ls-files -- Backend/.env` darf im sicheren Arbeitsstand keinen Pfad zeigen; `git check-ignore -v Backend/.env` muss eine wirksame passende Ausschlussregel bestätigen, etwa die vorhandene `.env`-Regel aus `Backend/.gitignore`. Ein zusätzlicher lokaler Ausschluss ist dann nicht nötig. Schon versioniert? Nicht übergehen, Trainer stellt sicheren Stand bereit.
4. Ports prüfen, bevor weitere Dienste starten:

    ```bash
    sudo ss -ltnp '( sport = :1883 or sport = :9001 or sport = :8080 or sport = :5432 or sport = :5050 )'
    sudo docker ps --format 'table {{.Names}}\t{{.Ports}}\t{{.Status}}'
    dc ps
    ```

    1883/9001 dürfen vom **eigenen bisherigen Broker** belegt sein. Andere Belegungen mit Eigentümer klären; nicht fremde Dienste stoppen oder Portwechsel beiläufig vornehmen. Bestehende Compose-Datei veröffentlicht auch DB 5432, deshalb Netzfreigaben mit Trainer begrenzen.

## 2. Vollständigen Stack starten

**VM, Root des vorhandenen Checkouts, `dc` definiert:**

```bash
dc config --quiet
dc up -d --build
dc ps
dc logs --tail=80 postgres backend
```

`--build` baut das Backend aus `Backend/Dockerfile`, die übrigen Images kommen aus der Registry. `-d` bedeutet Hintergrundbetrieb. Image-/Go-Moduldownloads und Hardware beeinflussen die Dauer, kein fixes Sekundenversprechen. Der Broker bleibt derselbe Service mit seinen Volumes.

Erwartung: `mosquitto`, `postgres`, `backend`, `pgadmin` sind aktiv, PostgreSQL-Healthcheck ist erfolgreich. Das Backend initialisiert das Schema aus dem konfigurierten Pfad. «running» allein genügt nicht: Logs auf Start-/DB-/MQTT-Fehler prüfen. `depends_on` mit DB-Healthcheck hilft beim Start, garantiert nicht spätere Verfügbarkeit.

```bash
curl -fsS http://127.0.0.1:8080/health
```

Auf der **VM** erwartet: `{"status":"ok"}`. Dieser Handler prüft nicht selbst MQTT-Ingest oder DB-Inhalt. Deshalb folgen Schema und neue Nachricht.

## 3. pgAdmin verbinden und Schema lesen

**Laptopbrowser:** `http://VM_ADRESSE:5050` mit echter VM-Adresse öffnen; Anmeldedaten vom geschützten lokalen Weg. Kein Default-Login aus Unterlagen raten.

In pgAdmin: Servers → Register → Server. Name frei, Connection:

- Host **`postgres`**, Port **5432** (pgAdmin ist selbst Container im gleichen Compose-Netz).
- Datenbank/Benutzer/Passwort gemäss privater lokaler Verteilung, nicht aus dieser Doku.
- Danach bestätigte DB → Schemas → public → Tables öffnen: `sensors`, `readings`.

Alternativ **VM-Aufruf, psql läuft im Postgrescontainer**. Die Shell im Container liest die bereits gesetzten DB-Namen aus der Umgebung, ohne sie auszugeben:

```bash
dc exec postgres sh -c 'psql -U "$POSTGRES_USER" -d "$POSTGRES_DB"'
```

In **psql** (keine Bash-Befehle):

```text
\dt
\d sensors
\d readings
\q
```

Erwartet: beide Tabellen; Messspalten u. a. `temp_c`, `hum_pct`, `sensor_type`, `recorded_at`. **Keine `sensors.status`-Spalte**. API-Status wird separat berechnet. Bei Passwortabfrage den vorgesehenen geschützten Weg nutzen, kein Passwort in Kommandozeile/Protokoll.

## 4. Erste neue Nachricht und DB-Zeile

Trainer reserviert eine freie Testserial; Beispiele mit `PE-A-TEST-001` nur nach Bestätigung verwenden. **VM, Terminal A**:

```bash
mosquitto_sub -h 127.0.0.1 -p 1883 -t 'suva/PE-A-TEST-001/data' -v
```

**VM, Terminal B:**

```bash
date -u +%FT%TZ
mosquitto_pub -h 127.0.0.1 -p 1883 -t 'suva/PE-A-TEST-001/data' \
  -m '{"bme680":{"temp":23.4,"hum":50,"press":1013.2,"gas":145.6}}'
dc logs --tail=50 backend
```

Erwartet: Toolsubscriber sieht die Nachricht. Aktueller Ingest-Code loggt bei erfolgreichem Schreibpfad `ingest ok serial=... topic=...`; bei abweichendem Stand tatsächliche Ausgabe lesen. **Zusätzlich DB prüfen**, nicht nur auf Logtext vertrauen.

Im **pgAdmin Query Tool** der richtigen DB, Testserial vorher passend ersetzen:

```sql
SELECT serial_number, first_seen_at, last_seen_at, last_topic
FROM sensors
WHERE serial_number = 'PE-A-TEST-001';

SELECT r.id, s.serial_number, r.sensor_type,
       r.temp_c, r.hum_pct, r.recorded_at, r.source_topic
FROM readings r
JOIN sensors s ON s.id = r.sensor_id
WHERE s.serial_number = 'PE-A-TEST-001'
ORDER BY r.recorded_at DESC
LIMIT 10;
```

Erwartet: zugehöriger Sensor und neue `bme680`-Zeile mit 23,4 °C / 50 %, passendem Topic und aktueller DB-Zeit. Notiere ID/Zeit/Werte als Vergleich für Tag 4. Das ist Simulation, kein realer Hardwarebeweis. Bei echtem Sensor gleiche Abfrage mit dessen Serial und tatsächlichen Werten wiederholen.

## 5. Logs gezielt lesen und Selbstcheck

**VM im Root mit `dc`:**

```bash
dc logs --tail=100 backend
dc logs --tail=100 postgres
dc logs --tail=100 mosquitto
dc logs --tail=50 pgadmin
```

Bei Bedarf `dc logs -f backend` live verfolgen, Ctrl+C beendet nur die Logansicht. Logs vor Weitergabe auf Konfigurations-/Verbindungsdaten prüfen und bereinigen.

| Fehler | Nächster Check, kein pauschaler Reset |
|---|---|
| `.env` fehlt | Verzeichnis und private Vorlage, bereits vor Compose nötig |
| DB-Verbindung scheitert | Containerhost `postgres`, Port 5432, DB/Zugänge, DB-Health; bestehende Volumes beachten |
| Passwort nach Änderung scheinbar alt | PostgreSQL-Initialwerte erzeugen nicht automatisch neue Benutzer in vorhandener DB; Trainer klärt gezielte Änderung, **kein Volume löschen** |
| Schema nicht gefunden | `DB_SCHEMA_PATH` gegen `/app/schema.sql` im Dockerfile prüfen |
| Backend erreicht MQTT nicht | `tcp://mosquitto:1883`, Brokerzustand und Topic prüfen |
| pgAdmin-Verbindung scheitert | Aus dessen Container `postgres`, nicht Laptop-/Container-`localhost` |
| Build scheitert | Ersten Fehler, Architektur, Modul-/Registryzugriff mit Trainer prüfen; kein neues Deployment erfinden |

DoD: Jede Person zeigt eine eigene Stack-/Schema-/Datenprüfung und erklärt die Ausgabe. Vier laufende Dienste plus **neue DB-Zeile** sind nachgewiesen; REST/Browser noch separat. Ergebnis in `arbeitsnachweis.md` und `verbindung.md` ergänzen.

**Weiter:** [Integration und U3](hands-on-integration.md).
