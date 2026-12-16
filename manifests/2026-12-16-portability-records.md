# Portability records — 2026-12-16

## FolderTintCM 0.3.1 — per-user WiX MSI (Nonportable)

- The official Windows release is `FolderTintCM-0.3.1.msi`, published on 2026-10-17. GitHub provides SHA-256 `6ee2246479e2384d647085580fd06676f9a4c08a90b7b398aa374a7089966bb2`.
- Upstream WiX configuration declares `Scope="perUser"`, installs under `%LOCALAPPDATA%\\Programs\\FolderTintCM` by default, and registers the Explorer context menu and application settings in HKCU. Its uninstall custom action runs `foldertintcm.exe --uninstall` to restore folders' original icons and remove the app-created entries. This is not a portable archive: Explorer integration requires the MSI's per-user registry and install actions.
- The Scoop manifest downloads the MSI as `setup.msi_` to prevent Scoop's normal MSI archive handling, then runs `msiexec /i` with `INSTALLFOLDER=$dir`. It keeps the MSI in the version directory and runs `msiexec /x` against that same file during uninstall, preserving the upstream cleanup action.
- The Windows Scoop lifecycle workflow passed on a disposable GitHub Actions runner: forced Checkver/autoupdate and SHA-256 validation, MSI installation into Scoop's version directory, executable and Start Menu shortcut verification, and Explorer context-menu registration. Scoop uninstall completed and verified removal of the application directory and HKCU application settings key.
- Evidence: [manifest](https://github.com/kiro5678/kirobucket/blob/master/bucket/foldertintcm.json), [MSI lifecycle workflow](https://github.com/kiro5678/kirobucket/blob/master/.github/workflows/foldertintcm-msi-scoop-test.yml), [successful test run](https://github.com/kiro5678/kirobucket/actions/runs/49809112642), [upstream v0.3.1 release](https://github.com/foldertintcm/FolderTintCM/releases/tag/v0.3.1), and [WiX MSI definition](https://github.com/foldertintcm/FolderTintCM/blob/main/installer/FolderTintCM.wxs).

## icona 1.3.0 — portable self-contained EXE

- Upstream source explicitly places all app data in `icona-data` beside the executable and states that it writes nothing to AppData or Temp. Its embedded WEBP decoder is extracted to that same data directory on first WEBP use.
- Manifest uses the single `icona.exe` release asset and persists `icona-data`, keeping program files in the Scoop version directory while retaining user data across updates.
- Windows workflow passed SHA-256, Checkver/autoupdate, Scoop install, application and shortcut checks, data persistence-link verification, and uninstall.
- Evidence: [manifest](https://github.com/kiro5678/kirobucket/blob/master/bucket/icona.json), [upstream data-directory implementation](https://github.com/AhmedRoza/icona/blob/main/src/DataDir.cs), [successful Windows test run](https://github.com/kiro5678/kirobucket/actions/runs/49812084938).

## FolderHue 0.3.0 — current-user NSIS (Nonportable)

- Upstream Tauri configuration publishes `FolderHue_0.3.0_x64-setup.exe` and sets NSIS install mode to `currentUser`. Its installer hooks register two Explorer context-menu keys under HKCU and delete those exact keys on uninstall.
- Scoop runs the official NSIS installer silently with `/D=$dir`, so application files and the uninstaller reside in the Scoop version directory. The app's own integration hooks continue to own the Explorer registry entries.
- Windows workflow passed Checkver/autoupdate, SHA-256, installation, executable and Start Menu link checks, verification of both FolderHue context-menu keys, and uninstall with both keys removed.
- Evidence: [manifest](https://github.com/kiro5678/kirobucket/blob/master/bucket/folderhue.json), [upstream NSIS hooks](https://github.com/RAJ-IITROORKEE/FolderHue/blob/main/src-tauri/windows/hooks.nsh), [successful Windows test run](https://github.com/kiro5678/kirobucket/actions/runs/49812084938).

## IconMorph 0.2.1 — current-user NSIS (Nonportable)

- Upstream Tauri configuration declares the product name `IconMorph`, version `0.2.1`, and Windows NSIS install mode `currentUser`. The official x64 setup asset is used; no repackaged or unrelated archive is substituted.
- Scoop directs the silent NSIS installation into its version directory and removes it via the generated uninstaller before Scoop deletes the version directory.
- Windows workflow passed Checkver/autoupdate, SHA-256, installation, shortcut-target, NSIS uninstaller-presence, and Scoop uninstall checks.
- Evidence: [manifest](https://github.com/kiro5678/kirobucket/blob/master/bucket/iconmorph.json), [upstream Tauri configuration](https://github.com/LoganthP/IconMorph/blob/main/src-tauri/tauri.conf.json), [successful Windows test run](https://github.com/kiro5678/kirobucket/actions/runs/49812084938).

## SideWidget 0.4.25 — official full Windows x64 portable ZIP

- The v0.4.25 release was published on 2026-12-14. The full portable archive is 408,228,912 bytes and its GitHub SHA-256 digest is `6f470b7d30ffdbf670df9e001c7fd97ca38881be29eb8b2fb0ed09426e7a31d6`.
- The manifest uses the full portable ZIP rather than the smaller Lite package, which downloads additional runtime dependencies separately. The archive validation and Windows Scoop lifecycle workflow verified the root `SideWidget.exe`, `App\` directory, shortcut target, and clean uninstall. The application itself was not launched during the test.
- The download size is approximately 389.3 MiB. No external installer or Temp-extracting launcher is used.

## Windows Folder Icon Tool 1.0.0 — portable ZIP with per-user Explorer integration

- The official v1.0.0 release ZIP is 28,274 bytes with GitHub SHA-256 `25f663cf0e8568986d41db1852f9076462d1797ee2388de9d18a123f748993d3`. The upstream release build script verifies the required files at the archive root, including `Set-FolderIcon.ps1`, `Install.ps1`, `Uninstall.ps1`, and `assets\icon.ico`.
- Scoop extracts the archive into its managed application directory. Its `post_install` hook runs `Install.ps1 -KeepDeadMachineKeys`, registering only the two per-user Explorer entries under `HKCU\Software\Classes\Directory\shell`. No administrator elevation or external runtime is required.
- The `pre_uninstall` hook runs `Uninstall.ps1 -KeepFiles`, removing those entries before Scoop removes the version directory while preserving icons already applied to user folders.
- The Windows Scoop lifecycle workflow passed Checkver, archive extraction, required-file checks, both registry-entry checks, registered script-path verification, and uninstall cleanup.
