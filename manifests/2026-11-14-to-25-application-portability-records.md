# Official references



- [Scoop App Manifests](https://github.com/ScoopInstaller/Scoop/wiki/App-Manifests) — installer, MSI extraction, Inno Setup, and archive URL-fragment behavior.

- [Scoop README](https://github.com/ScoopInstaller/Scoop) — overview of Scoop's portable-app model and the separate `nonportable` bucket.



## File and media utilities, local transcription and notes (2026-11-14)



- [file-arbor](https://github.com/kiro5678/kirobucket/blob/master/bucket/file-arbor.json), [vidray](https://github.com/kiro5678/kirobucket/blob/master/bucket/vidray.json), [sablate](https://github.com/kiro5678/kirobucket/blob/master/bucket/sablate.json), and [khaoyu-note](https://github.com/kiro5678/kirobucket/blob/master/bucket/khaoyu-note.json) use the official Windows setup assets as 7-Zip-extractable payloads. The Scoop manifests extract the application files without executing the vendor installers. File Arbor, Sablate and TextFold contain a nested `\$PLUGINSDIR\\app-64.7z`; VidRay and Khaoyu Note expose their application executables directly in the outer package.

- [textfold](https://github.com/kiro5678/kirobucket/blob/master/bucket/textfold.json) is **Nonportable** because its packaged app registers the `textfold://` URL protocol under the current user's registry on first launch. Its guarded `pre_uninstall` removes only a registration that still points to the Scoop-managed executable; because the hook also runs during upgrades, launch TextFold again after updating to restore the protocol handler.

- The five setup assets passed published SHA-256 verification and 7-Zip payload extraction on the Windows GitHub Actions runner. These checks did not execute the installers or test application runtime behavior.

## ByteDrop (2026-11-15)



- [bytedrop](https://github.com/kiro5678/kirobucket/blob/master/bucket/bytedrop.json) — **Nonportable (single-file Windows EXE)**: the release ships one `ByteDrop.exe`, and the source explicitly supports PyInstaller one-file resource extraction through `_MEIPASS`, which places bundled runtime files under `%TEMP%`. The manifest sets `BYTEDROP_APPDATA` to `$persist_dir\data`, preserving settings, history, logs, and the downloaded `cloudflared` helper in Scoop's persistent data. Cloud Link downloads the helper on demand and verifies its SHA-256 before execution. File transfers default to `%USERPROFILE%\Downloads\ByteDrop`; the manifest does not run a vendor installer.



## Disk monitoring and forensic parsers (2026-11-16)



- [`diskwatch`](https://github.com/kiro5678/kirobucket/blob/master/bucket/diskwatch.json) — **Portable (TAR.GZ archive)**: already present in the bucket at the current official Windows x64 release; its manifest and SHA-256 were retained without creating a duplicate.

- [`triagesuite`](https://github.com/kiro5678/kirobucket/blob/master/bucket/triagesuite.json) — **Portable (ZIP archive)**: uses the official Windows x64 and ARM64 release ZIPs. The main executable is `TriageSuite.exe`; SHA-256 values come from the GitHub release asset digests.

- [`syscap`](https://github.com/kiro5678/kirobucket/blob/master/bucket/syscap.json) — **Portable (ZIP archive)**: uses the publisher's explicit portable ZIP rather than its Inno Setup installer. The `runtime` folder is persisted; the publisher documents it as the location for settings and scan data.

- [`eric-srumecmd`](https://github.com/kiro5678/kirobucket/blob/master/bucket/eric-srumecmd.json) — **Portable (ZIP archive)**: updates the existing manifest to the official .NET Framework 4.7.2 build. The SHA-256 is listed by WSCC for this exact vendor download URL; the manifest's autoupdate hash mode downloads and calculates the next archive hash.

- [`diskdrift`](https://github.com/kiro5678/kirobucket/blob/master/bucket/diskdrift.json) — **Nonportable (Inno Setup)**: the official setup installs a LocalSystem service, tray startup registration, and binaries in the administrator-protected `%ProgramFiles%\DiskDrift` directory. The manifest runs the vendor installer and uninstaller silently, requires an elevated Scoop session, and preserves `%ProgramData%\DiskDrift` history. Extracting `{app}` alone would omit required service registration; `/DIR=$dir` is intentionally not used because it would put a LocalSystem service executable in a user-writable Scoop directory.

- [`disk-activity-monitor`](https://github.com/kiro5678/kirobucket/blob/master/bucket/disk-activity-monitor.json) — **Nonportable (Inno Setup)**: the official installer registers a LocalSystem Windows service, installs service and tray binaries under `%ProgramFiles%\Disk Activity Monitor`, and stores its database and settings outside Scoop. The manifest uses the vendor uninstaller to stop/remove the service and application files; monitoring data under `%ProgramData%\DiskActivityMonitor` and user settings under `%LocalAppData%\DiskActivityMonitor` are retained. The installer requires elevation.

- [`diskmonitor`](https://github.com/kiro5678/kirobucket/blob/master/bucket/diskmonitor.json) — **Portable (source-built .NET single-file)**: pins upstream commit `70b93aa644d4045395b4e4482ba954009422b482` and builds a self-contained Windows x64 executable inside the Scoop app directory using the `dotnet-sdk` dependency. Native TraceEvent libraries are included in the single-file bundle and extracted at runtime into the app's `bundle` subdirectory via its Scoop launcher, not into `%TEMP%`. Windows Actions verifies the source build, Scoop installation, launch, extraction path, and uninstall. The optional `io_monitor.csv` log is linked into Scoop's `persist` directory and survives updates and uninstallation. No vendor installer or persistent system service is registered. Live ETW attribution requires an elevated terminal.

## Agenoras and Wireless Battery (2026-11-17)



- [`agenoras`](https://github.com/kiro5678/kirobucket/blob/master/bucket/agenoras.json) — **Portable (two-stage NSIS payload extraction)**: the official v0.1.9 x64 NSIS setup contains `$PLUGINSDIR\app-64.7z`. Scoop extracts the outer installer with `#/dl.7z`, then the manifest's `pre_install` extracts the inner payload before the shim and shortcut are created. The installer is never executed, so its `mailto` protocol and Registered Applications entries are not written. A Windows Actions smoke test verified the official SHA-256, extracted both layers, and confirmed `Agenoras.exe` remained running for 15 seconds. GUI interaction, account setup, synchronization, updater behavior, and uninstall cleanup were not tested. Electron's default user data remains under `%APPDATA%\Agenoras`; use Scoop to manage application updates.

- [`wireless-battery`](https://github.com/kiro5678/kirobucket/blob/master/bucket/wireless-battery.json) — **Portable (official portable ZIP)**: uses the upstream v1.0.4 `WirelessBattery-1.0.4-portable.zip`, not the separate Inno Setup installer. The archive includes `WirelessBattery.exe` and its helper. The application may create per-user HKCU preferences and an optional Windows startup value when the user enables that feature; the manifest does not run setup or pre-create those settings.



## Fort Firewall (2026-11-18)



- [`fort-firewall`](https://github.com/kiro5678/kirobucket/blob/master/bucket/fort-firewall.json) — **Portable (Inno Setup payload extraction)**: Scoop extracts the `{app}` payload without running the vendor setup, creates the upstream-required `README.portable` marker, persists `Data`, and adds a shortcut to `FortFirewall.exe`. Fort's portable mode requires Administrator rights when the optional Windows Service is not installed; installing that service also registers the driver. This manifest does not install the service.

- The archive-validation workflow now uses the same `innounp` 2.71.3 package and SHA-256 as Scoop Main. It validates the Inno payload, release checksums, and the declared executable path.



## Universal Android Debloater — legacy and Next Generation (2026-11-19)



- [`uad`](https://github.com/kiro5678/kirobucket/blob/master/bucket/uad.json) — **Portable (standalone Windows EXE)**: downloads the original project's `uad_gui-windows.exe` directly into the Scoop app directory; it does not run a vendor installer. The current upstream release is `0.5.1`, marked as a pre-release and published on 2022-07-03. GitHub does not publish an asset digest for this old release; the manifest SHA-256 is the same value used by the existing ScoopInstaller/Extras manifest.

- [`uad-ng`](https://github.com/kiro5678/kirobucket/blob/master/bucket/uad-ng.json) — **Portable (standalone Windows EXE)**: downloads the Next Generation project's `uad-ng-windows.exe` directly into the Scoop app directory; it does not run a vendor installer. Version `1.3.1` was published on 2026-11-02, and its SHA-256 matches the GitHub release asset digest.

- Both manifests declare `adb` from Scoop Main as a dependency. The applications are separate projects with separate release feeds and executables; the legacy manifest is not an alias for UAD-NG.



## Groundwork Habits 1.7.11 and Snoty 1.0.0 (2026-11-20)



- [`groundwork-habits`](https://github.com/kiro5678/kirobucket/blob/master/bucket/groundwork-habits.json) — **Portable (standalone Windows EXE)**: uses the official `Groundwork-Habits-1.7.11-Windows-portable.exe`, not the separate Setup executable. SHA-256 `46bf922318c00cd42cbae1dfb61dd7b4532d02dc4f88f21d131fc827bb530e24` matches the GitHub release asset digest. The existing manifest's license was corrected to `AGPL-3.0-or-later`. Two default Tauri data locations — `%APPDATA%\Groundwork Habits` and `%LOCALAPPDATA%\com.groundwork.habits` — are linked to separate Scoop `persist` directories with guarded migration and cleanup.

- [`snoty`](https://github.com/kiro5678/kirobucket/blob/master/bucket/snoty.json) — **Portable (official ZIP archive)**: uses `Snoty-v1.0.0-win-x64.zip` (SHA-256 `67575ab6c462ec0cbf24d4aaccbbec5f7cc7e97efdd4931ba24c8fe94fbe76da`), which includes `Snoty.exe` and the `whisper` runtime. The manifest redirects `%APPDATA%\Snoty` to Scoop `persist`; it does not run a vendor installer.

- The candidate package inspection [run 44647861243](https://github.com/kiro5678/kirobucket/actions/runs/44647861243) verified the two configured SHA-256 values and extracted Snoty's ZIP, finding 18 files including `Snoty.exe` and `whisper/whisper-cli.exe`. The Groundwork executable inspection [run 44647903785](https://github.com/kiro5678/kirobucket/actions/runs/44647903785) found no recognized installer-family markers; the executable was not run or unpacked.

- The real-Scoop lifecycle [run 44648047908](https://github.com/kiro5678/kirobucket/actions/runs/44648047908) passed under both Windows PowerShell 5.1 and PowerShell 7. It checked forced `checkver`/autoupdate, installation, shortcuts, existing-data migration, Junction targets, uninstall cleanup, persisted-data retention, and reinstall/re-attachment.

- Scope: these tests ran on disposable GitHub-hosted Windows runners. They did not launch either GUI or test interactive application features. The tests establish Scoop packaging and persistence behavior, not full application functionality.



## StackDock 0.2.0-beta (2026-11-20)



- [`stack-dock`](https://github.com/kiro5678/kirobucket/blob/master/bucket/stack-dock.json) — **Portable (official ZIP archive)**: uses the upstream x64 `StackDock_0.2.0-beta_x64_portable.zip` rather than the Setup EXE or MSI. The published GitHub release asset digest is SHA-256 `802451a6fe035daa9e5d796fdb5bedc382a3bc254969229750b7df23c592490d`. Although upstream documentation names `StackDock.exe`, Windows 7-Zip inspection found the actual layout `StackDock_0.2.0-beta_x64_portable\\StackDock_portable.exe`; the manifest sets the matching `extract_dir` and shortcut. It does not run a vendor installer or create system registrations.

- StackDock requires Microsoft Edge WebView2 Runtime. Its portable build stores the layout in the current Windows user's WebView2 local storage rather than beside the executable, so the manifest deliberately does not declare a Scoop `persist` directory. This is user-profile application data, not a reason to classify the manifest as Nonportable.

- The initial archive-validation run [44650313640](https://github.com/kiro5678/kirobucket/actions/runs/44650313640) verified the asset hash but caught the mismatch between the README's `StackDock.exe` and the archive's actual `StackDock_portable.exe`. After correcting the archive path, the Windows 7-Zip validation [44650950721](https://github.com/kiro5678/kirobucket/actions/runs/44650950721) passed with the expected SHA-256 and shortcut target; **Failures: 0**.

- The first forced autoupdate test [44650734739](https://github.com/kiro5678/kirobucket/actions/runs/44650734739) exposed Scoop's default GitHub tag regex truncating `0.2.0-beta` to `0.2.0-`. The manifest now explicitly matches the complete version suffix using `^v(?<version>[\\d.]+-[\\w.]+)$`. The forced autoupdate test [44651025234](https://github.com/kiro5678/kirobucket/actions/runs/44651025234) then passed: Scoop detected `0.2.0-beta`, exercised one update path, and reported **Failures: 0**.

- Scope: archive structure, published SHA-256, shortcut target, and forced Scoop autoupdate were verified on Windows GitHub Actions. A full `scoop install` / `scoop uninstall` lifecycle and interactive GUI launch were not performed.



## Yoslion Download 1.1.2 — NSIS payload extraction and Native Messaging registration



- The official Windows x64 setup is an Authenticode-signed NSIS executable from Palacios Software Group LLC. The Windows package-inspection workflow reads the selected version, filename, size and SHA-256 from the publisher's download page, then compares the published checksum to the manifest and the downloaded installer.

- 7-Zip lists and extracts the actual `yoslion-download.exe` and `yoslion-native-host.exe` payloads. The extracted main executable is smoke-tested without running the vendor setup. The manifest uses Scoop's `#/dl.7z` extraction and removes the temporary `$PLUGINSDIR` and `uninstall.exe`.

- The vendor's silent NSIS setup (`/S /D=<directory>`) installs the same executables and registers Native Messaging for Chrome, Edge and Firefox under HKCU. It creates Chrome/Edge and Firefox host JSON files and an `app-path` file. The manifest recreates these registrations without running the vendor setup.

- The manifest is classified as **Nonportable** because it registers browser Native Messaging. It redirects `%LOCALAPPDATA%\YoslionDownload` and `%LOCALAPPDATA%\com.yoslion.download` to the app's Scoop `persist` directory. Its uninstall hook removes only registrations and junctions it owns; persisted app data and the WebView2 profile remain.

- The publisher's downloads page is used for `checkver` and for the `autoupdate` SHA-256 regex. Scoop `/verify` passed Lint, Description, License, Hashes, Checkver, Autoupdate and Autoupdate Hash Extraction. The Windows workflow simulates both Scoop hooks and confirms owned browser registrations are removed while persisted data survives.





## Requested applications — 2026-11-20



- [`selfsemester`](https://github.com/kiro5678/kirobucket/blob/master/bucket/selfsemester.json) — **Portable (NSIS payload extraction)**: the official v0.8.0 NSIS setup (`SelfSemester_0.8.0_x64-setup.exe`) was extracted with 7-Zip using Scoop's `#/dl.7z` archive handling. The verified SHA-256 is `0ca3ca9f173717fb3be2a2dc2bb2c1c0656bdc6c1789b612a962e9cefd42fdba`; the extracted `selfsemester.exe` is at the archive root. The manifest creates `SelfSemester.vbs` in `pre_install` (before Scoop creates shortcuts), and that wrapper sets the upstream-supported `SELFSEMESTER_HOME` environment variable to the persisted `data` directory. The real Scoop lifecycle [run 44748818036](https://github.com/kiro5678/kirobucket/actions/runs/44748818036) passed: forced checkver, setup hash verification, NSIS extraction, executable and shortcut existence, creation of a persist marker, uninstall with marker retention, reinstall with the same marker reattached, and final persisted-data check. The GUI was not launched; the test validates Scoop packaging, launcher contents and data persistence, not application runtime functionality.

- [`splash-plus`](https://github.com/kiro5678/kirobucket/blob/master/bucket/splash-plus.json) — **Playnite extension package (download-only)**: the official v2.0 `.pext` package (`SplashPlus_2_0.pext`) was integrity-tested and extracted with 7-Zip. Its SHA-256 is `be1ae157d96f1d499c0cc536942c6ebfe1ecd280ed120b6443141d4433b95da3`; the actual module is `SplashAddonPlus.dll`, alongside `extension.yaml` and `icon.png`. Scoop preserves the original `.pext` package in the app's `current` directory so it can be imported into Playnite Desktop. A Start Menu shortcut is intentionally omitted because this package is an extension, not a standalone executable. The same Windows Scoop lifecycle run verified download hash, package location and successful Scoop uninstall. The extension was not imported into a running Playnite instance.

- [`fluidwin`](https://github.com/kiro5678/kirobucket/blob/master/bucket/fluidwin.json) and [`winisland-rheme18`](https://github.com/kiro5678/kirobucket/blob/master/bucket/winisland-rheme18.json) were already present and matched their current official releases; no duplicate manifests were created.

- **Synergy — not added:** the official Synergy 3.9.1 MSI endpoint returned a small HTML guest-download response rather than an MSI file. No MSI SHA-256, ProductCode or extraction result is claimed. Synergy 3 is expected to require a Nonportable manifest if its official MSI becomes directly downloadable, because its documented Windows installation registers a system daemon/service and firewall rules and requires an elevated installer. Keep it out of the bucket until a real MSI can be downloaded and independently inspected.

- [`1by1-martin-pesch`](https://github.com/kiro5678/kirobucket/blob/master/bucket/1by1-martin-pesch.json) — **Portable (SFX ZIP extraction)**: the verified 2.17 download is served by the Free-Codecs mirror at `https://codecsdownload.com/download_4c6df74c1b633f5f81f55a19e9c26270/1by1_217.exe`; its 363,823-byte payload matches the developer-published SHA-256 `e6b586242513766fc5d55bcc3fc5cdb2fab0952ea40c3cbdeb5f62ea58977d91`. The package was extracted with 7-Zip and contains `1by1.exe` at the archive root. `checkver` reads the official developer page using `Version\\s+(?<version>[\\d.]+)` and Scoop's forced autoupdate successfully resolves `$cleanVersion` to the mirror's filename format (`2.17` → `217`) and recomputes the same SHA-256. The manifest persists `1by1.ini` and passes the Windows Scoop lifecycle [run 44762745303](https://github.com/kiro5678/kirobucket/actions/runs/44762745303), including extraction, shim/shortcut verification, writing through the persistence link, uninstall, and persistence retention. The GUI was not launched.

## Termemo 0.3.1 — MSI payload extraction (2026-11-22)



- [`termemo`](https://github.com/kiro5678/kirobucket/blob/master/bucket/termemo.json) — **Portable (MSI administrative payload extraction)**: the official Windows x64 release publishes `Termemo_0.3.1_x64_en-US.msi` (SHA-256 `80c0e451f561ca4dc755749ce76b7d21648b6700aeee8183ebfb6024a41c8b11`). The package was extracted with `msiexec /a`, matching Scoop's standard MSI archive extraction path. The actual application executable is `PFiles/Termemo/termemo.exe`; the manifest uses `#/dl.msi`, `extract_dir: PFiles/Termemo`, and creates the Start Menu shortcut to the extracted executable. The vendor MSI installation and Windows Installer registration routine are not run.

- Tauri identifier `dev.commandpad.app` resolves the default workspace/application data to `%APPDATA%\\dev.commandpad.app`; the WebView2 profile and webview local storage use `%LOCALAPPDATA%\\dev.commandpad.app`. The manifest creates guarded Junctions for only those two application-specific directories, migrating existing data only when the corresponding persist target is empty. `pre_uninstall` removes only Junctions whose targets still match this manifest's two Scoop persist directories. Explicit workspaces saved by the user at another location remain there.

- The MSI inspection [run 44963006821](https://github.com/kiro5678/kirobucket/actions/runs/44963006821) verified the upstream release SHA-256 and successful administrative extraction on Windows. It found `PFiles/Termemo/termemo.exe`.

- The real-Scoop lifecycle [run 44963006754](https://github.com/kiro5678/kirobucket/actions/runs/44963006754) passed on Windows with PowerShell 7: forced `checkver` and JSONPath autoupdate hash extraction, manifest installation and MSI payload extraction, executable and Start Menu shortcut verification, a 10-second process-start smoke test, creation of the default workspace under persist, both Junction target checks, uninstall cleanup, persisted marker retention, reinstall and reattachment, and a second uninstall with the data retained.

- Scope: this verifies Scoop packaging, extraction, basic launch, shortcut creation, default workspace creation, persistence, and cleanup on a disposable GitHub-hosted Windows runner. It does not constitute interactive UI/functionality testing on the user's PC. No upstream `LICENSE` file or GitHub license declaration was found, so the manifest records `license: Unknown` rather than assuming a license.


## Requested Windows applications — 2026-11-25

- [`winmac-dock`](https://github.com/kiro5678/kirobucket/blob/master/bucket/winmac-dock.json) — **Portable (official ZIP archives)**: updated the existing manifest from 0.9.2 to 1.0.0 using the official x64 and ARM64 ZIP assets. The release digests are SHA-256 `bef8a814861e64b48d8b8440851ed87da9ad41ee4cc6a9b1afa4210971f47695` (x64) and `dda21590bd9bed9f4cb610b895e7dfbb347cd3368bfcb3515bcda1aa32244253` (ARM64). WinMac Dock requires Windows 11 build 22621 or newer. Settings and logs remain in `%LOCALAPPDATA%\\WinMac\\Dock`.
- [`wallpaper-suite`](https://github.com/kiro5678/kirobucket/blob/master/bucket/wallpaper-suite.json) — **Portable (Inno Setup payload extraction)**: uses the official 0.8.0 Inno Setup EXE with Scoop's `innosetup: true`; the vendor setup routine is not run. This deliberately avoids the installer’s post-install daemon launch and optional HKCU Run registration. The manifest creates a shortcut to `walld.exe`; the release payload includes `wallpicker.exe`, `wallpicker.dll`, `wallvideo.exe`, and `wallvideo.dll`. Settings, history, thumbnails and wallpaper data stay under `%APPDATA%\\WallpaperPicker`. During validation the publisher replaced the 0.8.0 installer asset; the manifest SHA-256 was refreshed to the current GitHub release digest `b8123e58fe7bc0101dc03216b545ca4791f8bacdbfc7bb7e1ef7af1f550637d0`.
- [`nordtorrent`](https://github.com/kiro5678/kirobucket/blob/master/bucket/nordtorrent.json) — **Portable (official Windows x64 ZIP)**: uses the upstream `nordtorrent-0.3.0-windows-x64.zip` and its published SHA-256 `d2c108e4523e6135692af612f5083de76a0380f6818f3d205aefa5593539b3e8`. The official `run-nordtorrent.cmd` launcher stores its database/configuration in `data` and files in `downloads`; both directories are Scoop-persisted across updates and uninstall. The server's documented default listen address is `0.0.0.0:8080`; do not expose the web panel directly to the public internet.
- [`stalker-search`](https://github.com/kiro5678/kirobucket/blob/master/bucket/stalker-search.json) — **Portable (standalone Windows x64 EXE)**: uses the official `stalker-search-v1.exe` and its published SHA-256 `dcbd0d146763692e4442451c22aae8584f043d08d17e9c3da7f692430600450d`. The browser companion is a separate release ZIP and is not installed automatically; load it manually in Firefox or a compatible Firefox-based browser. Configuration is stored under `%USERPROFILE%\\.stalker-search`. Scans query public search/data services, so limit use to personal self-audits or other authorized checks.
- The isolated Windows Scoop lifecycle [run 45518537120](https://github.com/kiro5678/kirobucket/actions/runs/45518537120) passed in both Windows PowerShell 5.1 and PowerShell 7. It verified forced `checkver`/autoupdate hash resolution, SHA-256 downloads, installation, executable and shortcut paths, WallpaperSuite's companion binaries, NordTorrent's launcher and persisted data/downloads, uninstall, and preservation of NordTorrent's persisted folders.
- The changed-manifest archive validation [run 45518536984](https://github.com/kiro5678/kirobucket/actions/runs/45518536984), GitHub Actions workflow validation [run 45518537032](https://github.com/kiro5678/kirobucket/actions/runs/45518537032), and PR-title lint [run 45518537040](https://github.com/kiro5678/kirobucket/actions/runs/45518537040) also passed. The separate, older bucket-wide lifecycle job remains blocked by the pre-existing `batteryhub` manifest: its v1.1.0 portable ZIP URL returns HTTP 404. This failure is unrelated to these six manifests.
- Scope: the lifecycle jobs ran on disposable GitHub-hosted Windows runners. They verified package installation/removal and the specified persistence paths but did not launch the GUI/server applications or test interactive features.


## WinMac Menu 1.1.0 — Official Portable ZIP

- The manifest uses the publisher's official x64 and ARM64 Portable ZIP assets, not the separate NSIS Setup EXE or MSIX packages. GitHub's release API publishes SHA-256 digests for both ZIP files; the manifest pins those digests.
- The publisher's installation documentation says to extract the complete ZIP and keep `WinMacMenu.exe`, `config.ini`, and the matching `winui3` helper directory together. The manifest therefore uses direct archive extraction without a guessed `extract_dir`.
- `config.ini` is persisted through Scoop so custom menu configuration survives updates and uninstall. The application can optionally register a current-user Run entry when the user enables Start on login; this is an application setting, not part of Scoop installation.
- The upstream repository does not declare a license in its repository metadata or root contents; the manifest records the license as Unknown rather than inventing an SPDX identifier.
- Evidence: [manifest](https://github.com/kiro5678/kirobucket/blob/master/bucket/winmac-menu.json), [lifecycle workflow](https://github.com/kiro5678/kirobucket/blob/master/.github/workflows/winmac-menu-scoop-test.yml), [upstream releases](https://github.com/Asteski/WinMac-Menu/releases), and [upstream installation guide](https://github.com/Asteski/WinMac-Menu/wiki/Installation).
