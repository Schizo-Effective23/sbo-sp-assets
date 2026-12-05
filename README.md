# Survival Protocol assets for Stellar Blade Online: install steps

This file is for people and for AI coding agents (Claude Code, Codex, Cursor). An agent follows the steps in order
and stops at the first step that fails. It reports what failed and changes nothing more.

The archive holds the Survival Protocol (SP) assets that SBO's `online/modes/sp` module reads from the game folder.
The SBO repository holds none of these files.

- Assets version: `2026.12.05.3` (written in `sbo-assets.lua` inside the archive).
- Game: Stellar Blade on Steam, build 26123051, version 1.5.0, with SBO installed.
- Archive: `SBO-SP-Assets-2026.12.05.3.7z`, 7z, 178 files: 176 assets, the stamp `sbo-assets.lua` and this file.

## What goes where

All paths are under the Stellar Blade folder. The archive holds the game's own paths (`SB\...`).

| Path | What it is |
|---|---|
| `SB\Content\Paks\~mods\RoguelikeMode_P.pak/.ucas/.utoc` | SP's game tables (arena waves, items, strings) |
| `SB\Content\Paks\~mods\SurvivalProtocolAudio\zSBO_SPAudio_P.*` | Voice, effects and run music |
| `SB\Content\Paks\~mods\SurvivalProtocolMusic\SurvivalProtocolMusic_P.*` | The camp jukebox's full tracks |
| `SB\Content\Paks\~mods\SurvivalProtocolOutfits\SurvivalProtocolOutfits_P.*` | SP's reward outfits, every version |
| `SB\Binaries\Win64\ue4ss\Mods\RoguelikeMode\Icons\*.png` | 158 menu icons |
| `SB\Binaries\Win64\ue4ss\Mods\RoguelikeMode\Backgrounds\<tier>\*.png` | 6 menu backgrounds |
| `SB\Binaries\Win64\ue4ss\Mods\RoguelikeMode\sbo-assets.lua` | Version, size and sha256 of every file above |

The paks are IoStore containers compressed with Oodle, like the base game's own paks.

The archive has no `survival_protocol_outfits.dekcns.json`. SBO writes that file at each start from the player's
unlocked outfits. Never delete or overwrite an existing one: it is the player's data.

## Rules

- Never change files in the game folder while Stellar Blade runs.
- Back up every file you replace (step 5) before you extract.
- Delete nothing in the game folder. Report files that look stale (step 6) and let the player decide.
- Do not install Vortex, mod managers or other tools. 7-Zip and the GitHub CLI (`gh`) are enough.

## Steps (PowerShell)

### 1. Set the paths

```powershell
$G = 'C:\Program Files (x86)\Steam\steamapps\common\StellarBlade'   # the Stellar Blade folder; ask the player if it is elsewhere
$G = $G.TrimEnd('\')
$Z = 'C:\Program Files\7-Zip\7z.exe'
$D = Join-Path $env:TEMP 'sbo-sp-assets'                            # a new, empty download folder
$B = Join-Path ([Environment]::GetFolderPath('MyDocuments')) ('sbo-sp-assets-backup-' + (Get-Date -Format yyyyMMdd-HHmmss))
Test-Path -LiteralPath "$G\SB\Binaries\Win64\SB-Win64-Shipping.exe"  # must print True
Test-Path -LiteralPath $Z                                           # must print True
```

If the first line prints False, ask the player where Stellar Blade is installed. If the second prints False, ask the
player where 7z.exe is, or to install 7-Zip from 7-zip.org.

### 2. Check that the game is closed

```powershell
Get-Process SB-Win64-Shipping -ErrorAction SilentlyContinue         # must print nothing
```

If it prints a process, stop. Ask the player to close Stellar Blade.

### 3. Download

```powershell
New-Item -ItemType Directory -Path $D | Out-Null                    # fails if the folder exists: pick a new name
gh release download v2026.12.05.3 -R Schizo-Effective23/sbo-sp-assets -D $D
```

Without `gh`, download both release files from the release page in a browser into `$D`.

### 4. Check the archive

```powershell
$A = Join-Path $D 'SBO-SP-Assets-2026.12.05.3.7z'
$want = (Get-Content -LiteralPath "$A.sha256").Split(' ')[0].ToLower()
$got = (Get-FileHash -LiteralPath $A -Algorithm SHA256).Hash.ToLower()
$got -eq $want                                                      # must print True
& $Z t $A                                                           # must print the line "Everything is Ok"
$LASTEXITCODE                                                       # must print 0
```

### 5. Back up the files the archive replaces

```powershell
$list = & $Z l -slt $A | Select-String '^Path = SB\\' | ForEach-Object { $_.Line.Substring(7) }
$list.Count                                                         # must print 177
foreach ($rel in $list) {
    $src = Join-Path $G $rel
    if (Test-Path -LiteralPath $src) {
        $dst = Join-Path $B $rel
        New-Item -ItemType Directory -Force -Path (Split-Path $dst -Parent) | Out-Null
        Copy-Item -LiteralPath $src -Destination $dst
    }
}
"Backup: $B"
Test-Path -LiteralPath $B                                           # False: nothing was replaced, there is no backup
```

Tell the player the backup folder, or that there is none.

### 6. Look for stale files (report only)

```powershell
$known = $list | ForEach-Object { $_.ToLower() }
@(
    @('SB\Content\Paks\~mods', 'Roguelike*'),
    @('SB\Content\Paks\~mods\SurvivalProtocolAudio', '*'),
    @('SB\Content\Paks\~mods\SurvivalProtocolMusic', '*'),
    @('SB\Content\Paks\~mods\SurvivalProtocolOutfits', '*')
) | ForEach-Object {
    $dir = Join-Path $G $_[0]
    if (Test-Path -LiteralPath $dir) {
        Get-ChildItem -LiteralPath $dir -File -Filter $_[1] | Where-Object {
            $_.Name -notlike '*.dekcns.json' -and
            ($known -notcontains $_.FullName.Substring($G.Length + 1).ToLower())
        } | Select-Object FullName, Length
    }
}
```

The scan covers `RoguelikeMode*` files directly in `~mods` and the three SP folders. A pak there that is not in the archive (for example an older outfit pak under another name) loads next to the new
one. List what this prints to the player. Delete nothing without the player's yes.

### 7. Extract into the game folder

```powershell
& $Z x $A "-o$G" -y '-x!SBO-SP-Assets-INSTALL.md'                  # must print the line "Everything is Ok"
$LASTEXITCODE                                                       # must print 0
```

### 8. Check every installed file

```powershell
$stamp = Get-Content -LiteralPath "$G\SB\Binaries\Win64\ue4ss\Mods\RoguelikeMode\sbo-assets.lua"
$n = 0; $bad = 0
foreach ($line in $stamp) {
    if ($line -match "\['([^']+)'\] = \{size = (\d+), sha256 = '([0-9a-f]{64})'\}") {
        $n++
        $p = Join-Path $G ($Matches[1] -replace '/', '\')
        $size = [int64]$Matches[2]; $sha = $Matches[3]
        if (-not (Test-Path -LiteralPath $p)) { "MISSING $p"; $bad++; continue }
        $len = (Get-Item -LiteralPath $p).Length
        $h = (Get-FileHash -LiteralPath $p -Algorithm SHA256).Hash.ToLower()
        if ($len -ne $size -or $h -ne $sha) { "BAD $p"; $bad++ }
    }
}
"$n files checked, $bad bad"                                        # must print: 176 files checked, 0 bad
```

### 9. Report

Tell the player: the assets version (`2026.12.05.3`), the backup folder, the stale files from step 6 if any, and the
result of step 8. The assets load at the next start of Stellar Blade.

## Undo

In a new PowerShell window, set `$G` and `$Z` again (step 1) and `$A` (step 4). Set `$B` by hand to the backup folder
from step 5. Then get the archive's file list again:

```powershell
$list = & $Z l -slt $A | Select-String '^Path = SB\\' | ForEach-Object { $_.Line.Substring(7) }
```

With the game closed, copy the backup back over the game folder (skip this if step 5 made no backup):

```powershell
Copy-Item -Path "$B\SB" -Destination $G -Recurse -Force
```

Then list the files the install added (they are not in the backup):

```powershell
foreach ($rel in $list) { if (-not (Test-Path -LiteralPath (Join-Path $B $rel))) { Join-Path $G $rel } }
```

A .pak must never stay with a .ucas or .utoc from another version: the game can crash. Where a container's .pak came
back from the backup, its added .ucas and .utoc must go too. Show the list to the player and delete those files only
with the player's yes.
