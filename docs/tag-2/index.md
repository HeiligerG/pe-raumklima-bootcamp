# Tag 2 – 07. August

## :material-target: Tagesziel

Am Ende des Tages ist der **MQTT-Broker live** im Schulungs-LAN
erreichbar, und der **Datenvertrag zwischen PE-Plattform und
AE-Web-App** ist gemeinsam fixiert. Die Sensoren publishen
reale Messwerte, die AE-Apps morgen darauf zugreifen.

## :material-clock-outline: Ablauf

| Zeit | Phase | Inhalt |
|------|-------|--------|
| 08:00–08:15 | :material-weather-sunny: Daily | Stand-up im Team |
| 08:15–09:00 | :material-book-open-outline: Input: Sensoren | BME680, MPU6050, VEML7700 – I2C, Adressen, Verkabelung |
| 09:00–10:00 | :material-hammer-wrench: Hands-on: Netzwerk | WLAN-Stabilität, RSSI prüfen |
| 10:00–10:15 | :material-coffee: Pause | |
| 10:15–10:30 | :material-book-open-outline: Input: MQTT | Was ist MQTT, Topics, QoS, Werkzeuge |
| 10:30–10:45 | :material-book-open-outline: Input: Netzwerk | IP-Adressen, Subnet, DHCP im Schulungsraum |
| 10:45–12:00 | :material-hammer-wrench: Hands-on: Broker | Mosquitto installieren, konfigurieren, starten |
| 12:00–13:00 | :material-food: Mittag | |
| **13:00–15:00** | **:material-handshake: Schnittstellen klären** | **Joint-Session mit AE-Teams: Topic-Format, Payload, REST-API, Auth** |
| 15:15–16:00 | :material-clipboard-check-outline: Checkpoint | Tagesabschluss, was läuft, was nicht |

!!! warning "Wichtig: Joint-Session mit AE um 13:00"
    Von 13:00–15:00 ist eine **gemeinsame Session** mit den
    AE-Teams. Der **Datenvertrag** (Topic, Payload, REST-URL,
    Auth) wird hier **empirisch validiert** – eine reale
    Message fliegt durch den Stack.

    **Vorbereitung:** bis 13:00 sollte der Broker laufen
    und mindestens ein Sensor publishen, damit die AE-Apps
    etwas zum Anzeigen haben.

## :material-school: Was lernst du heute?

- Welche drei Sensoren am SuvaSense-Board hängen und wie sie
  technisch funktionieren (I2C, Adressen, Genauigkeit)
- Was MQTT ist und warum wir es statt HTTP nutzen
- Wie das Schulungs-LAN aufgebaut ist (IP-Adressen, DHCP,
  WLAN-Reichweite)
- Wie du einen Mosquitto-Broker auf einer Linux-VM installierst
  und konfigurierst
- Wie du mit `mosquitto_pub` und `mosquitto_sub` testest

## :material-hammer-wrench: Was baust du heute?

- Theorie: keine praktische Arbeit
- Hands-on: WLAN-Stabilität herstellen, Broker aufsetzen,
  Sensor-Messages beobachten
- Joint-Session: Datenvertrag mit AE fixieren

## :material-check-all: Definition of Done

- [ ] Theorie: Sensoren verstanden (welche 3, I2C-Adressen,
      was misst jeder)
- [ ] Theorie: MQTT verstanden (was ist Publish/Subscribe,
      was sind Topics, was bedeutet QoS)
- [ ] ESP32 ist im WLAN mit stabiler Verbindung
      (RSSI > -70 dBm, reconnect-count < 5 in den letzten
      10 Min)
- [ ] Mosquitto läuft auf der Debian-Box, Service `enabled`
- [ ] `mosquitto_sub` zeigt Messages von mindestens einem
      Sensor
- [ ] Datenvertrag mit AE-Teams ist **schriftlich** fixiert
      (Foto vom Whiteboard oder Markdown im Trainer-Ordner)

## :material-arrow-right: Weiter

- [Theorie: Sensoren](theorie-sensoren.md) – BME680, MPU6050, VEML7700
- [Theorie: MQTT](theorie-mqtt.md) – Protokoll, Topics, QoS
- [Theorie: Netzwerk](theorie-netzwerk.md) – IP, Subnet, DHCP
- [Hands-on: Netzwerk vorbereiten](hands-on-netzwerk.md) – WLAN-Stabilität
- [Hands-on: Broker aufsetzen](hands-on-broker.md) – Mosquitto
- [Schnittstellen klären](schnittstellen.md) – Joint-Session mit AE
- [Checkpoint Tag 2](checkpoint.md) – Tagesabschluss

## Voraussetzungen

- Debian-Box läuft (vom Trainer bereitgestellt)
- ESP32-Board vom Trainer mit Seriennummer versehen
- Theorie vor dem Hands-on gelesen (didaktisch wichtig)