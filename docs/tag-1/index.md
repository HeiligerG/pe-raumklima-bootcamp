# Tag 1 – Debian-VM übernehmen

## Tagesziel und Voraussetzungen

Du meldest dich **selbst** per SSH an der zugewiesenen VM an, erklärst Host/VM/Container, zeigst deren Netzadresse und prüfst die Werkzeuge. Dein Umgebungsblatt unterscheidet bereitgestellte und selbst eingerichtete Teile. Linux-Vorkenntnisse brauchst du nicht.

Benötigt: Laptop, Trainerzugang zur VM bzw. Konsole, Standardbenutzer mit sudo, bestätigte Netzangaben und freigegebener SuvaSense-Stand. Fehlt etwas, mit PE-Trainer klären; nicht einen anderen Server aufbauen.

## Ablauf – 390 Arbeitsminuten

| Zeit | Min. Arbeit | Auftrag und sichtbares Ergebnis |
|---|---:|---|
| 08:00–08:45 | 45 | Begrüssung, U0: Auftrag/R1 und eigenen Beitrag nennen |
| 08:45–09:15 | 30 | [Projekt](../projekt/ueberblick.md), [Setup](../start/setup.md): Datenweg und drei Ausführungsorte skizzieren |
| 09:15–09:45 | 30 | [Linux/SSH Schritte 1–3](hands-on-debian.md): eigenes Terminal und Benutzer erkennen |
| 09:45–10:00 | – | Pause |
| 10:00–12:00 | 120 | [Debian-Praxis](hands-on-debian.md): SSH, Netz und Werkzeuge prüfen/einrichten; Rollen wechseln |
| 12:00–13:00 | – | Mittag |
| 13:00–13:30 | 30 | [ESP32-Input](theorie-esp32.md): vorbereitetes Gerät identifizieren, Firmware-/Trainerrolle erklären |
| 13:30–14:15 | 45 | Checkout/Versionsstand und lokale Ergebnisablage prüfen; Umgebung dokumentieren |
| 14:15–14:30 | – | Pause |
| 14:30–15:30 | 60 | Reserve/Coaching: fehlende Schritte selbst wiederholen, Wiederherstellungsweg mit Trainer festhalten |
| 15:30–16:00 | 30 | [Checkpoint](checkpoint.md): jede Person zeigt/erklärt, sichert und nennt nächsten Schritt |

**Organisatorische Annahme:** Die Begrüssung 08:00–08:45 wird vor Ort bestätigt. Bei Abweichung passt der Trainer die Arbeitsblöcke innerhalb 390 Minuten an, nicht Pausen oder Feierabend. Keine Zusatztermine für AE ableiten.

## Arbeitsschritte und erwartete Ausgaben

1. [Setup](../start/setup.md) öffnen, Ergebnisvorlagen kopieren und U0-Kursstand auffinden.
2. [Hands-on Debian](hands-on-debian.md) abarbeiten: zuerst SSH-Zustand, dann System/Netz, danach Werkzeuge. Erwartet: eigener Benutzer, tatsächliche VM-IP, Docker-/Compose-Versionen und verständliche Statusausgaben.
3. Am vorbereiteten Sensor USB-Port und Seriennummernkennzeichnung zeigen; nichts flashen. [ESP32-Theorie](theorie-esp32.md) mit dem Gerät verbinden.
4. `umgebung.md` und erste Blocknachweise ausfüllen. Jede Person führt mindestens Zugang und einen weiteren eigenen Schritt vor.

## Selbstcheck / Definition of Done

- [ ] Eigener SSH-Zugang mit bestätigtem Hostschlüssel, Standardbenutzer und sudo funktioniert.
- [ ] Host, VM, Container und die Bedeutung von `localhost` erklärt.
- [ ] Tatsächliche Netzkonfiguration dokumentiert, Erreichbarkeit vom Laptop geprüft.
- [ ] Git, Docker/Compose und Diagnosewerkzeuge geprüft; vorbereitete Installation ehrlich markiert.
- [ ] Freigegebener Checkout und Umgebungsblatt auffindbar, Sicherung geöffnet.
- [ ] Offene Punkte mit PE-Trainer und nächstem Schritt notiert, kein unbelegter Snapshot behauptet.

## Blockadehilfe und Nachweis

Bei SSH-Fehler zuerst Ziel/Port, Benutzer, VM-Konsole und Hostschlüssel mit Trainer prüfen. Bei fehlenden Paketen den bestätigten Installationsweg nutzen; keine fremden Netzkonfigurationen übernehmen. [Hilfestufen](../start/arbeitsweise.md#hilfe-bei-blockaden) und [Checkpoint](checkpoint.md) begrenzen Diagnose und sichern eigene Schritte.

Nachweis: `umgebung.md`, bereinigte Versions-/Netzauszüge und Vorführung, **keine Zugangsdaten**. Nächster Schritt am nächsten Kurstag: [Tag 2 – Broker und Nachricht](../tag-2/index.md).
