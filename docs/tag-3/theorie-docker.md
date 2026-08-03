# Theorie: Docker

## :material-target: Ziel dieses Input-Blocks (30 Min)

Du verstehst, **was Docker ist**, **wie der SuvaSense-Stack
aufgebaut** ist, und **wie du ihn startest** und debuggst. Nach
diesem Block kannst du im Hands-on den Docker-Stack hochfahren
und in pgAdmin prüfen, ob die Daten ankommen.

## Was ist Docker?

**Docker** ist eine **Container-Plattform**. Ein Container ist
eine **leichtgewichtige, isolierte Laufzeit-Umgebung** für eine
Anwendung – mit allem, was sie braucht (Code, Bibliotheken,
Konfiguration), aber **ohne** ein eigenes Betriebssystem.

```mermaid
graph TB
    subgraph "VM"
        A1[App A] --- A2[App B]
        A1 --- A3[OS]
        A2 --- A3
        A3 --- A4[Hypervisor]
        A4 --- A5[Physischer Host]
    end

    subgraph "Container (Docker)"
        B1[App A] --- B2[App B]
        B1 --- B3[Container-Runtime]
        B2 --- B3
        B3 --- B4[OS-Kernel]
        B4 --- B5[Physischer Host]
    end
```

| Eigenschaft | VM | Docker-Container |
|---|---|---|
| Boot-Zeit | 30–60 s | < 1 s |
| Festplatte | 10–30 GB | 50–500 MB |
| RAM-Overhead | 1–4 GB | 50–100 MB |
| Isolierung | komplett (eigener Kernel) | Prozess-Isolation (geteilter Kernel) |
| Startet mit | Vollständigem OS | nur die App + Deps |

Für unseren Bootcamp-Stack: **Container reichen völlig**. Die
vier Services (Backend, Mosquitto, Postgres, pgAdmin) laufen als
Container, isoliert, reproduzierbar, schnell startbar.

## Zentrale Begriffe

| Begriff | Bedeutung |
|---|---|
| **Image** | Bauplan für einen Container (z. B. `postgres:16`). Read-only. |
| **Container** | Laufende Instanz eines Images. Hat eigenen Dateisystem-Layer, aber gemeinsamen Kernel. |
| **Volume** | Persistenter Speicher ausserhalb des Containers (für Datenbanken wichtig!). |
| **Network** | Virtuelles Netz zwischen Containern (Standard: Bridge). |
| **Registry** | Server, der Images hostet (z. B. Docker Hub). |

## docker-compose: mehrere Container orchestrieren

**docker-compose** ist ein Werkzeug, um mehrere Container
zusammen zu **definieren** und zu starten. Statt 4× `docker
run` zu tippen, schreibst du **eine** YAML-Datei:

```yaml
# docker-compose.yml
services:
  backend:
    image: ghcr.io/ae-raumklima-bootcamp/suvasense-backend:latest
    ports:
      - "8080:8080"
    environment:
      - POSTGRES_HOST=postgres
    depends_on:
      - postgres
    networks:
      - suvasense

  postgres:
    image: postgres:16
    volumes:
      - pgdata:/var/lib/postgresql/data
    environment:
      - POSTGRES_PASSWORD=...
    networks:
      - suvasense

volumes:
  pgdata:

networks:
  suvasense:
```

**Wichtige Felder:**

- `image` – welches Image verwendet wird
- `ports` – welche Host-Ports auf Container-Ports gemappt werden
- `environment` – Umgebungsvariablen (für Config)
- `depends_on` – Startreihenfolge
- `volumes` – persistente Daten (wichtig für Postgres!)
- `networks` – virtuelle Netze (Container können DNS-Namen
  auflösen)

## Wie nutzen wir Docker in SuvaSense?

Der SuvaSense-Stack hat **vier Services**:

| Service | Port (Host) | Zweck | Image |
|---|---|---|---|
| `backend` | 8080 | REST-API + MQTT-Subscriber | `ghcr.io/.../suvasense-backend:latest` |
| `mosquitto` | 1883 (TCP) + 9001 (WebSocket) | MQTT-Broker | `eclipse-mosquitto:2` |
| `postgres` | 5432 (intern, kein Host-Mapping) | Persistenz | `postgres:16` |
| `pgadmin` | 5050 | Web-UI für die DB | `dpage/pgadmin4:latest` |

`postgres` und `pgadmin` reden intern miteinander, **ohne**
Host-Port-Mapping – sie sind nur innerhalb des Docker-Netzes
erreichbar. Das ist eine bewusste Sicherheitsentscheidung.

## Was musst du verstehen?

1. **Container sind ephemer** – wenn der Container gelöscht wird,
   sind alle Daten weg, **ausser** sie liegen in einem Volume.
   Postgres-Daten MÜSSEN in einem Volume sein.
2. **`docker compose up -d --build`** startet alle Services
   detached (`-d` = im Hintergrund) und baut Images lokal
   neu (`--build`), falls sich etwas geändert hat.
3. **`docker compose ps`** zeigt den Status aller Services
   (running, exited, restarting).
4. **`docker compose logs -f <service>`** zeigt die Logs live
   (`-f` = follow, Ctrl+C zum Beenden).
5. **`docker compose down`** stoppt alle Services und entfernt
   die Container. **Volumes bleiben erhalten** (mit
   `--volumes` werden sie auch gelöscht).
6. **Service-Namen** sind im Docker-Netz automatisch DNS-Namen
   – du kannst `postgres` als Hostname benutzen, nicht `localhost`.

## Häufige Fehler

1. **Port bereits belegt** – z. B. 8080 ist schon durch was
   anderes belegt. Lösung: `sudo lsof -i :8080` zeigt, wer den
   Port hält; ggf. in `docker-compose.yml` einen anderen Host-
   Port wählen.
2. **"Container restartet ständig"** – Logs checken
   (`docker compose logs postgres`). Häufig: falsches Passwort
   in `POSTGRES_PASSWORD`.
3. **"Database does not exist"** – das Backend erwartet eine
   bestimmte DB, die nicht da ist. Lösung: `docker compose exec
   postgres psql -U suvasense -c '\l'` zeigt, welche DBs es
   gibt. Volume neu erstellen oder `init.sql` ausführen.
4. **"Permission denied"** beim Volume – der User im Container
   hat eine andere UID als auf dem Host. Lösung: Volume mit
   `chown` vorbereiten oder UID im Container setzen.
5. **`docker compose` geht, aber die Container sehen sich
   nicht** – sie sind in verschiedenen Netzen. Lösung: alle
   Services in dasselbe `networks`-Eintrag.

## Werkzeuge, die du heute brauchst

```bash
# Stack starten (in /path/to/SuvaSense)
docker compose up -d --build

# Status prüfen
docker compose ps

# Logs live
docker compose logs -f backend

# In Container reingehen (z. B. psql)
docker compose exec postgres psql -U suvasense -d suvasense

# Stack stoppen (Volumes bleiben)
docker compose down

# Stack KOMPLETT neu (Volumes weg – ACHTUNG!)
docker compose down --volumes
```

## Was als nächstes

Im Hands-on danach:

- [Hands-on: Docker-Stack starten](hands-on-docker-stack.md) –
  die 4 Services hochfahren, pgAdmin öffnen, erste Daten
  prüfen
- [Hands-on: Integration](hands-on-integration.md) – End-to-End
  vom Sensor bis zur DB testen

Im Verlauf der Woche wirst du Docker noch oft benutzen: Logs
lesen, Container restarten, Services debuggen. Das ist **das**
Werkzeug für den Bootcamp.

## Weiterführend

- [Docker-Dokumentation](https://docs.docker.com/) – offiziell
- [Docker Compose-Spec](https://docs.docker.com/compose/compose-file/) – YAML-Referenz
- [Hands-on: Docker-Stack starten](hands-on-docker-stack.md) –
  der nächste praktische Schritt