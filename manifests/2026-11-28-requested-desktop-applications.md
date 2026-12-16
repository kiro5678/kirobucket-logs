# Requested desktop applications — November 28, 2026

## ytm-rs 0.4.0 — Official portable ZIP

- The official Windows x64 portable ZIP is used instead of the separate setup executable. SHA-256: `a6d9c21730d088fd3283478290e9538866e30a6260209fe4ba3c28621a641107` (17,030,153 bytes).
- The Windows package-inspection workflow verified the ZIP listing and extraction (7-Zip exit code 0), found `ytm-rs.exe` and `portable.txt` at the archive root, and confirmed executable version 0.4.0. The manifest persists the package's `data` directory.
- Stable releases are selected by their publication timestamp, excluding drafts and prereleases. The latest published stable release inspected was v0.4.0 (2026-11-25); the repository's API `latest` pointer did not identify that most recently published stable tag.
- The application enables its own background updater by default, including in portable mode. The manifest does not modify the user's `data\\app.ron` preference. To keep Scoop in control, turn off the application updater in Settings → About → Updates.
- Scope: package SHA-256, archive integrity, extracted layout, portable marker, and executable version were verified on a disposable Windows GitHub Actions runner. The executable is unsigned and was not launched; application behavior and real Scoop install/uninstall lifecycle were not tested.

## Kostricani Orbit 0.3.0 — NSIS payload extraction

- The official Windows x64 NSIS package URL is `https://kostricani.com/orbit-app/Orbit-0.3.0-Windows-x64.exe`. SHA-256: `94de79643cc0633ee99fc2e4aa8c32995b01e109261c4fca3bf0aadfc873383a` (100,637,205 bytes).
- 7-Zip identified the outer package as NSIS. Its `$PLUGINSDIR\\app-64.7z` payload was extracted separately; the nested payload contains `Orbit.exe` (file version 0.3.0.0) and the Electron resources. The manifest follows the bucket's two-stage NSIS extraction pattern in `pre_install`, checks the main executable and `resources\\app.asar`, then removes only the outer temporary NSIS files.
- The Windows package-inspection workflow verified the downloaded SHA-256 and both extraction stages. The application was not launched, and its runtime settings path and first-run behavior were not tested. The publisher has not provided a verifiable license declaration, so the manifest records `Unknown`.

## Kostricani HDD Rescue 0.14.0 — Official Windows ZIP

- The official Windows x64 ZIP is used directly. SHA-256: `d6571e7844eb2bc67da47a54708c886764cf7eb6177ddea7852641bdfb0c70b5` (183,799,871 bytes). The archive contains `HDDRescue.exe`, the application payload under `resources\\app`, and bundled Sleuth Kit and Python runtime files.
- The bundled `resources\\app\\package.json` identifies application version 0.14.0. Static inspection of `resources\\app\\desktop\\main.js` confirms that the packaged app sets Electron's `userData` and `sessionData` paths to an `AppData` directory beside the executable. The archive also contains this directory. The manifest therefore persists `AppData`.
- The Windows workflow verified the archive SHA-256, 7-Zip listing/extraction, main executable path, and bundled runtime files. The website describes source scanning as read-only; recovered output should be directed to a different drive. The app was not launched, and no recovery operation or physical-drive access was tested. The publisher has not provided a verifiable license declaration, so the manifest records `Unknown`.

## Kostricani Capture 0.1.5 beta — extracted NSIS package

- The official download page links to a Windows x64 ZIP (172,240,193 bytes; SHA-256 `6a8f10e56290a18bdc85fff1bfefae8591bbc9ea4a4541e91aa0c5315a56aae8`). The ZIP contains a nested `Kostricani-Capture-Setup-1.0.1-Windows-x64.exe`, release metadata, and bundled source files.
- The nested executable is an NSIS package. The manifest extracts its payload into Scoop's version directory without running the setup program or registering its uninstaller. The verified payload contains `Kostricani Capture.exe` and `resources/app.asar`.
- `RELEASE.json` declares a separate portable EXE, but that file is absent from the ZIP and its declared direct URL returned HTTP 404. The bundled Electron Builder configuration declares a `portable` target with `useZip: true`; that launcher extracts its runtime files to a temporary directory. The Scoop manifest uses the NSIS payload instead, so it does not invoke that portable launcher.
- `checkver` and `autoupdate` are omitted. The download button resolves to the current 0.1.5 ZIP, but the HTML returned to Scoop's PowerShell checkver request did not expose a stable versioned asset pattern, and no machine-readable release/hash endpoint was verified. Keep the manifest pinned to the inspected archive; verify the next ZIP and its SHA-256 manually before changing the version.
- The package archive and nested payload were statically inspected, but the application has not been launched. Its user-data location is unconfirmed, so no persistence mapping is claimed. The publisher does not declare a license in the inspected package metadata; the manifest records `Unknown`.
- Evidence: [official download page](https://kostricani.com/screenshot-tool/), [Electron Builder portable options](https://www.electron.build/docs/api/app-builder-lib.interface.portableoptions/), [package inspection workflow](https://github.com/kiro5678/kirobucket/blob/master/.github/workflows/ytm-rs-kostricani-package-inspection.yml), and [manifest](https://github.com/kiro5678/kirobucket/blob/master/bucket/kostricani-capture.json).


## Scope of the inspection workflow

- The package-inspection workflow only downloads the official assets, calculates SHA-256, lists/extracts their archive layers, and records file-version/signature metadata. It does not execute downloaded programs. A passing extraction workflow is not a substitute for a Scoop CLI lifecycle test or an interactive Windows application test.
- Evidence: [package inspection workflow](https://github.com/kiro5678/kirobucket/blob/master/.github/workflows/ytm-rs-kostricani-package-inspection.yml), [ytm-rs manifest](https://github.com/kiro5678/kirobucket/blob/master/bucket/ytm-rs.json), [Orbit manifest](https://github.com/kiro5678/kirobucket/blob/master/bucket/kostricani-orbit.json), and [HDD Rescue manifest](https://github.com/kiro5678/kirobucket/blob/master/bucket/kostricani-hdd-rescue.json).

## DesktopMagic 1.4.0.0 - Inno Setup payload extraction

- The official v1.4.0.0 release was published on 2026-10-06. Its `DesktopMagic-Installer.exe` asset is 25,470,007 bytes and GitHub publishes SHA-256 `e62fdd5fe3ee896690413128338a5ca7352aa285118f620738529d527ca15562`.
- The upstream `installer/Installer.iss` identifies Inno Setup. Its `[Files]` section places `publish\\*` under `{app}`; `[Run]` only launches the application after a normal interactive installation. The manifest uses Scoop's `innosetup: true` extraction of `{app}` and does not execute the vendor setup routine, post-install launch, or create vendor shortcuts.
- `DesktopMagic.csproj` targets `net8.0-windows7.0`, enables WPF, and specifies `win-x64`. The installer build runs `dotnet build` without a self-contained publish setting, so the framework-dependent application requires the .NET 8 Desktop Runtime. The manifest suggests `versions/windowsdesktop-runtime-8.0` and states the requirement in its notes.
- `App.xaml.cs` stores application settings, logs, and plugins under `%LOCALAPPDATA%\\StoneRed\\DesktopMagic`, outside the Scoop application directory. No Scoop `persist` mapping is required for these user-profile files.
- The upstream repository includes an MIT `LICENSE`; the manifest records `MIT`.
- Scope: upstream release metadata, Inno Setup script, project target framework, application data path, and license were inspected. The Windows Scoop workflow verifies Checkver/autoupdate, installer extraction, executable and Start Menu shortcut presence, and uninstall. It does not launch the GUI or test interactive widgets and plugins.
- Evidence: [manifest](https://github.com/kiro5678/kirobucket/blob/master/bucket/desktopmagic.json), [upstream release](https://github.com/Stone-Red-Code/DesktopMagic/releases/tag/v1.4.0.0), [Inno Setup script](https://github.com/Stone-Red-Code/DesktopMagic/blob/main/installer/Installer.iss), [project file](https://github.com/Stone-Red-Code/DesktopMagic/blob/main/src/DesktopMagic/DesktopMagic.csproj), [application data path](https://github.com/Stone-Red-Code/DesktopMagic/blob/main/src/DesktopMagic/App.xaml.cs), and [MIT license](https://github.com/Stone-Red-Code/DesktopMagic/blob/main/LICENSE).

## ProtonSearch 2.0.1 — Tauri NSIS installer

- The latest stable release inspected is v2.0.1, published on 2026-12-05. The official Windows x64 setup asset is `ProtonSearch_2.0.1_x64-setup.exe`; GitHub publishes SHA-256 `837849e70ff3578f811648d0e8ad86e2e6efebb1a1cdbdd6de1e45440a2ba230`.
- The upstream Tauri configuration declares an NSIS bundle with `installMode: currentUser`. The manifest runs the official installer silently with `/S` and directs its application files to `$dir` using the final `/D=$dir` argument. This executes the vendor installation routine and is therefore classified Nonportable; it is not an archive extraction or an Inno Setup package.
- The Tauri desktop binary is `ProtonSearch.exe`, and the generated NSIS uninstaller is `uninstall.exe`. The manifest invokes that uninstaller with `/S` and does not pass `/DELETEAPPDATA`, which Tauri reserves for deleting application data. The upstream README places the user profile under `%APPDATA%\\protonsearch\\v2`.
- Checkver reads the latest GitHub release tag. Autoupdate obtains the SHA-256 digest from the matching release asset metadata. The upstream README warns that the installer is not code-signed and may trigger SmartScreen.
- Scope: the upstream README, Cargo binary name, Tauri bundle configuration, installer hook, release metadata, and published asset digest were inspected. The ProtonSearch portion of Windows Scoop lifecycle [run 47618422186](https://github.com/kiro5678/kirobucket/actions/runs/47618422186) passed: Checkver, installer download and SHA-256, executable/uninstaller presence, Scoop removal, and retention of a marker under `%APPDATA%\\protonsearch\\v2`. The GUI and interactive features were not tested.
- Evidence: [manifest](https://github.com/kiro5678/kirobucket/blob/master/bucket/protonsearch.json), [v2.0.1 release](https://github.com/PranshulSoni/protonsearch/releases/tag/v2.0.1), [Tauri configuration](https://github.com/PranshulSoni/protonsearch/blob/main/apps/desktop/src-tauri/tauri.conf.json), [installer hook](https://github.com/PranshulSoni/protonsearch/blob/main/apps/desktop/src-tauri/installer-hooks.nsh), and [upstream README](https://github.com/PranshulSoni/protonsearch/blob/main/README.md).

## Linkbar 1.6.9 — Official portable ZIP

- Uses the official 1.6.9 ZIP rather than a Windows installer. The 32-bit and 64-bit executables are normalized to Linkbar.exe; Scoop creates the Start Menu shortcut and command shim.
- Scoop persists the application-side Shared bars directory. The app's %APPDATA%\Linkbar\User bars directory is linked to persist\linkbar\User bars; existing profiles are migrated without overwriting conflicting files, and the junction is removed on uninstall while the persistent data remains.
- SHA-256 907e4d757a0d51cb164da26489497193b4514b2d9b2b3324306def7b971b3a7f was reused from the existing hoilc/scoop-lemon manifest. The repository archive and Scoop lifecycle workflows validate the download, executable, shortcut, Checkver/autoupdate, and persistence behavior.
- Evidence: upstream 1.6.9 release (https://github.com/ATGH15102AFMLD/Linkbar/releases/tag/v1.6.9), existing Lemon manifest (https://github.com/hoilc/scoop-lemon/blob/master/bucket/linkbar.json), and Linkbar source (https://github.com/ATGH15102AFMLD/Linkbar).

## OpenTaskbar 0.3.4 — Stable portable ZIP

- Uses the official stable x64 and x86 ZIP archives, not the MSI installer. Both archives provide OpenTaskBar.exe at their root; Scoop creates the command shim and Start Menu shortcut.
- The complete %LOCALAPPDATA%\OpenTaskbar profile is redirected to persist\opentaskbar\Data. This includes settings, themes, secrets, logs, cache, watchdog files, and shell-recovery journals. Existing data is moved only when the Scoop destination is empty; conflicting data stops installation without overwriting either copy. Uninstall removes only the verified junction and leaves the persisted profile intact.
- SHA-256: x64 d5f3781adfd1dd1bfb04ebc662ed6fd325d25699ce3ae884e38ec73f713d79bb; x86 17fbfac761015569500989201a8eda09c790b86c971ff7947d110c11bef2d754. These match the GitHub v0.3.4 release asset digests.
- The portable build checks GitHub Releases for updates. Its automatic updater can replace the Scoop-managed executable when enabled; use Scoop for updates and leave the in-app automatic-install option disabled.
- Evidence: https://github.com/alztrk/opentaskbar/releases/tag/v0.3.4, https://github.com/alztrk/opentaskbar/blob/master/docs/guides/installing.md, and https://github.com/alztrk/opentaskbar/blob/master/crates/opentaskbar-core/src/paths.rs.
