# Gemeinsamer GitHub-Projektstandard

Dieser Standard definiert, wie Repositories als gemeinsame Arbeitsbasis für Menschen, KI-Assistenten, Codex und Deployment genutzt werden.

GitHub erfüllt dabei je nach Projekt bis zu vier Rollen:

1. **Source Control** – Quellcode, Versionen, Commits und Branches.
2. **Arbeitsraum** – gemeinsame Aufgaben, Reviews, Dokumentation und Übergaben.
3. **Öffentliche Projektdarstellung** – README, Demo-Links und nachvollziehbarer Projektstatus.
4. **Hosting/Deployment** – z. B. GitHub Pages oder automatisierte Veröffentlichungen.

Diese Rollen sollen getrennt dokumentiert werden, auch wenn sie technisch im selben Repository liegen.

## 1. Grundprinzip

Ein neues Teammitglied oder ein neuer KI-Agent soll ein Repository öffnen können und ohne Raten verstehen:

- was das Projekt ist,
- welche Dateien die Quelle der Wahrheit sind,
- wie die Architektur aufgebaut ist,
- was aktuell funktioniert,
- woran gerade gearbeitet wird,
- welche Dateien direkt bearbeitet werden dürfen,
- welche Dateien generiert werden,
- wie getestet und veröffentlicht wird,
- welche Regeln bei Änderungen eingehalten werden müssen.

## 2. Dokumentationsrollen

### `README.md`

Für Menschen, die das Projekt von außen ansehen.

Der README erklärt knapp:

- Zweck und Nutzen des Projekts,
- wichtigste Funktionen,
- Live-Demo oder Produktlink, falls vorhanden,
- verwendete Haupttechnologien,
- Status und Grenzen, wenn sie für Besucher relevant sind.

Der README ist keine interne Arbeitsanweisung und kein vollständiges Architekturhandbuch.

### `AGENTS.md`

Arbeitsvertrag für KI-Assistenten und automatisierte Coding-Agenten.

Er enthält insbesondere:

- erlaubte und geschützte Bereiche,
- Source-of-Truth-Regeln,
- Generated-vs-Source-Regeln,
- Test- und Validierungsanforderungen,
- Regeln für Änderungen, Cleanup und Übergaben,
- projektspezifische Gefahren oder bekannte Fallen.

### `docs/ARCHITECTURE.md`

Technische Struktur des Systems:

- Hauptkomponenten,
- Datenfluss,
- wichtige Abhängigkeiten,
- Grenzen zwischen Frontend, Backend, Daten, Generatoren und externen Diensten,
- relevante Laufzeit- und Speicherpfade.

### `docs/CURRENT_STATUS.md`

Aktueller belegbarer Projektstand:

- was fertig und verifiziert ist,
- was teilweise funktioniert,
- was offen ist,
- bekannte Probleme,
- nächste sinnvolle Arbeitsschritte.

Keine Wunschliste als scheinbar fertige Funktion darstellen.

### `docs/DEPLOYMENT.md`

Nur wenn Deployment/Hosting relevant ist:

- Build-/Publish-Ablauf,
- Hosting-Ziel,
- produktive Domain,
- Generatoren und veröffentlichte Artefakte,
- nötige Checks vor Veröffentlichung,
- Rollback- oder Recovery-Hinweise.

Secrets gehören nicht in diese Datei.

### `CONTRIBUTING.md`

Nur wenn der Workflow es rechtfertigt. Beschreibt den gemeinsamen Änderungsprozess für Menschen und Agenten: Branches, Tests, Reviews und Merge-Regeln.

## 3. Source-of-Truth-Hierarchie

Wenn Informationen widersprüchlich sind, gilt grundsätzlich folgende Reihenfolge:

1. tatsächlich ausgeführter und getesteter Quellcode,
2. aktuelle Konfiguration und Tests,
3. `docs/CURRENT_STATUS.md`,
4. `docs/ARCHITECTURE.md`,
5. `AGENTS.md` für Arbeitsregeln,
6. `README.md` für öffentliche Beschreibung,
7. ältere Notizen und historische Dokumente.

Dokumentation muss nach relevanten Änderungen mit dem realen System synchronisiert werden.

## 4. Hosting und Quellcode trennen

Bei GitHub-Pages- oder Generator-Projekten muss klar dokumentiert sein:

- welche Dateien echte Quellen sind,
- welche Dateien generierte Veröffentlichungsartefakte sind,
- welcher Generator oder Build-Prozess sie erzeugt,
- ob generierte Dateien direkt bearbeitet werden dürfen.

Wenn eine Datei generiert wird, wird grundsätzlich die Quelle oder der Generator geändert und anschließend neu erzeugt. Direkte Änderungen an generierten Dateien sind nur erlaubt, wenn das Projekt dies ausdrücklich vorsieht.

## 5. Regeln für KI-Zusammenarbeit

Ein KI-Agent soll vor Änderungen:

1. `README.md` lesen,
2. `AGENTS.md` lesen,
3. relevante Architektur-/Statusdokumente lesen,
4. den tatsächlichen Codezustand prüfen,
5. erst danach Änderungen planen.

Ein Agent darf nicht:

- Funktionen erfinden, die im Repository nicht belegt sind,
- generierte Dateien bearbeiten, wenn die Quelle geändert werden muss,
- Secrets oder private Daten committen,
- große Refactorings ohne belegbaren Nutzen durchführen,
- Tests oder Sicherheitsprüfungen umgehen, nur damit ein Build grün wird,
- unbekannte Dateien löschen, nur weil sie unbenutzt wirken.

## 6. Änderungsstandard

Für eine sinnvolle Änderung gilt:

1. Problem oder Ziel verstehen.
2. Betroffene Source-of-Truth-Dateien identifizieren.
3. Kleinste saubere Änderung durchführen.
4. Relevante Tests/Validatoren ausführen.
5. Sichtbares Verhalten prüfen, wenn UI betroffen ist.
6. Dokumentation aktualisieren, wenn Architektur, Workflow oder Status geändert wurden.
7. Nach größeren Änderungen auf tote Dateien, Duplikate, temporäre Workarounds und veraltete Referenzen prüfen.
8. Erst nach Verifikation löschen oder vereinfachen.
9. Commit mit verständlicher, sachlicher Nachricht erstellen.

## 7. Tests und Release

Jedes Projekt definiert die Prüfungen, die wirklich zu ihm passen. Mögliche Ebenen:

- Syntax/Lint,
- Unit-/Regressionstests,
- Datenintegrität,
- Browser-/Responsive-Prüfung,
- Accessibility,
- SEO,
- Security,
- Generator-/Build-Verträge,
- Live-Smoke-Test nach Veröffentlichung.

Nicht jedes Projekt benötigt jede Ebene. Die Regeln sollen realistisch und projektspezifisch sein.

## 8. Branches, Pull Requests und direkte Commits

Für kleine, klar begrenzte Solo-Änderungen kann direkt auf dem Hauptbranch gearbeitet werden, wenn der Zustand vorher geprüft und die Änderung getestet wurde.

Für größere, riskante oder parallele Arbeiten werden Branches und Pull Requests bevorzugt. Das gilt besonders bei:

- Architekturänderungen,
- Security-/Auth-Themen,
- Datenmigrationen,
- Deployment-Änderungen,
- mehreren gleichzeitig arbeitenden Menschen oder Agenten.

## 9. Sicherheitsregeln

Nie committen:

- Passwörter,
- API-Schlüssel,
- private Tokens,
- echte Zugangsdaten,
- private Kundendaten,
- produktive `.env`-Dateien,
- private Datenbanken oder Backups ohne ausdrücklichen Grund und Prüfung.

Stattdessen `.env.example`, neutrale Beispieldaten und dokumentierte Konfigurationsnamen verwenden.

## 10. Empfohlene Grundstruktur

```text
repository/
├── README.md
├── AGENTS.md
├── CONTRIBUTING.md          # optional
├── docs/
│   ├── ARCHITECTURE.md
│   ├── CURRENT_STATUS.md
│   └── DEPLOYMENT.md        # wenn relevant
├── src/ oder projektspezifische Quellen
├── tests/                   # wenn relevant
└── .github/                 # Workflows, Templates, CI falls nötig
```

Nicht jedes Repository braucht jede Datei. Der Standard soll Klarheit schaffen, keine künstliche Bürokratie.

## 11. Projektarten

### Öffentliche Portfolio-/Website-Repositories

README ist besucherorientiert. Interne Regeln und Deployment-Details gehören in `AGENTS.md` und `docs/`.

### Anwendungen und interne Tools

README erklärt Produkt und Nutzung. Architektur, Datenmodell, Rollen und Sicherheitsgrenzen werden separat dokumentiert.

### Daten-/Generator-Projekte

Source-vs-Generated-Grenze und Publish-Prozess müssen besonders eindeutig sein.

### Experimentelle Projekte

Status und Grenzen klar kennzeichnen. Experimente nicht als produktionsreife Funktionen beschreiben.

## 12. Definition of Done

Eine Änderung gilt erst als abgeschlossen, wenn:

- das gewünschte Verhalten umgesetzt ist,
- relevante Tests bestanden sind,
- keine bekannte Regression eingeführt wurde,
- Dokumentation mit dem realen Stand übereinstimmt,
- generierte Artefakte korrekt aus ihrer Quelle erzeugt wurden,
- keine Secrets oder unbeabsichtigten privaten Daten enthalten sind,
- der Commit den tatsächlichen Inhalt verständlich beschreibt.

## 13. Ziel des Standards

Der Standard soll ermöglichen, dass Sandro, ChatGPT, Codex und weitere Assistenten denselben Projektzustand verstehen und ohne unnötige Wiederholung oder widersprüchliche Annahmen weiterarbeiten können.

GitHub ist damit nicht nur Code-Speicher, sondern die gemeinsame, versionierte Arbeits- und Wissensbasis des Projekts.
