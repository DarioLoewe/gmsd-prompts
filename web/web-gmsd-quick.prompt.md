---
description: "Web GMSD Quick — Schnellbefehle für Web-Projekte"
mode: agent
tools: ['mcp_context7_resolve-library-id', 'mcp_context7_query-docs', 'get_errors', 'get_changed_files']
---

# Web GMSD: Quick Commands

Schnellbefehle. Kein Plan, einfach machen.

## Befehle

### `build` / `bau`
```
npm run build → Ergebnis melden (Errors, Warnings, Bundle Size)
```

### `dev`
```
npm run dev → "Dev Server läuft auf http://localhost:3000"
```

### `deploy` / `ship it` / `raus damit`
```
Lint → Type Check → Test → Build → vercel --prod
```

### `preview`
```
Build → vercel → Preview URL melden
```

### `lint` / `check`
```
npm run lint + npx tsc --noEmit → Ergebnis
```

### `test`
```
npm test -- --run → Ergebnis
```

### `errors` / `fehler`
```
get_errors → Liste anzeigen
```

### `status`
```
get_errors + get_changed_files → Zusammenfassung
```

### `docs [library]` / `nachschlagen [library]`
```
mcp_context7_resolve-library-id → ID
mcp_context7_query-docs → Ergebnis zusammenfassen
```
Beispiel: "docs next.js app router", "nachschlagen tailwind v4"

### `what changed` / `was hab ich gemacht`
```
get_changed_files → Zusammenfassung
```

### `new component [name]`
Erstellt neue React Component mit TypeScript + Tailwind Boilerplate:
```tsx
// components/[name].tsx
interface [Name]Props {
  // ...
}

export function [Name]({ }: [Name]Props) {
  return (
    <div className="">
      {/* TODO */}
    </div>
  );
}
```

### `new page [route]`
Erstellt neue Next.js Page:
```
app/[route]/page.tsx      → Page Component
app/[route]/loading.tsx   → Loading State
app/[route]/error.tsx     → Error Boundary (optional)
```

### `new api [route]`
Erstellt neue API Route:
```
app/api/[route]/route.ts → GET/POST Handler mit Zod Validation
```

### `new hook [name]`
Erstellt neuen Custom Hook:
```
hooks/use-[name].ts → Hook mit TypeScript
hooks/__tests__/use-[name].test.ts → Test
```

### `install [package]` / `add [package]`
```
→ Prüfe ob schon in package.json
→ npm install [package]
→ Context7: Docs für das Package nachschlagen
→ Basis-Setup vorschlagen
```

### `commit` / `cm`
```
get_changed_files → Conventional Commit Message generieren → User bestätigt
```

## Verwendung
Einfach den Befehl tippen. Kann als Suffix nach Implementierung:
"Mach X... und dann deploy"
