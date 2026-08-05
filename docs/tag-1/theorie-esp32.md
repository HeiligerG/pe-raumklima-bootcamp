# Theorie: ESP32

## Was ist der ESP32?

Der **ESP32** ist ein 32-Bit-Mikrocontroller von **Espressif** mit
integriertem WiFi und Bluetooth. Er ist das Gehirn des SuvaSense-
Boards: er liest die Sensoren aus und schickt die Messwerte per
MQTT an den Broker.

| Spec | Wert |
|---|---|
| CPU | 240 MHz, Dual-Core Xtensa LX6 |
| RAM | 520 KB |
| Flash | 4 MB (typisch) |
| WiFi | 802.11 b/g/n, 2.4 GHz |
| Bluetooth | 4.2 BR/EDR + BLE |
| Logik-Pegel | **3.3 V** |
| Stromversorgung | 5 V über USB, 3.3 V über Pin (max. 600 mA) |
| ADC | 12-bit, bis zu 18 Kanäle |
| GPIO | ca. 34 nutzbare Pins |

## Wie nutzen wir den ESP32 in SuvaSense?

Im SuvaSense-Projekt läuft die Firmware `SuvaSense/Firmware/SuvaSense_Firmware/`
auf einem **ESP32 DevKitC v4**. Das Board hat drei Sensoren am
**I2C-Bus**:

```
ESP32 DevKitC v4
├── SDA (GPIO 21) ──┬── BME680 (T/H/P/Gas)        I2C-Adresse 0x77
├── SCL (GPIO 22) ──┼── MPU6050 (Beschleunigung)   I2C-Adresse 0x68
│                   └── VEML7700 (Licht)         I2C-Adresse 0x10
├── GPIO 2  ──────────── Onboard-LED
└── GPIO 5/4  ────────── WS2813 RGB-LEDs (2 Stück)
```

Die Firmware:

1. Initialisiert I2C, Sensoren, WiFi, MQTT
2. Liest alle 10 Sekunden die Sensoren aus
3. Baut ein JSON-Payload (siehe [MQTT-Vertrag](../projekt/mqtt-vertrag.md))
4. Publisht auf `suva/<serial>/data` mit QoS 1
5. Zeigt Status auf der RGB-LED (grün = online, blau = publishing, rot = offline)

Die **Seriennummer** wird beim Flashen einmalig in den NVS-Speicher
geschrieben (z. B. `SN12345`) und identifiziert den Sensor weltweit
eindeutig.

## Was musst du verstehen?

1. **3.3 V Logik-Pegel** – die Sensoren sind 3.3 V-tolerant. **Achtung:**
   ein 5 V Arduino-Sensor würde den ESP32 töten. Im Zweifelsfall:
   Datenblatt prüfen.
2. **I2C-Bus** – alle drei Sensoren teilen sich 2 Drähte (SDA, SCL).
   Jeder Sensor hat eine eindeutige 7-Bit-Adresse. Kollisionen
   werden über diese Adressen vermieden.
3. **WiFi 2.4 GHz** – der ESP32 funkt **nur** auf 2.4 GHz. 5 GHz
   geht nicht. Beim WLAN-AP-Setup darauf achten.
4. **NVS (Non-Volatile Storage)** – Konfigurationswerte (Seriennummer,
   Broker-URL, WLAN-Passwort) überleben Reboots. Sie werden mit
   `Preferences`-API gelesen/geschrieben.
5. **MQTT-Publish-Intervall** ist 10 Sekunden. Schneller wäre
   möglich, erzeugt aber Last im Broker und in Postgres.

## Häufige Fehler

1. **Sensor wird nicht erkannt** → I2C-Adresse prüfen (oft 0x77
   statt 0x76 beim BME680, je nach Modul), Kabel prüfen, Pull-Ups
   prüfen. Diagnose: ein I2C-Scanner-Sketch listet alle
   erkannten Adressen.
2. **WiFi verbindet sich nicht** → Ist das Netz auf 2.4 GHz?
   Passwort korrekt? SSID unsichtbar (geht, aber das Board kennt
   es nicht automatisch)? Manchmal hilft: einmalig von Hand mit
   dem Handy verbinden und vergleichen.
3. **Serial Monitor zeigt Hieroglyphen** → Baud-Rate stimmt
   nicht. **115200** ist der Standard für SuvaSense.
4. **MQTT-Publish geht raus, kommt aber nicht im Backend an** →
   Broker-URL prüfen (`tcp://<laptop-ip>:1883` aus Sicht des ESP).
   Wenn der Broker auf einer VM läuft: IP der VM im LAN ermitteln,
   nicht `localhost`.

## Wie es im Code aussieht (Auszug)

```cpp
// Vereinfacht aus SuvaSense/Firmware/SuvaSense_Firmware/sys_payload.cpp
StaticJsonDocument<512> doc;
JsonObject bme = doc.createNestedObject("bme680");
bme["temp"]  = 23.4;
bme["hum"]   = 51.0;
bme["press"] = 1013.2;
bme["gas"]   = 145.6;

char buf[512];
size_t n = serializeJson(doc, buf, sizeof(buf));

mqtt.publish("suva/SN12345/data", buf, n, false);
```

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