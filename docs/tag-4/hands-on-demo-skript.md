# Hands-on: Demo-Skript und U6 vorbereiten

## Ziel und Voraussetzungen – 45 Minuten

Du bereitest **an Tag 4** deinen Beitrag für Tag 5 vor und probst ihn. U6 geht bis Ende Tag 4 an die benannte Moderation. Kein Pflicht-Demoevent heute, keine Probe am Abend. Nutze tatsächlich erreichte Nachweise aus U2/U3/U5; offene Integration darf ehrlich als offen gezeigt werden.

**Zeitprüfung:** Die fünf Teilbudgets unten ergeben `5 + 10 + 5 + 15 + 5 = 45 Minuten`, einschliesslich U6-Übergabe. Die Übergabe ist kein Zusatzblock.

## 1. Slot und eigene Beiträge klären – 5 Minuten

Trainer/Moderation bestätigt reale Personenzahl, Reihenfolge und Dauer nach [Tag 5](../tag-5/index.md#demozeit-nach-realer-gruppengrosse). Jede PE-Person zeigt einen eigenen praktischen Schritt und erklärt ein Ergebnis. Nicht nur eine Vertretung spricht für alle. AE präsentiert einzeln im eigenen Lernweg, EDB einen fachlichen Beitrag; keine spontanen Zusatzaufträge.

## 2. Skript in der Vorlage ausfüllen – 10 Minuten

Kopiere [Demo-Vorlage](../vorlagen.md#demo-und-reflexion) nach `demo.md`. **Illustratives 5-Minuten-PE-Skript**, Dauer an Personenzahl anpassen:

| Zeit im Slot | Aussage und vorbereitete Ansicht |
|---|---|
| 0:00–0:30 | «Wir betreiben diese PE-Lernumgebung; Quelle ist realer Sensor / Simulator.» Tatsächliche Anzahl nennen |
| 0:30–1:30 | Eigene Nachricht mit Topic/Serial und Temperatur/Feuchte im vorbereiteten Subscriber zeigen |
| 1:30–2:30 | Passende DB-Zeile und API-Bundle mit `recorded_at`, `readings.bme680.temp_c/hum_pct` zeigen |
| 2:30–3:30 | Betriebsfall: alte Daten vor/nach Unterbruch und neue Werte nach Start, tatsächliche Lücke erklären |
| 3:30–4:30 | Jede Person benennt eigene Ausführung und einen hilfreichen Diagnoseschritt |
| 4:30–5:00 | Grenze/offene Frage und Übergang zur nächsten Rolle |

Verwende die **bereits geprüften** Befehle/Ansichten aus [Integration](../tag-3/hands-on-integration.md), keine neuen Testpublishes auf echte Serials. `/health` allein ist kein vollständiger Plattformbeleg. Das Backend stellt Daten für Apps bereit, es hostet nicht automatisch jede AE-App.

## 3. Ersatzmaterial lokal sichern – 5 Minuten

Ein bereinigter Screenshot-/Textauszug mit Quelle und Stand genügt; kurzes Video ist optional. Vom **Präsentationsgerät** offline als Datei öffnen, nicht nur einen Netzlink ablegen. Keine env-Werte, Logins oder unbereinigten Verwaltungsansichten aufnehmen.

| Störung | Ruhige Fortsetzung |
|---|---|
| Sensor liefert nicht | Vorbereitete Aufzeichnung mit Herkunft/Zeit zeigen, keine aktuelle Messung behaupten |
| API/Netz nicht erreichbar | Gesicherten Antwort-/DB-Auszug zeigen, «Aufzeichnung, derzeit kein Live-Nachweis» sagen |
| App zeigt andere Struktur | Bereits übergebenen AE-Abgleich benennen, keine öffentliche Schuldzuweisung oder spontane Codeänderung |
| Präsentationsgerät/Beamer klemmt | Moderation nutzt vereinbarte Ersatzdatei/anderes geprüftes Gerät |

Keine Störtests während der gemeinsamen Demo und keine Neustarts als erste Reaktion. Zuständige PE-/Trainerperson diagnostiziert nach Absprache im Hintergrund; Moderation führt weiter.

## 4. Probe mit Gegenprüfung – 15 Minuten

Einmal mit Uhr vorführen, Rollen wechseln und klare Übergänge üben. Gegenprüfer fragt: «Welche Ausgabe belegt genau diese Aussage?» Kürze doppelte Ansichten, nicht den eigenen Beitrag einer Person. Mit vielen Personen zusätzliche Kurzproben in der Reserve staffeln.

Notiere reale Probedauer und Verbesserung. Wenn Live-Teil nicht bereit: bewusst die belegte Teilkette und den nächsten Schritt zeigen. Eine sachlich erklärte Einschränkung ist ein verwendbares Lernergebnis.

## 5. U6 übergeben – 5 Minuten

Moderation/Trainer öffnet Skript und Ersatzmaterial, bestätigt Dauer/Reihenfolge und Empfang. In `demo.md` sowie Übergabeblock Version, Empfänger und Zeitpunkt festhalten. Ende Tag 4 muss das Material bereitliegen, nicht erst am nächsten Morgen neu entstehen.

## Selbstcheck / Hilfe / Weiter

- [ ] Jede Person hat eigenen praktischen Beitrag mit Beleg und geprobter Erklärung.
- [ ] Quelle/Umgebung/Stand und bekannte Grenzen sind sichtbar, keine Geheimnisse.
- [ ] Ersatzdatei am geplanten Gerät geöffnet; Ausfallsatz und Zuständigkeit klar.
- [ ] U6 Ende Tag 4 übergeben/Empfang dokumentiert.

Bei fehlender Nachweiskette mit PE-Trainer den ehrlichen Teilumfang festlegen, nicht eine erfolgreiche Generalprobe erfinden. **Weiter:** [freiwillige Zusammenarbeit Tag 4](gemeinsame-demo.md) oder [Checkpoint](checkpoint.md) → [Präsentation Tag 5](../tag-5/praesentation.md).
