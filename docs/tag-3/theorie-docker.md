# Theorie: Docker

## Ziel des Inputs – 30 Minuten

Du unterscheidest Image, Container, Volume und Compose und findest die vier Dienste in der **vorhandenen** Datei. Du schreibst keinen Ersatzstack.

## VM und Container ergänzen sich

Eine VM hat einen eigenen Betriebssystemkernel auf virtualisierter Hardware. Ein Linux-Container isoliert Prozesse und deren Dateisystem-/Netzsicht, teilt aber den Kernel seines Dockerhosts. In unserem Hauptpfad ist dieser Dockerhost **die Debian-VM**, nicht direkt der physische Server.

```mermaid
graph TB
    H[Physischer Server] --> Y[Hypervisor]
    Y --> V[Debian-VM mit eigenem Kernel]
    V --> D[Docker Engine]
    D --> B[Backend]
    D --> M[Mosquitto]
    D --> P[PostgreSQL]
    D --> G[pgAdmin]
```

Container sind oft leichter als vollständige VMs. Startzeit, RAM und Imagegrösse hängen jedoch von Anwendung, Images und Hardware ab; feste Sekunden-/MB-Werte sind keine universellen Garantien. Container sind nicht automatisch eine vollständige Sicherheitsgrenze oder produktionsreif.

## Begriffe

| Begriff | Bedeutung im Projekt |
|---|---|
| **Image** | Bauvorlage; Backend lokal aus Dockerfile, andere Dienste aus Registry |
| **Container** | Laufende/gestoppte Instanz mit eigenem beschreibbarem Layer |
| **Volume** | Persistenter Speicher ausserhalb dieses Containerlayers; DB-Daten überleben normale Containerneuanlage |
| **Bind-Mount** | Datei/Ordner des Dockerhosts eingebunden, z. B. `mosquitto.conf` und private `.env` read-only |
| **Network** | Gemeinsames Compose-Netz mit erreichbaren Service-Namen |
| **Registry** | Quelle für Images, Download-/Zugriffsvoraussetzung |
| **Compose** | Deklaration mehrerer Dienste und ihres gemeinsamen Betriebs |

Ein Volume ist **kein Backup**: Löschen, logische Fehler oder Hostverlust können Daten trotzdem treffen. Dazu dient ein geprüfter Sicherungs-/Restoreweg an Tag 4.

## Vorhandenes Compose lesen

Öffne auf der VM die freigegebene `docker-compose.yml` **privat** im Editor. Sie kann Zugangswerte enthalten; keinen vollständigen Screenshot oder Copy/Paste in Nachweise. Markiere gedanklich die folgenden Felder:

- `build.context`/`dockerfile`: Backend wird aus `Backend/` gebaut, kein erfundenes Registry-Backendimage nötig.
- `env_file`: private `Backend/.env` ist schon für die Compose-Modellprüfung nötig – **auch bei nur Mosquitto**.
- `ports`: Hostport links, Containerport rechts, z. B. `8080:8080`.
- `volumes`: persistente Daten oder eingebundene Konfigurationsdateien.
- `depends_on`: Startabhängigkeiten; DB-Healthcheck ist mehr als «Prozess gestartet», aber keine ewige Betriebsgarantie.
- `restart`: Neustartregel des Containers, ersetzt keine Fehlerdiagnose.

| Service | Bereitstellung | Veröffentlichter VM-Port im gelesenen Compose |
|---|---|---|
| `backend` | Lokaler Dockerfile-Build | 8080 |
| `mosquitto` | `eclipse-mosquitto:2` | 1883 TCP, 9001 WebSocket |
| `postgres` | `postgres:16-alpine` | **5432** |
| `pgadmin` | `dpage/pgadmin4:latest` | 5050 → Container 80 |

PostgreSQL ist im aktuellen Compose **nicht nur intern** veröffentlicht. Trainer begrenzt Netz-/Managementzugriff gezielt. AE braucht ausschliesslich HTTP zur API, nicht DB oder pgAdmin. Versions-Tags/Images sind vom Trainer am freigegebenen Stand zu prüfen, keine automatische Reproduzierbarkeitsgarantie bei `latest`.

## Adressen innerhalb des Netzes

Backend/pgAdmin erreichen PostgreSQL unter **`postgres:5432`**, Backend erreicht Broker unter **`tcp://mosquitto:1883`**. `localhost` im Backend wäre das Backend selbst. Der Laptop verwendet die **VM-Adresse** für veröffentlichte Ports. `0.0.0.0` ist eine Bind-Adresse, keine entfernte Zieladresse.

## Befehle mit sicherem Einstieg

Alle folgenden Beispiele: **VM im SuvaSense-Root**, private Konfiguration geprüft und [Funktion `dc`](../start/setup.md#sicherer-compose-einstieg-fur-alle-folgenden-tage) definiert. Sie validiert vor jedem Compose-Aufruf. Die reine Engineanzeige benötigt kein Compose-Modell.

```bash
dc up -d --build
dc ps
dc logs --tail=80 backend
dc logs -f backend
```

`up -d --build` baut/startet, `ps` zeigt Zustand/Ports, `logs` Ausgabe des Diensts, `-f` beobachtet bis Ctrl+C. Ctrl+C beendet hier nur die Logansicht. Ein `exec` führt einen Befehl **im** laufenden Container aus; konkrete sichere DB-Befehle stehen im [Stack-Hands-on](hands-on-docker-stack.md).

`stop` hält Container an, `start` startet vorhandene, `restart` startet gezielt neu. `down` entfernt Container/Netz des Projekts; normale benannte Volumes bleiben ohne explizite Löschoption erhalten. Im Lernalltag **kein routinemässiges Volume-Löschen oder `prune`**. Bei Daten-/Zugangsfehlern Ursache klären, nicht durch Löschen «reparieren».

## Selbstcheck und Fehlerhilfe

Warum bleiben DB-Daten beim normalen Backendneustart erhalten, während Nachrichten während eines Unterbruchs fehlen können? Welche Datei braucht Compose schon vor dem Brokerstart? Zeige Service, Portmapping und Volume an der vorhandenen Datei, ohne Geheimnisse vorzuführen.

Bei «restarting» zuerst Logs lesen, bei Portkonflikt Eigentümer prüfen. Neue Passwortwerte initialisieren bestehende DB-Volumes nicht automatisch neu. Keine pauschalen Rechteänderungen an Volumes. Details im [Hands-on](hands-on-docker-stack.md#5-logs-gezielt-lesen-und-selbstcheck).

Weiterführend: [Docker-Dokumentation](https://docs.docker.com/), [Compose-Dateireferenz](https://docs.docker.com/compose/compose-file/). **Weiter:** [PostgreSQL](theorie-postgres.md).
