# Cross-platform apps and release packages

**Reviewed:** 2026-12-30

This note records the official non-Windows packages for projects that also have Windows Scoop manifests. The Scoop manifests in `kirobucket` install only the Windows packages listed below; they do not install or manage Linux/macOS packages.

## Velo

- **Upstream:** [Ruchin-Audichya/velo](https://github.com/Ruchin-Audichya/velo)
- **Reviewed release:** [v1.7.2](https://github.com/Ruchin-Audichya/velo/releases/tag/v1.7.2), published 2026-12-23.
- **Windows Scoop package:** `Velo-1.7.2-x64-portable.zip` — [download](https://github.com/Ruchin-Audichya/velo/releases/download/v1.7.2/Velo-1.7.2-x64-portable.zip), SHA-256 `16db325593c25ce3859dfe0dbc66a7bfd4e0968d6d6c2a1ee05562ead3f618ae`.
- **Linux packages:** [Ubuntu/Debian DEB](https://github.com/Ruchin-Audichya/velo/releases/download/v1.7.2/velo_1.7.2_amd64.deb), [Fedora RPM](https://github.com/Ruchin-Audichya/velo/releases/download/v1.7.2/velo-1.7.2-1.x86_64.rpm), and [Arch Linux package](https://github.com/Ruchin-Audichya/velo/releases/download/v1.7.2/velo-1.7.2-1-x86_64.pkg.tar.zst). The release also provides a [generic Linux x86_64 tarball](https://github.com/Ruchin-Audichya/velo/releases/download/v1.7.2/velo-1.7.2-linux-x86_64.tar.gz).
- **macOS package:** [Apple Silicon DMG](https://github.com/Ruchin-Audichya/velo/releases/download/v1.7.2/Velo-1.7.2-macos-arm64.dmg) and [ZIP](https://github.com/Ruchin-Audichya/velo/releases/download/v1.7.2/Velo-1.7.2-macos-arm64.zip). Upstream documents macOS 12+ on Apple Silicon.
- **Decision:** only the Windows x64 portable ZIP belongs in the Windows Scoop bucket. Linux package managers and macOS installation remain upstream-managed.

## Bowser's Image Viewer

- **Upstream:** [Bowserinator/bowsers-image-viewer](https://github.com/Bowserinator/bowsers-image-viewer)
- **Reviewed release:** [v1.0.13](https://github.com/Bowserinator/bowsers-image-viewer/releases/tag/v1.0.13), published 2026-12-20.
- **Windows Scoop package:** `bowsers_image_viewer_standalone_win64_1.0.13.zip` — [download](https://github.com/Bowserinator/bowsers-image-viewer/releases/download/v1.0.13/bowsers_image_viewer_standalone_win64_1.0.13.zip), SHA-256 `ec1204aaac9e3f64e107a86b66f9a11af4fa3f3c4319fa310d7e4d7ee694b325`.
- **Linux packages:** [Debian/Ubuntu DEB](https://github.com/Bowserinator/bowsers-image-viewer/releases/download/v1.0.13/bowsers-image-viewer_1.0.13_amd64.deb), [Fedora RPM](https://github.com/Bowserinator/bowsers-image-viewer/releases/download/v1.0.13/bowsers-image-viewer-1.0.13-1.x86_64.rpm), and [Flatpak package](https://github.com/Bowserinator/bowsers-image-viewer/releases/download/v1.0.13/bowsers_image_viewer-1.0.13.flatpak).
- **Decision:** the Windows manifest uses the upstream standalone Windows ZIP. The Linux DEB/RPM/Flatpak files are separate distributions and are not consumed by Scoop.

## Biscuit

- **Upstream:** [agata/dl.biscuit](https://github.com/agata/dl.biscuit)
- **Reviewed release:** [2.2.15](https://github.com/agata/dl.biscuit/releases/tag/2.2.15), published 2026-12-17.
- **Windows Scoop package:** `Biscuit-2.2.15-setup.exe` — [download](https://github.com/agata/dl.biscuit/releases/download/2.2.15/Biscuit-2.2.15-setup.exe), SHA-256 `11bb8edddb63b4ee8b57fc1e18137cf9b652f0ee747ae87368d3c1afe7823f56`.
- **Linux package:** [AppImage](https://github.com/agata/dl.biscuit/releases/download/2.2.15/Biscuit-2.2.15.AppImage).
- **macOS packages:** [Intel DMG](https://github.com/agata/dl.biscuit/releases/download/2.2.15/Biscuit-2.2.15.dmg), [Apple Silicon DMG](https://github.com/agata/dl.biscuit/releases/download/2.2.15/Biscuit-2.2.15-arm64.dmg), [Intel ZIP](https://github.com/agata/dl.biscuit/releases/download/2.2.15/Biscuit-2.2.15-mac.zip), and [Apple Silicon ZIP](https://github.com/agata/dl.biscuit/releases/download/2.2.15/Biscuit-2.2.15-arm64-mac.zip).
- **Decision:** the existing Windows manifest uses the Windows setup payload; Linux and macOS packages remain upstream-managed.

## NAPS2

- **Upstream:** [cyanfish/naps2](https://github.com/cyanfish/naps2)
- **Reviewed release:** [v8.6.1](https://github.com/cyanfish/naps2/releases/tag/v8.6.1), published 2026-11-19.
- **Windows Scoop package:** `naps2-8.6.1-win-x64.zip` — [download](https://github.com/cyanfish/naps2/releases/download/v8.6.1/naps2-8.6.1-win-x64.zip), SHA-256 `62edd2b2a833dc097a0c8395de37757702ed19be2ade95921749a804a68927ae`.
- **Linux packages:** x64 and ARM64 DEB, RPM, and Flatpak assets are published on the same release.
- **macOS packages:** x64, ARM64, and universal PKG installers are published on the same release.
- **Decision:** the Windows manifest uses only the portable Windows x64 ZIP. Linux and macOS packages are separate distributions and remain upstream-managed.

## Projects without a Windows Scoop package

These projects were part of the 2026-12-26 review request but do not provide a supported Windows desktop package.

### Scrollio

- **Upstream:** [Scorpio3310/scrollio](https://github.com/Scorpio3310/scrollio)
- **Latest release checked:** [v1.2.2](https://github.com/Scorpio3310/scrollio/releases/tag/v1.2.2), published 2026-12-24; the release contains a macOS DMG only.
- **Decision:** macOS-only mouse scrolling utility. No Windows Scoop manifest.

### Tachyhand

- **Upstream:** [garv-seth/tachyhand](https://github.com/garv-seth/tachyhand)
- **Latest release checked:** [v0.6.0](https://github.com/garv-seth/tachyhand/releases/tag/v0.6.0), published 2026-12-17; release assets are a Python wheel, source archive, and demo video, with no Windows desktop executable.
- **Decision:** macOS-focused, local voice-control project. No Windows Scoop manifest.

### impossible-os

- **Upstream:** [rizonesoft/impossible-os](https://github.com/rizonesoft/impossible-os)
- **Project type:** independent 64-bit x86-64 operating system built from scratch, not a Windows application.
- **Decision:** outside the scope of the Windows Scoop bucket.


## Vuoom

- **Upstream:** [Razee4315/Vuoom](https://github.com/Razee4315/Vuoom)
- **Reviewed release:** [v2.9.0](https://github.com/Razee4315/Vuoom/releases/tag/v2.9.0), published 2026-12-23.
- **Windows Scoop package:** [Windows x64 MSI](https://github.com/Razee4315/Vuoom/releases/download/v2.9.0/Vuoom_2.9.0_x64_en-US.msi), SHA-256 `b358733662027e06776410ed13dd1dcdfb85f55122f3bb679f1549725cfa6027`. The extracted application executable is `PFiles/Vuoom/vuoom.exe`.
- **macOS packages:** [Apple Silicon DMG](https://github.com/Razee4315/Vuoom/releases/download/v2.9.0/Vuoom_2.9.0_aarch64.dmg), SHA-256 `b26ac48b2da407ca57fb2fd51062e3fe3f434f8409b1888dcfaf4d616e604aa1`; [Apple Silicon updater archive](https://github.com/Razee4315/Vuoom/releases/download/v2.9.0/Vuoom_2.9.0_aarch64.app.tar.gz), SHA-256 `bf9bea7a8f1ee4f4b0043a2839f739d56fa9710157ea8cef4fe562742b91ce7c`. Upstream lists macOS 14 or later on Apple Silicon.
- **Decision:** Scoop uses the Windows x64 MSI payload only. macOS users should use the upstream DMG or updater archive; Scoop does not manage those files.

## Scope

This page documents upstream platform availability and package selection only. It does not imply that non-Windows packages were installed or runtime-tested by the Windows Scoop workflows.


## Requested projects reviewed on 2026-12-30

### Paperbat

- **Upstream:** [TargetZero1/paperbat](https://github.com/TargetZero1/paperbat)
- **Reviewed release:** [v1.1.7](https://github.com/TargetZero1/paperbat/releases/tag/v1.1.7), published 2026-12-28.
- **Windows Scoop package:** the upstream bucket manifest uses `Paperbat-Portable.exe` and `paperbat-cli.exe`; the copied manifest keeps both.
- **Linux packages:** [AppImage](https://github.com/TargetZero1/paperbat/releases/download/v1.1.7/Paperbat_1.1.7_amd64.AppImage) and [DEB](https://github.com/TargetZero1/paperbat/releases/download/v1.1.7/Paperbat_1.1.7_amd64.deb).

### Odysync

- **Upstream:** [SenseiIssei/Odysync](https://github.com/SenseiIssei/Odysync)
- **Reviewed release:** [v3.7.0](https://github.com/SenseiIssei/Odysync/releases/tag/v3.7.0), published 2026-12-29.
- **Windows Scoop package:** CLI-only `odysync-windows-x86_64.zip`. The desktop NSIS installer is a separate per-machine package with a WebView2 bootstrapper, so it is not used by the Scoop manifest.
- **Linux packages:** [tar.gz](https://github.com/SenseiIssei/Odysync/releases/download/v3.7.0/odysync-linux-x86_64.tar.gz), [DEB](https://github.com/SenseiIssei/Odysync/releases/download/v3.7.0/Odysync_3.7.0_amd64.deb), [RPM](https://github.com/SenseiIssei/Odysync/releases/download/v3.7.0/Odysync-3.7.0-1.x86_64.rpm), and [AppImage](https://github.com/SenseiIssei/Odysync/releases/download/v3.7.0/Odysync_3.7.0_amd64.AppImage).
- **macOS packages:** [Apple Silicon DMG](https://github.com/SenseiIssei/Odysync/releases/download/v3.7.0/Odysync_3.7.0_aarch64.dmg), [ARM64 tar.gz](https://github.com/SenseiIssei/Odysync/releases/download/v3.7.0/odysync-macos-arm64.tar.gz), and [Intel tar.gz](https://github.com/SenseiIssei/Odysync/releases/download/v3.7.0/odysync-macos-x86_64.tar.gz).

### RustRemote

- **Upstream:** [ahmtozdmr/rustremote](https://github.com/ahmtozdmr/rustremote)
- **Reviewed release:** [0.3.5](https://github.com/ahmtozdmr/rustremote/releases/tag/0.3.5), published 2026-12-27.
- **Windows Scoop package:** [portable ZIP](https://github.com/ahmtozdmr/rustremote/releases/download/0.3.5/RustRemote-Portable-0.3.5-x64.zip).
- **Linux package:** Ubuntu beta `RustRemote_0.3.5_amd64.deb`; upstream README limits the beta to Ubuntu 22.04 and 24.04.

### Torto

- **Upstream:** [TortoTech/torto](https://github.com/TortoTech/torto)
- **Reviewed release:** [v0.12.0](https://github.com/TortoTech/torto/releases/tag/v0.12.0), published 2026-12-26.
- **Windows Scoop package:** [portable ZIP](https://github.com/TortoTech/torto/releases/download/v0.12.0/Torto-0.12.0-windows-x86_64-portable.zip); the portable profile and reading data remain in its `Data` directory.
- **Linux packages:** amd64 and ARM64 [AppImage](https://github.com/TortoTech/torto/releases/download/v0.12.0/Torto-0.12.0-linux-amd64.AppImage), DEB, Flatpak, RPM, and tar.gz.
- **macOS packages:** Intel and Apple Silicon DMG and ZIP.
- **Android packages:** [ARM64 APK](https://github.com/TortoTech/torto/releases/download/v0.12.0/Torto-0.12.0-android-arm64-v8a.apk) and x86_64 APK. The project also documents iOS/iPadOS distribution through App Store and TestFlight.

### BloodLust

- **Upstream:** [yappologistic/BloodLust](https://github.com/yappologistic/BloodLust)
- **Reviewed release:** [v1.0.0](https://github.com/yappologistic/BloodLust/releases/tag/v1.0.0), published 2026-12-28.
- **Windows Scoop package:** [portable ZIP](https://github.com/yappologistic/BloodLust/releases/download/v1.0.0/BloodLust_1.0.0_x64-portable.zip).
- **Linux packages:** amd64 and ARM64 DEB/RPM/tar.gz, plus [amd64 AppImage](https://github.com/yappologistic/BloodLust/releases/download/v1.0.0/BloodLust_1.0.0_amd64.AppImage).
- **macOS package:** [Apple Silicon DMG](https://github.com/yappologistic/BloodLust/releases/download/v1.0.0/BloodLust_1.0.0_aarch64.dmg).

### Flowy

- **Upstream:** [alperensu/flowy](https://github.com/alperensu/flowy)
- **Reviewed release:** [v0.5.11](https://github.com/alperensu/flowy/releases/tag/v0.5.11), published 2026-12-28.
- **Windows Scoop package:** [portable ZIP](https://github.com/alperensu/flowy/releases/download/v0.5.11/Flowy_0.5.11_x64-portable.zip).
- **Android packages:** [ARM64 APK](https://github.com/alperensu/flowy/releases/download/v0.5.11/flowy-0.5.11-arm64-v8a.apk) and [x86_64 APK](https://github.com/alperensu/flowy/releases/download/v0.5.11/flowy-0.5.11-x86_64.apk).

### GleamOS

- **Upstream:** [Spidermonkey1234/gleam-os](https://github.com/Spidermonkey1234/gleam-os)
- **Reviewed release:** [v1.2.7](https://github.com/Spidermonkey1234/gleam-os/releases/tag/v1.2.7), published 2026-12-29.
- **Package:** Linux installation ISO only; this is an operating-system image rather than a Windows application, so it is not a Scoop candidate.

### monochrome-cli

- **Upstream:** [boldbug1/monochrome-cli](https://github.com/boldbug1/monochrome-cli)
- **Reviewed source:** the repository README documents Windows, macOS and Linux and requires Go 1.26+. It has no published Windows release asset. Its Windows setup script installs Go, mpv.net and FFmpeg through winget before building the CLI, so a reproducible standalone Scoop package was not established in this review.
