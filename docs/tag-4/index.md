# Tag 4 – 11. August

## :material-target: Tagesziel

Am Ende des Tages:

- [ ] Die Plattform läuft seit mindestens **30 Minuten stabil**
      mit **3+ Sensoren parallel**
- [ ] Du hast ein **fertiges Demo-Skript** und eine
      **Probe-Demo** durchgeführt
- [ ] Die **gemeinsame Demo-Show um 16:30** lief erfolgreich
- [ ] Die AE-Apps haben **live** Daten von deinem Backend
      angezeigt

## :material-clock-outline: Ablauf

| Zeit | Phase | Inhalt |
|------|-------|--------|
| 08:00–08:15 | :material-weather-sunny: Daily | Stand-up im Team |
| 08:15–10:00 | :material-hammer-wrench: Infra-Stresstest | Mehrere Sensoren parallel, 90 Min |
| 10:00–12:00 | :material-hammer-wrench: Stresstest (Fortsetzung) | Lange Laufzeit, Verbindungsabbrüche |
| 12:00–13:00 | :material-food: Mittag | |
| 13:00–14:30 | :material-hammer-wrench: Stresstest / Puffer | Debuggen, snapshot machen |
| 14:30–15:00 | :material-hammer-wrench: Demo-Vorbereitung | Demo-Skript schreiben, Probe-Demo |
| 15:15–16:00 | :material-clipboard-check-outline: Tagesabschluss | Was läuft, was nicht, letzte Handgriffe |
| **16:30–17:30** | **:material-account-group: Gemeinsame Demo-Show** | **Alle Teams (PE + AE) präsentieren live** |

!!! warning "Höhepunkt des Tages: 16:30 Demo-Show"
    Die **gemeinsame Demo-Show** ist der Höhepunkt der Woche.
    Hier sieht das Publikum (alle Teilnehmer, Trainer, ggf.
    Gäste) das **komplette Endprodukt** in Aktion: Sensoren
    senden live, Backend persistiert, AE-Apps zeigen die Daten.

    **Vorbereitung ist alles.** Der Vormittag ist Stresstest
    (Plattform muss stehen), der frühe Nachmittag ist Demo-
    Vorbereitung, die Show ist um 16:30.

## :material-school: Was lernst du heute?

- Wie du eine Plattform **mit mehreren Sensoren gleichzeitig**
  betreibst
- Wie du **Metriken** sammelst und interpretierst (RAM, CPU,
  DB-Counts)
- Wie du **Verbindungsabbrüche** und **Restarts** sauber
  überstehst
- Wie du eine **Live-Demo** vorbereitest und präsentierst
- Wie du in der Demo auf **Probleme** reagierst (Backup-Plan)

## :material-hammer-wrench: Was baust du heute?

- Stresstest-Protokoll (Metriken dokumentiert)
- Demo-Skript (Stichwortkarten)
- Backup-Video (für Notfall)
- (Optional) Snapshot der VM, `pg_dump` der DB

## :material-check-all: Definition of Done

- [ ] Theorie: Stresstest verstanden (warum, was, wie
      beobachten)
- [ ] Stresstest mit 3+ Sensoren für 30+ Min stabil
- [ ] Backend-RAM < 200 MB nach 30 Min
- [ ] DB-Counts entsprechen der Erwartung
- [ ] Backend-Restart überlebt ohne Datenverlust
- [ ] Demo-Skript geschrieben
- [ ] Probe-Demo durchgeführt (ohne Crash)
- [ ] Backup-Video aufgenommen
- [ ] Snapshot der VM existiert
- [ ] **Demo-Show um 16:30 lief erfolgreich**

## :material-arrow-right: Weiter

- [Theorie: Stresstest](theorie-stresstest.md) – was testen wir
- [Hands-on: Stresstest](hands-on-stresstest.md) – 9-Schritt-Prozedur
- [Hands-on: Demo-Skript](hands-on-demo-skript.md) – was zeigen wir
- [Gemeinsame Demo-Show](gemeinsame-demo.md) – der 16:30-Auftritt
- [Checkpoint Tag 4](checkpoint.md) – Tagesabschluss

## Voraussetzungen

- Docker-Stack läuft stabil (von Tag 3)
- Mindestens 3 ESPs verfügbar
- Theorie gelesen