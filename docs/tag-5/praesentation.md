# Präsentation der Plattform

## Dein Auftrag

Zeige den seit Tag 4 vorbereiteten Beitrag nach `demo.md`. Slot und Personenzahl bestätigt die Moderation gemäss [Tagesplan](index.md#demozeit-nach-realer-gruppengrosse). Jede PE-Person erklärt eigene praktische Arbeit. Kein neues Feature oder Live-Störtest heute.

## Verständlicher roter Faden

1. **Nutzen:** «Wir stellen Messwerte für die Raumklima-Anzeige bereit.» EDB erklärt den Bedarf, AE die eigene App; du musst nicht alle Rollen nacherzählen.
2. **Quelle:** tatsächliches Gerät/Serial oder Simulator und Umgebung nennen. Nur vorhandene Anzahl zeigen, keine drei Geräte behaupten, wenn es eines ist.
3. **Datenweg:** vorbereitete MQTT-Nachricht → passende DB-Zeile → API-Bundle. Zeige Temperatur/Feuchte und `recorded_at`; erkläre den Unterschied von MQTT- und REST-Feldern.
4. **Betrieb:** einen tatsächlich protokollierten Vorher-/Unterbruch-/Nachher-Fall aus U5 erklären. Alte Daten erhalten plus neue Werte nach Wiederanlauf ist nicht «alle Nachrichten lückenlos nachgeliefert».
5. **Eigene Arbeit:** «Ich habe ... selbst geprüft/eingerichtet; diese Ausgabe belegt ...; dabei half ...». Bereitgestellte Firmware/VM und Trainerhilfe ausdrücklich unterscheiden.
6. **Grenze:** ein offener Punkt mit zuständiger Rolle, keine unbelegten Kapazitäts-/Gesundheits-/Produktionsversprechen.

Ein [5-Minuten-Beispiel](../tag-4/hands-on-demo-skript.md#2-skript-in-der-vorlage-ausfullen-10-minuten) ist eine Hilfestellung, keine starre Maximaldauer für jede mögliche Gruppe. Folien sind optional, vorhandenes Diagramm und vorbereitete Ansichten genügen.

## Technik vor dem Slot prüfen

- Strom und Beamer, grosse lesbare Schrift, vorbereitete Tabs/Terminals.
- Keine privaten `.env`-/Composeinhalte, Passwörter oder unbereinigte Verwaltungslogs sichtbar.
- Aktive API-Adresse und Quelle sind bestätigt; kein spontaner Wechsel für andere Personen.
- Ersatzdatei lokal geöffnet, Herkunft/Zeit/Stand klar. Aufzeichnung ist kein Live-Beweis.
- Moderation kennt Reihenfolge, Dauer und eigene Personenanteile.

## Bei Fragen und Störungen

| Frage/Situation | Sachliche Antwort/Handlung |
|---|---|
| «Woher wissen wir, dass der Sensor jetzt misst?» | Quelle, Zeitpunkt und neuen Empfang/DB-Wert zeigen; alter API-Wert allein genügt nicht |
| «Kommt bei WLAN-Ausfall alles nach?» | Im aktuellen Firmware-QoS-0-Pfad nicht garantiert; gemessene Lücke aus Protokoll nennen |
| «Wie viele Sensoren schafft das?» | Nur tatsächlich getestete Anzahl/Dauer/Last nennen, keine theoretischen Hunderte behaupten |
| «Heisst gut gesunde Luft?» | Nein, R1 ist Temperatur-Bootcampmodell; Feuchte Anzeige, Gas kein CO₂-ppm-Messwert |
| Live-Demo nicht verfügbar | Vorbereiteten lokalen Nachweis zeigen, Grenze sagen; Moderation führt weiter |
| Antwort unbekannt | «Das haben wir nicht geprüft; zuständig ist ...» und Klärung notieren |
| Zeit wird knapp | Vorbereitetes Detail auslassen, belegten Kern und Personenanteile erhalten |

Keine Schuldzuweisung bei App-/API-Problemen. Zuständige PE-/AE-Trainerrollen klären nach dem Slot; andere Apps/Forks bleiben unverändert. Kein ungefragter Stackrestart vor Publikum.

## Selbstcheck und Abschluss

Jede Person hat eigenen Schritt erklärt, Beleg gezeigt und eine Grenze genannt. Trage tatsächlichen Beitrag, Nachfrage und individuelle Reflexion in [Demo-Vorlage](../vorlagen.md#demo-und-reflexion) ein. Öffne finale Sicherung mit PE-Trainer und kläre Betrieb/private Sicherungen nach Kursende. Neue Implementierungsaufgaben sind nicht Teil dieses Tages.

**Weiter:** [Tagesabschluss](index.md#blockadehilfe-und-abschlussnachweis).
