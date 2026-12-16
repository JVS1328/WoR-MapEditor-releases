# WoR Map Editor

A map editor for **War of Rights**: move spawns, capture points and boundaries, set up Skirmish areas and their regiments, sculpt terrain, place objects, then build the map and install it into the game or push it to a server. Made by Red (Discord: jvsr).

## Download

1. Get `WoR-Map-Editor-vX.Y.Z.zip` from the [latest release](../../releases/latest).
2. It holds one file, `WoR Map Editor.exe`. Put it in a folder of its own and run it: your maps (`projects\`) and the editor's cache are kept in that folder. Nothing is installed.
3. The exe isn't code-signed, so the first time Windows may say "Windows protected your PC": click **More info → Run anyway**.
4. The first start of each version takes a few seconds while the exe unpacks the editor to `%LOCALAPPDATA%\WoRMapEditor`.

The editor updates itself: when a new version is out it offers it on start (**Update now**), then you reopen it. Your maps in `projects\` are never touched. Updating from 1.15.1 or older also clears the editor's old files out of its folder, leaving the exe and your maps.

## What's in this repo

| File | What it's for |
|---|---|
| Releases | Each editor version as a zip: what new users download and what the editor's self-update installs. |
| `release.py`, `changelog.txt` | How a new version is published (below). |

## Releasing a new version (Red)

1. In `..\WoR-MapEditor` (the private source): set `VERSION` in `updater.py`, commit. Run `make_app.bat` if the runtime changed (release.py compiles `launcher.cs` into the release's exe itself).
2. Here: write the changes in `changelog.txt`, then

   ```
   python release.py 1.0.8 --dry-run
   python release.py 1.0.8
   ```

   It builds `WoR-Map-Editor-v1.0.8.zip` (just the exe, with the editor inside), commits the changelog, and creates the GitHub release.
