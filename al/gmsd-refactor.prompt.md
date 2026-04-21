---
description: "GMSD Refactor — Bestehenden Code aufräumen, modernisieren, optimieren"
mode: agent
tools: ['al_build', 'get_errors', 'refreshXlf', 'saveTranslatedTexts', 'getTextsToTranslate']
---

# GMSD: Refactor

Bestehenden AL-Code aufräumen ohne die Funktionalität zu ändern.

## Wann refactoren?

- Code-Review hat Findings ergeben → `gmsd-review.prompt.md` sagt "fix it"
- Performance-Probleme → `gmsd-debug.prompt.md` hat Bottlenecks gefunden
- User sagt "räum das mal auf" / "refactor" / "modernisieren"
- Vor einem größeren Feature um saubere Basis zu haben

## Refactoring-Katalog

### Performance
| Problem | Refactoring |
|---------|-------------|
| Loop statt CalcSums | `CalcSums()` verwenden |
| Count statt IsEmpty | `IsEmpty()` verwenden |
| Fehlende SetLoadFields | `SetLoadFields()` hinzufügen |
| Modify im Loop mit gleicher Variable | Separate Variable verwenden |
| String-Verkettung | `TextBuilder` verwenden |
| Filter in Loop ändern | Vorab filtern oder Temp-Table |

### Architektur
| Problem | Refactoring |
|---------|-------------|
| Logik im Trigger | In Codeunit auslagern |
| Gott-Codeunit (alles drin) | Aufteilen nach Business-Funktion |
| Globale Variablen | Lokale Variablen + Parameter |
| Copy-Paste Code | Gemeinsame Prozedur extrahieren |
| Direkte Table-Aufrufe überall | Fassade-Codeunit erstellen |

### Code-Qualität
| Problem | Refactoring |
|---------|-------------|
| Fehlende Comments/Captions | Comments + deutsche Übersetzung hinzufügen |
| Magic Numbers | Labels/Constants verwenden |
| Tiefe Verschachtelung | Early Exit Pattern |
| Überladene Prozedur | Aufteilen in kleinere Prozeduren |

## Ablauf

1. **Scope festlegen** — Was wird refactored? (Datei, Codeunit, Feature)
2. **Bestandsaufnahme** — Code lesen, Probleme identifizieren
3. **Plan erstellen** — Was wird geändert, in welcher Reihenfolge
4. **User bestätigen lassen** — "Passt das so?"
5. **Refactoring durchführen** — Schritt für Schritt
6. **Build + Test** — `al_build`, `get_errors`
7. **Übersetzung** — wenn Captions/ToolTips geändert
8. **Finaler Build** — sauber?

## Regel: Keine Funktionsänderung!
- Refactoring ändert NICHT was der Code tut
- Refactoring ändert WIE der Code es tut
- Wenn Funktionsänderung nötig → zurück zu `gmsd.prompt.md`
