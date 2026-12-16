# Portable candidate lifecycle checks — November 19, 2026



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



## NixanDeck 1.0.0-beta.1 — Scoop MSIX payload extraction (2026-11-20)



- The official Windows 11 x64 ZIP (82,115,714 bytes; SHA-256 `97c275417e4ee3355241ee015a5dde4753358b44f9f4e4b15bf101bb31fe5af8`) wraps `NixanDeck.msix`, `NixanDeck.cer`, and `Install.bat`; the MSIX itself is a ZIP-compatible OPC package.

- The manifest first lets Scoop extract the outer ZIP, then uses Scoop's official `Expand-ZipArchive` in `pre_install` to unpack a temporary `.msix.zip` copy into `$dir\\app`. It validates `AppxManifest.xml`, x64 identity, the main executable, and the Watchdog before removing the MSIX, certificate, and vendor batch file. The Start Menu shortcut points directly to `app\\WinMacShell.exe`.

- NixanDeck runs unpackaged from the Scoop version directory; the manifest does not add a new signing certificate or register a new MSIX package. During migration from the former MSIX manifest, `pre_install` removes only the current user's prior NixanDeck package registration. The old machine TrustedPeople certificate is intentionally left untouched.

- The app's `%APPDATA%\\WinMacShell` settings directory is junctioned to Scoop `persist`, including migration of existing settings when safe. Uninstall removes the owned junction and the app's own HKCU Run value while preserving persisted settings. The app's Watchdog PID file under LocalAppData is cleaned only when it is stale.

- Windows Actions [run 44756459760](https://github.com/kiro5678/kirobucket/actions/runs/44756459760) passed the migration test: it registered the previous MSIX package, ran the manifest's actual extraction and migration hooks, launched `WinMacShell.exe` for 15 seconds without `Add-AppxPackage`, verified the app wrote `config.json` into Scoop persist and registered its unpackaged startup fallback, confirmed Watchdog exit, and verified post-uninstall cleanup while retaining settings.

- This validates package extraction, direct process startup, basic settings persistence, startup fallback, and cleanup on a disposable Windows runner. It does not prove full interactive UI behavior or that Package Identity-dependent features such as StartupTask and UserNotificationListener work unpackaged; the upstream app has a WPN database notification fallback.



## Requested portable candidates (2026-11-20)



- [`hapwallpaper`](https://github.com/kiro5678/kirobucket/blob/master/bucket/hapwallpaper.json) — **Portable (official ZIP)**: the v1.3.0 Windows x64 ZIP contains `HapWallpaper/HapWallpaper.exe`. The manifest uses the verified SHA-256 `f05f933e3fb939cdb678a5ae8c7c61e474fff2bed7299504cbac72c909b82512`, extracts the actual top-level application directory, and creates a Start Menu shortcut. The app's default `wallpaper.hap` and `wallpaper.mp4` files are persisted across updates.

- [`op-keyboard-spammer`](https://github.com/kiro5678/kirobucket/blob/master/bucket/op-keyboard-spammer.json) — **Portable (official portable ZIP)**: SourceForge lists the portable package and its SHA-256; the corresponding official GitHub release asset has the same digest. The archive contains `OP Keyboard Spammer/OP Keyboard Spammer.exe` and the required bundled Python runtime files. The manifest uses the release API for version detection and digest retrieval because the upstream release tag is a fixed label rather than a semantic version tag.

- [`yogurt`](https://github.com/kiro5678/kirobucket/blob/master/bucket/yogurt.json) — **Portable (two-stage NSIS extraction, v0.3.59)**: the official Windows x64 EXE is an NSIS installer, not an Inno Setup package. 7-Zip extraction exposed the nested `$PLUGINSDIR/app-64.7z`; Scoop expands this payload in `pre_install` before creating the shortcut, then removes the outer installer residue. The actual application executable is `Yogurt.exe`; the other extracted executables are bundled helpers. Meeting data, recordings, settings, and models remain under `%APPDATA%\Yogurt`, outside the Scoop app directory.

- [`updainium`](https://github.com/kiro5678/kirobucket/blob/master/bucket/updainium.json) — **Portable (MSI administrative extraction)**: the official v1.5.0 MSI was extracted using the same `msiexec /a` method used by Scoop's `Expand-MsiArchive`. The package contains `PFiles/Updainium/updaitium.exe`; the manifest's `extract_dir` selects that directory so the actual executable is placed at the Scoop app root. No MSI installation or registration step is run.

- The dedicated [candidate extraction workflow](https://github.com/kiro5678/kirobucket/blob/master/.github/workflows/scoop-candidates-extraction-test.yml), run [44743988037](https://github.com/kiro5678/kirobucket/actions/runs/44743988037), passed on a disposable Windows runner. It verified SHA-256 for all four official assets, extracted the ZIP and both NSIS layers, located each real application executable (not an uninstaller), and completed MSI administrative extraction. It did not execute any downloaded program or test interactive GUI behaviour.

- Maktabati was not added as a Scoop manifest: the supplied project is a browser-based web application with a development/build workflow, not a published Windows desktop application or distributable Windows package.





## Requested Windows applications — 2026-11-27

- [`flip-clock`](https://github.com/kiro5678/kirobucket/blob/master/bucket/flip-clock.json) — **Portable (official all-in-one ZIP)**: uses the v1.4.0 x64 archive and its GitHub-published SHA-256 `1d0693513e62e74599f4066cf64c0261c9ef72f1748f8291fa24a2d6a755aded`. Upstream documents that there is no installer and that the all-in-one build includes its .NET runtime. Settings are written under `%APPDATA%\\FlipClock`, outside Scoop's version directory; no Scoop persistence entry is needed.

- [`sidestage`](https://github.com/kiro5678/kirobucket/blob/master/bucket/sidestage.json) — **Portable (official standalone x64 executable)**: the Windows release workflow copies the Cargo release binary directly to `sidestage-windows-x64-portable.exe`; it does not run the Inno Setup installer to produce this asset. The app stores its configuration under the current user's AppData path, so the manifest does not persist files inside the version directory. SHA-256: `c5bfbdbd9c77c186923f72489d69bdd2f438375ced165c4d6fce56a4d8705dc8`.

- [`overlook`](https://github.com/kiro5678/kirobucket/blob/master/bucket/overlook.json) — **Portable (official ZIP)**: uses the stable v0.3.2 release, not the newer beta. The upstream build workflow packages `Overlook.exe`, its license and README into `Overlook.zip`; no vendor installer is involved. The app can store `Overlook.ini` beside the executable, so the manifest persists that file across Scoop updates. The `pre_install` hook creates an empty file before Scoop's persistence step; Scoop otherwise creates a directory when the source path does not exist, which would be incompatible with the application's expected INI file. SHA-256: `9809e717fc5d65dfb667015c3d27953ede3390c420d40c6c65cfb79ee11fc36f`.

- [`vidhoist`](https://github.com/kiro5678/kirobucket/blob/master/bucket/vidhoist.json) — **Portable (Inno Setup app-payload extraction)**: the manifest uses Scoop's `innosetup: true` handling on the official v1.2.0 x64 setup, with published SHA-256 `b466a437da5071d7bc3893596c7808416bf554463c78f0ee51fa9d094c322d67`. Scoop extracts the Inno `{app}` payload rather than running the vendor setup, so the HKCU `vidhoist://` URL-protocol registration and installer-created shortcuts are intentionally skipped. The manifest creates only its own Start Menu shortcut. No user data is redirected into the Scoop version directory.

- [`deskbloom`](https://github.com/kiro5678/kirobucket/blob/master/bucket/deskbloom.json) — **Portable (official Windows ZIP)**: uses the official v4.1.3 `DeskBloom-4.1.3-portable.zip` directly, not the Setup installer. GitHub publishes SHA-256 `630387278c54ebac855077bf242982a8a97aa11f3337ce013a9d0189fc2b5f95`. The manifest declares `DeskBloom.exe` as the shortcut target, but the final PR run did not execute the archive-path validator, so the ZIP's internal path is not independently confirmed yet. The app stores settings under `Documents\\DeskBloom` and groups under `Documents\\DeskBloom Groups` (or the localized Russian folder), outside Scoop's app directory; Scoop uninstall leaves that user data untouched. Requires .NET Framework 4.8 or later. The Portable ZIP does not register the Explorer context-menu commands or `.groups` file association supplied by the Setup installer. The manifest points to the official GitHub release asset and does not host a copy of the program.

- [`digup`](https://github.com/kiro5678/kirobucket/blob/master/bucket/digup.json) — **Portable (NSIS application-payload extraction; beta)**: uses the official Windows x64 v0.7.0-beta.3 setup container, with SHA-256 verified independently from the release asset. The archive-validation workflow extracted the NSIS payload and confirmed `DigUp.exe` and `helper/digup.exe` at the paths used by the manifest. It does not execute the vendor installer. The Windows build is prerelease-only and unsigned; its first launch downloads a large model, while the model and index are stored under `%LOCALAPPDATA%\\DigUp`, outside the Scoop version directory. A real Scoop install, launch, updater, and uninstall lifecycle remains untested.

- [`notegraph`](https://github.com/kiro5678/kirobucket/blob/master/bucket/notegraph.json) — **NSIS Setup (official vendor installer)**: uses the direct Windows x64 Setup v2.0.0 instead of the Portable target that extracts into Windows `TEMP`. The manifest passes `/S` and the final unquoted `/D=$dir`, and invokes the generated uninstaller with `/S` and final `_?=$dir`. A Windows CI run successfully installed the app into a no-space Scoop-style version directory and confirmed the application EXE, generated uninstaller, Desktop/Start Menu shortcuts, and uninstall registration. The NSIS uninstaller removed the application payload and returned success; it leaves its own uninstaller EXE, which Scoop removes as part of its normal recursive version-directory cleanup after invoking the uninstaller. This electron-builder 25.1.8 Setup cannot reliably accept an installation path containing spaces; use a Scoop root without spaces (the current `D:\Scoop` layout is compatible). App vault and sync config stay under Electron `userData` in `%APPDATA%`, outside Scoop's version directory, so no `persist` mapping is needed. Root README/LICENSE say MIT, while `desktop/package.json` declares Proprietary; this upstream metadata discrepancy remains recorded in [Manifest Review](manifest-review.md).

- [`openote`](https://github.com/kiro5678/kirobucket/blob/master/bucket/openote.json) — **Portable (Inno Setup app-payload extraction)**: uses the official v0.8.126 Windows x64 Setup asset (SHA-256 `e7001ca49777682d415b7c2abd5adf5810582ffb024af86ed49abfd0357e2f94`). Scoop's `innosetup: true` extracts the `{app}` payload with `innounp` instead of running Setup. The manifest creates a Start Menu shortcut to `openote.exe`; the installer-created `.onotelink` association and related HKCU registrations are skipped. Notebook workspaces default to `Documents\\Openote` (with an app-support fallback), outside Scoop's version directory. The PR archive workflow validates the extracted executable and shortcut path; no GUI launch test is claimed.

- [`noodle`](https://github.com/kiro5678/kirobucket/blob/master/bucket/noodle.json) — **Portable (standalone x64 CLI executable)**: uses the official v1.0.0 Windows x64 binary directly with a Scoop `noodle` shim. The independent hash workflow downloaded the asset and confirmed its SHA-256 (`9ac3792c4cd39685e897fc676581492b84a33144767d6737d6ae2e74eaaf79eb`). The archive-path workflow correctly skipped executable-only content because it is not an archive, so it did not inspect the CLI's internal runtime paths. The Windows build is beta and unsigned; no GUI shortcut is applicable.

- Scope: DigUp's archive validator confirmed its payload paths. Noodle's and DeskBloom's files are direct executable/archive assets respectively; the published DeskBloom and Noodle release digests are used in their manifests. The final `/verify` run passed the manifest metadata, hash, checkver and autoupdate checks for all three packages. The archive-path validator was not rerun for the final DeskBloom change, and no full Scoop install/update/uninstall or live application launch test is claimed.
