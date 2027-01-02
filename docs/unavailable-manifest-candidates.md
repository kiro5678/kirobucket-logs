# Software candidates without a current Scoop-ready Windows package

**Last checked:** 2027-01-01

This file contains only candidates that still lack a suitable, version-pinned Windows package for a maintainable Scoop manifest. Dated batches and earlier research snapshots are stored in [Project review history](project-review-history.md). Candidate acceptance and package-inspection requirements are defined in [Manifest authoring](manifest-authoring.md#شروط-قبول-حزمة-مرشحة-إلى-scoop).

These are documentation-only entries, not active manifests or placeholder JSON files in `bucket/` or `under review scoop bucket/`.

These entries document why a manifest was not created; they do not represent failed manifests or packages already proven suitable for installation.

## Current unavailable entries transferred from the review queue

Projects with no currently published usable standalone Windows application package. Reassess this table when upstream publishes a Windows release or a usable application package.

| Manifest / project | Installer/package or source status | Outstanding verification / blocker |
| --- | --- | --- |
| [Aurora Desktop](https://github.com/pplmx/aurora) | Latest v1.1 release publishes Windows CLI binaries but no Windows desktop executable or setup package | The README describes a Windows desktop app, and the release workflow expects `Aurora.exe` and a `*Setup*.exe`, but neither is attached to the current release. Reassess after the desktop build is published as a stable Windows asset. |
| [FTA-Manager](https://github.com/feiglein74/FTA-Manager) | PowerShell module source, ModuleVersion 1.2.0; no release assets | The repository contains a `.psd1`/`.psm1` module and helper scripts, but no published Windows binary or versioned release package. The README mentions an optional `SetFTA.exe`, which is not present in the repository root or `tools/`. Establish a pinned module package and a useful Scoop import/usage entry point before creating a manifest. |
| [Windows Migration Health](https://github.com/NeedyNeet/windows-migration-health) | PowerShell script suite, latest release v2.3 has no attached assets | The `.cmd` launchers depend on sibling `.ps1` files and repository-relative `local`/configuration paths. Verify the tagged source archive layout, report/config persistence, and a versioned download with a verified SHA-256 before creating a manifest. |
| [DefaultFast](https://github.com/projectGloria/DefaultFast) | Rust source; README identifies v0.1.0-beta.7, but no release assets are published | The repository currently has no downloadable Windows executable in its Releases collection. The documented source build requires Rust 1.88+; a pinned Windows build and verified executable/launch path are required before manifest work. |
| [Icon Associator](https://github.com/Lexz-08/icon-associator) | .NET DLL library only | The only release asset is `icon-associator.dll` (6,656 bytes), intended to be referenced by a C# application rather than launched as a standalone Windows program. Do not create a standalone Scoop application manifest for this library. |
| [ArboraFM](https://arborafm.dev/download) | Official download endpoint unavailable during inspection | DNS resolution failed for the official download endpoint; no Windows package, version, or SHA-256 could be verified. Reassess when the official download page is reachable. |
| [VoxPlayer](https://github.com/VoxHash/VoxPlayer) | Windows ZIP is available only as a GitHub Actions artifact; published GitHub Release contains Android APKs, and PyPI provides a Python package | No permanent standalone Windows release asset with a stable download URL and digest is published. Do not create a Scoop manifest from the temporary CI artifact or the Python package. Reassess when a Windows binary is attached to a stable release. |
| [Grid Desktop](https://github.com/pelach/grid-desktop) | GNOME Shell extension (GJS/Clutter) | Supports GNOME Shell 48–51 on Linux only; the repository does not publish a standalone Windows executable or Windows package. It is not applicable to the Windows Scoop bucket. |
| [word-sys-pdf-editor](https://github.com/word-sys/word-sys-pdf-editor) | Latest v1.12.1 release publishes AppImage, DEB, and Linux archive packages only | The release assets contain no Windows package, and the official build workflow runs on Ubuntu with GTK 4 and libadwaita dependencies. It is not currently a Windows Scoop candidate. |

## Talon — Raven Development Team

- **Source:** [ravendevteam/talon](https://github.com/ravendevteam/talon)
- **Latest GitHub release checked:** `v2026.9.26.18` ([release page](https://github.com/ravendevteam/talon/releases/tag/v2026.9.26.18)); the release has no downloadable assets.
- **Community distribution:** the upstream README directs Community users to run the remote PowerShell command `irm https://debloat.win | iex`. This is a live script/bootstrapper route, not a version-pinned Windows package URL with a static checksum suitable for a normal Scoop download.
- **Legacy direct-download test:** the repository's Review Manifest Installer and Archive Inspector workflow downloaded the legacy `https://raventechnologiesgroup.com/download?product=talon` endpoint and identified the response as a non-7-Zip file; the candidate had no SHA-256. See [workflow run 42837223588](https://github.com/kiro5678/kirobucket/actions/runs/42837223588). The upstream's older README description of a ZIP is not sufficient evidence that the current endpoint still serves that archive.
- **Publisher's distribution tiers:** the [official Talon page](https://raventechnologiesgroup.com/talon/) lists direct prebuilt downloads as a Commercial feature, while the Community option uses the PowerShell method. Building from source is documented, but the current build fetches external scripts and creates a build from the current source rather than providing the missing pinned Community release artifact ([build instructions](https://github.com/ravendevteam/talon/blob/main/DOCUMENTATION.md)).
- **Decision:** do not create or stage a Scoop manifest until the publisher provides a stable, public Community Windows package URL and a verifiable checksum, or publishes a reproducible release artifact that can be validated independently. Do not put the mutable remote PowerShell command in a manifest as a substitute for a pinned package.

## MiaDock — Miamo

- **Source:** [mymiamo/MiaDock](https://github.com/mymiamo/MiaDock)
- **Current upstream distribution:** the repository README identifies source version `1.7.3.0` and says updates are distributed through Microsoft Store. The README's Store badge uses product ID `9pml784d0fdk`.
- **Latest GitHub release checked:** [`v1.6.0.0_Release`](https://github.com/mymiamo/MiaDock/releases/tag/v1.6.0.0_Release), published 2026-08-24, has no downloadable assets. Its release notes explicitly direct users to Microsoft Store for official releases and updates.
- **Older installer:** release [`v1.2.2.0_Release_Emergency`](https://github.com/mymiamo/MiaDock/releases/tag/v1.2.2.0_Release_Emergency) contains `MiaDock.Installer.exe`, but it is an older release and does not match the current source version or current Store distribution. It is not used as the basis for a current manifest.
- **Decision:** do not create a Scoop manifest from an obsolete installer or invent a direct MSIX URL. Revisit only if upstream publishes a current, directly downloadable Windows package with a stable version and verifiable checksum, or a documented distribution path that can be managed correctly by Scoop.

## Windows candidates pending packaging

### PowerFlyOut

- **Source:** [ayushprasad06/PowerFlyOut](https://github.com/ayushprasad06/PowerFlyOut) · [latest release v1.0.5](https://github.com/ayushprasad06/PowerFlyOut/releases/tag/v1.0.5).
- **Windows package status:** the release publishes only `PowerFlyOut-Installer.exe` (SHA-256 `927f5d3cc51b6891c865cefb416f6d7c63bd8fc111b78cf278f12db4c9ab5c77`). Upstream describes it as a Microsoft-signed web installer that downloads and installs the latest Microsoft Store version, which may differ from the GitHub release tag. The repository's MSIX packaging script builds from source; no MSIX or standalone app executable is attached to the release.
- **Decision:** do not create a Scoop manifest from the Store web-bootstrapper. It does not provide a version-pinned application payload or a Scoop-controlled install/uninstall lifecycle. Reassess when upstream publishes a direct MSIX or standalone Windows release asset with a maintainable deployment and removal path.


### ImmerShot

- **Source:** [ImmerShot](https://immershot.com/) · [Windows download](https://i.immershot.com/download) · [Trust and update security](https://i.immershot.com/trust) · [IT deployment guide](https://i.immershot.com/teams/it)
- **Windows package status:** the direct Windows endpoint returns a 150,539,776-byte PE64 file with product metadata `ImmerShot`, file version `1.1.16.0`, and SHA-256 `bb9375739feb8f49d198d53be1bb39da312c19664bb5cf9800991af9efd68f16`. It is not Authenticode-signed. Detect It Easy 4.0.0 identifies a Rust/MSVC PE64 executable but no installer family; 7-Zip exposes PE sections rather than an application payload. The endpoint is unversioned, and the calculated digest has not been verified against the publisher's Ed25519-signed update list.
- **Outstanding:** the public IT guide documents a machine-wide `ImmerShot.msi` and silent `msiexec` installation/uninstallation, but does not expose a direct MSI download URL. The custom EXE's silent install and uninstall switches, install location, and cleanup behavior have not been established.
- **Decision:** keep deferred until the publisher provides a discoverable MSI URL or a documented, reproducible EXE install/uninstall procedure, and the signed update metadata can be matched to the downloaded file.

### Mahou

- **Source:** [iamkarlson/Mahou](https://github.com/iamkarlson/Mahou)
- **Windows package status:** Windows utility, but no current versioned GitHub release asset or stable official Windows download with a verifiable checksum was found.
- **Decision:** defer until a reproducible Windows package is published.

## 2026-12-22 review batch

The following submissions were checked against their upstream repositories, release assets and Windows packaging instructions. No placeholder manifest was added for projects that lack a suitable version-pinned Windows package.

| Project | Current package status | Decision |
| --- | --- | --- |
| [Rave](https://github.com/henrikekblad/rave) | Self-hosted collaboration server distributed for Docker/Proxmox; current release packages target Linux rather than a standalone Windows desktop application. | Not a Windows desktop Scoop package. Reassess only if upstream publishes a supported Windows desktop package. |
| [OpenNotes](https://github.com/mathnotes-app/OpenNotes) | Mobile Ink/local-first notes project; no version-pinned Windows desktop release asset was found. | No standalone Windows package to install or update with Scoop. |
| [PyWall](https://github.com/SysAdminDoc/PyWall) | The published v4.1.0 `PyWall.py` asset (SHA-256 `f33b378aedd886998ab19514274243c9e19f9467257728d6732cefb1518b6498`) is byte-for-byte identical to the source file at tag v4.1.0, whose header identifies HostsGuard v2.1.0; current main identifies PyWall v4.2.0, but no v4.2.0 release asset exists. | Do not publish the v4.1.0 asset as PyWall because the code does not match the project/version. Reassess when upstream publishes a matching PyWall release with a verifiable digest and dependency instructions. |
| [Pigoune](https://github.com/Gor3pig/Pigoune) | Native GNOME application distributed through Linux package formats; no Windows build is published. | Linux-only desktop application; not applicable to the Windows bucket. |
| [wasmdroid](https://github.com/Aditya1404Sal/wasmdroid) | Runs Android in a browser tab using WebAssembly and a real Linux kernel; no Windows desktop installer or standalone executable is published. | Browser-based project, not a Windows desktop package. |
| [APK Installer](https://github.com/Paving-Base/APK-Installer) | The project builds an unsigned MSIX package and generates a temporary signing certificate. Its documented manual installation flow requires importing that certificate into a Windows trust store. | Do not automate certificate trust changes from a Scoop manifest. Reassess if upstream publishes a signed package or a documented install path that does not require trusting a generated certificate. |



## 2026-12-26 desktop software review

The initial review deferred all seven projects pending Nonportable and package-lifecycle decisions. Follow-up on 2026-12-26 added `bucket/auradesktop.json` and `bucket/breeze-browser.json` as Nonportable manifests because both require the system WebView2 Runtime. `bucket/lume-hloongdev.json` was already present. DocPipe, Ghost Proxifier Pro, Stillvale, and puw_notch were subsequently admitted as Nonportable manifests after their installer and uninstall lifecycles were reviewed; these four projects are no longer unavailable candidates.

| Project | Current package status | Outstanding blocker / decision |
| --- | --- | --- |
| [Auradesktop](https://github.com/ziroumobile/Auradesktop) | v0.2.7 publishes a standalone `Auradesktop.exe`; `bucket/auradesktop.json` uses this direct executable. | Added as Nonportable because the core UI requires the system WebView2 Runtime; the manifest documents the prerequisite and does not install it. |
| [DocPipe](https://github.com/ahmedxgouda/DocPipe) | v0.4.4 Windows x64 Tauri NSIS setup; `bucket/docpipe.json` installs it into the Scoop version directory. | Added as Nonportable because the official setup can install the system WebView2 Runtime when missing. Scoop invokes the Tauri NSIS uninstaller and preserves the built-in updater. |
| [Lume Desktop](https://github.com/HLoongDev/Lumedesktop) | v1.1.7 publishes an Inno Setup package; `bucket/lume-hloongdev.json` already exists. | Existing manifest remains Nonportable because the app requires the system WebView2 Runtime. No duplicate manifest was added. |
| [Breeze Browser](https://github.com/Iq0om/Breeze-Browser) | v0.9.11 publishes a Portable ZIP; `bucket/breeze-browser.json` extracts it directly. | Added as Nonportable because the app requires the Evergreen WebView2 Runtime outside Scoop. The browser profile remains under `%LOCALAPPDATA%\\Breeze`. |
| [Ghost Proxifier Pro](https://github.com/liliBestCoder/ghost-proxifier-pro) | v1.3.1 Windows x64 MSI; `bucket/ghost-proxifier-pro.json` runs the MSI lifecycle and checks the Watchdog service after removal. | Added as Nonportable because the application uses the `GhostProxifier` Windows security service and requires WebView2. Service cleanup is scoped to that exact service name. |
| [Stillvale](https://github.com/stillvale/stillvale) | v0.13.0 Windows x64 Tauri NSIS setup; the existing `bucket/stillvale.json` tracks the current release and persists the app-local library. | No longer deferred. The manifest remains Nonportable because setup may install system WebView2; the app-local library is linked to Scoop persist and retained on uninstall. |
| [puw_notch](https://github.com/erikpuw/puw_notch) | v1.0.64 custom setup executable; `bucket/puw-notch.json` uses the upstream auto-install interface with external shortcuts and startup-task creation disabled. | Added as Nonportable because the custom setup writes the application payload and an HKCU uninstall entry. Scoop cleanup removes only entries/tasks whose paths point inside the Scoop app directory; the vendor uninstaller is not run because it schedules deletion of the full install directory. |

The projects below were reviewed but are not Windows applications and are documented in [Cross-platform apps and release packages](cross-platform-packages.md#projects-without-a-windows-scoop-package): Scrollio and Tachyhand are macOS-focused; impossible-os is a standalone operating-system project.
