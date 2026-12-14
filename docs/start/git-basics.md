# Git Basics

## Was Git speichert – und was nicht

Ein **Repository** ist ein versionierter Ordner. Ein **Commit** speichert ausgewählte Änderungen, ein **Branch** trennt Arbeitslinien. `push` überträgt Commits, `pull` holt und integriert Änderungen. Git schützt nur tatsächlich gespeicherte Stände; es ist keine automatische Sicherung von allem.

SuvaSense liefert die technische Grundlage. Für diese Woche ist **keine Firmware-/Backendänderung** nötig. Halte den freigegebenen Code standfest; während des Betriebs kein unbesprochenes Update. Private Laufzeitdateien gehören nie in Commits. Den [wirksamen Ignore-Schutz](setup.md#private-laufzeitkonfiguration-vor-dem-ersten-compose-aufruf) prüfst du vor dem Kopieren und ergänzt ihn nur bei Bedarf lokal.

## Optional: eigene Ergebnisdateien versionieren

Du kannst deine tatsächlich angelegten, bereinigten Dokumente in einem **separaten** lokalen Ergebnisrepo versionieren. Eine Kopie im vorhandenen Kursordner genügt ebenfalls. **Laptop, Bash, im bereits erstellten `PE-Ergebnisse`-Ordner:**

```bash
git init
git switch -c docs/pe-evidence
git status --short
```

Erst nachdem du `umgebung.md` und `arbeitsnachweis.md` aus den Vorlagen erstellt und auf Geheimnisse geprüft hast:

```bash
git diff
git add -- umgebung.md arbeitsnachweis.md
git diff --cached --stat
git diff --cached
git commit -m "docs: record VM setup evidence"
```

Bei neu erstellten Dateien zeigt `git diff` vor dem Stagen noch keinen Inhalt: öffne sie im Editor. `--cached` zeigt die zur Aufnahme ausgewählten Inhalte. **Keine pauschale Aufnahme mit `git add .`**, insbesondere nicht in SuvaSense. Dumps, `.env`, Passwörter, private Screenshots und vollständige Logs bleiben ausserhalb dieser Ablage.

## Zusammenarbeit ohne ungewollte Veröffentlichung

Trainer bestätigt Zielrepo, Zugriffsrechte und Kursregeln, **bevor** ihr etwas hochladet. Kein verpflichtender Push/Merge in SuvaSense und kein erfundener Firmware-Featurebranch. Bei einem tatsächlich beauftragten Dokumentations-PR Branch und einzelne geprüfte Dateien verwenden; Mergeverfahren folgt dem jeweiligen Repo.

Bei Konflikten oder versehentlich gestagter Konfiguration: nicht pushen, Trainer holen. `git restore --staged -- DATEIPFAD` nimmt eine Datei aus der Auswahl, löscht aber keine Arbeitsdatei. Ein bereits veröffentlichter Zugangswert muss durch die zuständige Person ersetzt werden; ein Löschcommit allein genügt nicht.

## Selbstcheck

- Kannst du den Unterschied zwischen Arbeitsdatei, Staging und Commit erklären?
- Zeigt `git status --short` nur die beabsichtigten Ergebnisse?
- Hat die Sicherung einen bekannten Ort, und lässt sie sich öffnen?

Vertiefung: [Pro Git](https://git-scm.com/book/de/v2). Weiter: [Tag 1](../tag-1/index.md).
