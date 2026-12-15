# ADR-0001: Ein durchgehender Aufbaupfad für die PE-Lernplattform

Status: accepted

Datum: 2026-12-14

## Kontext

Die bisherige Anleitung wechselte zwischen direktem Debian, VM und nativer Brokerinstallation. Der spätere Compose-Broker konnte dadurch mit Port 1883 kollidieren. Ein API-Nachweis an Tag 2 setzte Backend/DB voraus, die erst Tag 3 folgten. AE darf nicht von einem rechtzeitigen PE-Aufbau abhängig sein.

## Entscheidung

Die Hauptstrecke übernimmt eine **bereitgestellte Debian-VM auf vorhandenem Server**; Ausstattung und Zugang werden lokal bestätigt. PE nutzt Standardbenutzer und sudo, keinen verpflichtenden Hypervisoraufbau oder Firmwareentwicklungsweg. An Tag 2 wird der Mosquitto-Service des vorhandenen Compose isoliert gestartet, an Tag 3 derselbe Stack ergänzt. Eine gültige private Backend-Konfiguration liegt bereits **vor jedem Compose-Aufruf** vor. Vorhandene native Altbroker werden nur nach Eigentümerfreigabe kontrolliert gestoppt.

AE wird durch eine getrennte Trainer-Referenz und Dateidaten abgesichert. Plattformwahl und Wechsel erfolgen über Trainer mit geprüftem U3, nicht während eines laufenden Lernblocks. PE weist die eigene Messkette weiter nach.

## Konsequenzen

Ein Brokerpfad vermeidet Doppelinstallation und unnötige Portwechsel. Trainer müssen VM, private Vorlage, Firmware und Referenz tatsächlich vorbereiten. Ausfalltests bleiben auf die eigene Umgebung beschränkt. Ein gemeinsamer Host bleibt ein dokumentiertes Restrisiko. MQTT-Abonnement-QoS und Brokerpersistenz begründen keinen garantierten Nachtransport; Wiederanlauf wird mit bestehenden und neuen Daten geprüft. Diese Lernwegentscheidung ändert weder SuvaSense noch AE und ersetzt keine technische Generalprobe.
