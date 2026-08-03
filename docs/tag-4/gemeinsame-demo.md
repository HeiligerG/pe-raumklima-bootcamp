# Gemeinsame Demo-Show (mit AE-Teams)

## :material-target: Ziel

Am Ende der Show (16:30–17:30) hat **jedes Team** (PE + jedes
AE-Team) seine Lösung **live vorgeführt** – die PE-Plattform
liefert Daten, die AE-Apps zeigen sie an. Das Publikum
(bestehend aus den anderen Teams, Trainern, ggf. Gästen) sieht
ein **funktionierendes End-to-End-System** in Aktion.

## :material-clock-outline: Dauer

60 Minuten (16:30–17:30)

## :material-account-multiple: Teilnehmer

- **Alle PE-Gruppen** (1–2 Vertreter pro Gruppe)
- **Alle AE-Gruppen** (1–2 Vertreter pro Team)
- **Trainer-Team** (AE + PE) als Moderation
- **Gäste** (optional, je nach Schulungsumgebung)

## Ablauf

### Phase 1: Begrüssung (5 Min)

Der Trainer (oder ein AE-Team-Vertreter) begrüsst das Publikum
und stellt den Ablauf vor:

```text
Heute zeigen wir, was in 4 Tagen entstanden ist:

1. Die PE-Gruppe zeigt die Plattform (Sensoren, MQTT, DB)
2. Jedes AE-Team zeigt seine App (Dashboard, Verlauf, Live-Daten)
3. Fragen am Ende

Jede Präsentation ist 5-7 Minuten lang. Bitte Fragen aufsparen
bis zum Ende der jeweiligen Präsentation.
```

### Phase 2: PE-Präsentation (5–7 Min, **du!**)

Siehe [Hands-on: Demo-Skript](hands-on-demo-skript.md) für die
einzelnen Schritte. Kurzfassung:

| Min | Inhalt |
|---|---|
| 0:00 | Begrüssung |
| 0:30 | Hardware live (3 ESPs auf dem Tisch) |
| 1:30 | MQTT live (`mosquitto_sub`) |
| 3:00 | Backend live (`curl`) |
| 4:30 | DB live (pgAdmin) |
| 5:30 | Fragen |

### Phase 3: AE-Team-Präsentationen (je 5–7 Min)

Jedes AE-Team zeigt seine App. Üblicher Ablauf:

1. App im Browser öffnen
2. Dashboard zeigen (Sensor-Name, Temperatur, Feuchte, Status)
3. Verlauf zeigen (mehrere Messungen)
4. Live-Daten demonstrieren (Wert ändert sich gerade live)
5. Falls Snapshot-Fallback implementiert: WLAN kurz trennen,
   Daten bleiben sichtbar
6. Fragen

!!! tip "Du bleibst für Support"
    Während die AE-Teams präsentieren, bist du **im Hintergrund
    verfügbar**. Wenn eine App plötzlich keine Daten mehr zeigt
    (z. B. weil der MQTT-Broker kurz weg war), kannst du
    eingreifen: `docker compose logs backend` zeigen, was los
    ist.

### Phase 4: Q&A (5 Min, alle zusammen)

Offene Fragen aus dem Publikum. Häufige Themen:

- "Wie funktioniert die Verbindung zwischen Sensor und App?"
  (Antwort: MQTT als Mittelschicht, Backend macht die API)
- "Was passiert bei einem WLAN-Ausfall?"
  (Antwort: ESP puffert nicht, aber Mosquitto speichert im RAM,
  Backend holt nach)
- "Kann man die Plattform auch zu Hause nutzen?"
  (Antwort: ja, mit Docker und einem öffentlich erreichbaren
  Broker; im Bootcamp-LAN isoliert)
- "Wie viele Sensoren schafft das System?"
  (Antwort: Bootcamp ungetestet; theoretisch hunderte mit
  diesem Setup)

### Phase 5: Abschluss (5 Min)

Der Trainer fasst die Woche zusammen:

- 5 Tage, 2 Teams (PE + AE), ein Endprodukt
- Was gut lief, was nicht
- Ausblick (nächste Iteration?)

## Deine Rolle als PE-Vertreter

Während der Demo-Show:

| Phase | Was du tust |
|---|---|
| Vor der Show (15:30) | Technik-Check, Backup-Video prüfen |
| Während PE-Demo (5–7 Min) | **Du präsentierst** |
| Während AE-Demos (15–20 Min) | **Du stehst bereit für Support** – bei App-Problemen eingreifen |
| Während Q&A (5 Min) | Bei Plattform-Fragen antworten (Technik) |

## Was du NICHT tust

- ❌ Die Apps der AE-Teams **kritisieren** – du lieferst die
  Plattform, sie bauen die Apps. Wenn etwas nicht stimmt: Tech
  diskutieren, nicht Blame.
- ❌ **Improvisieren**, wenn etwas crasht. Lieber: "Lass uns
  nach der Demo draufschauen" und die Backup-Variante zeigen.
- ❌ **Über die Zeit gehen**. 5–7 Min sind das Maximum. Lieber
  kürzer als zu lang.

## Wenn etwas schiefläuft

### Szenario 1: deine PE-Demo crasht

1. Ruhig bleiben, kurz erklären "X funktioniert gerade nicht,
   wir haben ein Backup"
2. Backup-Video zeigen
3. Nach der Demo gemeinsam mit Trainer debuggen

### Szenario 2: AE-Apps zeigen keine Daten

1. Im Hintergrund prüfen: `mosquitto_sub` zeigt Messages? Backend
   log OK? DB hat Einträge?
2. Falls Plattform OK: AE-Team hat vermutlich einen Bug, nicht
   du. Lass sie selbst debuggen.
3. Falls Plattform down: eingreifen, "Wir haben kurz ein Netz-
   werkproblem, wir restarten X".

### Szenario 3: Demo-Show läuft länger als geplant

1. Trainer moderiert. Du sagst nichts, ausser wenn du direkt
   gefragt wirst.
2. Falls nach 17:30 noch nicht fertig: gemeinsam beschliessen,
   welche Präsentationen gekürzt werden.

## Nächster Schritt

Nach der Show: kurze **Retro** im Team (5 Min), dann Tschüss.
[Tag 5 Präsentation](../tag-5/index.md) morgen ist die letzte
Chance zu zeigen, was die Plattform kann.