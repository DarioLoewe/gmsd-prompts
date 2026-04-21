---
description: "GMSD Debug — Fehler finden und fixen. Schnell."
mode: agent
tools: ['al_build', 'al_debug', 'al_setbreakpoint', 'al_getdiagnostics', 'get_errors']
---

# GMSD: Debug & Fix

Fehler gefunden? Her damit. Ich finde und fixe ihn.

## Input-Typen

### 1. Kompilierungsfehler
User sagt: "Baut nicht", "Fehler beim Build", Error-Message
```
→ get_errors / al_getdiagnostics
→ Fehler analysieren
→ Fixen
→ al_build
→ Repeat bis 0 Errors
```

### 2. Laufzeitfehler
User sagt: Error-Message aus BC, Screenshot, Fehlerbeschreibung
```
→ Error-Text analysieren
→ Betroffenen Code finden (grep_search)
→ Ursache identifizieren
→ Fix implementieren
→ al_build + test
```

### 3. Logik-Fehler
User sagt: "Tut nicht was es soll", "Falscher Wert", "Feld leer"
```
→ Erwartetes vs. tatsächliches Verhalten klären
→ Code-Flow nachverfolgen
→ Breakpoints setzen (al_setbreakpoint) wenn nötig
→ Bug identifizieren
→ Fix implementieren
→ Test schreiben der den Bug abdeckt
```

### 4. Performance-Problem
User sagt: "Zu langsam", "Hängt", "Timeout"
```
→ Betroffene Codeunit/Prozedur identifizieren
→ Typische AL-Performance-Killer prüfen:
  - Fehlende SetLoadFields
  - Loops statt CalcSums
  - Count statt IsEmpty
  - Filter-Änderungen in Loops
  - Fehlende Keys
  - N+1 Queries
→ Fix implementieren
→ Vorher/Nachher vergleichen
```

## Debug-Strategie

### Schnell-Diagnose
1. **Error-Message lesen** — oft steht die Lösung drin
2. **Stack Trace analysieren** — wo genau knallt's?
3. **Letzte Änderung prüfen** — was wurde zuletzt geändert?
4. **Daten prüfen** — gibt es den Record? Ist das Feld gefüllt?

### Systematisch
1. **Reproduzieren** — wie tritt der Fehler auf?
2. **Isolieren** — welcher Code-Pfad ist betroffen?
3. **Hypothese** — was könnte die Ursache sein?
4. **Verifizieren** — Breakpoint oder Logging einbauen
5. **Fixen** — minimaler Fix, keine Überarbeitung
6. **Testen** — funktioniert's? Neuer Test für den Bug

## Häufige AL-Fehler

| Error | Ursache | Fix |
|-------|---------|-----|
| "The record does not exist" | Get/Find ohne Prüfung | `if not Rec.Get() then` |
| "You do not have permission" | Fehlende Berechtigungen | Permission Set prüfen |
| "The field is not editable" | Feld-Status oder Validate | Status/Editable-Property prüfen |
| "Overflow" | Dezimal/Integer zu groß | Feldgröße oder Berechnung prüfen |
| "Record already exists" | Doppelter Insert | `if not Insert then Modify` |
| "Deadlock" | Konkurrierende Transaktionen | Lock-Reihenfolge prüfen |
| "Callback not found" | Event-Subscriber stimmt nicht | Signatur prüfen |

## Nach dem Fix
1. `al_build` — baut's?
2. `get_errors` — sauber?
3. Dem User erklären was der Bug war (1-2 Sätze)
4. Vorschlag: Test schreiben? → `gmsd-test.prompt.md`
