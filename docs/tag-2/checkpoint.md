# Checkpoint Tag 2

## Zeigen und erklären – 15:40–16:00

Kurzprüfungen beginnen bei Bedarf schon in der Reserve. Jede Person zeigt eigene Pub/Sub-Arbeit und erklärt:

- Welcher Broker läuft wo? Warum keine native zweite Installation?
- Welche Nachricht stammt von Sensor, welche von Simulation? Welche Serial/Empfangszeiten belegen das?
- Warum erhält Firmware `broker` nur den Host, das Backend aber eine `tcp://`-URL?
- Warum bedeutet Backend-QoS 1 nicht, dass nach WLAN-Ausfall alle Firmwarewerte nachkommen?

## Selbstcheck / DoD

- [ ] Gültige private Konfiguration liegt vor jedem Compose-Aufruf vor; lokaler Git-Ausschluss geprüft.
- [ ] Broker aus demselben Compose läuft, eigener Testtopic-Publish ist empfangen.
- [ ] Mindestens zwei Sensor-/Simulationsnachrichten mit Zeitabstand und vollständigem BME680-Objekt.
- [ ] U2 enthält Quelle, Topic, Serial, Werte und Betriebsansprechperson; EDB/AE-Trainer kann Stand öffnen oder Empfang ist konkret offen.
- [ ] Keine Backend-/DB-/API-Fertigstellung behauptet, keine Seriennummer neu vergeben.

`verbindung.md` und Arbeitsnachweise sichern/öffnen. Bei Blockade letzte erfolgreiche Stufe und nächste Handlung mit PE-Trainer festhalten; kein Nachholen am Abend. Trainer-Beispieldatei ist kein eigener MQTT-Nachweis.

**Nächster Schritt:** [Tag 3](../tag-3/index.md): denselben Stack um Backend/DB/pgAdmin ergänzen, Ingest/REST/Browser prüfen. Trainer entscheidet rechtzeitig vor AE-Live-Anbindung über PE oder Referenz.
