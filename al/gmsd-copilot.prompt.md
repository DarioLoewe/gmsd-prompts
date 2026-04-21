---
description: "GMSD Copilot — AI/Copilot Features für BC implementieren"
mode: agent
tools: ['al_build', 'al_publish', 'refreshXlf', 'saveTranslatedTexts', 'getTextsToTranslate', 'get_errors']
---

# GMSD: Copilot Feature Implementation

Du implementierst ein Copilot/AI-Feature in Business Central. Vollständig, von der Capability-Registration bis zum Test.

## Voraussetzungen prüfen

1. Lies `app.json` — prüfe ob `System.AI` Dependency vorhanden ist
2. Prüfe ID-Ranges für neue Objekte
3. Lies `.vscode/settings.json` für Suffix-Konvention

## Checkliste — Copilot Feature

### 1. Capability registrieren
- [ ] EnumExtension auf `"Copilot Capability"` erstellen
- [ ] Install-Codeunit mit `RegisterCapability()` erstellen
- [ ] Availability festlegen: `Preview` oder `GA`

### 2. Secrets Management (nur Development)
- [ ] IsolatedStorage-Wrapper Codeunit erstellen
- [ ] Endpoint, Deployment, API-Key Handling
- [ ] Setup-Page für Entwickler (optional)

### 3. PromptDialog Page
- [ ] `PageType = PromptDialog` erstellen
- [ ] `PromptMode` festlegen (Prompt/Generate/Content)
- [ ] Areas definieren: PromptOptions, Prompt, Content
- [ ] PromptGuide-Actions mit Beispiel-Prompts
- [ ] SystemActions: Generate, Regenerate, OK, Cancel
- [ ] OnQueryClosePage für Übernahme der Ergebnisse

**Rückfrage an User:**
- Soll der User Text eingeben (Prompt-Mode) oder wird automatisch generiert (Generate-Mode)?
- Einfache Text-Antwort oder strukturierte Ergebnisliste (Temp-Table + SubPage)?
- Welche Filter/Optionen soll der User einstellen können?

### 4. Generation Codeunit
- [ ] Azure OpenAI Chat Completion implementieren
- [ ] System-Prompt mit Role/Task/Rules/OutputFormat
- [ ] User-Prompt mit Context-Daten aus BC
- [ ] JSON-Mode aktivieren für strukturierte Antworten
- [ ] Response parsen und in Temp-Table schreiben
- [ ] Error-Handling: 402, 429, 503 + generische Fehler

**Prompt-Engineering Regeln:**
- System-Prompt: Role → Task → Rules → Output Format (JSON Schema)
- User-Prompt: Context Data → Parameters → User Request
- Temperature = 0 für deterministische Ergebnisse
- Immer `SetJsonMode(true)` wenn strukturierte Daten erwartet

### 5. Temp-Table für Ergebnisse (wenn strukturiert)
- [ ] `TableType = Temporary` mit AutoIncrement
- [ ] Felder für AI-Output + Confidence Score
- [ ] ListPart-Page für Anzeige im Content-Area

### 6. Authorization
```
// DEVELOPMENT (eigener Azure-Subscription):
AzureOpenAI.SetAuthorization(
    Enum::"AOAI Model Type"::"Chat Completions",
    Storage.GetEndpoint(), Storage.GetDeployment(), Storage.GetSecretKey());

// PRODUCTION (Microsoft-managed):
AzureOpenAI.SetManagedResourceAuthorization(
    Enum::"AOAI Model Type"::"Chat Completions",
    AOAIDeployments.GetGPT4oLatest());
```

### 7. Tests
- [ ] Happy Path: Valider Input → strukturiertes Ergebnis
- [ ] Edge Cases: Leerer Input, Langer Input, Keine Daten
- [ ] Konsistenz: Gleicher Input → gleiche Struktur (Temperature=0)
- [ ] Performance: < 10 Sekunden Response
- [ ] JSON-Schema-Validierung

### 8. Responsible AI
- [ ] User weiß, dass er mit AI interagiert (Caption/IsPreview)
- [ ] Keine Raw-AI-Responses ohne Validierung
- [ ] Keine sensiblen Daten in Prompts ohne Sanitizing
- [ ] User kann ablehnen (Cancel-Action)

## Reihenfolge der Implementierung

1. EnumExtension + Install-Codeunit
2. IsolatedStorage-Wrapper (Dev)
3. Temp-Table (wenn strukturiert)
4. Generation-Codeunit
5. PromptDialog-Page
6. ListPart-SubPage (wenn strukturiert)
7. Permission Set
8. Übersetzen (Phase 4 aus gmsd.prompt.md)
9. Build + Test
10. Deploy

## Wenn du fertig bist
Gib eine Zusammenfassung mit:
- Alle erstellten Objekte mit IDs
- System-Prompt der verwendet wird
- Hinweise für Testing/Deployment
- Nächste Schritte (AI Test Suite einrichten, Responsible AI Review)
