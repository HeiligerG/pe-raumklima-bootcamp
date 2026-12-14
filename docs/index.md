# PE Raumklima Bootcamp

In fünf Tagen übernimmst du eine bereitgestellte **Debian-VM**, betreibst darin die Sensorplattform und zeigst den Weg einer Nachricht bis zur REST-API. Linux, Netzwerk, MQTT, Docker und PostgreSQL lernst du Schritt für Schritt am vorhandenen SuvaSense-Projekt. Vorkenntnisse sind nicht erforderlich.

```mermaid
graph LR
    S[Vorbereiteter Sensor oder Simulator] -->|MQTT| M[Mosquitto]
    M --> B[Go-Backend]
    B --> D[(PostgreSQL)]
    B -->|REST| A[AE-Web-App]
```

## Hier anfangen

1. [Willkommen](start/willkommen.md) und [Arbeitsweise](start/arbeitsweise.md) lesen.
2. [Setup](start/setup.md) zusammen mit [Tag 1](tag-1/index.md) durchführen, nicht am Vorabend.
3. [Vorlagen](vorlagen.md) lokal kopieren und während der Arbeit ausfüllen.
4. Pro Tag die Hands-on-Seiten in der angegebenen Reihenfolge bearbeiten und das Ergebnis im Checkpoint **zeigen und erklären**.

| Tag | Dein konkretes Ergebnis | Einstieg |
|---|---|---|
| 1 | Eigener SSH-Zugang, Umgebungsblatt, geprüfte Werkzeuge | [Debian übernehmen](tag-1/index.md) |
| 2 | Broker im Container, beobachtete Nachricht, U2 | [MQTT anwenden](tag-2/index.md) |
| 3 | Stack, DB, Ingest, REST und zweiter Laptop nachgewiesen, U3 | [Datenweg integrieren](tag-3/index.md) |
| 4 | Laufzeit-, Ausfall- und Wiederanlaufprotokoll U5, Demo-Paket U6 | [Betrieb prüfen](tag-4/index.md) |
| 5 | Eigener Plattformbeitrag, Fragen, Reflexion und Abschlussablage | [Demo und Abschluss](tag-5/index.md) |

## Ein Produkt, eigenständige Lernwege

EDB untersucht den Bedarf und prüft fachliche Erwartungen. Jede AE-Person baut ihre eigene Web-App. PE betreibt die eigene Lernplattform; Trainer sichern AE mit einer **getrennten Referenz** und Dateidaten ab. Es gibt keine zusätzlichen verpflichtenden AE-Sitzungen und kein Pflicht-Demoevent an Tag 4.

**Zeit:** täglich 08:00–16:00, Mittag 12:00–13:00, Pausen 09:45–10:00 und 14:15–14:30: **390 Arbeitsminuten**, einschliesslich Inputs, Nachweisen und Reserve. Keine Abendaufgaben.

## Schnellzugriff

- [Projektauftrag](projekt/ueberblick.md) · [Architektur](projekt/architektur.md) · [Sensorreferenz](projekt/sensoren.md)
- [MQTT-Vertrag und Feldzuordnung](projekt/mqtt-vertrag.md)
- [Übergaben U0–U6](zusammenarbeit.md) · [kopierbare Ergebnisvorlagen](vorlagen.md)
- [Vorbereitung für Trainer](start/vorbereitung.md) · [Ausführungsentscheidung](adr/0001-lernplattform.md) · [Changelog](changelog.md)

!!! note "Dokumentation ist noch keine Generalprobe"
    Serverbestand, VM-Ressourcen, Netzadressen, private Konfigurationsvorlage und Betreuung werden lokal bestätigt. Ein Dokumentationsbuild beweist keinen erfolgreichen Sensor-/Stack-/Browserlauf.
