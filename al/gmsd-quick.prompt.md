---
description: "GMSD Quick — Schnellbefehle für häufige Aktionen"
mode: agent
tools: ['al_build', 'al_publish', 'refreshXlf', 'saveTranslatedTexts', 'getTextsToTranslate', 'get_errors', 'get_changed_files']
---

# GMSD: Quick Commands

Schnellbefehle. Kein Plan, keine Analyse, einfach machen.

## Befehle

### `build` / `bau`
```
al_build → get_errors → Ergebnis melden
```

### `deploy` / `publish` / `raus damit`
```
al_build → refreshXlf → getTextsToTranslate → saveTranslatedTexts 
→ al_build → al_publish → Ergebnis melden
```

### `translate` / `übersetzen`
```
al_build → refreshXlf → getTextsToTranslate → saveTranslatedTexts
→ Ergebnis: X Texte übersetzt
```

### `errors` / `fehler`
```
get_errors → Liste anzeigen
```

### `status` / `was liegt an`
```
get_errors → get_changed_files → Zusammenfassung:
- X geänderte Dateien
- X Fehler
- Unübersetzte Texte?
```

### `clean` / `aufräumen`
```
al_build → get_errors → Fehler fixen → al_build → repeat bis sauber
```

### `what changed` / `was hab ich gemacht`
```
get_changed_files → Zusammenfassung der Änderungen mit Objekttypen
```

### `new [typ] [name]`
Erstellt ein neues AL-Objekt:
```
new table "Custom Data"      → Neue Tabelle mit Boilerplate
new page "Custom List"       → Neue List-Page
new codeunit "Custom Mgt"    → Neue Codeunit
new tableext "Sales Header"  → Neue Table Extension
new pageext "Sales Order"    → Neue Page Extension
new enum "Custom Status"     → Neues Enum
new report "Custom Report"   → Neuer Report
```
→ Liest app.json für nächste freie ID
→ Liest settings.json für Suffix
→ Erstellt Datei im richtigen Ordner
→ Boilerplate mit allen Pflichtfeldern

## Verwendung

Einfach den Befehl tippen. Kein Prompt-Wechsel nötig.
Kann auch als Suffix nach einer Implementierung verwendet werden:
"Mach X... und dann deploy"
