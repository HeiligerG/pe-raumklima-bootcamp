# Theorie: Sensoren

## :material-target: Ziel dieses Input-Blocks (45 Min)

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

```
ESP32 DevKitC v4
  ├── 3.3V ──┬── BME680 VCC
  ├── GND ───┬── BME680 GND ─── MPU6050 GND ─── VEML7700 GND
  ├── GPIO21 (SDA) ─── alle drei Sensoren SDA
  ├── GPIO22 (SCL) ─── alle drei Sensoren SCL
  ├── GPIO2 ─── Onboard-LED
  └── GPIO5/4 ─── 2× WS2813 RGB-LEDs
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
   4.7 kΩ zwischen SDA→3.3V und SCL→3.3V löten (oder
   Breakout-Board tauschen).
3. **I2C-Adressen** sind **hardcoded** im Sensor-Chip. Manche
   Module (vor allem BME680) haben Alternativen via Jumper
   oder Lötbrücke. Im Zweifelsfall: I2C-Scanner laufen lassen.
4. **Sampling-Rate** ist 10 Sekunden pro Bundle. Schneller ist
   möglich, erzeugt aber Last.
5. **System-Felder** (uptime, cpu_temp, free_heap, rssi) sind
   **kein** Sensor, sondern interne ESP32-Telemetrie. Sie sind
   im Payload immer dabei und helfen beim Debugging.

## Live-Demo: Was zeigen die Sensoren gerade?

Im Hands-on (oder jetzt, falls du schon Zugang hast) kannst du
im Arduino IDE den **Serial Monitor** öffnen (`Ctrl+Shift+M`,
Baud 115200) und ein Live-Bild der Sensordaten sehen:

```
=== Boot 47s, free heap 198432, RSSI -54 dBm ===
BME680:   temp=23.4  hum=51  press=1013.2  gas=145
VEML7700: lux=245.3  white=199
MPU6050:  acc=0.12,-0.03,9.81  gyro=0.10,0.20,-0.10  ang=1.5,-0.8,0.3
```

Das ist genau das, was später per MQTT rausgeht – du siehst es
schon lokal, bevor der Broker involviert ist. Super fürs
Debugging.

## Häufige Fehler

1. **Sensor wird nicht erkannt** → I2C-Adresse prüfen (BME680
   manchmal `0x76` statt `0x77`), Kabel prüfen, Pull-Ups
   prüfen, Stromversorgung prüfen. Diagnose: **I2C-Scanner**-
   Sketch listet alle erkannten Adressen.
2. **BME680 liefert `gas = 0`** – das ist kein Fehler, sondern
   normal bei fabrikfrischen Sensoren. Der Gas-Widerstand
   braucht ~24 h "Einbrennzeit" im normalen Raumklima, um
   sinnvolle Werte zu liefern.
3. **MPU6050 meldet sich mit `0x69` statt `0x68`** – manche
   Module haben einen AD0-Jumper. Im Code die Adresse anpassen.
4. **VEML7700 misst immer 0 Lux** – entweder komplett dunkel
   (Keller ohne Fenster) oder Sensor sitzt verkehrt herum
   (VEML7700 hat eine **Vorderseite**, die zum Licht zeigen muss).
5. **Sensor liefert plausible Werte, aber später nur noch 0 oder
   `null`** – Kabelbruch oder Wackelkontakt. Gerät neu
   einstecken, Kabel tauschen.

## Was als nächstes

Im Hands-on danach:

- [Hands-on: Netzwerk vorbereiten](hands-on-netzwerk.md) – IP-Adressen
  im Schulungs-LAN vergeben, damit der Broker erreichbar ist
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