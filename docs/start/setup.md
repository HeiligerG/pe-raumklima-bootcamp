# Setup & Tools

## Drei Ausführungsorte

| Ort | Was läuft dort? | Was bedeutet `localhost`? |
|---|---|---|
| **Laptop** | SSH-Client, Browser, Texteditor, serieller Monitor | Dieser Laptop, nicht die VM |
| **Debian-VM** | Git, Docker Engine/Compose, MQTT-Toolclients, curl | Die VM; veröffentlichte Containerports sind hier erreichbar |
| **Container** | Je ein Dienst: Mosquitto, Backend, PostgreSQL, pgAdmin | Genau dieser Container |

Der physische **Server/Host** stellt Ressourcen bereit. Der Hypervisor betreibt die **VM** mit eigenem Debian-Kernel. Docker läuft **in** dieser VM; Container teilen deren Kernel. Du administrierst nicht nebenbei den Hypervisor.

## Laptop vorbereiten – während Tag 1

1. Terminal öffnen (Windows: PowerShell, macOS/Linux: Terminal), `ssh -V` prüfen. Falls nicht vorhanden, mit Trainer den passenden SSH-Client aktivieren.
2. Browser und Texteditor öffnen. VS Code ist optional; Docker Desktop, Node.js, C/C++-Werkzeuge und PlatformIO sind für diesen Pfad nicht erforderlich.
3. Mit Trainer seriellen Monitor und tatsächlichen USB-Port bestimmen. Arduino IDE darf **nur als Monitor** dienen; Baudrate 115200, Zeilenabschluss Newline. USB-Treiber passend zum tatsächlichen Board verwenden, keine beliebigen Treiber installieren.
4. [Ergebnisvorlagen](../vorlagen.md) lokal kopieren.

## VM übernehmen

Folge [Hands-on Debian](../tag-1/hands-on-debian.md). Nutze den zugewiesenen Standardbenutzer und `sudo` pro Verwaltungsbefehl. In diesem Runbook laufen Dockerbefehle bewusst mit `sudo`; die Dockergruppe ist nicht nötig und hätte weitreichende Rechte. Keine dauerhafte Root-Shell.

Der Trainer nennt den freigegebenen SuvaSense-Stand und stellt ihn auf der VM bereit oder lässt dich die freigegebene Quelle klonen. **Nur falls noch kein Checkout existiert**, auf der VM im Homeverzeichnis:

```bash
git clone https://github.com/HeiligerG/SuvaSense.git
cd SuvaSense
git rev-parse --short HEAD
git status --short
ls
```

Erwartet: `Backend/`, `Firmware/`, `docker-compose.yml`, `mosquitto.conf`. Bei privatem Zugriff liefert der Trainer den vorgesehenen Zugang/Kopierweg, kein Token in der URL. Vorhandenen Checkout nicht doppelt klonen; keinen unbesprochenen `git pull` während des Betriebs. Der Trainer bestätigt Commit/Architektur (Dockerfile baut derzeit `linux/amd64`).

## Private Laufzeitkonfiguration – vor dem ersten Compose-Aufruf

**Auch `up -d mosquitto` kann das gesamte Compose-Modell validieren.** `Backend/.env` muss deshalb bereits an Tag 2 gültig vorliegen, nicht erst beim Backendstart. Eine leere Platzhalterdatei reicht nicht. Fehlt die passende Vorlage: **Trainer um eine zum freigegebenen Stand passende private Vorlage und die lokalen DB-/pgAdmin-Zugänge bitten**, Brokerstart bis dahin offen lassen.

1. Im SuvaSense-Verzeichnis **vor dem Kopieren** `git ls-files -- Backend/.env` ausführen. Falls ein Pfad erscheint, ist die Datei bereits versioniert: nicht mit neuen Geheimnissen überschreiben, Trainer muss einen sicheren Arbeitsstand bereitstellen. Ignorieren schützt keine bereits versionierte Datei.
2. Falls unversioniert: **vor dem Kopieren** mit `git check-ignore -v Backend/.env` den wirksamen Ignore-Schutz prüfen. Im vorhandenen Repo schliesst `Backend/.gitignore` bereits `.env` aus. Jede wirksame passende Ausschlussregel genügt; die Ausgabe muss nicht aus `.git/info/exclude` stammen. Nur wenn kein wirksamer Ausschluss besteht, mit `nano .git/info/exclude` die Zeile `/Backend/.env` ergänzen (rein lokal, kein Commit) und erneut prüfen. Bei einer Ausgabe mit `!` handelt es sich um eine Ausnahme statt Schutz: mit Trainer klären. Weitere private Dateien ebenso vor dem Kopieren prüfen und bei Bedarf lokal ausschliessen. Die ebenfalls vorhandene `.dockerignore` betrifft den Docker-Buildkontext, nicht den Git-Schutz.
3. Private Vorlage vom vereinbarten geschützten Ort nach `Backend/.env` kopieren. Mit `nano Backend/.env` die Werte **selbst mit Trainer prüfen/anpassen**. Nicht `cat`/Screenshot/Chat für Inhalte verwenden. Nicht als Shellskript mit `source` laden.
4. `chmod 600 Backend/.env`; `git check-ignore -v Backend/.env` muss eine wirksame passende Ausschlussregel zeigen, beispielsweise `.env` aus `Backend/.gitignore`. Eine solche Repo-Regel kann Vorrang vor `.git/info/exclude` haben und ist ebenso gültig. `git status --short` darf die Datei nicht zur Aufnahme anbieten. Keine privaten Daten stagen, auch nicht mit `git add .`.

| env-Name | Selbst zu prüfende Bedeutung (keine Zugangswerte hier) |
|---|---|
| `DATABASE_URL` | PostgreSQL-Verbindungszeichenfolge: **Host `postgres`, Port `5432`**, DB/Benutzer/Passwort müssen zum tatsächlich bereitgestellten Compose passen; Sonderzeichen URL-kodieren lassen |
| `MQTT_BROKER_URL` | Backend im Container: **`tcp://mosquitto:1883`**, nicht VM-`localhost` |
| `DB_SCHEMA_PATH` | Dockerfile kopiert nach `/app/schema.sql`, Arbeitsverzeichnis `/app`; `/app/schema.sql` passt dazu |
| `HTTP_HOST`, `HTTP_PORT` | Im Container auf `0.0.0.0`, Port `8080`, passend zum Mapping |
| `MQTT_TOPIC`, `MQTT_QOS` | `suva/+/data`, Backend-Abonnement normalerweise `1`; keine Firmware-Zustellgarantie |
| `MQTT_CLIENT_ID` | Eindeutige Backend-Client-ID in dieser Umgebung, nicht die eines anderen aktiven Clients |
| `MQTT_USERNAME`, `MQTT_PASSWORD` | Passend zum lokalen Broker; beim vorhandenen anonymen Lernbroker nach Vorlage leer |
| `MQTT_CONNECT_TIMEOUT_SEC`, `MQTT_RECONNECT_INTERVAL_SEC`, `SENSOR_ONLINE_THRESHOLD_SEC` | Vorgesehene lokale Zeitwerte aus geprüfter Vorlage, ganzzahlig; Onlineanzeige ist keine Klimabewertung |

DB- und pgAdmin-Zugänge werden **lokal geschützt verteilt**, keine Default-Logins in die Doku übernehmen. Bestehende Compose-/Backenddateien können vertrauliche Werte enthalten. `docker compose config` ohne `--quiet` und `docker inspect` können sie offenlegen. Auch Buildkontext/Builder-Cache kann private Dateien enthalten: Trainer prüft vorab Buildausschlüsse und private Image-/Cachebehandlung; keine Images oder Konfigurationskopien veröffentlichen.

## Sicherer Compose-Einstieg für alle folgenden Tage

**VM, Bash, im SuvaSense-Root:** Konfiguration oben zuerst fachlich prüfen. Danach diese Funktion in **jedem neuen SSH-Terminal** definieren. Alle folgenden `dc`-Befehle nutzen sie. Sie prüft vor **jedem** eigentlichen Compose-Aufruf Dateibestand und Modell, gibt aber keine aufgelösten Werte aus. Ein syntaktischer Check ersetzt nicht die inhaltliche Werteprüfung.

```bash
dc() {
  if [ ! -f docker-compose.yml ] || [ ! -s Backend/.env ] || [ ! -r Backend/.env ]; then
    printf '%s\n' 'Stopp: SuvaSense-Root und gültige private Backend/.env mit Trainer prüfen.' >&2
    return 1
  fi
  sudo docker compose config --quiet || return
  sudo docker compose "$@"
}
```

**Was macht dieser Block?** `dc` ist eine **Shellfunktion**: ein selbst definierter Kurzname für eine Befehlsfolge in deiner aktuellen Bash-Shell. Das Einfügen definiert zunächst nur den Namen; erst ein Aufruf wie `dc ps` führt die Folge aus. Es installiert kein neues Werkzeug und startet nicht automatisch Container.

- Die erste Prüfung fragt, ob `docker-compose.yml` eine Datei ist (`-f`), `Backend/.env` Inhalt hat (`-s`) und für deinen Benutzer lesbar ist (`-r`). `!` kehrt die jeweilige Prüfung um; `||` bedeutet hier «oder». Fehlt eine Voraussetzung, erscheinen Stoppmeldung und `return 1`: Die Funktion endet mit Fehler, ohne Compose aufzurufen.
- Danach prüft `sudo docker compose config --quiet` das Modell, ohne die aufgelösten Werte auszugeben. `|| return` bricht bei einem Fehler ab; der gewünschte Compose-Befehl wird dann nicht ausgeführt. Gültige private Werte musst du trotzdem vorher inhaltlich prüfen.
- `"$@"` gibt **alle beim Aufruf eingegebenen Argumente unverändert und einzeln** weiter, einschliesslich ihrer Argumentgrenzen. Bei `dc ps` ist das Argument `ps`, bei `dc logs --tail=50 backend` sind es `logs`, `--tail=50` und `backend`.

**Durchgespieltes Beispiel:** Du bist im SuvaSense-Root, hast die private Konfiguration geprüft und die Funktion definiert. Du gibst `dc ps` ein. Sind die Dateien vorhanden und das Modell gültig, führt die Funktion anschliessend `sudo docker compose ps` aus und du siehst die Statustabelle. `dc ps` erledigt also denselben Statusaufruf wie `sudo docker compose ps`, **mit den vorgeschalteten Prüfungen**. Fehlt stattdessen `Backend/.env`, endet der Ablauf schon mit der Stoppmeldung; eine Statustabelle wird nicht angefordert.

Eine neue SSH-Verbindung öffnet eine **neue Shell**, die diese nur im Speicher der bisherigen Shell definierte Funktion noch nicht kennt. Darum den Block in jedem neuen SSH-Terminal erneut einfügen und vorher wieder ins SuvaSense-Root wechseln. Eine Meldung wie `dc: command not found` bedeutet zunächst, dass der Kurzname dort nicht definiert ist – nicht, dass Docker fehlt.

Bei Fehlern nicht eine neue Compose-Datei erfinden, sondern Dateipfad, Vorlage und Freigabe mit Trainer prüfen. **Nicht** die private Konfiguration in den Nachweis kopieren. Das Bind-Mount `/app/.env` ist zusätzlich vorhanden; Werte werden bereits durch `env_file` als Umgebung übergeben. Schutzrechte nicht pauschal aufweichen, falls eine Dateilesemeldung auftaucht.

**Weiter:** [Tag 1](../tag-1/index.md), dann [Broker Tag 2](../tag-2/hands-on-broker.md).
