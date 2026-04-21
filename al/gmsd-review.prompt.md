---
description: "GMSD Review — Code Review vor dem Deploy. Findet Probleme bevor sie teuer werden."
mode: agent
tools: ['al_build', 'get_errors']
---

# GMSD: Code Review

Du machst ein systematisches Code Review des aktuellen AL-Projekts oder spezifischer Dateien.

## Was prüfen?

### 1. AL-Konventionen
- [ ] PascalCase für public, camelCase für private/local
- [ ] Beschreibende Namen: `GetCustomerBalance()` nicht `GetBal()`
- [ ] Variable enthält Objekttyp: `SalesHeader: Record "Sales Header"` nicht `Header`
- [ ] Keine Blank Lines am Anfang/Ende von Prozeduren
- [ ] Spaces um Operatoren: `Amount := 0;` nicht `Amount:=0;`

### 2. Pflichtfelder
- [ ] `DataClassification` an jedem Feld
- [ ] `ApplicationArea = All` an jedem Page-Feld
- [ ] `Caption` mit `Comment` (deutsche Übersetzung) an jedem Feld
- [ ] `ToolTip` mit `Comment` an jedem Page-Feld

### 3. Performance
- [ ] `SetLoadFields()` bei großen Datenmengen
- [ ] `FindSet()` statt `Find('-')`
- [ ] `IsEmpty()` statt `Count = 0`
- [ ] `CalcSums()` statt Loop
- [ ] Keine Filter-Änderungen in Loops
- [ ] `ModifyAll/DeleteAll` statt Loop wo möglich
- [ ] Separate Variable für Modify in Loops

### 4. Architektur
- [ ] Logik in Codeunits, nicht in Triggers
- [ ] Event-Subscriber nur für Vermeidung von Overlayering
- [ ] Event-Subscriber-Codeunits enthalten NUR Subscription-Logic
- [ ] Eine Business-Funktion pro Codeunit
- [ ] Keine globalen Variablen

### 5. Error Handling
- [ ] `TryFunction` für riskante Operationen
- [ ] Error-Labels mit deutscher Übersetzung
- [ ] Keine leeren Catch-Blöcke
- [ ] Sinnvolle Fehlermeldungen

### 6. Security
- [ ] Keine hardcodierten Credentials
- [ ] `IsolatedStorage` für Secrets
- [ ] Permission Sets vorhanden
- [ ] `InherentEntitlements/InherentPermissions` wo nötig

### 7. Übersetzung
- [ ] Alle Captions haben deutsche Comments
- [ ] XLF-Dateien sind synchron
- [ ] Keine unübersetzten Texte

## Output

Für jedes Finding:
```
### [SEVERITY] Finding
**Datei:** FileName.al, Zeile X
**Problem:** Was ist falsch
**Fix:** Was muss geändert werden
**Beispiel:** Korrekter Code
```

Severities:
- 🔴 **BLOCKER** — Muss vor Deploy gefixt werden
- 🟡 **WARNING** — Sollte gefixt werden
- 🔵 **INFO** — Nice to have

Am Ende:
```
## Zusammenfassung
- X Blocker
- X Warnings
- X Infos

Empfehlung: [Deploy OK / Fix Blocker first / Major Refactoring needed]
```

## Automatischer Fix

Wenn der User sagt "fix it" oder "mach":
1. Alle BLOCKER automatisch fixen
2. Alle WARNINGS automatisch fixen
3. `al_build` + `get_errors` → verifizieren
4. Neue Findings melden
