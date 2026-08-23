# Architektur

## Zweck

Kurz erklären, welches System beschrieben wird und welche fachliche Aufgabe es erfüllt.

## Hauptkomponenten

```text
<Komponente A>
    ↓
<Komponente B>
    ↓
<Komponente C>
```

Für jede Hauptkomponente dokumentieren:

- Aufgabe,
- wichtigste Dateien/Module,
- Eingaben und Ausgaben,
- relevante Abhängigkeiten.

## Datenfluss

Beschreiben, wie Daten durch das System laufen:

1. `<Quelle>`
2. `<Verarbeitung>`
3. `<Speicherung>`
4. `<Ausgabe/Frontend/Publish>`

## Source vs. Generated

- Source: `<Pfad>`
- Generated: `<Pfad>`
- Generator/Build: `<Befehl oder Modul>`

## Persistenz

Falls relevant:

- Datenbank(en),
- lokale Dateien,
- Cache,
- Runtime-State,
- Backups.

## Externe Systeme

- APIs,
- Datenquellen,
- Hosting,
- Auth-Anbieter,
- externe Dienste.

Keine Secrets dokumentieren.

## Laufzeit

Falls relevant:

```text
Start → Verarbeitung → Speicherung → Ausgabe → Monitoring
```

## Grenzen und bekannte Architekturentscheidungen

Festhalten:

- was bewusst nicht Teil des Systems ist,
- welche Kompromisse gewählt wurden,
- welche Bereiche später erweitert werden können.

Diese Datei beschreibt den realen aktuellen Aufbau, nicht eine Wunscharchitektur.
