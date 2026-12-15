# Changelog

Alle relevanten Änderungen dieses Runbooks werden hier nach [Keep a Changelog](https://keepachangelog.com/de/1.1.0/) dokumentiert.

## [Unreleased]

### Added

- Kopierbare Vorlagen für Umgebung, eigene Arbeit, Verbindungspaket, Betriebs-/Testnachweis und Demo mit einfacher lokaler Ergebnisablage.
- Abgestimmte Übergaben U0–U6, getrennte Trainer-Referenz und Vorbereitungsliste mit offenen realen Parametern und Generalproben.
- ADR-0001 zum durchgehenden Debian-VM-/Compose-Aufbaupfad.

### Changed

- Tag 1–5 mit 390 Minuten im Rahmen 08:00–16:00, Tageszielen, eigenen Schritten, erwarteten Ausgaben, Selbstchecks und gestufter Hilfe konkretisiert.
- Bestehende Theorie zu Sensoren, Linux, Netzwerk, MQTT, Docker, Datenbank und Datenweg mit dem aktuellen Code und der praktischen Reihenfolge abgeglichen.
- Tag 2 liefert einen MQTT-Nachweis; Tag 3 ergänzt denselben Stack und prüft DB, Ingest, REST und Browser vom anderen Laptop.
- Demo auf Tag 5 mit real zu bestätigender Gruppengrösse ausgerichtet; U6 liegt Ende Tag 4 vor und AE-Tests bleiben freiwillig.

### Fixed

- Compose-Kurzfunktion `dc` schrittweise erklärt, vorhandene wirksame Git-Ignore-Regeln bei der Konfigurationsprüfung berücksichtigt und Demo-Teilbudgets auf 45 Minuten abgestimmt.
- Widersprüche bei Host/VM/Container, tatsächlichen Compose-Ports, Sensorliste, PushBundle-Feldern und DB-Spalten korrigiert.
- Firmwarekonfiguration an Bootloaderfenster, getrennten Brokerhost/Port und Factory-Seriennummern angepasst.
- Unbelegte QoS-/Nachtransport-, Deduplizierungs-, Memory-Leak-, Antwortzeit- und Timeshift-/VM-Snapshot-Aussagen durch überprüfbare begrenzte Nachweise ersetzt.
- Alte Kalenderdaten, widersprüchliche gemeinsame Pflichttermine und verwaiste Trainerverweise bereinigt; aktuelle R1-Regelquelle im lokal bereitgestellten EDB-Runbook benannt.

### Removed

- Native Broker-Doppelinstallation als Pflichtpfad, unangeleitete Hardware-/Firmwareaufträge und verpflichtende Abend-/Freizeitnachweise.

### Security

- Private Backend-Konfiguration bereits vor isoliertem Brokerstart vorausgesetzt, lokaler Git-Schutz und sichere Werteprüfung ohne Veröffentlichung beschrieben.
- Standardbenutzer mit sudo statt Root-SSH-Freigabe/Root-Shell; keine blinde Netzabschaltung, Subnetzscans oder routinemässige Datenlöschung.
- Störtests auf freigegebene eigene Umgebung begrenzt und privates Backup mit getrenntem Restoreziel statt Überschreiben der aktiven Datenbank eingeführt.
