# Schnittstellen klären (Joint-Session mit AE-Teams)

## :material-target: Ziel der Session

Die PE- und AE-Teams klären **gemeinsam** den **Datenvertrag**
zwischen Sensor-Plattform und Web-App. Konkret:

- **Topic-Format** – wie heisst das MQTT-Topic, das der ESP
  publiziert? (Ist allen klar, gleich geschrieben?)
- **Payload-Felder** – welche Felder sind in der JSON-Message?
  Welche sind Pflicht, welche optional?
- **Authentifizierung** – braucht es einen API-Key? Wo wird er
  gesetzt?
- **REST-API** – welche Endpoints konsumieren die AE-Apps?
  Welche URL bekommen sie?

## :material-clock-outline: Dauer

90 Minuten, gemeinsam mit den AE-Teams

## :material-account-multiple: Teilnehmer

- 1–2 PE-Vertreter (du)
- 1–2 AE-Vertreter pro Team
- Trainer als Moderator

## Ablauf

### Phase 1: PE präsentiert den Stand (15 Min)

- [Architektur-Überblick](../projekt/architektur.md) zeigen
- [MQTT-Vertrag](../projekt/mqtt-vertrag.md) Schritt für
  Schritt durchgehen
- Live-Demo: `mosquitto_sub` zeigt eine echte Sensor-Message
  (`mosquitto_sub -t 'suva/+/data' -v`)
- Live-Demo: `curl http://<backend-host>:8080/health` zeigt
  das Backend-Health-Endpoint
- Fragen der AE beantworten

### Phase 2: AE zeigt, was sie brauchen (15 Min)

- AE präsentiert ihre Anforderungen:
  - "Wir brauchen Temperatur, Feuchte, evtl. Licht"
  - "Wir wollen eine Liste der letzten 10 Messungen anzeigen"
  - "Wir wollen die aktuellen Werte für den Dashboard"
  - "Wir brauchen die Möglichkeit, mehrere Sensoren auszuwählen"
- PE prüft: ist alles mit dem bestehenden Schema abgedeckt?

### Phase 3: Auseinandersetzung um offene Fragen (30 Min)

Typische Diskussionspunkte:

| Frage | Wer entscheidet | Begründung |
|---|---|---|
| Welche Sensor-Typen sind Pflicht? | PE | Sensor-Hardware bestimmt |
| Wie heißen die Felder im JSON? | PE (vor) + AE (bestätigen) | MQTT-Vertrag ist Vorlage |
| Wie aktuell müssen die Daten sein? | AE | UX-Anforderung |
| Was passiert bei Sensorausfall? | PE | Implementierungs-Detail |
| Authentifizierung nötig? | Trainer + beide | Bootcamp-Sicherheit |
| Push vom Server zur App? | AE (nein) | Web-App pollt oder refresht |
| Push vom ESP zum Server? | PE (ja) | Sensor publishes, Backend subscribed |

### Phase 4: Endgültige Werte festhalten (20 Min)

Gemeinsam dokumentiert auf dem Whiteboard oder in einer
Markdown-Datei:

```markdown
## Datenvertrag PE ↔ AE (Tag 2, final)

- **MQTT-Topic:** `suva/<serial_number>/data`
- **QoS:** 1
- **Pflichtfelder im Payload:** `bme680` (mit temp, hum, press, gas)
- **Optional:** `veml7700`, `mpu6050`, `system`
- **REST-Base-URL:** `http://<host>:8080/api/v1`
- **REST-Endpoints (Pflicht):**
  - `GET /sensors` – Liste aller Sensoren
  - `GET /sensors/{serial}/readings?page=1&page_size=10` – Push-Bundles
- **REST-Endpoints (optional):** `/latest`, `/readings/{sensorType}`, ...
- **Authentifizierung:** keine (Bootcamp-LAN ist isoliert)
- **Wertgrenzen/Status:** T+FE: gut/mittel/kritisch (3 Stufen,
  Schwellwerte werden im Projekt evaluiert)
- **Sensor-Serial-Beispiel:** `SN12345`
```

Foto vom Whiteboard machen oder Markdown in
`Test-Frontend/schnittstellen-tag2.md` (Trainer-Ordner) ablegen.

### Phase 5: Live-Test (10 Min)

- AE öffnet ihre Web-App
- PE publishes manuell mit `mosquitto_pub` eine Test-Message
- AE refresht die App, sollte die Daten sehen

Wenn das funktioniert, ist der Vertrag **empirisch validiert**.

## Was du als PE-Team mitbringen solltest

1. **Live-Broker läuft** – vorher aufsetzen (siehe
   [Hands-on Broker](hands-on-broker.md))
2. **Eine Beispiel-Message** – `mosquitto_sub -t 'suva/+/data' -v`
   auf dem Beamer zeigen
3. **Topic-Schema erklärt** – wer welche Topic-Ebene setzt
4. **REST-Endpoints erklärt** – falls das Backend schon läuft
5. **Seriennummern-Liste** – damit die AE-Teams ihre Dropdowns
   konfigurieren können

## Was du als PE-Team **NICHT** entscheidest

- Welche Sensor-Typen die App anzeigt – das ist UX-Design, AE
- Wie die Status-Schwellwerte lauten – wird im Projekt evaluiert
- Ob es mehrere Sensoren parallel gibt – kommt Tag 4 (Stresstest)

## Nach der Session

- Trainer-Ordner `Test-Frontend/tag-2/endsession.md` mit den
  finalen Werten
- Vertrag ist damit **fixiert** – Änderungen am Datenmodell
  ab jetzt sind teuer (alle bisher geschriebene AE-Logik muss
  angepasst werden)

## Häufige Konflikt-Punkte

??? info "AE will mehr Felder als PE liefern kann"
    Beispiel: AE will "Akkustand" des ESP. Lösung: PE prüft,
    ob der ESP das überhaupt misst. Falls nein: neues Feature
    für nächste Iteration, im Bootcamp weglassen.

??? info "PE liefert Daten, die AE nicht nutzt"
    Beispiel: PE sendet `gas_kohm` mit, AE zeigt das nie an.
    Kein Problem – PE sendet was es hat, AE ignoriert was es
    nicht braucht. Defensive Parsing auf AE-Seite ist Pflicht.

??? info "Uneinigkeit über Datenformat (z. B. Timestamp)"
    Beispiel: PE liefert ISO-8601, AE hätte Unix-Epoch lieber.
    Lösung: REST-Endpoint liefert beides, oder nur ISO-8601 und
    AE konvertiert. In der Regel ist ISO-8601 der kleinste
    gemeinsame Nenner.

## Nächster Schritt

Zurück zum [Tagesplan](index.md) → [Checkpoint](checkpoint.md).