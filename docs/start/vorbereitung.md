# Vorbereitung und Durchführung für Trainer

## Vor der Woche lokal bestätigen

Diese Seite ist eine Vorbereitungsliste, **kein ausgeführtes Prüfprotokoll**. Die Hauptstrecke nutzt eine zugewiesene Debian-VM auf bereitgestelltem Server. Bestand und Ressourcen sind noch vor Ort zu bestätigen; kein verdeckter Proxmox-/Hypervisor-Neuaufbau.

| Parameter | Vor Kursbeginn konkret eintragen/prüfen |
|---|---|
| Menschen und Zeit | Anzahl PE/AE/EDB, Vorkenntnisse, PE-Betreuung und Vertretung, Moderation, Räume; 08–16 Uhr und Pausen bestätigen |
| Tag 1 Begrüssung | 08:00–08:45 ist **organisatorische Annahme**; AE-Einbettung separat prüfen, keine Zusatzzeit behaupten |
| VM | Hostverantwortung, Debian-Version, Architektur, vCPU, RAM, Disk/Reserve, Konsolenzugang, Standardbenutzer und sudo, SSH-Zustand |
| Netz | Tatsächliche VM-Adresse/Präfix, DHCP-Reservierung oder bestätigte Konfiguration, Gateway/DNS/Interface, Laptop- und Sensorroute, WLAN 2.4 GHz, Clientisolation, gezielte Firewallregeln |
| Werkzeuge | Git, curl, Python3, MQTT-Clients, Docker Engine und Compose v2; geprüfter Installationsweg oder vorbereitete VM, Paket-/Imagezugriff |
| Quellstand | Freigegebener SuvaSense-Commit, passende Firmware; Backend-Dockerfile baut derzeit amd64; tatsächliche Ports und bestehende Belegungen |
| Private Konfiguration | Passendes privates `Backend/.env`-Template **vor Tag 2**, DB-/pgAdmin-Zugänge geschützt verteilt, Werte durch PE prüfen lassen; Ausschluss vor Kopieren, Buildkontext/Cache privat behandeln |
| Sensoren | Beschriftete Geräte, vorhandene Seriennummern, bekannte Firmware, Datenkabel, serieller Monitor, Ersatzgerät; Flashen/Defekte bei Trainer |
| Ablage und Regeln | Bestehender Kursordner, Sicherungsweg, lokale EDB-Seiten/R1 und gemeinsamer Kursstand; keine erfundene EDB-Website |

## Referenz und Betrieb trennen

Bereite eine **geprüfte Trainer-Referenz** getrennt von PE vor: bevorzugt anderer Host, sonst separate VM mit Zugriffs-/Ressourcentrennung. Ein gemeinsamer Host bleibt gemeinsame Ausfallquelle. Keine Störtests auf Referenz oder gemeinsamem Host. Separate Datenquelle vorsehen; nicht den einzigen Referenzsensor auf PE umstellen. Ersatzdaten/Video lokal öffnen können.

Vor AE-Live-Anbindung Tag 3 entscheidet das Trainerteam rechtzeitig über die aktive Quelle. PE wird nur nach vollständigem [U3](../zusammenarbeit.md) genutzt, sonst Referenz oder bezeichnete Datei. Die PE-Zeitplanung reserviert keinen AE-Unterricht. Trainer übermitteln Änderungen zentral mit Version/Zeitfenster; kein stiller Rückwechsel.

Vorhandenes Compose veröffentlicht **auch PostgreSQL 5432**, daneben 1883/9001, 8080 und pgAdmin 5050. Nur die benötigten Netzzugriffe im freigegebenen isolierten Schulungsnetz zulassen, Management/DB gezielt begrenzen; Firewall nicht pauschal deaktivieren. Anonymer MQTT-Zugriff ist keine Produktionsfreigabe. Referenz nicht durch Tests oder freizügige Zugänge gefährden.

## Fachliche und technische Generalprobe

Mit dem tatsächlichen freigegebenen Stand ausführen und in [Vorlagen](../vorlagen.md) Datum, Prüfer und Ist festhalten:

1. Lernendenähnlicher Benutzer erreicht VM per SSH und kann Docker mit sudo bedienen. Vorbereitete vs. selbst ausgeführte Schritte trennen.
2. Private Vorlage ist gültig **vor isoliertem Brokerstart**, nicht versioniert und lokal ausgeschlossen; `dc config --quiet` ohne Werteausgabe erfolgreich. Buildkontext und ggf. private Cachekopien prüfen.
3. Alten nativen Broker/Portbelegung erkennen, nur nach Eigentümerbestätigung stoppen. Danach **denselben** Compose-Broker für Tag 2/3 verwenden.
4. Vorbereiteten Sensor mit echtem Serialprotokoll konfigurieren und zwei Nachrichten sehen; Simulator als Rückfall. Kein Nachtransportversprechen.
5. Nachricht → Backend → DB-Zeile je Typ → Sensorliste → PushBundle-API auf VM und zweitem Laptop. Browserfetch aus tatsächlichem AE-Kontext prüfen.
6. **Bekannten AE-Mismatch separat klären:** Einige AE-Beispiele erwarten noch flache Messfelder bzw. eine andere Sensorliste. Reale API liefert `items[].serial_number` und `items[].readings.bme680.temp_c/hum_pct`. Zuständiger AE-Trainer klärt den dort verwendeten Stand; PE ändert keine AE-/SuvaSense-Dateien und baut keinen Adapter.
7. Mit AE-Betreuung Dateirückfall nach Live-Laden **und bei frischem Start ohne vorherige Sensorliste** prüfen. Nur API gezielt stören, lokale App/Datei erreichbar lassen. Kein vollständiger Browser-Offline-Mythos.
8. Eigener Betriebs-/Wiederanlauftest prüft alte DB-Daten **und neue** Nachrichten nach Neustart; Lücken dokumentieren. Backup auf getrenntes Ziel rücklesen, nicht auf aktive DB überschreiben.
9. Demo-Dauer anhand realer Personenzahl festlegen, Material vom Präsentationsgerät öffnen. [Tag 5](../tag-5/index.md) ist eine Beispielbelegung, kein behaupteter Gästeplan.

## Begleitung im Kurs

Pro Block eine kurze Vorführung plus Erklärung je Person einplanen, bei grosser Gruppe gestaffelt in Reserve. Aufgaben und Ausführen/Gegenprüfen wechseln; bei Einzelarbeit Trainer als Gegenprüfung. Nutze die [Hilfestufen](arbeitsweise.md#hilfe-bei-blockaden). Bei fehlendem Fortschritt Zugang, Auftrag, Verständnis und nächsten kleinen Schritt klären; Betreuung zeitnah wieder anbieten. AE-/EDB-Lernende sind kein Ersatz für verfügbare PE-Betreuung.

Schnellere Lernende können einen zweiten Sensor, eine präzisere Diagnose oder getrennten Restore vertiefen. Langsamere bearbeiten zuerst eine vollständige Kette mit kurzer Dokumentation. Offene Schritte bleiben sichtbar; kein Nachholen am Abend. U2 darf Simulation sein; U3 darf später als Eigennachweis folgen, während AE mit Referenz arbeitet. [U0–U6](../zusammenarbeit.md) bleiben unverändert.
