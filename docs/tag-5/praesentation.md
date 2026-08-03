# Präsentation der Plattform

## :material-target: Ziel

Du hast am Ende dieser Vorbereitung eine **5–10 Min
Präsentation**, die das PE-Ergebnis der Woche zeigt:
die **Plattform**, die ihr gebaut habt, **warum** so, und **was
du dabei gelernt** hast.

## :material-clock-outline: Dauer

5–10 Minuten pro PE-Gruppe. Insgesamt mit allen Teams ca.
60 Min Präsentationen.

## :material-account-multiple: Publikum

- Andere PE-Gruppen
- Alle AE-Teams
- Trainer (AE + PE)
- Ggf. Gäste

## Aufbau-Vorschlag (8 Min)

### 0:00 – 0:30 | Wer wir sind (30 s)

"Wir sind das PE-Team. Wir haben diese Woche die Plattform
gebaut, auf der die AE-Apps laufen. Konkret: 4 Docker-Services,
3 ESP32 mit Sensoren, 1 MQTT-Broker, 1 Postgres-DB."

### 0:30 – 2:00 | Was wir gebaut haben (90 s)

**Live-Demo der Plattform** (von der Tag-4-Demo-Show, ggf. mit
Backup-Video):

- Hardware: 3 ESPs auf dem Tisch
- MQTT: `mosquitto_sub` zeigt Traffic
- Backend: `curl /health` und `/api/v1/sensors`
- DB: pgAdmin zeigt die Sensor-Daten

Nicht alles vorführen – nur das Wesentliche. 90 s reichen für
einen kurzen Rundgang.

### 2:00 – 4:00 | Architektur-Entscheidungen (2 Min)

**Erkläre, warum ihr das so gebaut habt:**

- **Mosquitto als Broker:** Standard im IoT, leichtgewichtig
- **Postgres als DB:** Robust, JSONB für flexible Sensordaten
- **Go als Backend:** Eine Binary, kein Runtime-Overhead
- **MQTT als Protokoll:** Pub/Sub passt zu Sensordaten
- **Docker als Container-Plattform:** Reproduzierbar, isoliert

Jede Entscheidung **mit Begründung** (1 Satz pro Punkt).

### 4:00 – 5:30 | Was wir gelernt haben (90 s)

**Persönliche Reflexion**, was die Woche gelehrt hat. Beispiele:

- "Ich habe zum ersten Mal mit MQTT gearbeitet. Das Pub/Sub-
  Modell ist anders als HTTP, aber für Sensordaten viel
  passender."
- "Docker war neu für mich. Jetzt verstehe ich, warum man
  Container nutzt: Reproduzierbarkeit."
- "Postgres kann JSONB – das vereinfacht das Schema, weil wir
  nicht für jeden Sensortyp eine eigene Tabelle brauchen."
- "Die Joint-Sessions mit den AE-Teams haben gezeigt, wie
  wichtig klare Schnittstellen sind. Wir haben am Tag 2 die
  Topic-Form festgelegt – danach lief alles reibungslos."

**Ehrlich sein.** Was war schwer? Was hat nicht funktioniert?
Was würdet ihr beim nächsten Mal anders machen?

### 5:30 – 6:30 | Demo eines Problems (60 s)

Jede Präsentation lebt von **Ehrlichkeit**. Zeigt ein Problem,
das ihr hattet, und wie ihr es gelöst habt:

- "Wir hatten das Problem, dass der Mosquitto-Broker beim
  ersten Restart alle Messages verloren hat. Lösung: in der
  Config `persistence true` setzen, dann speichert er Messages
  im RAM zwischen."
- Oder: "Beim Flashen des ESP32 haben wir gemerkt, dass die
  I2C-Adresse des BME680 manchmal 0x77, manchmal 0x76 ist.
  Lösung: I2C-Scanner-Sketch."

### 6:30 – 7:00 | Ausblick (30 s)

"Was kommt als nächstes? Wenn wir eine zweite Iteration
machen würden, würden wir..."

- TLS / Auth einbauen (für Produktion)
- Mehr Sensortypen (z. B. externe CO2-Sensoren)
- OTA-Updates für die ESP32-Firmware
- Skalierung auf 100+ Sensoren

### 7:00 – 8:00 | Fragen (60 s)

Offene Fragen aus dem Publikum. Falls keine: kurz "Danke" und
nächste Präsentation.

## Material-Vorbereitung

### Technik

- [ ] Laptop mit Strom (Akku hält 1+ h, aber sicher ist sicher)
- [ ] Beamer getestet (Auflösung passt, kein Mirroring-Lag)
- [ ] Terminal-Fenster sichtbar vorbereitet (Tabs offen,
    Schrift gross)
- [ ] pgAdmin im zweiten Tab
- [ ] `mosquitto_sub` im dritten Tab
- [ ] Backup-Video auf dem Desktop (falls Live crasht)

### Inhalt

- [ ] 3–5 Stichwortkarten mit den 8 Phasen
- [ ] Eine Folie oder ein Diagramm der Architektur
    (siehe [Architektur](../projekt/architektur.md))
- [ ] Eine Folie mit den **3 wichtigsten Learnings**

## Häufige Probleme

??? failure "Live-Demo crasht"
    Backup-Video zeigen. Mit den Worten: "Gestern Abend hat das
    noch funktioniert, jetzt leider nicht. Hier ist ein
    Backup-Video von gestern." Niemand wird dich dafür
    verurteilen.

??? failure "Du weisst die Antwort auf eine Frage nicht"
    Ehrlich sein: "Gute Frage, das müsste ich nachschauen." oder
    "Das weiss ich nicht, vielleicht kann der Trainer
    weiterhelfen." Niemand erwartet, dass du alles weisst.

??? failure "Du gehst über die Zeit"
    Lieber eine Phase überspringen als überziehen. 5 Min sind
    besser als 12 Min.

??? failure "Du redest zu technisch"
    Denk dran: das Publikum sind AE-Lernende und Trainer, nicht
    andere PE-Profis. MQTT-Topics, JSON-Schemata, Docker-Images
    – das kennen die nicht. Erkläre Konzepte, nicht Details.

## Was du NICHT tust

- ❌ **Nicht über die Zeit gehen.** 5–10 Min sind das Maximum.
- ❌ **Nicht alle Features zeigen.** Lieber 2–3 Highlights, gut
  erklärt, als 10 Features halbherzig.
- ❌ **Nicht die AE-Apps kritisieren.** Du lieferst die
  Plattform, sie bauen die Apps. Wenn die App nicht geht, ist
  das ein gemeinsames Debug-Problem.
- ❌ **Nicht improvisieren bei Problemen.** Backup-Video zeigen,
  "Lass uns nach der Show schauen."

## Verifikation

Am Ende deiner Präsentations-Vorbereitung hast du:

- [ ] 8 Phasen geplant mit Zeiten
- [ ] Stichwortkarten vorbereitet
- [ ] Architektur-Folie / Diagramm fertig
- [ ] 3 persönliche Learnings aufgeschrieben
- [ ] 1 konkretes Problem + Lösung vorbereitet
- [ ] Probe-Präsentation gehalten (alleine oder im Team)
- [ ] Backup-Video auf dem Desktop
- [ ] Fragen vorbereitet, die **du** dem Publikum stellen
  könntest (falls keine Fragen kommen)

## Nächster Schritt

[Demo & Abschluss](demo-abschluss.md) – der grosse Tag mit
Show, Präsentationen, Video und Grill Party.