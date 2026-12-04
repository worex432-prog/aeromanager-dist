# AeroManager distribution

Release channel for the AeroManager Windows build. This repository contains
only compiled artifacts — no source code.

## Install

1. Download `AeroManagerSetup.exe` from the latest release.
2. Run it. The installer downloads the current build from this repository and
   installs it to `%LOCALAPPDATA%\AeroManager`.
3. A desktop shortcut is created automatically.

The installer resumes interrupted downloads and verifies every package with
SHA-256.

For a single executable that runs without the installer, download `AeroManager.exe`
from the latest release. It includes the runtime (85.5 MB) and uses a separate
local account store from the installed version. No accounts are bundled.

## Release layout

| Asset | Purpose |
|---|---|
| `AeroManager.exe` | standalone application with bundled runtime |
| `SHA256SUMS.txt` | SHA-256 checksums for release files |
| `manifest.json` | version, part hashes and sizes |
| `app.7z` | AeroManager executable |
| `runtime.7z` | Python and Qt runtime |
| `webengine.7z` | Chromium login runtime |
| `AeroManagerSetup.exe` | installer / bootstrapper |

Updates download only the parts whose hash changed, so a normal app update is
about 4 MB.

## Requirements

- Windows 10 or newer, 64-bit
- ~300 MB of free disk space
- Internet connection for the first install

## Notes

- Builds are unsigned; Windows SmartScreen may ask for confirmation.
- GitHub Releases is used as the download host. If the project outgrows it,
  the manifest's `baseUrl` can point at any static host.
