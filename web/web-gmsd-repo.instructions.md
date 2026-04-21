# Projekt-spezifische Copilot Instructions

> **TEMPLATE** — Kopiere diese Datei nach `.github/copilot-instructions.md` in dein Projekt
> und passe die Werte unten an.

## Projekt

- **Name:** [PROJEKTNAME]
- **Typ:** [SaaS App / Landing Page / Dashboard / E-Commerce / API / ...]
- **Stack:** Next.js (App Router), React, TypeScript, Tailwind CSS
- **Deployment:** Vercel
- **Package Manager:** npm

## Ordnerstruktur

```
src/
  app/             → Pages, Layouts, API Routes
  components/      → React Components
    ui/            → Basis UI (Button, Input, Card...)
    layout/        → Header, Footer, Nav
    [feature]/     → Feature-spezifische Components
  lib/             → Utilities, DB Client, Auth, Validations
  hooks/           → Custom React Hooks
  types/           → Shared TypeScript Types
  config/          → App Config, Constants
  test/            → Test Setup, Helpers
```

## Konventionen

- Server Components als Default, `'use client'` nur wenn nötig
- Path Alias: `@/` → `src/`
- File Names: kebab-case (`user-profile.tsx`)
- Component Names: PascalCase (`UserProfile`)
- Hooks: `use-` Prefix (`use-debounce.ts`)
- Tests: `*.test.ts` / `*.test.tsx` neben der Datei
- Keine Barrel Exports (`index.ts`) — direkte Imports

## Styling

- Tailwind utility classes only
- `cn()` Helper aus `@/lib/utils` für conditional Classes
- [UI Library: Radix / shadcn/ui / eigene / ...]
- [Design Tokens: ...]

## Datenbank

- [Prisma + PostgreSQL / Supabase / MongoDB / keine / ...]
- Schema: `prisma/schema.prisma`

## Auth

- [NextAuth / Clerk / Supabase Auth / custom / keine / ...]

## API

- Route Handlers in `app/api/`
- Validation mit Zod
- [tRPC / REST / GraphQL / ...]

## Environment Variables

```
# Öffentlich (Client)
NEXT_PUBLIC_APP_URL=

# Server-only
DATABASE_URL=
AUTH_SECRET=
[WEITERE...]
```

## Scripts

```
npm run dev        → Development Server
npm run build      → Production Build
npm run lint       → ESLint
npm test           → Vitest
npm run test:e2e   → Playwright (optional)
```

## Wichtige Hinweise

- [Projektspezifische Regeln hier eintragen]
- [Z.B.: "Alle API Routes brauchen Auth Middleware"]
- [Z.B.: "Wir nutzen Server Actions statt API Routes für Mutations"]
- [Z.B.: "Feature Flags über Vercel Edge Config"]
