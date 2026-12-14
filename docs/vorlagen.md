# Ergebnisvorlagen für die Woche

## Einfach lokal ablegen

Lege auf dem Laptop im vorhandenen Dokumentenbereich `PE-Ergebnisse/` an, **ausserhalb von SuvaSense**. Kopiere die folgenden Blöcke in `umgebung.md`, `arbeitsnachweis.md`, `verbindung.md`, `betrieb.md` und `demo.md`; Textverarbeitung ist ebenso möglich. Kein neues Portal erforderlich. Nachweise liegen in `nachweise/` mit sprechendem Dateinamen, z. B. `tag2-u2-nachricht.txt`.

Ersetze Platzhalter durch echte Angaben oder «offen – Person – Bedarf». Du pflegst diese Dateien während der Arbeit, nicht zusätzlich am Abend. Nicht ausgeführte Prüfungen bleiben so bezeichnet. Am Tagesende über den vereinbarten Kursweg sichern und die Kopie öffnen. Private Konfiguration, Passwörter, Images und DB-Dumps liegen **nicht** in diesem teilbaren Ordner. Bereinige Logs/Screenshots vor dem Kopieren.

## Arbeitsnachweis und Umgebung

In `umgebung.md` einmal beginnen und bei bestätigten Änderungen aktualisieren:

```text
PE-Umgebung – Stand <Datum/Uhrzeit, Version>
Personen / PE-Trainer / Vertretung / Kontaktweg: <...>
Aktiver Kursstand und R1-Originalpfad (EDB): <tatsächlicher lokaler Ort>
Eigene Arbeitsablage / Sicherung: <Ort, letzter geöffneter Stand>
Server/Host-Verantwortung: <Name; keine Hypervisorzugänge>
Debian-VM: <Name, Version, vCPU, RAM, Disk frei; lokal bestätigt>
Standardbenutzer / sudo geprüft: <Benutzername, ja/nein; KEIN Passwort>
SSH: <Zielhost/Port, Prüfung, Fingerprint durch Trainer bestätigt>
VM-Adresse/Präfix, Gateway, DNS, tatsächlich genutztes Interface: <...>
Adressvergabe: <zugewiesen / DHCP-Reservierung / bestätigte VM-Konfiguration>
Laptop-/Sensor-Netzweg zur VM, Zugriffseinschränkungen: <...>
SuvaSense-Pfad / freigegebener Commit / Architektur: <...>
Werkzeuge mit Version: <Git, Docker Engine, Compose, curl, MQTT-Clients>
Private Vorlage: <vom Trainer erhalten/inhaltlich geprüft am; KEINE Werte/Kopie>
Git-Ausschluss geprüft / nicht bereits versioniert: <Nachweisdatum>
Bereits bereitgestellt: <...>
Selbst eingerichtet/geprüft durch: <Person → Schritt>
Getrennte Referenz / verantwortlicher Trainer: <Bezeichnung, Trennung, Restrisiko>
Sensorinventar: <Gerät → bestehende Serial → real/Simulator → Zuständigkeit>
Wiederherstellungsweg: <VM-Snapshot durch Hostbetreuung oder DB-Backup; Umfang/Ort>
Offene Voraussetzung: <was, wer, Bedarf, Rückfall>
```

Pro Arbeitsblock in `arbeitsnachweis.md` ergänzen:

```text
BLOCK <Tag / Kennung / Zeitfenster>
Auftrag und erwartete Ausgabe: <...>
Ausgeführt von / Gegenprüfung / Rollenwechsel: <...>
Ort: <Laptop / Debian-VM / Containername / pgAdmin Query Tool>
Selbst ausgeführte Schritte/Befehle: <bereinigt>
Tatsächliche Ausgabe und kurze Erklärung: <...>
Nachweis: <Datei/URL, Zeitpunkt, Stand; ohne Geheimnisse>
Selbstcheck/DoD: <erfüllt / teilweise / blockiert; was belegt das NICHT?>
Letzte erfolgreiche Stufe / Hypothese bei Fehler: <...>
Erhaltener Hinweis und selbst wiederholter Schritt: <...>
Offene Frage / Empfänger / Bedarf: <...>
Nächster konkreter Schritt / Person: <...>
Gezeigt und erklärt an / wann: <...>
```

## Verbindungspaket und Übergabe

In `verbindung.md` U2 mit Broker/Payload beginnen. API-Felder an Tag 2 **noch nicht geprüft** lassen; an Tag 3 für U3 ergänzen. Allgemeiner Übergabeblock auch für U5/U6 verwendbar.

```text
VERBINDUNGSPAKET <Version, Datum/Uhrzeit>
Umgebung: <eigene PE / getrennte Referenz>
Verantwortlich / Betriebsvertretung / Kontaktweg: <...>
Freigegebener Softwarestand: <Commit / datierter Stand>
Quelle: <realer Sensor / laufender Simulator / Trainingsdatei>
Nachgewiesene Seriennummer(n) / Topic(s): <...>
Brokerhost für Laptop/Sensor und Port: <Host ohne tcp://, Port separat>
MQTT-Nachweis U2: <Empfangszeiten, mindestens zwei Nachrichten, Payload-Ausschnitt>
Felder erklärt: <temp/hum/press/gas; keine CO2-Ableitung>

API-Basisadresse U3: <vollständig http://HOST:PORT/api/v1 oder noch nicht geprüft>
Geprüfte Sensorliste: <vollständige URL, HTTP-Status, items/serial_number, Nachweispfad>
Geprüfte Messwerte: <vollständige URL mit Serial, Status, Nachweispfad>
Beispielantwort: <bereinigter tatsächlich empfangener Ausschnitt mit recorded_at,
                 readings.bme680.temp_c und hum_pct; keine erfundene Live-Antwort>
DB-/Ingest-Zuordnung: <Sendezeit, Serial, DB-Zeit/Wert, Backendnachweis>
Zweiter Laptop / Browser: <wer, Zeitpunkt, Herkunftsseite, Ergebnis/Fehler>
Intervall / beobachtete Aktualisierung / Zeitstempelbedeutung: <...>
Nutzungsfenster / angekündigte Wartung / Einschränkungen: <...>
Technische Prüfung durch Trainer: <Name, Ergebnis/Datum oder offen>
Aktive Quelle für AE: <durch Trainer bestätigt; keine stille Umstellung>
Bekannter App-/API-Abgleich an AE-Trainer: <Fall/Stand, offen/erledigt dort>

ÜBERGABE <U-ID>
Ergebnis und Zweck / verantwortliche Person: <...>
Empfänger / spätester Bedarf im Lernweg: <...>
Ablage / Version / gesendet am: <...>
Empfang und Verständnisprüfung: <wer öffnete was / erklärte welchen Fall, wann>
Status: <vorbereitet / gesendet / empfangen / Klärung offen>
Fehlendes Ergebnis / Rückfall: <bezeichnete Datei / Referenz; PE arbeitet weiter>
Nächste Handlung / Person / Termin: <...>
```

## Betriebs- und Testprotokoll

In `betrieb.md` Fall und Soll **vorher**, Ist **nachher** ausfüllen. Je Wiederholung neue Laufkennung; U4-EDB-Fallnummer übernehmen, falls vorhanden.

```text
BETRIEBSTEST <TF-ID, Zweck, U4-Bezug falls vorhanden>
Umgebung / Stand / Prüfer / Gegenprüfung: <...>
Freigabe und Nutzungsfenster / betroffene Personen informiert: <...>
Getrennte Referenz geschützt: <wie; bei gemeinsamem Host Restrisiko>
Vorbedingungen / Testserials / echte bzw. simulierte Quellen: <...>
Schritte und begrenztes Soll: <...>
Rücksetzweg / Abbruchbedingung / zuständige Person: <...>

LAUF <L-ID, Datum, Start/Ende UTC>
Vorher: <alte DB-Zeile/ID/Wert, Count je Serial/Sensortyp, neueste Zeit, API-Status>
Aktion: <genauer Dienst/Unterbruch; angekündigt durch>
Beobachtung währenddessen: <MQTT-Empfang vs DB-Ingest vs HTTP getrennt>
Nachher: <dieselben alten Daten vorhanden? neue Nachrichten/DB-Zeilen/API-Werte?>
Nachrichtenzahl / Quelle der Zählung: <beobachtet / geplant / Sendeschleife erfolgreich>
DB-Zeilendifferenz pro Serial UND Sensortyp: <...>
Ausgangslast / Ressourcenmessungen mit Zeit: <RAM/CPU/Disk, kein pauschaler Leakbeweis>
HTTP-Status / gemessene Dauer unter benannter Last: <...>
Erwartete/ungeklärte Lücken und Zeitgrenzen: <...>
Ist / Ergebnis: <bestanden im begrenzten Soll / abweichend / blockiert / nicht ausgeführt>
Nachweisdatei / Grenze der Aussage: <...>
Diagnosehypothese / geprüfte Ursache / gezielte Massnahme: <...>
Rücksetzung geprüft / offene Frage / Empfänger / nächster Schritt: <...>

BACKUP/RESTORE
Sicherungsart/Umfang/privater Ort/Zeit/Ersteller: <...>
Dump lesbar? <pg_restore --list geprüft; noch kein Restorebeweis>
Getrennte Restore-Ziel-DB / Freigabe / ausgeführt von: <...>
Tatsächlich wiederhergestellte Tabellen/Zeilen/Werte: <... oder nicht ausgeführt>
U5 gezeigt/erklärt an PE-Trainer und EDB / wann: <...>
```

## Demo und Reflexion

In `demo.md` an Tag 4 vorbereiten; Tag 5 nur noch zeigen, erklären und reflektieren.

```text
PE-DEMO – Version <Datum>
Moderation / bestätigter Slot / Reihenfolge: <...>
Person → eigene praktische Arbeit → Aussage → Nachweispfad: <jede Person>
Datenquelle / Plattform / Serial / Stand: <...>
1. Nutzen und Datenweg (kurz): <...>
2. Beobachtete Nachricht → DB → API: <welche vorbereiteten Ansichten?>
3. Betriebsfall U5 mit Vorher/Unterbruch/Nachher: <belegtes Ergebnis, Lücke/Grenze>
4. Eigener Lernfortschritt und offener Punkt: <...>
Probe-Dauer / Gegenprüfung / Anpassung: <...>
Ersatzmaterial lokal / geöffnet am Präsentationsgerät: <Pfad, Quelle, Stand>
Was Ersatz belegt / NICHT live belegt: <...>
Bei Ausfall: <Satz, Ersatz, Diagnoseperson im Hintergrund; kein spontaner Störtest>
U6 Ende Tag 4 übergeben und Empfang bestätigt: <...>

TAG 5 JE PERSON
Gezeigter eigener Beitrag / beantwortete Frage: <...>
Was habe ich an welchem konkreten Schritt gelernt? <...>
Welcher Hinweis half / was mache ich nächstes Mal anders? <...>
Welche Zusammenarbeit verbesserte das Ergebnis? <...>
Finale Ablage/Sicherung geöffnet / an Betreuung übergeben: <...>
Betrieb nach Kursende / Zugänge und private Sicherungen: <Trainerentscheidung>
```

**Qualitätscheck:** Kann eine andere Person Umgebung, aktive API und einen belegten Test ohne Raten finden? Fehlt etwas, verbessere diesen Stand statt einen zweiten parallelen Ablageort einzuführen. Weiter: [Tag 1](tag-1/index.md).
