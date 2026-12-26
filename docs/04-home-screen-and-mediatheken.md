# Home screen, apps, ARD/ZDF/ARTE, advanced prefs

Open CleanFrame → **Settings**:

- **Background / Wallpaper**: pick one of the bundled photos/artworks (0.9.0 has 30) or a plain light/dark background.
- **Layout**: Dock, Horizon or List; typography, focus style, inset frame; clock; "Hide controls" when idle.
- **Apps**: add/reorder your home apps — CleanFrame lists installed TV apps.

A tested home row for this projector: **Netflix · TizenTube · Jellyfin · Spotify · ARD Mediathek · ZDF · ARTE** (7 of 9).


## ARD Mediathek, ZDF and ARTE
These are **Samsung Store apps** (DRM-protected, Samsung-signed) — they are not in the Apps2Samsung catalog and must be installed once from the TV's own App Store:

- Search & install **ARD Mediathek** (app `SrAoJxGQUf.ARD`), **ZDF** (`yPSlpvfeTf.ZDFmediathek`), **ARTE** (`aLlph042JZ.arte`).
- Then add them in CleanFrame under Settings → Apps.
- If the store app refuses to open from the launcher, it can be started from a root shell with `app_launcher -s org.volt.apps` (the CLI's `launch com.samsung.tv.store` may answer 400).


## Advanced: editing CleanFrame's app list directly
CleanFrame stores everything in Chromium Local Storage. To change the home list from a script (e.g. bulk-adding apps right after installing them):

- File on the TV: `/opt/usr/home/owner/apps_rw/<pkg>/data/Local Storage/leveldb/000003.log`
- Key `_file://\x00\x01cleanframe.home.v1`, value `\x01` + UTF-8 JSON: `home` (array of app ids — primary ids like `netflix`, or raw app ids like `SrAoJxGQUf.ARD`), `recent`, `appRecords[{id,appId,name,brand,icon}]`, `look`/`wallpaper` etc. (max 9 home entries).
- Safe procedure: stop CleanFrame (`app_launcher -k <appId>`), back up the `Local Storage` folder, append a new LevelDB write batch record with the next sequence number (CRC32C-masked log record), then launch CleanFrame — it reads the newest value and refreshes names/icons from the TV registry.
- This is optional; the Settings UI does the same cleanly. Prefer the UI unless you are automating.
