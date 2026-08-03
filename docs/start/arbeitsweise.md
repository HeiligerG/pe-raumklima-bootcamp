# Arbeitsweise

## Wie das Bootcamp abläuft

Das Bootcamp läuft über fünf Tage (06.–12.08.2026), parallel zum
AE-Bootcamp. Jeden Tag gibt es **zwei feste Joint-Sessions** mit
den AE-Teams, weil wir die Plattform bauen, die sie nutzen werden.

## Tagesrhythmus

| Zeit | Phase | Inhalt |
|------|-------|--------|
| 08:00–08:15 | :material-weather-sunny: Daily | Stand-up im Team |
| 08:15–10:00 | :material-book-open-outline: Input / Theorie | Neues Wissen, oft mit Live-Demo |
| 10:00–10:15 | :material-coffee: Pause | |
| 10:15–12:00 | :material-hammer-wrench: Hands-on | Anwenden: installieren, konfigurieren, testen |
| 12:00–13:00 | :material-food: Mittag | |
| 13:00–15:00 | :material-hammer-wrench: Hands-on (Fortsetzung) oder Joint-Session | |
| 15:15–16:00 | :material-clipboard-check-outline: Checkpoint | Tagesabschluss, was läuft, was nicht |

Die **Joint-Sessions** mit den AE-Teams sind fix:
- **Tag 2 Nachmittag (13:00–15:00):** Datenvertrag klären –
  Welches Topic-Format? Welche Felder im Payload? Welche
  Authentifizierung?
- **Tag 3 Nachmittag (13:00–15:00):** Live-Integration – die
  AE testen ihre App gegen das Backend, wir publishen reale
  Messwerte vom ESP.
- **Tag 4 Nachmittag (16:30–17:30):** Gemeinsame Demo-Show –
  alle Teams präsentieren ihre App live vor allen.

## Rollen

| Rolle | Wer | Verantwortung |
|-------|-----|---------------|
| **Plattformentwickler (PE)** | du, dein PE-Team | Hardware, Broker, Backend, Datenbank |
| **Applikationsentwickler (AE)** | AE-Lernende, AE-Trainer | Web-App, die unsere Plattform nutzt |
| **Trainer** | AE- und PE-Trainer | Coaching, Inhalte, Starthilfe |

## Git-Workflow

Jede Änderung am Code (Firmware, Docker-Config, etc.) geht über
einen **Feature-Branch** und wird mit `--no-ff` in `master`
gemerged. Siehe [Git Basics](git-basics.md) für Details und
`SuvaSense/CODE_OF_CONDUCT.md` für die Konventionen.

Kurzform:

```bash
git checkout -b feat/esp32-initial-flash
# … Änderungen machen, testen …
git add . && git commit -m "feat(esp32): initial flash + serial config"
git checkout master
git merge --no-ff feat/esp32-initial-flash
git branch -d feat/esp32-initial-flash
```

## Wann darfst du Hilfe holen?

| Situation | Empfehlung |
|---|---|
| Du verstehst die Theorie nicht | Trainer fragen, **bevor** du mit Hands-on anfängst |
| Dein Hands-on funktioniert nicht | Erst Logs lesen, dann Mit-PE, dann Trainer |
| Joint-Session steht an | Vorbereitung 5 Min vorher: eigenes Setup prüfen |
| Etwas anderes ist unklar | Frag – lieber einmal zu viel als einmal zu wenig |

## Was tun, wenn es nicht weitergeht?

Im PE-Bootcamp gibt es typische "Stolpersteine" – WLAN reisst
ab, ESP32 flasht nicht, Mosquitto startet nicht. Das ist
**normal**. Die Theorie-Seiten im `projekt/`-Bereich haben am
Ende eine **Häufige-Fehler**-Sektion, und die Trainer haben
Erfahrung mit genau diesen Problemen. Frag früh.

## Nächster Schritt

[Setup & Tools](setup.md) – jetzt wird installiert.