# Theorie: Netzwerk

## Ziel

Du erklärst, wie Laptop und Sensor die Debian-VM erreichen und warum eine richtige IP allein noch keinen MQTT-Empfang beweist. Der Input ist Teil des 45-Minuten-Sensor-/Netzblocks; danach trägst du eure echten Netzangaben ein.

## IP, Präfix und Gateway am Beispiel

**Reines Rechenbeispiel, keine Kursadressvergabe:** `192.168.1.50/24`. `/24` entspricht `255.255.255.0`: die ersten 24 Bits bezeichnen das Netz. In diesem Beispiel ist `192.168.1.0` Netzadresse, `.255` Broadcast und `.1` bis `.254` sind mögliche Hostadressen. Der Router könnte `.1` sein, muss es aber nicht. Über das **Gateway** erreicht ein Gerät andere Netze; **DNS** übersetzt Namen in Adressen.

| Gerät/Funktion im Hauptpfad | Tatsächlicher Stand |
|---|---|
| Physischer Server | Hostverantwortung beim Trainer; keine ungeprüfte Zugangsadresse annehmen |
| Debian-VM | Eine bestätigte Adresse für veröffentlichte Broker-/API-Ports |
| Sensor | Eigenes WLAN-/DHCP-Ziel, Route zur VM erforderlich |
| Laptop | Eigene Adresse; Browser/SSH verbinden zur VM |
| `mosquitto`, `postgres` | Docker-Service-Namen innerhalb des Compose-Netzes, nicht automatisch Laptop-DNS |

Trage eure Werte in [Umgebung](../vorlagen.md#arbeitsnachweis-und-umgebung) ein. Es sind nicht zwei separate Debian-Boxen für Broker und Backend nötig.

## DHCP und dauerhafte Zieladressen

**DHCP** teilt Adressen automatisch zu. Ein Lease kann erneuert werden; dieselbe Adresse ist nicht ohne Zusage garantiert. Für Broker/API wird deshalb eine **zugewiesene Adresse oder DHCP-Reservierung** mit Trainer bestätigt. Falls eine manuelle VM-Konfiguration nötig ist, nur mit tatsächlichem Interface und zuständigem Netzwerkdienst vorgehen. Keine Datei für ein vermutetes `eth0`, keine NetworkManager-Abschaltung.

Container-Service-Namen werden im Compose-Netz aufgelöst. Das ist nicht mDNS. Ein `mosquitto.local` entsteht nicht automatisch durch Start des Brokers. Nutze nur einen nachweislich auflösbaren vereinbarten Hostnamen oder die bestätigte VM-Adresse.

## Port und Ausführungsort

| Aufrufer | Brokerziel |
|---|---|
| Tool auf der VM | `127.0.0.1`, Port 1883 |
| Sensor oder zweiter Laptop | Zugewiesene VM-Adresse, Port 1883 |
| Backendcontainer | `tcp://mosquitto:1883` |

`localhost` bezeichnet immer den aufrufenden Rechner/Container. `0.0.0.0` bedeutet «auf allen passenden Interfaces lauschen», ist aber keine entfernte Zieladresse. API nutzt HTTP 8080, pgAdmin 5050, DB 5432; vorhandenes Compose veröffentlicht auch DB und WebSocket 9001. Managementzugriffe beschränkt Trainer gezielt, nicht durch pauschales Öffnen aller Ports.

## WLAN und physischer Weg

```mermaid
graph LR
    E[ESP32 2.4 GHz] --> AP[Bestätigter Access Point]
    AP --> N[Schulungsnetz / Route]
    L[Laptop per WLAN oder Kabel] --> N
    N --> V[Debian-VM: veröffentlichter Port]
```

Der verwendete ESP32 benötigt 2.4 GHz. Laptop muss nicht dasselbe Band nutzen. Wände, Abstand, Interferenzen und Stromversorgung können stören. RSSI (negativer dBm-Wert, näher an 0 meist stärker) ist ein Hinweis, **kein universeller Stabilitätsbeweis**. Kanal-/AP-Planung hängt von realer Umgebung und Kanalbreite ab; Trainer betreut sie. Keine feste Anzahl Tische oder automatische Routergrenze behaupten.

Auch im gleichen Subnetz können WLAN-Clientisolation, Host-/Serverfirewall oder VM-Netzmodus Verbindungen verhindern. Darum tatsächlichen **TCP-Port** testen, nicht nur ping.

## Diagnose von innen nach aussen

1. **VM:** `ip -br address`, `ip route` und `cat /etc/resolv.conf` lesen; actual Interface nicht raten.
2. **VM:** Brokerzustand und Portbelegung prüfen; `ss` zeigt Listener, Tool-Pub/Sub beweist mehr.
3. **Laptop:** SSH zur VM und danach MQTT-Tooltest gegen dieselbe VM-Adresse. Ping kann gesperrt sein, obwohl TCP funktioniert.
4. **Sensor:** gespeicherten Host/Port, WLAN und tatsächlichen Empfang nachweisen.

Keine Subnetzscans als Pflicht und keine Firewallabschaltung. Wenn VM-Tooltest klappt, Laptop aber nicht: genaue Zieladresse, Port und Zeitpunkt an Trainer weitergeben. Bei Paket-/Imagezugriff zusätzlich DNS/Proxy prüfen. API wird erst Tag 3 Teil des Nachweises.

**Weiter:** [Netzwerk-Praxis](hands-on-netzwerk.md) → [Broker](hands-on-broker.md). Vertiefung: [CIDR-Rechner](https://www.subnet-calculator.com/), [Architektur](../projekt/architektur.md).
