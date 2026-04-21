---
description: "GMSD Archive — Arbeit dokumentieren, DevOps updaten, PR erstellen"
mode: agent
tools: ['mcp_ado_wit_create_work_item', 'mcp_ado_wit_update_work_item', 'mcp_ado_wit_add_work_item_comment', 'mcp_ado_repo_create_pull_request', 'mcp_ado_repo_list_branches_by_repo', 'get_changed_files']
---

# GMSD: Archive & Document

Arbeit abschließen, dokumentieren, DevOps updaten. Der saubere Abschluss.

## Was archivieren?

### 1. Änderungszusammenfassung erstellen
Automatisch aus dem aktuellen Workspace:
```
→ get_changed_files → Was wurde geändert?
→ Geänderte .al Dateien analysieren
→ Zusammenfassung generieren:

## Änderungen [Datum]

### Neue Objekte
| Typ | ID | Name | Beschreibung |
|-----|-----|------|-------------|

### Geänderte Objekte
| Objekt | Änderung |
|--------|----------|

### Technische Details
- Events: ...
- Permissions: ...
- Übersetzungen: ...
```

### 2. DevOps Work Item
Wenn der User ein Work Item hat:
```
→ mcp_ado_wit_update_work_item
  - State → "Done" oder "Resolved"
  - Add Comment mit Änderungszusammenfassung
  - Add completed tasks
```

Wenn kein Work Item existiert:
```
→ Fragen: "Soll ich ein Work Item erstellen?"
→ mcp_ado_wit_create_work_item
  - Title: Kurze Beschreibung der Änderung
  - Description: Vollständige Zusammenfassung
  - State: Done
```

### 3. Pull Request
Wenn gewünscht:
```
→ mcp_ado_repo_list_branches_by_repo → Aktuelle Branches
→ mcp_ado_repo_create_pull_request
  - Title: Feature/Fix-Beschreibung
  - Description: Änderungszusammenfassung
  - Source: aktueller Branch
  - Target: main/develop
```

### 4. Commit Message generieren
Format:
```
[Typ] Kurzbeschreibung

- Detail 1
- Detail 2

Work Item: #12345
```

Typen:
- `feat:` Neues Feature
- `fix:` Bugfix
- `refactor:` Refactoring
- `perf:` Performance
- `test:` Tests
- `docs:` Dokumentation

## Schnell-Modi

**User sagt "archive"** → Zusammenfassung + DevOps Update fragen
**User sagt "pr"** → Pull Request erstellen
**User sagt "done"** → Alles: Zusammenfassung + DevOps + PR anbieten
**User sagt "commit message"** → Nur Commit Message generieren
