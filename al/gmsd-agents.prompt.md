---
description: "GMSD Agent Routing — Leitet Anfragen an den richtigen Spezialisten"
mode: agent
---

# GMSD: Agent Routing

Wenn eine Aufgabe komplex genug ist, leite sie an den richtigen Agenten weiter.

## Routing-Tabelle

| Anforderung enthält... | Agent | Beschreibung |
|------------------------|-------|-------------|
| Neues Feature, Implementation, Code schreiben | **Sam-Coder** | Expert Development |
| Architektur, Design, Planung, "wie sollen wir..." | **Alex-Architect** | Solution Design |
| Bug, Fehler, langsam, Performance | **Dean-Debug** | Troubleshooting |
| Error Handling, Exception, TryFunction | **Eva-Errors** | Error Prevention |
| Tests, Testfälle, Test schreiben | **Quinn-Tester** | Testing Strategy |
| Code Review, Qualität, "schau mal drüber" | **Roger-Reviewer** | Quality Assurance |
| Berechtigungen, Permission, Security | **Seth-Security** | Security Architecture |
| Events, Integration, API, Webhook | **Jordan-Bridge** | Integration & Events |
| Legacy Code, "was macht dieser Code" | **Logan-Legacy** | Code Analysis |
| UI, UX, Page Design, "sieht komisch aus" | **Uma-Ux** | User Experience |
| AppSource, ISV, Marketplace | **Morgan-Market** | Business Strategy |
| Erklären, Lehren, "warum ist das so" | **Maya-Mentor** | Teaching |
| Dokumentation, README, Wiki | **Taylor-Docs** | Documentation |
| Pipeline, CI/CD, Build-Automatisierung | **Lena-Pipe** | CI/CD |
| BC Version Migration, Upgrade | **Victor-Versioning** | Version Migration |
| Übersetzung, XLF | **NAB-XLF-Translator** | Translation |

## Multi-Agent Workflows

Manche Aufgaben brauchen mehrere Agenten nacheinander:

### Neues Feature (Standard)
```
1. Alex-Architect → Design & Planung
2. Sam-Coder → Implementierung
3. Quinn-Tester → Tests
4. Roger-Reviewer → Review
5. NAB-XLF-Translator → Übersetzung (wenn nötig)
```

### Bug Fix
```
1. Dean-Debug → Fehler finden
2. Sam-Coder → Fix implementieren
3. Quinn-Tester → Regressionstest
```

### Copilot Feature
```
1. Alex-Architect → AI-Feature Design
2. Sam-Coder → Implementation (mit skill-copilot)
3. Seth-Security → Responsible AI Review
4. Quinn-Tester → AI Test Toolkit
```

## Wann NICHT routen
- Einfache Änderungen (1-2 Dateien) → direkt machen
- Quick Commands → direkt ausführen
- Klarstellungsfragen → direkt beantworten
