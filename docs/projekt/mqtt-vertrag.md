# MQTT-Ingest-Vertrag (PE-Perspektive)

Dieser Vertrag definiert, **wie** der ESP32 seine Daten an das
SuvaSense-Backend schickt. Er ist das **Gegenstück** zum
entsprechenden Vertrag in der AE-Doku – beide Seiten müssen
exakt übereinstimmen.

## Topic-Schema

```
suva/<serial_number>/data
```

| Beispiel-Topic | Bedeutung |
|---|---|
| `suva/SN12345/data` | Sensor mit Seriennummer `SN12345`, sein Daten-Stream |
| `suva/SN67890/data` | Zweiter Sensor, eigener Stream |
| `suva/DEMO-001/data` | Demo-Sensor für die Live-Show |

**Konventionen:**

- Erste Topic-Stufe **immer** `suva` (Namespace)
- Zweite Stufe = **Seriennummer** (vom Trainer vergeben, im
  NVS-Speicher des ESP32 gespeichert)
- Dritte Stufe = exakt `data` – jede andere Endung wird vom
  Backend **ignoriert** (kein Match auf `suva/+/data`)

## QoS

**QoS 1** (at-least-once). Das Backend abonniert ebenfalls mit
QoS 1. Heisst: bei kurzzeitigem WLAN-Ausfall geht keine Message
verloren, sie wird beim Reconnect nachgeliefert.

**Warum nicht QoS 2?** QoS 2 garantiert exactly-once, ist aber
doppelt so viele Pakete (PUBREC/PUBREL/PUBCOMP-Handshake) und
für Sensordaten überdimensioniert. Doppelte Messages (QoS 1 kann
sie liefern) sind in der DB mit `ON CONFLICT DO NOTHING` abgefangen.

## Retain

`retained = false`. Wir wollen den **letzten** Wert nicht im
Broker "cached" haben – die Sensordaten sind flüchtig und
altern ohnehin nach 10 s.

## Payload-Format

Eine MQTT-Message ist **ein** JSON-Objekt. Pro MQTT-Publish wird
**ein** Push-Bundle in die DB geschrieben (gruppiert nach
MQTT-Message-Timestamp).

### Minimal (Pflicht im Bootcamp)

```json
{
  "bme680": {
    "temp":  23.4,
    "hum":   51,
    "press": 1013.2,
    "gas":   145.6
  }
}
```

Wenn das Board nur BME680 unterstützt, reicht das. Das Backend
schreibt dann eine Zeile pro Sensortyp, der in der Message
enthalten ist – in diesem Fall nur BME680.

### Vollständig (alle Sensoren)

```json
{
  "bme680": {
    "temp":  23.4,
    "hum":   51,
    "press": 1013.2,
    "gas":   145.6
  },
  "veml7700": {
    "lux":   245.3,
    "white": 198.7
  },
  "mpu6050": {
    "acc":  { "x": 0.12, "y": -0.03, "z":  9.81 },
    "gyro": { "x": 0.10, "y":  0.20, "z": -0.10 },
    "ang":  { "x": 1.5,  "y": -0.8,  "z":  0.3 }
  },
  "system": {
    "uptime":    120,
    "cpu_temp":   42.1,
    "free_heap":  215000,
    "rssi":      -55
  }
}
```

## Pflicht-Felder

| Top-Level-Feld | Pflicht? | Wird gespeichert als `sensor_type` |
|---|---|---|
| `bme680` | **ja** | `bme680` |
| `veml7700` | nein | `veml7700` |
| `mpu6050` | nein | `mpu6050` |
| `system` | optional (hilfreich für Online-Indikator) | `system` |

## Beispiel-Code (ESP32, Arduino)

```cpp
#include <PubSubClient.h>
#include <ArduinoJson.h>

const char* BROKER_HOST = "192.168.1.50";   // IP der Debian-Box vom Trainer
const int   BROKER_PORT = 1883;
const char* SERIAL      = "SN12345";

WiFiClient   wifi;
PubSubClient mqtt(wifi);
StaticJsonDocument<256> doc;

void publishMeasurement() {
  doc.clear();
  JsonObject bme = doc.createNestedObject("bme680");
  bme["temp"]  = 23.4;
  bme["hum"]   = 51;
  bme["press"] = 1013.2;
  bme["gas"]   = 145.6;

  char buf[256];
  size_t n = serializeJson(doc, buf, sizeof(buf));

  char topic[64];
  snprintf(topic, sizeof(topic), "suva/%s/data", SERIAL);
  mqtt.publish(topic, buf, n, false);   // retained = false
}
```

## Was passiert, wenn der Payload nicht stimmt?

Das Backend **verwirft** die Message ohne Fehler. Mögliche Gründe:

- Kein `bme680` im Payload (Pflichtfeld fehlt)
- `bme680.temp` ist kein `number` (z. B. `null` oder `"23.4"`)
- `serial_number` in der Topic fehlt (kann nicht passieren,
  wenn die Topic-Convention eingehalten wird)

Diagnose: `docker compose -f SuvaSense/docker-compose.yml logs backend`

## BME680 vs. `readings.bme680`

Kurze Klarstellung, weil die Feldnamen zwischen MQTT-Payload
und REST-API **unterschiedlich** sind:

| Kontext | Feld-Name |
|---|---|
| MQTT-Payload vom ESP | `bme680.temp`, `bme680.hum`, `bme680.press`, `bme680.gas` |
| DB-Spalte | `temp_c`, `hum_pct`, `press_hpa`, `gas_kohm` |
| REST-API Antwort | `readings.bme680.temp_c`, `readings.bme680.hum_pct`, ... |

Das Backend **mapped** zwischen diesen Schemata. Der ESP schickt
kurze, kabelloses-übliche Namen (`temp`, `hum`); die DB und
API nutzen typisierte Suffixe (`temp_c`, `hum_pct`), um klar
zu machen, dass es Grad Celsius und Prozent sind.

**Du musst dich um das Mapping nicht kümmern** – es passiert
automatisch im Backend. Aber falls du eine eigene Variante
baust: respektiere diese Konventionen, sonst passen die
REST-Responses der AE-Lernenden-App nicht.

## Testen ohne echten Sensor

Falls dein ESP32 noch nicht bereit ist oder du den Vertrag
demonstrieren willst, kannst du mit `mosquitto_pub` eine
Test-Message schicken:

```bash
docker compose -f SuvaSense/docker-compose.yml exec mosquitto \
  mosquitto_pub -t suva/SN12345/data -m '{"bme680":{"temp":23.4,"hum":51,"press":1013.2,"gas":145.6}}'
```

Anschliessend:

```bash
# In pgAdmin (http://localhost:5050) oder direkt:
docker compose -f SuvaSense/docker-compose.yml exec postgres \
  psql -U suvasense -d suvasense \
  -c "SELECT * FROM readings ORDER BY recorded_at DESC LIMIT 1;"
```

Du solltest eine neue Zeile sehen mit `temp_c = 23.4`, `hum_pct = 51`.

## Weiterführend

- [Tag 2 Theorie: MQTT](../tag-2/theorie-mqtt.md) – Input-Variante für den Unterricht
- [MQTT-Spec (offiziell)](https://docs.oasis-open.org/mqtt/mqtt/v5.0/mqtt-v5.0.html) – sehr ausführlich
- [HiveMQ MQTT Essentials (deutsch)](https://www.hivemq.com/blog/mqtt-essentials/) – beste einsteigerfreundliche Erklärung
- [SuvaSense-Firmware im Schwester-Repo](https://github.com/HeiligerG/SuvaSense/tree/main/Firmware)