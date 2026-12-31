# RetroDrive Quick Start

1. Connect the drive to a 64-bit Windows 10 22H2 or Windows 11 PC.
2. Run `START.exe` from the drive root.
   It refreshes installed Nintendo 3DS `.m3u` shortcuts to the drive's current absolute path before opening RetroDrive.
3. Use the D-pad or arrow keys to choose RetroBat, RetroArch, or **Settings**.
4. Press A or Enter to open the selected application, or open the Settings page.
5. Close the emulator frontend to return to RetroDrive.
6. Close RetroDrive, then use Windows **Safely Remove Hardware** before unplugging the drive.

## Controls

- D-pad / Arrow keys: move focus
- A / Enter: open or activate
- B / Backspace / Escape: exit or go back
- S: open Settings
- Settings keyboard ← / → or gamepad LB / RB: switch between Storage, Updates, and Backup
- Settings Storage R or gamepad A: refresh the read-only drive scan
- In Updates, use the D-pad or left stick to move between **Check for updates** and **Install update** when an update is available. Press A to activate the highlighted button. X installs directly. On a keyboard, use Tab and Enter or press C to check and I to install.
- Settings Backup D-pad or left stick: move focus. A opens a completed snapshot or activates the focused button. B returns from the restore dialog.

## Runtime recovery

`START.exe` checks Windows version, free space, write access, WebView2, Visual C++ runtime files, and legacy DirectX files. Offline installers are stored in `Launcher\runtime`:

- `MicrosoftEdgeWebView2RuntimeInstallerX64.exe`
- `VC_redist.x64.exe`
- `VC_redist.x86.exe`
- `directx_Jun2010_redist.exe`

WebView2 recovery can be started directly by `START.exe`. Run the other installers manually only when the preflight message identifies a missing runtime file.

Installed Azahar games remain under `RetroBat\saves\3ds\azahar`. Keep their portable `.m3u` shortcuts under `RetroBat\roms\3ds`; `START.exe` rebases matching `.app` paths whenever the drive letter changes. The latest rewrite result is recorded in `Launcher\data\start.log`.

## Data locations

- Shared games: `roms`
- RetroBat saves and states: `RetroBat\saves`
- Independent RetroArch saves: `RetroArch\saves`
- Independent RetroArch states: `RetroArch\states`
- Launcher data and logs: `Launcher\data`
- Drive-local Codex skills: `.agents\skills`

## Skills

The launcher automatically installs bundled skills into `.agents\skills` at the drive root on first launch and after Launcher updates. For example, the game-import skill is stored at `.agents\skills\retrodrive-import-game\SKILL.md`. Open the drive root as your Codex working folder to use these project-scoped skills.

The launcher keeps the installation on the portable drive. It preserves modified drive skills and records installation failures in `Launcher\data\launcher.log`. Previous managed versions are backed up under `Launcher\data\skill-backups`.

## Backups

Open **Settings → Backup** and choose **Start backup**. Snapshots are stored at `\\KAELTHAS\personal_folder\Backup\RetroDrive\restic` using Windows SMB access. The NAS share permissions control who can access the backups. Games are excluded while save data, settings, programs, firmware and library artwork are retained.

Each successful backup automatically keeps the latest 5 completed snapshots for that drive and removes older ones. **Cancel operation** is available until cleanup starts.

**Load history** shows retained versions. Open a completed snapshot and confirm **Restore copy** to restore and verify it in a separate folder. **Open restored files** lets you review or copy those files. See [BACKUPS.md](BACKUPS.md) for exact scope and recovery behavior.

## Drive overview

The Settings → Storage page shows free and used space on the current drive and counts games by platform. Choose **Rescan drive** to refresh the read-only scan.

RetroBat and independent RetroArch data are intentionally isolated. Do not merge their save or state directories.

## Verification files

- `Launcher\release\BINARY-HASHES.json`: launcher, skill, manifest, icon, and runtime hashes
- `Launcher\release\LIBRARY.csv`: game-library path, size, and SHA-256 inventory
