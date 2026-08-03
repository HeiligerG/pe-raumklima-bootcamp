# Tag 3 – 10. August

## :material-target: Tagesziel

Am Ende des Tages ist der **komplette SuvaSense-Stack live** und
mit **echten Sensoren** End-to-End getestet. Die AE-Apps
zeigen Daten von deinem Backend. Die Plattform ist bereit für
den Stresstest am Tag 4.

## :material-clock-outline: Ablauf

| Zeit | Phase | Inhalt |
|------|-------|--------|
| 08:00–08:15 | :material-weather-sunny: Daily | Stand-up im Team |
| 08:15–09:00 | :material-account-multiple: Retro | Feedback von anderen Teams (45 Min) |
| 09:00–09:30 | :material-book-open-outline: Theorie: Docker | Container, Images, Volumes, Compose |
| 09:30–10:00 | :material-book-open-outline: Theorie: PostgreSQL | Relationale DB, JSONB, Schema |
| 10:00–10:15 | :material-coffee: Pause | |
| 10:15–10:30 | :material-book-open-outline: Theorie: SuvaSense-Architektur | Warum Go, Postgres, Mosquitto, MQTT |
| 10:30–12:00 | :material-hammer-wrench: Hands-on: Docker-Stack | 4 Services starten, pgAdmin, Schema prüfen |
| 12:00–13:00 | :material-food: Mittag | |
| **13:00–15:00** | **:material-hammer-wrench: Integration** | **End-to-End mit echten Sensoren + Joint-Session mit AE-Teams** |
| 15:15–16:00 | :material-clipboard-check-outline: Checkpoint | Tagesabschluss, Demo-Vorbereitung |

!!! warning "Joint-Session mit AE um 13:00"
    Von 13:00–15:00 ist die **gemeinsame Integrations-Session**.
    Die AE-Teams testen ihre Web-Apps gegen dein Backend. Du
    lieferst die echten Sensordaten. Was am Tag 2 als Vertrag
    fixiert wurde, wird jetzt **empirisch validiert**.

    **Vorbereitung:** bis 13:00 sollte der Docker-Stack laufen
    und mindestens ein Sensor publishen.

## :material-school: Was lernst du heute?

- Was Docker ist und wie der SuvaSense-Stack aufgebaut ist
  (4 Services)
- Wie du mit docker compose einen Multi-Container-Stack startest
  und debuggst
- Wie eine relationale Datenbank (Postgres) funktioniert und
  wie das SuvaSense-Schema aussieht
- Wie du mit pgAdmin Daten prüfst und SQL-Queries schreibst
- Wie eine MQTT-Message Schritt für Schritt bis in die Postgres-
  Tabelle landet
- Wie du End-to-End mit echten Sensoren testest

## :material-hammer-wrench: Was baust du heute?

- Theorie: keine praktische Arbeit
- Hands-on: Docker-Stack starten, Schema prüfen
- Integration: End-to-End mit echten Sensoren, AE-Apps live
  testen

## :material-check-all: Definition of Done

- [ ] Theorie: Docker verstanden (Container, Images, Compose,
      Volumes)
- [ ] Theorie: PostgreSQL verstanden (Tabellen, Spalten,
      JSONB, Joins)
- [ ] Theorie: SuvaSense-Architektur verstanden (warum diese
      Tech-Wahl, wie kommt eine Message in die DB)
- [ ] Docker-Stack läuft: 4 Services `running`
- [ ] `curl /health` antwortet 200
- [ ] pgAdmin ist im Browser erreichbar
- [ ] Sensor publiziert → Backend schreibt → pgAdmin zeigt
      die Daten → REST-API liefert sie aus
- [ ] Mindestens eine AE-App hat **live** Daten vom Backend
      angezeigt
- [ ] Demo-Skript ist vorbereitet (für Tag 4 Nachmittag)

## :material-arrow-right: Weiter

- [Theorie: Docker](theorie-docker.md) – Container, Compose
- [Theorie: PostgreSQL](theorie-postgres.md) – relationale DB
- [Theorie: SuvaSense-Architektur](theorie-suvasense-architektur.md) – warum diese Tech-Wahl
- [Hands-on: Docker-Stack starten](hands-on-docker-stack.md) – 4 Services
- [Hands-on: Integration](hands-on-integration.md) – End-to-End
- [Checkpoint Tag 3](checkpoint.md) – Tagesabschluss

## Voraussetzungen

- Debian-Box läuft (von Tag 1 Hands-on)
- Docker installiert
- ESP32-Board vom Trainer mit Seriennummer
- Theorie gelesen (insbesondere Docker und Postgres)