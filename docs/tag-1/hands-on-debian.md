# Hands-on: Debian vorbereiten

## :material-target: Ziel

Am Ende des Hands-on hast du eine **Debian-VM oder ein
Debian-Laptop**, das:

- Per SSH vom Laptop erreichbar ist
- Docker installiert hat
- Eine **statische IP** im Schulungs-LAN hat
- Für Tag 2 (MQTT-Broker) und Tag 3 (Docker-Stack) bereit ist

## :material-clock-outline: Dauer

60 Minuten

## :material-book-open-outline: Voraussetzungen

- Zugang zu einer Debian-Box (vom Trainer bereitgestellt) oder
  ein Debian auf deinem Laptop
- SSH-Client: `ssh` (Linux/macOS) oder PowerShell + OpenSSH
  (Windows 10+)
- Grundlegende Linux-Kenntnisse (`cd`, `ls`, `cat`, `apt`)

## Wo läuft das Debian?

Es gibt **drei** mögliche Setups – der Trainer sagt dir, welches
für euch gilt:

| Setup | Wo läuft Debian | Wie kommst du rein? |
|---|---|---|
| **A: Debian-Laptop** | Direkt auf deinem Laptop | Kein SSH nötig – du arbeitest direkt auf dem Terminal |
| **B: Debian-VM im LAN** | Auf einem Schulungs-Server | `ssh user@192.168.1.<ip>` |
| **C: Debian-VM auf deinem Laptop** | In VirtualBox/VMware auf deinem Laptop | `ssh user@localhost -p <port>` |

!!! info "Warum nicht Proxmox?"
    Wir haben uns bewusst **gegen Proxmox** entschieden, weil
    eine zusätzliche Virtualisierungs-Schicht (Bridge, NAT,
    Port-Forwarding) im Schulungs-LAN nur Fehlerquellen
    hinzufügt. Siehe
    [Hands-on: Proxmox-VM einrichten](hands-on-proxmox.md) für
    den Kontext.

## Schritt 1: Debian-Version prüfen

Auf der Debian-Box (egal ob direkt oder per SSH):

```bash
# Version prüfen
cat /etc/os-release
# Sollte zeigen: PRETTY_NAME="Debian GNU/Linux 12 (bookworm)"

# Oder kurz:
lsb_release -a
```

!!! tip "Debian 12 (Bookworm)"
    Wir nutzen Debian 12 (Bookworm). Ältere Versionen (Bullseye)
    funktionieren grundsätzlich auch, aber neu ist besser.

## Schritt 2: System aktualisieren

```bash
# Root werden (oder sudo voranstellen)
sudo -i

# Paket-Index aktualisieren
apt update
apt upgrade -y
```

Dauert 30–60 Sekunden. Bei `apt upgrade` werden ggf. Kernel-
Updates installiert – **kein Reboot nötig** für unseren
Bootcamp-Zweck.

## Schritt 3: SSH-Zugang einrichten (falls nicht schon da)

Falls du **direkt am Laptop** arbeitest (Setup A): skip.

Falls du **per SSH** arbeitest (Setup B/C):

```bash
# Auf der Debian-Box
apt install -y openssh-server
systemctl enable --now sshd

# Root-Login per SSH erlauben (nur für Bootcamp-LAN OK)
sed -i 's/#PermitRootLogin.*/PermitRootLogin yes/' /etc/ssh/sshd_config
systemctl restart sshd
```

Auf deinem Laptop (in einem neuen Terminal):

```bash
# IP-Adresse der Debian-Box findest du mit:
ssh user@<vom-trainer-bekannt-ip>

# Oder bei Setup C (Lokale VM):
ssh user@localhost -p <vom-trainer-bekannt-port>
```

## Schritt 4: Statische IP setzen (nur bei Setup B/C)

Falls die Debian-Box eine **feste IP** haben soll (für Tag 2 +
3 wichtig, damit der Broker erreichbar ist):

```bash
# Aktuelle IP-Konfiguration anzeigen
ip a
```

Welche IP du bekommst, sagt dir der Trainer. Sie liegt im
Bereich `192.168.1.50`–`192.168.1.99` für VMs.

Statische IP setzen:

```bash
# Beispiel: IP 192.168.1.50, Gateway 192.168.1.1
cat > /etc/network/interfaces.d/eth0 <<EOF
auto eth0
iface eth0 inet static
    address 192.168.1.50
    netmask 255.255.255.0
    gateway 192.168.1.1
    dns-nameservers 192.168.1.1 1.1.1.1
EOF
systemctl restart networking
```

Verify:

```bash
ip a                       # sollte jetzt 192.168.1.50 zeigen
ping 192.168.1.1           # Gateway erreichbar?
ping 1.1.1.1               # Internet erreichbar?
```

## Schritt 5: Docker installieren (Vorbereitung Tag 3)

```bash
# Docker installieren
curl -fsSL https://get.docker.com | sh
docker --version
docker compose version
```

Falls `docker compose version` fehlschlägt: du hast eine alte
Docker-Version. Neuere Debian 12 hat `docker-compose-plugin`
schon dabei.

Benutzer zur `docker`-Gruppe hinzufügen, damit du nicht jedes
Mal `sudo docker` schreiben musst:

```bash
usermod -aG docker $USER
# WICHTIG: danach AUSLOGGEN und neu einloggen
```

Test:

```bash
docker ps    # sollte ohne "permission denied" laufen
```

## Schritt 6: Snapshot der VM (nur bei Setup B/C)

Falls die Debian-Box eine VM ist: **Snapshot machen**, bevor du
morgen weiterarbeitest. Die Proxmox-Web-UI ist dafür da (auch
wenn wir Proxmox nicht aktiv nutzen, kann der Trainer eine VM
snapshotten).

Wenn ihr die VM nicht selbst verwaltet, sagt dem Trainer
Bescheid, dass die Box jetzt **bootcamp-ready** ist (Docker
installiert, statische IP gesetzt).

## Verifikation

Am Ende dieser Hands-on hast du:

- [ ] Debian 12 läuft (oder eine neuere Version)
- [ ] `apt update && apt upgrade` ist gelaufen
- [ ] SSH funktioniert (oder du arbeitest direkt am Terminal)
- [ ] Statische IP ist gesetzt (bei Setup B/C)
- [ ] Docker und docker compose sind installiert
- [ ] `docker ps` läuft **ohne permission denied**
- [ ] Du kannst den Router pingen (`ping 192.168.1.1`)
- [ ] (Optional) Snapshot existiert

## Was du NICHT machst (heute)

- ❌ Mosquitto installieren – kommt Tag 2 Hands-on
- ❌ ESP32 flashen – Theorie-Block davor

## Häufige Probleme

??? failure "apt update schlägt fehl: 'Could not resolve host'"
    Keine Netzwerk-Verbindung. Kabel prüfen, WLAN-Status, `ip a`
    zeigt eine IP?

??? failure "Docker compose version nicht gefunden"
    Du hast eine alte Docker-Version. Installation prüfen:
    `apt list --installed | grep docker`. Falls < 20.10: manuell
    installieren via Docker-Repos.

??? failure "docker ps sagt 'permission denied'"
    Du hast die Gruppe nicht aktiviert. **Ausloggen und neu
    einloggen** (nicht nur neues Terminal). Oder: `newgrp docker`.

??? failure "Statische IP geht verloren nach Reboot"
    Manche VMs haben NetworkManager, der die Konfig überschreibt.
    Lösung: `systemctl disable NetworkManager` und stattdessen
    `/etc/network/interfaces` nutzen (so wie oben).

## Nächster Schritt

Zurück zum [Tagesplan](index.md) → [Checkpoint](checkpoint.md).