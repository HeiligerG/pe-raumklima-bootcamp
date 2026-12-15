# Hands-on: Debian-VM übernehmen

## Ziel und Rahmen

Du übernimmst die bereitgestellte Debian-VM, nicht den physischen Server. Bearbeite die Schritte in den Praxisblöcken von [Tag 1](index.md), mit Reserve für Installation und Verständnis. Trainer stellt Konsole/SSH-Zugang, Standardbenutzer mit sudo, Netzangaben und geprüften Werkzeug-Installationsweg bereit.

## 1. Terminal und Grundbefehle kennenlernen

Ein **Terminal** nimmt Befehle entgegen. Die **Shell** führt sie aus. Nach einer SSH-Anmeldung läuft die Shell auf der VM, nicht auf deinem Laptop. Ein `#` in den folgenden Blöcken beginnt einen Kommentar; tippe keinen Beispiel-Prompt mit.

| Befehl | Bedeutung | Erwartung / Bedienung |
|---|---|---|
| `pwd` | Aktuellen Ordner anzeigen | Z. B. Homeverzeichnis des angemeldeten Benutzers |
| `ls` / `ls -la` | Ordnerinhalt / inklusive versteckter Dateien | Dateinamen, noch kein Dateiinhalt |
| `cd ORDNER` / `cd ..` / `cd ~` | In Ordner / eine Ebene hoch / nach Hause wechseln | `pwd` kontrolliert den Ort |
| `whoami` | Angemeldeten Benutzer anzeigen | Eigener Standardbenutzer, nicht `root` |
| `cat DATEI` | Öffentliche kleine Textdatei lesen | **Keine** privaten `.env`-Dateien anzeigen |
| `less DATEI` | Längere Datei seitenweise lesen | `q` beendet die Ansicht |
| `nano DATEI` | Text bearbeiten | Ctrl+O, Enter speichern; Ctrl+X schliessen |
| `sudo BEFEHL` | Einen Verwaltungsbefehl mit erhöhten Rechten ausführen | Eigenes Passwort unsichtbar eingeben, nicht protokollieren |
| `Ctrl+C` | Laufendes Beobachtungsprogramm abbrechen | Beendet z. B. ping, nicht den Server |
| `exit` | Diese Shell/SSH-Verbindung verlassen | Danach wieder im Laptopterminal |

Führe `pwd`, `whoami` und `ls` selbst aus und erkläre die Ausgabe. Kein `sudo -i`: Du bleibst Standardbenutzer und erhöhst Rechte gezielt.

## 2. SSH zuerst einrichten oder prüfen

**Wenn SSH bereits bereitsteht:** Auf dem Laptop mit den tatsächlich zugewiesenen Angaben verbinden. `BENUTZER` und `VM_ADRESSE` sind Platzhalter, vorher ersetzen:

```bash
ssh BENUTZER@VM_ADRESSE
```

Bei abweichendem zugewiesenem Port `ssh -p PORT BENUTZER@VM_ADRESSE` verwenden. Den angezeigten Hostschlüssel/Fingerprint mit Trainer vergleichen, erst danach bestätigen. Eine geänderte Identität nicht blind aus `known_hosts` löschen.

**Wenn SSH fehlt:** Zuerst über die vom Trainer geöffnete **VM-Konsole** als Standardbenutzer anmelden. Nur dort SSH installieren/prüfen:

```bash
sudo -v
sudo apt update
sudo apt install openssh-server
sudo systemctl enable --now ssh
sudo systemctl status ssh --no-pager
ip -br address
```

Erwartet: Dienst aktiv, VM besitzt eine zugewiesene Adresse. Danach vom Laptop erneut testen. Kein Root-SSH freigeben, keine Passwort-/Firewallrichtlinie pauschal lockern. Ohne sudo/Berechtigung Trainer holen. Wenn du bereits per SSH verbunden bist, musst du den Server nicht noch einmal installieren.

## 3. System und Netz erfassen

**VM, normale SSH-Shell:**

```bash
whoami
hostname
cat /etc/os-release
uname -m
ip -br address
ip route
cat /etc/resolv.conf
free -h
df -h /
sudo -v
```

Erwartung: tatsächliche Debian-Version, Architektur, RAM/Disk und Netzweg sind erkennbar. Trage in [Umgebung](../vorlagen.md#arbeitsnachweis-und-umgebung) ein, was du siehst; keine universelle VM-Ausstattung erfinden. `free -h` zeigt Speicher in lesbaren Einheiten, `df -h /` freien Platz des Root-Dateisystems. Architektur muss zum bereitgestellten Backend-Build passen; bei Abweichung Trainer.

Der Trainer bestätigt **zugewiesene Adresse oder DHCP-Reservierung**. Falls manuelle VM-Konfiguration nötig ist, erst zuständigen Netzwerkdienst, tatsächlichen Interfacenamen, Präfix, Gateway und DNS gemeinsam feststellen. Dann dessen vorgesehene Konfiguration über die Konsole ändern und SSH neu prüfen. Keine ungeprüfte `eth0`-Datei schreiben, NetworkManager nicht abschalten. Keine doppelte IP vergeben.

Vom Laptop kannst du `ping VM_ADRESSE` prüfen und mit Ctrl+C beenden; blockiertes ICMP beweist keinen SSH-Ausfall. Ein erfolgreicher SSH-Test zeigt bereits einen TCP-Weg. Später wird **Port 1883** separat geprüft. Sensor-/WLAN-Erreichbarkeit ist damit noch nicht bewiesen.

## 4. Werkzeuge prüfen und gezielt ergänzen

**VM:** vorhandenen Stand zuerst feststellen:

```bash
git --version
curl --version
python3 --version
sudo docker version
sudo docker compose version
sudo docker ps
```

Erwartung: Git/curl/Python vorhanden, Docker zeigt Client **und Server**, Compose v2 eine Versionsnummer, `docker ps` eine Tabelle (an Tag 1 darf sie leer sein). Schon Vorhandenes als «geprüft», nicht «selbst installiert» dokumentieren.

Fehlende Basiswerkzeuge auf der VM nach Freigabe:

```bash
sudo apt update
sudo apt install git curl ca-certificates python3 nano mosquitto-clients
```

`apt update` aktualisiert die Paketliste, `apt install` installiert benannte Pakete. `mosquitto-clients` liefert **nur Toolclients**, nicht den Broker. Keine native Broker-Doppelinstallation. Paketdownloadfehler zuerst über Route/DNS/Proxy mit Trainer eingrenzen.

Fehlt Docker, verwendet der Trainer den für diese Debian-Version geprüften Weg aus der [offiziellen Debian-Installationsanleitung](https://docs.docker.com/engine/install/debian/), einschliesslich Repositoryprüfung, Engine und Compose-Plugin. Du führst die passenden freigegebenen Schritte aus und prüfst danach die Befehle oben erneut. Keine ungeprüfte `curl | sh`-Installation. Ein fehlendes Compose-Plugin bedeutet nicht automatisch, dass die ganze Engine veraltet ist.

Dockerbefehle bleiben mit `sudo`; keine Dockergruppenänderung nötig. Wer im Rootkontext `$USER` verwendet, würde den falschen Benutzer bearbeiten. Systemweite Upgrades/Reboots werden mit Trainer geplant, nicht mit festen Dauer- oder «kein Reboot nötig»-Versprechen erzwungen.

## 5. Arbeitsstand und Wiederherstellung festhalten

1. [SuvaSense-Checkout](../start/setup.md#vm-ubernehmen) auf der **VM** prüfen/bereitstellen, Commit notieren. Keine Secrets aus Dateien abschreiben.
2. Lokale [Ergebnisdateien](../vorlagen.md) am Laptop anlegen und einen kurzen Blocknachweis schreiben.
3. Mit Trainer Wiederherstellungsweg dokumentieren. Ein **VM-Snapshot** wird im tatsächlichen Hypervisor durch die berechtigte Hostbetreuung erstellt; Name/Datum/Umfang nur eintragen, wenn vorhanden. Timeshift-Dateisystemsicherung ist **kein VM-Snapshot** und kein automatisch konsistentes DB-Backup.
4. Private Vorlage für Tag 2 anfordern. Den [Konfigurationsschutz](../start/setup.md#private-laufzeitkonfiguration-vor-dem-ersten-compose-aufruf) spätestens **vor** deren Kopie einrichten; heute muss kein Stack gestartet werden.

## Selbstcheck und Hilfe

Zeige SSH, Benutzer, VM-Adresse und Docker-/Compose-Version. Erkläre `sudo`, `cd` und den Unterschied von VM-Adresse und Laptop-`localhost`. Prüfer findet den dokumentierten Stand. Bei Fehlern letzte erfolgreiche Stufe nennen, Ausgabe bereinigt zeigen, eine Hypothese prüfen; fehlende Berechtigungen sofort an Trainer. Nicht mit Root-SSH oder Netzabschaltung umgehen.

**Nachweis:** Umgebung plus eigener Blockeintrag. **Weiter:** [Checkpoint](checkpoint.md) → [Tag 2](../tag-2/index.md).
