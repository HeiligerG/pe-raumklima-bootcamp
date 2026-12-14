# Projektübersicht

## Dein PE-Auftrag

Baue die eigene Lernplattform auf einer **bereitgestellten Debian-VM** auf und weise den Datenweg **Sensor/Simulator → MQTT → Backend → PostgreSQL → REST → Browser** nach. Zeige und erkläre eigene praktische Arbeit. Du entwickelst keine neue Firmware, kein Backendfeature und keinen Mockserver.

| Trainer stellt bereit | Du führst selbst aus |
|---|---|
| Server/VM, Rechte, bestätigte Netz-/Ressourcenangaben | Zugang, Linux-Grundbefehle, Netzweg und Werkzeugprüfung |
| Bekannte Firmware, beschriftete Geräte, private Konfigurationsvorlage | Verbindungseinstellungen prüfen/anpassen, Nachricht empfangen und erklären |
| Freigegebener SuvaSense-Stand | Vorhandenen Compose-Broker starten, denselben Stack ergänzen, DB/API prüfen |
| Getrennte Referenz, Coaching und lokale Rückfallebene | Eigene Diagnose, Betriebs-/Wiederanlaufnachweis und Demo-Beitrag |

Bereits vorbereitete Teile bleiben als solche erkennbar. Hardwaredefekte und Flashen gehen an Trainer. Der genaue Serverbestand ist lokal zu bestätigen, nicht aus diesem Runbook abzuleiten.

## Gemeinsames Produkt, klare Grenzen

- **EDB:** Bedarf, priorisierte Anforderungen, Regelprüfung und Soll/Ist-Tests.
- **PE:** Plattformbetrieb, technische Nachweise und verständliche Übergaben.
- **AE:** jede Person eine eigene Web-App, REST statt direktem MQTT-/DB-Zugriff.
- **Trainer:** Umgebung, Betreuung, Plattformfreigabe und rechtzeitiger Rückfall.

Temperatur/Feuchte und Verlauf gehören zum vorhandenen Produkt. Der Temperaturstatus folgt **R1 aus dem neuen EDB-Runbook**, Feuchte bleibt Anzeige. Keine CO₂-ppm-Ableitung aus BME680-Gaswerten, keine zusätzlichen Automatisierungs-/Benachrichtigungsaufträge. Siehe [Zusammenarbeit](../zusammenarbeit.md).

## Etappen und Mindestnachweise

| Tag | Ergebnis | Beleg |
|---|---|---|
| [1](../tag-1/index.md) | Arbeitsfähige VM | Eigener SSH-Zugang, Umgebungsblatt, Versionen |
| [2](../tag-2/index.md) | Compose-Broker | Zwei zeitlich getrennte Nachrichten, Topic/Payload und Quelle erklärt; U2, noch keine API |
| [3](../tag-3/index.md) | Vollständiger Stack | Nachricht in DB und PushBundle, Sensorliste, zweiter Laptop/Browser; U3 |
| [4](../tag-4/index.md) | Betrieb geprüft | Laufzeit, alte/neue Daten nach Unterbruch, Lücken und Rückfall; U5/U6 |
| [5](../tag-5/index.md) | Vorbereitetes Ergebnis zeigen | Eigener Beitrag jeder Person, ehrliche Quellen/Grenzen, Abschlussablage |

U3 muss **vor AE-Live-Anbindung** technisch geprüft sein. Ist PE noch nicht bereit, wählen Trainer rechtzeitig die getrennte Referenz oder Datei. PE arbeitet an eigenen offenen Schritten weiter. Kein unangekündigter API-Wechsel, kein AE-Zusatztermin, kein Pflicht-Demoevent Tag 4.

## Werkzeuge und Referenzen

`ssh` verbindet zum VM-Terminal, `mosquitto_pub/sub` prüfen MQTT, Docker/Compose steuert Container, SQL prüft DB-Daten, `curl` und Browser prüfen HTTP. Du lernst sie in dieser Reihenfolge kennen. Ergebnisse liegen in den [lokalen Vorlagen](../vorlagen.md), nicht in einem geheimnishaltigen SuvaSense-Commit.

- [Architektur](architektur.md): Hosts, Container, Datenweg und Ports.
- [Sensoren](sensoren.md): Messgrössen und Grenzen.
- [MQTT-Vertrag](mqtt-vertrag.md): tatsächlicher Payload und API-Zuordnung.
- [Trainer-Vorbereitung](../start/vorbereitung.md): noch offene reale Parameter/Generalprobe.
