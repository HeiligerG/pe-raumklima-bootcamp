# Sensoren (Detail-Referenz)

Diese Seite ist die **technische Referenz** für die drei Sensoren
am SuvaSense-Board. Für den Input-Block am Tag 2 (kürzer, mit
Schwerpunkt auf Hands-on-Vorbereitung) siehe
[Theorie: Sensoren](../tag-2/theorie-sensoren.md).

## I2C-Bus (Grundlage)

Alle drei Sensoren hängen am gleichen **I2C-Bus** (2 Drähte):
**SDA** (GPIO 21) und **SCL** (GPIO 22) auf dem ESP32 DevKitC v4.

```mermaid
graph LR
    ESP[ESP32<br/>SDA=GPIO21<br/>SCL=GPIO22] --- SDA[SDA-Leitung]
    ESP --- SCL[SCL-Leitung]
    SDA --- BME[BME680<br/>0x77]
    SDA --- MPU[MPU6050<br/>0x68]
    SDA --- VEML[VEML7700<br/>0x10]
    SCL --- BME
    SCL --- MPU
    SCL --- VEML
```

Jeder Sensor hat eine eindeutige **7-Bit-I2C-Adresse**. So weiss
der Master (ESP32), mit welchem Sensor er spricht. Kollisionen
sind möglich, wenn zwei Sensoren die gleiche Adresse hätten –
bei SuvaSense ist das nicht der Fall.

**Wichtige I2C-Regeln:**

- Maximal **400 kHz** Clock-Rate (Standard, **Fast Mode**)
- Pull-Ups auf SDA/SCL nötig (in der Regel auf dem Sensor-Breakout
  vorhanden; sonst externe 4.7 kΩ)
- Leitungen so kurz wie möglich (< 30 cm)
- Bei I2C-Problemen: erst die Adresse prüfen, dann Kabel, dann
  Pull-Ups, dann Stromversorgung

## BME680 – Temperatur, Feuchte, Druck, Gas

### Was er misst

| Grösse | Einheit | Genauigkeit | Range |
|---|---|---|---|
| Temperatur | °C | ±1.0 °C (0–65 °C) | -40 bis +85 °C |
| Luftfeuchtigkeit | % rF | ±3 % (20–80 %) | 0–100 % |
| Druck | hPa | ±1 hPa | 300–1100 hPa |
| Gas-Widerstand | kOhm | relativ (nicht absolut) | 0–500 kΩ |

Der **Gas-Widerstand** ist ein Mass für flüchtige organische
Verbindungen (VOCs) in der Luft – er ist nicht absolut, sondern
zeigt **Veränderungen** an. Heute "frischer" als gestern = besser.

### I2C-Adresse

- **Default:** `0x77` (manche Module haben `0x76` – Datenblatt
  prüfen, oder mit einem I2C-Scanner-Sketch ermitteln)

### Datenfelder im SuvaSense-JSON

| MQTT-Feld | DB-Spalte | Beschreibung |
|---|---|---|
| `bme680.temp` | `temp_c` | Temperatur in °C |
| `bme680.hum` | `hum_pct` | Relative Feuchte in % |
| `bme680.press` | `press_hpa` | Luftdruck in hPa |
| `bme680.gas` | `gas_kohm` | Gas-Widerstand in kΩ |

## MPU6050 – Beschleunigung + Gyroskop

### Was er misst

| Grösse | Einheit | Range | Auflösung |
|---|---|---|---|
| Beschleunigung (3-Achsen) | m/s² | ±19.6 m/s² (default ±9.8) | 16-bit |
| Drehrate (3-Achsen) | °/s | ±2000 °/s (default ±500) | 16-bit |
| Winkel (3-Achsen, intern berechnet) | ° | berechnet via DMP | 16-bit |

Das MPU6050 hat einen **Digital Motion Processor (DMP)** an Bord,
der direkt auf dem Chip aus den Sensordaten Lagewinkel berechnet.

### I2C-Adresse

- **Default:** `0x68` (manche Module jumpern auf `0x69`)

### Datenfelder im SuvaSense-JSON

| MQTT-Feld | DB-Spalte | Beschreibung |
|---|---|---|
| `mpu6050.acc.x/y/z` | `acc_x/y/z` | Beschleunigung in m/s² |
| `mpu6050.gyro.x/y/z` | `gyro_x/y/z` | Drehrate in °/s |
| `mpu6050.ang.x/y/z` | `ang_x/y/z` | Berechneter Winkel in ° |

## VEML7700 – Lichtsensor

### Was er misst

| Grösse | Einheit | Range | Auflösung |
|---|---|---|---|
| Umgebungslicht (ALS) | Lux | 0–120 000 Lux | 16-bit |
| Weiss-Kanal (raw) | – | 0–65 535 | 16-bit |

Der **Lux-Wert** ist das eigentliche Ergebnis. Der **Weiss-Kanal**
ist ein Rohwert, den man nutzen kann, um zwischen
verschiedenen Lichtquellen (Glühbirne vs. LED) zu unterscheiden –
für den Bootcamp-Zweck reicht Lux.

### I2C-Adresse

- **Default:** `0x10`

### Datenfelder im SuvaSense-JSON

| MQTT-Feld | DB-Spalte | Beschreibung |
|---|---|---|
| `veml7700.lux` | `lux` | Umgebungslicht in Lux |
| `veml7700.white` | `white_raw` | Weiss-Kanal Rohwert |

## System-Felder (kein Sensor, ESP32 intern)

Zusätzlich zu den Sensoren liefert der ESP32 **System-Telemetrie**:

| MQTT-Feld | DB-Spalte | Beschreibung |
|---|---|---|
| `system.uptime` | `device_uptime_s` | Sekunden seit Boot |
| `system.cpu_temp` | `cpu_temp_c` | Interne ESP32-CPU-Temperatur |
| `system.free_heap` | `free_heap_bytes` | Freier RAM in Bytes |
| `system.rssi` | `rssi_dbm` | WLAN-Signalstärke in dBm (negativ, näher an 0 = besser) |

Diese Felder sind **immer** im Payload und werden **immer** in
die DB geschrieben. Sie helfen beim Debugging: "Warum kommen
keine Sensor-Werte mehr?" → vielleicht ist `free_heap` auf 0.

## Sampling-Rate

Alle Sensoren werden **alle 10 Sekunden** ausgelesen. Das ist ein
Kompromiss:

- **Schneller** (1 s) → feinere Auflösung, aber Last auf
  Broker und DB
- **Langsamer** (60 s) → weniger Last, aber langsame Reaktion
  auf Veränderungen

Die Rate ist in der Firmware als `publish_interval` konfigurierbar
(Standard: 10000 ms = 10 s).

## Häufige Fehler beim Sensor-Setup

1. **Falsche I2C-Adresse** – BME680 manchmal auf 0x76 statt 0x77.
   I2C-Scanner-Sketch laufen lassen, bevor du den Sensor im
   Code ansprichst.
2. **Pull-Ups vergessen** – Symptom: sporadische Lesefehler,
   "NACK on read". 4.7 kΩ zwischen SDA/SCL und 3.3 V lösen
   das Problem.
3. **Stromversorgung zu schwach** – USB-Hub ohne eigene
   Stromversorgung kann bei allen drei Sensoren gleichzeitig
   ausfallen. ESP32 direkt an Laptop-USB anschliessen, nicht
   über Hub.
4. **VEML7700 misst 0 Lux** – entweder komplett dunkel (Räume
   ohne Fenster testen) oder Sensor sitzt verkehrt herum.
5. **MPU6050 meldet sich mit 0x68 statt 0x69** – manche
   Module haben einen Lötjumper für die Adresse. Standard ist
   0x68.

## Weiterführend

- **BME680-Datenblatt** (Bosch):
  <https://www.bosch-sensortec.com/products/environmental-sensors/gas-sensors/bme680/>
- **MPU6050-Datenblatt** (InvenSense/TDK):
  <https://invensense.tdk.com/products/motion-tracking/6-axis/mpu-6050/>
- **VEML7700-Datenblatt** (Vishay):
  <https://www.vishay.com/en/product/84281/>
- **I2C-Tutorial** (sehr gut, deutsch):
  <https://www.digikey.ch/de/articles/how-to-use-i2c-bus-communication-protocol>