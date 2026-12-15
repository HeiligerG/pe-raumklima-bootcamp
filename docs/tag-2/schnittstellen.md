# U2 – Nachricht verständlich übergeben

## Auftrag und Voraussetzung

Bereite im 25-Minuten-Fenster eine **kurze nutzbare Übergabe** vor, keine 90-/120-Minuten-Joint-Session. Broker läuft und mindestens zwei Nachrichten sind empfangen. Empfänger sind **EDB und AE-Trainer**, nicht ein spontan einberufenes AE-Team. Der bestehende [MQTT-Vertrag](../projekt/mqtt-vertrag.md) wird gelesen, nicht neu verhandelt.

## Schritte und erwartetes Ergebnis

1. Kopiere den U2-Teil der [Verbindungsvorlage](../vorlagen.md#verbindungspaket-und-ubergabe). Notiere Umgebung, Betriebsansprechperson, Serial, Quelle und Empfangszeiten.
2. Wähle eine tatsächlich empfangene Nachricht. Zeige Topic `suva/SERIAL/data` sowie `bme680.temp`/`hum`. Erkläre Temperatur in °C, Feuchte in %, Druck/Gas als weitere Felder. Simulation ausdrücklich sagen.
3. Erkläre die Grenze: «Heute ist MQTT-Empfang nachgewiesen. DB und API prüfen wir Tag 3.» Keine `/health`- oder App-Demo voraussetzen.
4. Übergib Datei/Pfad über vereinbarte Kursablage. EDB/Trainer öffnet den Stand und erklärt Quelle und einen Wert in eigenen Worten. Ist niemand frei, Trainer übernimmt die zeitversetzte Übermittlung; Empfang bis Bestätigung offen lassen.
5. Offene Schritte und Rückfall notieren. Fehlt der Broker-Nachweis, liefert Trainer eine **bezeichnete Beispieldatei** für EDB/AE-Trainer. PE arbeitet am eigenen Schritt weiter, keine erfundene bestandene U2.

## Was bleibt stabil?

- Topic-/Payloadformat aus vorhandenem Code. AE nutzt später **REST**, nicht direkt MQTT.
- U1-Regeln kommen von EDB vor AE-Tag-2-Statuslogik. **R1** bleibt gültig, PE ändert keine Grenzen oder Feuchtelogik.
- Keine zusätzlichen API-Keys, Zeitstempelformate oder Backendfeatures erfinden. Widersprüche gehen an die zuständigen Trainer.
- Keine direkten CO₂-ppm-Werte aus dem BME680-Gaswert ableiten.

## Selbstcheck und nächster Schritt

Jede PE-Person zeigt einen eigenen Schritt und erklärt ein Feld. Empfänger findet den Stand und weiss, was **noch nicht** geprüft ist. Speichere U2-Version und Empfang in `verbindung.md`; nutze bei Fragen die [Hilfestufen](../start/arbeitsweise.md#hilfe-bei-blockaden).

**Weiter:** [Checkpoint](checkpoint.md) → [Tag 3: U3 mit vollständiger API-Adresse](../tag-3/hands-on-integration.md). Übersicht: [U0–U6](../zusammenarbeit.md).
