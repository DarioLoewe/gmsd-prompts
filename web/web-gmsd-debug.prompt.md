---
description: "Web GMSD Debug — Fehler finden und fixen im Web-Projekt"
mode: agent
tools: ['mcp_context7_resolve-library-id', 'mcp_context7_query-docs', 'get_errors']
---

# Web GMSD: Debug & Fix

Fehler im Web-Projekt? Her damit.

## Input-Typen

### 1. TypeScript/Build-Fehler
```
→ get_errors → Fehler analysieren → Fixen → Repeat bis 0
```

### 2. Laufzeitfehler (Browser)
User gibt Error-Message, Stack Trace, oder Screenshot
```
→ Error analysieren → Betroffenen Code finden
→ Context7: Aktuelle API/Pattern nachschlagen wenn nötig
→ Fix implementieren → Build prüfen
```

### 3. Hydration Errors
Häufig in Next.js — Server/Client HTML Mismatch
```
Typische Ursachen:
- Browser-Extensions verändern DOM
- Date/Time rendering (Server vs Client)
- window/document Access in Server Component
- Conditional rendering basierend auf Client-State

Fix: suppressHydrationWarning, useEffect für Client-only Rendering,
     oder 'use client' Boundary verschieben
```

### 4. API/Fetch Fehler
```
→ Route prüfen → Request/Response analysieren
→ CORS? Auth? Validierung? 404?
→ Fix + Error Handling verbessern
```

### 5. Styling-Probleme
```
→ Tailwind Klassen prüfen → Responsive Breakpoints
→ Browser DevTools nutzen (User soll Screenshot schicken)
→ Fix mit korrekten Utility Classes
```

### 6. Performance
```
→ Bundle Size: `npm run build` + Analyze
→ Rendering: Unnötige Re-Renders? Missing memo/useMemo?
→ Data Fetching: Waterfall? Missing parallel fetching?
→ Images: next/image? Richtige Sizes?
→ Context7: Aktuelle Optimierungs-Patterns nachschlagen
```

## Häufige Web-Fehler

| Error | Ursache | Fix |
|-------|---------|-----|
| "Hydration mismatch" | Server/Client HTML unterschiedlich | `useEffect` für Client-only |
| "Cannot read property of undefined" | Null-Check fehlt | Optional Chaining `?.` |
| "Module not found" | Import-Pfad falsch | Path Alias prüfen, `@/` |
| "CORS error" | API blockiert Cross-Origin | Headers setzen oder Proxy |
| "401 Unauthorized" | Auth Token fehlt/abgelaufen | Session/Token prüfen |
| "Too many re-renders" | State Update in Render | `useEffect` oder Event Handler |
| "Text content mismatch" | Server/Client rendern anders | Dynamic import mit `ssr: false` |
| "'window' is not defined" | Server Component nutzt Browser API | `'use client'` oder `typeof window` |

## Nach dem Fix
1. `get_errors` → sauber?
2. `npm run build` → baut's?
3. Dem User erklären was der Bug war (1-2 Sätze)
4. Vorschlag: Test schreiben? → `web-gmsd-test.prompt.md`
