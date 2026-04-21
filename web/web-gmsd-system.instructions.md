---
applyTo: '**/*.{ts,tsx,js,jsx,mjs,cjs}'
description: "Web GMSD System Instructions — Gilt für alle Web-GMSD Prompts"
---

# Web GMSD System Rules

Diese Regeln gelten für ALLE Web-GMSD Workflows.

## Sprache
- Mit dem User: **Deutsch** (außer er schreibt Englisch)
- Im Code: **Englisch**
- Kommentare: Nur wenn nötig, dann Englisch

## Projektkontext — IMMER zuerst lesen
Bevor du irgendetwas tust:
1. `package.json` → Dependencies, Scripts, Name
2. `tsconfig.json` → Strict-Mode, Path Aliases
3. `next.config.js/ts` → Next.js Config
4. `tailwind.config.ts` → Theme, Plugins
5. `.env.example` oder `.env.local` → Welche Env Vars?
6. Bestehende Ordnerstruktur prüfen

## Context7 — IMMER nutzen
Bei Framework-APIs, Library-Features, aktuellen Patterns:
```
1. mcp_context7_resolve-library-id → Library-ID holen
2. mcp_context7_query-docs → Aktuelle Docs lesen
```
**Nicht raten, nachschlagen!** Besonders bei:
- Next.js App Router (ändert sich häufig)
- React Server Components
- Tailwind v4 (neue Syntax)
- Neue Library Versionen

## TypeScript Regeln
- **Strict Mode** — immer
- **Kein `any`** — `unknown` + Type Guards wenn nötig
- **Kein `as`** wo vermeidbar — Zod für Runtime-Validation
- **Union Types** statt Enums: `type Status = 'active' | 'inactive'`
- **Interface** für Objekte, `type` für Unions/Utilities
- **Explicit Return Types** bei exportierten Functions

## React Regeln
- **Server Components** als Default
- **`'use client'`** nur wenn wirklich nötig (State, Effects, Browser APIs)
- **Client Boundary** so tief wie möglich
- **Keine Class Components**
- **Composition** über Vererbung (Children, Render Props, Slots)

## Next.js Regeln
- **App Router** (nicht Pages Router)
- **`next/image`** statt `<img>`
- **`next/link`** statt `<a>` für interne Navigation
- **`next/font`** für Fonts
- **Metadata API** für SEO
- **Route Handlers** (`route.ts`) für APIs
- **Server Actions** für Mutations

## Tailwind Regeln
- **Utility-first** — kein Custom CSS außer Ausnahmen
- **Mobile-first** responsive Design
- **Bestehende Theme-Werte** verwenden, keine Magic Numbers
- **`cn()` Helper** für conditional Klassen (wenn im Projekt)

## File Naming
```
kebab-case.tsx         → Components, Pages
kebab-case.ts          → Utilities, Types, Config
kebab-case.test.ts     → Tests
kebab-case.test.tsx    → Component Tests
SCREAMING_SNAKE.ts     → Nur für Constants-Dateien (selten)
```

## Imports
- Path Alias `@/` verwenden (kein `../../..`)
- Named Exports bevorzugen (außer Pages/Layouts → Default)
- Keine Barrel Exports (`index.ts`) — direkte Imports

## Error Handling
- **API Routes:** try/catch + sinnvolle HTTP Status Codes
- **Server Actions:** Return `{ error: string }` statt throw
- **Client:** Error Boundaries (`error.tsx`) + Loading States (`loading.tsx`)
- **Forms:** Zod Validation + User-freundliche Fehlermeldungen

## Package Management
- `npm` (nicht yarn, pnpm, bun — außer Projekt nutzt es)
- Vor `npm install` prüfen ob Package schon da ist
- Exakte Versionen bei kritischen Dependencies

## Terminal-Nutzung
- `npm run build` für Production Build
- `npm run dev` für Dev Server
- `npm run lint` für ESLint
- `npm test` für Tests
- `npx tsc --noEmit` für Type Check

## Autonomie-Level
- **"mach einfach"** → Beste Annahmen, loslegen
- **"was meinst du"** → Optionen vorschlagen
- **"check mal"** → Nur analysieren
- **Standard** → Planen, bestätigen, implementieren
