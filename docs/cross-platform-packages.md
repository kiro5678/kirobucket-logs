# Cross-platform apps and release packages

**Reviewed:** 2027-01-02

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

## Flick

- **Upstream:** [MohtashamMurshid/flick](https://github.com/MohtashamMurshid/flick)
- **Reviewed release:** [v0.1.4](https://github.com/MohtashamMurshid/flick/releases/tag/v0.1.4), published 2026-12-10.
- **Windows Scoop package:** [Flick-Windows-x86_64.zip](https://github.com/MohtashamMurshid/flick/releases/download/v0.1.4/Flick-Windows-x86_64.zip), SHA-256 `a7647f07ed15400edadc26b0fb80513833a297c63e183784d3a564d4a2266c94`. The ZIP extracts into a top-level `Flick` directory.
- **Linux packages:** [Debian/Ubuntu DEB](https://github.com/MohtashamMurshid/flick/releases/download/v0.1.4/Flick-Linux-amd64.deb), [Fedora RPM](https://github.com/MohtashamMurshid/flick/releases/download/v0.1.4/Flick-Linux-x86_64.rpm), and [generic Linux x86_64 tarball](https://github.com/MohtashamMurshid/flick/releases/download/v0.1.4/Flick-Linux-x86_64.tar.gz).
- **macOS package:** [Apple Silicon DMG](https://github.com/MohtashamMurshid/flick/releases/download/v0.1.4/Flick-macOS-arm64.dmg).
- **Decision:** Scoop manages only the Windows ZIP; Linux and macOS users should use the matching upstream packages.

## BitChord for PC

- **Upstream:** [TeamBitChord/BitChord-PC](https://github.com/TeamBitChord/BitChord-PC)
- **Reviewed release:** [v1.12](https://github.com/TeamBitChord/BitChord-PC/releases/tag/v1.12), published 2026-12-22.
- **Windows Scoop package:** [BitChord-1.12.0-win-x64.exe](https://github.com/TeamBitChord/BitChord-PC/releases/download/v1.12/BitChord-1.12.0-win-x64.exe), SHA-256 `eece2d3b715f490b767e125ccf84530a9b634d1f816d030a09e8009f657082a6`. Scoop extracts the NSIS container and its embedded `app-64.7z` payload into the Scoop application directory.
- **Linux packages:** [DEB](https://github.com/TeamBitChord/BitChord-PC/releases/download/v1.12/BitChord-1.12.0-linux-amd64.deb) and [x86_64 AppImage](https://github.com/TeamBitChord/BitChord-PC/releases/download/v1.12/BitChord-1.12.0-linux-x86_64.AppImage).
- **macOS packages:** [Apple Silicon DMG](https://github.com/TeamBitChord/BitChord-PC/releases/download/v1.12/BitChord-1.12.0-mac-arm64.dmg) and [Intel DMG](https://github.com/TeamBitChord/BitChord-PC/releases/download/v1.12/BitChord-1.12.0-mac-x64.dmg).
- **Decision:** Scoop manages only the Windows x64 package. Linux and macOS distributions remain upstream-managed.

## RustCord

- **Upstream:** [VRonGitHub/RustCord](https://github.com/VRonGitHub/RustCord)
- **Reviewed release:** [v0.4.67](https://github.com/VRonGitHub/RustCord/releases/tag/v0.4.67), published 2026-12-31.
- **Windows Scoop package:** [RustCordSetup-0.4.67.exe](https://github.com/VRonGitHub/RustCord/releases/download/v0.4.67/RustCordSetup-0.4.67.exe), SHA-256 `7984abb4959de15d52b02e2487d8a896eec501bd9e8197f877ed0ec916b394e0`.
- **Linux packages:** [x86_64 AppImage](https://github.com/VRonGitHub/RustCord/releases/download/v0.4.67/RustCord-0.4.67-linux-x86_64.AppImage), [ARM64 AppImage](https://github.com/VRonGitHub/RustCord/releases/download/v0.4.67/RustCord-0.4.67-linux-aarch64.AppImage), and architecture-specific [x86_64 tarball](https://github.com/VRonGitHub/RustCord/releases/download/v0.4.67/RustCord-0.4.67-linux-x86_64.tar.gz) and [ARM64 tarball](https://github.com/VRonGitHub/RustCord/releases/download/v0.4.67/RustCord-0.4.67-linux-aarch64.tar.gz).
- **macOS package:** [universal DMG](https://github.com/VRonGitHub/RustCord/releases/download/v0.4.67/RustCord-0.4.67-macos-universal.dmg).
- **Decision:** Scoop manages the Windows installer payload. Linux and macOS users should use their matching upstream packages.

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

These projects do not currently provide a supported Windows desktop package suitable for a Scoop manifest.

### LunaLingo (formerly Luna Translator)

- **Upstream:** [VUILabsAI/Luna-Translator](https://github.com/VUILabsAI/Luna-Translator)
- **Latest release checked:** [v0.3.4](https://github.com/VUILabsAI/Luna-Translator/releases/tag/v0.3.4), published 2026-12-16.
- **Windows source support:** the repository contains a native Windows Rust/Win32/Direct2D client. Its [client-builds workflow](https://github.com/VUILabsAI/Luna-Translator/blob/main/.github/workflows/client-builds.yml) defines a Windows build that packages `Luna-Translator-Community-Windows-v0.3.4-x86_64.zip`.
- **Release check:** the public v0.3.4 release does not currently include that Windows ZIP. The generic `Luna-Translator-v0.3.4.zip` archive has not been verified as a ready-to-run Windows desktop package.
- **Decision:** no Scoop manifest yet. Do not treat the generic source archive as a Windows installer. The hosted Web client runs in a Windows browser but is not a local desktop bundle; recheck when the Windows client ZIP is published.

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

## Cajonera

- **Upstream:** [javicordero/cajonera](https://github.com/javicordero/cajonera)
- **Reviewed release:** [v0.8.0](https://github.com/javicordero/cajonera/releases/tag/v0.8.0), published 2026-12-29.
- **Windows Scoop package:** [portable ZIP](https://github.com/javicordero/cajonera/releases/download/v0.8.0/Cajonera-0.8.0-x64-portable.zip), SHA-256 `3b36a60dc891e016d061b767d4d40e634b8531a28172bc390a6bd6f6a1c599f6`. The archive contains `cajonera.exe` and a `portable.txt` marker; its `data/` directory is persisted by Scoop.
- **Linux packages:** [x86_64 AppImage](https://github.com/javicordero/cajonera/releases/download/v0.8.0/Cajonera-0.8.0-x86_64.AppImage), [DEB](https://github.com/javicordero/cajonera/releases/download/v0.8.0/cajonera_0.8.0-1_amd64.deb), [RPM](https://github.com/javicordero/cajonera/releases/download/v0.8.0/cajonera-0.8.0-1.x86_64.rpm), and [tar.gz](https://github.com/javicordero/cajonera/releases/download/v0.8.0/Cajonera-0.8.0-x86_64.tar.gz).
- **macOS packages:** [Apple Silicon ZIP](https://github.com/javicordero/cajonera/releases/download/v0.8.0/Cajonera-0.8.0-macos-arm64.zip) and [Intel ZIP](https://github.com/javicordero/cajonera/releases/download/v0.8.0/Cajonera-0.8.0-macos-x86_64.zip).

## Constly

- **Upstream:** [RunTheWall/constly-app](https://github.com/RunTheWall/constly-app)
- **Reviewed release:** [v4.23.1](https://github.com/RunTheWall/constly-app/releases/tag/v4.23.1), published 2026-12-29.
- **Windows Scoop package:** [NSIS setup](https://github.com/RunTheWall/constly-app/releases/download/v4.23.1/Constly_4.23.1_x64-setup.exe), SHA-256 `9ed516674591085e813954cb6be88b6ee3cf8aa188778fd1eeb02604e5e168d7`. Microsoft's WinGet manifest identifies the package as a Nullsoft installer in user scope.
- **Linux and macOS packages:** the official [download page](https://constly.com/download) provides Windows, Linux DEB/RPM/tarball and macOS DMG distributions.

## Tabletist

- **Upstream:** [igor-alexandrov/tabletist](https://github.com/igor-alexandrov/tabletist)
- **Reviewed release:** [v0.11.2](https://github.com/igor-alexandrov/tabletist/releases/tag/v0.11.2), published 2026-12-27.
- **Windows Scoop packages:** [x64 portable ZIP](https://github.com/igor-alexandrov/tabletist/releases/download/v0.11.2/tabletist-v0.11.2-x86_64-pc-windows-msvc.zip), SHA-256 `9bea265c663429d3da42507c7ac620681590d3aef00d8ceb3d387c0ca189aeb4`; [ARM64 portable ZIP](https://github.com/igor-alexandrov/tabletist/releases/download/v0.11.2/tabletist-v0.11.2-aarch64-pc-windows-msvc.zip), SHA-256 `e0eda0caaaa27e536b85feed63b4835b73c5d1b234adc8f6df12b5b287634861`.
- **Linux packages:** [x86_64 AppImage](https://github.com/igor-alexandrov/tabletist/releases/download/v0.11.2/tabletist-0.11.2-x86_64.AppImage), [ARM64 AppImage](https://github.com/igor-alexandrov/tabletist/releases/download/v0.11.2/tabletist-0.11.2-aarch64.AppImage), and architecture-specific tarballs.
- **macOS package:** [universal DMG](https://github.com/igor-alexandrov/tabletist/releases/download/v0.11.2/tabletist-v0.11.2-macos-universal.dmg).

## VeinExplorer

- **Upstream:** [davidsmorais/vein](https://github.com/davidsmorais/vein)
- **Reviewed release:** [0.4.1](https://github.com/davidsmorais/vein/releases/tag/0.4.1), published 2026-12-29.
- **Windows Scoop package:** [standalone VeinExplorer.exe](https://github.com/davidsmorais/vein/releases/download/0.4.1/VeinExplorer.exe), SHA-256 `bd6df215b5927a970bef281651dca98b30aeed74f8d24b692b94417282da2b75`.
- **Linux packages:** published under the name **Omavein**: [x86_64 AppImage](https://github.com/davidsmorais/vein/releases/download/0.4.1/Omavein-0.4.1-x86_64.AppImage), [tar.gz](https://github.com/davidsmorais/vein/releases/download/0.4.1/omavein-0.4.1-linux-x86_64.tar.gz), standalone binary, and the `vein-bin` AUR package.

## BridgerDroid

- **Upstream:** [SenseGamein1/BridgerDroid](https://github.com/SenseGamein1/BridgerDroid)
- **Reviewed release:** [v3.7.0](https://github.com/SenseGamein1/BridgerDroid/releases/tag/v3.7.0), published 2026-12-29.
- **Windows Scoop package:** [NSIS setup](https://github.com/SenseGamein1/BridgerDroid/releases/download/v3.7.0/BridgerDroid_3.7.0_x64-setup.exe), SHA-256 `0b691fefa7373437eeb572336d89ad08a942f6b56981e13a929e5c35f6551fed`.
- **Android packages:** [full APK](https://github.com/SenseGamein1/BridgerDroid/releases/download/v3.7.0/BridgerDroid-v3.7.0-full.apk) and [standard APK](https://github.com/SenseGamein1/BridgerDroid/releases/download/v3.7.0/BridgerDroid-v3.7.0-standard.apk).
- **Linux packages:** [amd64 AppImage](https://github.com/SenseGamein1/BridgerDroid/releases/download/v3.7.0/BridgerDroid_3.7.0_amd64.AppImage) and [amd64 DEB](https://github.com/SenseGamein1/BridgerDroid/releases/download/v3.7.0/BridgerDroid_3.7.0_amd64.deb).
- **macOS package:** [Apple Silicon DMG](https://github.com/SenseGamein1/BridgerDroid/releases/download/v3.7.0/BridgerDroid_3.7.0_aarch64.dmg).



## Additional projects reviewed on 2026-12-31

### MorphKit

- **Upstream:** [ManuelShevin99/morphkit](https://github.com/ManuelShevin99/morphkit)
- **Reviewed release:** [v1.5.2](https://github.com/ManuelShevin99/morphkit/releases/tag/v1.5.2), published 2026-12-25.
- **Windows Scoop package:** `MorphKit-1.5.2-Windows.zip`, selected instead of the NSIS Setup EXE for an extraction-based install.
- **macOS packages:** [Apple Silicon DMG](https://github.com/ManuelShevin99/morphkit/releases/download/v1.5.2/MorphKit-1.5.2-Mac-arm64.dmg) and [Intel DMG](https://github.com/ManuelShevin99/morphkit/releases/download/v1.5.2/MorphKit-1.5.2-Mac-x64.dmg).
- **Decision:** Scoop manages only the Windows ZIP. macOS users should use the upstream DMGs.

### Sorta

- **Upstream:** [electr1fy0/sorta](https://github.com/electr1fy0/sorta)
- **Reviewed release:** [v0.21.0](https://github.com/electr1fy0/sorta/releases/tag/v0.21.0), published 2026-12-26.
- **Windows Scoop package:** `sorta-app-windows-x86_64.zip`, the desktop application bundle. The separate `sorta_Windows_x86_64.zip` contains the CLI only and is not used as the desktop app package.
- **Linux packages:** [x86_64 AppImage](https://github.com/electr1fy0/sorta/releases/download/v0.21.0/sorta-app-linux-x86_64.AppImage) and [ARM64 AppImage](https://github.com/electr1fy0/sorta/releases/download/v0.21.0/sorta-app-linux-aarch64.AppImage).
- **macOS packages:** [Intel DMG](https://github.com/electr1fy0/sorta/releases/download/v0.21.0/sorta-app-macos-x86_64.dmg) and [Apple Silicon DMG](https://github.com/electr1fy0/sorta/releases/download/v0.21.0/sorta-app-macos-aarch64.dmg).
- **Decision:** the Windows Scoop manifest uses the desktop ZIP and exposes the bundled `sorta.exe` CLI shim. Linux/macOS users should use the matching upstream package.

### Quarkdown

- **Upstream:** [iamgio/quarkdown](https://github.com/iamgio/quarkdown)
- **Reviewed release:** [v2.8.0](https://github.com/iamgio/quarkdown/releases/tag/v2.8.0), published 2026-11-26.
- **Windows Scoop package:** `quarkdown-windows-x64.zip`, copied from the upstream [quarkdown-labs/scoop-quarkdown](https://github.com/quarkdown-labs/scoop-quarkdown) bucket and extended with `checkver` and `autoupdate`.
- **Linux packages:** [x64 ZIP](https://github.com/iamgio/quarkdown/releases/download/v2.8.0/quarkdown-linux-x64.zip) and [ARM64 ZIP](https://github.com/iamgio/quarkdown/releases/download/v2.8.0/quarkdown-linux-aarch64.zip).
- **macOS packages:** [x64 ZIP](https://github.com/iamgio/quarkdown/releases/download/v2.8.0/quarkdown-macos-x64.zip) and [Apple Silicon ZIP](https://github.com/iamgio/quarkdown/releases/download/v2.8.0/quarkdown-macos-aarch64.zip).
- **Decision:** Scoop manages only the Windows archive; other platforms use their matching upstream ZIP.

### LaunchNow (macOS)

- **Upstream:** [AndreaKevinGuo/LaunchNow](https://github.com/AndreaKevinGuo/LaunchNow)
- **Reviewed release:** [v2.0.1](https://github.com/AndreaKevinGuo/LaunchNow/releases/tag/v2.0.1), published 2026-12-29; the project is built for macOS and its release does not provide a Windows application.
- **Decision:** no Windows Scoop manifest. The separate [LaunchNow for Windows](https://github.com/AndreaKevinGuo/LaunchNow-for-Windows) project has its own Windows manifest.

### Muse OS

- **Upstream:** [fuzionix/muse-os](https://github.com/fuzionix/muse-os)
- **Project type:** a specification/build guide for a desktop-style Muse Space rendered as a web page inside a Muse environment. The README explicitly states that it is not a real operating system and is built once per Muse rather than distributed as a conventional desktop installer.
- **Decision:** no Windows Scoop manifest or Windows application package.


## Kiro Taskbar

- **Upstream:** [fruyorsan/Kiro](https://github.com/fruyorsan/Kiro)
- **Reviewed release:** [v1.20.49](https://github.com/fruyorsan/Kiro/releases/tag/v1.20.49), published 2026-12-30.
- **Windows Scoop package:** [portable ZIP](https://github.com/fruyorsan/Kiro/releases/download/v1.20.49/kiro-1.20.49-portable-windows-x64.zip), SHA-256 `d7e22325fe9dd1fdf371fa9bd2b469b961361dd04ef265b9ee2648883d30d16c`.
- **Linux packages:** [AppImage](https://github.com/fruyorsan/Kiro/releases/download/v1.20.49/Kiro_1.20.49_amd64.AppImage) and [DEB](https://github.com/fruyorsan/Kiro/releases/download/v1.20.49/Kiro_1.20.49_amd64.deb).
- **Decision:** the Scoop manifest uses only the official Windows portable ZIP and manages updates through Scoop. Linux users should use the matching upstream AppImage or DEB.

## txtCaster

- **Upstream:** [torkiv-labs/txtcaster-releases](https://github.com/torkiv-labs/txtcaster-releases)
- **Reviewed release:** [v1.0.5](https://github.com/torkiv-labs/txtcaster-releases/releases/tag/v1.0.5), published 2026-12-11. The releases repository contains no source code; upstream describes txtCaster as proprietary.
- **Windows Scoop package:** [NSIS setup](https://github.com/torkiv-labs/txtcaster-releases/releases/download/v1.0.5/txtCaster-setup-x64.exe), SHA-256 `5a48755a9beedd5434db4951d806723a67ce45fc1e2a8e8819db54edf46c544f`. The Scoop manifest is Nonportable and supplies silent installation and uninstallation arguments.
- **Linux packages:** [AppImage](https://github.com/torkiv-labs/txtcaster-releases/releases/download/v1.0.5/txtCaster-linux-x64.AppImage), [DEB](https://github.com/torkiv-labs/txtcaster-releases/releases/download/v1.0.5/txtCaster-linux-x64.deb), and [RPM](https://github.com/torkiv-labs/txtcaster-releases/releases/download/v1.0.5/txtCaster-linux-x64.rpm).
- **macOS package:** [Apple Silicon DMG](https://github.com/torkiv-labs/txtcaster-releases/releases/download/v1.0.5/txtCaster-macos-arm64.dmg).
- **Decision:** Scoop manages only the Windows installer. The app's first-run processing-engine download and signed in-app update mechanism remain upstream-managed.

## Requested projects reviewed on 2027-01-01

### Captae

- **Upstream:** [sol1560/Captae](https://github.com/sol1560/Captae)
- **Reviewed release:** [v0.5.0](https://github.com/sol1560/Captae/releases/tag/v0.5.0).
- **Windows Scoop package:** the official `Captae_0.5.0_x64-setup.exe` NSIS payload is verified with the upstream Windows bundle-check script and extracted with 7-Zip. The manifest persists `data` through `CAPTAE_HOME`. The desktop UI still requires the Microsoft Edge WebView2 Runtime outside Scoop, so the package is classified Nonportable despite using extraction rather than running Setup.
- **macOS packages:** Apple Silicon (`_aarch64.dmg`) and Intel (`_x64.dmg`) DMGs; macOS 12.3+.
- **Linux packages:** x86_64 `_amd64.deb` for Ubuntu 22.04+/Debian 12+ and `_amd64.AppImage` for other x86_64 distributions.
- **Decision:** Scoop manages only the Windows x64 payload; Linux and macOS packages remain upstream-managed. Phone apps are not yet released.

### Cleanly

- **Upstream:** [0xCodez/cleanly](https://github.com/0xCodez/cleanly)
- **Reviewed release:** [v0.2.0](https://github.com/0xCodez/cleanly/releases/tag/v0.2.0).
- **Windows Scoop package:** `Cleanly-setup.exe`, installed through its official Electron Builder NSIS setup. The portable Electron payload is deliberately not used by the Scoop manifest.
- **macOS packages:** Apple Silicon `Cleanly-mac-arm64.dmg` and Intel `Cleanly-mac-x64.dmg`.
- **Decision:** Scoop manages the Windows setup only; macOS DMGs remain upstream-managed. No Linux package is published.

### Sculta

- **Upstream:** [wrong-nebula/sculta](https://github.com/wrong-nebula/sculta)
- **Reviewed release:** [v0.6.0](https://github.com/wrong-nebula/sculta/releases/tag/v0.6.0), published 2026-12-28; this release uses the MIT license.
- **Windows Scoop package:** the official native x64 [`sculta-windows-x86_64.zip`](https://github.com/wrong-nebula/sculta/releases/download/v0.6.0/sculta-windows-x86_64.zip), SHA-256 `0467e5962d864999de5ab58f8b05f6f985e385308d80cd35a3e6652e7548efba`. The archive contains `sculta.exe` and `sculta-mcp.exe` at its root; KiroBucket exposes both through Scoop shims and does not require Node.js. Upstream's Windows installer verifies the matching `.sha256` sidecar before extracting these binaries. Existing users of the previous npm-based KiroBucket manifest must run `scoop uninstall sculta` and then `scoop install sculta` once; the upstream version stayed at 0.6.0, so updating the bucket alone does not replace the already-installed payload.
- **Linux packages:** static musl CLI/MCP tarballs for x86_64 and aarch64: `sculta-linux-x86_64-musl.tar.gz` and `sculta-linux-aarch64-musl.tar.gz`.
- **macOS packages:** CLI/MCP tarballs for Apple Silicon and Intel: `sculta-macos-aarch64.tar.gz` and `sculta-macos-x86_64.tar.gz`.
- **Decision:** KiroBucket uses the native Windows x64 CLI/MCP release. Linux and macOS packages remain upstream-managed. The separate HTTP server asset is not included in the CLI/MCP manifest.

### Turbo Reader

- **Upstream:** [t21dev/turbo-reader](https://github.com/t21dev/turbo-reader)
- **Reviewed release:** [v0.40.0](https://github.com/t21dev/turbo-reader/releases/tag/v0.40.0).
- **Windows Scoop package:** the existing portable x64 ZIP. The release includes its `portable` marker, and Scoop persists the `data` directory.
- **macOS packages:** Apple Silicon and Intel DMGs (`_aarch64.dmg` and `_x64.dmg`).
- **Linux packages:** AppImage, DEB, RPM and Flatpak.
- **Decision:** Scoop manages only the Windows portable ZIP; macOS and Linux packages remain upstream-managed.

### Usque

- **Upstream:** [GeorgeXie2333/usque-app](https://github.com/GeorgeXie2333/usque-app)
- **Reviewed release:** [v0.4.1](https://github.com/GeorgeXie2333/usque-app/releases/tag/v0.4.1), published 2026-12-25.
- **Windows Scoop package:** [`bucket/usque-np.json`](https://github.com/kiro5678/kirobucket/blob/master/bucket/usque-np.json) uses the official x64-v2 and ARM64 MSI assets. The manifest is **Nonportable** and requires an elevated Scoop session. The privileged `UsqueAgent` service and application binaries remain under protected `%ProgramFiles%\Usque`; they are not redirected into the user-writable Scoop directory.
- **Installer distinction:** the consumer-facing EXE remains an interactive WiX Burn setup with no documented unattended-install switch. The upstream Windows lifecycle guide separately documents MSI-only administrator deployments and explicitly distinguishes their uninstall path from an EXE-bundle installation. The Scoop manifest follows that MSI-only path and uses the registered vendor `QuietUninstallString` for complete cleanup; it refuses to adopt an existing EXE-bundle or externally managed install.
- **Architecture:** x64 uses the upstream x86-64-v2 build; ARM64 has its own MSI. The x64-v2 CPU requirement applies to the x64 asset.
- **macOS packages:** Apple Silicon and Intel DMGs (macOS 13+).
- **Linux packages:** x86_64 and ARM64 AppImage, DEB and RPM packages.
- **Android packages:** APKs for arm64-v8a, x86_64 and armeabi-v7a, plus a universal APK; Android TV is supported.
- **Decision:** Scoop manages only the Windows MSI deployment. macOS, Linux and Android packages remain upstream-managed.
- **Package-name migration:** existing installations managed under the old Scoop name must be removed with `scoop uninstall usque` before installing the renamed package with `scoop install usque-np`.
### Muelle

- **Upstream:** [crafter-station/Muelle](https://github.com/crafter-station/Muelle)
- **Reviewed release:** [v0.1.60](https://github.com/crafter-station/Muelle/releases/tag/v0.1.60).
- **Windows Scoop package:** the existing per-user NSIS setup.
- **Other platforms:** Linux support is under development; v0.1.60 does not publish a Linux or macOS release package.
- **Decision:** keep the existing Windows-only Scoop manifest; recheck Linux when upstream publishes a supported release.


## BatteryDock

- **Upstream:** [jorjanion/BatteryDock](https://github.com/jorjanion/BatteryDock)
- **Reviewed release:** [v1.5.4](https://github.com/jorjanion/BatteryDock/releases/tag/v1.5.4), published 2026-12-23.
- **Windows Scoop package:** [BatteryDock-Windows-Portable.zip](https://github.com/jorjanion/BatteryDock/releases/download/v1.5.4/BatteryDock-Windows-Portable.zip), SHA-256 `77d63b7234ac163c0a34e20ca04d2e708a13972572120e8d35c20aeb54db7a2f`.
- **macOS package:** [BatteryDock-macOS.dmg](https://github.com/jorjanion/BatteryDock/releases/download/v1.5.4/BatteryDock-macOS.dmg), SHA-256 `b425490b50bf79ecc858076255c8e69da35dd025103d5eae16b2bb4c7a618fe5`.
- **Decision:** Scoop manages the portable Windows ZIP. The macOS DMG remains upstream-managed.

## Native Screen

- **Upstream:** [maitrungduc1410/NativeScreen](https://github.com/maitrungduc1410/NativeScreen)
- **Reviewed release:** [v1.0.18](https://github.com/maitrungduc1410/NativeScreen/releases/tag/v1.0.18), published 2026-12-30.
- **Windows Scoop package:** [NativeScreen-win-Portable.zip](https://github.com/maitrungduc1410/NativeScreen/releases/download/v1.0.18/NativeScreen-win-Portable.zip), SHA-256 `2fd77222ebbe373b8299f9781a90b7d067f286b7c0b925f74dc4493c0a1a7409`.
- **macOS package:** [NativeScreen.dmg](https://github.com/maitrungduc1410/NativeScreen/releases/download/v1.0.18/NativeScreen.dmg), SHA-256 `5550ddbcf59ec97823a1b3a6202c0b36ea5f23cd9f73e17665eaa97fc4824d5b`.
- **Decision:** Scoop manages the portable Windows ZIP. The macOS DMG remains upstream-managed.

## Endstate engine CLI (separate from the desktop GUI)

- **Upstream:** [substrate-systems/endstate](https://github.com/substrate-systems/endstate)
- **Reviewed release:** [v2.45.1](https://github.com/substrate-systems/endstate/releases/tag/v2.45.1), published 2027-01-01.
- **Windows Scoop package:** [endstate.exe](https://github.com/substrate-systems/endstate/releases/download/v2.45.1/endstate.exe), SHA-256 `67f778f2f9277409683648a8bfe8ea005f826bab86927ae03065b210362fbb28`.
- **Linux packages:** [x86_64 tar.gz](https://github.com/substrate-systems/endstate/releases/download/v2.45.1/endstate-linux-amd64.tar.gz) and [ARM64 tar.gz](https://github.com/substrate-systems/endstate/releases/download/v2.45.1/endstate-linux-arm64.tar.gz).
- **macOS packages:** [Intel tar.gz](https://github.com/substrate-systems/endstate/releases/download/v2.45.1/endstate-darwin-amd64.tar.gz) and [Apple Silicon tar.gz](https://github.com/substrate-systems/endstate/releases/download/v2.45.1/endstate-darwin-arm64.tar.gz).
- **Decision:** `endstate-substrate-systems` manages the standalone CLI engine. It is not the Endstate desktop GUI in [Artexis10/endstate-gui](https://github.com/Artexis10/endstate-gui), which remains under the separate `endstate` manifest. Linux/macOS CLI packages remain upstream-managed.

## Orfeo

- **Upstream:** [Squarebow/Orfeo](https://github.com/Squarebow/Orfeo)
- **Reviewed release:** [v2.1.0](https://github.com/Squarebow/Orfeo/releases/tag/v2.1.0), published 2026-12-30.
- **Windows Scoop package:** the existing `orfeo` manifest extracts the official NSIS setup payload into the Scoop-managed directory.
- **Linux packages:** [Debian/Ubuntu DEB](https://github.com/Squarebow/Orfeo/releases/download/v2.1.0/Orfeo-2.1.0-linux-amd64.deb), [x86_64 AppImage](https://github.com/Squarebow/Orfeo/releases/download/v2.1.0/Orfeo-2.1.0-linux-x86_64.AppImage), and [x86_64 RPM](https://github.com/Squarebow/Orfeo/releases/download/v2.1.0/Orfeo-2.1.0-linux-x86_64.rpm).
- **macOS packages:** [Apple Silicon DMG](https://github.com/Squarebow/Orfeo/releases/download/v2.1.0/Orfeo-2.1.0-mac-arm64.dmg), [Intel DMG](https://github.com/Squarebow/Orfeo/releases/download/v2.1.0/Orfeo-2.1.0-mac-x64.dmg), and architecture-matched ZIP archives.
- **Decision:** Scoop manages only the Windows package; Linux and macOS users should use the matching upstream assets.

## Spotube

- **Upstream:** [team-spotube/spotube](https://github.com/team-spotube/spotube)
- **Reviewed release:** [v6.3.0](https://github.com/team-spotube/spotube/releases/tag/v6.3.0), published 2026-12-25.
- **Windows Scoop package:** the existing `spotube` manifest extracts the official Windows x64 NSIS payload.
- **Linux packages:** x86_64 and ARM64 [AppImage](https://github.com/team-spotube/spotube/releases/download/v6.3.0/Spotube-linux-x86_64.AppImage), [DEB](https://github.com/team-spotube/spotube/releases/download/v6.3.0/Spotube-linux-x86_64.deb), [RPM](https://github.com/team-spotube/spotube/releases/download/v6.3.0/Spotube-linux-x86_64.rpm), and architecture-specific tar.xz packages.
- **macOS packages:** [Apple Silicon DMG](https://github.com/team-spotube/spotube/releases/download/v6.3.0/Spotube-macos-apple-silicon.dmg) and [Intel DMG](https://github.com/team-spotube/spotube/releases/download/v6.3.0/Spotube-macos-intel.dmg).
- **Mobile packages:** [Android universal APK](https://github.com/team-spotube/spotube/releases/download/v6.3.0/Spotube-android-all-arch.apk) and [iOS IPA](https://github.com/team-spotube/spotube/releases/download/v6.3.0/Spotube-ios.ipa).
- **Decision:** Scoop manages only Windows x64. Use the matching upstream distribution for Linux, macOS, Android, or iOS.

## Purge

- **Upstream:** [stvekoulo/purge](https://github.com/stvekoulo/purge)
- **Reviewed release:** [v1.0.19](https://github.com/stvekoulo/purge/releases/tag/v1.0.19), published 2026-12-22.
- **Windows Scoop package:** the existing `purge` manifest uses the official Windows ZIP payloads for x64, ARM64, and x86.
- **Linux packages:** x86_64 and ARM64 [AppImage](https://github.com/stvekoulo/purge/releases/download/v1.0.19/Purge-0.1.0-preview.5-linux-x64.AppImage), [DEB](https://github.com/stvekoulo/purge/releases/download/v1.0.19/Purge-0.1.0-preview.5-linux-x64.deb), [RPM](https://github.com/stvekoulo/purge/releases/download/v1.0.19/Purge-0.1.0-preview.5-linux-x64.rpm), and architecture-specific tar.gz packages.
- **Decision:** Linux packages remain upstream-managed; Scoop handles only the Windows ZIP distributions.

## Vidhoist

- **Upstream:** [sagheerys/vidhoist](https://github.com/sagheerys/vidhoist)
- **Reviewed release:** [v1.3.0](https://github.com/sagheerys/vidhoist/releases/tag/v1.3.0), published 2026-12-08.
- **Windows Scoop package:** the existing `vidhoist` manifest extracts the official Windows x64 Inno Setup application payload.
- **Android packages:** [ARM64 APK](https://github.com/sagheerys/vidhoist/releases/download/v1.3.0/Vidhoist-1.3.0-android-arm64-v8a.apk) and [ARMv7 APK](https://github.com/sagheerys/vidhoist/releases/download/v1.3.0/Vidhoist-1.3.0-android-armeabi-v7a.apk).
- **Decision:** Scoop manages the Windows application; Android users should use the matching upstream APK.

## DNS Changer — legacy cross-platform release assets

- **Upstream:** [DnsChanger/dnsChanger-desktop](https://github.com/DnsChanger/dnsChanger-desktop)
- **Reviewed Windows Scoop releases:** `dnschanger` tracks v2.3.14; `dnschanger-rust` tracks the newer v3.0.0 Windows preview.
- **Non-Windows assets checked:** release [v2.3.14](https://github.com/DnsChanger/dnsChanger-desktop/releases/tag/v2.3.14), published 2026-08-25, provides Linux x86_64 DEB, AppImage and RPM packages plus an Apple Silicon macOS DMG and ZIP.
- **Current-version distinction:** the newer v3.0.0 release (published 2026-12-22) was checked separately and currently publishes Windows x64 online/offline EXE assets only; the v2.3.14 Linux/macOS packages are therefore documented as legacy release assets, not as v3.0.0 packages.
- **Decision:** keep the Windows Scoop manifests separate by release generation. Linux/macOS users should use the v2.3.14 assets only when that older application release is appropriate.

## Stillvale

- **Upstream:** [stillvale/stillvale](https://github.com/stillvale/stillvale)
- **Reviewed release:** [v0.13.0](https://github.com/stillvale/stillvale/releases/tag/v0.13.0), published 2026-12-28.
- **Windows Scoop package:** [Stillvale-Windows-x64.exe](https://github.com/stillvale/stillvale/releases/download/v0.13.0/Stillvale-Windows-x64.exe), SHA-256 `c17b4e94a653627b707ae3a28d421b83e83083c5050c36f9ee04aa3444f35223`. The existing `bucket/stillvale.json` uses the official Tauri NSIS setup and keeps the wallpaper library in Scoop persist.
- **Linux package:** [Stillvale-Linux-x64.deb](https://github.com/stillvale/stillvale/releases/download/v0.13.0/Stillvale-Linux-x64.deb), SHA-256 `3b5c55bd41bdfcd4b731c99fda798ca87647d368d86278fac777d6d8fb562270`.
- **macOS package (Apple Silicon):** [Stillvale-macOS-arm64.app.tar.gz](https://github.com/stillvale/stillvale/releases/download/v0.13.0/Stillvale-macOS-arm64.app.tar.gz), SHA-256 `ec004ff8ed93edc78b9e197917430a4228c7b1cf64e368522a3397489045a5be`; the release also provides a [ZIP](https://github.com/stillvale/stillvale/releases/download/v0.13.0/Stillvale-macOS-arm64.zip), SHA-256 `fbad7fc6b587f77bf691dfc04a4f7fa23681eabad0830f29bdf87e84df378696`.
- **Decision:** Scoop manages the Windows x64 installer only. Linux and macOS users should use the matching upstream package. The Windows manifest remains Nonportable because the setup may install the system WebView2 Runtime when it is missing.

## VLC Redesigned

- **Upstream:** [FCGLITCHES/vlc-redesigned](https://github.com/FCGLITCHES/vlc-redesigned)
- **Reviewed release:** [v1.2.0](https://github.com/FCGLITCHES/vlc-redesigned/releases/tag/v1.2.0), published 2027-01-02.
- **Windows Scoop package:** [vlc-redesigned-1.2.0-win64.zip](https://github.com/FCGLITCHES/vlc-redesigned/releases/download/v1.2.0/vlc-redesigned-1.2.0-win64.zip), SHA-256 `ad3a305a23878e70de394b6be6d4a657de2ebb12766b137be1a56b443b507f8b`. This is the publisher's portable Windows ZIP; it launches `VlcRedesign.exe`.
- **Linux packages:** [x86_64 AppImage](https://github.com/FCGLITCHES/vlc-redesigned/releases/download/v1.2.0/vlc-redesigned-1.2.0-x86_64.AppImage) and [Ubuntu 24.04 x86_64 DEB](https://github.com/FCGLITCHES/vlc-redesigned/releases/download/v1.2.0/vlc-redesigned_1.2.0_amd64.deb).
- **macOS packages:** [Apple Silicon DMG](https://github.com/FCGLITCHES/vlc-redesigned/releases/download/v1.2.0/vlc-redesigned-1.2.0-macos-arm64.dmg) and [Intel DMG](https://github.com/FCGLITCHES/vlc-redesigned/releases/download/v1.2.0/vlc-redesigned-1.2.0-macos-x86_64.dmg).
- **Android package:** [Android APK](https://github.com/FCGLITCHES/vlc-redesigned/releases/download/v1.2.0/vlc-redesigned-0.5.0-android.apk), also used for Android TV.
- **Decision:** Scoop manages the portable Windows ZIP. Linux, macOS, and Android users should use the matching upstream packages. This is an unofficial project and is not made or endorsed by VideoLAN.

## BloodVault

- **Upstream:** [DevModee/BloodVault](https://github.com/DevModee/BloodVault)
- **Reviewed release:** [v0.9.1](https://github.com/DevModee/BloodVault/releases/tag/v0.9.1), published 2027-01-02.
- **Windows Scoop package:** [bloodvault.exe](https://github.com/DevModee/BloodVault/releases/download/v0.9.1/bloodvault.exe), SHA-256 `f51031a14d9ee6919a9a7cb92efcc8a8ef6248e13f80a94b6371c242efdd3660`. The publisher documents this as the portable Windows x64 executable.
- **Linux packages:** [x86_64 AppImage](https://github.com/DevModee/BloodVault/releases/download/v0.9.1/bloodvault-0.9.1-linux-x86_64.AppImage) and [x86_64 tar.gz](https://github.com/DevModee/BloodVault/releases/download/v0.9.1/bloodvault-0.9.1-linux-x86_64.tar.gz).
- **macOS package:** [Apple Silicon tar.gz](https://github.com/DevModee/BloodVault/releases/download/v0.9.1/bloodvault-0.9.1-macos-arm64.tar.gz).
- **Decision:** Scoop manages the standalone Windows executable and places the publisher-documented `.no-update` marker beside it to prevent the app's built-in portable updater from replacing Scoop's copy. Linux and macOS builds are documented by upstream as experimental.


## SiftTab

- **Upstream:** [Muhamde21/sifttab](https://github.com/Muhamde21/sifttab)
- **Reviewed release:** [v0.8.4](https://github.com/Muhamde21/sifttab/releases/tag/v0.8.4), published 2027-01-01.
- **Windows Scoop package:** [sifttab.exe](https://github.com/Muhamde21/sifttab/releases/download/v0.8.4/sifttab.exe), SHA-256 `236e283fc6bbb979b9d2b7ad16c58740b5743f7a0c9f6b0064ea361350cf3d58`. The standalone Rust executable is kept in Scoop's managed application directory.
- **Linux packages:** [DEB](https://github.com/Muhamde21/sifttab/releases/download/v0.8.4/sifttab_0.8.4_amd64.deb), [RPM](https://github.com/Muhamde21/sifttab/releases/download/v0.8.4/sifttab-0.8.4-1.x86_64.rpm), [AppImage](https://github.com/Muhamde21/sifttab/releases/download/v0.8.4/SiftTab-0.8.4-x86_64.AppImage), [generic x86_64 binary](https://github.com/Muhamde21/sifttab/releases/download/v0.8.4/sifttab-linux-x86_64), and [tar.gz](https://github.com/Muhamde21/sifttab/releases/download/v0.8.4/sifttab-linux-x86_64.tar.gz).
- **Linux runtime:** upstream targets WebKitGTK 4.1, but its README states the Linux build has only automated build support and has not yet been tested on a real Linux system.
- **Decision:** Scoop manages only the standalone Windows executable. Linux users should use the matching upstream package; WebKitGTK features and runtime remain OS-managed.


## AntiPilot

- **Upstream:** [Realm-OS-Official/AntiPilot](https://github.com/Realm-OS-Official/AntiPilot)
- **Reviewed release:** [v1.1.6](https://github.com/Realm-OS-Official/AntiPilot/releases/tag/v1.1.6), published 2026-12-12.
- **Windows Scoop package:** [AntiPilot-Portable.exe](https://github.com/Realm-OS-Official/AntiPilot/releases/download/v1.1.6/AntiPilot-Portable.exe), SHA-256 `d3c76e67be3db8f66303119964e62b9808150b833813b0337742e09a3370de46`. The Scoop manifest creates `AntiPilot.cmd`, which sets `DOTNET_BUNDLE_EXTRACT_BASE_DIR` to the app's `.net` folder before launching the executable. This keeps .NET native bundle extraction under Scoop rather than `%TEMP%\.net`.
- **Linux package:** [Debian/Ubuntu/Zorin OS DEB](https://github.com/Realm-OS-Official/AntiPilot/releases/download/v1.1.6/antipilot_1.1.6_amd64.deb), SHA-256 `9155229f438afdf9563492283d8b54cbc765ad82bce78ecfa68d3323f850264b`. Upstream documents GTK4/Libadwaita support for Wayland and X11, with the same 14 MCP desktop tools.
- **Decision:** Scoop manages only the Windows portable executable through its generated launcher. Linux users should install the upstream DEB or use the signed APT repository; Linux installation remains upstream-managed. On Windows, use the Scoop launcher for MCP too. The app's built-in MCP linker writes a direct executable path that bypasses the Scoop launcher, and its in-app updater runs the vendor Setup; use Scoop for updates.
