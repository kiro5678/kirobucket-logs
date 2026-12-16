# Portability records — 2026-11-22

## Termemo 0.3.1 — MSI payload extraction

- [`termemo`](https://github.com/kiro5678/kirobucket/blob/master/bucket/termemo.json) — **Portable (MSI administrative payload extraction)**: the official Windows x64 release publishes `Termemo_0.3.1_x64_en-US.msi` (SHA-256 `80c0e451f561ca4dc755749ce76b7d21648b6700aeee8183ebfb6024a41c8b11`). The package was extracted with `msiexec /a`, matching Scoop's standard MSI archive extraction path. The actual application executable is `PFiles/Termemo/termemo.exe`; the manifest uses `#/dl.msi`, `extract_dir: PFiles/Termemo`, and creates the Start Menu shortcut to the extracted executable. The vendor MSI installation and Windows Installer registration routine are not run.

- Tauri identifier `dev.commandpad.app` resolves the default workspace/application data to `%APPDATA%\\dev.commandpad.app`; the WebView2 profile and webview local storage use `%LOCALAPPDATA%\\dev.commandpad.app`. The manifest creates guarded Junctions for only those two application-specific directories, migrating existing data only when the corresponding persist target is empty. `pre_uninstall` removes only Junctions whose targets still match this manifest's two Scoop persist directories. Explicit workspaces saved by the user at another location remain there.

- The MSI inspection [run 44963006821](https://github.com/kiro5678/kirobucket/actions/runs/44963006821) verified the upstream release SHA-256 and successful administrative extraction on Windows. It found `PFiles/Termemo/termemo.exe`.

- The real-Scoop lifecycle [run 44963006754](https://github.com/kiro5678/kirobucket/actions/runs/44963006754) passed on Windows with PowerShell 7: forced `checkver` and JSONPath autoupdate hash extraction, manifest installation and MSI payload extraction, executable and Start Menu shortcut verification, a 10-second process-start smoke test, creation of the default workspace under persist, both Junction target checks, uninstall cleanup, persisted marker retention, reinstall and reattachment, and a second uninstall with the data retained.

- Scope: this verifies Scoop packaging, extraction, basic launch, shortcut creation, default workspace creation, persistence, and cleanup on a disposable GitHub-hosted Windows runner. It does not constitute interactive UI/functionality testing on the user's PC. No upstream `LICENSE` file or GitHub license declaration was found, so the manifest records `license: Unknown` rather than assuming a license.
