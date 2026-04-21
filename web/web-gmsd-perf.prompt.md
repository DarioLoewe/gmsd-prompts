---
description: "Web GMSD Perf — Performance analysieren und optimieren"
mode: agent
tools: ['mcp_context7_resolve-library-id', 'mcp_context7_query-docs', 'get_errors']
---

# Web GMSD: Performance

Web-Performance analysieren und optimieren. Core Web Vitals, Bundle Size, Rendering.

## Diagnose

### 1. Build Analyse
```
npm run build → Output prüfen:
- Seitengrößen (First Load JS)
- Routen mit großen Bundles
- Dynamic vs Static Pages
```

### 2. Bundle Size
```
→ @next/bundle-analyzer installieren (wenn nicht vorhanden)
→ ANALYZE=true npm run build
→ Große Dependencies identifizieren:
  - Ganzes lodash → lodash-es oder nur nötige Funktionen
  - moment.js → date-fns oder dayjs
  - Große Icon-Libraries → Tree-Shaking prüfen
```

### 3. Rendering Performance
```
→ Unnötige 'use client' Boundaries?
→ Re-Render-Cascade? (Parent re-render → alle Children)
→ Schwere Berechnungen ohne useMemo?
→ Listen ohne Virtualisierung? (react-window)
```

### 4. Data Fetching
```
→ Waterfall Requests? (A → B → C statt parallel)
→ Fehlende Caching-Strategie?
→ Übermäßiges Client-Side Fetching statt Server Component?
→ Missing Suspense Boundaries?
```

## Optimierungs-Katalog

### Quick Wins
| Problem | Fix |
|---------|-----|
| Große Bundle Size | Dynamic Import: `next/dynamic` |
| Bilder langsam | `next/image` mit `sizes` + `priority` für LCP |
| Font Flash (FOUT) | `next/font` mit `display: swap` |
| Unnötige JS | Server Components statt Client |
| Doppeltes Fetching | Deduplizierung / React Cache |

### Medium Effort
| Problem | Fix |
|---------|-----|
| Langsame Listen | Virtualisierung (react-window/tanstack-virtual) |
| Re-Render Storms | React.memo + useCallback wo gemessen |
| API Waterfall | `Promise.all` / Parallel Routes |
| Keine Caching | ISR / `revalidate` konfigurieren |
| Large Dependencies | Ersetzen oder Tree-Shaking |

### Core Web Vitals
| Metrik | Ziel | Optimierung |
|--------|------|-------------|
| LCP | < 2.5s | Image Priority, Server Components, Font Optimization |
| FID/INP | < 200ms | Weniger Client JS, Code Splitting, Web Workers |
| CLS | < 0.1 | Feste Bild-Dimensionen, Font Fallback, Skeleton UI |

## Prozess
1. Messen (Build Output, Lighthouse, Bundle Analyzer)
2. Größte Bottlenecks identifizieren
3. Quick Wins zuerst
4. Messen → Vergleichen
5. Context7 für aktuelle Optimierungs-Patterns nutzen
