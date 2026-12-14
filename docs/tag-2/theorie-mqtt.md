# Theorie: MQTT

## Ziel des Inputs – 30 Minuten

Du erklärst Publish/Subscribe, wählst das richtige Topic und bedienst danach selbst `mosquitto_pub/sub`. Theorie und konkrete Testschritte gehören zusammen.

## Drei Akteure

**MQTT** ist ein schlankes nachrichtenorientiertes Protokoll für u. a. IoT. Der Publisher sendet an einen Broker, nicht direkt an die spätere App. Subscriber abonnieren passende Topics. Publisher und Subscriber müssen einander nicht kennen.

```mermaid
graph LR
    P[Publisher: ESP32] -->|publish| B[Broker: Mosquitto]
    B -->|passendes Topic| S[Subscriber: Backend]
    B -->|passendes Topic| T[Subscriber: Toolclient]
```

Ein zusätzlicher Diagnose-Subscriber verändert die Firmware nicht. Er beweist Empfang bei **sich**, nicht automatisch beim Backend. Der Broker kennt weder Temperaturstatus noch DB-Schema.

## MQTT und HTTP erfüllen verschiedene Aufgaben

| MQTT im Sensorpfad | HTTP im App-Pfad |
|---|---|
| Publisher erzeugt Nachrichten asynchron | Browser fragt eine konkrete Ressource an |
| Broker verteilt nach Topic | Backend liefert eine Antwort auf GET |
| Dauerhafte TCP-Verbindung, kompakter Protokollrahmen | Request/Response mit HTTP-Headern |
| Zustelloptionen über QoS und Sessions | Statuscodes/Antwortinhalt prüfen den konkreten Aufruf |

Weder MQTT noch HTTP beseitigt einen Netzausfall. Die Zuverlässigkeit hängt von konkreter Implementierung und Konfiguration ab. MQTT passt hier zum Sensorstrom, HTTP zum Lesen von gespeicherten Messreihen.

## Topics und Wildcards

```text
suva/SN12345/data
  │      │    └─ fester Datenstromname
  │      └────── Seriennummer
  └───────────── Namespace
```

| Abonnement | Bedeutung |
|---|---|
| `suva/SN12345/data` | Genau dieser Sensor |
| `suva/+/data` | Eine beliebige Seriennummernebene; Backend-Abonnement |
| `suva/#` | Alles darunter, mehrere Ebenen |
| `test/PE-A/#` | Eigener Tooltest, nicht vom Backend abonniert |

Topics sind case-sensitive: `SN12345` ≠ `sn12345`. Wildcards gehören nur in Abonnements; Publisher sendet an ein exaktes Topic. Eine freie Testserial muss der Trainer reservieren, damit echte Daten getrennt bleiben.

## QoS ist eine Zusage für einen Protokollabschnitt

| QoS | Protokollidee | Grenze |
|---|---|---|
| 0 | At most once, keine MQTT-Publishbestätigung | Verlust möglich |
| 1 | At least once, Bestätigung/Wiederholung | Duplikate möglich, passende Sitzung/Verbindung erforderlich |
| 2 | Exactly once auf dem jeweiligen MQTT-Übertragungsabschnitt | Kein automatischer Beweis einer genau einmaligen DB-/App-Verarbeitung |

Die **aktuelle Firmware publiziert mit PubSubClient QoS 0**. Das Backend abonniert normalerweise QoS 1; daraus wird kein QoS-1-Publish der Firmware. Während eines Sensor-, Broker- oder Backendunterbruchs können Werte fehlen. Im gelesenen Backend wird keine explizite persistente MQTT-Session eingerichtet. Der DB-Schreibpfad ist keine zugesicherte Deduplizierung. [Tag 4](../tag-4/hands-on-stresstest.md) misst tatsächliche Grenzen statt Nachlieferung zu versprechen.

## Retain, Session und Persistenz unterscheiden

**Retain** hält die letzte Nachricht pro Topic für neue Subscriber bereit. Es ist kein Messverlauf und ein einmaliger retained Publish ist kein laufender Sensor. Unsere Datenpublishes sind **nicht retained**.

Eine **Session** kann unter passenden Bedingungen Abonnements/ausstehende Zustellungen über Verbindungen hinweg erhalten. **Brokerpersistenz** kann passenden Brokerzustand auf Datenträger sichern; in SuvaSense ist sie aktiviert und ein Volume eingebunden. Beides bewirkt nicht, dass während eines Ausfalls nie erzeugte oder mit QoS 0 verlorene Nachrichten später entstehen.

## Werkzeuge direkt anwenden

Nach [Brokerstart](hands-on-broker.md), **VM**, Terminal A:

```bash
mosquitto_sub -h 127.0.0.1 -p 1883 -t 'test/PE-A/#' -v
```

Terminal B auf derselben VM:

```bash
mosquitto_pub -h 127.0.0.1 -p 1883 -t 'test/PE-A/hello' -m 'Hallo MQTT'
```

Erwartet in A: `test/PE-A/hello Hallo MQTT`. `-v` zeigt Topic plus Payload; Ctrl+C beendet das Beobachten. Ohne Retain empfängst du nur, wenn der Subscriber beim Senden aktiv war. Vom **Laptop** ist `-h` stattdessen die tatsächliche VM-Adresse. Im Container wäre `localhost` wieder ein anderer Kontext.

## Selbstcheck und typische Fehler

Kannst du Publisher, Broker und zwei Subscriber am Diagramm benennen? Warum darf das Backend nicht aus einer leeren Toolausgabe als defekt gelten? Bei fehlender Nachricht zuerst gleicher Host/Port, exaktes Topic und Reihenfolge prüfen. Kein pauschales «QoS-Mismatch» oder Neustart ohne Befund. Quelle, Empfang und Speicherung getrennt belegen.

**Weiter:** [Broker-Praxis](hands-on-broker.md). Referenz: [MQTT-Vertrag](../projekt/mqtt-vertrag.md). Vertiefung: [HiveMQ Essentials](https://www.hivemq.com/blog/mqtt-essentials/), [MQTT-Spezifikation](https://docs.oasis-open.org/mqtt/mqtt/v5.0/mqtt-v5.0.html).
