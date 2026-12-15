# PE Raumklima Bootcamp

Geführter Lernleitfaden für fünf Kurstage: eine **bereitgestellte Debian-VM** übernehmen, den vorhandenen SuvaSense-Compose-Broker starten, denselben Stack ergänzen und Nachricht → DB → REST → Browser nachweisen. Bekannte Firmware ist vorbereitet; Hypervisor-Neuaufbau und Firmwareentwicklung sind keine Pflichtaufgaben. Reale Ausstattung und Zugänge bestätigt das Trainerteam lokal.

## Einstieg und Reihenfolge

- [Überblick](docs/index.md) → [Willkommen](docs/start/willkommen.md) → [Arbeitsweise](docs/start/arbeitsweise.md) → [Setup](docs/start/setup.md).
- [Projekt/Architektur](docs/projekt/ueberblick.md) und [MQTT-/API-Vertrag](docs/projekt/mqtt-vertrag.md).
- [Tag 1](docs/tag-1/index.md): SSH, Linux und Werkzeuge; [Tag 2](docs/tag-2/index.md): Broker/Nachricht U2; [Tag 3](docs/tag-3/index.md): vollständige API U3.
- [Tag 4](docs/tag-4/index.md): Betrieb U5 und Demo-Paket U6; [Tag 5](docs/tag-5/index.md): vorbereitete Demo und Abschluss.
- [Kopierbare Vorlagen](docs/vorlagen.md), [Übergaben U0–U6](docs/zusammenarbeit.md), [Trainer-Vorbereitung/Generalprobe](docs/start/vorbereitung.md), [Changelog](docs/changelog.md).

Täglich **08:00–16:00**, Mittag 12:00–13:00, zwei 15-Minuten-Pausen: **390 Arbeitsminuten**, keine Abendaufgaben. Jede Person führt eigene Schritte aus und zeigt/erklärt Ergebnisse. AE bleibt eigenständig; Tag 4 keine Pflicht-Demo, AE-Tests freiwillig. Getrennte Trainer-Referenz und Datei sichern den AE-Fortschritt.

## Verbindlicher Abstimmungskontext

SuvaSense enthält Firmware, Backend und Compose. AE baut individuelle Web-Apps; EDB erarbeitet Bedarf, Regeln und Tests. Das **neue** EDB-Runbook `edb-raumklima-bootcamp/docs/{projekt,regeln,zusammenarbeit}.md` mit R1 wird vom Trainer lokal bereitgestellt; es ist noch keine veröffentlichte Website bestätigt. Alte AE-EDB-Werte nicht übernehmen. Tatsächlicher Kursablageort und aktive API stehen im gemeinsamen Kursstand.

Private `Backend/.env`-Vorlage und lokale Logins **vor jedem Compose-Aufruf** voraussetzen; Werte niemals in Doku/Nachweise/Git übernehmen. [Setup](docs/start/setup.md) beschreibt Ausschluss, Containerhostnamen und den geprüften Compose-Einstieg. Ergebnisablage liegt separat vom technischen Checkout.

## Dokumentation lokal bauen

Mit vorhandener Python-Umgebung oder einmalig gemäss bestehender Requirements:

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
mkdocs serve
```

Vorschau: `http://localhost:8000`. Strenge Prüfung:

```bash
mkdocs build --strict
```

Das bestehende GitHub-Pages-Deployment ist in `.github/workflows/deploy.yml` definiert. Ein grüner Dokumentationsbuild ist **kein** Nachweis einer Hardware-/Stack-/Browser-Generalprobe. Offene reale Parameter/Prüfschritte stehen in der Trainer-Vorbereitung. Keine Änderungen an AE, EDB oder SuvaSense für dieses Runbook erforderlich.
