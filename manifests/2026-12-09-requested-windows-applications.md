# Requested Windows applications — December 9, 2026

## Mimvox 0.10.1 — Inno Setup payload extraction

- The official v0.10.1 Windows x64 asset is `mimvox_0.10.1_x64-setup.exe`; GitHub release metadata publishes SHA-256 `7f20832f44021c1a980d2ae30a560c0a074c9c6080fe47fc96b1cd821a9b2764`.
- The upstream build documentation and `scripts/build/inno.py` confirm Inno Setup. Its generated installer places `mimvox.exe` at the application root and stages the `engine`, `presets`, `tools`, `contract`, and `bin` directories. The Scoop manifest uses `innosetup: true`; it extracts the payload without running the vendor install/uninstall code.
- The first application setup downloads the Python runtime, engine dependencies, and speech models into the per-user data directory; several GB of additional storage and an internet connection are needed. The project uses the PolyForm Noncommercial 1.0.0 license.
- Evidence: [v0.10.1 release](https://github.com/tarpetos/mimvox/releases/tag/v0.10.1), [Inno packaging script](https://github.com/tarpetos/mimvox/blob/master/scripts/build/inno.py), [Windows build documentation](https://github.com/tarpetos/mimvox/blob/master/scripts/build/README.md), and [manifest](https://github.com/kiro5678/kirobucket/blob/master/bucket/mimvox.json).

## Fast Workflows 0.3.1 — Inno Setup payload extraction

- The official v0.3.1 Windows x64 asset is `fast-workflows-0.3.1-windows-x64-setup.exe`; GitHub release metadata publishes SHA-256 `fb8b680c9a841e875a3b58c932513912272076b087f832bc67824ed66e5408ae`.
- The upstream `packaging/windows/fast-workflows.iss` explicitly identifies the installer payload as `fast-workflows.exe` under `{app}`. The Scoop manifest uses `innosetup: true` and creates its own shim and Start Menu shortcut without executing the publisher's setup or post-install launch action.
- The project is MIT-licensed. Its Windows build is x64 and the installer declares Windows 10 as its minimum version.
- Evidence: [v0.3.1 release](https://github.com/sudo-py-dev/fast-workflows/releases/tag/v0.3.1), [Inno Setup definition](https://github.com/sudo-py-dev/fast-workflows/blob/main/packaging/windows/fast-workflows.iss), and [manifest](https://github.com/kiro5678/kirobucket/blob/master/bucket/fast-workflows.json).

## Melomaniac 5.4.0 — Official Windows portable ZIP

- The latest stable desktop release checked is v5.4.0; the Windows x64 portable ZIP is `Melomaniac-v5.4.0-windows-x64.zip` with GitHub-published SHA-256 `22d8567b7c056f35e8a67f89b1e9532d89e520d523c0c60094325707fa2c29e5`.
- The upstream Windows build workflow stages a `Melomaniac/` directory containing the root `Melomaniac.exe` launcher and its versioned application tree. The manifest strips the archive's `Melomaniac` wrapper with `extract_dir` and targets the launcher. It does not execute the separate Setup EXE.
- The application stores configuration under `%APPDATA%\\Melomaniac`; this is outside the Scoop application directory. The project is GPL-3.0-only. The latest source branch is ahead of the published stable binary, so the manifest tracks the latest actual release rather than unreleased source version metadata.
- Evidence: [v5.4.0 release](https://github.com/Brimx/Melomaniac/releases/tag/v5.4.0), [Windows release workflow](https://github.com/Brimx/Melomaniac/blob/main/.github/workflows/build-binaries.yml), [portable layout script](https://github.com/Brimx/Melomaniac/blob/main/scripts/stage_layout.py), and [manifest](https://github.com/kiro5678/kirobucket/blob/master/bucket/melomaniac.json).

## Bins 1.9.2 — Official Windows portable ZIP

- The official v1.9.2 portable ZIP is `Bins-Portable-1.9.2-x64.zip`; GitHub release metadata publishes SHA-256 `b523fad5c30de0d86be91439b0b244fa470549d449856d1a4535f528e756a3e9`.
- The upstream build and release workflows create this ZIP from `Bins.exe`, `app.ico`, and `README.md` at the archive root. The manifest uses the portable ZIP, not the separate Setup EXE.
- Bins targets Windows 11 x64 and the built-in .NET Framework 4.8. Its PolyForm Noncommercial 1.0.0 license is recorded explicitly. Configuration and backups stay under `%LOCALAPPDATA%\\WinBins`, outside the Scoop directory.
- Evidence: [v1.9.2 release](https://github.com/piyushagade/Bins/releases/tag/v1.9.2), [release workflow](https://github.com/piyushagade/Bins/blob/main/.github/workflows/release.yml), [project file](https://github.com/piyushagade/Bins/blob/main/Bins.csproj), and [manifest](https://github.com/kiro5678/kirobucket/blob/master/bucket/bins.json).

## Validation scope

- The new [Windows validation workflow](https://github.com/kiro5678/kirobucket/blob/master/.github/workflows/portable-desktop-manifests.yml) checks manifest JSON and SHA-256 formatting, runs Scoop `checkver`, installs all four packages, checks their expected executable paths and Start Menu shortcut targets, and uninstalls them.
- The workflow does not launch the GUI apps or trigger Mimvox's first-run model downloads. Runtime behavior beyond package extraction and Scoop lifecycle remains untested until those separate checks are performed.


## Couch Launcher 1.0.0 — Inno Setup payload extraction

- The official product page identifies Couch Launcher as a Windows PC game, application, and web-service launcher designed for TV/controller navigation. The direct Windows Setup asset is `CouchLauncherSetup-1.0.0.exe` (62,240,788 bytes) from `downloads.couchlauncher.com`.
- GitHub Actions downloaded the official asset and computed SHA-256 `557398a7bc84b33533291cc1f6f20368b64c491758a7906803258ffbeb0690c1`. PE metadata reports Product Name `Couch Launcher` and File Description `Couch Launcher Setup`; Authenticode reports `NotSigned` (no signer certificate).
- Detect It Easy 4.0.0 identifies a PE32 Delphi 12.0 executable with an Inno Setup module. Scoop's own `innosetup: true` extraction succeeded without executing the publisher's setup program.
- The extracted payload contains 486 files. The only `.exe` in the extracted inventory is `CouchLauncher.exe` at the application root; its metadata reports Product Name `Couch Launcher` and File Version `1.0.0`. The bundled `_internal/` directory includes the packaged Python/PyQt/Pygame runtime files. The manifest points `bin` and the Start Menu shortcut to the verified root executable.
- The manifest records the license as `Unknown`; no license statement was found on the retrieved official product page. No `checkver` or `autoupdate` rule is included because no supported version listing or future download URL pattern has been verified. The fixed version remains pinned to the inspected file and digest.
- Classification is limited to the package/install layout. The installer and extracted application were not executed; runtime behavior, settings location, auto-start behavior, and application-specific external writes have not been tested. Do not infer a persistent settings path from the installer payload alone.
- Evidence: [official product page](https://cloudgamingcouch.com/couch-launcher/), [direct Windows Setup 1.0.0](https://downloads.couchlauncher.com/CouchLauncherSetup-1.0.0.exe), [installer probe and CI report](https://github.com/kiro5678/kirobucket-logs/blob/main/manifests/couch-launcher-1.0.0-installer-probe.md), and [manifest](https://github.com/kiro5678/kirobucket/blob/master/bucket/couch-launcher.json).

## Couch Launcher validation scope

- The Windows validation job downloads and verifies the exact SHA-256, confirms the Inno Setup type with Detect It Easy, installs through Scoop payload extraction, checks `CouchLauncher.exe`, its version metadata and Start Menu shortcut target, and removes the Scoop package.
- The validation job does not execute the downloaded setup or application. Runtime testing remains outside this package extraction test.
