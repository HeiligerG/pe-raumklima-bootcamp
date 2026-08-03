# Hands-on: Proxmox-VM einrichten (Kontext)

!!! info "Kontext-Seite, nicht Teil des aktiven Bootcamp-Pfads"
    **Im Bootcamp nutzen wir Debian direkt** (siehe
    [Hands-on: Debian vorbereiten](hands-on-debian.md)). Diese
    Seite zeigt, wie es mit Proxmox aussehen würde – als
    Kontext und für alle, die Proxmox kennenlernen wollen.

    Für die echte Bootcamp-Arbeit: lies die
    **[Hands-on: Debian vorbereiten](hands-on-debian.md)**.

## :material-target: Ziel (Kontext)

Du hast am Ende dieses Hands-on eine **funktionsfähige Linux-VM**
auf dem Proxmox-Host, auf die du dich per SSH einloggen kannst
und die aus dem Schulungs-LAN erreichbar ist. Auf dieser VM läuft
ab Tag 3 der Docker-Stack.

## :material-clock-outline: Dauer

90–120 Minuten

## :material-book-open-outline: Voraussetzungen

- Proxmox-URL und Zugangsdaten vom Trainer erhalten (siehe [Setup](../start/setup.md))
- Laptop mit Browser
- SSH-Client: `ssh` (Linux/macOS) oder PowerShell + OpenSSH (Windows 10+)

## Schritt 1: Einloggen in Proxmox

1. Browser öffnen, `https://<vom-trainer>:8006` aufrufen
2. **Sicherheitswarnung** wegen selbstsigniertem Zertifikat
   akzeptieren ("Erweitert" → "Trotzdem fortfahren")
3. Einloggen als `root@pam` mit dem Initial-Passwort
4. Links siehst du das **Datacenter** mit deiner VM

!!! tip "Sprache"
    Proxmox-Web-UI ist standardmässig deutsch. Wenn du sie lieber
    auf Englisch möchtest: oben rechts "Datacenter" → "Options" →
    "My Settings" → "Language".

## Schritt 2: VM-Konsole öffnen

1. Links deine VM anklicken
2. Tab "**Konsole**" → "**noVNC**" (Browser-Konsole)
3. Du solltest den Debian-Login-Prompt sehen

Falls die Konsole schwarz bleibt: VM ist wahrscheinlich nicht
gestartet. Button "**Start**" oben links.

## Schritt 3: Ersteinrichtung im Betriebssystem

In der Konsole (root-Passwort vom Trainer, oder selbst setzen
beim ersten Login):

```bash
# 1. Netzwerk prüfen
ip a
# Sollte eine IP-Adresse aus 192.168.1.x zeigen
# Wenn nicht: manuell konfigurieren (siehe Schritt 6)

# 2. SSH-Server installieren (falls noch nicht da)
apt update
apt install -y openssh-server

# 3. Root-Login per SSH erlauben
sed -i 's/#PermitRootLogin.*/PermitRootLogin yes/' /etc/ssh/sshd_config
systemctl restart sshd

# 4. Hostname setzen
hostnamectl set-hostname pe-vm-<dein-team-name>

# 5. Alte SSH-Host-Keys löschen (wichtig bei recycled VMs!)
rm /etc/ssh/ssh_host_*
dpkg-reconfigure openssh-server
```

## Schritt 4: Per SSH vom Laptop verbinden

Auf **deinem Laptop** (nicht in der Proxmox-Konsole):

```bash
# Passwort-Abfrage kommt
ssh root@192.168.1.<deine-vm-ip>

# Beim ersten Mal: "Are you sure you want to continue connecting?"
# → "yes" eintippen
```

**Wenn die Verbindung scheitert:**

- Firewall auf der VM? `iptables -L` sollte leer sein (oder
  ACCEPT für Port 22)
- IP-Adresse korrekt? `ip a` in der VM-Konsole nachschauen
- Laptop im gleichen LAN? `ping 192.168.1.<vm-ip>` vom Laptop
- Router/VLAN? Trainer fragen

## Schritt 5: Software installieren (Vorbereitung Tag 3)

```bash
# Standard-Tools
apt install -y curl wget git vim htop

# Docker (für Tag 3)
curl -fsSL https://get.docker.com | sh
docker --version
docker compose version

# Benutzer für Docker ohne root
usermod -aG docker $USER
# Wichtig: danach AUSLOGGEN und neu per SSH einloggen
```

!!! warning "Reboot nicht vergessen"
    Nach dem Hinzufügen zur `docker`-Gruppe **musst** du dich neu
    einloggen, sonst hat deine Shell noch keine docker-Rechte.
    Test mit: `docker ps` (sollte ohne "permission denied" laufen).

## Schritt 6: Statische IP setzen (optional, empfohlen)

Damit die VM bei jedem Reboot die gleiche IP hat:

```bash
cat > /etc/network/interfaces.d/eth0 <<EOF
auto eth0
iface eth0 inet static
    address 192.168.1.<deine-ip>
    netmask 255.255.255.0
    gateway 192.168.1.1
    dns-nameservers 192.168.1.1 1.1.1.1
EOF
systemctl restart networking
```

Welche IP du bekommst, sagt dir der Trainer.

## Schritt 7: Snapshot machen

Bevor du morgen weitermachst: einen Snapshot der frischen VM
machen. Geht nur, wenn die VM **gestoppt** ist (in Proxmox):

1. VM auswählen → "**Herunterfahren**" (oben links)
2. Tab "**Snapshot**" → "**Snapshot erstellen**" → Name: "fresh-install"
3. VM wieder "**Starten**"

!!! tip "Snapshot-Disziplin"
    Snapshot vor jeder grösseren Änderung. Snapshot ist kostenlos
    und in 2 Sekunden gemacht. Eine kaputte VM zurückrollen dauert
    auch nur 5 Sekunden.

## Verifikation

Am Ende dieser Hands-on hast du erreicht:

- [ ] Du kannst dich per SSH vom Laptop auf die VM einloggen
- [ ] `docker --version` und `docker compose version` zeigen
      Versionsnummern
- [ ] `docker ps` läuft ohne "permission denied"
- [ ] VM hat eine **statische IP** (Schritt 6)
- [ ] Snapshot "fresh-install" existiert
- [ ] Du weisst, wie du die VM-Konsole öffnest (für Notfälle)

## Was du NICHT machst (heute)

- ❌ Docker-Container starten – kommt Tag 3
- ❌ Mosquitto installieren – kommt Tag 2
- ❌ ESP32 flashen – kam im Theorie-Block davor

## Häufige Probleme

??? failure "VM ist aus, aber Konsole zeigt nur schwarzes Bild"
    In der Proxmox-Web-UI: VM auswählen → "Start". Warten bis
    der Bildschirm weiss wird und der Login-Prompt erscheint.

??? failure "SSH-Verbindung wird abgelehnt"
    In der VM-Konsole einloggen, dann `systemctl status sshd`.
    Falls "inactive": `systemctl enable --now sshd`.

??? failure "IP-Adresse fehlt oder ist 169.254.x.x (APIPA)"
    DHCP hat nicht funktioniert. Proxmox-Bridge-Konfiguration
    prüfen, oder manuell eine statische IP setzen (Schritt 6).

## Nächster Schritt

Zurück zum [Tagesplan](index.md) → [Checkpoint](checkpoint.md).