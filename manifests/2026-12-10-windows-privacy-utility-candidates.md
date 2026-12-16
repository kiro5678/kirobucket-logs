# Windows privacy and utility candidates — December 10, 2026

## Archive and standalone packages

- `windows-privacy-debloat`, `Sincript`, `Windows-Telemetry-Disabler`, `WindowsTelemetryBlocker`, and `TelemetryGuard` are installed by extracting their pinned source/release ZIPs into Scoop's app directories. The Windows preflight downloaded each pinned package, matched its SHA-256, extracted it, and checked the exact launcher or script paths.
- `FIG-Light` is a standalone Windows EXE. Its release asset and SHA-256 were verified; Authenticode reports `NotSigned`. The wrapper is unofficial and requires the WebView2 Runtime.
- Script launchers are not executed during package validation because they make system-level privacy or telemetry changes. Their extraction, expected files, shortcuts/shims, and Scoop metadata are what the tests verify.

## EmberDeck 0.22.0 — Inno Setup 7 per-user installation

- The official silent release asset is `EmberDeck-Setup-0.22.0-silent.exe` (94,108,536 bytes), with GitHub-published SHA-256 `8504ea6f4f3d956a77bb6b7a6aa0f5818eb362f3a06ffc1189e034dfbcc041c5`.
- The payload identifies itself as Inno Setup 7.1.1. 7-Zip can list its outer container but reports trailing data and exposes only a small bootstrap payload. The repository's pinned Scoop-compatible `innounp 2.71.2` exits with code 2 and reports that the Inno 7.1.1 payload is unsupported. A portable archive extraction was therefore not used.
- Upstream `installer/EmberDeck.iss` explicitly supports `/CURRENTUSER` through `PrivilegesRequiredOverridesAllowed=dialog commandline`. The manifest runs the silent Inno engine in per-user mode and directs application files to Scoop's app directory with `/DIR="$dir"`; it does not install the all-users CPU sensor service.
- Upstream application code recognizes `EmberDeck.portable` and stores application data in a sibling `data` directory when that marker exists. The manifest creates the supported marker after installation and persists `data` across Scoop updates. The Inno install still writes normal per-user installation/uninstall integration, so this manifest remains **Nonportable** even though its application data is Scoop-persisted.
- The app's own updater is disabled by its portable mode; Scoop manages application updates. User data is kept in `persist/data` and is not removed by the Inno uninstaller.
- Evidence: [v0.22.0 release](https://github.com/morty8170/EmberDeck/releases/tag/v0.22.0), [Inno Setup script](https://github.com/morty8170/EmberDeck/blob/main/installer/EmberDeck.iss), [release guide](https://github.com/morty8170/EmberDeck/blob/main/docs/RELEASE.md), and [manifest](https://github.com/kiro5678/kirobucket/blob/master/bucket/EmberDeck.json).
