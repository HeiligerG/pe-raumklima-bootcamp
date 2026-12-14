# Sensoren (Detail-Referenz)

Diese Seite ist die **technische Referenz** für die drei Sensoren
am SuvaSense-Board. Für den Input-Block am Tag 2 (kürzer, mit
Schwerpunkt auf Hands-on-Vorbereitung) siehe
[Theorie: Sensoren](../tag-2/theorie-sensoren.md).

## I2C-Bus (Grundlage)

Alle drei Sensoren hängen am gleichen **I2C-Bus** (2 Drähte). Die folgende Skizze zeigt die **typische klassische ESP32-Belegung** SDA GPIO 21 / SCL GPIO 22, keine Verdrahtungsanweisung für jedes Board. Tatsächliches vorbereitetes Board und Pinmapping mit Trainer bestätigen; nichts umstecken.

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

- I2C kennt u. a. Standard Mode (100 kHz) und Fast Mode (400 kHz); tatsächliche Taktung und zulässige Grenzen hängen von Geräten/Leitungen ab
- Pull-Ups auf SDA/SCL nötig (in der Regel auf dem Sensor-Breakout
  vorhanden; sonst externe 4.7 kΩ)
- Leitungen kurz halten; zulässige Länge hängt auch von Kapazität, Takt und Pull-Ups ab
- Bei I2C-Problemen: erst die Adresse prüfen, dann Kabel, dann
  Pull-Ups, dann Stromversorgung

## BME680 – Temperatur, Feuchte, Druck, Gas

### Was er misst

Die folgenden Datenblattwerte dienen der Orientierung zum BME680, nicht als Kalibrierungsnachweis eures fertig aufgebauten Geräts. Eigenerwärmung, Einbau und tatsächliche Betriebsbedingungen beeinflussen Messwerte.

| Grösse | Einheit | Genauigkeit | Range |
|---|---|---|---|
| Temperatur | °C | ±1.0 °C (0–65 °C) | -40 bis +85 °C |
| Luftfeuchtigkeit | % rF | ±3 % (20–80 %) | 0–100 % |
| Druck | hPa | ±1 hPa | 300–1100 hPa |
| Gas-Widerstand | kΩ | Keine direkte Konzentrationsgenauigkeit | Abhängig von Mess-/Heizbedingungen und Gasmischung |

Der **Gas-Widerstand** reagiert auf Gasgemische und Umgebungsbedingungen. Er ist keine direkte VOC-Konzentration und **kein gemessener CO₂-ppm-Wert**. Ohne passende Kalibrierung/Methodik lässt sich daraus weder «gesunde Luft» noch ein einfacher Vergleich «heute besser» ableiten. Im Bootcamp zeigt die App Temperatur/Feuchte und den Temperaturstatus nach [R1](../zusammenarbeit.md#fachlicher-rahmen-r1-nur-einordnung-fur-pe).

### I2C-Adresse

- **Im gelesenen Firmware-Selbsttest:** `0x77`; manche Module haben `0x76`. Bei Abweichung Board/Datenblatt mit Trainer prüfen, vorhandenen Selbsttest nutzen. Scanner-Sketch/Flashen ist keine zusätzliche Pflicht.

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
| Beschleunigung (3-Achsen) | Skalierung der verwendeten Bibliothek prüfen (häufig g) | Hardware konfigurierbar | ADC 16-bit |
| Drehrate (3-Achsen) | °/s gemäss Bibliothek | Hardware konfigurierbar | ADC 16-bit |
| Winkel (3-Achsen, berechnet) | ° gemäss Bibliothek | Berechneter Wert | Keine einfache ADC-Auflösungszusage |

Der Chip besitzt einen **Digital Motion Processor (DMP)**. Der gelesene SuvaSense-Treiber verwendet jedoch **TinyMPU6050** mit `Execute()` und `GetAngX/Y/Z()`; daraus darf keine aktive DMP-Nutzung abgeleitet werden. Der Payload übernimmt `GetAccX/Y/Z()` ohne sichtbare Umrechnung nach m/s². Deshalb Beschleunigungswerte nicht ungeprüft als SI-Werte beschriften. Für das Raumklima-MVP sind Temperatur und Feuchte massgeblich.

### I2C-Adresse

- **Default:** `0x68` (manche Module jumpern auf `0x69`)

### Datenfelder im SuvaSense-JSON

| MQTT-Feld | DB-Spalte | Beschreibung |
|---|---|---|
| `mpu6050.acc.x/y/z` | `acc_x/y/z` | Bibliothekswerte, Einheit/Skalierung vor Verwendung prüfen |
| `mpu6050.gyro.x/y/z` | `gyro_x/y/z` | Drehrate in °/s |
| `mpu6050.ang.x/y/z` | `ang_x/y/z` | Berechneter Winkel in ° |

## VEML7700 – Lichtsensor

### Was er misst

| Grösse | Einheit | Range | Auflösung |
|---|---|---|---|
| Umgebungslicht (ALS) | Lux | Einstellungs-/Bibliotheksabhängig, nicht pauschal 120 000 Lux im aktuellen Modus | ADC 16-bit |
| Weiss-Kanal (raw) | – | 0–65 535 | 16-bit |

Der **Lux-Wert** beschreibt Beleuchtungsstärke. Der **Weiss-Kanal** liefert einen zusätzlichen Rohwert; daraus allein ergibt sich keine sichere Klassifikation verschiedener Lichtquellen. Die gelesene Firmware setzt Gain 1 und Integrationszeit 100 ms; Messbereich/Auflösung hängen von Einstellung und Bibliothek ab. Für das Raumklima-MVP ist diese Messgrösse optional.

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

Systemtelemetrie ist in der Firmware konfigurierbar (`sys_telem`). Das Backend schreibt eine Systemzeile nur bei vorhandenem Objekt; `rssi` ist optional. Die Felder helfen beim Debugging, ihr Fehlen beweist aber nicht automatisch einen Defekt.

## Sampling-Rate

Das konfigurierte Publishintervall beträgt standardmässig **10 Sekunden**. Das ist ein
Kompromiss:

- **Schneller** (1 s) → feinere Auflösung, aber Last auf
  Broker und DB
- **Langsamer** (60 s) → weniger Last, aber langsame Reaktion
  auf Veränderungen

Die Rate ist in der Firmware als `publish_interval` konfigurierbar
(Standard: 10000 ms = 10 s).

## Häufige Fehler beim Sensor-Setup

1. **Falsche I2C-Adresse** – BME680 manchmal auf 0x76 statt 0x77.
   Mit Trainer den vorhandenen Firmware-Selbsttest nutzen; ein Scanner-Sketch/Flashen ist kein PE-Pflichtschritt.
2. **Pull-Ups fehlen oder passen nicht** – mögliche Symptome sind sporadische Lesefehler/NACK. Widerstände, Spannung und Schaltung durch Hardwarebetreuung prüfen lassen; nicht am eingeschalteten Board ändern/löten.
3. **Stromversorgung zu schwach** – USB-Hub ohne eigene
   Stromversorgung kann bei allen drei Sensoren gleichzeitig
   ausfallen. ESP32 direkt an Laptop-USB anschliessen, nicht
   über Hub.
4. **VEML7700 misst 0 Lux** – Abdunklung, Ausrichtung, Initialisierung und Datenpfad prüfen; nicht aus dem Einzelwert eine bestimmte Ursache behaupten.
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
