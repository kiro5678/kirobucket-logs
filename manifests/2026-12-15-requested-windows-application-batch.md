# Requested Windows application batch — December 15, 2026

## Lighter 1.0.2 — portable ZIP manifest correction

- The publisher's official Scoop manifest was used as the implementation reference. The bucket already contained Lighter 1.0.2 from a concurrent update; this change corrects its `bin` declaration from a one-item array to the Scoop-supported string `lighter.exe`, retaining the official x64 and ARM64 Portable ZIP URLs and published SHA-256 digests.
- The manifest also exposes `lighter-app.exe` through a Start Menu shortcut. No vendor installer is executed. The official ZIP assets and SHA-256 values were checked in the Windows manifest workflow.
- Lighter performs local file compression and conversion across images, video, audio, PDFs, Office documents, archives, and other file formats. Its GUI conversion workflows were not exhaustively exercised by the package tests.

## Soranix 1.0.348 — MSI payload extraction

- The manifest uses the official `Soranix-1.0.348.msi` and publisher release digest. Scoop extracts the MSI payload into its managed app folder using the actual `Programs\\Soranix` subdirectory; the vendor MSI is not executed.
- The manifest creates the upstream `portable.txt` marker, persists the `data` directory, and creates a Start Menu shortcut for `Soranix.exe`. Checkver follows GitHub releases and autoupdate reads the asset digest from the GitHub API.
- The dedicated Windows manifest test verifies MSI extraction, the executable path, shortcut target, persisted directory, and uninstall behavior in [run 49539352275](https://github.com/kiro5678/kirobucket/actions/runs/49539352275). Streaming-service login, audio playback, network libraries, and interactive features were not tested.

## Iris 0.9.14 — Inno Setup payload extraction

- The manifest pins official x64 and ARM64 Inno Setup assets and their GitHub-published SHA-256 digests. Scoop's `innosetup: true` extracts the application payload without running the vendor installer or its setup tasks.
- The shortcut targets `iris.exe`. The Windows build is beta; AI models are downloaded separately to `%LOCALAPPDATA%\\Iris\\models` and are not included in the Scoop package.
- Manifest formatting, release hashes, extraction paths, and shortcuts passed the dedicated Windows workflow [run 49539352275](https://github.com/kiro5678/kirobucket/actions/runs/49539352275). AI model downloads and live text editing were not exercised.

## TailRemote 2.1.0 — official portable ZIP

- The manifest uses the official Windows x64 ZIP and its published SHA-256. The real archive root is `TailRemote`, so the manifest sets `extract_dir: TailRemote`; its shortcut targets `TailRemote.exe`.
- Archive integrity and the executable/shortcut paths passed the Windows tests [run 49539352275](https://github.com/kiro5678/kirobucket/actions/runs/49539352275) and [run 49539352401](https://github.com/kiro5678/kirobucket/actions/runs/49539352401). Remote sessions, Tailscale connectivity, browser clients, and virtual-display integration were not tested.

## Existing Shob manifest updated to 0.0.12

- Updated the existing manifest from 0.0.10 to 0.0.12 instead of creating another entry. The updated package provides official Windows x64 and ARM64 ZIPs, per-architecture extraction directories, and GitHub release SHA-256 values.
- Scoop formatting, asset integrity, and package extraction were checked by [run 49539352287](https://github.com/kiro5678/kirobucket/actions/runs/49539352287), [run 49539352323](https://github.com/kiro5678/kirobucket/actions/runs/49539352323), and [run 49539352401](https://github.com/kiro5678/kirobucket/actions/runs/49539352401). Coding-agent integrations and terminal interaction were not exhaustively tested.

## Roomy 0.1.8 — publisher's portable executable

- Replaced the setup-based package with the publisher's `Roomy-portable.exe` and its release SHA-256. The manifest launches the portable binary directly rather than running the per-user Setup.
- Roomy's .NET single-file bundle extraction is redirected to `$persist_dir\\.net` using `DOTNET_BUNDLE_EXTRACT_BASE_DIR`, keeping the runtime cache under Scoop persistence instead of the normal temporary extraction folder.
- The dedicated Windows workflow verified Scoop install, launch, .NET bundle persistence, uninstall, and retention of the persistent runtime directory in [Roomy Scoop portable test run 49539352229](https://github.com/kiro5678/kirobucket/actions/runs/49539352229). This does not claim exhaustive testing of every cleanup target or optional background reminder.

## Existing entries retained and candidates not advanced

- [RustGrid](https://github.com/kiro5678/kirobucket/blob/master/bucket/rustgrid.json) remains at 0.1.24 because it already matches the current upstream version. [Bloatynosy](https://github.com/kiro5678/kirobucket/blob/master/bucket/bloatynosy.json) was also retained because its existing manifest already matches the current release.
- [Orbit](https://github.com/kiro5678/kirobucket/blob/master/bucket/orbit.json) was not advanced to upstream 1.0.1: its Windows Setup targets `%LOCALAPPDATA%\\Programs\\Orbit RS`, creates per-user uninstall and Start Menu integration, and may install WebView2 outside Scoop. No verified portable archive or Scoop-contained extraction method is available.
- Sonor is a native Windows 11 app but its documented distribution currently points to Microsoft Store and there is no version-pinned standalone release asset with a verifiable digest. Maglev and KaiHatch publish Android APKs only. These decisions are recorded in [unavailable-manifest-candidates.md](unavailable-manifest-candidates.md).

## Previous-head CI evidence

Before synchronizing the PR branch with the concurrent master update, all nine workflows associated with commit `4852f1d64886cad13e2ba0d67e5a019cf2f545ad` completed successfully:

- [Requested portable app manifest tests](https://github.com/kiro5678/kirobucket/actions/runs/49539352275)
- [Test requested portable Scoop manifests](https://github.com/kiro5678/kirobucket/actions/runs/49539352323)
- [Six Apps Scoop Validation](https://github.com/kiro5678/kirobucket/actions/runs/49539352287)
- [Roomy Scoop portable test](https://github.com/kiro5678/kirobucket/actions/runs/49539352229)
- [Validate manifest archives](https://github.com/kiro5678/kirobucket/actions/runs/49539352401)
- [Scoop Autoupdate Validation](https://github.com/kiro5678/kirobucket/actions/runs/49539352437)
- [Validate GitHub Actions Workflows](https://github.com/kiro5678/kirobucket/actions/runs/49539352246)
- [Lint Pull Request](https://github.com/kiro5678/kirobucket/actions/runs/49539352219)
- [Pull Requests workflow](https://github.com/kiro5678/kirobucket/actions/runs/49539352307)

These previous-head results are evidence for that commit only. The branch was subsequently rebased onto the newer master head, so its current pull-request checks must be evaluated separately. Tests cover pinned hashes, Scoop manifest formatting, archive extraction, expected paths, shortcuts, and the tested persistence/uninstall flows; they do not constitute exhaustive interactive GUI testing of every application.
