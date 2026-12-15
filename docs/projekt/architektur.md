# Architektur – vier fachliche Schichten

## Host, VM und Container

Der bereitgestellte **physische Host** betreibt über einen Hypervisor die **Debian-VM** mit eigenem Betriebssystem. Darin laufen vier Docker-Container, die den VM-Kernel teilen. «Vier Schichten» bezeichnet die fachlichen Aufgaben, nicht vier physische Rechner oder vier Teams.

```mermaid
graph TB
    S[Vorbereiteter ESP32 oder Simulator]
    subgraph V[Debian-VM auf bereitgestelltem Server]
        M[Mosquitto-Container]
        B[Backend-Container]
        P[(PostgreSQL-Container)]
        G[pgAdmin-Container]
        M -->|Abonnement| B
        B -->|SQL| P
        G -->|SQL| P
    end
    S -->|MQTT| M
    B -->|REST| A[AE-Browser auf anderem Laptop]
```

## 1. Sensorik

ESP32 mit BME680 (Temperatur/Feuchte/Druck/Gaswiderstand), MPU6050 (Bewegung) und VEML7700 (Licht). Vorbereitet durch Trainer; PE prüft/konfiguriert Verbindung unter Anleitung. Aktivierte initialisierte Sensoren liefern JSON nach [MQTT-Vertrag](mqtt-vertrag.md), typischerweise alle zehn Sekunden. Aktueller PubSubClient-Publishpfad nutzt **QoS 0**, nicht retained.

## 2. Broker

Mosquitto verteilt Nachrichten zwischen Publishern und Subscribern. An Tag 2 startet PE nur diesen Service aus dem vorhandenen Compose. An Tag 3 bleibt es **derselbe Broker**. Backend abonniert `suva/+/data`, Toolclients können zusätzlich beobachten. `0.0.0.0` ist eine **Bind-Adresse**, kein Ziel für Sensor oder Laptop.

## 3. Backend und Datenbank

Das Go-Backend liest Seriennummer aus dem Topic, dekodiert JSON, aktualisiert `sensors` und schreibt in einer Transaktion pro vorhandenem Sensortyp eine Zeile in `readings`. `recorded_at` entsteht im Backend/DB-Pfad, nicht als gesicherte Geräte-Messzeit. Die API gruppiert gleiche Empfangs-/Transaktionszeiten zu **PushBundles**. MQTT-Eingabe und REST-Ausgabe sind **nicht dasselbe JSON**.

`sensors.status` ist **keine DB-Spalte**: Die API berechnet online/offline aus `last_seen_at` und dem konfigurierten Zeitfenster. Das hat nichts mit gut/kritisch/schlecht nach R1 zu tun. Der aktuelle Schreibpfad bietet keine behauptete QoS-Deduplizierung; siehe [PostgreSQL-Theorie](../tag-3/theorie-postgres.md).

## 4. Web-App

AE lädt Sensorliste und Messwerte über HTTP. PE weist die API auch von einem anderen Laptop im Browser nach. `/health` allein prüft nur den HTTP-Handler, nicht Ingest oder aktuelle Messungen. Bekannte Formatabweichungen einzelner AE-Beispiele gehen separat an AE-Trainer.

## Adressen und Ports im vorhandenen Compose

| Verbindung | Ziel aus diesem Kontext |
|---|---|
| Laptop/Sensor → Broker | Tatsächliche VM-Adresse, TCP 1883; Firmware **Host ohne URL**, Port separat |
| VM-Toolclient → Broker | `127.0.0.1:1883` (veröffentlichter Port) |
| Backend → Broker | `tcp://mosquitto:1883` in `MQTT_BROKER_URL` |
| Backend/pgAdmin → DB | `postgres:5432` im Compose-Netz |
| Laptop → API | `http://VM_ADRESSE:8080/api/v1` |
| Laptop → pgAdmin | `http://VM_ADRESSE:5050`, nur freigegebene Verwaltung |

Vorhandenes Compose veröffentlicht **1883, 9001 (WebSocket), 8080, 5432 und 5050** an der VM. PostgreSQL ist somit nicht automatisch intern geschützt. Trainer begrenzt Zugriff im isolierten Kursnetz gezielt; Browser-App benötigt keinen DB-Zugang und keinen MQTT-WebSocket. Auf dem Laptop zeigt `localhost` immer auf den Laptop. In einem Container zeigt es auf genau diesen Container, nicht den Nachbarservice.

Die Konfiguration samt `Backend/.env` ist [vor jedem Compose-Aufruf](../start/setup.md#sicherer-compose-einstieg-fur-alle-folgenden-tage) Voraussetzung. Anonymer MQTT- und unverschlüsselter Lernbetrieb sind keine Produktionsfreigabe. Brokerpersistenz und Sessions garantieren keinen Nachtransport; [Tag 4](../tag-4/theorie-stresstest.md) prüft begrenzte Aussagen praktisch.

**Weiter:** [MQTT-Vertrag](mqtt-vertrag.md), [Tag 1](../tag-1/index.md). Die Entscheidung für diesen Pfad steht in [ADR-0001](../adr/0001-lernplattform.md).
