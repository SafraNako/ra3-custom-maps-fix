# Command & Conquer: Red Alert 3 — Custom Maps Not Showing Up / Skirmish Crash (Fix)

If you're running a **cracked, repacked, or portable copy** of Red Alert 3 (no EA/Origin installer ever ran) and:

1. Custom maps you place in the `Maps` folder **never appear** in the Skirmish/Multiplayer map list, or
2. The map list works, but the **game closes itself a few seconds after you open the Skirmish screen**,

...you're hitting two separate, well-documented SAGE-engine issues. Both are fixable in a few minutes.

## Issue 1 — Custom maps never show up at all

### Cause
RA3 checks a Windows Registry value before it will even scan your local maps folder. A real EA installer writes this key automatically during setup. Cracked/portable copies (and some Steam/Origin installs where the registry got wiped) never get it — so the game silently ignores the entire user-maps folder. No error, it just isn't scanned.

### Fix — add the missing registry key

Requires an elevated (Administrator) Command Prompt or `regedit`.

**Command line:**
```cmd
reg add "HKLM\SOFTWARE\WOW6432Node\Electronic Arts\Electronic Arts\Red Alert 3" /v installpath /t REG_SZ /d "C:\Path\To\Your\RA3\" /f
reg add "HKLM\SOFTWARE\WOW6432Node\Electronic Arts\Electronic Arts\Red Alert 3" /v UseLocalUserMaps /t REG_DWORD /d 0 /f
```
Replace `C:\Path\To\Your\RA3\` with your actual install folder (the one containing `RA3.exe`), trailing backslash included.

**Or manually via `regedit` (Run as Administrator):**
1. Navigate to `HKEY_LOCAL_MACHINE\SOFTWARE\WOW6432Node\Electronic Arts\Electronic Arts`
2. Right-click → **New → Key**, name it `Red Alert 3`
3. Inside it, add:
   - **String Value** `installpath` = your RA3 install folder path
   - **DWORD (32-bit) Value** `UseLocalUserMaps` = `0` (default is fine)

### Where maps actually need to go

A lot of old guides say "My Documents\Red Alert 3\Maps". On many real-world installs the folder the game actually reads is instead:

```
%APPDATA%\Red Alert 3\Maps\<MapFolderName>\<MapFolderName>.map
```
i.e. `C:\Users\<you>\AppData\Roaming\Red Alert 3\Maps\`

**How to confirm which one is live:** check `%APPDATA%\Red Alert 3\Profiles\<yourprofile>\Options.ini`. If that file's timestamp updates every time you launch/play the game, that `Red Alert 3` folder is the real one, and `Maps` needs to sit right next to the `Profiles` folder inside it.

Each map must be **exactly one folder deep**:
```
Maps\
  some_map_name\
    some_map_name.map
    some_map_name_art.tga
    ... (other files that came with the map)
```
Don't dump a whole map pack loose into `Maps\`, and don't nest maps two folders deep (e.g. `Maps\MapPackName\some_map_name\...` — the game won't find them). If you extract a pack with an unzip tool that keeps the top-level pack folder, move the individual map folders up one level.

## Issue 2 — Skirmish screen opens, then the game closes after a few seconds

### Cause
The SAGE engine's skirmish map list has a hard practical ceiling — somewhere around **300–320 total maps**. If you install a big community map pack (e.g. the well-known "352 maps" pack) all at once, the game builds the map list and then crashes shortly after you open Skirmish. This happens purely from the *total count*, independent of any single map being broken.

### Fix
Keep your active map count comfortably under the limit — **250 was stable** in testing. Move the rest to a sibling folder *outside* `Maps\` (e.g. `Maps_Reserve\`) so nothing is lost, and swap batches in/out later if you want more variety.

```
Red Alert 3\
  Maps\          <- game scans this one (keep ~250 or fewer)
  Maps_Reserve\  <- everything else, parked here, not scanned
```

## Quick checklist
- [ ] Maps are exactly one folder deep in `%APPDATA%\Red Alert 3\Maps\<name>\<name>.map`
- [ ] Registry key `UseLocalUserMaps` (DWORD, `0`) exists under `HKLM\SOFTWARE\WOW6432Node\Electronic Arts\Electronic Arts\Red Alert 3`
- [ ] `installpath` string value points at your actual install folder
- [ ] Total map folder count stays under ~300 (250 recommended)
- [ ] Fully restart the game after each change before testing

## Sources / further reading
- [Custom maps not showing in RA3 Uprising — Steam Community](https://steamcommunity.com/app/24800/discussions/0/4362373914162303893/)
- [Command & Conquer Red Alert 3 registry — RegFiles.net](https://www.regfiles.net/registry/command-conquer-red-alert-3-registry)
- [Red Alert 3 — 352 Skirmish Map Pack Problem — CNCNZ.com Forums](https://forums.cncnz.com/topic/12415-red-alert-3-352-skirmish-map-pack-problem/)

---

*This guide only documents configuration steps (a registry key and a folder layout). It does not include, link to, or endorse any copyrighted game files, cracks, or map packs — source your own copy of the game and any maps separately.*
