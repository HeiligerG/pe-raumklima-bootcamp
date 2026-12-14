# Theorie: Warum dieser SuvaSense-Aufbau?

## Ziel am eigenen Beispiel

Du erklärst die vorhandene technische Auswahl und verfolgst danach eine Nachricht in deiner Umgebung. Der Input ist Teil des 30-Minuten-Architektur-/Gegenprobeblocks; du musst keine Alternativplattform installieren.

## Technische Auswahl und Grenzen

| Bestandteil | Nutzen hier | Keine unbelegte Folgerung |
|---|---|---|
| Mosquitto | Schlanker verbreiteter MQTT-Broker, Pub/Sub passend zum Sensorstrom | Andere Broker sind nicht grundsätzlich ungeeignet; Zustellgarantien hängen vom konkreten Pfad ab |
| PostgreSQL | Relationale Verknüpfungen, typisierte Messfelder und JSONB-Rohdaten, SQL-Werkzeuge | Kein pauschales «später nie migrieren» oder «JSONB immer schneller» |
| Go-Backend | Kompiliertes Binary, MQTT-Ingest und HTTP-API in vorhandener Implementierung | Go hat eine Runtime; keine universelle Grössen-/Startzeitgarantie |
| Docker/Compose | Dienste getrennt starten, Images/Volumes und Abhängigkeiten gemeinsam beschreiben | Weder automatische Sicherheit noch Datensicherung oder Hochverfügbarkeit |
| REST im Browser | App muss weder DB noch MQTT verwalten | API-Verfügbarkeit beweist keine aktuelle Sensormessung |

Alternativen wie andere SQL-Datenbanken, spezialisierte Zeitreihenspeicher, andere Broker oder Programmiersprachen hätten andere Stärken. Im Bootcamp ist der **vorhandene geprüfte Aufbau** die Lernbasis, kein Technologie-Wettbewerb.

## Eine Nachricht Schritt für Schritt

```mermaid
sequenceDiagram
    participant S as Sensor / Simulator
    participant M as Mosquitto
    participant B as Backend
    participant D as PostgreSQL
    participant A as Browser
    S->>M: PUBLISH suva/SERIAL/data + JSON
    M->>B: Nachricht an Abonnement suva/+/data
    B->>B: Topic / JSON lesen
    B->>D: sensors UPSERT
    B->>D: readings INSERT je vorhandenem Typ in Transaktion
    D-->>B: Schreibresultat
    A->>B: GET /api/v1/sensors/SERIAL/readings
    B->>D: Messzeilen lesen / nach Zeit gruppieren
    B-->>A: items mit PushBundles
```

1. Firmware sendet aktivierte initialisierte Sensorobjekte, im aktuellen Publishpfad **QoS 0**. Simulator ist eine eigene bezeichnete Quelle.
2. Broker verteilt, speichert aber nicht automatisch jeden jemals gesendeten Messwert als Verlauf.
3. Backend extrahiert Serial aus dem Topic, dekodiert JSON, aktualisiert den Sensor und schreibt pro vorhandenem Typ eine Zeile. Numerisch fehlende Felder können Nullwerte werden; vollständige Testobjekte verwenden.
4. `recorded_at` stammt aus Transaktionszeit. DB-Schreibpfad ist keine zugesicherte QoS-Deduplizierung.
5. REST gruppiert Messzeilen gleicher Zeit zu Bundles; AE liest `readings.bme680.temp_c`/`hum_pct`. Die Sensorliste ist ein Objekt mit `items[].serial_number`.

Die Dauer dieses Wegs wird unter realer Last beobachtet, nicht universell in Millisekunden garantiert. [MQTT-Vertrag](../projekt/mqtt-vertrag.md) zeigt die unterschiedlichen Eingabe-/Ausgabeformate.

## Was ein Neustart belegt – und nicht belegt

Bestehende Daten liegen in PostgreSQL mit Volume und können nach Backendneustart weiter lesbar sein. Während Ausfällen können trotzdem Nachrichten fehlen; QoS 1 beim Backendabonnement und aktivierte Brokerpersistenz sind **keine End-to-End-Nachliefergarantie**. Selbst ein intaktes Volume ersetzt kein externes geprüftes Backup. [Tag 4](../tag-4/index.md) prüft alte Daten, Unterbruch und neue Nachrichten getrennt.

## Produktionsgrenze und Zuständigkeit

Der gelesene Lernstack bietet keinen fertigen Produktionsschutz mit API-Authentifizierung, TLS, Rate-Limiting, Monitoring oder Hochverfügbarkeit. Er wird ausschliesslich im freigegebenen isolierten Kursnetz genutzt, Netzwerk-/Managementzugriffe beschränkt Trainer. Ein kleiner Backup-/Restore-Lernschritt gehört zum Betrieb, ersetzt aber keine Produktionsstrategie.

PE betreibt die eigene Umgebung; Referenz und AE-Fortschritt bleiben getrennt. API-/App-Mismatch wird an AE-Trainer übergeben, nicht durch neue Backendfunktionen oder Adapter gelöst.

## Selbstcheck und nächster Schritt

Zeige an deiner Nachricht: Quelle/Topic, Sensorzeile, Messzeilentyp, API-Bundle und Zeitbedeutung. Erkläre, warum API-Onlinezustand und R1-Temperaturstatus verschieden sind. Hakt eine Stufe, verwende die [Diagnose](hands-on-integration.md#hilfe-nach-stufe), nicht einen pauschalen Restart.

**Weiter:** [Integration und U3](hands-on-integration.md). Übersicht: [Architektur](../projekt/architektur.md), [MQTT](../tag-2/theorie-mqtt.md), [PostgreSQL](theorie-postgres.md).
