# Portability records — 2026-11-19

## Framecalm 0.5.3

- The manifest uses the official `Framecalm-portable.zip` asset (SHA-256 `cdc2bdd5c597c486f6b002ac950c752dce528bbf4a9190763e398e7288059790`) rather than running the Inno Setup installer.

- The ZIP extraction check found `Framecalm.exe`, `Framecalm.ElevatedHelper.exe`, and `PresentMon.exe` at the archive root. The Scoop lifecycle test verified the executable, Start Menu shortcut, and successful GUI launch.

- Framecalm stores settings, history, captures and backups under `%LOCALAPPDATA%\Framecalm`; these are user data outside Scoop's version directory, so the manifest does not redirect them into `persist`.

## Tasket++ 3.1

- The manifest uses the official portable ZIP (SHA-256 `4f41da1d0a72352035c74a6068d39e83102ce9dc2f604c1c7d7b3b12a258e5d1`). The archive contains `Tasket++.exe` in its `Tasket++` folder; Scoop's `extract_dir` places that folder's contents at the version directory root.

- The manifest persists `programSettings.ini`, `programData.ini`, `sentences`, `keyssequences`, `cursormovements`, and `saved_tasks`. The lifecycle workflow checked the linked paths, wrote a marker to `saved_tasks`, verified it through the app directory, uninstalled Tasket++, and confirmed the marker remained in `persist\tasketpp`.

## BatteryHub 1.1.0

- The manifest uses the official `BatteryHub-1.1.0-portable.zip` (SHA-256 `7a97a1ff0aefa895386077093b23a714df549a08fad3b1b9c37ccf2100a27026`), which contains both `BatteryHub.exe` and the bundled `headsetcontrol.exe`.

- The lifecycle workflow launched BatteryHub in documented `--demo` mode. History, language and update data are kept in the application's AppData paths outside the Scoop version directory.

## Mole for Windows 1.46.0

- The existing review manifest was promoted to `bucket/mole.json` and updated to the Windows-specific `V1.46.0-windows` release (ZIP SHA-256 `81a3633957cbf9258d4cc362ef79f89e059e8c37b2718a2ef39205b1c6782bcc`).

- The Windows ZIP was integrity-tested and extracted. The Scoop lifecycle workflow ran `mo.exe --help` successfully. Scoop does not execute the ZIP's optional `install.ps1`.

## Stellaria 1.1.0

- The manifest uses the official `Stellaria-1.1.0-portable.zip` release asset (SHA-256 `1efb9ec379182f61fbc89d4ca6ba2c279c9a34e2c0f90eb8013506d054c66b2b`) and installs the application payload into Scoop rather than running the vendor's Inno Setup installer.

- Stellaria and its helper expect fixed per-user locations for the Zebar pack, helper executables, and registry catalogue. The manifest creates guarded Junctions to Scoop's stable `apps\\stellaria\\current` path, plus a compatibility Junction for Zebar when Scoop uses a non-default root. It records the Junction targets and removes only links that still match the recorded targets.

- The required `extras/zebar` dependency is installed through Scoop. Installation does not start Stellaria, register its logon tasks, or change the Windows taskbar. The user can activate the shell from Stellaria's Installation page.

- The application's own configuration and logs remain under `%APPDATA%\\Stellaria` and `%LOCALAPPDATA%\\Stellaria`; these data directories are not redirected into Scoop. The payload is Scoop-managed, but user-data storage is not fully portable.

- Official ZIP integrity and extraction were verified in [portable candidate inspection run 44594940091](https://github.com/kiro5678/kirobucket/actions/runs/44594940091): SHA-256 matched and 113 files were extracted, including `stellaria-helper.exe`, `stellaria-launcher.exe`, and `StellariaSwitcher.exe`.

- The dedicated Windows Scoop lifecycle test [run 44640680454](https://github.com/kiro5678/kirobucket/actions/runs/44640680454) passed: forced checkver, Zebar dependency installation, Stellaria ZIP hash and extraction, expected files and shortcut, the four junction targets, no automatic shell activation, Scoop uninstall, cleanup of owned junctions, and preservation of Zebar. The workflow did not launch the GUI or test interactive shell features.

- Evidence: [manifest](https://github.com/kiro5678/kirobucket/blob/master/bucket/stellaria.json), [lifecycle workflow](https://github.com/kiro5678/kirobucket/blob/master/.github/workflows/stellaria-manifest-test.yml), and [portable package inspection workflow](https://github.com/kiro5678/kirobucket/blob/master/.github/workflows/portable-candidate-inspection.yml).

## Test scope

- GitHub Actions run [44594437531](https://github.com/kiro5678/kirobucket/actions/runs/44594437531) passed on Windows Server 2025 with both Windows PowerShell 5.1 and PowerShell 7. It covered forced `checkver`/autoupdate resolution, Scoop install, executable and shortcut paths, GUI/CLI smoke tests, Scoop uninstall, and Tasket++ persisted-data retention.

- The separate archive inspection run [44594437529](https://github.com/kiro5678/kirobucket/actions/runs/44594437529) checked the official release digests, ZIP integrity and extracted file layouts. The tests ran on disposable GitHub-hosted Windows runners, not on the user's computer.

- Evidence: [Framecalm](https://github.com/kiro5678/kirobucket/blob/master/bucket/framecalm.json), [Tasket++](https://github.com/kiro5678/kirobucket/blob/master/bucket/tasketpp.json), [BatteryHub](https://github.com/kiro5678/kirobucket/blob/master/bucket/batteryhub.json), [Mole](https://github.com/kiro5678/kirobucket/blob/master/bucket/mole.json), [lifecycle workflow](https://github.com/kiro5678/kirobucket/blob/master/.github/workflows/portable-scoop-lifecycle-test.yml), and [package inspection workflow](https://github.com/kiro5678/kirobucket/blob/master/.github/workflows/portable-candidate-inspection.yml).

## OpenUU 0.9.0 — Official Windows x64 portable ZIP

- Uses the official `OpenUU-v0.9.0-Windows-x64.zip`, not the Setup EXE. GitHub publishes SHA-256 `89df7557829f84cf3a0309c950d046114be74b634a28720ab4e5c1e842e00063` for the 82,824,784-byte archive. The upstream README identifies `OpenUU.exe` as the Windows app entry point; the archive-path workflow checks the executable and shortcut paths.
- Windows preferences, device-book data, and the Rust identity are stored under `%APPDATA%\\OpenUU`; logs and viewport-restoration data are under `%LOCALAPPDATA%\\OpenUU`. The manifest maps these directories to `persist\\openuu\\Data\\Roaming` and `persist\\openuu\\Data\\Local`, respectively.
- On first install, existing profile folders are moved only when the corresponding persist target is empty. If both locations contain data, an unexpected reparse point exists, or a junction points elsewhere, installation stops without overwriting either copy. Uninstall removes only verified OpenUU junctions and leaves the persisted data intact.
- The portable ZIP does not install the optional `OpenUUService`. That service runs from the application directory and uses `%ProgramData%\\OpenUU`; remove it through OpenUU Settings before updating or uninstalling the Scoop app. The application also has an in-app updater, so use Scoop as the update source and disable automatic in-app installation.
- The repository declares MIT. Scope: release metadata, Windows README, Windows application config/log path implementations, service path implementation, and the Inno Setup definition were inspected. The GitHub-provided digest is pinned; the PR archive workflow validates extraction paths. No interactive remote session or SYSTEM-service behavior is claimed as tested.
- Evidence: [v0.9.0 release](https://github.com/onekb/OpenUU/releases/tag/v0.9.0), [upstream README](https://github.com/onekb/OpenUU/blob/main/README.md), [Windows app state](https://github.com/onekb/OpenUU/blob/main/apps/windows/OpenUUApp/App/AppState.cs), [Windows logger](https://github.com/onekb/OpenUU/blob/main/apps/windows/OpenUUApp/Shared/OpenUULogger.cs), and [service paths](https://github.com/onekb/OpenUU/blob/main/apps/windows/OpenUUApp/Service/ServicePathsAndConfig.cs).

## Isle 1.8.3 — per-user Inno Setup installation

- The official Windows x64 setup is `isle-1.8.3-windows-x64-setup.exe` (4,289,318 bytes); GitHub publishes SHA-256 `d7c0bf57ed052942d837661966dee6d22eedc659ef927de8bb290c2d8fbe6edf`. PE metadata reports product `Isle`, version `1.8.3`; Authenticode is `NotSigned`. Detect It Easy 4.0.0 identifies the installer as an Inno Setup module.
- The upstream Inno definition installs per-user under `%LOCALAPPDATA%\Programs\Isle` and creates an HKCU uninstall registration. The official silent setup also writes an Isle startup value under HKCU Run. The manifest runs the publisher's Inno setup rather than extracting `{app}` so these registration routines are preserved; this is intentionally classified as Nonportable.
- A disposable Windows runner verified silent installation: exit code 0, `isle.exe` and `unins000.exe` present, display version `1.8.3`, and HKCU Run value present. The vendor Inno uninstaller was then run silently and returned exit code 0; the install directory, uninstall registration, and startup value were removed.
- Scope: the workflow verified download digest, file metadata, install path, per-user registration, and silent cleanup. The application GUI was not launched, so interactive features and first-run behavior are not claimed as tested.
- Evidence: [manifest](https://github.com/kiro5678/kirobucket/blob/master/bucket/isle.json), [install/uninstall workflow](https://github.com/kiro5678/kirobucket/blob/master/.github/workflows/isle-inno-install-test.yml), [successful test run](https://github.com/kiro5678/kirobucket/actions/runs/49058102651), [official v1.8.3 release](https://github.com/zickrian/isle/releases/tag/v1.8.3), and [upstream Inno Setup definition](https://github.com/zickrian/isle/blob/main/packaging/windows/isle.iss).

## Universal Android Debloater — legacy and Next Generation

- [`uad`](https://github.com/kiro5678/kirobucket/blob/master/bucket/uad.json) — **Portable (standalone Windows EXE)**: downloads the original project's `uad_gui-windows.exe` directly into the Scoop app directory; it does not run a vendor installer. The current upstream release is `0.5.1`, marked as a pre-release and published on 2022-07-03. GitHub does not publish an asset digest for this old release; the manifest SHA-256 is the same value used by the existing ScoopInstaller/Extras manifest.

- [`uad-ng`](https://github.com/kiro5678/kirobucket/blob/master/bucket/uad-ng.json) — **Portable (standalone Windows EXE)**: downloads the Next Generation project's `uad-ng-windows.exe` directly into the Scoop app directory; it does not run a vendor installer. Version `1.3.1` was published on 2026-11-02, and its SHA-256 matches the GitHub release asset digest.

- Both manifests declare `adb` from Scoop Main as a dependency. The applications are separate projects with separate release feeds and executables; the legacy manifest is not an alias for UAD-NG.
