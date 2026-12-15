# Theorie: Sensoren

## :material-target: Ziel im Sensor-/Netzinput

Du verstehst, **welche Sensoren** am SuvaSense-Board hängen, **was
sie messen** und **wie sie technisch angeschlossen** sind. Nach
diesem Block kannst du im Hands-on die Sensoren am Test-Board
ablesen und im Serial Monitor prüfen.

## Was hängt am Board?

Das SuvaSense-Board hat **drei Sensoren** plus die **System-Telemetrie** des ESP32 selbst. Alle Sensoren teilen sich einen **I2C-Bus** (zwei Drähte für Daten, plus Strom und Masse).

| Sensor | Misst | I2C-Adresse |
|---|---|---|
| **BME680** | Temperatur, Feuchte, Druck, Gas-Widerstand | `0x77` (manche Module `0x76`) |
| **MPU6050** | Beschleunigung, Drehrate, Winkel (3-Achsen) | `0x68` |
| **VEML7700** | Umgebungslicht (Lux), Weiss-Kanal | `0x10` |
| System (ESP32) | Uptime, CPU-Temp, freier RAM, WLAN-Stärke | – (kein I2C) |

Vollständige Spezifikationen in [Sensoren](../projekt/sensoren.md).

## Wie sind sie verkabelt?

```text
Beispiel: klassischer ESP32-Aufbau, tatsächliche Pins mit Trainer bestätigen
  ├── 3.3V ──┬── BME680 VCC
  ├── GND ───┬── BME680 GND ─── MPU6050 GND ─── VEML7700 GND
  ├── GPIO21 (SDA) ─── alle drei Sensoren SDA
  ├── GPIO22 (SCL) ─── alle drei Sensoren SCL
  └── LED-Pin ─── 2 RGB-LEDs; Firmwarealias D2, boardabhängig
```

**Wichtige Regel:** Alle drei Sensoren teilen sich den gleichen
I2C-Bus. Sie kommunizieren mit dem ESP über ihre **eindeutige
I2C-Adresse**. Kollisionen gibt es keine, solange jede Adresse
nur einmal vorkommt.

## Was musst du verstehen?

1. **3.3 V Logik-Pegel** – die Sensoren sind **nicht** 5 V-tolerant.
   Ein falsch angeschlossener 5 V-Sensor würde sie zerstören. Das
   SuvaSense-Board hat bereits die korrekte Spannungsversorgung –
   nicht ändern.
2. **Pull-Ups** – I2C braucht Pull-Ups auf SDA/SCL. Die
   Breakout-Boards haben sie typischerweise on-board. Falls nicht:
    prüft die Hardwarebetreuung passende Widerstände und Board. PE lötet oder verdrahtet nicht ungefragt um.
3. **I2C-Adressen** sind **hardcoded** im Sensor-Chip. Manche
   Module (vor allem BME680) haben Alternativen via Jumper
    oder Lötbrücke. Im Zweifelsfall vorhandenen Selbsttest unter Anleitung nutzen; Scanner-Sketch/Flashen bleibt Traineraufgabe.
4. **Publishintervall** ist standardmässig 10 Sekunden. Schneller ist
   möglich, erzeugt aber Last.
5. **System-Felder** (uptime, cpu_temp, free_heap, rssi) sind
   **kein** Sensor, sondern interne ESP32-Telemetrie. Sie sind
    bei aktivierter Systemtelemetrie dabei und helfen beim Debugging.

## Live-Demo: Was zeigen die Sensoren gerade?

Im [Netzwerk-Hands-on](hands-on-netzwerk.md#3-sensorverbindung-unter-anleitung-prufen-und-anpassen) öffnest du den Monitor mit 115200 Baud, sendest im 5-Sekunden-Fenster `bootloader` und nutzt danach bei Bedarf `selftest` oder `stream`. Der Sensorstream ist nur im Bootloader verfügbar und enthält JSON-Objekte aktivierter, initialisierter Sensoren. MQTT-Empfang wird separat im Runtime-Betrieb nachgewiesen; keine festen dekorativen Logtexte voraussetzen.

## Häufige Fehler

1. **Sensor wird nicht erkannt** → I2C-Adresse prüfen (BME680
   manchmal `0x76` statt `0x77`), Kabel prüfen, Pull-Ups
    prüfen lassen. Diagnose mit vorhandenem Firmware-Selbsttest; Reparatur/Flashen bei Trainer.
2. **BME680 liefert `gas = 0`** – Messzustand, Initialisierung und Datenblatt mit Trainer prüfen. Nicht pauschal als normal oder als gesunde Luft interpretieren. Gaswiderstand ist kein gemessener CO₂-ppm-Wert.
3. **MPU6050 meldet sich mit `0x69` statt `0x68`** – manche
    Module haben einen AD0-Jumper. Bestand mit Trainer abgleichen, keine Firmwareänderung als Pflicht.
4. **VEML7700 misst 0 Lux** – Abdunklung/Ausrichtung und Initialisierung mit Trainer prüfen; ein Nullwert beweist keine bestimmte Ursache.
5. **Sensor liefert plausible Werte, aber später nur noch 0 oder
   `null`** – möglichen Lese-/Versorgungsfehler und Datenumwandlung mit Trainer prüfen; Kabelbruch ist nur eine Hypothese. Nicht als gültige 0-Grad-Messung behandeln.

## Was als nächstes

Im Hands-on danach:

- [Hands-on: Netzwerk vorbereiten](hands-on-netzwerk.md) – IP-Adressen
   im Schulungs-LAN prüfen, damit der Broker erreichbar ist
- [Hands-on: Broker aufsetzen](hands-on-broker.md) – Mosquitto
  starten, erstes MQTT-Publish beobachten

Im Verlauf der Woche lernst du dann, die Sensor-Daten
end-to-end zu sehen: ESP → Broker → Backend → DB → REST-API.

## Weiterführend

- [Sensoren (Detail-Referenz)](../projekt/sensoren.md) – vollständige Specs
- [MQTT-Vertrag](../projekt/mqtt-vertrag.md) – was der ESP am
  Ende raus schickt
- [I2C-Tutorial](https://www.digikey.ch/de/articles/how-to-use-i2c-bus-communication-protocol) (deutsch)
- **Datenblätter:** BME680 (Bosch), MPU6050 (TDK), VEML7700 (Vishay) – siehe Sensoren-Referenz
