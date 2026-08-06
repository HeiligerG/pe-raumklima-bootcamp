# PE Raumklima Bootcamp

Lernleitfaden für das **Plattformentwickler-** (= PE-) Bootcamp im
August 2026. Die Plattformentwickler bauen, konfigurieren und
betreiben die Sensor-Hardware (ESP32 + BME680/MPU6050/VEML7700),
den MQTT-Broker, das Backend und die Postgres-Datenbank. Die
Applikationsentwickler (AE) konsumieren die Daten über die
REST-API.

## Inhalte

- **[Start](https://heiligerg.github.io/pe-raumklima-bootcamp/start/willkommen/)** – Willkommen, Setup, Git Basics
- **[Projekt](https://heiligerg.github.io/pe-raumklima-bootcamp/projekt/ueberblick/)** – Architektur, Hardware, MQTT-Vertrag, Docker, DB
- **Tag 1–5** – Theorie + Hands-on für jeden Tag (06.–12.08.)
- **Trainer** – Hinweise, Tagesplanung, Fallbacks

## Schwester-Repos

| Repo                                       | Inhalt                                                | Wer arbeitet hier               |
|--------------------------------------------|-------------------------------------------------------|---------------------------------|
| `ae-raumklima-bootcamp`                     | Lernleitfaden für die AE (Web-App)                    | Trainer (Doku)                  |
| `ae-raumklima-bootcamp-codebase`           | Lernenden-Code (Web-App)                              | AE-Lernende                     |
| `SuvaSense`                                | Hardware, Firmware, Backend, Broker, DB               | PE-Lernende, Trainer (Plattform)|

## Deployment

Diese Dokumentation wird automatisch auf GitHub Pages gebaut. Bei
jedem Push auf `master` läuft der Workflow `.github/workflows/deploy.yml`.

Lokale Vorschau:

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
mkdocs serve
# → http://localhost:8000
```

## Mitwirken

Issues und Pull-Requests willkommen. Für inhaltliche Änderungen
an Aufgaben und Theorie siehe die jeweilige Seite im `docs/`-Baum.

!!! info "Trainer-Material lokal"
    Trainer-Material (Hinweise, Lösungen, Tagesplanung) ist **nicht
    im GitHub-Repo**, sondern lokal in
    `Test-Frontend/pe-loesungen/` (nur Trainer-Zugriff).