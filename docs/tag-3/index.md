# Tag 3 – Vom Broker zur geprüften API

## Tagesziel und Voraussetzungen

Du ergänzt **denselben Compose-Stack** um PostgreSQL, Backend und pgAdmin. Du verfolgst eine Nachricht bis zur DB und REST-Antwort und prüfst den Browserzugriff von einem **anderen Laptop**. U3 enthält die vollständig geprüfte API-Adresse, Serials, Quelle, Beispielantwort und Betriebskontakt.

Benötigt: Tag-2-Broker/Nachricht, gültige private Konfiguration, freigegebener Checkout, Docker/Compose und Image-/Buildzugriff, lokale DB-/pgAdmin-Zugänge und erreichbare PE-Betreuung. Falls Tag 2 offen ist, zuerst diese Stufe abschliessen; API nicht behaupten.

## Ablauf – 390 Arbeitsminuten

| Zeit | Min. Arbeit | Auftrag und Ergebnis |
|---|---:|---|
| 08:00–08:15 | 15 | Stand, Aufgabenwechsel, Trainer klärt echten U3-Bedarf vor AE-Live-Anbindung |
| 08:15–09:15 | 60 | [Docker](theorie-docker.md) / [Postgres](theorie-postgres.md): je 30 Min. mit bestehender Compose-/Schemaskizze |
| 09:15–09:45 | 30 | [Stack Schritt 1](hands-on-docker-stack.md): private Werte/Ports prüfen, kein Brokerwechsel |
| 09:45–10:00 | – | Pause |
| 10:00–11:30 | 90 | [Stack-Praxis](hands-on-docker-stack.md): vier Dienste, Schema und erste gespeicherte Nachricht |
| 11:30–12:00 | 30 | [Architektur](theorie-suvasense-architektur.md) an eigener Messkette erklären; lokale API-Gegenprobe |
| 12:00–13:00 | – | Mittag |
| 13:00–14:15 | 75 | [Integration](hands-on-integration.md): DB/REST zuordnen, zweiter Laptop/Browser, U3 prüfen und übergeben |
| 14:15–14:30 | – | Pause |
| 14:30–15:30 | 60 | Reserve/Coaching, Rollenwechsel, offene Integration; U4-Rückfragen falls verfügbar |
| 15:30–16:00 | 30 | [Checkpoint](checkpoint.md), Ergebnisse sichern und Betrieb für Tag 4 planen |

**Nicht auf 13:00 warten:** Braucht AE die Adresse früher, wählen Trainer **rechtzeitig** PE nur bei bereits bestandenem U3, sonst die vorbereitete getrennte Referenz/Datei. Diese PE-Zeiten reservieren keine AE-Unterrichtszeit. PE arbeitet weiter und zeigt U3 später als eigenen Nachweis; kein unangekündigter API-Wechsel zurück.

## Arbeitsschritte / erwartete Ausgaben

1. Konfiguration/Modell vor jedem Compose-Aufruf über `dc` prüfen, nur vorhandenen Stack ergänzen. Erwartet: vier Dienste aktiv, PostgreSQL gesund, Backend ohne Startfehler.
2. Neue vollständige Nachricht einer zugewiesenen Serial senden oder realen Sensor beobachten. Erwartet: Ingest-Nachweis **und** passende DB-Zeile mit Wert/Zeit/Typ.
3. Sensorliste und Messwerte abfragen. Erwartet: `items[].serial_number`, Bundle mit `recorded_at` und `readings.bme680.temp_c/hum_pct`.
4. Vom zweiten Laptop und tatsächlichen Browserkontext prüfen, U3 erstellen und technisch durch Trainer prüfen lassen. Eine funktionierende AE-Lernenden-App ist nicht Voraussetzung des PE-API-Nachweises.

## Selbstcheck / Definition of Done

- [ ] Vier Services desselben Stacks laufen, private env-Werte passen zu Containerhosts.
- [ ] Eine neue Nachricht bis DB und REST verfolgt, Quelle und Zeitbedeutung erklärt.
- [ ] `/health` nur als Teilcheck, nicht als Ingest-/DB-Beweis verwendet.
- [ ] Zweiter Laptop plus Browserfetch nachgewiesen; vollständige API-Basisadresse inkl. `/api/v1`.
- [ ] U3 geprüft/übergeben oder offene Stufe und aktive Referenzentscheidung dokumentiert.
- [ ] Bekannter AE-Formatabgleich separat an AE-Trainer, keine AE-/SuvaSense-Änderung durch PE.

## Hilfe, Nachweis und Weiter

Bei Fehlern schichtweise vorgehen: Container → DB-Verbindung/Schema → MQTT → gespeicherte Werte → HTTP → Browser. [Diagnosetabelle](hands-on-integration.md#hilfe-nach-stufe) nutzen. Keine pauschalen Restarts, Datenlöschungen oder neuen Adapter. Nachweis in `verbindung.md` U3 und eigenen Blockeinträgen, bereinigte DB/API-Auszüge.

**Weiter:** [Tag 4](../tag-4/index.md), Betrieb/Wiederanlauf prüfen und Demo vorbereiten – kein Tag-4-Pflichtevent für AE.
