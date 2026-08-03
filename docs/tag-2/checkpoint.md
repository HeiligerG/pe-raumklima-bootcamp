# Checkpoint Tag 2

## :material-target: Ziel

Kurzer Tagesabschluss: **was läuft, was nicht, was steht morgen an**.

Dauer: **15–30 Min**. Reihenfolge: zuerst alleine durchgehen,
dann im Team, dann offene Fragen an den Trainer.

## :material-clipboard-check-outline: Selbst-Check

### Theorie

- [ ] Ich kann erklären, **welche 3 Sensoren** am SuvaSense-Board
      hängen und **welche I2C-Adresse** jeder hat
- [ ] Ich weiss, **warum** wir MQTT nutzen (statt HTTP) – kurz
      in eigenen Worten
- [ ] Ich verstehe das Topic-Schema `suva/<serial>/data` und
      weiss, was die `+`-Wildcard beim Subscriben macht
- [ ] Ich weiss, **warum** wir QoS 1 nutzen (und nicht QoS 0
      oder QoS 2)

### Hands-on

- [ ] ESP32 ist im WLAN und hat eine stabile Verbindung
- [ ] Mosquitto läuft auf der Proxmox-VM, Service `enabled`
- [ ] `mosquitto_sub -t 'suva/+/data' -v` zeigt Messages von
      mindestens einem Sensor
- [ ] Mindestens eine Test-Message mit `mosquitto_pub` wurde
      erfolgreich empfangen
- [ ] VM-Snapshot "broker-ready" existiert

### Joint-Session

- [ ] Datenvertrag mit AE-Teams ist **schriftlich** fixiert
      (im Trainer-Ordner oder Whiteboard-Foto)
- [ ] Mindestens eine AE-App hat den Vertrag empirisch
      validiert (curl-Test oder Live-Refresh)

### Git

- [ ] Alle Änderungen sind in einem Feature-Branch und mit
      `--no-ff` in `master` gemerged

## :material-account-group: Team-Check (5 Min pro Person)

Im Kreis:

1. **Was lief heute gut bei dir?**
2. **Was war die grösste Hürde?**
3. **Was hast du in der Joint-Session gelernt, das du nicht
   erwartet hast?**

Trainer notiert offene Fragen.

## :material-help: Offene Fragen sammeln

Schreibt alle offenen Fragen auf das Whiteboard oder in den
Chat. Trainer entscheidet, was:

- **direkt geklärt** werden kann (5 Min jetzt)
- **in einer 1:1-Session** am nächsten Tag behandelt wird
- **für später dokumentiert** wird

## :material-account-multiple: Ausblick auf Tag 3

**Morgen (Tag 3, 10.08.):**

| Zeit | Was |
|---|---|
| 08:00–08:15 | Daily |
| 08:15–09:00 | Retro mit anderen Teams |
| 09:00–10:00 | Theorie: Docker & Datenbank |
| 10:15–12:00 | Hands-on: Docker-Stack (Backend, Postgres, pgAdmin) starten |
| 13:00–15:00 | **Integration: ESP32 → API → Datenbank testen** (End-to-End) |
| 15:15–16:00 | Tagesabschluss |

**Vorbereitung für morgen:**

- Schon mal die Theorie-Seiten [Docker](../tag-3/theorie-docker.md)
  und [Postgres](../tag-3/theorie-postgres.md) überfliegen
  (kommen morgen früh)
- Sicherstellen, dass ihr heute Abend (oder morgen früh) noch
  Zeit habt, den Docker-Stack zu starten
- Vertrag mit den AE-Teams ist ab jetzt **fixiert** – falls
  jemand daran etwas ändern will, muss das morgen früh passieren

## :material-coffee: Pause

Wenn alles passt: Tschüss und bis morgen.