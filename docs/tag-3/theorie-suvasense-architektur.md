# Theorie: SuvaSense-Architektur (warum so?)

## :material-target: Ziel dieses Input-Blocks (15 Min)

Du verstehst, **warum** der SuvaSense-Stack **genau so**
zusammengesetzt ist (Go, Postgres, Mosquitto, MQTT), und wie
eine **einzelne MQTT-Message** Schritt für Schritt bis in die
Postgres-DB landet. Nach diesem Block ist die Joint-Session
am Nachmittag kein Mysterium mehr.

## Warum diese Tech-Wahl?

Jede Komponente ist **nicht zufällig** gewählt. Hier die
Begründungen:

### Mosquitto (MQTT-Broker)

| Alternative | Warum nicht? |
|---|---|
| RabbitMQ | Overkill, viel komplexer, eigener AMQP-Stack |
| Redis Pub/Sub | Kein QoS, keine Persistenz, mehr in-memory |
| HTTP-Polling | Hoher Overhead, kein Push, viele Requests |
| **Eclipse Mosquitto** ✅ | Standard im IoT, lightweight, sehr einfach |

Mosquitto ist im IoT der **Quasi-Standard**. Eine 10-zeilige
Docker-Compose, läuft auf einem Raspberry Pi, ist robust.

### PostgreSQL (Datenbank)

| Alternative | Warum nicht? |
|---|---|
| MySQL | Ähnlich, aber JSONB ist Postgres besser |
| MongoDB | Schemalos, aber für strukturierte Daten overkill |
| InfluxDB / Time-Series | Spezialisiert, aber später Migration komplex |
| **PostgreSQL 16** ✅ | Robust, JSONB, etabliert, frei |

Postgres ist **die** sichere Wahl für strukturierte Daten mit
flexiblen JSON-Anteilen. Wenn der Bootcamp-Stack wachsen würde,
würde man nicht migrieren müssen.

### Go (Backend-Sprache)

| Alternative | Warum nicht? |
|---|---|
| Python | Einfacher, aber langsamer, GIL, grössere Container |
| Node.js | Asynchron, aber für 1-Person-Teams overkill |
| Java/JVM | Robust, aber schwer, lange Startup-Zeit |
| **Go** ✅ | Eine Binary, schneller Start, einfache Concurrency |

Go kompiliert zu **einer einzigen Binary** – perfekt für Docker-
Container. Keine Runtime, kein npm-Äquivalent, keine
Dependency-Hölle. Das SuvaSense-Backend ist ca. 20 MB gross und
startet in <100 ms.

### MQTT-Protokoll (statt HTTP)

Bereits in [Tag 2 Theorie: MQTT](../tag-2/theorie-mqtt.md)
behandelt. Kurz: **Pub/Sub passt besser zu Sensordaten** als
Request/Response.

## Wie kommt eine Message vom Sensor in die DB?

Schritt für Schritt, vom ESP32 bis zur Postgres-Tabelle:

```mermaid
sequenceDiagram
    participant ESP as ESP32
    participant BRO as Mosquitto-Broker
    participant BACK as Go-Backend
    participant DB as Postgres

    ESP->>BRO: PUBLISH suva/SN12345/data
    Note over ESP: JSON: { bme680: {temp:23.4,...} }
    BRO->>BACK: notify (subscriber)
    Note over BACK: Parse JSON
    Note over BACK: Topic → serial_number
    Note over BACK: INSERT/UPSERT sensors
    Note over BACK: INSERT readings (pro sensor_type)
    BACK->>DB: SQL
    DB-->>BACK: OK
    Note over BACK: (HTTP-Antwort nicht relevant, Backend ist nur Subscriber)
```

**Konkret im Code:**

1. **ESP32** ruft `mqtt.publish("suva/SN12345/data", jsonPayload, ...)`.
2. **Mosquitto** empfängt die Message, leitet sie an alle
   Subscriber weiter, die `suva/+/data` abonniert haben.
3. **Backend** (Go-Service) subscribed `suva/+/data`. Für jede
   Message:
    - Topic parsen → `serial_number = "SN12345"`
    - JSON parsen → `bme680: { temp, hum, press, gas }`
    - **`INSERT INTO sensors` … `ON CONFLICT (serial_number) DO
      UPDATE`** (Upsert: einfügen oder aktualisieren)
    - **`INSERT INTO readings` … `ON CONFLICT (sensor_id, sensor_type,
      recorded_at, device_uptime_s) DO NOTHING`** (Deduplizierung
      für QoS-1-Redelivery)
4. **Postgres** speichert die Zeilen in den Tabellen.

Diese Sequenz passiert **innerhalb von Millisekunden** nach dem
MQTT-Publish. Für die AE-Apps ist die DB dann über die
REST-API abfragbar.

## Was musst du verstehen?

1. **Komponenten sind austauschbar, das Protokoll ist es nicht.**
   Solange Topic-Format und Payload-Schema stabil bleiben,
   kann man Backend, DB, Broker einzeln ersetzen.
2. **Go-Backend ist stateless.** Es hält keine Daten im RAM
   (ausser kurzen Caches). Nach einem Neustart ist nichts
   verloren – alle persistenten Daten sind in Postgres.
3. **Postgres ist die einzige Quelle der Wahrheit.** Wenn der
   Mosquitto abstürzt und neu startet, gehen nur die Messages
   verloren, die zwischenzeitlich reingekommen wären. Die DB
   ist sicher.
4. **Die AE-Apps sehen die DB nie direkt.** Sie gehen über die
   REST-API, die vom Backend bereitgestellt wird. Das ist eine
   bewusste Architektur-Entscheidung (Kontrolle, Rate-Limiting,
   Auth).
5. **Idempotenz ist Pflicht.** Jede Operation, die das Backend
   macht, muss doppelt ausgeführt werden können, ohne Schaden
   anzurichten. Das ist der `ON CONFLICT` Pattern.

## Was nicht im Bootcamp-Stack ist

- ❌ **Rate-Limiting** – nicht relevant fürs LAN
- ❌ **Authentifizierung** – Bootcamp-LAN ist isoliert
- ❌ **TLS** – MQTT über TLS (8883) wäre für Produktion
- ❌ **Monitoring/Alerting** – kein Prometheus, kein Grafana
- ❌ **Backup-Strategie** – `pg_dump` würde 30 s dauern, ist
  out of scope

Diese Punkte sind **nächste Schritte** für eine Produktiv-
Umgebung, aber für den Bootcamp nicht relevant.

## Was als nächstes

Im Hands-on danach:

- [Hands-on: Docker-Stack starten](hands-on-docker-stack.md) –
  die 4 Services hochfahren, pgAdmin öffnen
- [Hands-on: Integration](hands-on-integration.md) – End-to-End
  vom Sensor bis zur DB

In der Joint-Session am Nachmittag zeigen wir den AE-Teams
diese Sequenz **live** – eine echte Sensor-Message fliegt durch
den Stack.

## Weiterführend

- [Architektur (Übersicht)](../projekt/architektur.md) – 4
  Schichten mit Diagramm
- [MQTT-Vertrag](../projekt/mqtt-vertrag.md) – Topic + Payload
- [Tag 2 Theorie: MQTT](../tag-2/theorie-mqtt.md) – warum Pub/Sub
- [Hands-on: Integration](hands-on-integration.md) – der
  nächste praktische Schritt