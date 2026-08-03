# Checkpoint Tag 1

## :material-target: Ziel

Kurzer Tagesabschluss: **was läuft, was nicht, was steht morgen an**.

Dauer: **15–30 Min**. Reihenfolge: zuerst alleine durchgehen,
dann im Team, dann offene Fragen an den Trainer.

## :material-clipboard-check-outline: Selbst-Check

Geh diese Liste durch und kreuze ehrlich an:

### Theorie

- [ ] Ich kann erklären, **warum** der ESP32 nur 3.3 V Logik-Pegel
      hat (und nicht 5 V wie Arduino)
- [ ] Ich weiss, **welche** drei Sensoren am SuvaSense-Board
      hängen und **welche I2C-Adresse** jeder hat
- [ ] Ich weiss, **warum** wir im Bootcamp **Debian direkt** nutzen
      und nicht Proxmox (weniger Fehlerquellen im LAN)
- [ ] Ich weiss, **warum** Snapshots wichtig sind (falls VM)

### Hands-on

- [ ] Ich kann mit der Debian-Box arbeiten (direkt oder per SSH)
- [ ] `docker --version` und `docker compose version` laufen
- [ ] `docker ps` läuft **ohne permission denied**
- [ ] Meine Debian-Box hat eine **statische IP** (nicht 169.254.x.x)
- [ ] (Falls VM) Es gibt einen **Snapshot "fresh-install"**

### Git

- [ ] Ich weiss, was ein Feature-Branch ist
- [ ] Ich weiss, was `--no-ff` beim Merge macht

## :material-account-group: Team-Check (5 Min pro Person)

Im Kreis:

1. **Was lief heute gut bei dir?**
2. **Was war die grösste Hürde?**
3. **Was hast du nicht verstanden, das wir noch klären sollten?**

Reihum, jede Person 1 Min. Trainer notiert offene Fragen.

## :material-help: Offene Fragen sammeln

Schreibt alle offenen Fragen auf das Whiteboard oder in den
Chat. Trainer geht sie durch und entscheidet, was:

- **direkt geklärt** werden kann (5 Min jetzt)
- **in einer 1:1-Session** am nächsten Tag behandelt wird
- **für später dokumentiert** wird (z. B. in einer Theorie-Seite)

## :material-account-multiple: Ausblick auf Tag 2

**Morgen (Tag 2, 07.08.):**

| Zeit | Was |
|---|---|
| 08:15–09:00 | Input: Sensoren und Messwerte (BME680, MPU6050, VEML7700) |
| 09:00–10:00 | Hands-on: Netzwerk vorbereiten |
| 10:15–12:00 | Input + Hands-on: Stabiles Netzwerk sicherstellen |
| 13:00–15:00 | **Schnittstellen mit AE klären** (Joint-Session) |
| 15:15–16:00 | Tagesabschluss |

**Vorbereitung für morgen:**

- Schon mal die Doku-Seite [Sensoren (Theorie, kommt Tag 2)](../tag-2/theorie-sensoren.md) überfliegen
- Falls du Fragen zum WLAN-Setup im Schulungsraum hast: Trainer
  morgen früh fragen
- **Seriennummer für deinen Sensor überlegen** – der Trainer
  verteilt sie morgen, aber du kannst dir schon einen Vorschlag
  überlegen (z. B. `SN12345`, `SN42`)

## :material-coffee: Pause

Wenn alles passt: Tschüss und bis morgen.