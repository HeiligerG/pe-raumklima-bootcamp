---
hide:
  - navigation
  - toc
---

# PE Raumklima Bootcamp

Willkommen zum IT-Bootcamp! In dieser Woche baust du die **Plattform**,
auf der die Applikationsentwickler ihre Raumklima-App aufsetzen.

## Was wird gebaut?

Eine **Sensor-Plattform** für Lernräume: ESP32-Mikrocontroller mit
drei Sensoren (Temperatur/Feuchte, Bewegung, Licht), die ihre
Daten über MQTT an ein Go-Backend senden, das sie in Postgres
persistiert und als REST-API bereitstellt.

```mermaid
graph LR
    A[ESP32 + Sensoren] -->|MQTT suva/serial/data| B[Mosquitto Broker]
    B -->|subscribe| C[SuvaSense-Backend]
    C -->|INSERT| D[Postgres]
    C -->|REST API| E[AE Web-App]
```

## Was du in dieser Woche lernst

- :material-chip: **ESP32** – Sensoren am I2C-Bus ansprechen (Firmware ist bereits geflasht)
- :material-wifi: **MQTT** – Topic-Schema, QoS, Publish/Subscribe verstehen
- :material-server-network: **Netzwerk & WLAN** – IPs, Subnets, AP-Auswahl im Schulungsraum
- :material-docker: **Docker** – Container, Images, docker-compose lesen und anpassen
- :material-database: **PostgreSQL** – relationale DB, JSONB, pgAdmin
- :material-cog-outline: **Integration** – Sensor → Broker → Backend → DB End-to-End
- :material-bug: **Fehlerdiagnose** – `mosquitto_sub`, `docker logs`, pgAdmin als Werkzeuge

## Ziel der Woche

Am Ende der Woche hast du:

- [ ] Sensoren (ESP32 mit SuvaSense-Firmware) vorbereitet
- [ ] Eine Debian-Desktop-Box für die Infrastruktur aufgesetzt
- [ ] Den SuvaSense-Docker-Stack (Backend, Mosquitto, Postgres, pgAdmin) gestartet
- [ ] Den MQTT-Broker für die AE-Lernenden erreichbar gemacht
- [ ] Sensor-Messages end-to-end getestet (ESP → Broker → Backend → DB)
- [ ] Einen Stresstest mit mehreren Sensoren gefahren
- [ ] An der gemeinsamen Demo mit den AE-Teams mitgewirkt

## Vorkenntnisse

- Linux-Grundlagen (Shell-Befehle wie `cd`, `ls`, `cat`)
- Netzwerk-Grundlagen (IP-Adresse, WLAN)
- Optional: erste Erfahrung mit einem der Bereiche (ESP32, Docker,
  Postgres, MQTT) – nicht zwingend

!!! tip "Schwierigkeiten mit Theorie?"
    Wir wissen, dass Theorie oft schwerer ist als Hands-on. Deshalb
    ist die Doku **konkret und SuvaSense-spezifisch** aufgebaut: kein
    "MQTT ist ein leichtgewichtiges Protokoll" – sondern "wir publishen
    auf `suva/<serial>/data` mit QoS 1, weil…". Theorie kommt immer
    direkt vor dem Hands-on, damit du verstehst, **warum** du tust,
    was du tust.

## Ablaufmodell

Jeder Tag folgt dem gleichen Rhythmus (mit kleinen Variationen):

```mermaid
graph LR
    A[Input/Theorie] --> B[Hands-on]
    B --> C[Integration mit AE]
    C --> D[Checkpoint]
```

| Phase | Dauer | Was passiert? |
|-------|-------|---------------|
| :material-book-open-outline: Input/Theorie | 45–60 Min. | Neues Wissen mit SuvaSense-Bezug |
| :material-hammer-wrench: Hands-on | 1.5–2 Std. | Anwenden: installieren, konfigurieren, testen |
| :material-handshake: Joint-Session | 90 Min. | Mit AE-Teams Datenvertrag klären / live integrieren |
| :material-clipboard-check-outline: Checkpoint | 45 Min. | Tagesabschluss, was läuft, was nicht |

## Wochenübersicht

| Tag | Datum | Fokus |
|-----|-------|-------|
| Tag 1 | 06.08. | Debian-Desktop-Box einrichten |
| Tag 2 | 07.08. | Sensoren (BME680/MPU6050/VEML7700), Netzwerk, MQTT, Schnittstelle mit AE klären |
| Tag 3 | 10.08. | Docker, PostgreSQL, Integration ESP → API → DB |
| Tag 4 | 11.08. | Stresstest, Demo-Vorbereitung, gemeinsame Demo mit AE |
| Tag 5 | 12.08. | Präsentation der Plattform, Abschluss |

## Los geht's

Starte mit [Tag 1](tag-1/index.md) oder lies zuerst die
[Projektübersicht](projekt/ueberblick.md), um zu verstehen, **was**
am Ende der Woche läuft.