# Portability records — 2026-11-20

## NixanDeck 1.0.0-beta.1 — Scoop MSIX payload extraction

- The official Windows 11 x64 ZIP (82,115,714 bytes; SHA-256 `97c275417e4ee3355241ee015a5dde4753358b44f9f4e4b15bf101bb31fe5af8`) wraps `NixanDeck.msix`, `NixanDeck.cer`, and `Install.bat`; the MSIX itself is a ZIP-compatible OPC package.

- The manifest first lets Scoop extract the outer ZIP, then uses Scoop's official `Expand-ZipArchive` in `pre_install` to unpack a temporary `.msix.zip` copy into `$dir\\app`. It validates `AppxManifest.xml`, x64 identity, the main executable, and the Watchdog before removing the MSIX, certificate, and vendor batch file. The Start Menu shortcut points directly to `app\\WinMacShell.exe`.

- NixanDeck runs unpackaged from the Scoop version directory; the manifest does not add a new signing certificate or register a new MSIX package. During migration from the former MSIX manifest, `pre_install` removes only the current user's prior NixanDeck package registration. The old machine TrustedPeople certificate is intentionally left untouched.

- The app's `%APPDATA%\\WinMacShell` settings directory is junctioned to Scoop `persist`, including migration of existing settings when safe. Uninstall removes the owned junction and the app's own HKCU Run value while preserving persisted settings. The app's Watchdog PID file under LocalAppData is cleaned only when it is stale.

- Windows Actions [run 44756459760](https://github.com/kiro5678/kirobucket/actions/runs/44756459760) passed the migration test: it registered the previous MSIX package, ran the manifest's actual extraction and migration hooks, launched `WinMacShell.exe` for 15 seconds without `Add-AppxPackage`, verified the app wrote `config.json` into Scoop persist and registered its unpackaged startup fallback, confirmed Watchdog exit, and verified post-uninstall cleanup while retaining settings.

- This validates package extraction, direct process startup, basic settings persistence, startup fallback, and cleanup on a disposable Windows runner. It does not prove full interactive UI behavior or that Package Identity-dependent features such as StartupTask and UserNotificationListener work unpackaged; the upstream app has a WPN database notification fallback.

## Requested portable candidates

- [`hapwallpaper`](https://github.com/kiro5678/kirobucket/blob/master/bucket/hapwallpaper.json) — **Portable (official ZIP)**: the v1.3.0 Windows x64 ZIP contains `HapWallpaper/HapWallpaper.exe`. The manifest uses the verified SHA-256 `f05f933e3fb939cdb678a5ae8c7c61e474fff2bed7299504cbac72c909b82512`, extracts the actual top-level application directory, and creates a Start Menu shortcut. The app's default `wallpaper.hap` and `wallpaper.mp4` files are persisted across updates.

- [`op-keyboard-spammer`](https://github.com/kiro5678/kirobucket/blob/master/bucket/op-keyboard-spammer.json) — **Portable (official portable ZIP)**: SourceForge lists the portable package and its SHA-256; the corresponding official GitHub release asset has the same digest. The archive contains `OP Keyboard Spammer/OP Keyboard Spammer.exe` and the required bundled Python runtime files. The manifest uses the release API for version detection and digest retrieval because the upstream release tag is a fixed label rather than a semantic version tag.

- [`yogurt`](https://github.com/kiro5678/kirobucket/blob/master/bucket/yogurt.json) — **Portable (two-stage NSIS extraction, v0.3.59)**: the official Windows x64 EXE is an NSIS installer, not an Inno Setup package. 7-Zip extraction exposed the nested `$PLUGINSDIR/app-64.7z`; Scoop expands this payload in `pre_install` before creating the shortcut, then removes the outer installer residue. The actual application executable is `Yogurt.exe`; the other extracted executables are bundled helpers. Meeting data, recordings, settings, and models remain under `%APPDATA%\Yogurt`, outside the Scoop app directory.

- [`updainium`](https://github.com/kiro5678/kirobucket/blob/master/bucket/updainium.json) — **Portable (MSI administrative extraction)**: the official v1.5.0 MSI was extracted using the same `msiexec /a` method used by Scoop's `Expand-MsiArchive`. The package contains `PFiles/Updainium/updaitium.exe`; the manifest's `extract_dir` selects that directory so the actual executable is placed at the Scoop app root. No MSI installation or registration step is run.

- The dedicated [candidate extraction workflow](https://github.com/kiro5678/kirobucket/blob/master/.github/workflows/scoop-candidates-extraction-test.yml), run [44743988037](https://github.com/kiro5678/kirobucket/actions/runs/44743988037), passed on a disposable Windows runner. It verified SHA-256 for all four official assets, extracted the ZIP and both NSIS layers, located each real application executable (not an uninstaller), and completed MSI administrative extraction. It did not execute any downloaded program or test interactive GUI behaviour.

- Maktabati was not added as a Scoop manifest: the supplied project is a browser-based web application with a development/build workflow, not a published Windows desktop application or distributable Windows package.

## Groundwork Habits 1.7.11 and Snoty 1.0.0

- [`groundwork-habits`](https://github.com/kiro5678/kirobucket/blob/master/bucket/groundwork-habits.json) — **Portable (standalone Windows EXE)**: uses the official `Groundwork-Habits-1.7.11-Windows-portable.exe`, not the separate Setup executable. SHA-256 `46bf922318c00cd42cbae1dfb61dd7b4532d02dc4f88f21d131fc827bb530e24` matches the GitHub release asset digest. The existing manifest's license was corrected to `AGPL-3.0-or-later`. Two default Tauri data locations — `%APPDATA%\Groundwork Habits` and `%LOCALAPPDATA%\com.groundwork.habits` — are linked to separate Scoop `persist` directories with guarded migration and cleanup.

- [`snoty`](https://github.com/kiro5678/kirobucket/blob/master/bucket/snoty.json) — **Portable (official ZIP archive)**: uses `Snoty-v1.0.0-win-x64.zip` (SHA-256 `67575ab6c462ec0cbf24d4aaccbbec5f7cc7e97efdd4931ba24c8fe94fbe76da`), which includes `Snoty.exe` and the `whisper` runtime. The manifest redirects `%APPDATA%\Snoty` to Scoop `persist`; it does not run a vendor installer.

- The candidate package inspection [run 44647861243](https://github.com/kiro5678/kirobucket/actions/runs/44647861243) verified the two configured SHA-256 values and extracted Snoty's ZIP, finding 18 files including `Snoty.exe` and `whisper/whisper-cli.exe`. The Groundwork executable inspection [run 44647903785](https://github.com/kiro5678/kirobucket/actions/runs/44647903785) found no recognized installer-family markers; the executable was not run or unpacked.

- The real-Scoop lifecycle [run 44648047908](https://github.com/kiro5678/kirobucket/actions/runs/44648047908) passed under both Windows PowerShell 5.1 and PowerShell 7. It checked forced `checkver`/autoupdate, installation, shortcuts, existing-data migration, Junction targets, uninstall cleanup, persisted-data retention, and reinstall/re-attachment.

- Scope: these tests ran on disposable GitHub-hosted Windows runners. They did not launch either GUI or test interactive application features. The tests establish Scoop packaging and persistence behavior, not full application functionality.

## StackDock 0.2.0-beta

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
