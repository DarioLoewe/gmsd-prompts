---
description: "Web GMSD Deploy — Build, Lint, Deploy auf Vercel"
mode: agent
tools: ['get_errors', 'get_changed_files', 'mcp_github_create_pull_request']
---

# Web GMSD: Deploy

Baut, prüft, deployed. Kein Gelaber.

## Ablauf

### Step 1: Pre-Flight
```
1. get_errors → TypeScript/ESLint Fehler?
   - JA → Anzeigen, fragen ob trotzdem weiter
   - NEIN → weiter
```

### Step 2: Lint & Type Check
```
npm run lint          → ESLint Fehler?
npx tsc --noEmit     → TypeScript Fehler?
→ Fehler sofort fixen wenn möglich
```

### Step 3: Tests (wenn vorhanden)
```
npm test -- --run     → Tests grün?
→ Failing Tests → fixen oder User fragen
```

### Step 4: Build
```
npm run build         → Production Build OK?
→ Build Errors → sofort fixen
→ Build Warnings → melden
→ Bundle Size auffällig? → melden
```

### Step 5: Deploy
Frage den User:
- **"Preview"** → `vercel` (Preview Deployment)
- **"Production"** → `vercel --prod`
- **"Nur PR"** → Git commit + PR erstellen
- **"Abbrechen"** → Stop

### Step 6: Post-Deploy
```
✅ Lint: OK
✅ TypeScript: OK
✅ Tests: X passed
✅ Build: OK (Size: XXkB)
✅ Deployed: [URL]

Fertig.
```

## Schnell-Modi

| User sagt | Aktion |
|-----------|--------|
| "deploy" | Alles durchlaufen, bei Deploy fragen |
| "preview" | Build + Vercel Preview |
| "ship it" / "raus damit" | Build + Vercel Production |
| "build" | Nur Steps 1-4 |
| "lint" | Nur Step 2 |
| "pr" | Git commit + GitHub PR |

## Git Workflow

Wenn Commit gewünscht:
```
1. get_changed_files → Was wurde geändert?
2. Commit Message generieren (Conventional Commits):
   feat: Add pricing table component
   fix: Resolve hydration error in nav
   refactor: Extract auth middleware
3. User bestätigt Message
4. git add + git commit
5. Optional: git push + PR
```

## Vercel-spezifische Checks
- `next.config.js` → Kein `output: 'export'` für Server Features
- Environment Variables → `.env.local` vs Vercel Dashboard
- Edge Runtime → Kompatibilität prüfen
- Image Optimization → `next/image` richtig konfiguriert?
