# Hands-on: Demo-Skript vorbereiten

## :material-target: Ziel

Du hast am Ende dieses Hands-on ein **fertiges Demo-Skript**
für die gemeinsame Demo-Show um 16:30–17:30. Du weisst genau,
**wer was zeigt**, in welcher **Reihenfolge**, und was du bei
**Problemen** tust.

## :material-clock-outline: Dauer

45 Minuten (inkl. einer Probe-Demo)

## :material-book-open-outline: Voraussetzungen

- Stresstest bestanden (oder übersprungen mit Begründung)
- Docker-Stack läuft stabil
- Mindestens 3 ESPs mit Daten

## Schritt 1: Demo-Zeitplan mit den AE-Teams absprechen

Die Demo-Show umfasst **alle Teams** (PE + AE). 30 Min für
~3 AE-Teams + 1 PE-Team = 4 Präsentationen. Jede: 5–7 Min.

**Sprecht euch 30 Min vorher ab:**

- Wer präsentiert zuerst?
- Welche Reihenfolge?
- Soll jeder zeigen: Hardware, App, oder beides?

Für die PE-Präsentation (deine):

| Min | Inhalt | Wer |
|---|---|---|
| 0:00–0:30 | Begrüssung: "Wir sind das PE-Team, wir liefern die Daten" | du |
| 0:30–1:30 | Hardware live zeigen: 3 ESPs auf dem Tisch, RGB-LEDs blinken | du |
| 1:30–3:00 | Live-Daten: `mosquitto_sub` zeigt MQTT-Traffic | du |
| 3:00–4:30 | Backend live: `curl /health`, `curl /api/v1/sensors` | du |
| 4:30–5:30 | DB live: pgAdmin öffnen, neueste Readings zeigen | du |
| 5:30–6:00 | Fragen | alle |

Insgesamt **6 Min**, am Ende Zeit für Fragen.

## Schritt 2: Demo-Skript ausarbeiten

Schreib das Skript als Notiz in deine Zwischenablage oder auf
eine Karteikarte. Hier eine Vorlage:

```text
DEMO-SKRIPT: PE-TEAM
=========================================

0:00 [Begrüssung, 30s]
"Wir sind das PE-Team. Wir liefern die Sensor-Plattform,
  die alle AE-Apps konsumieren. Wir zeigen euch live, wie
  unsere 3 ESP32 alle 10 Sekunden Sensordaten an das
  SuvaSense-Backend schicken."

0:30 [Hardware, 60s]
"Hier sind unsere 3 ESPs mit BME680, MPU6050 und VEML7700.
  Die grüne LED zeigt: online. Die blaue: gerade am publishen.
  [ESP kurz vom Strom nehmen, wieder einstecken – die LED
  springt zurück]"

1:30 [MQTT live, 90s]
  Terminal 1: mosquitto_sub -t 'suva/+/data' -v
"Das hier ist der MQTT-Traffic in Echtzeit. Wir sehen gerade
  3 Sensoren, die alle 10 s ihre BME680-Daten publishen.
  Jede Message ist ein JSON-Payload mit Temperatur und
  Feuchte. [Mit Maus auf eine Message zeigen]"

3:00 [Backend live, 90s]
  Terminal 2: curl http://localhost:8080/api/v1/sensors
  "Das Backend persistiert jede MQTT-Message in Postgres
  und stellt eine REST-API für die AE-Apps bereit. Hier
  seht ihr die Liste der Sensoren. [JSON zeigen]"

  curl http://localhost:8080/api/v1/sensors/SN12345/readings?page=1&page_size=3
  "Die letzten 3 Messungen des ersten Sensors, im Push-Bundle-
  Format. Die AE-Apps nutzen exakt diese Endpoints."

4:30 [DB live, 60s]
  Browser: pgAdmin
  Tabelle: readings
  "In pgAdmin seht ihr die Postgres-DB. Jede Zeile ist
  eine Messung. Wir haben jetzt X Readings in der DB,
  alle sauber persistiert. [Refresh-Button klicken, neue
  Zeile erscheint live]"

5:30 [Fragen]
  "Fragen?"

6:00 [Übergang]
  "Danke. Die AE-Apps sind jetzt live auf unserer Plattform.
  Wir bleiben hier für Support."
```

## Schritt 3: Probe-Demo (zwingend!)

Laufe das Skript **einmal komplett durch**, bevor die echte
Demo-Show losgeht. Achte auf:

- **Timing:** wie lange brauchst du wirklich? 5 Min? 7 Min?
  Anpassen, falls nötig.
- **Übergänge:** wo klickst du? Welche Tabs sind offen?
  Vorbereiten.
- **Peinlichkeiten:** Funktioniert alles? Oder crasht eine
  Demo-Komponente?

!!! warning "Probe-Demo ist Pflicht"
    Eine "Live-Demo" ohne Probe ist russisches Roulette mit
    deinem Ruf. Lieber 30 Min vorher einmal trocken laufen,
    als im Publikum stottern.

## Schritt 4: Backup-Pläne vorbereiten

Was tun, wenn X kaputt geht? Liste für **jeden** Fall:

| Was kann kaputtgehen? | Symptom | Backup-Plan |
|---|---|---|
| ESP32 hat WLAN verloren | LED rot, keine Messages | Mit Hotspot verbinden, neuen 5-Sek-Fenster-Workflow |
| Mosquitto antwortet nicht | `mosquitto_sub` zeigt nichts | `docker compose restart mosquitto` |
| Backend-Health schlägt fehl | `curl /health` rot | `docker compose restart backend` |
| Postgres weg | pgAdmin zeigt nichts | `docker compose restart postgres` |
| Komplett tot | nichts geht | Backup-Demo: vorher aufgenommenes Video zeigen |
| Demo-Show vorbei | "Wir hatten Probleme mit X" | Daten aus dem Snapshot zeigen, ehrlich kommunizieren |

!!! tip "Backup-Video"
    Nimm **vorher** (vor der Joint-Demo) ein 30-Sekunden-Video
    von deinem funktionierenden Setup auf (Handy oder Screen
    Recorder). Falls die Live-Demo crasht, zeigst du das Video.
    Lieber ehrlich sein als improvisieren.

## Schritt 5: Technik-Check vor der Show

15 Min vor der Demo-Show:

- [ ] Laptop-Akku ≥ 80 % (oder am Strom)
- [ ] Beamer getestet (Auflösung, Spiegelung)
- [ ] Browser-Tabs vorbereitet (mosquitto_sub, curl, pgAdmin)
- [ ] Terminal-Fenster lesbar (Schriftgrösse ≥ 16 pt)
- [ ] Backup-Video bereit
- [ ] Snapshot der VM gemacht
- [ ] Trainer fragen, ob der WLAN-AP stabil ist
- [ ] Wasser trinken, ruhig bleiben

## Schritt 6: Während der Show

**Ruhig bleiben.** Auch wenn etwas crasht, ist das eine Lern-
Gelegenheit. Lieber ehrlich "X funktioniert gerade nicht, wir
schauen es nach der Demo an" als hektisch werden.

**Bei Fragen aus dem Publikum:** kurz antworten, nicht ausschweifen.
Die Demo ist auf 5–7 Min begrenzt; Detail-Diskussionen nach
der Show.

## Verifikation

Am Ende dieser Hands-on hast du:

- [ ] Demo-Zeitplan mit den AE-Teams abgesprochen
- [ ] Demo-Skript geschrieben (Stichwortkarten oder Notizen)
- [ ] Probe-Demo komplett durchgelaufen, ohne Crashes
- [ ] Backup-Pläne für 6 Worst-Case-Szenarien
- [ ] Backup-Video aufgenommen
- [ ] Technik-Checkliste abgehakt

## Häufige Probleme

??? failure "Probe-Demo zeigt: eine Komponente funktioniert nicht"
    Jetzt ist die richtige Zeit zum Fixen. Nicht "später".
    Später = vor dem Publikum.

??? failure "Beamer zeigt Terminal zu klein"
    Schriftgrösse VOR der Demo auf 18–20 pt setzen. Hell auf
    dunkel ist besser lesbar als umgekehrt.

??? failure "Backup-Video ist 30 s lang – das reicht nicht"
    Lieber 1 Min aufnehmen. Ihr könnt das Video pausieren und
    erklären, was im Bildschirm zu sehen ist.

## Was du NICHT machst (heute)

- ❌ Neue Features einbauen
- ❌ Code refactoren
- ❌ Tests schreiben

Heute ist **Showtime-Vorbereitung**, nicht Entwicklung.

## Nächster Schritt

Zurück zum [Tagesplan](index.md) → [Gemeinsame Demo-Show](gemeinsame-demo.md).