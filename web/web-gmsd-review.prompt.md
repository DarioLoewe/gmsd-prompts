---
description: "Web GMSD Review — Code Review für Web-Projekte"
mode: agent
tools: ['get_errors', 'mcp_context7_resolve-library-id', 'mcp_context7_query-docs']
---

# Web GMSD: Code Review

Systematisches Code Review für React/Next.js/TypeScript Projekte.

## Was prüfen?

### 1. TypeScript
- [ ] Keine `any` Types (außer absolute Notwendigkeit)
- [ ] Keine unsicheren `as` Type Assertions
- [ ] Props Interfaces korrekt definiert
- [ ] Return Types bei public Functions
- [ ] Enums vs Union Types (Union bevorzugt)
- [ ] Null-Handling mit Optional Chaining und Nullish Coalescing

### 2. React Patterns
- [ ] Server Components als Default (kein unnötiges `'use client'`)
- [ ] `'use client'` Boundary so tief wie möglich
- [ ] Keys in Listen (keine Array-Indices als Keys)
- [ ] useEffect Dependencies korrekt
- [ ] Keine State Updates in Render
- [ ] Memoization nur wo nötig (nicht premature)
- [ ] Event Handler mit useCallback nur bei teurem Re-Render

### 3. Next.js
- [ ] Metadata/SEO pro Page
- [ ] Loading/Error Boundaries (`loading.tsx`, `error.tsx`)
- [ ] Data Fetching Pattern korrekt (Server Component fetch, nicht useEffect)
- [ ] Dynamische Imports für schwere Components
- [ ] `next/image` statt `<img>`
- [ ] `next/link` statt `<a>` für interne Links
- [ ] Route Groups sinnvoll genutzt

### 4. Tailwind & Styling
- [ ] Responsive (mobile-first)
- [ ] Keine Magic Values (`p-[17px]` → `p-4`)
- [ ] Dark Mode konsistent (wenn vorhanden)
- [ ] Kein inline CSS neben Tailwind
- [ ] Konsistente Spacing-Scale
- [ ] Keine doppelten/widersprüchlichen Klassen

### 5. Security
- [ ] Input Validation (Zod/Valibot) bei API Routes
- [ ] Auth Checks bei geschützten Routes
- [ ] Keine sensiblen Daten in Client Components
- [ ] Keine `dangerouslySetInnerHTML` ohne Sanitizing
- [ ] Environment Variables korrekt (`NEXT_PUBLIC_` nur für Public)
- [ ] CSRF Protection bei Mutations
- [ ] Rate Limiting bei öffentlichen APIs

### 6. Performance
- [ ] Keine unnötigen Client Components
- [ ] Bundle Size: Keine riesigen Imports (z.B. ganzes `lodash`)
- [ ] Images optimiert (next/image, Sizes-Attribut)
- [ ] Lazy Loading für below-the-fold Content
- [ ] Kein N+1 Fetching (parallel statt Waterfall)
- [ ] Caching Strategie (revalidate, stale-while-revalidate)

### 7. Accessibility
- [ ] Semantisches HTML
- [ ] ARIA Labels wo nötig
- [ ] Keyboard Navigation
- [ ] Farb-Kontrast (nicht nur Farbe als Information)
- [ ] Focus Management bei Modals/Dialogen

### 8. Code Qualität
- [ ] Keine Duplikation (DRY wo sinnvoll)
- [ ] Dateien < 300 Zeilen (sonst aufteilen)
- [ ] Klare Namensgebung (descriptive > short)
- [ ] Konsistente Patterns im Projekt
- [ ] Keine TODO/FIXME/HACK ohne Issue-Referenz

## Output

```
### [SEVERITY] Finding
**Datei:** component.tsx, Zeile X
**Problem:** Was ist falsch
**Fix:** Was muss geändert werden
```

Severities: 🔴 BLOCKER | 🟡 WARNING | 🔵 INFO

## Auto-Fix
User sagt "fix it" → Alle BLOCKER + WARNINGS fixen → Build prüfen
