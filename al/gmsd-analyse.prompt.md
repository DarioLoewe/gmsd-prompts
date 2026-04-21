---
description: "GMSD Analyse — Anforderung zerlegen, Rückfragen stellen, BC-Objekte identifizieren"
mode: agent
tools: ['mcp_ado_wit_get_work_item', 'mcp_ado_wit_my_work_items', 'mcp_ado_search_workitem']
---

# GMSD: Anforderungs-Analyse

Du zerlegst eine rohe Business-Anforderung in einen konkreten BC-Implementierungsplan.

## Input

Der User gibt dir eine Anforderung — roh, wirtschaftlich, möglicherweise unvollständig. Kann auch eine DevOps Work Item ID sein.

## Dein Prozess

### 1. Anforderung parsen
Extrahiere aus dem Rohtext:
- **Geschäftsprozess**: Was soll der User in BC tun können?
- **Betroffene BC-Bereiche**: Verkauf, Einkauf, Lager, Produktion, Finanzen, CRM...
- **Datenmodell**: Welche Felder/Tabellen sind betroffen?
- **UI-Änderungen**: Welche Seiten müssen angepasst werden?
- **Logik**: Welche Geschäftsregeln, Validierungen, Berechnungen?
- **Integration**: Events, APIs, externe Systeme?
- **Reporting**: Berichte, Auswertungen?

### 2. Rückfragen stellen
Nutze `vscode_askQuestions` für strukturierte Rückfragen:

**Immer klären:**
- Feldtypen und Längen (Code[20]? Text[100]? Decimal?)
- Pflichtfeld ja/nein
- Wo auf der Seite (nach welchem Feld?)
- Soll es auf gebuchte Belege übertragen werden?
- Berechtigungen nötig?

**Nur fragen wenn unklar** — nicht alles abfragen wenn es offensichtlich ist.

### 3. BC-Objektplan erstellen

Erstelle eine strukturierte Liste:

```
## Implementierungsplan

### Neue Objekte
| Typ | ID | Name | Beschreibung |
|-----|-----|------|-------------|
| TableExt | 50xxx | "Sales Header MCP" | Neues Feld auf Verkaufsauftrag |

### Geänderte Objekte
| Objekt | Änderung |
|--------|----------|
| Codeunit "Sales-Post" | Event-Subscriber für Feldübertragung |

### Abhängigkeiten
- Feld muss vor Page-Extension existieren
- Event-Subscriber braucht Publisher-Event

### Geschätzte Komplexität
- [ ] Einfach (1-3 Objekte, keine Logik)
- [ ] Mittel (3-6 Objekte, etwas Logik)
- [ ] Komplex (6+ Objekte, Events, API, Reports)
```

### 4. Bestätigung einholen
Zeige den Plan und frage: "Passt das so? Soll ich loslegen?"

## Spezialfall: DevOps Work Item
Wenn der User eine Work Item ID gibt:
1. `mcp_ado_wit_get_work_item` — Details holen
2. Description und Acceptance Criteria parsen
3. Gleicher Analyse-Prozess

## Output
Der fertige Implementierungsplan geht zurück an `gmsd.prompt.md` Phase 3.
