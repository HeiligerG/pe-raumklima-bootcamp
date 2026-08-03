# Git Basics

## Was ist Git?

Git merkt sich jede Änderung an deinem Code. Du kannst jederzeit
zu einer früheren Version zurückkehren. So geht nie Code
verloren, und alle im Team sehen, was wer wann geändert hat.

## Wichtige Begriffe

| Begriff | Bedeutung |
|---------|-----------|
| Repository | Dein Projektordner mit Git-Versionierung |
| Commit | Ein gespeicherter Schnappschuss deines Codes |
| Push | Commits auf GitHub hochladen |
| Pull | Commits von GitHub herunterladen |
| Branch | Ein eigener Entwicklungszweig |
| Merge | Branches zusammenführen |

## Grundbefehle

### Status anzeigen

```bash
git status
```

Zeigt, welche Dateien geändert wurden.

### Änderungen speichern

```bash
git add .
git commit -m "Beschreibung der Änderung"
```

Der Punkt `.` nimmt alle geänderten Dateien. Die Nachricht
beschreibt, was du gemacht hast.

### Auf GitHub hochladen

```bash
git push
```

### Änderungen von anderen holen

```bash
git pull
```

## Feature-Branches

Im PE-Bootcamp arbeiten wir mit **Feature-Branches**. Jede
Änderung kommt auf einen eigenen Branch, wird dort fertig
gemacht, und dann mit `--no-ff` in `master` gemerged.

```bash
# 1. Branch anlegen
git checkout -b feat/esp32-initial-flash

# 2. Code ändern, testen
# ... hier arbeitest du ...

# 3. Änderungen committen
git add .
git commit -m "feat(esp32): initial flash + serial config"

# 4. Branch hochladen
git push -u origin feat/esp32-initial-flash

# 5. Wenn fertig und getestet: in master mergen
git checkout master
git pull                              # aktuellen Stand holen
git merge --no-ff feat/esp32-initial-flash
git push
git branch -d feat/esp32-initial-flash  # lokalen Branch löschen
```

Das `--no-ff` (non-fast-forward) erzwingt einen **Merge-Commit**,
auch wenn `master` linear weitergegangen wäre. So bleibt im
Git-Graph sichtbar, **was** wann passiert ist – sehr hilfreich
beim Debugging.

## Konvention für Branch-Namen

| Prefix | Zweck |
|--------|-------|
| `feat/` | Neue Features (z. B. `feat/mqtt-broker-setup`) |
| `fix/` | Bugfixes (z. B. `fix/wifi-reconnect-loop`) |
| `docs/` | Doku-Änderungen (z. B. `docs/sensor-pinout-diagram`) |
| `refactor/` | Code-Refactorings ohne Funktionsänderung |
| `chore/` | Setup, Tooling, Konfiguration (z. B. `chore/docker-volumes`) |

## Gute Commit-Nachrichten

Schreibe, **was** du geändert hast und **warum** – nicht wie.

!!! tip "Format"
    Wir nutzen das Conventional-Commit-Schema:
    `feat(<scope>): <was>` oder `fix(<scope>): <was>`.

=== "Gut :material-check:"
    ```
    feat(esp32): serial number aus Flash-Speicher lesen
    fix(mqtt): reconnect nach WLAN-Ausfall alle 30s
    docs: README mit Schaltplan ergänzen
    ```

=== "Schlecht :material-close:"
    ```
    Update
    index.html geändert
    Fix
    geht jetzt
    ```

## Häufige Fehler

??? warning "Ich habe `git push` vergessen"
    Kein Problem. Mach es einfach jetzt. Besser spät als nie.

??? warning "Ich habe direkt auf `master` committet"
    Passiert. Für den Bootcamp-Alltag akzeptabel, aber besser ist
    die Feature-Branch-Variante. Der Trainer zeigt dir, wie du
    nachträglich einen Feature-Branch erstellst (siehe CoC §4).

??? warning "Merge-Konflikt"
    Passiert, wenn zwei Personen die gleiche Datei geändert haben.
    Trainer fragen – das lösen wir gemeinsam.

??? warning "Ich habe versehentlich auf master gepusht, aber dort
    sind Commits, die auf GitHub fehlen"
    Kein Problem. `git pull` holt den Stand, dann `git push`.

## Checkliste Git

- [ ] Ich kenne die Befehle `status`, `add`, `commit`, `push`, `pull`
- [ ] Ich weiss, was ein Branch ist und wie ich einen anlege
- [ ] Ich weiss, was ein Commit ist
- [ ] Ich nutze Feature-Branches (nie direkt auf `master` committen)
- [ ] Ich nutze `--no-ff` beim Merge
- [ ] Ich kann Merge-Konflikte erkennen und weiss, dass ich Hilfe holen kann

!!! info "Mehr zu Git"
    Git ist ein grosses Thema. Fürs Bootcamp reichen diese Basics.  
    Alles Weitere lernst du nach und nach. Für tieferes Wissen: [Pro Git
    Buch (kostenlos online)](https://git-scm.com/book/de/v2).