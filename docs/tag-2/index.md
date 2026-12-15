# Tag 2 – Broker und Nachricht nachweisen

## Tagesziel und Voraussetzungen

Du betreibst **Mosquitto aus dem vorhandenen Compose** auf deiner Debian-VM und zeigst zwei zeitlich getrennte Sensor-/Simulationsnachrichten. Du erklärst Topic, Seriennummer, Temperatur/Feuchte und Quelle. **U2 ist ein MQTT-Nachweis, noch kein API-Nachweis.**

Benötigt: Tag-1-Zugang und Werkzeuge, freigegebener Checkout, **gültige private `Backend/.env` vor jedem Compose-Aufruf**, bestätigter Netzweg/Portfreigabe, vorbereiteter Sensor oder zugewiesene Simulator-Kennung. Fehlt die private Vorlage, gezielt beim PE-Trainer anfordern; keine leere Datei als Lösung.

## Ablauf – 390 Arbeitsminuten

| Zeit | Min. Arbeit | Auftrag und Ergebnis |
|---|---:|---|
| 08:00–08:15 | 15 | Stand, offene Voraussetzungen, Rollen verteilen |
| 08:15–09:00 | 45 | [Sensor-/Netzinput](theorie-sensoren.md), [Netzwerk](theorie-netzwerk.md); VM-/Sensorweg im Umgebungsblatt |
| 09:00–09:45 | 45 | [Netzwerk-Praxis Schritte 1–2](hands-on-netzwerk.md): Adresse und seriellen Zugang prüfen; private Vorlage/Schutz vorbereiten |
| 09:45–10:00 | – | Pause |
| 10:00–10:30 | 30 | [MQTT-Input](theorie-mqtt.md): Pub/Sub, Topics, QoS und Retain erklären |
| 10:30–12:00 | 90 | [Broker-Praxis](hands-on-broker.md): Konfliktcheck, Containerstart und eigenes Publish/Subscribe |
| 12:00–13:00 | – | Mittag |
| 13:00–14:15 | 75 | [Sensorverbindung](hands-on-netzwerk.md#3-sensorverbindung-unter-anleitung-prufen-und-anpassen), zwei Nachrichten beobachten; bei Hardwareblocker bezeichnete Simulation |
| 14:15–14:30 | – | Pause |
| 14:30–15:15 | 45 | Reserve/Coaching, Rollenwechsel, zweite Netzgegenprobe |
| 15:15–15:40 | 25 | [U2 vorbereiten/übergeben](schnittstellen.md), Quelle/Felder mit EDB bzw. AE-Trainer verständlich machen |
| 15:40–16:00 | 20 | [Checkpoint](checkpoint.md), sichern und nächste Schritte |

## Arbeitsschritte / erwartete Ausgaben

1. Netzwerk und seriellen Zugang prüfen; Sensor noch nicht als «sendet» ausgeben, bevor Broker läuft.
2. Private Konfiguration prüfen und `dc` nach [Setup](../start/setup.md) definieren. Mit dem vorhandenen Broker-Hands-on nur Mosquitto starten. Erwartet: ein laufender Broker-Service, kein nativer zweiter Broker.
3. Jede Person publiziert und empfängt selbst eine Testnachricht. Erwartet: im Subscriber genaues Topic und Text.
4. Vorbereiteten Sensor unter Anleitung verbinden oder Simulator nutzen. Erwartet: mindestens zwei empfangene vollständige BME680-Nachrichten mit Zeitabstand.
5. U2 aus [Verbindungsvorlage](../vorlagen.md#verbindungspaket-und-ubergabe) liefern; API-Felder bleiben «noch nicht geprüft».

## Selbstcheck / Definition of Done

- [ ] Broker läuft als **Container desselben Compose**, Toolclients sind bedienbar.
- [ ] Private Vorlage fachlich geprüft und gegen versehentliche Git-Aufnahme geschützt.
- [ ] Publish/Subscribe selbst ausgeführt, Laptop-/VM-/Containeradressen auseinandergehalten.
- [ ] Zwei Nachrichten mit Quelle/Zeit/Topic nachgewiesen; keine echten Seriennummern durch Testwerte vermischt.
- [ ] MQTT-QoS 0 der Firmware vs. Backend-Abonnement QoS 1 erklärt, kein Nachtransport versprochen.
- [ ] U2 an EDB und AE-Trainer übergeben bzw. konkreter Ersatz/Empfang dokumentiert.

## Blockadehilfe, Nachweis und Weiter

Bei «connection refused» zuerst Dienst/Port/Adresse prüfen, bei Sensorfehler erst Toolclient gegen denselben Broker testen. Keine Neustartserie, keine Firewallabschaltung. Hilfe steht in [Broker](hands-on-broker.md#hilfe-nach-letzter-erfolgreicher-stufe) und [Netzwerk](hands-on-netzwerk.md#5-diagnose-und-selbstcheck).

Nachweis: `arbeitsnachweis.md`, `verbindung.md` U2 und bereinigter Nachrichtenauszug. U1-Regeln kommen von EDB **vor AE-Tag-2-Statuslogik**, nicht von PE neu erfunden. Nächster Schritt: [Tag 3](../tag-3/index.md), denselben Stack ergänzen. Keine Abendarbeit.
