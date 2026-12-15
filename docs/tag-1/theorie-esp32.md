# Theorie: ESP32

## Was ist der ESP32?

Der **ESP32** ist ein 32-Bit-Mikrocontroller von **Espressif** mit
integriertem WiFi und Bluetooth. Er ist das Gehirn des SuvaSense-
Boards: er liest die Sensoren aus und schickt die Messwerte per
MQTT an den Broker.

Die Tabelle beschreibt den **klassischen ESP32**, nicht jede Variante. Tatsächliches bereitgestelltes Board mit Trainer abgleichen.

| Spec | Typischer klassischer ESP32 |
|---|---|
| CPU | 240 MHz, Dual-Core Xtensa LX6 |
| RAM | 520 KB |
| Flash | 4 MB (typisch) |
| WiFi | 802.11 b/g/n, 2.4 GHz |
| Bluetooth | 4.2 BR/EDR + BLE |
| Logik-Pegel | **3.3 V** |
| Stromversorgung | Vorbereitetes Board über USB; Pinversorgung nur nach Boarddatenblatt |
| ADC | 12-bit, bis zu 18 Kanäle |
| GPIO | Chip-/Boardabhängig; reservierte, Input-only- und Bootpins beachten |

## Wie nutzen wir den ESP32 in SuvaSense?

Die Firmware liegt unter `SuvaSense/Firmware/SuvaSense_Firmware/`. Die folgende **Beispielskizze** zeigt den I2C-Bus eines klassischen DevKit-Aufbaus; tatsächliches Board/Pinmapping mit Trainer prüfen. Sie ist keine Aufforderung zum Umverdrahten:

```text
ESP32 DevKitC v4
├── SDA (GPIO 21) ──┬── BME680 (T/H/P/Gas)        I2C-Adresse 0x77
├── SCL (GPIO 22) ──┼── MPU6050 (Beschleunigung)   I2C-Adresse 0x68
│                   └── VEML7700 (Licht)         I2C-Adresse 0x10
└── LED-Anschluss ────── 2 RGB-LEDs; Firmware nutzt Boardalias D2
```

Die Firmware:

1. Initialisiert I2C, Sensoren, WiFi, MQTT
2. Liest aktivierte, initialisierte Sensoren im konfigurierten Intervall aus (Standard 10000 ms)
3. Baut ein JSON-Payload (siehe [MQTT-Vertrag](../projekt/mqtt-vertrag.md))
4. Publiziert auf `suva/<serial>/data` mit PubSubClient, im aktuellen Publishpfad **QoS 0**, nicht retained
5. Zeigt Betriebsereignisse über LEDs; den tatsächlichen Datenempfang prüfst du mit einem Subscriber, nicht allein an einer Farbe

Die **Seriennummer** wird bei der Factory-Vorbereitung im NVS-Speicher gesetzt. Du liest die bestehende Kennung ab; sie muss im Kurs eindeutig sein. `set_serial` gehört zum Factory-Zustand, nicht zur normalen Netzkonfiguration. Nicht selbst neu zuordnen.

## Was musst du verstehen?

1. **3.3 V Logik-Pegel** – die Sensoren sind 3.3 V-tolerant. **Achtung:**
   falsche Spannungen können Hardware beschädigen. Im Zweifelsfall:
   Trainer und Datenblatt prüfen, nichts umverdrahten.
2. **I2C-Bus** – alle drei Sensoren teilen sich 2 Drähte (SDA, SCL).
   Jeder Sensor hat eine eindeutige 7-Bit-Adresse. Kollisionen
   werden über diese Adressen vermieden.
3. **WiFi 2.4 GHz** – der ESP32 funkt **nur** auf 2.4 GHz. 5 GHz
   geht nicht. Beim WLAN-AP-Setup darauf achten.
4. **NVS (Non-Volatile Storage)** – Konfigurationswerte (Seriennummer,
   Brokerhost, WLAN-Passwort) überleben Reboots. Sie werden mit
   `Preferences`-API gelesen/geschrieben.
5. **MQTT-Publish-Intervall** ist konfigurierbar, Standard 10 Sekunden. Lies den tatsächlichen Wert aus. Brokerpersistenz und Backend-QoS 1 bedeuten keinen garantierten Nachtransport während eines Ausfalls.

## Häufige Fehler

1. **Sensor wird nicht erkannt** → I2C-Adresse prüfen (oft 0x77
   statt 0x76 beim BME680, je nach Modul), Kabel prüfen, Pull-Ups
   prüfen lassen. Im Kurs nutzt du unter Anleitung den vorhandenen Firmware-Selbsttest; Scanner-Sketch/Flashen und Reparatur bleiben Traineraufgaben.
2. **WiFi verbindet sich nicht** → Ist das Netz auf 2.4 GHz?
   Passwort korrekt? SSID unsichtbar (geht, aber das Board kennt
   es nicht automatisch)? Manchmal hilft: einmalig von Hand mit
   dem Handy verbinden und vergleichen.
3. **Serial Monitor zeigt Hieroglyphen** → Baud-Rate stimmt
   nicht. **115200** ist der Standard für SuvaSense.
4. **MQTT-Publish geht raus, kommt aber nicht im Backend an** →
   Brokerhost und Port getrennt prüfen: Host ist die erreichbare **VM-Adresse ohne `tcp://` und ohne Port**, Port `1883`. `localhost` wäre der ESP selbst. [Konfiguration Schritt für Schritt](../tag-2/hands-on-netzwerk.md).

## Wie es im Code aussieht (Auszug)

```cpp
// Aus sys_mqtt.cpp: _broker ist nur Host/IP, _port die Portnummer.
_mqtt.setServer(_broker.c_str(), _port);
// Im Publishpfad: PubSubClient publiziert hier mit QoS 0.
return _mqtt.publish(topic.c_str(), payload.c_str());
```

`D2` ist ein Boardalias, nicht pauschal GPIO 2 oder GPIO 5/4. Die konkrete Zuordnung und Stromversorgung klärt die Hardwarebetreuung am tatsächlichen Board.

Die volle Firmware findest du im Schwester-Repo unter
`SuvaSense/Firmware/SuvaSense_Firmware/`. Sie ist **bereits
geflasht** auf den Sensoren, die der Trainer dir gibt – du musst
nichts selbst flashen. Falls du trotzdem den Quellcode lesen oder
lokal kompilieren willst, ist der Link unten.

## Weiterführend

- **ESP32-Datenblatt** (englisch, offiziell):
  <https://www.espressif.com/sites/default/files/documentation/esp32_datasheet_en.pdf>
- **SuvaSense-Firmware-Architektur** im Schwester-Repo:
  `SuvaSense/Firmware/SuvaSense_Firmware/ARCHITECTURE.md`
- **ESP32 Pinout-Referenz** (sehr gute Grafik):
  <https://randomnerdtutorials.com/esp32-pinout-reference-gpios/>
