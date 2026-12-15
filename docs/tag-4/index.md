# Tag 4 – Betrieb prüfen und Demo vorbereiten

## Tagesziel und Voraussetzungen

Du protokollierst begrenzte Aussagen zum Betrieb: kontinuierliche Nachrichten, DB-Zunahme je Sensortyp, bestehende Daten und neue Werte nach Unterbruch. Du lieferst **U5** an PE-Trainer/EDB und **U6 bis Ende Tag 4** an die Moderation. Es gibt heute **kein gemeinsames Pflicht-Demoevent** und keine Abendarbeit.

Benötigt: eigene freigegebene Umgebung mit Tag-3-Nachweis oder klar benannten offenen Stufen, angekündigtes Testfenster, getrennte Referenz, zugewiesene Sensor-/Simulatorserials, lokale Ergebnisablage und Betreuung. Drei echte Sensoren sind keine Voraussetzung: verfügbare Hardware durch bezeichnete laufende Simulatoren ergänzen.

## Ablauf – 390 Arbeitsminuten

| Zeit | Min. Arbeit | Auftrag und Ergebnis |
|---|---:|---|
| 08:00–08:15 | 15 | Offene Schritte priorisieren, Testfenster/Freigabe und Rollen klären |
| 08:15–09:15 | 60 | Offene Kernschritte Tag 3 abschliessen bzw. eng begrenzt diagnostizieren |
| 09:15–09:45 | 30 | [Betriebsinput](theorie-stresstest.md): Soll, Messung und Grenzen verstehen |
| 09:45–10:00 | – | Pause |
| 10:00–11:30 | 90 | [Betriebstests 1–5](hands-on-stresstest.md): kontinuierlicher Lauf inkl. 30 Min. Beobachtung, kontrollierter Wiederanlauf |
| 11:30–12:00 | 30 | Nachweise vergleichen, Lücken/U5 dokumentieren, Rollenwechsel |
| 12:00–13:00 | – | Mittag |
| 13:00–14:00 | 60 | [Backup/getrennter Restore](hands-on-stresstest.md#6-backup-und-getrennter-restore), Betriebsweg gegenprüfen; U4-Rückfragen falls verfügbar |
| 14:00–14:15 | 15 | U5 an PE-Trainer und EDB verständlich übergeben |
| 14:15–14:30 | – | Pause |
| 14:30–15:15 | 45 | [Demo-Skript/Probe](hands-on-demo-skript.md), eigene Beiträge und Rückfall U6 |
| 15:15–15:40 | 25 | Reserve/Coaching, Material vom Präsentationsgerät öffnen, U6-Empfang |
| 15:40–16:00 | 20 | [Checkpoint](checkpoint.md), sichern, Stand für Tag 5 festhalten |

## Arbeitsschritte / erwartete Ausgaben

1. Im [Testprotokoll](../vorlagen.md#betriebs-und-testprotokoll) Soll und Ausgangszustand erfassen. Eigene Umgebung bestätigen; keine Referenz-/Hoststörung.
2. Laufende echte/simulierte Quellen beobachten. Erwartet: wiederholte Nachrichten und Zunahme von **BME680-Zeilen je Testserial**, keine Gleichsetzung aller DB-Zeilen mit Publishes.
3. Unterbruch ankündigen und nur eigenen Sensor bzw. Backend testen. Erwartet: alte DB-Werte weiter lesbar und nach Wiederanlauf **neue** Werte; mögliche Lücken dokumentiert.
4. Dump geschützt sichern und in getrenntem DB-Ziel prüfen. Erwartet: lesbare Sicherung und konkret protokollierte Restorewerte oder offen benannter fehlender Restore.
5. U5 erklären; Demo-Aussagen nur aus tatsächlichen Nachweisen ableiten, U6 öffnen/proben/übergeben.

## Selbstcheck / Definition of Done

- [ ] Eigene Ausführung und Gegenprüfung jeder Person sichtbar, Testfenster bestätigt.
- [ ] Mindestens 30 Minuten kontinuierlicher Lauf mit tatsächlichen Quellen, Intervall und Ressourcenverlauf protokolliert oder Abweichung/Blockade konkret dokumentiert.
- [ ] Nachrichtenzahl und DB-Zeilen nach Typ getrennt, Vorher/Unterbruch/Nachher nachgewiesen.
- [ ] Kein pauschales Memory-Leak-/Latencyurteil, keine Nachliefergarantie, keine Routinedatenlöschung.
- [ ] Backupumfang und Restoreergebnis ehrlich dokumentiert; U5 an PE-Trainer/EDB.
- [ ] Jede Person hat eigenen Demo-Anteil; U6 Ende Tag 4 bei Moderation, Ersatzmaterial lokal erreichbar.

## Hilfe, Nachweis und Weiter

Bei fehlender Voraussetzung mit Betreuung Umfang begrenzen und offene Stufe kennzeichnen. Ressourcenanstieg zuerst beobachten und Last/Logs vergleichen, nicht sofort als Leak etikettieren. Bei unsicherem Störtest **nicht ausführen**, Freigabe klären. [Diagnosetabelle](hands-on-stresstest.md#7-auswerten-und-u5-ubergeben) nutzen.

Nachweis: `betrieb.md`, `demo.md`, bereinigte Messauszüge; private Dumps nicht in die teilbare Ablage. AE-Tests sind heute [freiwillige Angebote](gemeinsame-demo.md), EDB bleibt in der fachlichen Prüfrolle, kein technischer Ersatzsupport.

**Weiter:** [Tag 5 – Demo und Abschluss](../tag-5/index.md).
