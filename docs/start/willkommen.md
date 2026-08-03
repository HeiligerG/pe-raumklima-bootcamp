# Willkommen

## Hallo und herzlich willkommen!

Schön, dass du da bist. In den nächsten fünf Tagen baust du die
**Plattform**, auf der die Applikationsentwickler ihre
Raumklima-Web-App aufsetzen. Konkret heisst das: ESP32-Boards
flashen, Sensoren verkabeln, MQTT-Broker konfigurieren, das
Backend betreiben und am Ende eine Live-Demo mit den AE-Teams
hinkriegen.

???+ info "Das erwartet dich"
    - Du arbeitest mit echter Hardware (ESP32 + Sensoren)
    - Du lernst MQTT, Docker, PostgreSQL und Proxmox kennen
    - Du arbeitest eng mit den AE-Teams zusammen (Schnittstellen klären, live integrieren)
    - Du bekommst Hilfe von Trainern, wenn du nicht weiterkommst
    - Es gibt keine dummen Fragen

## Was du brauchst

- :material-laptop: Einen Laptop (Windows, macOS oder Linux)
- :material-chip: Ein ESP32-Board mit Sensoren (wird vom Trainer verteilt)
- :material-usb: USB-Kabel (Micro-USB oder USB-C, je nach Board)
- :material-headphones: Kopfhörer (für Pair-Programming und Videos)
- :material-notebook-outline: Etwas zum Notizen machen
- :material-coffee: Gute Laune und Neugier
- :material-microsoft-visual-studio-code: VS Code
- :material-git: Git

## Was du nicht brauchst

- :material-close: Spezielle Software-Lizenzen
- :material-close: Cloud-Konto oder eigener Server – die Infrastruktur läuft auf dem Proxmox-Server im Schulungsraum
- :material-close: Eigene Sensoren – Boards werden gestellt

## Theorie-Schwerpunkt

Wir wissen aus Erfahrung, dass Theorie oft die grössere Hürde ist
als Hands-on. Deshalb ist die Doku bewusst **konkret und
SuvaSense-spezifisch** aufgebaut:

!!! quote "Statt abstrakter Theorie"
    ❌ "MQTT ist ein leichtgewichtiges Publish-Subscribe-Protokoll, das auf TCP aufsetzt."

    ✅ "Wir publishen Sensordaten auf `suva/<serial>/data` mit QoS 1. QoS 1 heisst: die Message kommt mindestens einmal an – auch wenn das WLAN kurz aussetzt."

Du lernst MQTT also **am konkreten Beispiel** SuvaSense, nicht
als allgemeine Theorie. Wenn du die Theorie dahinter später
vertiefen willst, findest du am Ende jeder Theorie-Seite
Links zum Weiterlesen.

## Die Trainer

Deine Trainer begleiten dich durch die ganze Woche. Sie stehen
für Fragen bereit, geben Inputs und helfen, wenn du nicht
weiterkommst. Besonders beim **Debugging** (warum zeigt der
Sensor keine Daten? warum kommt die Message nicht im Backend
an?) ist ihre Erfahrung wertvoll.

!!! tip "Frag-Hierarchie"
    1. **Selbst** – Logs lesen, `docker logs`, `mosquitto_sub`, Devtools
    2. **Team** – Mit-PE diskutieren, Mit-PE debuggen
    3. **Trainer** – bei Konzept-Fragen, wenn das Debugging feststeckt

## Nächste Schritte

1. [Arbeitsweise](arbeitsweise.md) lesen – wie läuft das Bootcamp ab?
2. [Setup & Tools](setup.md) durchführen – Arbeitsumgebung einrichten
3. [Git Basics](git-basics.md) lernen – Code versionieren
4. Ab zu [Tag 1](../tag-1/index.md)!