# Willkommen

Du baust diese Woche eine **Lernplattform** auf: Ein vorbereiteter ESP32 oder ein bezeichneter Simulator liefert MQTT-Nachrichten. Mosquitto verteilt sie, das Backend speichert sie in PostgreSQL und stellt sie über HTTP bereit. Du führst selbst praktische Schritte aus und erklärst, was die beobachtete Ausgabe belegt.

## Dein Material

- Laptop mit Terminal/SSH-Client und Browser; ein vorhandener Texteditor genügt, VS Code ist optional.
- Zugewiesene Debian-VM auf dem bereitgestellten Server, Standardbenutzer mit `sudo`, Netzangaben und Betreuung.
- Vorbereiteter Sensor mit bekannter Firmware und Seriennummer, USB-**Daten**kabel und serieller Monitor (115200 Baud).
- Freigegebener SuvaSense-Stand und eine **private, passende Konfigurationsvorlage** vom Trainer.
- Lokaler Ergebnisordner nach [Vorlagen](../vorlagen.md).

Firmware flashen, Hardware reparieren und den Hypervisor neu aufbauen sind keine Pflichtaufgaben. Du prüfst die Sensorverbindung und änderst freigegebene Verbindungseinstellungen unter Anleitung selbst.

## Lernen am Ergebnis

Beispiel: Du abonnierst `suva/+/data`, empfängst eine Nachricht und erklärst Seriennummer, Temperatur und Feuchte. Das beweist MQTT-Empfang an diesem Broker, **noch nicht** Speicherung oder API. Diese weiteren Stufen folgen Tag 3. QoS und Wiederanlauf lernst du ohne ein unbelegtes Versprechen verlustfreier Übertragung kennen.

Fragen sind willkommen. Bei fehlendem Zugang oder unsicherer Änderung fragst du sofort; nach etwa zehn Minuten Stillstand nutzt du die [Hilfestufen](arbeitsweise.md#hilfe-bei-blockaden). AE und EDB übernehmen nicht deine technische Einrichtung.

**Weiter:** [Arbeitsweise](arbeitsweise.md) → [Setup](setup.md) → [Tag 1](../tag-1/index.md).
