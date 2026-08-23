# Deployment und Veröffentlichung

## Ziel

- Produktionsziel: `<GitHub Pages / VPS / Server / anderer Dienst>`
- Öffentliche Domain: `<URL>`
- Veröffentlichter Branch/Artefakt: `<Branch/Pfad>`

## Source of Truth

- Quellcode: `<Pfad>`
- Generator/Build: `<Pfad oder Befehl>`
- Veröffentlichte Artefakte: `<Pfad>`

## Publish-Ablauf

1. Repository-Zustand prüfen.
2. Relevante Tests und Validatoren ausführen.
3. Build/Generator ausführen, falls vorhanden.
4. Generierte Änderungen prüfen.
5. Veröffentlichung durchführen.
6. Live-Smoke-Test durchführen.

## Befehle

```bash
# projektspezifische Build-/Publish-Befehle
```

## Vor Veröffentlichung prüfen

- korrekte Domain und Canonicals,
- keine alten/stillgelegten URLs,
- keine Secrets oder privaten Daten,
- erwartete Assets vorhanden,
- zentrale Seiten/Funktionen erreichbar,
- Mobile/Desktop-Verhalten bei UI-Projekten,
- notwendige Tests erfolgreich.

## Rollback / Recovery

Beschreiben, wie auf eine bekannte funktionierende Version zurückgekehrt wird.

## Secrets und Konfiguration

Nur Variablennamen und Konfigurationswege dokumentieren. Keine echten Tokens, Passwörter oder privaten Schlüssel committen.
