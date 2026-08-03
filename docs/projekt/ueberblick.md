# Projektübersicht

## Raumklima-Sensorplattform

Als PE-Team baust du die **Plattform**, die Sensordaten erfasst,
transportiert, speichert und über eine API bereitstellt. Die
AE-Lernenden nutzen die API, um ihre Web-App zu bauen.

### Was du bauen wirst (Pflichtumfang)

- [ ] **ESP32 flashen** mit der SuvaSense-Firmware und einer
      eindeutigen Seriennummer (z. B. `SN12345`)
- [ ] **MQTT-Broker** (Mosquitto) auf einer Proxmox-VM laufen lassen
- [ ] **SuvaSense-Backend** inkl. Postgres starten
- [ ] **End-to-End-Test:** Sensor-Message vom ESP → Broker →
      Backend → Postgres-Tabelle
- [ ] **Schnittstelle** mit den AE-Teams definiert (Topic-Format,
      Payload-Felder)
- [ ] **Stresstest** mit mehreren Sensoren gefahren
- [ ] **Live-Demo** an Tag 4 Nachmittag unterstützt
- [ ] **Gemeinsame Präsentation** an Tag 5 vorbereitet

### Was du zusätzlich bauen kannst (optional)

- [ ] Weitere Sensortypen anbinden (z. B. externer CO2-Sensor)
- [ ] MQTT über TLS absichern
- [ ] Monitoring/Alerts (z. B. wenn Sensor länger als 1 h nicht
      publiziert)
- [ ] Backup-Strategie für Postgres
- [ ] Automatische Updates für die ESP32-Firmware (OTA)

## Das System aus PE-Sicht

```mermaid
graph TB
    subgraph "Schulungsraum (WLAN)"
        ESP1[ESP32 #1<br/>SN12345]
        ESP2[ESP32 #2<br/>SN67890]
        ESP3[ESP32 #3<br/>DEMO-001]
    end

    subgraph "Proxmox-Server"
        subgraph "VM: mosquitto-broker"
            BROKER[Mosquitto<br/>Port 1883]
        end
        subgraph "VM: suvasense-backend"
            BACKEND[Go-Backend<br/>Port 8080]
            PG[PostgreSQL<br/>Port 5432]
            PGADMIN[pgAdmin<br/>Port 5050]
        end
    end

    ESP1 -->|MQTT<br/>suva/SN12345/data| BROKER
    ESP2 -->|MQTT<br/>suva/SN67890/data| BROKER
    ESP3 -->|MQTT<br/>suva/DEMO-001/data| BROKER
    BROKER -->|subscribe| BACKEND
    BACKEND -->|INSERT| PG
    BACKEND -->|REST| APPCLIENTS[AE Web-Apps]
    PGADMIN -->|UI| ADMIN[Trainer/Admin]
```

**Vier Schichten, klare Rollen:**

1. **Sensoren (Hardware):** ESP32 mit BME680, MPU6050, VEML7700
   – publishen alle 10 Sekunden ein JSON-Payload
2. **MQTT-Broker:** Mosquitto auf einer Proxmox-VM – leitet
   Messages vom Publisher (Sensor) zum Subscriber (Backend) weiter
3. **Backend + DB:** Go-Subservice persistiert in Postgres,
   exponiert REST-API
4. **Web-Apps:** AE-Lernende konsumieren die REST-API

## Tag-für-Tag-Plan

| Tag | Datum | Fokus | Ergebnis |
|-----|-------|-------|----------|
| 1 | 06.08. | ESP32 + Proxmox | Server läuft, ESP32 ist geflasht |
| 2 | 07.08. | Sensoren + Netzwerk + MQTT | Broker läuft, Topic-Schema mit AE geklärt |
| 3 | 10.08. | Docker + Postgres | Stack läuft, ESP→DB End-to-End |
| 4 | 11.08. | Stresstest + Demo | Mehrere Sensoren live, Demo-Skript |
| 5 | 12.08. | Präsentation + Abschluss | Plattform live vorgeführt |

## Datenmodell (PE-Sicht)

Pro MQTT-Message des Sensors legt das Backend **einen Push-Bundle**
in der DB ab. Ein Bundle enthält bis zu vier Sensortypen, die der
ESP in dieser Message mitgeschickt hat:

```json
{
  "serial_number": "SN12345",
  "recorded_at": "2026-08-06T10:30:00Z",
  "source_topic": "suva/SN12345/data",
  "readings": {
    "bme680":   { "temp_c": 23.4, "hum_pct": 51 },
    "veml7700": { "lux": 245.3, "white_raw": 198.7 },
    "mpu6050":  { "acc": { "x": 0.1, "y": 0.2, "z": 9.8 }, "...": "..." },
    "system":   { "uptime_s": 120, "cpu_temp_c": 42, "...": "..." }
  }
}
```

Die Details zu jedem Sensortyp findest du in
[Sensoren](sensoren.md) und [Architektur](architektur.md).

## Werkzeuge, die du im Bootcamp nutzt

| Werkzeug | Zweck | Wann |
|----------|-------|------|
| `mosquitto_sub` | MQTT-Traffic live beobachten | Tag 2+ |
| `mosquitto_pub` | Test-Messages publishen | Tag 2+ |
| Arduino IDE | ESP32 flashen + Serial Monitor | Tag 1+ |
| `docker compose` | SuvaSense-Stack starten | Tag 3+ |
| `docker logs` | Logs der Services lesen | Tag 3+ |
| `pgAdmin` | Daten in Postgres prüfen | Tag 3+ |
| Proxmox Web-UI | VMs verwalten | Tag 1+ |
| Git + GitHub | Code versionieren | durchgehend |

## Meilensteine

| Tag | Meilenstein | Konkret |
|-----|-------------|---------|
| Tag 1 | Hardware bereit | ESP32 geflasht, Proxmox-VM läuft |
| Tag 2 | Netzwerk steht | Broker erreichbar, Schnittstelle mit AE geklärt |
| Tag 3 | Stack läuft | End-to-End: ESP → DB funktioniert |
| Tag 4 | Plattform ist live | Stresstest bestanden, Demo funktioniert |
| Tag 5 | Demo gehalten | Plattform den anderen Teams präsentiert |