# Checkpoint Tag 3

## :material-target: Ziel

Kurzer Tagesabschluss: **was läuft, was nicht, was steht morgen an**.

Dauer: **15–30 Min**. Reihenfolge: zuerst alleine durchgehen,
dann im Team, dann offene Fragen an den Trainer.

## :material-clipboard-check-outline: Selbst-Check

### Theorie

- [ ] Ich kann erklären, was ein **Docker-Container** ist und
      **warum** wir das im Bootcamp nutzen (vs. direkt auf der
      Debian-Box)
- [ ] Ich weiss, was die **4 Services** im SuvaSense-Stack
      machen (backend, mosquitto, postgres, pgadmin) und
      **welche Ports** sie exponieren
- [ ] Ich kann erklären, was **`jsonb`** in Postgres ist und
      **warum** wir das für Sensordaten nutzen
- [ ] Ich kann die Schritte erklären, wie eine MQTT-Message vom
      ESP32 bis in die Postgres-Tabelle kommt

### Hands-on

- [ ] Docker-Stack läuft: `docker compose ps` zeigt 4 Services
      `running`
- [ ] `curl http://localhost:8080/health` antwortet 200
- [ ] pgAdmin ist im Browser erreichbar (Login funktioniert)
- [ ] In pgAdmin sehe ich in `sensors` und `readings` Zeilen
      vom Sensor

### Integration

- [ ] Sensor publiziert (Serial Monitor zeigt `Published`)
- [ ] Backend persistiert (docker logs zeigt `ingest ok`)
- [ ] REST-API liefert Daten (curl mit `items`-Array)
- [ ] Mindestens eine AE-App zeigt **live** Daten vom Backend

### Git

- [ ] Alle Änderungen sind committed
- [ ] Keine `mock-api`/`-Proxmox`-Workarounds im Working Tree
      (History-Check, sollte sauber sein)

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
- **für später dokumentiert** wird (z. B. eine Bugfix-Seite)

## :material-account-multiple: Ausblick auf Tag 4

**Morgen (Tag 4, 11.08.):**

| Zeit | Was |
|---|---|
| 08:00–08:15 | Daily |
| 08:15–10:00 | **Stresstest oder Pufferzeit** (mehrere Sensoren parallel) |
| 10:00–12:00 | Stresstest fortsetzen / Debuggen |
| 13:00–14:30 | Demo-Vorbereitung (Skript, Backup-Plan) |
| 14:30–15:00 | Letzte Handgriffe |
| 15:15–16:00 | Tagesabschluss |
| **16:30–17:30** | **Gemeinsame Demo-Show mit AE-Teams** |

**Vorbereitung für morgen:**

- Sicherstellen, dass mehrere ESPs verfügbar sind (Trainer
  vorab fragen)
- Backup-Demo-Skript vorbereiten (was tun, wenn MQTT
  ausfällt? was tun, wenn Backend abstürzt? siehe
  [Tag 4 Theorie: Stresstest](../tag-4/theorie-stresstest.md)
- [Tag 4 Theorie: Stresstest](../tag-4/theorie-stresstest.md) lesen
- Demo-Skript mit den AE-Teams absprechen (wer zeigt was?)

## :material-coffee: Pause

Wenn alles passt: Tschüss und bis morgen.