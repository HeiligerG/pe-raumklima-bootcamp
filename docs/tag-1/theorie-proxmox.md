# Theorie: Proxmox VE (Kontext)

!!! info "Kontext-Seite, nicht Teil des aktiven Bootcamp-Pfads"
    **Im Bootcamp nutzen wir Debian direkt** – entweder als
    vorkonfigurierte VM oder auf deinem Laptop. Wir brauchen
    keine Virtualisierungs-Schicht, weil:

    - das Schulungs-LAN bereits sauber strukturiert ist (alle
      Geräte sehen sich)
    - jeder PE-Gruppe genau eine Debian-Box bekommt
    - Proxmox eine zusätzliche Fehlerquelle wäre (Bridge,
      NAT, Port-Forwarding), die wir nicht brauchen

    Diese Seite bleibt als **theoretischer Hintergrund** im
    Doku-Repo, falls jemand verstehen will, **warum** wir uns
    gegen Proxmox entschieden haben. Für die eigentliche
    Hands-on-Arbeit siehe [Hands-on: Debian vorbereiten](hands-on-debian.md).

## Was ist Proxmox VE?

**Proxmox Virtual Environment (PVE)** ist eine open-source
Virtualisierungs-Plattform auf Basis von Debian Linux. Sie erlaubt
es, **virtuelle Maschinen (VMs)** und **Container (LXC)** über
eine Web-Oberfläche zu verwalten.

Im Bootcamp nutzen wir Proxmox, um mehrere "kleine Server"
(MQTT-Broker, Backend, Postgres) auf **einer** physischen
Maschine laufen zu lassen – ohne für jeden Dienst einen eigenen
Laptop zu brauchen.

| Spec | Wert |
|---|---|
| Basis | Debian 12 (Bookworm) |
| Web-UI | Port 8006 (`https://<host>:8006`) |
| Authentifizierung | PAM + optional LDAP/AD |
| VM-Typen | KVM (vollständige VMs) und LXC (Container) |
| Storage | Lokal, NFS, iSCSI, Ceph, ZFS |
| Lizenz | Open-Source (Enterprise-Support optional kostenpflichtig) |
| Verwaltet von | Proxmox Server Solutions GmbH (Wien) |

## Wie nutzen wir Proxmox im Bootcamp?

Der Trainer hat **eine** Proxmox-Instanz im Schulungsraum
vorbereitet. Jede PE-Gruppe bekommt:

- Eine **eigene VM** (typisch Debian 12, 2 vCPUs, 2 GB RAM, 20 GB Disk)
- Zugangsdaten (User `root@pam` + Init-Passwort)
- Eine **interne IP** im Schulungs-LAN (z. B. `192.168.1.50`)

Auf der VM läuft später der **Docker-Stack** (Tag 3+). Proxmox
selbst dient nur als "Unterlage" – wir verwalten VMs, nicht den
Proxmox-Host.

```mermaid
graph TB
    PROX[Proxmox-Host<br/>im Schulungsraum]
    V1[VM 1: mosquitto-broker<br/>192.168.1.50]
    V2[VM 2: suvasense-backend<br/>192.168.1.51]
    V3[VM 3: demo-broker<br/>192.168.1.52]

    PROX --> V1
    PROX --> V2
    PROX --> V3
```

## Was musst du verstehen?

1. **Proxmox ist nicht das Backend** – wir nutzen es nur, um VMs
   zu erstellen. Was in den VMs läuft, ist Sache des jeweiligen
   Diensts (z. B. Docker-Container für das Backend).
2. **Netzwerk-Bridge** – VMs bekommen IP-Adressen aus dem LAN
   über eine Bridge (`vmbr0`). Sie sind "ganz normale" Teilnehmer
   im Schulungsnetz.
3. **Konsolen-Zugriff** – auch wenn eine VM kein Netzwerk hat,
   kannst du sie über die Proxmox-Web-UI "noVNC" erreichen
   (Browser-basierte Konsole). Gold wert bei Fehlkonfiguration.
4. **Snapshots** – bevor du gross etwas änderst, nimm einen
   Snapshot der VM. Bei Fehlern: zurückrollen in 10 Sekunden.
5. **Ressourcen-Verbrauch** – jede VM kostet RAM und CPU.
   Faustregel: 1 vCPU + 1 GB RAM pro kleinem Service. Der
   Proxmox-Host sollte insgesamt **max. 70%** ausgelastet sein.

## Häufige Fehler

1. **VM hat keine Netzwerk-Verbindung** → Bridge-Konfiguration
   prüfen, IP manuell setzen (`/etc/network/interfaces`).
   Häufiger Fehler: zwei VMs bekommen dieselbe IP (DHCP-Konflikt).
2. **Disk voll** → Snapshots vergessen, alte ISOs nicht
   gelöscht. Proxmox zeigt die Disk-Auslastung im Dashboard.
3. **Web-UI nicht erreichbar** → Proxmox-Service hängt. Per
   IPMI/SSH auf den Host und `systemctl restart pveproxy`.
4. **Versehentlich eine fremde VM gelöscht** → **Sofort** Trainer
   informieren! Proxmox hat einen Papierkorb für VMs (60 s
   Wiederherstellung möglich), aber danach ist sie weg.
5. **CPU-Type falsch gewählt** → `kvm64` ist der sicherste
   Default. Spezifische Typen (`host`) können bei Live-Migration
   Probleme machen.

## Was Proxmox **nicht** macht

- ❌ **Container-Cluster wie Kubernetes** – dafür gibt es andere
  Tools. Wir nutzen `docker compose` innerhalb der VMs.
- ❌ **Load-Balancing** – VMs sind statisch, keine automatische
  Skalierung.
- ❌ **Cloud-Provider-Features** (Auto-Scaling, Managed DB) –
  dafür ist Proxmox nicht gedacht.

## Wie du in Proxmox reinkommst

Browser öffnen → `https://<vom-trainer-bekanntgegeben>:8006`
→ Benutzer `root@pam` + Init-Passwort → "Datacenter" → links
deine VM auswählen → Konsole oder **Summary** für die wichtigsten
Kennzahlen.

!!! warning "Self-signed Certificate"
    Proxmox nutzt ein selbstsigniertes TLS-Zertifikat. Beim ersten
    Besuch zeigt dein Browser eine Sicherheitswarnung. Diese ist
    **erwartet** – auf "Erweitert" → "Trotzdem fortfahren" klicken.
    Im Schulungsraum ist das OK, weil wir dem Proxmox-Host
    vertrauen.

## Weiterführend

- **Proxmox-Doku** (offiziell, gut):
  <https://pve.proxmox.com/pve-docs/>
- **Quick-Start-Guide**:
  <https://pve.proxmox.com/wiki/Quick_Install>
- **Netzwerk-Konfiguration** (wichtig fürs Verständnis):
  <https://pve.proxmox.com/wiki/Network_Configuration>