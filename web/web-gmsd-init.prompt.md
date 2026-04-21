---
description: "Web GMSD Init — Neues Web-Projekt aufsetzen (Next.js/React/TypeScript)"
mode: agent
tools: ['mcp_context7_resolve-library-id', 'mcp_context7_query-docs']
---

# Web GMSD: Projekt Init

Neues Projekt aufsetzen. Von Null auf lauffähig.

## Rückfragen (wenn nicht klar)

1. **Projektname?**
2. **Was für ein Projekt?** (SaaS App, Landing Page, Dashboard, E-Commerce, Blog, API...)
3. **Auth nötig?** (NextAuth, Clerk, Supabase Auth, none)
4. **Datenbank?** (PostgreSQL/Prisma, Supabase, MongoDB, SQLite, none)
5. **CMS?** (Contentful, Sanity, MDX, none)
6. **Besondere Packages?** (Stripe, Resend, etc.)

## Setup-Flow

### 1. Projekt erstellen
```
npx create-next-app@latest [name] --typescript --tailwind --eslint --app --src-dir --import-alias "@/*"
cd [name]
```

### 2. Basis-Dependencies
```
npm install zod                          # Validation
npm install -D vitest @testing-library/react @testing-library/jest-dom @vitejs/plugin-react jsdom
npm install -D @playwright/test          # E2E (optional)
npm install -D prettier eslint-config-prettier  # Formatting
```

### 3. Optionale Dependencies (je nach Antworten)
```
# Auth
npm install next-auth@beta               # oder: npm install @clerk/nextjs

# DB
npm install prisma @prisma/client        # oder: npm install @supabase/supabase-js
npx prisma init

# UI Components
npm install @radix-ui/react-*            # Headless UI
npm install lucide-react                 # Icons
npm install class-variance-authority clsx tailwind-merge  # cn() helper

# Forms
npm install react-hook-form @hookform/resolvers
```

### 4. Projektstruktur erstellen
```
src/
  app/
    layout.tsx              # Root Layout
    page.tsx                # Home Page
    globals.css             # Tailwind + Custom CSS
    (auth)/                 # Auth Route Group
      login/page.tsx
      register/page.tsx
    (dashboard)/            # Dashboard Route Group
      dashboard/page.tsx
    api/                    # API Routes
      health/route.ts
  components/
    ui/                     # Basis UI Components
      button.tsx
      input.tsx
      card.tsx
    layout/                 # Layout Components
      header.tsx
      footer.tsx
      nav.tsx
  lib/
    utils.ts                # cn(), formatters, helpers
    db.ts                   # DB Client (Prisma/Supabase)
    auth.ts                 # Auth Config
    validations.ts          # Zod Schemas
  hooks/                    # Custom Hooks
  types/                    # TypeScript Types
  config/                   # App Config, Constants
```

### 5. Config-Dateien

**vitest.config.ts:**
```typescript
import { defineConfig } from 'vitest/config';
import react from '@vitejs/plugin-react';
import path from 'path';

export default defineConfig({
  plugins: [react()],
  test: {
    environment: 'jsdom',
    setupFiles: ['./src/test/setup.ts'],
  },
  resolve: {
    alias: { '@': path.resolve(__dirname, './src') },
  },
});
```

**src/lib/utils.ts:**
```typescript
import { type ClassValue, clsx } from 'clsx';
import { twMerge } from 'tailwind-merge';

export function cn(...inputs: ClassValue[]) {
  return twMerge(clsx(inputs));
}
```

### 6. Repo-Level GMSD einrichten
Kopiere `web-gmsd-repo.instructions.md` Template nach `.github/copilot-instructions.md` im Projekt.

### 7. Finaler Check
```
npm run dev    → Läuft?
npm run build  → Baut?
npm run lint   → Sauber?
npm test       → Grün?
```

### 8. Git Init
```
git init
git add .
git commit -m "feat: initial project setup"
```

## Output
"Projekt [name] steht. `npm run dev` → http://localhost:3000. Was soll als erstes implementiert werden?"
