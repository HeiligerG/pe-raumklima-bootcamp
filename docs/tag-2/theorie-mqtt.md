# Theorie: MQTT

## :material-target: Ziel dieses Input-Blocks (30 Min)

Du verstehst, **warum** wir MQTT statt HTTP nutzen, **wie das
Protokoll funktioniert**, und **wie du es im Bootcamp
bedienst** (Test-Messages senden, Traffic beobachten).

## Was ist MQTT?

**MQTT (Message Queuing Telemetry Transport)** ist ein
leichtgewichtiges **Publish/Subscribe-Protokoll** für IoT. Es
wurde 1999 von IBM für Ölpipelines entwickelt und ist heute der
Standard für Sensordaten.

**Drei Akteure:**

```mermaid
graph LR
    P[Publisher<br/>z. B. ESP32]
    B[Broker<br/>Mosquitto]
    S1[Subscriber A<br/>z. B. Backend]
    S2[Subscriber B<br/>z. B. Test-Tool]

    P -->|publish| B
    B -->|notify| S1
    B -->|notify| S2
```

- **Publisher:** schickt Messages, kennt keine Abnehmer
- **Broker:** nimmt Messages entgegen, verteilt sie an Interessenten
- **Subscriber:** abonniert Themen, bekommt passende Messages

Der Clou: **Publisher und Subscriber kennen sich nicht**. Der
ESP32 publiziert einfach auf `suva/SN12345/data` – ob jemand
zuhört, weiss er nicht. Das Backend abonniert `suva/+/data` und
bekommt alles, was von Sensoren kommt. **Entkoppelt**.

## Warum MQTT statt HTTP?

| Eigenschaft | HTTP | MQTT |
|---|---|---|
| Modell | Request/Response | Publish/Subscribe |
| Verbindungs-Overhead | hoch (Header pro Request) | niedrig (2 Bytes pro Message) |
| Server-Ressourcen | hoch | sehr niedrig |
| Push vom Server zum Client | schwierig (Polling, WebSocket, SSE) | eingebaut |
| Toleriert instabile Netze | mässig | gut (QoS, Retain, LWT) |
| Standard im IoT | nein | ja |

Für Sensordaten ist MQTT der **natürliche Fit**: Events
kommen asynchron vom Sensor, der Empfänger ist klar definiert
(Backend), und der Broker kann auf einem Raspberry Pi laufen.

## Topics

Topics sind **Strings mit `/` als Hierarchie-Trenner**. Beispiel:

```
suva/SN12345/data
└─┬─┘└──┬──┘└─┬─┘
  │     │     └─ Datenstrom-Name
  │     └────── Seriennummer
  └──────────── Namespace
```

**Wildcards** (beim Subscriben):

| Wildcard | Bedeutung | Beispiel |
|---|---|---|
| `+` | Eine Topic-Ebene (beliebiger Wert) | `suva/+/data` matcht `suva/SN12345/data`, `suva/SN67890/data`, ... |
| `#` | Mehrere Topic-Ebenen (am Ende) | `suva/#` matcht alles unter `suva/` |

Das Backend abonniert `suva/+/data` – es interessiert sich für
**alle** Sensoren, egal welche Seriennummer sie haben.

**Wichtig:** Topics sind **case-sensitive**! `suva/SN12345/data`
ist **nicht** dasselbe wie `suva/sn12345/data`.

## QoS (Quality of Service)

| QoS | Garantie | Wann nutzen? |
|---|---|---|
| 0 | At most once – "fire and forget" | Echtzeitdaten, die auch mal fehlen dürfen (Börsenkurse) |
| 1 | At least once – "mindestens einmal" | **Unsere Default** – Sensordaten, die bei kurzem Aussetzer nachgeliefert werden sollen |
| 2 | Exactly once – "genau einmal" | Kritische Steuerbefehle, Banküberweisungen |

Wir nutzen **QoS 1**: bei kurzzeitigem WLAN-Ausfall geht keine
Message verloren. Doppelte Messages sind möglich (QoS 1 kann
sie liefern), aber in der DB mit `ON CONFLICT DO NOTHING`
abgefangen.

## Retain

Jedes Topic kann einen **retained value** haben – der Broker
speichert die **letzte** Message und liefert sie sofort an
neue Subscriber.

Wir nutzen `retained = false` – wir wollen den letzten Wert
nicht im Broker "cached" haben, weil Sensordaten nach 10 s
altern.

## MQTT-Befehle (für die Hands-on)

Du wirst im Bootcamp zwei Werkzeuge oft benutzen:

### `mosquitto_pub` – Test-Messages senden

```bash
# Im Container (oder direkt, falls installiert):
docker compose -f SuvaSense/docker-compose.yml exec mosquitto \
  mosquitto_pub -t suva/SN12345/data \
  -m '{"bme680":{"temp":23.4,"hum":51,"press":1013.2,"gas":145.6}}'
```

### `mosquitto_sub` – Traffic beobachten

```bash
# Alle Messages von allen Sensoren:
docker compose -f SuvaSense/docker-compose.yml exec mosquitto \
  mosquitto_sub -t 'suva/+/data' -v

# Nur ein Sensor:
mosquitto_sub -t 'suva/SN12345/data' -v

# Format: 'Topic Message' (mit -v)
```

**Das `-v` ist wichtig!** Ohne siehst du nur die Message, mit
`-v` auch das Topic – so weisst du, **welcher Sensor** welche
Message geschickt hat.

## Was musst du verstehen?

1. **Publisher und Subscriber kennen sich nicht** – das ist der
   Hauptvorteil. Du kannst einen neuen Subscriber
   hinzufügen, ohne den Publisher anzufassen.
2. **Topics sind case-sensitive** – `SN12345` ≠ `sn12345`.
3. **Wildcards nur beim Subscriben** – Publisher schicken immer
   an exakte Topics.
4. **QoS 1 ≠ keine Duplikate** – du kannst Messages doppelt
   kriegen. Backend muss idempotent sein (DB macht das).
5. **Broker ist dumm, Clients sind schlau** – der Broker leitet
   nur weiter, er kennt weder Datenformat noch Semantik.

## Häufige Fehler

1. **"Meine Message kommt nicht an"** → Topic-Tippfehler? Wildcard
   falsch? `-v` benutzen, um zu sehen, was **wirklich** am Broker
   ankommt.
2. **"Mein Subscriber kriegt Messages doppelt"** → QoS 1 ist
   at-least-once, nicht exactly-once. Normal.
3. **"Broker hat immer alle Messages"** → Default `max_queued_messages`
   ist 100. Bei Bursts kann der Broker sie droppen. Für Bootcamp
   egal, für Produktion: `max_inflight_messages` und Memory-Limits
   setzen.
4. **"Publish geht raus, kommt aber nicht im Backend an"** → Broker-
   IP aus Sicht des Publishers prüfen (`tcp://<vm-ip>:1883`).
   Wenn der ESP32 im Schulungs-WLAN hängt und der Broker auf einer
   VM im gleichen LAN läuft: VM-IP ermitteln, nicht `localhost`.

## Vertraglich

Der **vollständige MQTT-Vertrag** (Topic-Format, Payload,
Pflichtfelder, ESP32-Code) steht in
[MQTT-Vertrag](../projekt/mqtt-vertrag.md). Diese Input-Seite
ist die **konzeptionelle Einführung**; für die Implementierung
ist der Vertrag die Wahrheit.

## Weiterführend

- [MQTT-Vertrag (Vertrag)](../projekt/mqtt-vertrag.md) – die
  Implementierungs-Wahrheit
- [HiveMQ MQTT Essentials (deutsch)](https://www.hivemq.com/blog/mqtt-essentials/) – beste
  einsteigerfreundliche Erklärung
- [MQTT-Spec (offiziell, englisch)](https://docs.oasis-open.org/mqtt/mqtt/v5.0/mqtt-v5.0.html) – für Tiefe
- **Hands-on danach:** [Hands-on: Broker aufsetzen](hands-on-broker.md)