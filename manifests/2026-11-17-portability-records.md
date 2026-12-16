# Portability records — 2026-11-17

## Agenoras and Wireless Battery

- [`agenoras`](https://github.com/kiro5678/kirobucket/blob/master/bucket/agenoras.json) — **Portable (two-stage NSIS payload extraction)**: the official v0.1.9 x64 NSIS setup contains `$PLUGINSDIR\app-64.7z`. Scoop extracts the outer installer with `#/dl.7z`, then the manifest's `pre_install` extracts the inner payload before the shim and shortcut are created. The installer is never executed, so its `mailto` protocol and Registered Applications entries are not written. A Windows Actions smoke test verified the official SHA-256, extracted both layers, and confirmed `Agenoras.exe` remained running for 15 seconds. GUI interaction, account setup, synchronization, updater behavior, and uninstall cleanup were not tested. Electron's default user data remains under `%APPDATA%\Agenoras`; use Scoop to manage application updates.

- [`wireless-battery`](https://github.com/kiro5678/kirobucket/blob/master/bucket/wireless-battery.json) — **Portable (official portable ZIP)**: uses the upstream v1.0.4 `WirelessBattery-1.0.4-portable.zip`, not the separate Inno Setup installer. The archive includes `WirelessBattery.exe` and its helper. The application may create per-user HKCU preferences and an optional Windows startup value when the user enables that feature; the manifest does not run setup or pre-create those settings.
