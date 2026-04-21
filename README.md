# GMSD Prompts — Get My Shit Done

Mono-Repo mit Copilot-Prompt-Ökosystemen für verschiedene Tech-Stacks.

## Was ist das?

Fertige Copilot Agent-Workflows für VS Code. Anforderung reinkippen — der Rest passiert automatisch: Rückfragen, Implementierung, Build, Test, Deploy, Archivierung.

## Struktur

```
gmsd-prompts/
├── al/                        # AL / Business Central
│   ├── gmsd.prompt.md              # Haupteingang
│   ├── gmsd-analyse.prompt.md      # Anforderungs-Analyse
│   ├── gmsd-copilot.prompt.md      # AI/Copilot Features
│   ├── gmsd-test.prompt.md         # Tests schreiben
│   ├── gmsd-deploy.prompt.md       # Build + Translate + Publish
│   ├── gmsd-review.prompt.md       # Code Review
│   ├── gmsd-debug.prompt.md        # Debugging
│   ├── gmsd-archive.prompt.md      # Dokumentation + DevOps
│   ├── gmsd-refactor.prompt.md     # Refactoring
│   ├── gmsd-quick.prompt.md        # Schnellbefehle
│   ├── gmsd-agents.prompt.md       # Agent-Routing
│   ├── gmsd-system.instructions.md # System-Regeln
│   └── gmsd.toolsets.jsonc         # Toolsets
│
├── web/                       # Web (React/Next.js/TypeScript/Tailwind)
│   ├── web-gmsd.prompt.md          # Haupteingang
│   ├── web-gmsd-api.prompt.md      # API Routes & Backend
│   ├── web-gmsd-ui.prompt.md       # UI Components
│   ├── web-gmsd-debug.prompt.md    # Debugging
│   ├── web-gmsd-test.prompt.md     # Tests (Vitest/RTL/Playwright)
│   ├── web-gmsd-deploy.prompt.md   # Build + Vercel Deploy
│   ├── web-gmsd-review.prompt.md   # Code Review
│   ├── web-gmsd-perf.prompt.md     # Performance
│   ├── web-gmsd-init.prompt.md     # Neues Projekt aufsetzen
│   ├── web-gmsd-quick.prompt.md    # Schnellbefehle
│   ├── web-gmsd-system.instructions.md  # System-Regeln
│   ├── web-gmsd.toolsets.jsonc     # Toolsets
│   └── web-gmsd-repo.instructions.md   # Template für Projekt-Level
│
└── shared/                    # Gemeinsam
    └── gmsd-install.prompt.md      # Installer/Updater
```

## Installation

### Erstmalig

1. Repo klonen:
```powershell
git clone https://github.com/dloewe/gmsd-prompts.git ~/repos/gmsd-prompts
```

2. Bootstrap-Prompt in den User-Ordner kopieren:
```powershell
Copy-Item ~/repos/gmsd-prompts/shared/gmsd-install.prompt.md "$env:APPDATA\Code\User\prompts\"
```

3. In VS Code: `@gmsd-install install all`

### Nur AL (Business Central)
```
@gmsd-install install al
```

### Nur Web (React/Next.js)
```
@gmsd-install install web
```

### Update (nach git pull)
```
@gmsd-install update
```

## Nutzung

### AL / Business Central
```
@gmsd        → Anforderung reinkippen
@gmsd-quick  → build, deploy, translate, new table "X"
@gmsd-debug  → Fehler fixen
@gmsd-review → Code Review
```

### Web
```
@web-gmsd       → Anforderung reinkippen
@web-gmsd-quick → build, deploy, new component "X", docs nextjs
@web-gmsd-debug → Fehler fixen
@web-gmsd-init  → Neues Projekt aufsetzen
```

## Repo-Level Konfiguration (Web)

Für projektspezifische Anpassungen kopiere das Template ins Projekt:
```powershell
Copy-Item ~/repos/gmsd-prompts/web/web-gmsd-repo.instructions.md .github/copilot-instructions.md
```
Dann anpassen: DB, Auth, Design System, Projekt-Konventionen.

## Eigene Stacks hinzufügen

1. Neuen Ordner erstellen (z.B. `python/`, `dotnet/`, `flutter/`)
2. Gleiche Struktur wie `al/` oder `web/`:
   - `[stack]-gmsd.prompt.md` — Haupteingang
   - `[stack]-gmsd-system.instructions.md` — Regeln
   - Workflow-Prompts nach Bedarf
3. `gmsd-install.prompt.md` erweitern

## Philosophie

> **Anforderung rein. Shit gets done.**

- Rückfragen nur wenn nötig
- Proaktiv statt passiv
- "mach einfach" = beste Annahmen treffen und loslegen
- Immer Build + Test + Deploy anbieten
- Context7 für aktuelle Docs (Web)
- AL Build Tools für Kompilierung (BC)
