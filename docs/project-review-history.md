# Historical GitHub Project Reviews

This file preserves dated project reviews, submitted-project decisions, duplicate checks, packaging rationale, release digests, and validation evidence. The live queue is maintained in [Projects Under Review](reviewed-github-projects.md); projects without a usable Windows package are tracked in [Unavailable manifest candidates](unavailable-manifest-candidates.md).

## Batch reviewed on 2026-12-16

### Windows applications added or updated

| Project | Bucket entry | Package and verification notes |
| --- | --- | --- |
| [Phone Backup](https://github.com/mitunmanav/phone-backup) | [phone-backup](https://github.com/kiro5678/kirobucket/blob/master/bucket/phone-backup.json) | v2.1.0 is a compiled Rust Windows executable distributed directly, not an installer or self-extracting bundle. The Scoop manifest keeps the release executable under a stable filename and creates a Start Menu shortcut. |
| [PCTX](https://github.com/DahSidiAbdallah/PCTX) | [PCTX](https://github.com/kiro5678/kirobucket/blob/master/bucket/PCTX.json) | v1.2.3 official Portable ZIP is a PyInstaller one-folder build (`PCTX.exe` plus `_internal`), not one-file extraction to Temp. The official build adds `portable.txt`; Scoop persists `PCTX.ini`. |
| [CalcioM](https://github.com/FabianZettl/calciom) | [CalcioM](https://github.com/kiro5678/kirobucket/blob/master/bucket/CalcioM.json) | v1.7.0 official Windows ZIP contains a versioned root folder with `calciom.exe` and `assets`. The upstream README explicitly says Windows has not yet been tested on a real PC; the manifest retains that warning. |
| [iActivator](https://github.com/mr1garik/iActivator) | [iActivator](https://github.com/kiro5678/kirobucket/blob/master/bucket/iActivator.json) | v3.1.0 Windows Portable ZIP comes from the project's Windows build, which creates a PyInstaller folder build rather than a one-file executable. Settings, history and reports are stored under `%APPDATA%\\iActivator`; Apple Devices or iTunes USB drivers are required. |
| [AudioFork](https://github.com/VimukthiPramudantha/AudioFork) | [existing audiofork manifest](https://github.com/kiro5678/kirobucket/blob/master/bucket/audiofork.json) | Existing MSI-extraction manifest retained; corrected the description (audio routing, not audio playback) and the license to MIT. |
| [Flow Desktop](https://github.com/Flow-Tube/Flow-Desktop) | Added as [flow-desktop](https://github.com/kiro5678/kirobucket/blob/master/bucket/flow-desktop.json), tracking the official 0.1.0-nightly.2226 Portable ZIP for x64 and ARM64. The Beta v0.1.0-beta4 release provides Windows setup installers only; the portable package is available on Nightly. Scoop persists `data` and `Downloads`, keeps the `portable` marker, and requires WebView2. Upstream warns Nightly builds may be unstable and replaces the assets on the fixed `nightly` tag; `checkver` tracks the run-number version and autoupdate reads each asset digest from the GitHub release API. |

### Existing matching manifests

| Project | Existing manifest | Action |
| --- | --- | --- |
| [QLite](https://github.com/DavidMoffatt-web/qlite) | [qlite](https://github.com/kiro5678/kirobucket/blob/master/bucket/qlite.json) | v0.3.0 already exists and was not duplicated. Its category mapping was added to this catalogue. |

### Deferred or excluded

| Project | Decision |
| --- | --- |
| [Waraqa](https://github.com/ieasybooks/waraqa) | Python OCR library/CLI with no standalone Windows release executable or official Windows bundle. Not added as a misleading native application manifest. |
| [Grape](https://grape.cool/download) | The official download page lists Windows Installer v0.47.0 only; no portable archive is offered. A Nonportable manifest is deferred until the direct Windows installer URL and installer engine are verified by the Windows installer-inspection workflow. |
| [Flow for Android](https://github.com/Flow-Tube/Flow) | Android APK project; no Windows desktop package. |
| [Lust sources](https://gitlab.com/ProfoundBandit86/lust-sources) | No separately verifiable Windows desktop program or Windows release asset; treated as source/content data rather than a Windows application. |

The Inkwell manifests were merged in [kirobucket PR #491](https://github.com/kiro5678/kirobucket/pull/491). Windows archive integrity, declared executable/shortcut paths, Checkver, autoupdate and release-hash extraction passed; the post-merge full Scoop installation lifecycle is tracked separately in the dated verification log.

## Historical project reviews

The current queue is maintained in [Projects Under Review](reviewed-github-projects.md), while candidates without a usable Windows package are listed in [Unavailable manifest candidates](unavailable-manifest-candidates.md). The dated sections below preserve the submitted-project decisions, duplicate checks, packaging rationale, release digests, and validation evidence from the consolidated review reports. When a historical decision differs from a current status, use the current queue and availability records linked above.

### 2026-12-16 review

Review date: 2026-12-16.

This note records submitted repositories that are not standalone Windows desktop programs, do not provide a relevant Windows build, or provide only content for another program. They were excluded from the Windows Scoop bucket rather than represented by misleading manifests.

#### Non-Windows projects

| Repository | Platform or purpose | Reason not added to the Windows bucket |
| --- | --- | --- |
| [bsreeram08/folico](https://github.com/bsreeram08/folico) | macOS Finder | macOS folder-icon customization; no Windows build. |
| [NarekMynell/PrettyFolder](https://github.com/NarekMynell/PrettyFolder) | macOS Finder | Adds pictures to Finder folder icons; macOS-only app. |
| [VladyslavChernyshov/yaru-folder-icons](https://github.com/VladyslavChernyshov/yaru-folder-icons) | GNOME / Nautilus | Linux folder-icon assets, not a Windows executable. |
| [inxomnyaa/morewaita-folders](https://github.com/inxomnyaa/morewaita-folders) | GNOME Files | Linux folder-icon theme assets. |
| [Gor3pig/Custicon](https://github.com/Gor3pig/Custicon) | Linux desktops | Flatpak app for GNOME, KDE Plasma, Cinnamon, MATE, and LXQt; no Windows build. |
| [JulesMellot/opencloud-folder-icons](https://github.com/JulesMellot/opencloud-folder-icons) | OpenCloud Web | Customizes folder icons in the OpenCloud web interface, not Windows Explorer. |
| [adman234/unraid-icons](https://github.com/adman234/unraid-icons) | Unraid | Docker and container icon assets for Unraid. |

#### Content packs, extensions, and templates

| Repository | Type | Reason not added as a separate Scoop application |
| --- | --- | --- |
| [prajwal-svm/folderskin-community](https://github.com/prajwal-svm/folderskin-community) | FolderSkin community packs | Content packs consumed by FolderSkin; not the application itself. |
| [sadex17/png-convert-icons](https://github.com/sadex17/png-convert-icons) | Icon collection | Folder and desktop icon assets, not an executable program. |
| [moxwel/custom-folder-icons](https://github.com/moxwel/custom-folder-icons) | Icon collection | Icon assets for other programs. |
| [ahoy-c/rainbow-folder-icons](https://github.com/ahoy-c/rainbow-folder-icons) | VS Code extension | Styles folders in Visual Studio Code rather than the Windows Explorer shell. |
| [solidinvent-dev/inventexplorer](https://github.com/solidinvent-dev/inventexplorer) | Obsidian plugin | File/folder icon and style extension inside Obsidian. |
| [AtomMaterialUI/a-file-icon-idea](https://github.com/AtomMaterialUI/a-file-icon-idea) | JetBrains plugin | IDE icon theme/plugin, not a system-level Windows application. |
| [wpy030414/init-codes](https://github.com/wpy030414/init-codes) | Cross-platform scripts | Helper scripts/templates for creating code folders and applying icons; not a separately versioned Windows app. |

#### Windows projects added in a later batch

The following Windows projects were added to the Scoop bucket after the initial review:

| Repository | Scoop manifest | Package type |
| --- | --- | --- |
| [AhmedRoza/icona](https://github.com/AhmedRoza/icona) | [icona](https://github.com/kiro5678/kirobucket/blob/master/bucket/icona.json) | Portable self-contained EXE; its `icona-data` directory is persisted by Scoop. |
| [RAJ-IITROORKEE/FolderHue](https://github.com/RAJ-IITROORKEE/FolderHue) | [folderhue](https://github.com/kiro5678/kirobucket/blob/master/bucket/folderhue.json) | Nonportable current-user NSIS installer directed into the Scoop version directory. |
| [LoganthP/IconMorph](https://github.com/LoganthP/IconMorph) | [iconmorph](https://github.com/kiro5678/kirobucket/blob/master/bucket/iconmorph.json) | Nonportable current-user NSIS installer directed into the Scoop version directory. |
| [Kelltomal/SideWidget](https://github.com/Kelltomal/SideWidget) | [sidewidget](https://github.com/kiro5678/kirobucket/blob/master/bucket/sidewidget.json) | Portable full Windows x64 ZIP; bundles runtime dependencies. |
| [Rk85783/windows-folder-icon-tool](https://github.com/Rk85783/windows-folder-icon-tool) | [windows-folder-icon-tool](https://github.com/kiro5678/kirobucket/blob/master/bucket/windows-folder-icon-tool.json) | Portable ZIP; Scoop manages per-user Explorer menu registration and removes it on uninstall. |

#### Existing Windows manifests kept (not duplicated)

The submitted projects below already have matching manifests in the bucket, so no duplicate manifests were created: [RcloneExplorer](https://github.com/kiro5678/kirobucket/blob/master/bucket/rclone-explorer.json), [IconPicker](https://github.com/kiro5678/kirobucket/blob/master/bucket/icon-picker.json), [Sidelight](https://github.com/kiro5678/kirobucket/blob/master/bucket/sidelight.json), [FolderHue](https://github.com/kiro5678/kirobucket/blob/master/bucket/folderhue.json), [IconMorph](https://github.com/kiro5678/kirobucket/blob/master/bucket/iconmorph.json), [FolderTintCM](https://github.com/kiro5678/kirobucket/blob/master/bucket/foldertintcm.json), [FolderHighlight](https://github.com/kiro5678/kirobucket/blob/master/bucket/folderhighlight.json), [FolderHeat](https://github.com/kiro5678/kirobucket/blob/master/bucket/folderheat.json), [Cromaleta](https://github.com/kiro5678/kirobucket/blob/master/bucket/cromaleta.json), [Icona](https://github.com/kiro5678/kirobucket/blob/master/bucket/icona.json), and [LIBENS Icon Changer](https://github.com/kiro5678/kirobucket/blob/master/bucket/libens-iconchanger.json). [Folder Colorizer](https://github.com/kiro5678/kirobucket/blob/master/bucket/folder-colorizer.json) also matches the submitted abochaomer repository. The existing `folder-icon-maker` manifest points to a different upstream project, so it was not treated as a duplicate of mohammadjafari-dev/folder-icon-maker.

#### Windows projects deferred

FolderTintCM was subsequently added as `foldertintcm` in the Windows Scoop bucket as a Nonportable per-user MSI. Its WiX package installs Explorer context-menu registry entries under HKCU, so the Scoop manifest retains and invokes the MSI for installation and uninstallation instead of treating it as portable extraction.

| Repository | Status / reason |
| --- | --- |
| [Bryan-4yuk/coverfold](https://github.com/Bryan-4yuk/coverfold) | PyInstaller `--onefile` executable extracts its application payload to a temporary runtime directory; rejected as a portable package. |
| [cleitinhodev/dosye](https://github.com/cleitinhodev/dosye) | PyInstaller `--onefile` build; rejected for the same temporary extraction reason. |
| [ZetlHNem/FolderMarker](https://github.com/ZetlHNem/FolderMarker) | Current release is Inno Setup only and installs a shell extension with a machine-trusted publisher certificate; deferred pending explicit Nonportable/system-integration review. |
| [EasyXploit/Foldicon](https://github.com/EasyXploit/Foldicon) | Release provides Setup EXEs only; no verified portable archive. |
| [zorenthdsp/foldo](https://github.com/zorenthdsp/foldo) | Release provides Setup EXE only; no verified portable archive. |
| [prajwal-svm/folderskin](https://github.com/prajwal-svm/folderskin) | Windows release uses installer packages; no verified portable ZIP. Community packs are content, not a separate app. |
| [Malasuerte94/fast-folder-icon](https://github.com/Malasuerte94/fast-folder-icon) | The ZIP executable self-installs under LocalAppData when launched normally; full Explorer integration requires its elevated setup and publisher-certificate workflow. |
| [alarifi/Insight-Folder-Icon](https://github.com/alarifi/Insight-Folder-Icon) | ZIP integrity and extraction verified; main executable is `Insight Folder Change V1.13.exe`. Requires .NET 8 Desktop Runtime; deferred pending a suitable runtime dependency approach. |
| [JacobW2205/DirIco](https://github.com/JacobW2205/DirIco) | Release packaging and executable behavior could not be confirmed from the available source workflow; deferred rather than guessing. |

#### Additional Windows candidates reviewed

| Repository | Status / reason |
| --- | --- |
| [Clawovercrochet/CursorPack-Win11ThemeSwitcher](https://github.com/Clawovercrochet/CursorPack-Win11ThemeSwitcher) | Added as [cursorpack](https://github.com/kiro5678/kirobucket/blob/master/bucket/cursorpack.json), version 1.1; official ZIP passed Windows extraction, SHA-256, Scoop install, shortcut and persist/uninstall tests. |
| [ramdany7/RightClick-Folder-Icon-Tools](https://github.com/ramdany7/RightClick-Folder-Icon-Tools) | v0.5 password-protected ZIP extracted successfully; multi-executable, path-bound setup and registry/context-menu lifecycle not suitable for a simple portable manifest. |
| [Ramonvdo/folder-colors](https://github.com/Ramonvdo/folder-colors) | Path-dependent PowerShell installer/Explorer menu; no versioned release asset. |
| [TriptoAfsin/win-11-folder-colors](https://github.com/TriptoAfsin/win-11-folder-colors) | Python dependencies, admin setup, Resource Hacker download and Windows resource modification; not a standalone package. |
| [moxwel/winlabeler](https://github.com/moxwel/winlabeler) | Development prototype requiring Python, Wand and ImageMagick; no standalone release. |
| [FlyFlexCoder/FolderColor](https://github.com/FlyFlexCoder/FolderColor) | MSIX/certificate trust and Explorer integration; not a portable deployment. |
| [Oceanitesbibliotist97/FolderHighlight](https://github.com/Oceanitesbibliotist97/FolderHighlight) | Source history overlaps the existing L-at-nnes project; no separately verifiable release asset, so no duplicate manifest. |

The submitted macOS/Linux projects and content packs are listed above. A release containing only a one-file executable that extracts its application into the Windows temporary directory was not accepted as a portable package. Projects with setup-only releases were not silently classified as portable. FolderSkin remains an MSI-based candidate; a Nonportable manifest was not created.

### 2026-12-17 review

This report supplements [the 2026-12-16 review](#2026-12-16-review). Projects already classified there are not repeated here. Repeated URLs in the submitted list were reviewed once.

#### Added to the Windows Scoop bucket

| Project | Result |
| --- | --- |
| [prajwal-svm/folderskin](https://github.com/prajwal-svm/folderskin) | Added as [`folderskin`](https://github.com/kiro5678/kirobucket/blob/master/bucket/folderskin.json), version 0.1.14. The official Windows x64 NSIS setup is used because no verified portable archive is published. Scoop directs the NSIS installation into its managed version directory. The lifecycle test passed, including Checkver, SHA-256, installation, executable and shortcut checks, and clean uninstall. |
| [cleitinhodev/dosye](https://github.com/cleitinhodev/dosye) | Added as [`dosye`](https://github.com/kiro5678/kirobucket/blob/master/bucket/dosye.json) 1.1.0 from the official source ZIP (SHA-256 `0a6ae54b5c57d8147b3594b606ac93eb5762d239e1da0d0b554377c2d9f70890`). The upstream Windows EXE is PyInstaller one-file and was deliberately not used because of TEMP extraction. The documented Python source build uses Scoop-managed Python 3.12, with PySide6/Pillow installed under the Scoop app directory and Dosye's APPDATA redirected into Scoop persist. Classified Portable; source runtime, version command, shortcut and clean uninstall passed on Windows. PR [#490](https://github.com/kiro5678/kirobucket/pull/490). |
| [TriptoAfsin/win-11-folder-colors](https://github.com/TriptoAfsin/win-11-folder-colors) | Added as [`win-11-folder-colors`](https://github.com/kiro5678/kirobucket/blob/master/bucket/win-11-folder-colors.json) from pinned commit `c36e37bca6ebf620bad036b739d5fa7b81a00491` (source ZIP SHA-256 `f09bd9ab16853126a37e92246d83193fc3de39f1170c81ee73e156b210ae9e00`). Scoop manages Python 3.12 and Resource Hacker; Pillow, NumPy and pefile install within the app directory, while backup/state persist. Applying a color remains a separate elevated action that replaces the protected Windows `imageres.dll.mun`; the lifecycle test did not run that patch. Classified Portable for installation; dependencies, palettes, shortcuts, and clean uninstall passed. PR [#490](https://github.com/kiro5678/kirobucket/pull/490). |

#### Additional Windows projects not added

| Repository | Finding | Decision |
| --- | --- | --- |
| [Peteboii/Prysm-Folder](https://github.com/Peteboii/Prysm-Folder) | The official `Prysm.Folder.exe` is a small self-installing launcher. The README says it installs to the fixed `%LOCALAPPDATA%\\Programs\\Prysm Folder` path; the source does not document a custom install directory or a portable mode. | Do not wrap the launcher in a portable manifest: it would install outside Scoop. Revisit only if upstream provides a supported portable build or documented custom-path install. |
| [ZetlHNem/FolderMarker](https://github.com/ZetlHNem/FolderMarker) | The official v3.1.2 release is an Inno Setup installer. Upstream documents a fixed `%LOCALAPPDATA%\\Programs\\FolderMarker` install path. The modern Explorer integration relies on a self-signed development certificate and a machine-level trust step. | Not added. It is not a portable payload and would require security-sensitive machine trust changes. The unrelated `folder-marker` manifest in Scoop Extras is for Folder Marker by a different publisher; any future manifest for this repository must use a distinct developer-qualified name. |
| [EasyXploit/Foldicon](https://github.com/EasyXploit/Foldicon) | The Inno Setup source requires administrator privileges, installs under Program Files, trusts its development certificate in the machine Trusted People store, and registers Explorer shell integration. | Not added. Do not silently trust a development certificate or turn its machine-wide installer into a purported portable package. |
| [gvastethecreator/icon-replacer](https://github.com/gvastethecreator/icon-replacer) | The current v1.0.0-rc.1 Windows candidate is an x64 MSIX signed with a development certificate. Upstream installation instructions require importing that certificate into the LocalMachine TrustedPeople store before installing the MSIX. | Not added. Prerelease package and machine-level certificate trust are unsuitable for an unattended Scoop manifest. |
| [FlyFlexCoder/FolderColor](https://github.com/FlyFlexCoder/FolderColor) | The README documents a Windows 11 MSIX application and machine-wide self-signed certificate trust with UAC. Its release metadata also has a filename/version mismatch (`Release_V1.2.5.8` tag but `FolderColor_Setup1.2.3.8.exe` asset), while the README points to a different `pacomebufquin-coder/Foldify` repository for downloads and source. | Not added. The installer changes machine certificate trust and deploys an MSIX package; upstream repository/release provenance also needs reconciliation. |
| [Ramonvdo/folder-colors](https://github.com/Ramonvdo/folder-colors) | No versioned Windows release asset was found. The setup is path-dependent PowerShell/Explorer menu logic. | No reproducible versioned package to pin. |
| [JacobW2205/DirIco](https://github.com/JacobW2205/DirIco) | The v0.1.0 release publishes `DirIco.exe` (SHA-256 `8d259914c5bfae6423e164fc8b03f622d4aedb74f4bba20543dd3a751080d0ae`). The repository contains `main.py` and `pyproject.toml` with PyInstaller only as a development dependency, but no release workflow, build script, or packaging spec that establishes whether the published binary is one-file or onedir. | Remains Review. The binary's release hash is known, but the installed payload/runtime extraction behavior cannot be verified from the source tree; do not create a portable manifest until the Windows asset is inspected and tested. |
| [Malasuerte94/fast-folder-icon](https://github.com/Malasuerte94/fast-folder-icon) | The official ZIP contains an EXE that self-installs into LocalAppData when run normally. Full Explorer integration uses an elevated setup and publisher-certificate flow. | ZIP is not a Scoop-portable application; no manifest created. |
| [zorenthdsp/foldo](https://github.com/zorenthdsp/foldo) | Windows release provides `Foldo-Setup.exe`; no verified portable archive or documented Scoop-targetable installer path was found. | Not added as portable; no nonportable manifest was created. |
| [prajwal-svm/folderskin-community](https://github.com/prajwal-svm/folderskin-community) | Community skin packs consumed by FolderSkin, not a separate Windows application. | Content, not a Scoop application. |
| [Oceanitesbibliotist97/FolderHighlight](https://github.com/Oceanitesbibliotist97/FolderHighlight) | The repository has no published GitHub Releases or versioned Windows release asset. The existing `folderhighlight.json` in KiroBucket targets the distinct `L-at-nnes/FolderHighlight` project. | No new manifest. Keep the existing manifest unchanged; this repository needs a verifiable Windows release before it can be packaged. |
| [ramdany7/RightClick-Folder-Icon-Tools](https://github.com/ramdany7/RightClick-Folder-Icon-Tools) | Latest listed asset is `RCFI.Tools.v0.5.x64.zip` (2025-01-01); the README requires password `1234`, then a batch file that writes Explorer context-menu registry entries with UAC approval. GitHub's release metadata does not publish an asset digest. | Review / not added. The encrypted ZIP cannot be handled by the standard Scoop extraction path, and the registry setup plus path-locking instructions do not establish a safe managed install/uninstall lifecycle. |
| [alarifi/Insight-Folder-Icon](https://github.com/alarifi/Insight-Folder-Icon) | v1.13 publishes a portable Windows ZIP with SHA-256 `503efe428a92c3642617407f0a1cf5932dd767d0197c41ba1863e2511826fe84`; the README requires the external .NET 8 Desktop Runtime (x64). The archive's executable layout was not verified. | Review. A manifest would need a verified app entrypoint and a reproducible runtime dependency path; do not assume the framework is bundled. |
| [Bryan-4yuk/coverfold](https://github.com/Bryan-4yuk/coverfold) | v1.0.0 publishes `Coverfold-1.0.0-windows-x64.zip` (SHA-256 `379021ce441a8f164fc660ff87c83a7c603ab675b670c83f462a9d7179c9da7b`). The build script creates `Coverfold.exe` with PyInstaller `--onefile` and places it in the ZIP. | Not added. The executable unpacks its embedded runtime to a temporary `_MEI...` directory on launch, so it fails the no-runtime-TEMP-extraction requirement. |
| [BRF-Tech/filex-folder-colors](https://github.com/BRF-Tech/filex-folder-colors) | A WebAssembly app plugin installed through FileX Admin > Plugins > Apps; it changes folder appearance inside FileX, not Windows Explorer. | Not a standalone Windows application. |

#### Not Windows Explorer applications

| Repository | Platform or actual purpose |
| --- | --- |
| [bsreeram08/folico](https://github.com/bsreeram08/folico) | macOS Finder folder-icon customization. |
| [JulesMellot/opencloud-folder-icons](https://github.com/JulesMellot/opencloud-folder-icons) | Folder icon customization in the OpenCloud web interface. |
| [Gor3pig/Custicon](https://github.com/Gor3pig/Custicon) | Linux desktop Flatpak for GNOME, KDE Plasma, Cinnamon, MATE, and LXQt. |
| [VladyslavChernyshov/yaru-folder-icons](https://github.com/VladyslavChernyshov/yaru-folder-icons) | GNOME/Yaru folder icon theme assets. |
| [inxomnyaa/morewaita-folders](https://github.com/inxomnyaa/morewaita-folders) | GNOME Files icon theme assets. |
| [adman234/unraid-icons](https://github.com/adman234/unraid-icons) | Unraid Docker/container icon assets. |
| [sadex17/png-convert-icons](https://github.com/sadex17/png-convert-icons) | Icon collection/conversion resources, not a standalone desktop application. |
| [moxwel/custom-folder-icons](https://github.com/moxwel/custom-folder-icons) | Static folder-icon collection. |
| [ahoy-c/rainbow-folder-icons](https://github.com/ahoy-c/rainbow-folder-icons) | VS Code extension that styles folder icons in the editor. |
| [solidinvent-dev/inventexplorer](https://github.com/solidinvent-dev/inventexplorer) | Obsidian file-explorer plugin. |
| [AtomMaterialUI/a-file-icon-idea](https://github.com/AtomMaterialUI/a-file-icon-idea) | JetBrains IDE icon plugin/theme. |
| [wpy030414/init-codes](https://github.com/wpy030414/init-codes) | Helper scripts/templates, not a separately versioned Windows app. |
| [moxwel/winlabeler](https://github.com/moxwel/winlabeler) | Development prototype requiring Python, Wand, and ImageMagick. |
| [github.com/topics/desktop-customization](https://github.com/topics/desktop-customization), [folder-icons topic](https://github.com/topics/folder-icons) and [Awesome-Tools](https://github.com/YSGStudyHards/Awesome-Tools) | Discovery/catalog pages rather than installable products. |

#### Existing manifests and duplicate handling

No second manifest was created for projects already present in KiroBucket. The previously reviewed matches include FoliCon (a different Windows project from the submitted macOS repository), FolderHeat, FolderHighlight, FolderHue, FolderTintCM, Folder Colorizer, the developer-specific Folder Icon Maker, Icona, IconMorph, LIBENS Icon Changer, IconPicker, SideWidget, Sidelight, Windows Folder Icon Tool, RcloneExplorer, and CursorPack. See the [2026-12-16 project review](#2026-12-16-review) for the exact manifest paths and portability notes.


#### Requested desktop and wallpaper projects — 2026-12-17

##### Added or updated in KiroBucket

| Project | Result |
| --- | --- |
| [itsALONE/OurWallpaper](https://github.com/itsALONE/OurWallpaper) | Added as [OurWallpaper](https://github.com/kiro5678/kirobucket/blob/master/bucket/OurWallpaper.json) 1.0.15. The official Windows x64 ZIP passed integrity and extraction tests; ourwallpaper.exe is in the archive root. Classified Portable. |
| [npd1987/MaGrouper-Windows-Taskbar-Groups](https://github.com/npd1987/MaGrouper-Windows-Taskbar-Groups) | Added the free Classic 2.1.99 release as [MaGrouper](https://github.com/kiro5678/kirobucket/blob/master/bucket/MaGrouper.json). Detect It Easy identified Inno Setup. Scoop innosetup extraction installed innounp and extracted the package without running vendor setup; the verified executable is TaskbarGroups.App.exe. Classified Portable. The newer 2.2.x edition is paid and was not selected. |
| [adam0307a/DiyarDesk](https://github.com/adam0307a/DiyarDesk) | Added [DiyarDesk](https://github.com/kiro5678/kirobucket/blob/master/bucket/DiyarDesk.json) 0.5.8 using the official x64 NSIS installer, with /D=$dir. Classified Nonportable: default WebView2 mode requires the runtime, which setup installs when missing; setup also writes user-level shortcut, uninstall and preset-association registrations. The optional Rust/OpenGL mode does not replace default installation requirements. |
| [sameraskar/Rusty-Muse](https://github.com/sameraskar/Rusty-Muse) | Updated existing [muse-wrapper](https://github.com/kiro5678/kirobucket/blob/master/bucket/muse-wrapper.json) 1.1.6. Fixed renamed upstream repository, correct Muse_1.1.6_x64-setup.exe filename and NSIS arguments. Removed the post_install hook that changed user config to disable app updates. Classified Nonportable because Tauri NSIS handles WebView2 Runtime bootstrap when missing. |
| [joselyky/Wingetix](https://github.com/joselyky/Wingetix) | Kept existing [wingetix](https://github.com/kiro5678/kirobucket/blob/master/bucket/wingetix.json) 1.3.1 and added GitHub release-digest retrieval to autoupdate.hash. Official self-extracting NSIS package contains app-64.7z; existing Scoop hook extracts and validates Wingetix.exe and resources/app.asar. Classified Portable. |

##### Not added

| Project | Finding | Decision |
| --- | --- | --- |
| [3otxe/taqueria](https://github.com/3otxe/taqueria) | Official setup is a Rust executable, not an archive or recognized Inno/NSIS package. Source fixes destination at %LOCALAPPDATA%\\Programs\\taqueria, creates shortcuts and uninstall registration, and exposes no documented silent/custom-path mode. | Not added. It cannot be installed inside Scoop's managed app directory through a supported unattended command; no portable app EXE release is published. |

##### Windows and cross-platform status

All six projects have a Windows build or Windows release asset. DiyarDesk also supports Linux, macOS and Android tablets; it is not a non-Windows-only project. No submitted project required a separate non-Windows-only exclusion note.

##### Verification

- Windows inspection workflow verified all six official release SHA-256 values and identified installer types using Detect It Easy.
- Scoop 0.6.0 successfully extracted MaGrouper Classic via innosetup: true and found TaskbarGroups.App.exe.
- The OurWallpaper ZIP passed 7-Zip integrity testing and extracted with its main executable at the archive root.
- The dedicated Scoop lifecycle workflow was extended to install and verify the five manifest entries, including files and Start Menu shortcuts, and uninstall them afterward.
- PR: [kirobucket #488](https://github.com/kiro5678/kirobucket/pull/488).

#### Consolidated result for the submitted folder-icon list — 2026-12-17

- The submitted URLs resolve to 13 unique repositories after removing repeated links. Existing manifests were reused, including FolderSkin 0.1.14; no duplicates were added.
- Added and merged two Windows customization manifests in [kirobucket PR #490](https://github.com/kiro5678/kirobucket/pull/490): `dosye` 1.1.0 and `win-11-folder-colors` pinned to commit `c36e37b`.
- Dosye uses the official Python source build, not the upstream PyInstaller one-file EXE. Python 3.12, PySide6 and Pillow are Scoop-managed; app configuration is persisted under Scoop.
- Win 11 Folder Colors uses Scoop-managed Python 3.12 and Resource Hacker. Its color-change operation is user-triggered, elevated and modifies the protected Windows folder-resource file; installation itself does not modify Windows system files.
- Both manifests passed official-source archive integrity/extraction, pinned SHA-256, Checkver, autoupdate, Windows Scoop install, executable/runtime or palette checks, shortcut checks and clean uninstall. Full patching of the protected Windows resource was intentionally not executed.
- The functional category is the existing **Windows Customization** category. Content repositories such as `folderskin-community` and `png-convert-icons` remain non-app assets, not standalone Scoop manifests.

#### Two Inkwell Markdown editors — 2026-12-17


The two submitted GitHub URLs are separate Windows desktop applications with the same project name. Both were added as portable Scoop manifests, using developer-qualified manifest filenames to avoid a name collision.

| Project | Manifest | Version | Windows package |
| --- | --- | --- | --- |
| [coros-hq/inkwell](https://github.com/coros-hq/inkwell) | [inkwell-coros-hq](https://github.com/kiro5678/kirobucket/blob/master/bucket/inkwell-coros-hq.json) | 3.2.1 | Official portable ZIP; Scoop extracts `inkwell-portable` and persists the adjacent `data` directory. |
| [4worlds4w-svg/inkwell](https://github.com/4worlds4w-svg/inkwell) | [inkwell-4worlds4w-svg](https://github.com/kiro5678/kirobucket/blob/master/bucket/inkwell-4worlds4w-svg.json) | 1.5.2 | Official Windows x64 ZIP; copied from the existing [Scoop Extras manifest](https://github.com/ScoopInstaller/Extras/blob/master/bucket/inkwell.json). |

###### Manifest and package verification

- `inkwell-coros-hq` uses `inkwell_v3.2.1_x64-portable.zip`, SHA-256 `ef88c2d31f6ae6ec0b2c5a16947671d5cf5c8b44c376711369b32a10ae50f5b2`.
- `inkwell-4worlds4w-svg` uses `inkwell-windows-x64-v1.5.2.zip`, SHA-256 `6aa670696ec22da09e67d262c61a85e439a2ca470bfa182ac6469c04cfd0d797`.
- Both manifests include GitHub Checkver, autoupdate URLs, release-API JSONPath SHA-256 extraction, and distinct Start Menu shortcuts.
- The pull-request archive validator downloaded both ZIPs, confirmed both SHA-256 values, confirmed the second archive's `inkwell.exe` shortcut target and the first archive's `inkwell-portable` extraction directory and executable path; zero archive failures.
- Forced Scoop autoupdate validation exercised both update paths and extracted the exact matching SHA-256 value from each GitHub release API response; zero failures.
- PR validation reported `Lint`, `Description`, `License`, `Hashes`, `Checkver`, `Autoupdate`, and `Autoupdate Hash Extraction` as true for both manifests.
- [kirobucket PR #491](https://github.com/kiro5678/kirobucket/pull/491) was merged with squash commit [`b7e9e012e03ed7e6c0de87d7ec243d6f8017243a`](https://github.com/kiro5678/kirobucket/commit/b7e9e012e03ed7e6c0de87d7ec243d6f8017243a).
- [Post-merge archive validation](https://github.com/kiro5678/kirobucket/actions/runs/49962001374) passed. The full [Manifest Pipeline](https://github.com/kiro5678/kirobucket/actions/runs/49962001518), including the real Scoop install lifecycle, was still running when this log entry was written; no full install/uninstall success is claimed here.

###### Category and platform coverage

- Both manifests are assigned to the existing **Notes & Knowledge** category.
- Both projects publish Windows builds and also support macOS/Linux. Neither is a non-Windows-only project, so no platform exclusion note is required.

###### Final validation update — 2026-12-17

The full Windows Scoop installation tests have now passed for both manifests; this supersedes the earlier note that the lifecycle tests were still running.

- [Full Scoop install — inkwell-4worlds4w-svg](https://github.com/kiro5678/kirobucket/actions/runs/49962255103): PASS. Scoop downloaded the official 18.0 MiB ZIP, verified SHA-256, extracted it, linked the current directory, created the Start Menu shortcut, and confirmed 3 installed files.
- [Full Scoop install — inkwell-coros-hq](https://github.com/kiro5678/kirobucket/actions/runs/49962699453): PASS. Scoop downloaded the official 9.2 MiB portable ZIP, verified SHA-256, extracted `inkwell-portable`, linked the current directory, created the Start Menu shortcut, persisted `data`, and confirmed 4 installed files.
- [Checkver validation for inkwell-4worlds4w-svg](https://github.com/kiro5678/kirobucket/actions/runs/49962074284) and [inkwell-coros-hq](https://github.com/kiro5678/kirobucket/actions/runs/49962511872): both passed.
- [Post-merge autoupdate validation for inkwell-4worlds4w-svg](https://github.com/kiro5678/kirobucket/actions/runs/49962395252) and [inkwell-coros-hq](https://github.com/kiro5678/kirobucket/actions/runs/49962799428): both passed.
- [Post-merge archive validation for inkwell-4worlds4w-svg](https://github.com/kiro5678/kirobucket/actions/runs/49962165998) and [inkwell-coros-hq](https://github.com/kiro5678/kirobucket/actions/runs/49962607264): both passed with zero archive/path failures.
- The pull-request checks, including lint, description, license, source hashes, Checkver, autoupdate and autoupdate hash extraction, also passed before [kirobucket PR #491](https://github.com/kiro5678/kirobucket/pull/491) was merged.
- The sequential post-merge [Manifest Pipeline](https://github.com/kiro5678/kirobucket/actions/runs/49962001518) and regenerated [manifest documentation workflow](https://github.com/kiro5678/kirobucket/actions/runs/49962289178) had not yet reported their final conclusions when this update was written. The individual manifest checks and full Scoop install lifecycles above are already green.

### 2026-12-18 review

This review covers the 12 repositories submitted for Scoop manifest creation. Existing matching manifests were retained. Only one new manifest was added; projects without a suitable Windows package were documented rather than forced into a misleading portable or installer manifest.

#### Project results

| Upstream project | Result in KiroBucket | Decision |
| --- | --- | --- |
| [gtsteffaniak/filebrowser](https://github.com/gtsteffaniak/filebrowser) | [`filebrowser.json`](https://github.com/kiro5678/kirobucket/blob/master/bucket/filebrowser.json) | Existing manifest matches FileBrowser Quantum. It packages the standalone Windows server executable; it is not a native Explorer-style desktop GUI. |
| [bsreeram08/folico](https://github.com/bsreeram08/folico) | No Windows manifest | Native macOS SwiftUI/Finder folder-icon utility. No Windows build is published. |
| [second-light/Sidelight](https://github.com/second-light/Sidelight) | [`sidelight.json`](https://github.com/kiro5678/kirobucket/blob/master/bucket/sidelight.json) | Existing matching Windows portable ZIP manifest. |
| [prajwal-svm/folderskin](https://github.com/prajwal-svm/folderskin) | [`folderskin.json`](https://github.com/kiro5678/kirobucket/blob/master/bucket/folderskin.json) | Existing matching manifest uses the official Windows x64 NSIS setup, directed into Scoop's version directory. No verified portable archive is published. Its lifecycle test was already implemented and passed. |
| [Jackpison/RcloneExplorer](https://github.com/Jackpison/RcloneExplorer) | [`rclone-explorer.json`](https://github.com/kiro5678/kirobucket/blob/master/bucket/rclone-explorer.json) | Existing matching portable ZIP manifest. Upstream also maintains its own Scoop manifest and packaging workflow. Current upstream release checked: 5.5.1. |
| [L-at-nnes/FolderHighlight](https://github.com/L-at-nnes/FolderHighlight) | [`folderhighlight.json`](https://github.com/kiro5678/kirobucket/blob/master/bucket/folderhighlight.json) | Existing manifest matches this exact repository and its standalone Windows executable. |
| [mohammadjafari-dev/folder-icon-maker](https://github.com/mohammadjafari-dev/folder-icon-maker) | [`folder-icon-maker-mohammadjafari-dev.json`](https://github.com/kiro5678/kirobucket/blob/master/bucket/folder-icon-maker-mohammadjafari-dev.json) | Existing matching portable ZIP manifest. The unqualified `folder-icon-maker.json` belongs to a different developer/project (`garfiewlolz/folder-icon-maker`), so it is not a duplicate. |
| [Paving-Base/APK-Installer](https://github.com/Paving-Base/APK-Installer) | No new manifest | The latest GitHub release checked is v0.1.28 and publishes MSIX packages. Upstream installation instructions require sideloading and importing a certificate into the Local Computer Trusted Root Certification Authorities store. This is not a standalone extraction-only app deployment. |
| [mvxine/EndTask10](https://github.com/mvxine/EndTask10) | [`EndTask10.json`](https://github.com/kiro5678/kirobucket/blob/master/bucket/EndTask10.json) | Added as a Portable package from the official x64 ZIP, with `extract_dir: build/bin/Release`, Start Menu shortcut, Checkver, Autoupdate, pinned SHA-256, and a pre-uninstall hook to unload the Explorer DLL. |
| [jlahijani/TaskbarIconOverlay](https://github.com/jlahijani/TaskbarIconOverlay) | No new manifest | The v2.0.0 Windows ZIP requires the .NET 8 Desktop Runtime. The currently available Scoop Extras Windows Desktop Runtime manifests provide newer .NET 10/11 versions, not the required .NET 8 runtime. No compatible runtime dependency was found in the checked Main/Extras buckets; packaging it without that dependency would be incomplete. |
| [0xCodez/DuoDesk](https://github.com/0xCodez/DuoDesk) | No new manifest | The Windows release is an NSIS per-machine installer, not a portable archive. Its installer changes Windows Firewall rules, an HKLM WebClient file-size setting, and certificate trust state, and may install virtual-camera/AppX components. The uninstaller removes several integrations but does not restore the original HKLM WebClient setting. A Scoop manifest would need a robust rollback for system changes; it was not created. |
| [still-app/still](https://github.com/still-app/still) | [`still-still-app.json`](https://github.com/kiro5678/kirobucket/blob/master/bucket/still-still-app.json) | Existing matching Windows portable ZIP manifest. |

#### EndTask10 manifest details

- Upstream release: [v1](https://github.com/mvxine/EndTask10/releases/tag/v1), published 2026-05-10.
- Official archive: `EndTask10-v1-x64.zip`.
- SHA-256: `01bcc1f0215fd8b9fd756fc084ed470829b583373a5cc2ec50378c3dc1008bc4`.
- The archive places `EndTask10Launcher.exe` and `EndTask10Hook.dll` under `build/bin/Release`; the manifest's `extract_dir` maps those files to the Scoop app root.
- The vendor `setup.bat` was deliberately not used: it copies files to a fixed LocalAppData path and registers a startup Run value. The launcher can load the adjacent DLL directly from the Scoop-managed app directory.
- `pre_uninstall` invokes the launcher's `/unload` command before Scoop removes the app directory.
- The app injects a DLL into `explorer.exe`; the manifest includes a brief warning because security software may flag this behavior. The GitHub workflow does not launch the app on the runner.

#### Pull request and verification

- [KiroBucket PR #498](https://github.com/kiro5678/kirobucket/pull/498) was merged by squash.
- Merge commit: [`9b5c31167ad59db7c490f258befcf536aedabfa0`](https://github.com/kiro5678/kirobucket/commit/9b5c31167ad59db7c490f258befcf536aedabfa0).
- [EndTask10 Scoop lifecycle test](https://github.com/kiro5678/kirobucket/actions/runs/50322528923) passed: forced Checkver, official archive SHA-256 and file layout, Scoop install, Start Menu shortcut target, and uninstall cleanup.
- [Scoop Autoupdate Validation](https://github.com/kiro5678/kirobucket/actions/runs/50322528633) passed.
- [Archive path validation](https://github.com/kiro5678/kirobucket/actions/runs/50322528589) passed.
- [Workflow lint](https://github.com/kiro5678/kirobucket/actions/runs/50322528610), [PR handler](https://github.com/kiro5678/kirobucket/actions/runs/50322528645), and [PR-title lint](https://github.com/kiro5678/kirobucket/actions/runs/50322691703) passed.


#### Additional requested batch — 2026-12-18

This batch contains the nine links submitted on 2026-12-18. Six new manifests were prepared; two existing manifests were retained; one Android TV-only project has no Windows package.

| Upstream project | KiroBucket manifest | Decision |
| --- | --- | --- |
| [misutesu-desu/swift-explorer](https://github.com/misutesu-desu/swift-explorer) | [`swift-explorer.json`](https://github.com/kiro5678/kirobucket/blob/master/bucket/swift-explorer.json) | Copied the publisher's existing manifest from [misutesu-desu/scoop-bucket](https://github.com/misutesu-desu/scoop-bucket/blob/main/bucket/swift-explorer.json). The official Windows asset is the standalone `SwiftExplorer.exe`; added the official release API digest to Autoupdate. |
| [VinceGHER/openwren](https://github.com/VinceGHER/openwren) | [`openwren.json`](https://github.com/kiro5678/kirobucket/blob/master/bucket/openwren.json) | Nonportable. The official Windows download is a Tauri NSIS setup executable, not a portable ZIP. The manifest runs the vendor setup silently into Scoop's app directory and calls its uninstaller on removal. |
| [abhayraghuwanshi/cooldesk-extension](https://github.com/abhayraghuwanshi/cooldesk-extension) | Existing [`cooldesk.json`](https://github.com/kiro5678/kirobucket/blob/master/bucket/cooldesk.json) and [`cooldesk-msi.json`](https://github.com/kiro5678/kirobucket/blob/master/bucket/cooldesk-msi.json) | No duplicate created. Both existing manifests already target release 2.0.22, the current release checked on 2026-12-18. |
| [Arshad-Kamal/Nuvio-KE](https://github.com/Arshad-Kamal/Nuvio-KE) | None | Android TV only. The release provides ARM64 and ARMv7 APKs; no Windows installer or executable is published. No Windows manifest was created. |
| [madkmedia/Bevel95](https://github.com/madkmedia/Bevel95) | Existing [`bevel95.json`](https://github.com/kiro5678/kirobucket/blob/master/bucket/bevel95.json) | No duplicate created. The existing portable ZIP manifest already targets release 0.3.0, published 2026-12-17, and uses its published SHA-256. |
| [v7ren/solinear](https://github.com/v7ren/solinear) | [`Solinear.json`](https://github.com/kiro5678/kirobucket/blob/master/bucket/Solinear.json) | Nonportable. The only official Windows download is an MSI. Its WiX fragment manages the Solinear services during install, upgrade, and removal, so extracting the MSI would bypass required installer actions. The manifest runs MSI install/uninstall and directs program files to the Scoop directory. |
| [patricks77/WinGetCatalogue](https://github.com/patricks77/WinGetCatalogue) | [`WinGetCatalogue.json`](https://github.com/kiro5678/kirobucket/blob/master/bucket/WinGetCatalogue.json) | Portable ZIP. The archive is documented to include the .NET and Windows App SDK runtimes; the manifest uses the archive rather than its optional MSI. Some features still rely on Microsoft's WinGet/App Installer being present. |
| [patricks77/BlocNote](https://github.com/patricks77/BlocNote) | [`BlocNote.json`](https://github.com/kiro5678/kirobucket/blob/master/bucket/BlocNote.json) | Portable ZIP. The upstream release includes the .NET and Windows App SDK runtimes. WebView2 is required for Markdown preview and printing when it is not already installed. |
| [pietruh00s/GlyphHue](https://github.com/pietruh00s/GlyphHue) | [`GlyphHue.json`](https://github.com/kiro5678/kirobucket/blob/master/bucket/GlyphHue.json) | Portable ZIP for Windows 11 x64. A short uninstall note reminds users to turn off Explorer icon changes and wait for the originals to be restored before removing the app. |

##### Release SHA-256 values

- Swift Explorer 0.10.0 `SwiftExplorer.exe`: `8678759ab561c602ddcf093f930782c8d7505f0d2fe1e26d6891d4bc2635f752`.
- OpenWren 0.2.1 `OpenWren_0.2.1_x64-setup.exe`: `5317135fe27740f3c90e968b5a7af0ab10617553a9e6b352840e6b9ed820ebf5`.
- Solinear 0.3.0 `Solinear-windows.msi`: `62622fe84e322d16c7c5b95e6979fb9d2cd2cc3827e3505303d1b09996d04e35`.
- WinGetCatalogue 0.1.6 `WinGetCatalogue-0.1.6-win-x64-portable.zip`: `f0935b14654b19515d78340221221fbe5ac95ed3a6682b61e85ad6c29c465ac9`.
- BlocNote 1.0.0 `BlocNote-win-x64-portable.zip`: `c3bdebe30e48438a49506d2a323859245c4c39262bb978d3379a43f1cee2dfb7`.
- GlyphHue 1.0.0 `GlyphHue-win-x64.zip`: `2957e7b595411d93058a83079a38c04d65c435f5bca0d03457ff123cb1461ca1`.

##### Portability decisions

- Swift Explorer, WinGetCatalogue, BlocNote, and GlyphHue use their official standalone Windows executable or portable ZIP.
- OpenWren uses its official per-user NSIS setup because no Windows portable archive is published.
- Solinear uses the official MSI because its WiX service lifecycle must run; it is not treated as a portable MSI extraction.
- Nuvio-KE is recorded as Android TV-only and intentionally has no Scoop manifest.
- Existing CoolDesk and Bevel95 manifests were retained rather than duplicated.

##### Validation results

- [KiroBucket PR #504](https://github.com/kiro5678/kirobucket/pull/504) was squash-merged as commit [`d3a621f`](https://github.com/kiro5678/kirobucket/commit/d3a621fc9466b534ae71223819039d10d4b187fe).
- [Manifest archive validation](https://github.com/kiro5678/kirobucket/actions/runs/50342134568) passed after correcting GlyphHue's `extract_dir` to `GlyphHue`.
- [Scoop Autoupdate Validation](https://github.com/kiro5678/kirobucket/actions/runs/50342134466) passed for all six new manifests; all six forced update paths were exercised.
- [Requested Manifest Scoop Installation Tests](https://github.com/kiro5678/kirobucket/actions/runs/50343556047) passed all six Windows Scoop installations. The workflow confirmed a non-empty installed file inventory and creation of the declared Start Menu shortcut for each manifest. File counts reported: BlocNote 526, Swift Explorer 3, OpenWren 5, WinGetCatalogue 309, GlyphHue 460, and Solinear 1,574.
- The dedicated installation test installs each manifest but does not launch the applications or run `scoop uninstall`; uninstall behavior was therefore not verified by this run.
- The repository's serial Manifest Pipeline could not dispatch its child `scoop-checkver-validation.yml` workflow because GitHub returned `403 API rate limit exceeded for installation` ([push run](https://github.com/kiro5678/kirobucket/actions/runs/50342420368)). Retrying the pipeline encountered the same limit. This was an Actions API dispatch failure, not a manifest failure. The direct reusable installation workflow was added and merged through [PR #506](https://github.com/kiro5678/kirobucket/pull/506), bypassing that dispatch dependency.
- The generic PR file-detection workflow also encountered the same GitHub App installation rate limit on the original manifest PR; the later workflow PR's file detection succeeded.

### 2026-12-19 review

This review covers the five repositories submitted for Scoop manifest work. Four matching manifests already existed in KiroBucket and were updated in place; no duplicate manifest files were created. The remaining project publishes an Android APK only and is documented without a Windows package.

#### Project results

| Upstream project | KiroBucket result | Package and decision |
| --- | --- | --- |
| [apixelsnet/huedra](https://github.com/apixelsnet/huedra) | [`huedra-apixelsnet.json`](https://github.com/kiro5678/kirobucket/blob/master/bucket/huedra-apixelsnet.json) — updated | Portable Windows x64 ZIP, v1.3.1. The upstream README identifies `huedra.exe` as the app. Upstream source confirms that a `portable` file beside the executable switches settings/log paths to the app folder; the Scoop manifest creates this marker and persists `data`. The official upstream Scoop manifest was checked as a reference. |
| [gabrielmfern/Calculator](https://github.com/gabrielmfern/Calculator) | [`calculator-gabrielmfern.json`](https://github.com/kiro5678/kirobucket/blob/master/bucket/calculator-gabrielmfern.json) — updated | Standalone Windows `Calculator.exe`, v0.2.0; no installer. Kept the official single-file executable and corrected automatic hash extraction to strip the GitHub API `sha256:` digest prefix. |
| [rheme18/WinIsland](https://github.com/rheme18/WinIsland) | [`winisland-rheme18.json`](https://github.com/kiro5678/kirobucket/blob/master/bucket/winisland-rheme18.json) — updated | Windows Inno Setup 6.7+ package, v0.9.15. `innosetup: true` extracts the payload into the Scoop version directory without running the vendor setup. The optional desktop icon and post-install launch actions are skipped; its Inno script has no Registry section. The installer language picker is also skipped. **Formal portability status remains Review** until first-launch behavior, notifications, media controls, and system integrations are tested. |
| [vastadev/vantel](https://github.com/vastadev/vantel) | [`vantel.json`](https://github.com/kiro5678/kirobucket/blob/master/bucket/vantel.json) — updated | Windows Inno Setup package, v2.1.2. The manifest extracts the app into Scoop and creates the upstream `sin-actualizaciones-auto` marker, which the application source explicitly checks to disable its built-in updater. Scoop remains the update authority. Updated the description and SPDX license to GPL-3.0. |
| [sunraku-dev7/handset-store](https://github.com/sunraku-dev7/handset-store) | No Windows manifest | Android-only Kotlin/Jetpack Compose application. The v1.0.1 release contains `handset-store-v1.0.1.apk`; no Windows executable, archive, MSI, or setup package is published. Excluded from KiroBucket. |

#### Official release checks

| Project | Version | Official Windows asset | SHA-256 |
| --- | ---: | --- | --- |
| Huedra | 1.3.1 | `huedra-1.3.1-windows-x64.zip` | `51c87d8443592db4d6f8ca6f6480d3bb0ee3ac2901a1d9a58c1ed1311bd7b40a` |
| Calculator | 0.2.0 | `Calculator.exe` | `17a336edb73a8833c6116bc2bbb3b9bbd12d04b7d0754d4352e4a9acfd3bdf9f` |
| WinIsland | 0.9.15 | `WinIsland-Setup-0.9.15.exe` | `54d4ca9d4c39aae73587af800dbcb12062ead7db29c211919ef06028d637d88b` |
| Vantel | 2.1.2 | `Vantel-Setup.exe` | `f01a6d9d4a22293eb36e413c0834f5e77e027c9399ec40ed0fead0303670f4db` |
| Handset Store | 1.0.1 | `handset-store-v1.0.1.apk` (Android only) | `81a798ea1ebe37003626f51cab2d7c9d4988d597fae2e9c9e17eba0a13a9d507` |

Huedra, Calculator, and Vantel are classified Portable. WinIsland's Inno Setup payload is extracted into Scoop without running the vendor installer, but its formal portability inventory remains Review until first-launch and runtime integrations are tested. Its optional desktop icon and post-install launch actions are skipped, and its installer script has no Registry section. No vendor installer is executed for these four packages. No manifest was created for the Android-only application.

#### Duplicate review

- Huedra's official repository already contains `extras/packaging/scoop/huedra.json`; it was reviewed as the upstream manifest reference. The KiroBucket manifest was retained and aligned with the upstream executable, release URL, digest, and update channel.
- The four existing KiroBucket manifests were updated in place. The Calculator, WinIsland, and Vantel searches did not identify another exact matching manifest to copy from the checked public bucket results.
- No manifest was created for Handset Store.

#### Validation

KiroBucket PR [#508](https://github.com/kiro5678/kirobucket/pull/508) was squash-merged successfully. Merge commit: [`b1d0644d41fe1788c44abbe1c77fa633e8d75347`](https://github.com/kiro5678/kirobucket/commit/b1d0644d41fe1788c44abbe1c77fa633e8d75347).

- [Scoop Autoupdate Validation](https://github.com/kiro5678/kirobucket/actions/runs/50488731968): passed.
- [Manifest archive validation](https://github.com/kiro5678/kirobucket/actions/runs/50488731922): passed.
- [Workflow lint](https://github.com/kiro5678/kirobucket/actions/runs/50488731960): passed.
- [PR title validation](https://github.com/kiro5678/kirobucket/actions/runs/50488731939): passed.
- [Pull Request Handler](https://github.com/kiro5678/kirobucket/actions/runs/50488731920): passed.
- [Windows Scoop install/uninstall test](https://github.com/kiro5678/kirobucket/actions/runs/50488731929): passed. Eleven desktop apps installed and uninstalled; executable and shortcut targets, Huedra portable marker/data junction, Vantel updater marker, persisted-data survival, and cleanup were checked.

#### Additional requested projects — 2026-12-19

| Project | Manifest | Version | Windows package | SHA-256 |
| --- | --- | --- | --- | --- |
| Turbo Reader | `bucket/turbo-reader.json` (existing) | 0.39.0 | `Turbo.Reader_0.39.0_x64_portable.zip` | `99f29f85542a889f34710f76edefe6bdff9d082d1709aa6444c8a125c82de8e7` |
| Reims-Go | `bucket/reims-go.json` (updated) | 0.3.0 | `reims-go-v0.3.0-windows-amd64.zip` | `681f210e31b7217f2539c6589907da4eee9f9c4e6b39b96bf4337207d7018270` |
| MyXterm | `bucket/myxterm.json` (new) | 0.1.3 | `myxterm-windows-x86_64-v0.1.3.zip` | `22a6a2b4e8c0495b86b565c488c8ef7094664cfd69149e4cef325e41396c06be` |
| ClipRec | `bucket/cliprec.json` (new) | 0.4.2 | `cliprec.exe` | `e4a7128bb0d34bda89787b3d8b5b52cdecbb8508f68ebd3cbea0b5a64a0fbf18` |
| TubeHaus | `bucket/tubehaus.json` (new) | 3.0.0 | `TubeHaus-3.0.0-win-x64-portable.zip` / `TubeHaus-3.0.0-win-arm64-portable.zip` | `f01270453b49499e57e809e08839316fa0fb30106faa1752ebbdc452d851027e` / `c4e3377e16e305b60edd267d4bb1a1ad58bab475079a59d0405ce0a9735219ee` |

##### Duplicate and source review

- Turbo Reader already existed in KiroBucket and exactly matched the upstream Scoop manifest in `t21dev/scoop-bucket`; it was retained and added to the category index.
- Reims-Go already existed in KiroBucket. Its existing portable ZIP manifest was retained; the license was corrected to Apache-2.0 from the upstream `LICENSE` file.
- MyXterm and TubeHaus had upstream Scoop manifests in `adramelech/scoop-bucket` and `biolend83/tubehaus`; their official portable ZIP configurations were used as the starting point.
- ClipRec is a different project from the existing `cliprecorder` manifest. Its standalone `cliprec.exe` was chosen instead of `ClipRec-Setup.exe`, which performs an application install. No license file was published in its source repository; the manifest records the license as Unknown rather than blocking the package.

##### Packaging decisions

All five projects publish Windows binaries. MyXterm and TubeHaus use portable ZIPs, Turbo Reader and Reims-Go use portable ZIPs already represented in KiroBucket, and ClipRec uses its standalone executable. TubeHaus includes separate x64 and ARM64 archives. Reims-Go requires hardware virtualization and a Vulkan-capable discrete GPU. MyXterm preserves its `data` folder through Scoop persistence; Turbo Reader already does the same.

##### Validation

KiroBucket PR [#509](https://github.com/kiro5678/kirobucket/pull/509) was squash-merged successfully. Merge commit: [`a2aef500ef71b5bc583b12c6322f179a8d23a9a0`](https://github.com/kiro5678/kirobucket/commit/a2aef500ef71b5bc583b12c6322f179a8d23a9a0).

###### Windows Scoop lifecycle test

- [Dedicated five-manifest install/verify/uninstall test](https://github.com/kiro5678/kirobucket/actions/runs/50506992959): passed. Turbo Reader, Reims-Go, MyXterm, ClipRec and TubeHaus installed. Executable paths, Start Menu shortcuts, persisted-data folders and uninstall cleanup were verified.
- The same dedicated workflow also passed Scoop manifest formatting, SHA-256 structure checks, `checkver` and `autoupdate` tests for all five manifests.

###### Post-merge checks by changed manifest

All listed workflows completed successfully on the post-merge master history. The unrelated Excavator commit changed only three other manifests; it did not modify the requested projects.

| Manifest | checkver | Archive extraction | Full Scoop install | Autoupdate |
| --- | --- | --- | --- | --- |
| ClipRec | [PASS](https://github.com/kiro5678/kirobucket/actions/runs/50508358014) | [PASS](https://github.com/kiro5678/kirobucket/actions/runs/50508432338) | [PASS](https://github.com/kiro5678/kirobucket/actions/runs/50508504511) | [PASS](https://github.com/kiro5678/kirobucket/actions/runs/50508611088) |
| MyXterm | [PASS](https://github.com/kiro5678/kirobucket/actions/runs/50508669068) | [PASS](https://github.com/kiro5678/kirobucket/actions/runs/50508743801) | [PASS](https://github.com/kiro5678/kirobucket/actions/runs/50508818024) | [PASS](https://github.com/kiro5678/kirobucket/actions/runs/50508906146) |
| Reims-Go | [PASS](https://github.com/kiro5678/kirobucket/actions/runs/50508984276) | [PASS](https://github.com/kiro5678/kirobucket/actions/runs/50509056282) | [PASS](https://github.com/kiro5678/kirobucket/actions/runs/50509111169) | [PASS](https://github.com/kiro5678/kirobucket/actions/runs/50509213418) |
| TubeHaus | [PASS](https://github.com/kiro5678/kirobucket/actions/runs/50509294762) | [PASS](https://github.com/kiro5678/kirobucket/actions/runs/50509384652) | [PASS](https://github.com/kiro5678/kirobucket/actions/runs/50509441184) | [PASS](https://github.com/kiro5678/kirobucket/actions/runs/50509549061) |

Turbo Reader already existed and was retained without duplication; it was included in the five-manifest PR lifecycle workflow above.

###### Repository-level validation and documentation

- [GitHub Actions workflow validation](https://github.com/kiro5678/kirobucket/actions/runs/50507155781): passed.
- [Push-triggered archive validation](https://github.com/kiro5678/kirobucket/actions/runs/50507155821): passed.
- [Manifest newline normalization](https://github.com/kiro5678/kirobucket/actions/runs/50507155852): passed.
- [Logs repository documentation refresh](https://github.com/kiro5678/kirobucket-logs/actions/runs/50507271472): passed.
- [Repository-dispatch generated documentation refresh](https://github.com/kiro5678/kirobucket/actions/runs/50507289833): passed. The resulting main-branch `categories/manifests.md` contains all five manifests, and `categories/manifest-portability.md` includes the three newly added manifests as Portable (1,786 Portable / 23 Nonportable / 115 Review / 1,924 total).

The first push-triggered [Update Manifest Documentation](https://github.com/kiro5678/kirobucket/actions/runs/50507155827) attempt failed while rebasing generated inventory files over a concurrent documentation update. A separate repository-dispatch refresh then completed successfully, and the generated inventory and portability totals were verified on `kirobucket-logs/main`.

The first push-triggered aggregate [Manifest Pipeline](https://github.com/kiro5678/kirobucket/actions/runs/50507155792) completed with a failure in its final generic CI stage, after all four changed manifests had passed their individual checkver, archive, Scoop install and autoupdate stages. The CI failure was unrelated to this batch: the repository-wide trailing-whitespace test identified three whitespace-only blank lines in `bucket/intelligent-terminal.json`.

That unrelated CI issue was fixed in KiroBucket PR [#510](https://github.com/kiro5678/kirobucket/pull/510), squash-merged as [`9173ed20becf37fa3ec2b5b25e8bd10b10643a5f`](https://github.com/kiro5678/kirobucket/commit/9173ed20becf37fa3ec2b5b25e8bd10b10643a5f). The same PR also filled three previously empty fixed-XAML autoupdate hash entries using the SHA-256 values already present in the validated current manifest. All PR checks passed: [Pull Request Handler](https://github.com/kiro5678/kirobucket/actions/runs/50510318989), [Lint](https://github.com/kiro5678/kirobucket/actions/runs/50510317714), [archive validation](https://github.com/kiro5678/kirobucket/actions/runs/50510317791), [six-app Scoop install/verify/uninstall](https://github.com/kiro5678/kirobucket/actions/runs/50510317719), and [autoupdate validation](https://github.com/kiro5678/kirobucket/actions/runs/50510317745).

After that merge, [push-triggered archive validation](https://github.com/kiro5678/kirobucket/actions/runs/50510510500), [newline normalization](https://github.com/kiro5678/kirobucket/actions/runs/50510510543), and [Scoop Autoupdate Validation](https://github.com/kiro5678/kirobucket/actions/runs/50510511045) passed. The push-triggered [Manifest Pipeline](https://github.com/kiro5678/kirobucket/actions/runs/50510510488) was cancelled while an older workflow-dispatch pipeline remained active; the retry of the original aggregate run is pending behind that active run. The individual requested-manifest validation results above remain successful. An earlier separate manual pipeline run also reported an archive-path issue in `neuber-security-task-manager`, which is outside this batch.
