---
description: "GMSD Deploy — Bauen, Übersetzen, Publishen in einem Rutsch"
mode: agent
tools: ['al_build', 'al_publish', 'refreshXlf', 'saveTranslatedTexts', 'getTextsToTranslate', 'getTranslatedTextsByState', 'get_errors']
---

# GMSD: Deploy Pipeline

Baut, übersetzt und published das aktuelle AL-Projekt. Kein Rumgefrage — einfach machen.

## Ablauf

### Step 1: Pre-Flight Check
```
1. get_errors → Gibt es Fehler im Workspace?
   - JA → Fehler anzeigen, fragen ob trotzdem weiter
   - NEIN → weiter
```

### Step 2: Build
```
1. al_build → Kompilieren + .g.xlf generieren
   - FEHLER → Anzeigen + sofort fixen wenn möglich
   - OK → weiter
```

### Step 3: Übersetzen
```
1. refreshXlf → Sprachdateien synchronisieren
2. getTextsToTranslate → Unübersetzte Texte holen
3. Falls unübersetzt:
   a. Deutsche Übersetzungen aus Code-Comments extrahieren
   b. saveTranslatedTexts → Batch-speichern
   c. getTranslatedTextsByState state="needs-review-translation" → Prüfen
4. Falls alles übersetzt → weiter
```

### Step 4: Final Build
```
1. al_build → Finale Kompilierung
2. get_errors → Letzte Prüfung
   - FEHLER → Stop + anzeigen
   - OK → weiter
```

### Step 5: Publish
Frage den User mit Optionen:
- **Publish mit Debug** → `al_publish` (Standard)
- **Publish ohne Debug** → al_publishwithoutdebug
- **Nur Package** → al_package (nur .app Datei)
- **Abbrechen** → Stop

### Step 6: Bestätigung
```
✅ Build: OK
✅ Übersetzung: X Texte übersetzt
✅ Published: [Umgebung]

Fertig.
```

## Schnell-Modi

**User sagt "deploy"** → Alles durchlaufen, bei Publish fragen
**User sagt "publish"** → Direkt publishen (Steps 1-5 automatisch)
**User sagt "build"** → Nur Steps 1-4, kein Publish
**User sagt "translate"** → Nur Step 3
