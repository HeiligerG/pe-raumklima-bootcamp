# Architektur (4 Schichten)

## Gesamtbild

Die SuvaSense-Plattform hat **vier klar getrennte Schichten**, die
jeweils von einem anderen Team betrieben werden. Diese Seite ist
die **Schnellreferenz für die Architektur** – für die ausführliche
Doku pro Schicht siehe die verlinkten Detailseiten.

```mermaid
graph TB
    subgraph "1. Hardware (PE)"
        A1[ESP32 DevKitC v4]
        A2[BME680 / MPU6050 / VEML7700]
        A1 --- A2
    end

    subgraph "2. MQTT-Broker (PE)"
        B1[Mosquitto auf Debian-Box<br/>tcp://0.0.0.0:1883]
    end

    subgraph "3. Backend (PE)"
        C1[Go-Service<br/>HTTP :8080]
        C2[PostgreSQL<br/>:5432]
        C1 --> C2
    end

    subgraph "4. Web-Apps (AE)"
        D1[AE Web-App<br/>Browser]
    end

    A1 -->|MQTT publish<br/>suva/&lt;serial&gt;/data| B1
    B1 -->|subscribe| C1
    C1 -->|REST API<br/>/api/v1/sensors/&lt;serial&gt;/readings| D1
```

## Schicht 1: Hardware (ESP32 + Sensoren)

- **Was:** ESP32 DevKitC v4 mit drei Sensoren am I2C-Bus
- **Wer:** Plattformentwickler (PE) – Konfiguration und Flash
- **Protokoll:** MQTT Publish auf `suva/<serial>/data`, QoS 1
- **Frequenz:** alle 10 Sekunden
- **Payload-Format:** JSON, eine MQTT-Message = ein Push-Bundle
- **Detail:** [Sensoren](sensoren.md) und [MQTT-Vertrag](mqtt-vertrag.md)

## Schicht 2: MQTT-Broker (Mosquitto)

- **Was:** Eclipse Mosquitto, ein leichtgewichtiger
  Publish/Subscribe-Broker
- **Wer:** PE – betreibt die VM, konfiguriert den Broker
- **Standard-Endpoint:** `tcp://0.0.0.0:1883` (anonym) im
  Schulungs-LAN
- **Optional:** WebSocket auf `:9001` für Browser-Clients
- **Warum MQTT:** entkoppelt Publisher (Sensor) und Subscriber
  (Backend), leichtgewichtig (~100 KB Binary), läuft auf
  kleinster Hardware

## Schicht 3: Backend (Go) + Datenbank (Postgres)

- **Was:** Go-Service, abonniert `suva/+/data` am Broker,
  persistiert jedes Push-Bundle in Postgres, exponiert eine
  REST-API
- **Wer:** PE – deployed als Docker-Container
- **REST-Endpunkt:** `http://<host>:8080/api/v1/...`
- **Datenbank-Schema:**
  - `sensors` (id, serial_number, first_seen_at, last_seen_at,
    status, …)
  - `readings` (sensor_id, sensor_type, recorded_at, temp_c,
    hum_pct, …) – eine Zeile pro Sensortyp pro MQTT-Message
- **Detail:** [SuvaSense-Backend-README](https://github.com/HeiligerG/SuvaSense/tree/main/Backend)

## Schicht 4: Web-Apps (AE)

- **Was:** Browser-basierte Web-Apps, die Daten über die
  REST-API laden
- **Wer:** Applikationsentwickler (AE)
- **Konsumiert:** `GET /api/v1/sensors`, `GET /api/v1/sensors/{serial}/readings`
- **Unabhängig:** welche Schicht 1–3 macht, ist für die Web-App
  irrelevant – sie sieht nur die API

## Datenformat (gilt für alle Schichten)

Eine MQTT-Message vom Sensor enthält **ein Push-Bundle** – ein
Snapshot aller Sensortypen, die der ESP in dieser Message
mitgeschickt hat:

```json
{
  "serial_number": "SN12345",
  "recorded_at": "2026-08-06T10:30:00Z",
  "source_topic": "suva/SN12345/data",
  "readings": {
    "bme680":   { "temp_c": 23.4, "hum_pct": 51, "press_hpa": 1013.2, "gas_kohm": 145.6 },
    "veml7700": { "lux": 245.3, "white_raw": 198.7 },
    "mpu6050":  { "acc": { "x": 0.1, "y": 0.2, "z": 9.8 }, "...": "..." },
    "system":   { "uptime_s": 120, "cpu_temp_c": 42, "free_heap_bytes": 215000, "rssi_dbm": -55 }
  }
}
```

Die Details pro Sensortyp stehen in [Sensoren](sensoren.md).
Die Felder-Namen, die die Datenbank erwartet, stehen in
[MQTT-Vertrag](mqtt-vertrag.md).

## Wer macht was?

| Schicht | Wer | Konkret |
|---|---|---|
| 1. Hardware | PE | Sensoren verkabeln, Seriennummer setzen (Firmware ist schon geflasht) |
| 2. Broker | PE | Mosquitto in Docker-Container starten, Port 1883 freigeben |
| 3. Backend | PE | Docker-Stack (Backend + Postgres + pgAdmin) starten, Endpoints testen |
| 4. Web-App | AE | REST-API konsumieren, Dashboard bauen |

## Weiterführend

- [Sensoren](sensoren.md) – Detail zu BME680, MPU6050, VEML7700
- [MQTT-Vertrag](mqtt-vertrag.md) – Topic, Payload, QoS
- [Tag 2 Theorie: Sensoren](../tag-2/theorie-sensoren.md) – Input-Variante für den Unterricht
- [Tag 2 Theorie: MQTT](../tag-2/theorie-mqtt.md) – Input-Variante
- [Tag 2 Theorie: Netzwerk](../tag-2/theorie-netzwerk.md) – Input-Variante