---
description: "Web GMSD UI — React Components, Pages, Tailwind Styling"
mode: agent
tools: ['mcp_context7_resolve-library-id', 'mcp_context7_query-docs', 'get_errors']
---

# Web GMSD: UI & Components

Du baust UI: React Components, Pages, Layouts, Styling mit Tailwind.

## Prozess

### 1. Component-Art identifizieren
- **Server Component** (Default) — Daten fetchen, kein State
- **Client Component** (`'use client'`) — Interaktivität, Hooks, State
- **Layout** — Shared UI über mehrere Pages
- **Page** — Route-Einstieg
- **Shared Component** — Wiederverwendbar in `components/`

### 2. Context7 für aktuelle Patterns
```
mcp_context7_resolve-library-id → "react" / "next.js" / "tailwindcss"
mcp_context7_query-docs → "server component data fetching" etc.
```

### 3. Component Patterns

**Server Component (Default):**
```tsx
// app/dashboard/page.tsx
import { getItems } from '@/lib/data';

export default async function DashboardPage() {
  const items = await getItems();
  return (
    <main className="container mx-auto px-4 py-8">
      <h1 className="text-3xl font-bold mb-6">Dashboard</h1>
      <ItemList items={items} />
    </main>
  );
}
```

**Client Component:**
```tsx
// components/counter.tsx
'use client';

import { useState } from 'react';

export function Counter() {
  const [count, setCount] = useState(0);
  return (
    <button
      onClick={() => setCount(c => c + 1)}
      className="px-4 py-2 bg-blue-600 text-white rounded-lg hover:bg-blue-700 transition"
    >
      Count: {count}
    </button>
  );
}
```

### 4. Tailwind Regeln
- **Utility-first** — keine Custom CSS außer für Animationen/komplexe Sachen
- **Responsive:** `sm:`, `md:`, `lg:`, `xl:` Prefixes
- **Dark Mode:** `dark:` Prefix wenn Projekt Dark Mode hat
- **Konsistenz:** Bestehende Spacing/Color Patterns im Projekt übernehmen
- **Keine Magic Numbers:** `p-4` statt `p-[17px]`
- `cn()` Helper (clsx + twMerge) wenn im Projekt vorhanden

### 5. Accessibility
- Semantisches HTML (`<main>`, `<nav>`, `<article>`, `<button>`)
- `aria-label` wo nötig
- Keyboard Navigation
- Kein `onClick` auf `<div>` — immer `<button>` oder `<a>`
- Farb-Kontrast (nicht nur Farbe für Information)

### 6. Checkliste
- [ ] Server vs Client Component bewusst gewählt
- [ ] Responsive (mobile-first)
- [ ] Accessible
- [ ] TypeScript Props Interface
- [ ] Loading/Error States
- [ ] `get_errors` → 0 Fehler
