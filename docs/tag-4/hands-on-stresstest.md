# Hands-on: Betrieb und Wiederanlauf prüfen

## Ziel und Voraussetzungen

Nutze 90 Minuten Testpraxis, 30 Minuten Auswertung und den 60-Minuten-Backup-/Gegenprüfungsblock aus dem [Tagesplan](index.md). Benötigt: eigene geprüfte Umgebung, freies angekündigtes Testfenster, getrennte Referenz, zugewiesene Serials und PE-Trainer. U4-EDB-Testfälle dürfen als Bezug dienen; EDB übernimmt keine technische Diagnose.

Alle `dc`-Befehle: **VM im SuvaSense-Root**, gültige private Konfiguration und [Funktion `dc`](../start/setup.md#sicherer-compose-einstieg-fur-alle-folgenden-tage) in jeder SSH-Shell. Keine Produktionstests/Referenztests ohne Auftrag. Unten steht eine **Anleitung**, kein bereits ausgeführter Lauf.

## 1. Soll und Ausgangszustand erfassen

In [Betriebsvorlage](../vorlagen.md#betriebs-und-testprotokoll) eintragen: Stand, Quellen/Serials, geplantes Intervall, Fenster, Verantwortliche, Abbruch/Rücksetzweg. Eine alte DB-Zeile mit ID/Serial/Wert/Zeit aus Tag 3 als Wiederanlaufvergleich sichern. Freigabe aller aktuell Nutzenden einholen; Referenz darf nicht betroffen sein.

**VM:**

```bash
dc ps
sudo docker stats --no-stream
df -h /
date -u +%FT%TZ
```

**pgAdmin Query Tool**, nur zugewiesene Testserials einsetzen:

```sql
SELECT s.serial_number, r.sensor_type, COUNT(*) AS rows,
       MIN(r.recorded_at) AS oldest, MAX(r.recorded_at) AS newest
FROM readings r
JOIN sensors s ON s.id = r.sensor_id
WHERE s.serial_number IN ('PE-A-SIM-001', 'PE-A-SIM-002', 'PE-A-SIM-003')
GROUP BY s.serial_number, r.sensor_type
ORDER BY s.serial_number, r.sensor_type;
```

Ergebnis als **Vorher** notieren, bei noch nicht vorhandenen Testserials als 0. Keine erfundene `status`-DB-Spalte abfragen.

## 2. Kontinuierliche Quellen starten

Vorbereitete echte Sensoren mit eigenen unveränderten Serials verwenden und Quelle notieren. Fehlende Hardware darfst du durch **laufende** Simulatoren ergänzen. Trainer muss Beispielkennungen `PE-A-SIM-001` bis `003` zuvor reservieren; `PE-A` bei anderer Gruppe eindeutig ersetzen. Keine reale Serial zum Einspeisen von Testwerten verwenden.

**VM, Bash, separates Terminal** – drei simulierte BME680-Quellen für 180 Zyklen mit zehn Sekunden Pause, also etwas mehr als 30 Minuten einschliesslich Aufrufdauer. Nur eigene freigegebene Umgebung:

```bash
for cycle in $(seq 1 180); do
  for serial in PE-A-SIM-001 PE-A-SIM-002 PE-A-SIM-003; do
    if mosquitto_pub -h 127.0.0.1 -p 1883 -t "suva/$serial/data" \
      -m '{"bme680":{"temp":23.4,"hum":50,"press":1013.2,"gas":145.6}}'; then
      printf '%s cycle=%s serial=%s sent\n' "$(date -u +%FT%TZ)" "$cycle" "$serial"
    else
      printf '%s serial=%s publish-failed\n' "$(date -u +%FT%TZ)" "$serial" >&2
    fi
  done
  sleep 10
done
```

Ohne `-r`, ohne Retain. Erwartet: wiederholte `sent`-Ausgaben; das ist Toolerfolg, noch kein DB-Beweis. Mit Ctrl+C vorzeitig stoppen und tatsächliche Laufdauer/Zyklen dokumentieren. Kein endloser unsichtbarer Hintergrundprozess. Reale und simulierte Quellen dürfen nebeneinander laufen, bleiben aber getrennt bezeichnet.

**VM, anderes Terminal**, eigene simulierte Quellen beobachten:

```bash
mosquitto_sub -h 127.0.0.1 -p 1883 -t 'suva/+/data' -v
```

Mindestens zu Beginn, nach zehn und nach 30 Minuten Empfang und **DB-Zunahme pro Typ** prüfen. Gegenprüfer übernimmt zwischenzeitlich eine eigene Messung/Abfrage. Uptime ist bei diesem BME-only-Simulator nicht enthalten; nichts dazu erfinden.

## 3. Laufzeit und kleine API-Prüfung

Während des 30-Minuten-Laufs auf der VM wiederholt `sudo docker stats --no-stream`, `dc logs --tail=80 backend` und Zeit notieren. DB-Abfrage aus Schritt 1 wiederholen, Differenzen berechnen. Bei exakt 180 erfolgreichen, ingestierten BME-only-Publishes pro Serial wären es **180 zusätzliche BME680-Zeilen je Serial**, insgesamt 540, nicht 540 je Sensor. Beim späteren Unterbruch können Nachrichten fehlen. Echte Sensoren mit mehreren Typen gesondert zählen.

**VM, Bash**, kleine begrenzte HTTP-Probe auf eine eigene nachgewiesene Serial:

```bash
for request in $(seq 1 10); do
  curl -sS -o /dev/null -w 'HTTP=%{http_code} total_s=%{time_total}\n' \
    'http://127.0.0.1:8080/api/v1/sensors/PE-A-SIM-001/readings?page=1&page_size=10'
  sleep 1
done
```

Erwartung: 200 bei laufendem Backend; zusätzlich eine normale JSON-Antwort mit Werten lesen. Das misst zehn serielle Requests auf der VM, **keine** Aussage über hunderte parallele Apps. Keine universelle 100-ms-Grenze. Eine angekündigte kleine Parallelprobe ist nur optionale Vertiefung mit Trainer. AE-Tag-4-Teilnahme bleibt freiwillig.

## 4. Eigene Datenquelle kurz unterbrechen

Erst nach Baseline, getrennt vom Laufzeitnachweis: Zeitpunkt notieren. Einen **eigenen** realen Sensor unter Anleitung 30 Sekunden stromlos machen und wieder verbinden; alternativ den eigenen Simulator mit Ctrl+C anhalten und danach neu starten. Quelle, Unterbruch und veränderte Gesamtzykluszahl protokollieren.

Erwartet: Empfangslücke für diese Quelle, andere Quellen arbeiten ggf. weiter. Nach Rückkehr neue Nachrichten **und neue DB-Zeilen/API-Zeitstempel**. Während ausgeschaltetem Sensor sind keine neuen normalen Messungen zu erwarten, kein automatischer `ingest error` vorgeschrieben. Kein Nachholen behaupten. Bleibt die Quelle aus, Host/Port/WLAN/Runtime bzw. Sendeschleife prüfen, nicht direkt den ganzen Stack restarten.

## 5. Eigenes Backend kontrolliert unterbrechen

Trainer/Nutzende informieren und Freigabe bestätigen. Alte DB-Zeile/ID aus Schritt 1 nochmals lesen, neue Empfangs-/DB-Zeit notieren. Laufende Quellen während des Unterbruchs beobachten. **VM, `dc` definiert:**

```bash
date -u +%FT%TZ
dc stop backend
sleep 30
dc start backend
dc ps
dc logs --tail=80 backend
```

Das ist ein kontrollierter Wiederanlauftest, kein Reparaturreflex. Mosquitto/PostgreSQL bleiben an. Während Backendstop kann MQTT beim Toolsubscriber weiter ankommen, aber der Ingest ist unterbrochen; API fällt aus. Nach Start:

1. `/health` plus Sensorliste/Messwerte erneut lesen.
2. **Dieselbe alte DB-Zeile** mit ID/Wert noch vorhanden?
3. Nachweislich **neue** Nachricht nach Start empfangen und gespeichert? `recorded_at` und Count vergleichen.
4. Unterbruch/Lücke dokumentieren, nicht verlustfreien Nachtransport erwarten. Brokerpersistenz und QoS-1-Abonnement beweisen ihn nicht.

Falls andere Dienste betroffen sind oder Referenzstörung droht: Test abbrechen, zuständige Betreuung holen. Kein Host-/AP-/VM-Neustart als Zusatztest.

## 6. Backup und getrennter Restore

Nur eigene DB mit Trainerfreigabe. Ein Dump kann vertrauliche Mess-/Metadaten enthalten: **privater Ordner auf der VM**, ausserhalb von Checkout und teilbarer Ergebnisablage. Pfad im Betriebsblatt nennen, Dump nicht in Git/Chat hochladen. Trainer bestätigt verfügbaren Platz und Ziel, insbesondere bei bereits vorhandenem Ordner/Backup. Die folgenden Befehle setzen den erfolgreichen Testlauf bis hier voraus; bei fehlender Freigabe/Quelle als offen dokumentieren.

**VM im SuvaSense-Root mit `dc`:**

```bash
umask 077
mkdir -p "$HOME/pe-private-backups"
chmod 700 "$HOME/pe-private-backups"
BACKUP="$HOME/pe-private-backups/suvasense-$(date -u +%Y%m%dT%H%M%SZ).dump"
if dc exec -T postgres sh -c 'pg_dump -U "$POSTGRES_USER" -d "$POSTGRES_DB" -Fc' > "$BACKUP"; then
  test -s "$BACKUP" && dc exec -T postgres pg_restore --list < "$BACKUP"
else
  printf '%s\n' 'Dump fehlgeschlagen: hier stoppen und mit Trainer prüfen.' >&2
fi
```

`-T` deaktiviert Pseudo-TTY, damit das Binärdump nicht durch Terminalformatierung verändert wird. Nur bei erfolgreichem Dump-Exitstatus und lesbarer Inhaltsliste weiter; eine angelegte Datei allein genügt nicht. Liste belegt Format/Objekte, **noch keinen Restore**. Falls Fehler: Datei als fehlgeschlagen markieren und Ursache klären, nicht überschreiben/veröffentlichen.

Trainer bestätigt einen **noch nicht vorhandenen, eindeutig reservierten DB-Namen**, im Beispiel `pe_restore_a_01`. Restore belastet dieselbe eigene PostgreSQL-Instanz; nur freigegebenes Fenster verwenden. **Nie Name der aktiven DB**, kein `--clean`, kein Löschen bestehender DB:

```bash
dc exec postgres sh -c 'createdb -U "$POSTGRES_USER" pe_restore_a_01' && \
  dc exec -T postgres sh -c 'pg_restore --exit-on-error --no-owner --no-privileges -U "$POSTGRES_USER" -d pe_restore_a_01' < "$BACKUP" && \
  dc exec postgres sh -c 'psql -U "$POSTGRES_USER" -d pe_restore_a_01 -c "SELECT sensor_type, COUNT(*) FROM readings GROUP BY sensor_type ORDER BY sensor_type;"'
```

Erwartet: neue separate DB, Restore ohne Fehler, Tabellen/Counts und gezielt alte ID/Werte aus der Sicherung lesbar. Für Detailvergleich psql auf `pe_restore_a_01` öffnen und die bekannten lesenden SQL-Abfragen verwenden. Nicht die aktuelle aktive Gesamtzahl mit einem früheren Dumpzeitpunkt verwechseln. Existiert Ziel schon, **stoppen**, neuen Namen mit Trainer wählen, nicht leeren.

Erst mit tatsächlichem Restore und Datenvergleich «wiederhergestellt» protokollieren, sonst offen. Ziel-DB nicht in Backendkonfiguration eintragen. Private Sicherung zusätzlich über den genehmigten geschützten Weg kopieren, wenn sie einen VM-/Hostverlust überstehen soll; ein Dump auf derselben VM reicht dafür nicht. Aufbewahrung/Entfernung privater Dumps und Restore-DB nach Kurs durch Trainer festlegen.

## 7. Auswerten und U5 übergeben

| Beobachtung | Nächster gezielter Schritt |
|---|---|
| RAM wächst | Verlauf/Last/Logs sichern, Trainerhypothese prüfen; kein automatischer Leakbeweis |
| MQTT da, DB wächst nicht | Backendstatus/Abonnement, Insertfehler, richtige DB/Serial/Typ prüfen |
| Count passt nicht | Zeitraum, echte vs. simulierte Quellen, Typenzahl, Sendefehler, Unterbruch prüfen |
| API 500 / langsam | Status, Zeit, Last und passende Logs/DB prüfen; keine Restartserie |
| Neue Daten nach Start fehlen | Quelle sendet? Broker empfängt? Ingest/DB getrennt verfolgen |
| Dump/Restore fehlerhaft | Exitstatus/Format/Platz/Rechte und freie Ziel-DB mit Trainer klären, aktive Daten nicht löschen |

U5 an **PE-Trainer und EDB**: Vorher/Unterbruch/Nachher samt begrenztem Ergebnis erklären, Empfänger öffnet den Stand. Keine universellen Grenzwerte oder «alles verlustfrei»-Sätze. Jede Person zeigt eigene praktische Arbeit. Offene Punkte erhalten Person und nächsten Schritt; dann Simulatoren kontrolliert beenden oder freigegebenen Weiterbetrieb dokumentieren.

**Weiter:** [Demo-Skript und U6](hands-on-demo-skript.md) → [Checkpoint](checkpoint.md).
