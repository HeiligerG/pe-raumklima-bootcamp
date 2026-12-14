# Arbeitsweise

## Tagesrhythmus und eigene Arbeit

08:00–16:00 mit Mittag 12:00–13:00 und Pausen 09:45–10:00 / 14:15–14:30 ergibt täglich **390 Arbeitsminuten**. Inputs sind kurze Erklärungen direkt vor der Anwendung. Reserve gehört in den Kurstag, nicht in den Abend. Die Tagesseiten geben die Reihenfolge vor.

Zu Beginn jedes Blocks lest ihr Auftrag und erwartete Ausgabe. Verteilt **Ausführen** (selbst tippen/konfigurieren) und **Gegenprüfen** (Ausgabe mit Erwartung vergleichen). Wechselt nach einem abgeschlossenen Schritt oder spätestens nach etwa 30 Minuten. Jede PE-Person führt jeden Tag eigene praktische Schritte aus und erklärt ihr Ergebnis; eine Person bedient nicht die ganze Woche das Terminal. Bei Einzelarbeit prüft der Trainer kurz gegen.

| Tag | Möglicher Wechsel bei zwei Personen |
|---|---|
| 1 | A prüft SSH/Netz, B Werkzeuge; danach beide eigenen Zugang vorführen |
| 2 | A startet Broker, B publiziert/abonniert; Wechsel bei Sensorkonfiguration und Gegenprobe |
| 3 | A prüft Stack/DB, B Nachricht/API; Wechsel beim Nachvollziehen vom zweiten Laptop |
| 4 | A führt Laufzeittest, B protokolliert; B führt Wiederanlauf, A prüft bestehende/neue Daten |
| 5 | Beide zeigen und erklären ihren eigenen vorbereiteten Beitrag |

Bei mehr Personen Aufgaben in kleine Schritte teilen und zusätzliche Nachweisrunden innerhalb der Reserve planen, nicht nur mehr Zuschauende einsetzen.

## Ergebnis statt Häkchen

Führe pro Block die [Kurzvorlage](../vorlagen.md#arbeitsnachweis-und-umgebung) weiter: **Auftrag – ausführende Person – Ergebnis – Nachweis – offene Frage – nächster Schritt**. Speichere nur bereinigte Auszüge. Eine andere Person soll deinen Nachweis öffnen können. Im Checkpoint zeigst du in wenigen Minuten die Ausgabe und erklärst, was noch nicht geprüft ist.

## Hilfe bei Blockaden

1. **Orientieren:** Auftrag, Ausführungsort und letzte erfolgreiche Stufe nennen. Fehlende Zugänge/Material sofort melden; sonst spätestens nach etwa zehn Minuten Stillstand.
2. **Gezielter Hinweis:** Ausgabe lesen, eine Hypothese formulieren; Mit-PE oder Trainer verweist auf genau einen Prüfschritt.
3. **Teilbeispiel:** Trainer zeigt an einem kleinen anderen Fall den Diagnoseweg; du überträgst ihn selbst.
4. **Begleitet wiederholen:** Du führst einen kleinen eigenen Schritt mit Betreuung aus und erklärst ihn. Nächsten Prüfzeitpunkt im laufenden Tag vereinbaren.
5. **Externe Voraussetzung fehlt:** Als blockiert mit Empfänger notieren; am nächsten unabhängigen Nachweis weiterarbeiten. Simulator/Referenz ehrlich kennzeichnen. AE arbeitet unabhängig weiter.

Bei fehlendem Fortschritt klärt die PE-Betreuung zuerst Auftrag, Zugang und Verständnis. Sie vereinbart den nächsten kleinen Schritt und prüft zeitnah nach. EDB ist weder Disziplinarinstanz noch Ersatz-Techsupport. Ein Runbook ersetzt keine verfügbare PE-Betreuung.

## Zusammenarbeit und Ablage

Nutze [U0–U6](../zusammenarbeit.md) statt fixer Joint-Sessions. Trainer übermitteln vorbereitete Ergebnisse im passenden vorhandenen AE-Lernschritt. Tag 4 sind AE-Tests freiwillig. Änderungen an einer gemeinsam genutzten API werden angekündigt und bestätigt.

Ergebnisse liegen lokal in `PE-Ergebnisse/`, ausserhalb von SuvaSense. Am Tagesende Sicherung auf den vereinbarten vorhandenen Kursweg kopieren und öffnen. Keine Passwörter, Rohkonfigurationen oder Verwaltungszugänge in Nachweise. [Git](git-basics.md) ist eine mögliche Sicherung für geprüfte Dokumente, kein neuer Toolzwang.

**Weiter:** [Setup & Tools](setup.md).
