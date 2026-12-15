# MQTT-Ingest-Vertrag und REST-Zuordnung

## Topic und Identität

```text
suva/<serial_number>/data
```

Beispiel **nur für einen zugewiesenen Testsensor**: `suva/PE-A-TEST-001/data`. Der Trainer reserviert Testkennungen, damit keine echten Werte überschrieben/vermengt werden. Reale Seriennummer aus vorbereiteter Firmware **lesen**, nicht frei neu vergeben. Topics unterscheiden Gross-/Kleinschreibung. Backend abonniert `suva/+/data`: `+` steht für genau eine Topic-Ebene. `test/PE-A/hello` ist ein reines Broker-Testtopic ohne Ingest.

## Zustellung und Retain

| Begriff | Bedeutung im tatsächlichen Pfad |
|---|---|
| Firmware-Publish | `PubSubClient::publish(topic, payload)`, **QoS 0**, standardmässig nicht retained |
| Backend-Abonnement | Konfigurierbar, normalerweise QoS 1; hebt Firmware-QoS nicht an |
| Testclient | Ohne `-q` ebenfalls QoS 0, ohne `-r` nicht retained |
| Brokerpersistenz | Vorhandene `mosquitto.conf`: aktiviert und Volume eingebunden; speichert nicht automatisch jede je gesendete Nachricht |
| Sessions | Verlustfreies Nachliefern setzt passende Publisher-/Subscriber-QoS, Session und Brokerzustand voraus; im aktuellen Backend kein explizit eingerichteter persistenter Sessionpfad |

Kein End-to-End-Nachtransportversprechen nach WLAN-/Backend-/Brokerausfall. Wiederanlauf heisst: **bestehende DB-Daten sind noch lesbar und neue Nachrichten werden wieder gespeichert**; mögliche Lücken dokumentieren. Retain liefert höchstens den letzten gespeicherten Wert je Topic an neue Subscriber, keinen Verlauf und keinen kontinuierlichen Lasttest.

## MQTT-Payload

Für die Raumklima-Kernübung ein **vollständiges BME680-Objekt** senden:

```json
{"bme680":{"temp":23.4,"hum":50,"press":1013.2,"gas":145.6}}
```

Diese Werte sind **synthetische Testdaten**, keine reale Messung. Seriennummer kommt aus dem Topic, nicht aus einem erfundenen Pflichtfeld im Payload. Backend unterstützt auch andere vorhandene Typen unabhängig von BME680; für das Bootcamp-MVP brauchen wir Temperatur/Feuchte.

Beispiel mit allen unterstützten Typen, ebenfalls synthetisch:

```json
{
  "bme680":{"temp":23.4,"hum":50,"press":1013.2,"gas":145.6},
  "veml7700":{"lux":245.3,"white":198.7},
  "mpu6050":{
    "acc":{"x":0.12,"y":-0.03,"z":9.81},
    "gyro":{"x":0.1,"y":0.2,"z":-0.1},
    "ang":{"x":1.5,"y":-0.8,"z":0.3}
  },
  "system":{"uptime":120,"cpu_temp":42.1,"free_heap":215000,"rssi":-55}
}
```

Die Firmware nimmt Sensorobjekte nur auf, wenn sie aktiviert und initialisiert sind; Systemtelemetrie ist konfigurierbar. Fehlende numerische Unterfelder können im Go-Typ **Nullwerte** ergeben, `null` ist kein verlässlicher Validierungsfehler. Ein fehlender Sensortyp wird nicht als Messzeile geschrieben. Deshalb keine unvollständigen «Testdaten» als plausible Messung behandeln. JSON-Typfehler können im Ingest-Log sichtbar werden; gültiges JSON allein beweist keine fachliche Gültigkeit.

## MQTT → DB → REST

| MQTT-Eingabe | DB / REST-Messfelder |
|---|---|
| `bme680.temp`, `hum`, `press`, `gas` | `temp_c`, `hum_pct`, `press_hpa`, `gas_kohm` |
| `veml7700.lux`, `white` | `lux`, `white_raw` |
| `mpu6050.acc/gyro/ang.x/y/z` | `acc_x/y/z`, `gyro_x/y/z`, `ang_x/y/z` |
| `system.uptime`, `cpu_temp`, `free_heap`, `rssi` | `device_uptime_s`, `cpu_temp_c`, `free_heap_bytes`, `rssi_dbm` |

Pro vorhandenem Typ eine DB-Zeile; **eine Nachricht ist nicht generell eine Zeile**. Bei vier Objekten entstehen vier Zeilen mit derselben Transaktionszeit. API `/readings` gruppiert diese als PushBundle.

### Sensorliste

`GET /api/v1/sensors` liefert ein Objekt mit `items`, **kein nacktes Array**. Schematischer gekürzter Auszug:

```json
{"page":1,"page_size":50,"items":[{"serial_number":"PE-A-TEST-001"}]}
```

### Messwerte

`GET /api/v1/sensors/PE-A-TEST-001/readings?page=1&page_size=10` liefert PushBundles. **Gekürzte synthetische Struktur, historische Beispielzeit, kein Live-Nachweis:**

```json
{
  "serial_number":"PE-A-TEST-001",
  "page":1,
  "page_size":10,
  "mode":"push-bundles",
  "items":[{
    "serial_number":"PE-A-TEST-001",
    "recorded_at":"2026-01-01T08:30:00Z",
    "source_topic":"suva/PE-A-TEST-001/data",
    "readings":{"bme680":{"temp_c":23.4,"hum_pct":50,"press_hpa":1013.2,"gas_kohm":145.6}}
  }]
}
```

Der neueste Bundle steht zuerst. Für AE relevant: `items[0].recorded_at`, `items[0].readings.bme680.temp_c` und `.hum_pct`. Die vollständige Antwort enthält weitere Messmetadaten. `recorded_at` ist Backend-/DB-Zeit, keine gesicherte Geräte-Messzeit. Keine universelle Deduplizierung aus `ON CONFLICT` ableiten: Der gelesene Repository-Schreibpfad enthält keine solche Klausel.

## Praktisch prüfen

Tag 2: [Broker-Publish/Subscribe](../tag-2/hands-on-broker.md), nur MQTT. Tag 3: [Ingest, SQL, REST und Browser](../tag-3/hands-on-integration.md). Tag 4: [kontinuierlicher Simulator und Wiederanlauf](../tag-4/hands-on-stresstest.md). Alle Testpublishes nur in freigegebener eigener Umgebung, niemals ungefragt auf der Referenz.

Quellabgleich: `SuvaSense/docker-compose.yml`, `Backend/internal/{config,ingest,domain,store,api}/`, `Backend/schema.sql`, Firmware `SERIAL_PROTOCOL.md` und `sys_mqtt.cpp`. Der Trainer stellt den freigegebenen lokalen Stand bereit. Weiterführend: [MQTT-Theorie](../tag-2/theorie-mqtt.md), [MQTT-Spezifikation](https://docs.oasis-open.org/mqtt/mqtt/v5.0/mqtt-v5.0.html), [HiveMQ Essentials](https://www.hivemq.com/blog/mqtt-essentials/).
