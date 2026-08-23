# AGENTS.md

## Projektkontext

Kurz beschreiben:
- Was ist das Projekt?
- Was ist die wichtigste Source of Truth?
- Welche Bereiche sind produktiv, experimentell oder generiert?

## Vor jeder Änderung

1. `README.md` lesen.
2. `AGENTS.md` lesen.
3. Relevante Dateien in `docs/` lesen.
4. Tatsächlichen Codezustand und Git-Status prüfen.
5. Keine Annahmen treffen, wenn der Repository-Zustand etwas anderes zeigt.

## Source of Truth

- Primäre Quellen: `<Pfad(e)>`
- Generierte Artefakte: `<Pfad(e)>`
- Konfiguration: `<Pfad(e)>`
- Tests/Validatoren: `<Pfad(e)>`

## Geschützte Bereiche

Nicht ohne ausdrücklichen Grund ändern:

- `<kritische Datei/Pfad>`
- `<Deployment/Generator>`
- `<Security/Secrets-Konfiguration>`

## Generated Files

`<Pfad>` wird aus `<Quelle/Generator>` erzeugt.

Regel: Nicht direkt bearbeiten. Quelle ändern, Generator ausführen, Output prüfen.

## Änderungsregeln

- Kleine, fokussierte Änderungen bevorzugen.
- Bestehende Architektur respektieren.
- Keine Features oder Zustände behaupten, die nicht belegt sind.
- Keine Tests entfernen oder abschwächen, um Fehler zu verdecken.
- Keine unbekannten Dateien ohne Verifikation löschen.
- Nach größeren Änderungen Dead Code, Duplikate, veraltete Referenzen und temporäre Workarounds prüfen.

## Validierung

Vor Abschluss ausführen:

```bash
# projektspezifische Befehle hier eintragen
```

Bei UI-Änderungen zusätzlich Desktop und Mobile prüfen.

## Security

Nie committen:

- Secrets,
- Tokens,
- Passwörter,
- produktive `.env`-Dateien,
- private Daten oder Backups.

## Dokumentation

Wenn Architektur, Datenfluss, Deployment oder belegbarer Projektstatus geändert wurde, relevante Datei in `docs/` aktualisieren.

## Übergabe

Am Ende klar festhalten:

- was geändert wurde,
- was getestet wurde,
- was bewusst nicht geändert wurde,
- welche offenen Risiken oder nächsten Schritte bestehen.
