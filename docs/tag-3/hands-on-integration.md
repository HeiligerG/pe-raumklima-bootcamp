# Hands-on: Nachricht bis API und Browser verfolgen

## Ziel und Voraussetzungen

Weise die vollständige Kette nach und erstelle U3. Der vollständige [Stack](hands-on-docker-stack.md) läuft, eine neue DB-Zeile ist nachgewiesen und ein zweiter Laptop steht mit Betreuung zur Gegenprobe bereit. Geplant sind 75 Minuten plus Reserve; es wird **keine AE-Pflichtsitzung** vorausgesetzt.

Alle Compose-Aufrufe auf der **VM im SuvaSense-Root über `dc`**, einschliesslich Konfigurationsprüfung vor jedem Aufruf. In jedem neuen SSH-Terminal [Funktion definieren](../start/setup.md#sicherer-compose-einstieg-fur-alle-folgenden-tage).

## 1. Eine bezeichnete Nachricht verfolgen

1. Quelle wählen: vorbereiteter realer Sensor oder zugewiesene Simulatorserial. Nicht zwei Publisher auf derselben Serial betreiben.
2. Subscriber auf der VM vor dem Senden starten: `mosquitto_sub -h 127.0.0.1 -p 1883 -t 'suva/+/data' -v`.
3. Reale Messung beobachten oder vollständige Testnachricht aus [Stack Schritt 4](hands-on-docker-stack.md#4-erste-neue-nachricht-und-db-zeile) senden. Zeitpunkt, Topic, Serial und Werte notieren.
4. `dc logs --tail=50 backend` sowie passende SQL-Zeile prüfen. Datenbankzeit entsteht im Backend/DB-Pfad; sie muss nicht der exakten Geräte-Messzeit entsprechen.

Erwartung: dieselbe Serial/Quelle und nachvollziehbare Werte in Brokerempfang, Ingest und DB. Ein grünes `/health` oder eine alte DB-Zeile reicht nicht.

## 2. Lokale REST-Antwort lesen

**VM, Bash**, Beispielserial vorher durch die tatsächlich nachgewiesene Kennung ersetzen:

```bash
API_BASE='http://127.0.0.1:8080/api/v1'
SERIAL='PE-A-TEST-001'
curl -fsS "$API_BASE/sensors" | python3 -m json.tool
curl -fsS "$API_BASE/sensors/$SERIAL/readings?page=1&page_size=3" | python3 -m json.tool
```

URLs mit `&` immer quoten, sonst würde die Shell einen Teil als Hintergrundbefehl behandeln. `curl -f` meldet HTTP-Fehler, `-sS` unterdrückt Fortschrittsanzeige, zeigt aber Fehler. Bei Diagnose HTTP-Status zusätzlich mit `curl -i 'VOLLSTAENDIGE_URL'` prüfen. Nicht automatisch die erste Sensorserial wählen: Sie könnte von anderer Quelle stammen.

Erwartet:

- Sensorliste ist **Objekt**: `{"items":[{"serial_number":"..."}]}` plus weitere Felder, kein nacktes Array.
- `/readings` enthält `mode: "push-bundles"`, `items`, darin `recorded_at` und `readings`.
- Neueste passende Werte unter **`items[0].readings.bme680.temp_c`** und **`.hum_pct`**, nicht flach unter `items[0].temp_c`.
- Bei leerem `items` keine erfolgreiche Integration behaupten. Serial, neue Nachricht, Ingest und richtige DB prüfen.

Strukturbeispiele mit ausdrücklich historischer Beispielzeit stehen im [Vertrag](../projekt/mqtt-vertrag.md#messwerte). In U3 kopierst du dagegen einen bereinigten **tatsächlich empfangenen** Ausschnitt mit Zeitpunkt.

## 3. Vom anderen Laptop prüfen

Auf einem **zweiten Laptop**, Browser/Terminal nicht auf der VM:

1. Vollständige Basisadresse zusammensetzen: `http://VM_ADRESSE:8080/api/v1`, echte Adresse einsetzen. Nicht `localhost`, nicht nur `/api/v1`, nicht `tcp://`.
2. Im Browser `.../sensors` öffnen, bestätigte Serial finden. Dann `.../sensors/SERIAL/readings?page=1&page_size=3` öffnen. HTTP-Status und Felder in DevTools → Network vergleichen. Direkter Browseraufruf beweist Erreichbarkeit, aber noch keinen Cross-Origin-Fetch aus der App.
3. Für tatsächlichen Fetch den Trainer aus der vorhandenen lokalen AE-Trainings-/Referenzseite eine Browserkonsole öffnen lassen (keinen zusätzlichen Server bauen). Falls eine freiwillige AE-Person ihre vorhandene Seite anbietet, Zeitfenster vorher abstimmen; sonst betreuter zweiter PE-/Trainerlaptop. Ausführung durch PE mit **ersetzter echter Adresse und Serial**:

    ```javascript
    const peBase = "http://VM_ADRESSE:8080/api/v1";
    const peSerial = "PE-A-TEST-001";
    const peListResponse = await fetch(`${peBase}/sensors`);
    if (!peListResponse.ok) throw new Error(`Sensorliste HTTP ${peListResponse.status}`);
    const peList = await peListResponse.json();
    console.log(peList.items.map(sensor => sensor.serial_number));
    const peReadResponse = await fetch(`${peBase}/sensors/${encodeURIComponent(peSerial)}/readings?page=1&page_size=3`);
    if (!peReadResponse.ok) throw new Error(`Messwerte HTTP ${peReadResponse.status}`);
    const peData = await peReadResponse.json();
    console.log(peData.items[0]?.recorded_at, peData.items[0]?.readings?.bme680);
    ```

    Nur selbst gelesenen Code in der eigenen Konsole verwenden; Browser-Sicherheit nicht deaktivieren. Bei erneutem Ausführen Seite neu laden oder andere Variablennamen nutzen. Tatsächliche Herkunftsseite, HTTP-Status, CORS-/Mixed-Content-/Netzfehler und Ergebnis dokumentieren. Eine HTTPS-Seite kann unverschlüsselte HTTP-Anfragen blockieren; mit Trainer den vorgesehenen lokalen HTTP-Unterrichtskontext prüfen, nicht CORS oder Browser global abschalten.

Erwartung: beide GETs erfolgreich, bestätigte Serial in der Liste, neuestes Bundle mit passenden Werten in Konsole/Network. CORS wird im Backend unterstützt, muss im realen Kontext aber geprüft werden. Der konkrete AE-App-Stand ist ein separater Prüfgegenstand.

## Bekannter App-/API-Abgleich

Einige AE-Unterlagen verwenden noch flache Messfelder oder ein anderes Sensorlistenformat. Das Backend liefert die oben belegte Struktur. **An AE-Trainer übergeben:** App-/Materialstand, aufgerufene URL, tatsächliche Antwort und erwarteter Feldpfad. PE ändert weder AE noch SuvaSense und baut keinen Adapter/Mockserver. Eine korrekte API ist nicht automatisch eine fertig kompatible AE-App; fehlende App-Anzeige nicht verschweigen.

Auch der AE-Dateirückfall braucht dort einen passenden Stand: frischer Start ohne zuvor geladene Sensorliste separat prüfen lassen. Nur API-Ausfall bei weiterhin erreichbarer lokaler App/`data.json` testen, nicht pauschal Browser offline setzen. Das bleibt AE-/Trainerabgleich, keine zusätzliche PE-Implementierungsaufgabe.

## 4. U3 freigeben und übergeben

Fülle [Verbindungspaket](../vorlagen.md#verbindungspaket-und-ubergabe) vollständig aus:

- PE-/Referenzumgebung, Commit/Stand und Betriebsansprechperson.
- **Geprüfte vollständige API-Basisadresse inkl. `/api/v1`**, Serials und real/simuliert.
- Tatsächliche Sensorlisten- und Messwertantwort, Nachricht/DB/API-Zuordnung.
- Zweiter Laptop und Browserfetch mit Herkunft/Datum/Ergebnis.
- Beobachtetes Intervall, Nutzungsfenster, Wartungsregeln und offene Grenzen.

Trainer prüft technisch, Empfänger **AE-Trainer und EDB** öffnen die Version und erklären einen Fall. Gemeinsamer Kursstand nennt die aktive Quelle. Wenn noch nicht rechtzeitig bereit: Trainer nutzt vorher Referenz/Datei; PE arbeitet weiter, U3 bleibt bis Nachweis offen. Kein überraschender Wechsel mitten im Lernblock. Spätere Nutzung nur nach neuer Prüfung und bestätigtem Zeitpunkt.

## Hilfe nach Stufe

| Symptom | Nächster gezielter Check |
|---|---|
| Keine MQTT-Nachricht | Toolclient gegen eigenen Broker; danach [Sensorhost/Port/Runtime](../tag-2/hands-on-netzwerk.md) |
| MQTT da, DB leer | Backendabonnement, privater Containerhost, Payload vollständig, Ingest-/DB-Fehler lesen |
| DB enthält Daten, REST leer | Genau diese Serial/DB/Zeitsortierung; kein automatischer «erster Sensor» |
| VM-curl klappt, Laptop nicht | VM-Adresse/Port, Netzweg/gezielte Firewall, Trainer |
| Direkter Browser-GET klappt, fetch nicht | Tatsächliche Herkunft, CORS, Mixed Content/Browserrichtlinie; keine Sicherheitsabschaltung |
| JSON stimmt, App nicht | Bekannter App-/API-Abgleich an AE-Trainer, keine Server-Datenlöschung |
| HTTP 500 | Status/URL/Zeit notieren, Backend- und DB-Logs gezielt lesen, Ursache prüfen statt pauschal restarten |

## Nachweis und nächster Schritt

Jede Person zeigt selbst einen praktischen Integrationsschritt und erklärt eine Ausgabe. Rollen wechseln; Gegenprüfung folgt dem Verbindungspaket, nicht nur den Erzählungen. Nachweis: U3-Version und bereinigte Auszüge in `nachweise/`.

**Weiter:** [Checkpoint](checkpoint.md) → [Betriebsprüfung Tag 4](../tag-4/index.md).
