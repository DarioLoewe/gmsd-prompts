---
description: "GMSD Install/Update — Prompts aus dem Repo holen und im User-Ordner installieren"
mode: agent
---

# GMSD: Install & Sync

Installiert oder aktualisiert die GMSD-Prompts aus dem Repo in den VS Code User-Prompts-Ordner.

## Wie es funktioniert

Das GMSD Mono-Repo liegt unter: `~/repos/gmsd-prompts/`
```
gmsd-prompts/
  al/     → AL/Business Central Prompts
  web/    → Web (React/Next.js/TypeScript) Prompts
  shared/ → Gemeinsame Dateien (dieser Installer)
```

Die Prompts werden in den VS Code User-Prompts-Ordner kopiert:
`%APPDATA%\Code\User\prompts\`

## Befehle

### `install al` — AL/BC Prompts installieren
```powershell
$src = "$env:USERPROFILE\repos\gmsd-prompts\al"
$dest = "$env:APPDATA\Code\User\prompts"
Copy-Item "$src\*" $dest -Force
```

### `install web` — Web Prompts installieren
```powershell
$src = "$env:USERPROFILE\repos\gmsd-prompts\web"
$dest = "$env:APPDATA\Code\User\prompts"
Copy-Item "$src\*" $dest -Force
```

### `install all` — Alles installieren
Beide Ordner kopieren.

### `update` — Repo pullen und neu installieren
```powershell
cd ~/repos/gmsd-prompts
git pull origin main
# Dann install wie oben
```

### `status` — Was ist installiert?
```powershell
$dest = "$env:APPDATA\Code\User\prompts"
# AL Prompts vorhanden?
Get-ChildItem $dest -Filter "gmsd*.md" | Select Name
# Web Prompts vorhanden?
Get-ChildItem $dest -Filter "web-gmsd*.md" | Select Name
```

### `diff` — Was hat sich geändert?
```powershell
$repo = "$env:USERPROFILE\repos\gmsd-prompts"
$dest = "$env:APPDATA\Code\User\prompts"
# Compare files
```

### `uninstall al` — AL Prompts entfernen
```powershell
$dest = "$env:APPDATA\Code\User\prompts"
Remove-Item "$dest\gmsd*.md" -Force
Remove-Item "$dest\gmsd*.jsonc" -Force
```

### `uninstall web` — Web Prompts entfernen
```powershell
$dest = "$env:APPDATA\Code\User\prompts"
Remove-Item "$dest\web-gmsd*.md" -Force
Remove-Item "$dest\web-gmsd*.jsonc" -Force
```

### `repo init` — Frisches Repo von GitHub klonen
```powershell
git clone https://github.com/dloewe/gmsd-prompts.git ~/repos/gmsd-prompts
```

### `repo setup` — Repo-Level Prompts ins aktuelle Projekt kopieren
Kopiert das Template `web-gmsd-repo.instructions.md` als `.github/copilot-instructions.md` ins aktuelle Workspace-Root.

## Ablauf

1. User sagt was er will ("install al", "update", "install web", etc.)
2. Prüfe ob Repo vorhanden (`~/repos/gmsd-prompts/`)
3. Wenn nicht → frage ob klonen von GitHub oder lokal erstellen
4. Führe die gewünschte Aktion aus
5. Melde Ergebnis: "X Dateien installiert/aktualisiert"

## Automatische Erkennung

Wenn der User nur "install" oder "update" sagt ohne Kontext:
- Prüfe den aktuellen Workspace
- Enthält `app.json` + `.al` Dateien → AL-Kontext → `install al`
- Enthält `package.json` + `.tsx` Dateien → Web-Kontext → `install web`
- Beides unklar → fragen
