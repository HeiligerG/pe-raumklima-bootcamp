# Zusammenarbeit und Übergaben U0–U6

## Ein Stand, klare Empfänger

EDB hat den verbindlichen Abstimmungskontext im **neuen EDB-Runbook**: `edb-raumklima-bootcamp/docs/zusammenarbeit.md`, `regeln.md`, `projekt.md` und `vorlagen/00-stand.md`. Es gibt dafür noch keine bestätigte veröffentlichte Website. Der Trainer stellt diese Seiten **lokal** bereit und trägt ihren tatsächlichen Kursablageort in den gemeinsamen Kursstand ein. Alte AE-EDB-Unterlagen sind nicht die aktuelle Regelquelle.

Eine Übergabe nennt Ergebnis/Zweck, verantwortliche Person, Empfänger, spätesten Bedarf, Ablage/Version, Verständnisprüfung und Rückfall. Nutze die [Übergabevorlage](vorlagen.md#verbindungspaket-und-ubergabe). Der Empfänger öffnet den Stand und erklärt ein Beispiel. Ist AE im Unterricht, übermittelt der zuständige Trainer das vorbereitete Ergebnis im passenden vorhandenen Lernschritt; keine spontane Unterbrechung.

| ID | Ergebnis, Liefernde → Empfangende | Spätester Bedarf | Prüfung / Rückfall |
|---|---|---|---|
| U0 | Projektauftrag, **R1** und Beispieldaten, Trainerteam → alle Lernwege | Kursbeginn | Eigenen Beitrag nennen; vorbereiteter Stand bleibt nutzbar |
| U1 | Regelbezug, Randwerte und begründete Präzisierungen, EDB → AE-Trainer | Vor produktiver AE-Statuslogik **Tag 2** | Drei Werte einordnen; R1 liegt bereits bereit, Recherche blockiert AE nicht |
| U2 | Eine Broker-/Sensornachricht, **PE → EDB und AE-Trainer** | **Ende Tag 2** | Quelle, Zeitpunkt und Felder erklären; solange PE weiterarbeitet, bezeichnete Trainer-Beispieldatei |
| U3 | Technisch geprüftes Verbindungspaket, **PE/Trainer → AE-Trainer und EDB** | **Vor AE-Live-Anbindung Tag 3** | Zweiter Laptop und Browser; rechtzeitig getrennte Referenz bzw. lokale Datei wählen |
| U4 | Testfälle und konkrete Soll/Ist-Rückmeldung, EDB → zuständige AE-/PE-Person über Betreuung | Sobald passendes Ergebnis verfügbar | Empfänger versteht Fall; Referenzprüfung getrennt kennzeichnen |
| U5 | Betriebs-/Wiederanlaufnachweis, **PE → PE-Trainer und EDB** | Vor Demo | Vorher, Unterbruch, Nachher erklären; offene Schritte sichtbar |
| U6 | Eigener Demo-Beitrag samt Ersatzmaterial, alle Bereiche → benannte Moderation | **Ende Tag 4** | Material öffnen und Dauer bestätigen; lokaler Auszug/Video |

Die PE-Tageszeiten sind Arbeits-/Vorbereitungsfenster, keine zusätzlichen AE-Pflichttermine. Trainer stimmen den echten Bedarf **vorab** ab. U3 kann früher als der PE-Nachmittagsblock nötig sein: Dann wird die Referenz bereits vor AE-Theorie/Live-Anbindung als aktive Quelle gewählt. PE arbeitet an der eigenen Messkette weiter und weist U3 später nach. Es gibt keinen unangekündigten API-Wechsel zurück.

## Was im Verbindungspaket steht

Vollständige geprüfte API-Basisadresse **inklusive `/api/v1`**, Umgebung (PE/Referenz), nachgewiesene Seriennummern, Datenquelle (Sensor/Simulator), passende Sensorlisten- und Messwertantwort, erwartetes Intervall, Nutzungsfenster, Wartungsgrenzen und erreichbare Betriebsansprechperson. Keine Verwaltungszugänge oder Passwörter. EDB prüft Verständlichkeit, Trainer technische Freigabe und Plattformwahl.

## Fachlicher Rahmen R1 – nur Einordnung für PE

Die autoritative R1-Seite liegt im oben genannten EDB-Runbook. PE liefert unveränderte Messwerte, ändert keine Statusregeln und implementiert keine App-Logik.

- **gut:** 20 ≤ Temperatur ≤ 26 °C.
- **kritisch:** 18 ≤ Temperatur < 20 oder 26 < Temperatur ≤ 28 °C.
- **schlecht:** unter 18 oder über 28 °C.
- Feuchte bleibt Anzeige, nicht Teil des Temperaturstatus. Ungültig/fehlend ist kein schlechter Temperaturzustand. Alte Daten, technische Onlineanzeige und Temperaturstatus sind verschiedene Aussagen.

Das ist ein **didaktisches Bootcampmodell**, keine Gesundheitsnorm und keine Gesamtluftqualitätsbewertung. Der BME680-Gaswiderstand ist kein gemessener CO₂-ppm-Wert. Änderungen brauchen EDB-/AE-/Trainerabstimmung, freigegebene Version und Aktivierungszeitpunkt; bis dahin bleibt R1.

## Wenn es nicht klappt

| Situation | Weiterarbeit |
|---|---|
| Sensor fehlt/defekt | Broker mit eigenem Simulator nachweisen, Quelle markieren; Hardware an Trainer |
| API noch nicht bereit | Trainer wählen Referenz/Datei rechtzeitig, PE arbeitet weiter; keine Übernahme durch AE |
| API liefert korrekte Bundles, App erwartet flache Felder | [Bekannter AE-Abgleich](tag-3/hands-on-integration.md#bekannter-app-api-abgleich) an AE-Trainer; keine Änderung von Backend/AE durch PE |
| EDB möchte testen | U4 annehmen, Testobjekt/Quelle/Zeitfenster vereinbaren; Tag 4 AE freiwillig |
| Gemeinsame Nutzung läuft | Keine Störtests/Neustarts ohne Ankündigung und Freigabe; Referenz bleibt getrennt |
| Netz oder Demo fällt aus | Lokale Nachweise nutzen und als Aufzeichnung bezeichnen; kein Live-Nachweis behaupten |

EDB prüft fachliche Ergebnisse, nicht PE-Mitarbeit. Technische Lernbegleitung und Verbindlichkeit liegen bei der PE-Betreuung. **Weiter:** [Vorlagen](vorlagen.md).
