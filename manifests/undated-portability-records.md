# Undated portability records

## Anker Launcher 0.1.39 — Velopack Setup payload extraction

- The official Windows x64 Setup is `AnkerLauncher-win-Setup.exe`. The download measured 39,655,545 bytes and matched the publisher's SHA-256 `7f374db141499ad8f1afb395e78eb45e6557cf7618bf4e5ce25a914444f10c8d`. Its PE metadata reports product/version `Anker Launcher 0.1.39`; Authenticode status is `NotSigned`.
- 7-Zip identifies the embedded container as ZIP. Integrity testing and extraction succeeded. The package contains `AnkerLauncher.nuspec` (ID `AnkerLauncher`, version `0.1.39`, main executable `anker-launcher.exe`, channel `win`) and the full application payload under `lib/app`, including `anker-launcher.exe`, `aria2c.exe`, `ludusavi.exe`, `Squirrel.exe`, and bundled Visual C++ runtime files.
- The manifest uses Scoop's 7-Zip extraction marker and `extract_dir: lib\\app`; the manifest's executable and shortcut target are taken from the NuSpec `mainExe` value. The vendor Setup is not executed. Scoop `checkver` reads the official Windows update API (`platform=windows`, `arch=x86_64`, `channel=stable`) at `/api/v1/client/update` and extracts `$.version`; `autoupdate` follows the same API's versioned Windows Setup URL. Scoop computes the SHA-256 from the new Setup download because the API's `package_sha256` is for the Velopack feed package, not the outer Setup EXE.
- No `.portable` or `portable.dat` marker was present. The Scoop classification describes extraction-only installation into Scoop's managed directory; it does not assert that the upstream Setup is a portable release.
- The publisher documents account/settings data under `%AppData%\\net.ankergames.launcher` and lets users choose a separate games folder. The application was not launched, so GUI behavior, first-run setup, and the in-app updater were not tested. Use `scoop update anker-launcher` to update this extraction-only installation.
- Scope: the workflow downloads the exact official Windows file, verifies the publisher hash, checks the archive, extracts the package, inspects the NuSpec and executable metadata, and reproduces Scoop's filtered `lib/app` extraction. It does not claim runtime feature verification.
- Evidence: [manifest](https://github.com/kiro5678/kirobucket/blob/master/bucket/anker-launcher.json), [installer inspection workflow](https://github.com/kiro5678/kirobucket/blob/master/.github/workflows/anker-launcher-installer-inspection.yml), [inspection run](https://github.com/kiro5678/kirobucket/actions/runs/48469304330), and [official download page](https://ankergames.net/launcher).

## Lightspark 0.10.0 — CPack NSIS installer

- The latest stable upstream release inspected is 0.10.0, published on 2026-10-18. The newer `latest` release is marked prerelease and is not selected. The official Windows x64 asset is `Lightspark-v0.10.0-Installer-win64.exe` (46,985,550 bytes); GitHub publishes SHA-256 `2190a191a81e4e1f131a461db6e7825ed4662c0fa54bc0c14600943152d87077`.
- The upstream release workflow builds the Windows package with CMake/CPack and NSIS. On Windows, CMake installs `lightspark.exe`, the NPAPI plugin `nplightsparkplugin.dll` and runtime dependencies at the installer root; the PPAPI plugin `pepflashplayer.dll` is installed under `PepperFlash\\`. `CPACK_PACKAGE_EXECUTABLES` declares the Lightspark Start Menu application.
- The NSIS setup writes the NPAPI registration to `HKCU\Software\MozillaPlugins\@lightspark.github.com/Lightspark;version=1`. Its CPack uninstall command attempts to delete the corresponding key under HKLM instead. The Scoop uninstaller runs the official NSIS uninstaller, then removes the HKCU key only if its `Path` value still points to this Scoop version.
- The manifest directs the NSIS setup to `$dir`, exposes `lightspark.exe` as a Scoop command, and creates a Scoop Start Menu shortcut. This remains Nonportable because it runs vendor setup and changes browser-plugin registration; placing the files in the Scoop directory does not make it an archive extraction.
- The upstream README states that current Firefox and Chromium versions no longer support Flash plugins. The standalone SWF player remains the primary Windows use case; legacy plugin support requires a compatible browser.
- Scope: release metadata, Windows release workflow, CMake install targets, CPack NSIS registration/uninstall commands, plugin names, and LGPL-3.0-or-later license were inspected; the published SHA-256 is used. Scoop Checkver passed in [run 47618289927](https://github.com/kiro5678/kirobucket/actions/runs/47618289927), autoupdate validation passed in [run 47618381112](https://github.com/kiro5678/kirobucket/actions/runs/47618381112), and NSIS identification passed in [run 47618215114](https://github.com/kiro5678/kirobucket/actions/runs/47618215114). A Windows lifecycle run downloaded and hash-validated the installer and installed the app, but the first verification stopped at an incorrectly assumed PPAPI path; source inspection then confirmed that `pepflashplayer.dll` belongs under `PepperFlash\\`. Subsequent retests were blocked by HTTP 403 responses from the runner's direct GitHub download path and GitHub Actions installation-token API rate limits. The HKCU plugin registration and full uninstall cleanup therefore remain unverified in a successful lifecycle run.
- Evidence: [manifest](https://github.com/kiro5678/kirobucket/blob/master/bucket/lightspark.json), [0.10.0 release](https://github.com/lightspark/lightspark/releases/tag/0.10.0), [Windows release workflow](https://github.com/lightspark/lightspark/blob/master/.github/workflows/release.yaml), [CPack and NSIS configuration](https://github.com/lightspark/lightspark/blob/master/CMakeLists.txt), [Windows plugin install targets](https://github.com/lightspark/lightspark/blob/master/src/CMakeLists.txt), and [upstream README](https://github.com/lightspark/lightspark/blob/master/README.md).

## OpenActi 1.0.0 — NSIS payload extraction and Scoop lifecycle

- The official Windows stable update API reports version 1.0.0, build 1.0.0.14, x86_64, minimum Windows build 17763, package size 125,230,080 bytes, and SHA-256 `2285a9c7864fbcdbaf36cb3045f158ac585d0cee1965cf4e4ec1b6bb730dc1d7`. The API's `redirect=false` response provides the version and digest; `redirect=true` redirects to the official Windows package.
- The downloaded `Setup.exe` is an unsigned NSIS bootstrapper, not a normal 7-Zip archive. Scoop's default PE extraction does not expose its app payload, so the manifest retains the executable as `dl.exe` and explicitly calls `Expand-7zipArchive -Switches '-tNSIS'`. It then extracts the nested `$PLUGINSDIR/app-64.7z` payload into the Scoop version directory without running the vendor setup program.
- The extracted app contains `Acti.exe`, `resources/acti-service.exe`, `resources/acti-ocr.exe`, and `resources/app.asar`. The packaged Electron environment declares the production data directory as `Acti/online` under `%LOCALAPPDATA%`; its `userData` and logs are beneath that root. The manifest creates a guarded Junction only for `%LOCALAPPDATA%\\Acti\\online`, targeting Scoop's `persist/openacti/data`. Existing data is moved only if the persistent target is empty; unexpected existing junctions or conflicting data cause a safe failure.
- The included `acti-service.exe` is spawned and supervised as a child process by the desktop application; inspection found no Windows-service registration in the package. The manifest does not register a system service.
- The real Scoop lifecycle workflow passed on a disposable Windows runner: download and SHA-256 validation, explicit NSIS extraction, required application files, Start Menu shortcut, LocalAppData Junction target, Checkver plus JSON-provided update hash, uninstall with persisted marker retained, and reinstall with the marker reattached through the Junction.
- The package is not Authenticode-signed. The publisher's API-provided SHA-256 is used as the integrity check. The publisher's manifest metadata did not provide a verifiable license declaration, so the Scoop manifest records `Unknown`.
- Scope: the workflow verifies Scoop install, extraction, shortcut, Checkver, uninstall, persistence, and reinstall. It does not claim interactive verification of microphone, dictation, sign-in, AI, or cross-device features.
- Evidence: [OpenActi manifest](https://github.com/kiro5678/kirobucket/blob/master/bucket/openacti.json), [Windows Scoop lifecycle workflow](https://github.com/kiro5678/kirobucket/blob/master/.github/workflows/test-openacti-scoop-install.yml), [successful lifecycle run](https://github.com/kiro5678/kirobucket/actions/runs/47381795460), [official desktop page](https://openacti.com/desktop/), and [official Windows stable update metadata](https://api.openacti.com/api/v5/desktop/updates/download?platform=WINDOWS&arch=x86_64&channel=stable&redirect=false).

## Clickity 1.0.5 — Inno Setup payload extraction

- The latest stable upstream release inspected is v1.0.5, published on 2026-12-03. Its Windows x64 asset, `Clickity-windows-x64.exe`, is 3,159,197 bytes; GitHub publishes SHA-256 `0d3d82c58bb2390ceb36c57cd0e815bffb5a392404e9f2aef1e4865045f2ccde`.
- The upstream `installer/windows/clickity.iss` identifies Inno Setup and declares a single application payload, `clickity.exe`, under `{app}`. The installer-created Start Menu/optional desktop shortcuts and post-install launch action are not required to extract or run the application.
- The manifest uses Scoop's `innosetup: true` payload extraction and creates its own Start Menu shortcut. It does not execute the vendor installer.
- The application stores settings in `%APPDATA%\\keythock\\settings.txt`; sound-pack ZIP files remain at the location selected by the user. Neither location is inside the extracted application directory.
- No upstream license file or license declaration was found; the manifest records `Unknown`.
- Scope: the release metadata, README, and Inno Setup script were inspected. The SHA-256 is taken from GitHub release metadata. A real Scoop install/launch/uninstall lifecycle has not yet been independently verified.
- Evidence: [manifest](https://github.com/kiro5678/kirobucket/blob/master/bucket/clickity.json), [upstream README](https://github.com/frypan05/clickity/blob/main/README.md), [Inno Setup script](https://github.com/frypan05/clickity/blob/main/installer/windows/clickity.iss), and [v1.0.5 release](https://github.com/frypan05/clickity/releases/tag/v1.0.5).

## Dainvo PDF 0.2.3 — Official Windows x64 MSI

- The official stable feed at [download.dainvo.com/pdf/manifest.json](https://download.dainvo.com/pdf/manifest.json) reports version 0.2.3, build 2003, and publishes the Windows x64 MSI with SHA-256 `8845a40efea32e2214afb961a2f848b7dc9e565f430d5388e4d3a164f963ca4b`.
- The supplied Windows EXE is an Authenticode-valid NSIS wrapper. Its embedded MSI matches the direct MSI asset's published SHA-256 and size, so the Scoop manifest uses the direct MSI rather than the additional NSIS wrapper.
- MSI administrative extraction confirms the application under `PFiles64/Dainvo/Dainvo PDF`, including `dainvo-pdf.exe` and `dainvo-pdf-cli.exe`, both reporting version 0.2.3. The package also contains the PDFium XFA helper and offline OCR resources.
- The manifest uses Scoop's MSI archive extraction (`#/dl.msi`) and does not run the vendor installer or Windows Installer registration routine. A dedicated Windows workflow verifies the feed, embedded MSI, direct MSI digest, extraction directory, executable versions, and declared bin/shortcut targets.
- The package inspection did not execute the application or verify interactive GUI functionality or runtime data locations.
- Evidence: [manifest](https://github.com/kiro5678/kirobucket/blob/master/bucket/dainvo-pdf.json), [Windows MSI extraction workflow](https://github.com/kiro5678/kirobucket/blob/master/.github/workflows/dainvo-pdf-installer-inspection.yml), and the official [release feed](https://download.dainvo.com/pdf/manifest.json).

## Orfeo 1.7.3 — Scoop-managed Setup payload extraction

- The official Windows Portable asset (`Orfeo-1.7.3-portable.exe`) is an NSIS self-extracting launcher, not a complete app archive. 7-Zip can extract its outer container, but it exposes only four bootstrap files and does not produce the required `Orfeo.exe` plus `resources/app.asar` application tree. When launched normally, it extracts and runs the application from `%TEMP%`.

- The official Setup asset (`Orfeo-Setup-1.7.3.exe`) contains the complete application in `$PLUGINSDIR/app-64.7z`. The manifest now downloads this Setup container as `#/dl.7z`; Scoop extracts the outer NSIS layer into its version directory, then `pre_install` expands the nested 7z payload into the same directory before Scoop creates shims and shortcuts.

- The manifest verifies `Orfeo.exe`, `resources/app.asar`, `resources/native/orfeo_audio.node`, and `resources/native/orfeo-review.exe`. It creates `Orfeo.cmd`, which sets `PORTABLE_EXECUTABLE_DIR` to the app directory so Orfeo stores `Orfeo-Data` in Scoop's persisted data location. The transient `$PLUGINSDIR` and uninstaller files are removed after extraction.

- Windows GitHub Actions run [44442604728](https://github.com/kiro5678/kirobucket/actions/runs/44442604728) passed the manifest's actual `pre_install` script after reproducing Scoop's outer extraction order. It verified the Setup SHA-256 (`4219b3e689ac5bb29949c1f378f665082f7379ab0ebe56a24bed94c506848728`), all required app files, and direct execution of four `Orfeo.exe` processes from the Scoop version directory rather than TEMP. The test observed 56 files in the persisted `Orfeo-Data` directory after launch.

- The separate Portable diagnostic [run 44318206990](https://github.com/kiro5678/kirobucket/actions/runs/44318206990) confirmed runtime extraction under TEMP. The diagnostic workflow was later decoupled from the Scoop manifest and its current upstream-asset check passed in [run 44443082506](https://github.com/kiro5678/kirobucket/actions/runs/44443082506).

- A full real-Scoop lifecycle test [run 44448560834](https://github.com/kiro5678/kirobucket/actions/runs/44448560834) passed on Windows with PowerShell 7. It ran `scoop install orfeo`, launched through Scoop's generated `orfeo.cmd` shim, verified the Start Menu shortcut and the actual `Orfeo-Data` Junction into `persist`, then ran `scoop uninstall orfeo`. The app folder, shim, and shortcut were removed while a marker file in `Orfeo-Data` survived. The workflow reinstalled Orfeo, verified the same marker through the new Junction, launched again, and completed a second uninstall while retaining the marker.

- During both launches, four `Orfeo.exe` processes were observed executing from `apps\\orfeo\\current`, not the isolated TEMP directory. Orfeo created 56 persisted files after the first launch and 58 after the second.

- Scope: this was a real Scoop CLI lifecycle on a disposable Windows GitHub Actions runner using PowerShell 7, not on the user's physical machine. It verifies install, shim/shortcut creation, launch path, uninstall, reinstallation, and persisted-data retention. It does not exhaustively test interactive GUI features or every application function.

- Evidence: [manifest](https://github.com/kiro5678/kirobucket/blob/master/bucket/orfeo.json), [Scoop extraction workflow](https://github.com/kiro5678/kirobucket/blob/master/.github/workflows/orfeo-scoop-extraction-experiments.yml), [full Scoop lifecycle workflow](https://github.com/kiro5678/kirobucket/blob/master/.github/workflows/orfeo-scoop-lifecycle-test.yml), and [Portable TEMP diagnostic](https://github.com/kiro5678/kirobucket/blob/master/.github/workflows/orfeo-portable-temp-test.yml).

- Evidence: [manifest](https://github.com/kiro5678/kirobucket/blob/master/bucket/orfeo.json), [Scoop extraction workflow](https://github.com/kiro5678/kirobucket/blob/master/.github/workflows/orfeo-scoop-extraction-experiments.yml), and [Portable TEMP diagnostic](https://github.com/kiro5678/kirobucket/blob/master/.github/workflows/orfeo-portable-temp-test.yml).

## Hearth 0.4.3 — Official Portable ZIP

- The manifest uses the official `Hearth-0.4.3-Portable.zip` release asset. GitHub publishes its SHA-256 digest as `9c97f763ce164280253dc209a5c1f509c4b1880fa36becb05b06a3f1b8cd699d`.

- Source inspection confirms the archive is created from the contents of `dist/Hearth` using paths relative to that directory. The build script writes `portable.dat` beside `Hearth.exe`; no guessed `extract_dir` is needed.

- In `main.py`, the presence of `portable.dat` selects `<application directory>\\data` for the SQLite database, application data, caches, backups, and WebView2 storage. The manifest therefore persists the exact `data` directory through Scoop's `persist` mechanism.

- The Inno Setup package was not selected: its script registers Explorer context-menu handlers and language information under HKCU. The official Portable ZIP is documented as requiring no installation or registry changes.

- Hearth uses pywebview with the Microsoft Edge WebView2 Evergreen Runtime. The manifest documents this prerequisite and does not install the unrelated Fixed Version Runtime automatically.

- The dedicated Windows GitHub Actions lifecycle workflow validates Scoop checkver/autoupdate, installs the archive, checks the executable and portable marker, verifies the Start Menu shortcut, and tests data retention through uninstall and reinstall.

- Scope: the workflow tests Scoop's package lifecycle on a disposable GitHub Actions Windows runner. It does not claim to qualify every GUI feature or replace testing on a clean physical Windows installation.

- Evidence: [manifest](https://github.com/kiro5678/kirobucket/blob/master/bucket/hearth.json), [lifecycle workflow](https://github.com/kiro5678/kirobucket/blob/master/.github/workflows/hearth-scoop-lifecycle-test.yml), [upstream release](https://github.com/rheme18/Hearth/releases/tag/0.4.3), [portable packaging script](https://github.com/rheme18/Hearth/blob/main/make_portable.py), [application data-path logic](https://github.com/rheme18/Hearth/blob/main/main.py), and [Inno Setup definition](https://github.com/rheme18/Hearth/blob/main/installer/Hearth.iss).

## ZapFast Plus 0.26.0 — Official Windows portable ZIP

- The latest stable release inspected is v0.26.0, published on 2026-12-04. GitHub publishes SHA-256 digests for both Windows ZIP assets: x64 `6fd9ec23eb1fdd6558c661d7ae2ad3f01a31e88647219b34f95c2af34c03e1f0` (33,442,332 bytes) and ARM64 `0cc69c33361bf26edb63c0398bb676b96bf4aa0eee1ca166e2ec0a0e74a578b7` (31,638,701 bytes).
- The upstream release workflow builds each Windows ZIP from a target-specific directory containing `zapfast.exe`, `README.md`, `LICENSE`, `THIRD-PARTY-NOTICES.md`, and `packaging/zapfast-portable.txt`. The manifest uses the exact directory names created by that workflow as `extract_dir`; it does not run the separate Windows MSI.
- The `zapfast-portable.txt` marker identifies the portable package for the built-in updater. The manifest provides both x64 and ARM64 assets and their published release digests.
- Application configuration, state, and cache use the standard per-user directories. The fork retains the same profile paths as upstream ZapFast: `%APPDATA%\\paolino\\zapfast\\config` and `%LOCALAPPDATA%\\paolino\\zapfast\\data`. The two variants therefore share a profile and should not be run simultaneously.
- The built-in updater can replace application files independently of Scoop; use one update method consistently. The application is an unofficial WhatsApp client, and its README warns of possible WhatsApp terms-of-service/account-suspension risk.
- Scope: release metadata, the Windows packaging workflow, the portable marker, application data-path implementation, and license declaration were inspected. The official asset digests were used. A real Scoop install/launch/uninstall lifecycle has not yet been independently verified.
- Evidence: [manifest](https://github.com/kiro5678/kirobucket/blob/master/bucket/zapfast-plus.json), [upstream README](https://github.com/lucasapolinarioo/zapfast-plus/blob/main/README.md), [release workflow](https://github.com/lucasapolinarioo/zapfast-plus/blob/main/.github/workflows/release.yml), [path implementation](https://github.com/lucasapolinarioo/zapfast-plus/blob/main/src/paths.rs), and [v0.26.0 release](https://github.com/lucasapolinarioo/zapfast-plus/releases/tag/v0.26.0).

## DZMAC 1.2.0.0 — standalone Windows executable

- The official stable release provides `DZMAC.exe` (847,360 bytes) with SHA-256 `d1dd2050176344a968045633b7f0e12fd02f7b029e9ae8bd8075555436196caf`. The upstream README states that DZMAC ships without an installer and requires .NET Framework 4.8.1.
- The embedded application manifest requests `requireAdministrator`, so Windows displays UAC when DZMAC starts. Scoop downloads the EXE directly; it does not run a vendor installer or extract additional files.
- Classification: Portable. The Scoop lifecycle workflow verifies download/hash validation, the executable, shim, Start Menu shortcut, and uninstall without launching the network-adapter utility.
- Evidence: [v1.2.0.0 release](https://github.com/DeltaZulu-OU/dzmac/releases/tag/v1.2.0.0), [README](https://github.com/DeltaZulu-OU/dzmac/blob/master/README.md), [project file](https://github.com/DeltaZulu-OU/dzmac/blob/master/src/DZMAC/DZMAC.csproj), [application manifest](https://github.com/DeltaZulu-OU/dzmac/blob/master/src/DZMAC/app.manifest), and [Scoop manifest](https://github.com/kiro5678/kirobucket/blob/master/bucket/DZMAC.json).

## Review before classifying

- **Notas-Rust — not added:** the supplied GitLab URL is a public support/issue tracker, not a release download. The upstream author says the source is closed for now and the Windows installer link is sent privately on request; there is no public package URL or SHA-256 to verify. See [Manifest Review](manifest-review.md).

- **USBCD — Nonportable:** `bucket/usbcd.json` runs the official v0.6.28 Inno Setup installer elevated and leaves the installed application in Program Files, outside Scoop's versioned folders. This is intentional: the vendor hardens its app directory for the USBCDHelper LocalSystem service and webcam DLL, installs the MttVDD display driver, and registers the webcam COM class under HKLM. Scoop updates and removal call the official Inno uninstaller rather than deleting the protected program directory directly. The manifest backs up `%LOCALAPPDATA%\USBCD\usbcd.toml` into Scoop `persist` before the vendor uninstaller removes that data, then restores it after installation. The optional VB-CABLE task is excluded from silent installation to avoid adding a separate third-party audio driver; tablet-speaker routing therefore needs VB-CABLE to be installed separately. UAC elevation is expected, and `/NORESTART` prevents automatic reboot. Evidence: [README](https://github.com/samuelgoestomars2607/USBCD/blob/main/README.md), [Inno Setup definition](https://github.com/samuelgoestomars2607/USBCD/blob/main/installer/USBCD.iss), [setup helper](https://github.com/samuelgoestomars2607/USBCD/blob/main/installer/setup-helper.ps1), [v0.6.28 release](https://github.com/samuelgoestomars2607/USBCD/releases/tag/v0.6.28).

- **Munder Difflin — Review:** the current `main` branch identifies the project as v0.6.0 and its README says public releases ship as source code. The latest prebuilt Windows assets that could be verified are from v0.5.5 (2026-10-01), which is behind the current source. A Windows source build requires Node 22 and a C/C++ toolchain for the native `node-pty` dependency, plus a separately installed and authenticated agent CLI. Do not package the older v0.5.5 binary as current or claim a source build is portable before a Windows build, launch, and Scoop lifecycle are verified. Evidence: [current README](https://github.com/HarnessMD/munder-difflin/blob/main/README.md), [current package metadata](https://github.com/HarnessMD/munder-difflin/blob/main/package.json), [v0.5.5 release](https://github.com/HarnessMD/munder-difflin/releases/tag/v0.5.5).

Review and unavailable projects are tracked in the separate [Manifest Review and Unavailable Projects](manifest-review.md) document.

## General official references

- [Scoop App Manifests](https://github.com/ScoopInstaller/Scoop/wiki/App-Manifests) — installer, MSI extraction, Inno Setup, and archive URL-fragment behavior.

- [Scoop README](https://github.com/ScoopInstaller/Scoop) — overview of Scoop's portable-app model and the separate `nonportable` bucket.
