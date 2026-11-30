# Vortex Game Tracker - Desktop releases

Windows installers for the Vortex Game Tracker desktop app.

- **Download:** the newest installer is always on the [latest release](https://github.com/jlboggs27/vortex-desktop-releases/releases/latest).
- **Updates:** the desktop app checks this repo's latest release (its `update.json`) and updates itself when
  Settings > App Updates > "Update automatically" is on.

Each release holds two files:
- `Vortex-Game-Tracker-Setup-<version>.exe` - the installer (installs for the current Windows user, no admin prompt)
- `update.json` - version, file name and SHA-512 checksum the app checks before installing
- `Vortex-Game-Tracker-Desktop.zip` - the installer zipped, for the website's Download button
