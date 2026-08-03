# Tag 1 – 06. August

## :material-target: Tagesziel

Am Ende des Tages hast du:

- [ ] Einen **ESP32** mit USB-Treiber und Arduino IDE
      auf deinem Laptop
- [ ] Die **SuvaSense-Firmware** auf deinem ESP32-Board
      geflasht
- [ ] Eine **Debian-Box** (VM oder Laptop) mit Docker,
      per SSH oder direktem Terminal erreichbar

Du hast das **Werkzeug-Set**, mit dem du in den nächsten Tagen
Broker, Backend und Datenbank betreiben wirst.

## :material-clock-outline: Ablauf

| Zeit | Phase | Inhalt |
|------|-------|--------|
| 08:00–08:45 | :material-account-multiple: Begrüssung | Wer ist da, was erwartet uns, Projektidee |
| 08:45–09:00 | :material-target: Projektidee | Was wir in der Woche zusammen bauen |
| 09:00–10:00 | :material-book-open-outline: Input: ESP32 | Was ist der ESP32, wie funktioniert unsere Firmware |
| 10:00–10:15 | :material-coffee: Pause | |
| 10:15–12:00 | :material-hammer-wrench: Hands-on: Debian | Debian-Box vorbereiten, Docker installieren |
| 12:00–13:00 | :material-food: Mittag | |
| 13:00–15:00 | :material-hammer-wrench: Hands-on: Debian (Forts.) | Statische IP, Verifikation, Snapshot |
| 15:00–15:15 | :material-coffee: Pause | |
| 15:15–16:00 | :material-clipboard-check-outline: Tagesabschluss | Was läuft, was nicht, Fragen |

!!! info "ESP32 flashen kommt später"
    Das Flashen der SuvaSense-Firmware passiert in der Theorie-
    Phase am Vormittag **nur als Live-Demo** des Trainers. Dein
    eigener Flash-Vorgang ist Teil von Tag 2 Hands-on, wenn wir
    den Sensor-Bus verkabeln und das erste MQTT-Publish
    beobachten wollen.

## :material-school: Was lernst du heute?

- Was ein ESP32 ist und wie die SuvaSense-Firmware ihn nutzt
- Was Proxmox VE ist und wie man eine VM darin verwaltet
- Wie du per SSH vom Laptop auf eine VM zugreifst
- Docker-Installation als Vorbereitung für Tag 3
- Snapshot-Disziplin (Versicherung gegen Fehlkonfiguration)

## :material-hammer-wrench: Was baust du heute?

- Theorie-Block: keine praktische Arbeit
- Hands-on: eine Linux-VM, die ab Tag 3 als Docker-Host dient
- Vorbereitung für Tag 2 (Sensoren anschliessen, MQTT-Broker)

## :material-check-all: Definition of Done

- [ ] Theorie: ESP32-Inhalt verstanden (mindestens 3 von 5
      Kernpunkten aus [Theorie: ESP32](theorie-esp32.md))
- [ ] Theorie: Proxmox-Inhalt verstanden (was ist eine VM,
      wie komme ich rein, wie funktionieren Snapshots)
- [ ] VM ist per SSH vom Laptop erreichbar
- [ ] `docker --version` und `docker compose version` laufen
- [ ] Snapshot "fresh-install" existiert
- [ ] Fragen für den Trainer aufgeschrieben (falls vorhanden)

## :material-arrow-right: Weiter

- [Theorie: ESP32](theorie-esp32.md) – Was ist der ESP32?
- [Theorie: Proxmox (Kontext)](theorie-proxmox.md) – Was ist Proxmox? (Kontext, nicht aktiver Pfad)
- [Hands-on: Debian vorbereiten](hands-on-debian.md) – Schritt-für-Schritt
- [Hands-on: Proxmox (Kontext)](hands-on-proxmox.md) – nur als Kontext
- [Checkpoint Tag 1](checkpoint.md) – Tagesabschluss

!!! tip "Lern-Show: Theorie zuerst"
    Lies die zwei Theorie-Seiten **vor** dem Hands-on, auch wenn
    die Zeit knapp ist. Das Hands-on geht 4x schneller, wenn du
    verstehst, was du tust.