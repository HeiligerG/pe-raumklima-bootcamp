# Theorie: Netzwerk

## :material-target: Ziel dieses Input-Blocks (15 Min)

Du verstehst, **wie das Schulungs-LAN aufgebaut ist**, welche
**IP-Adressen** die Geräte haben, und **wie du Probleme
diagnostizierst**, wenn der Broker nicht erreichbar ist.

## IP-Adressen im Schulungsraum

Das Schulungs-LAN ist ein typisches Heim-/Schulnetz:

| Gerät | IP-Adresse | Rolle |
|---|---|---|
| Router/Gateway | `192.168.1.1` | DHCP-Server, DNS, NAT |
| Trainer-Laptop | `192.168.1.10` (fest) | Backup-Storage, Demo-Vorbereitung |
| Debian-Desktop-Box (mosquitto-broker) | `192.168.1.50` (fest) | MQTT-Broker (Mosquitto als Docker-Container) |
| Debian-Desktop-Box (suvasense-backend) | `192.168.1.51` (fest) | Backend + Postgres (als Docker-Container) |
| ESP32-Sensoren | DHCP (`192.168.1.100–200`) | per WLAN verbunden |
| Deine-Laptop | DHCP (variabel) | Arbeitsrechner |

!!! warning "Konkrete IPs kommen vom Trainer"
    Die obigen IPs sind **Platzhalter**. Der Trainer verteilt die
    echten IPs am Tag 2 Vormittag. Trage sie hier ein, wenn du sie
    bekommst.

## Subnetz-Rechnung (was du verstehen solltest)

Eine IP-Adresse wie `192.168.1.50` besteht aus:

- **Netzwerkanteil:** `192.168.1` (durch die Subnetzmaske
  definiert)
- **Hostanteil:** `50` (eindeutig pro Gerät im Netzwerk)

Die **Subnetzmaske** `255.255.255.0` (oder kurz `/24`) bedeutet:
die ersten 24 Bits (3 Byte) sind das Netzwerk, die letzten 8
Bits (1 Byte) sind der Host. Damit gibt es maximal **256
Adressen** (0–255), von denen 254 nutzbar sind.

Im Schulungsraum-LAN:

- Netzwerk: `192.168.1.0/24`
- Broadcast-Adresse: `192.168.1.255` (sollten Geräte **nie**
  als Ziel haben)
- Range: `192.168.1.1` bis `192.168.1.254`

## DHCP – automatische Adress-Vergabe

Im Schulungs-LAN vergibt der Router per **DHCP** automatisch
IP-Adressen an Geräte, die sich per WLAN verbinden. Die
ESP32-Sensoren bekommen so ihre IP – du musst nichts
manuell konfigurieren.

**Wichtig für den Bootcamp:**

- DHCP-Leases sind **temporär** (typisch 24 h). Nach Ablauf kann
  ein Gerät eine andere IP bekommen. Für unsere Demo ist das
  OK (10 s Publish-Intervall, kurze Ausfälle).
- Im **Produktivbetrieb** würde man **statische IPs** oder
  DHCP-Reservationen nutzen, damit sich die IPs nicht ändern.

## mDNS – "wie finde ich den Broker im LAN?"

`mosquitto.local` als Hostname im Browser? Das funktioniert
über **mDNS (Multicast DNS)**, auch bekannt als **Bonjour**
(Apple) oder **Avahi** (Linux). Linux-Dienste wie der Mosquitto-
Broker können sich automatisch im LAN über ihren Service-Namen
ankündigen.

**Praktisch relevant?** Für den Bootcamp **nein** – wir
nutzen feste IPs. Aber wenn dein ESP32 `mosquitto.local` als
Broker-Adresse akzeptieren soll (statt `192.168.1.50`),
müsstest du in der Firmware den mDNS-Resolver aktivieren.

## WLAN-AP-Positionierung im Schulungsraum

**Das ist die grösste praktische Stellschraube.**

```mermaid
graph TB
    AP1[AP Position 1<br/>gute Abdeckung]
    AP2[AP Position 2<br/>zu weit weg]
    ESP1[ESP32 an Tisch 1]
    ESP2[ESP32 an Tisch 5]
    ESP3[ESP32 am anderen Ende des Raums]

    AP1 -->|gut| ESP1
    AP1 -->|okay| ESP2
    AP2 -->|schwach| ESP3
    AP2 -.->|kein Empfang| ESP2
```

WLAN hat **begrenzte Reichweite**, besonders in Räumen mit
vielen Wänden. Im Schulungsraum:

- **Ein** AP pro ca. 8–10 Tische
- AP **nicht** in einer Ecke, sondern zentral
- 2.4 GHz-Spektrum: Kanäle 1, 6, 11 sind die einzigen **nicht
  überlappenden** – einer davon nutzen
- **WLAN-Spektrum-Analyse** auf dem Handy (Apps wie "WiFi
  Analyzer" für Android, "AirPort Utility" für iOS) zeigt
  überlastete Kanäle

## Was musst du verstehen?

1. **IP-Adressen im LAN** – Geräte im gleichen Subnetz
   (`192.168.1.0/24`) können direkt miteinander reden.
2. **WLAN-Reichweite** – der ESP32 sollte **-60 dBm oder
   besser** haben. Schwächer heisst instabile Verbindung.
3. **Kanal-Wahl** – 1, 6 oder 11 auf 2.4 GHz; Kanal 6 ist im
   Schulungsraum oft am ruhigsten.
4. **Default-Route** – `192.168.1.1` ist der Router, ohne den
   kommt das Gerät nicht ins Internet (für den Bootcamp egal,
   aber wissen schadet nicht).
5. **DHCP-Vergabe** – funktioniert, aber für **statische
   Geräte** (Broker, Backend) lieber eine feste IP vergeben.

## Werkzeuge

### Vom Laptop aus

```bash
# Welche IP habe ich?
ip a                              # Linux
ipconfig getifaddr en0            # macOS
ipconfig                          # Windows

# Kann ich den Broker erreichen?
ping 192.168.1.50                 # 5–10 Pakete, dann Ctrl+C
curl http://192.168.1.51:8080/health   # HTTP-Health-Check des Backends

# Welche Geräte sind im LAN?
arp -a                            # Zeigt IP↔MAC-Tabelle
```

### Auf der Debian-Box

```bash
# Welche IP hat die VM?
ip a

# Welche Route nach aussen?
ip route

# Kann ich den Router erreichen?
ping 192.168.1.1

# Kann ich den Broker im LAN finden?
nmap -p 1883 192.168.1.0/24     # dauert ~10 s, scannt das ganze Subnetz
```

## Häufige Fehler

1. **Broker nicht erreichbar** → IP-Adresse prüfen, `ping`,
   ist die VM gestartet? Firewall? Häufig: VM hat DHCP-IP
   bekommen (z. B. `192.168.1.123`), nicht die erwartete
   statische (`192.168.1.50`).
2. **WLAN-Roaming macht Ärger** – ESP32 wechselt zwischen
   zwei APs, verliert kurz die Verbindung. Lösung: an einem
   Tisch bleibt ein ESP32 an einem AP; nicht ständig bewegen.
3. **2.4 GHz überlastet** – Nachbars-WLAN stört. Lösung: Kanal
   wechseln, oder auf Bandbreite 20 MHz beschränken (statt
   40 MHz) – geht weiter, aber stört weniger.
4. **"Mysterium"-Ausfälle** – der Router hat ein Limit
   gleichzeitiger Verbindungen (typisch 20–30 für Heimrouter).
   Bei 25 ESPs + Laptops kann es eng werden. Lösung: Wenn der
   Trainer-Stack "geht und dann nicht mehr geht" – Router hat
   sich verschluckt.

## Was als nächstes

Im Hands-on danach:

- [Hands-on: Netzwerk vorbereiten](hands-on-netzwerk.md) –
  WLAN-Check, IP-Vergabe, Stabilität
- [Hands-on: Broker aufsetzen](hands-on-broker.md) – Mosquitto
  auf der VM, erstes MQTT-Publish beobachten

## Weiterführend

- [Hands-on: Netzwerk vorbereiten](hands-on-netzwerk.md) – der
  nächste praktische Schritt
- [Architektur](../projekt/architektur.md) – wo der Broker in
  der 4-Schichten-Architektur sitzt
- **CIDR-Subnetz-Rechner:** <https://www.subnet-calculator.com/>
- **2.4 GHz Kanal-Übersicht:** <https://en.wikipedia.org/wiki/List_of_WLAN_channels>