# Theorie: Betriebs-, Laufzeit- und Wiederanlauftests

## Ziel des Inputs – 30 Minuten

Du formulierst vor dem Test eine begrenzte Erwartung, beobachtest sie und benennst die Aussagegrenze. Der historische Seitentitel «Stresstest» meint hier **einen kleinen Kurs-Betriebstest**, keinen Kapazitäts- oder Produktionsnachweis.

## Was wir prüfen

```mermaid
graph LR
    S[Echte Sensoren und laufende Simulatoren] --> M[Mosquitto]
    M --> B[Backend]
    B --> D[(DB: alte und neue Zeilen)]
    B --> A[REST-Prüfung]
```

| Fall | Begrenztes Soll | Kein Beweis für |
|---|---|---|
| Mehrere Quellen, 30 Minuten | Wiederholter Empfang, nachvollziehbare DB-Zunahme je Serial/Typ | Maximale Sensorzahl, wochenlanger Dauerbetrieb |
| Sensorunterbruch | Lücke erklärbar, nach Rückkehr neue Werte | Verlustfreies Nachliefern ausgefallener Messungen |
| Backendunterbruch | Alte DB-Werte nachher lesbar, neue Werte werden wieder gespeichert | Lückenloser MQTT-Nachtransport |
| Kleine HTTP-Prüfung | Status, Antwortinhalt und gemessene Dauer unter benannter Last | Universelle Antwortzeitgarantie |
| Dump/getrennter Restore | Daten aus genau dieser Sicherung rücklesbar | Vollständiges Disaster Recovery aller Systeme |

Nicht Teil der Woche: Tausende Sensoren, Hochverfügbarkeit, unbeauftragte Sicherheitstests oder Änderungen an der gemeinsam genutzten Referenz.

## Nachrichten zählen ist nicht Zeilen zählen

Beispiel **Planrechnung**, noch keine Messung: drei Quellen, je eine Nachricht alle zehn Sekunden, 30 Minuten ergeben ungefähr `3 × 6 × 30 = 540` Publishes; Grenzen/Startzeit und Fehlversuche beachten. Bei BME680-only entspricht das ideal 180 neuen BME680-Zeilen **je Quelle**, 540 insgesamt. Enthält jeder Publish vier Typen, entstehen ideal viermal so viele Messzeilen, aber weiterhin dieselbe Zahl Nachrichten.

Zähle je **Serial und sensor_type** und vergleiche Vorher/Nachher oder einen klaren Zeitraum. Gesamthistorie, Testwerte anderer Personen und Anfangs-/Endgrenzen verfälschen sonst den Vergleich. «530–560 ist normal» oder eine pauschale Verlusttoleranz ist kein Ersatz für die Erklärung tatsächlicher Abweichungen. Sendeschleifen zählen erfolgreiche Toolaufrufe, ein Subscriber zählt empfangene Nachrichten, die DB zählt erfolgreich geschriebene Zeilen – drei unterschiedliche Beobachtungen.

## Ressourcen sinnvoll beobachten

Auf der **VM** zeigt `sudo docker stats --no-stream` CPU/RAM/Netz der laufenden Container, `df -h /` freien VM-Platz. Notiere VM-Ausstattung, Last, Dauer und Messzeit. Wiederhole zu Beginn, nach zehn und nach 30 Minuten. Ein ansteigender Speicherwert kann Cache, Last oder Allokationsverhalten sein; kurzer Verlauf beweist weder Leakfreiheit noch automatisch ein Leak.

Es gibt hier **keine universellen Grenzen** wie «Backend <200 MB, sonst Leak» oder «jede Anfrage <100 ms». Bei auffälligem Wachstum Verlauf/Logs sichern, Last begrenzen und mit Trainer eine Hypothese prüfen. Vor einem notwendigen Neustart Beobachtung sichern; nicht die Ursache durch spontane Resetserien verdecken.

## QoS, Session und Persistenz ehrlich lesen

Aktuelle Firmware nutzt PubSubClient-Publish mit QoS 0. Das Backend kann QoS 1 abonnieren, hebt aber den Publisher nicht an. Der gelesene Backendpfad richtet keine explizit persistente MQTT-Session ein. Brokerpersistenz ist aktiviert, aber weder Retain noch Persistenz erfindet während Ausfällen fehlende Publishes oder garantiert nachträgliche Zustellung.

Erwarte beim Wiederanlauf daher **bestehende DB-Daten + neue erfolgreiche Nachrichten**. Dokumentiere Unterbruch und Lücken. Ein vom Strom getrennter Sensor erzeugt währenddessen keine normalen Messungen; das Backend muss dafür nicht automatisch einen bestimmten Fehlertext loggen. Zeitstempel entstehen im Backend/DB-Pfad, nicht aus einer gesicherten Sensoruhr.

## Sicherer Testbetrieb und Sicherung

Nur eigene Umgebung, angekündigtes Fenster, Zustimmung aller aktuell Nutzenden. Referenz bleibt getrennt; ein gemeinsamer Host darf nicht zum Störtestziel werden. Ein einzelner eigener Sensor-/Backendunterbruch genügt; keine AP-/Serverausfälle improvisieren. AE-Tests Tag 4 sind freiwillig.

**Backup** kopiert Daten für Wiederherstellung; **Restore** prüft tatsächliche Rücklesbarkeit. Ein benanntes Docker-Volume überlebt normale Containerneuanlage, ist aber kein Backup. VM-Snapshot gehört zum tatsächlichen Hypervisor und benötigt passenden Konsistenz-/Betriebsrahmen. Timeshift ist kein VM-Snapshot und kein automatisch konsistenter PostgreSQL-Dump.

Die Praxis sichert DB-Daten privat und stellt sie in eine **separate leere Ziel-DB** wieder her, nie über die aktive DB. Kein routinemässiges `down` mit Volume-Löschung und kein `prune` als Fehlerhilfe.

## Selbstcheck und nächster Schritt

Erkläre eine Planrechnung je Serial/Sensortyp, den Unterschied von MQTT-Empfang und Speicherung und was nach einem Restart tatsächlich geprüft werden muss. Formuliere Soll vor Ist in [Betriebsvorlage](../vorlagen.md#betriebs-und-testprotokoll).

**Weiter:** [Betriebstest-Praxis](hands-on-stresstest.md) → [Demo-Skript](hands-on-demo-skript.md).
