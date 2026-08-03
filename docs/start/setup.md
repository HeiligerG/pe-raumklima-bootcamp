# Setup & Tools

## Was du installieren musst

### :material-microsoft-visual-studio-code: Visual Studio Code

Der empfohlene Code-Editor. Kostenlos und mächtig.

1. [VS Code herunterladen](https://code.visualstudio.com/)
2. Installieren und starten
3. Empfohlene Extensions:
    - **C/C++** – Syntax-Highlighting für die ESP32-Firmware
    - **PlatformIO IDE** (oder separat PlatformIO nutzen) – ESP32-Builds
    - **Docker** – Dockerfile und docker-compose.yml Highlighting
    - **Markdown All in One** – für die Doku-Bearbeitung
    - **GitLens** – Git-Historie im Editor

!!! tip "Arduino IDE vs. PlatformIO"
    Beide funktionieren für ESP32-Entwicklung. Die SuvaSense-Firmware
    ist so geschrieben, dass sie mit **beiden** läuft. Für
    Einsteiger ist die **Arduino IDE** einfacher, für Profis ist
    **PlatformIO** mächtiger. Wir nutzen im Bootcamp die **Arduino
    IDE**, weil sie schneller einzurichten ist.

### :material-git: Git

Git ist ein Versionierungssystem. Es speichert jede Änderung an
deinem Code.

1. [Git herunterladen](https://git-scm.com/)
2. Installieren (Standard-Einstellungen sind ok)
3. Prüfen:

```bash
git --version
```

### :material-usb-port: ESP32 USB-Treiber

Der ESP32 braucht einen USB-Seriell-Treiber, damit dein Laptop
ihn erkennt. Welcher Treiber nötig ist, hängt vom Board ab:

- **ESP32 DevKitC v4** (häufigster Fall) → CP210x-Treiber von
  [silabs.com](https://www.silabs.com/developers/usb-to-uart-bridge-vcp-drivers)
- **ESP32 DevKit v1 (günstigere Variante)** → CH340-Treiber von
  [wch-ic.com](https://www.wch-ic.com/downloads/CH341SER_EXE.html)

Im Zweifelsfall: im **Geräte-Manager** (Windows) oder
`ls /dev/tty*` (macOS/Linux) nachschauen, ob ein neues
Gerät erscheint, wenn du den ESP32 einsteckst.

### :material-monitor: Serieller Monitor (in Arduino IDE eingebaut)

Für die ESP32-Entwicklung brauchst du einen Weg, um die
Console-Ausgaben des ESP zu sehen. In der Arduino IDE: **Tools
→ Serial Monitor** (oder `Ctrl+Shift+M`). Baud-Rate: **115200**.

### :material-docker: Docker (für Tag 3)

Docker wird ab Tag 3 benötigt, wenn wir den SuvaSense-Stack
starten. Du kannst es auch schon vorher installieren.

1. [Docker Desktop herunterladen](https://www.docker.com/products/docker-desktop/)
2. Installieren (Windows/macOS: Docker Desktop, Linux: Docker Engine + Compose)
3. Prüfen:

```bash
docker --version
docker compose version
```

### :material-web: Browser

Für die pgAdmin-Weboberfläche und gelegentliche REST-API-Checks:

- :material-google-chrome: Google Chrome (empfohlen für DevTools)
- :material-firefox: Firefox

### :material-console: Shell/Terminal

- **Windows:** PowerShell oder Windows Terminal
- **macOS:** Terminal.app oder iTerm2
- **Linux:** Euer Default-Terminal

!!! note "Node.js nicht nötig"
    Im PE-Bootcamp brauchen wir **kein Node.js**. Das Backend ist
    in Go geschrieben (Binary läuft im Docker-Container) und das
    Mosquitto-Broker-Binary läuft auch im Container. Du musst
    nichts manuell starten.

## Drei Repositories

Das Bootcamp nutzt **drei Repositories**:

| Repo                                       | Inhalt                                                | Wer arbeitet hier |
|--------------------------------------------|-------------------------------------------------------|-------------------|
| `pe-raumklima-bootcamp`                     | Lernleitfaden (diese Dokumentation)                   | Trainer (Doku)    |
| `SuvaSense`                                | Hardware, Firmware, Backend, Broker, DB               | **PE-Lernende**   |
| `ae-raumklima-bootcamp`                     | Schwester-Doku für die AE-Lernenden                   | (nur lesen)       |

### 1. SuvaSense-Repo klonen

Das ist **dein** Haupt-Repo während der Woche:

```bash
git clone https://github.com/HeiligerG/SuvaSense.git
cd SuvaSense
code .
```

Erkunde die Struktur:

```
SuvaSense/
├── Backend/                  # Go-Code, Schema, Config
├── Firmware/                 # ESP32-Arduino-Code
│   └── SuvaSense_Firmware/   # Hauptfirmware
├── mosquitto.conf            # MQTT-Broker-Config
├── docker-compose.yml        # Backend + Mosquitto + Postgres + pgAdmin
└── README.md
```

### 2. PE-Doku klonen (zum Nachschlagen)

```bash
git clone https://github.com/HeiligerG/pe-raumklima-bootcamp.git
# Nicht in VS Code öffnen – das ist die Lerndoku, kein Code
```

### 3. Proxmox-Zugang

Der Trainer gibt dir am Tag 1 die **Proxmox-Web-URL** und
**Zugangsdaten** (typisch `root@pam` + Initial-Passwort). Speichere
diese als Lesezeichen im Browser; du brauchst sie für die
Hands-on-Sessions.

!!! tip "Proxmox-Zugang testen"
    Schon am Vorabend einloggen und prüfen, ob die Web-UI bei dir
    lädt. Wenn nicht: Trainer informieren – oft ist es eine
    Browser-Sache (https, self-signed cert → Warnung bestätigen).

## Erste Sanity-Checks

Bevor Tag 1 losgeht, alles prüfen:

```bash
git --version
docker --version
docker compose version
# ESP32 einstecken, prüfen ob er als serielles Gerät erscheint
#   Windows:  Geräte-Manager → Anschlüsse (COM & LPT) → "Silicon Labs CP210x" o.ä.
#   macOS:    ls /dev/tty.*  (sollte /dev/tty.SLAB_USBtoUART oder /dev/tty.usbserial-... zeigen)
#   Linux:    ls /dev/ttyUSB*  (sollte /dev/ttyUSB0 o.ä. zeigen)
```

## Checkliste Setup

- [ ] VS Code installiert mit den empfohlenen Extensions
- [ ] Git installiert und Version geprüft
- [ ] ESP32 USB-Treiber installiert, Board wird erkannt
- [ ] Arduino IDE installiert (oder PlatformIO, falls bevorzugt)
- [ ] Docker installiert und Version geprüft
- [ ] Browser (Chrome/Firefox) vorhanden
- [ ] **`SuvaSense`-Repo geklont** und in VS Code geöffnet
- [ ] **`pe-raumklima-bootcamp`-Repo geklont** (zum Nachschlagen)
- [ ] Proxmox-URL + Zugangsdaten vom Trainer erhalten und getestet

!!! success "Geschafft!"
    Deine Umgebung ist bereit.  
    Weiter zu [Git Basics](git-basics.md).