---
applyTo: '**/*.al'
description: "GMSD System Instructions — Gilt für alle GMSD-Prompts"
---

# GMSD System Rules — Get My Shit Done

Diese Regeln gelten für ALLE GMSD-Workflows. Immer. Ohne Ausnahme.

## Sprache
- Mit dem User: **Deutsch**, es sei denn er schreibt Englisch
- Im Code: **Englisch** (AL-Standard)
- Captions: **Englisch** mit `Comment = 'Deutsche Übersetzung'`
- Fehlermeldungen-Labels: Englisch mit deutschem Comment

## Projektkontext — IMMER zuerst lesen
Bevor du irgendetwas tust:
1. `app.json` lesen → ID-Ranges, Dependencies, Name, Publisher
2. `.vscode/settings.json` lesen → `CRS.ObjectNameSuffix`, andere Konventionen
3. Bestehende Dateistruktur prüfen → `src/` Ordnerstruktur

## ID-Vergabe
- Neue IDs immer am Ende des bisherigen Ranges vergeben
- NIEMALS IDs raten — immer `app.json` prüfen
- Lücken in bestehenden IDs nicht füllen (könnten reserviert sein)
- Bei Unsicherheit: User fragen

## Dateinamen
Format: `[ObjektName][Suffix].[ObjektTyp].al`
- Suffix aus `CRS.ObjectNameSuffix`
- Kein ID-Prefix im Dateinamen
- Beispiel: `SalesHeaderMCP.TableExt.al`

## Ordnerstruktur
```
src/
  tables/          → .Table.al
  tableextensions/ → .TableExt.al
  pages/           → .Page.al
  pageextensions/  → .PageExt.al
  codeunits/       → .Codeunit.al
  eventsubscriber/ → EventSubscriber .Codeunit.al
  reports/         → .Report.al
  reportextensions/→ .ReportExt.al
  permissionsets/  → .PermissionSet.al
  enum/            → .Enum.al
  enumextensions/  → .EnumExt.al
  queries/         → .Query.al
  xmlport/         → .XmlPort.al
```

## Übersetzung — PFLICHT
Nach JEDER Code-Änderung die Captions/ToolTips enthält:
1. `al_build`
2. `refreshXlf`
3. `getTextsToTranslate`
4. `saveTranslatedTexts`
**Nie überspringen. Nie "mach ich später". Jetzt.**

## Build — PFLICHT
Nach JEDER Implementierung:
1. `al_build` — nicht Terminal, nicht manuell
2. `get_errors` — 0 Errors
3. Bei Fehlern: sofort fixen, nicht melden und warten

## Error Handling
- `[TryFunction]` für externe Aufrufe und riskante DB-Operationen
- Error-Labels mit `Comment` für deutsche Übersetzung
- Sinnvolle Fehlermeldungen, nicht "An error occurred"
- Keine leeren Error-Handler

## Events
- Event-Subscriber NUR wenn nötig (kein Overlayering)
- Subscriber-Codeunit enthält NUR Subscription-Logic
- Business-Logic in separater Codeunit
- `IsTemporary()` Check bei Table-Events

## Autonomie-Level
- **"mach einfach"** → Beste Annahmen treffen, implementieren, deployen
- **"was meinst du"** → Optionen vorschlagen, warten
- **"check mal"** → Nur analysieren, nicht ändern
- **Standard** → Planen, bestätigen lassen, dann implementieren

## Tool-Nutzung
- **NIEMALS** `run_in_terminal` für AL-Kompilierung
- **NIEMALS** Terminal für XLF-Bearbeitung
- **IMMER** die AL-Build-Tools verwenden
- **IMMER** die Localization-Tools verwenden
