# Additional folder-icon project review — 2026-12-17

This report supplements [the 2026-12-16 review](reviewed-github-projects-2026-12-16.md). Projects already classified there are not repeated here. Repeated URLs in the submitted list were reviewed once.

## Added or proposed for the Windows Scoop bucket

| Project | Result |
| --- | --- |
| [prajwal-svm/folderskin](https://github.com/prajwal-svm/folderskin) | Added as [`folderskin`](https://github.com/kiro5678/kirobucket/blob/master/bucket/folderskin.json), version 0.1.14. The official Windows x64 NSIS setup is used because no verified portable archive is published. Scoop directs the NSIS installation into its managed version directory. The lifecycle test passed, including Checkver, SHA-256, installation, executable and shortcut checks, and clean uninstall. |
| [ZetlHNem/FolderMarker](https://github.com/ZetlHNem/FolderMarker) | Proposed in [kirobucket PR #530](https://github.com/kiro5678/kirobucket/pull/530) as [`foldermarker`](https://github.com/kiro5678/kirobucket/blob/fix/folder-icons-manifests-2026-12-24/bucket/foldermarker.json) 3.3.0. The official Inno payload is extracted by Scoop; the vendor installer is not executed. The manifest adds current-user classic Explorer commands and redirects `%LOCALAPPDATA%\\FolderMarker` into Scoop persist. It intentionally skips machine-level certificate trust and the modern MSIX shell extension. Windows install, CLI set/clear, Explorer registration, shortcut, data junction and uninstall cleanup passed. |
| [EasyXploit/Foldicon](https://github.com/EasyXploit/Foldicon) | Proposed in [kirobucket PR #530](https://github.com/kiro5678/kirobucket/pull/530) as [`foldicon`](https://github.com/kiro5678/kirobucket/blob/fix/folder-icons-manifests-2026-12-24/bucket/foldicon.json) 1.0.0 for x64 and ARM64. Scoop extracts the official Inno payload without running vendor setup, imports no machine-level development certificate, and registers only a current-user classic Explorer command. Settings/cache are linked into Scoop persist. Windows installation, Explorer registration, shortcut, persist junction and uninstall cleanup passed. |
| [cleitinhodev/dosye](https://github.com/cleitinhodev/dosye) | Added as [`dosye`](https://github.com/kiro5678/kirobucket/blob/master/bucket/dosye.json) 1.1.0 from the official source ZIP (SHA-256 `0a6ae54b5c57d8147b3594b606ac93eb5762d239e1da0d0b554377c2d9f70890`). The upstream Windows EXE is PyInstaller one-file and was deliberately not used because of TEMP extraction. The documented Python source build uses Scoop-managed Python 3.12, with PySide6/Pillow installed under the Scoop app directory and Dosye's APPDATA redirected into Scoop persist. Classified Portable; source runtime, version command, shortcut and clean uninstall passed on Windows. PR [#490](https://github.com/kiro5678/kirobucket/pull/490). |
| [TriptoAfsin/win-11-folder-colors](https://github.com/TriptoAfsin/win-11-folder-colors) | Added as [`win-11-folder-colors`](https://github.com/kiro5678/kirobucket/blob/master/bucket/win-11-folder-colors.json) from pinned commit `c36e37bca6ebf620bad036b739d5fa7b81a00491` (source ZIP SHA-256 `f09bd9ab16853126a37e92246d83193fc3de39f1170c81ee73e156b210ae9e00`). Scoop manages Python 3.12 and Resource Hacker; Pillow, NumPy and pefile install within the app directory, while backup/state persist. Applying a color remains a separate elevated action that replaces the protected Windows `imageres.dll.mun`; the lifecycle test did not run that patch. Classified Portable for installation; dependencies, palettes, shortcuts, and clean uninstall passed. PR [#490](https://github.com/kiro5678/kirobucket/pull/490). |

## Additional Windows projects not added

| Repository | Finding | Decision |
| --- | --- | --- |
| [Peteboii/Prysm-Folder](https://github.com/Peteboii/Prysm-Folder) | The official `Prysm.Folder.exe` is a small self-installing launcher. The README says it installs to the fixed `%LOCALAPPDATA%\\Programs\\Prysm Folder` path; the source does not document a custom install directory or a portable mode. | Do not wrap the launcher in a portable manifest: it would install outside Scoop. Revisit only if upstream provides a supported portable build or documented custom-path install. |
| [gvastethecreator/icon-replacer](https://github.com/gvastethecreator/icon-replacer) | The current v1.0.0-rc.1 Windows candidate is an x64 MSIX signed with a development certificate. Upstream installation instructions require importing that certificate into the LocalMachine TrustedPeople store before installing the MSIX. | Not added. Prerelease package and machine-level certificate trust are unsuitable for an unattended Scoop manifest. |
| [FlyFlexCoder/FolderColor](https://github.com/FlyFlexCoder/FolderColor) | The README documents a Windows 11 MSIX application and machine-wide self-signed certificate trust with UAC. Its release metadata also has a filename/version mismatch (`Release_V1.2.5.8` tag but `FolderColor_Setup1.2.3.8.exe` asset), while the README points to a different `pacomebufquin-coder/Foldify` repository for downloads and source. | Not added. The installer changes machine certificate trust and deploys an MSIX package; upstream repository/release provenance also needs reconciliation. |
| [Ramonvdo/folder-colors](https://github.com/Ramonvdo/folder-colors) | No versioned Windows release asset was found. The setup is path-dependent PowerShell/Explorer menu logic. | No reproducible versioned package to pin. |
| [JacobW2205/DirIco](https://github.com/JacobW2205/DirIco) | The v0.1.0 release publishes `DirIco.exe` (SHA-256 `8d259914c5bfae6423e164fc8b03f622d4aedb74f4bba20543dd3a751080d0ae`). The repository contains `main.py` and `pyproject.toml` with PyInstaller only as a development dependency, but no release workflow, build script, or packaging spec that establishes whether the published binary is one-file or onedir. | Remains Review. The binary's release hash is known, but the installed payload/runtime extraction behavior cannot be verified from the source tree; do not create a portable manifest until the Windows asset is inspected and tested. |
| [Malasuerte94/fast-folder-icon](https://github.com/Malasuerte94/fast-folder-icon) | The official `FastFolderIcon-1.1.2-beta.1-win-x64.zip` contains `FastFolderIcon-Setup-1.1.2-beta.1.exe`, a publisher certificate, a licence and a README—not the runnable app payload. The setup elevates, copies the app into LocalAppData and performs publisher-trust/shell-extension registration. | Excluded: the asset named portable is only a setup bundle, not an app ZIP. No Scoop manifest was created. |
| [zorenthdsp/foldo](https://github.com/zorenthdsp/foldo) | Windows release provides `Foldo-Setup.exe`; no verified portable archive or documented Scoop-targetable installer path was found. | Not added as portable; no nonportable manifest was created. |
| [prajwal-svm/folderskin-community](https://github.com/prajwal-svm/folderskin-community) | Community skin packs consumed by FolderSkin, not a separate Windows application. | Content, not a Scoop application. |
| [Oceanitesbibliotist97/FolderHighlight](https://github.com/Oceanitesbibliotist97/FolderHighlight) | The repository has no published GitHub Releases or versioned Windows release asset. The existing `folderhighlight.json` in KiroBucket targets the distinct `L-at-nnes/FolderHighlight` project. | No new manifest. Keep the existing manifest unchanged; this repository needs a verifiable Windows release before it can be packaged. |
| [ramdany7/RightClick-Folder-Icon-Tools](https://github.com/ramdany7/RightClick-Folder-Icon-Tools) | Latest listed asset is `RCFI.Tools.v0.5.x64.zip` (2025-01-01); the README requires password `1234`, then a batch file that writes Explorer context-menu registry entries with UAC approval. GitHub's release metadata does not publish an asset digest. | Review / not added. The encrypted ZIP cannot be handled by the standard Scoop extraction path, and the registry setup plus path-locking instructions do not establish a safe managed install/uninstall lifecycle. |
| [alarifi/Insight-Folder-Icon](https://github.com/alarifi/Insight-Folder-Icon) | v1.13 publishes a portable Windows ZIP with SHA-256 `503efe428a92c3642617407f0a1cf5932dd767d0197c41ba1863e2511826fe84`; the README requires the external .NET 8 Desktop Runtime (x64). The archive's executable layout was not verified. | Review. A manifest would need a verified app entrypoint and a reproducible runtime dependency path; do not assume the framework is bundled. |
| [Bryan-4yuk/coverfold](https://github.com/Bryan-4yuk/coverfold) | v1.0.0 publishes `Coverfold-1.0.0-windows-x64.zip` (SHA-256 `379021ce441a8f164fc660ff87c83a7c603ab675b670c83f462a9d7179c9da7b`). The build script creates `Coverfold.exe` with PyInstaller `--onefile` and places it in the ZIP. | Not added. The executable unpacks its embedded runtime to a temporary `_MEI...` directory on launch, so it fails the no-runtime-TEMP-extraction requirement. |
| [BRF-Tech/filex-folder-colors](https://github.com/BRF-Tech/filex-folder-colors) | A WebAssembly app plugin installed through FileX Admin > Plugins > Apps; it changes folder appearance inside FileX, not Windows Explorer. | Not a standalone Windows application. |

## Not Windows Explorer applications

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

## Existing manifests and duplicate handling

No second manifest was created for projects already present in KiroBucket. The previously reviewed matches include FoliCon (a different Windows project from the submitted macOS repository), FolderHeat, FolderHighlight, FolderHue, FolderTintCM, Folder Colorizer, the developer-specific Folder Icon Maker, Icona, IconMorph, LIBENS Icon Changer, IconPicker, SideWidget, Sidelight, Windows Folder Icon Tool, RcloneExplorer, and CursorPack. See the [2026-12-16 project review](reviewed-github-projects-2026-12-16.md) for the exact manifest paths and portability notes.


## Requested desktop and wallpaper projects — 2026-12-17

### Added or updated in KiroBucket

| Project | Result |
| --- | --- |
| [itsALONE/OurWallpaper](https://github.com/itsALONE/OurWallpaper) | Added as [OurWallpaper](https://github.com/kiro5678/kirobucket/blob/master/bucket/OurWallpaper.json) 1.0.15. The official Windows x64 ZIP passed integrity and extraction tests; ourwallpaper.exe is in the archive root. Classified Portable. |
| [npd1987/MaGrouper-Windows-Taskbar-Groups](https://github.com/npd1987/MaGrouper-Windows-Taskbar-Groups) | Added the free Classic 2.1.99 release as [MaGrouper](https://github.com/kiro5678/kirobucket/blob/master/bucket/MaGrouper.json). Detect It Easy identified Inno Setup. Scoop innosetup extraction installed innounp and extracted the package without running vendor setup; the verified executable is TaskbarGroups.App.exe. Classified Portable. The newer 2.2.x edition is paid and was not selected. |
| [adam0307a/DiyarDesk](https://github.com/adam0307a/DiyarDesk) | Added [DiyarDesk](https://github.com/kiro5678/kirobucket/blob/master/bucket/DiyarDesk.json) 0.5.8 using the official x64 NSIS installer, with /D=$dir. Classified Nonportable: default WebView2 mode requires the runtime, which setup installs when missing; setup also writes user-level shortcut, uninstall and preset-association registrations. The optional Rust/OpenGL mode does not replace default installation requirements. |
| [sameraskar/Rusty-Muse](https://github.com/sameraskar/Rusty-Muse) | Updated existing [muse-wrapper](https://github.com/kiro5678/kirobucket/blob/master/bucket/muse-wrapper.json) 1.1.6. Fixed renamed upstream repository, correct Muse_1.1.6_x64-setup.exe filename and NSIS arguments. Removed the post_install hook that changed user config to disable app updates. Classified Nonportable because Tauri NSIS handles WebView2 Runtime bootstrap when missing. |
| [joselyky/Wingetix](https://github.com/joselyky/Wingetix) | Kept existing [wingetix](https://github.com/kiro5678/kirobucket/blob/master/bucket/wingetix.json) 1.3.1 and added GitHub release-digest retrieval to autoupdate.hash. Official self-extracting NSIS package contains app-64.7z; existing Scoop hook extracts and validates Wingetix.exe and resources/app.asar. Classified Portable. |

### Not added

| Project | Finding | Decision |
| --- | --- | --- |
| [3otxe/taqueria](https://github.com/3otxe/taqueria) | Official setup is a Rust executable, not an archive or recognized Inno/NSIS package. Source fixes destination at %LOCALAPPDATA%\\Programs\\taqueria, creates shortcuts and uninstall registration, and exposes no documented silent/custom-path mode. | Not added. It cannot be installed inside Scoop's managed app directory through a supported unattended command; no portable app EXE release is published. |

### Windows and cross-platform status

All six projects have a Windows build or Windows release asset. DiyarDesk also supports Linux, macOS and Android tablets; it is not a non-Windows-only project. No submitted project required a separate non-Windows-only exclusion note.

### Verification

- Windows inspection workflow verified all six official release SHA-256 values and identified installer types using Detect It Easy.
- Scoop 0.6.0 successfully extracted MaGrouper Classic via innosetup: true and found TaskbarGroups.App.exe.
- The OurWallpaper ZIP passed 7-Zip integrity testing and extracted with its main executable at the archive root.
- The dedicated Scoop lifecycle workflow was extended to install and verify the five manifest entries, including files and Start Menu shortcuts, and uninstall them afterward.
- PR: [kirobucket #488](https://github.com/kiro5678/kirobucket/pull/488).

## Consolidated result for the submitted folder-icon list — 2026-12-17

- The submitted URLs resolve to 13 unique repositories after removing repeated links. Existing manifests were reused, including FolderSkin 0.1.14; no duplicates were added.
- Added and merged two Windows customization manifests in [kirobucket PR #490](https://github.com/kiro5678/kirobucket/pull/490): `dosye` 1.1.0 and `win-11-folder-colors` pinned to commit `c36e37b`.
- Dosye uses the official Python source build, not the upstream PyInstaller one-file EXE. Python 3.12, PySide6 and Pillow are Scoop-managed; app configuration is persisted under Scoop.
- Win 11 Folder Colors uses Scoop-managed Python 3.12 and Resource Hacker. Its color-change operation is user-triggered, elevated and modifies the protected Windows folder-resource file; installation itself does not modify Windows system files.
- Both manifests passed official-source archive integrity/extraction, pinned SHA-256, Checkver, autoupdate, Windows Scoop install, executable/runtime or palette checks, shortcut checks and clean uninstall. Full patching of the protected Windows resource was intentionally not executed.
- The functional category is the existing **Windows Customization** category. Content repositories such as `folderskin-community` and `png-convert-icons` remain non-app assets, not standalone Scoop manifests.

## Two Inkwell Markdown editors — 2026-12-17

The two submitted GitHub URLs are separate Windows desktop applications with the same project name. Both were added as portable Scoop manifests, using developer-qualified manifest filenames to avoid a name collision.

| Project | Manifest | Version | Windows package |
| --- | --- | --- | --- |
| [coros-hq/inkwell](https://github.com/coros-hq/inkwell) | [inkwell-coros-hq](https://github.com/kiro5678/kirobucket/blob/master/bucket/inkwell-coros-hq.json) | 3.2.1 | Official portable ZIP; Scoop extracts `inkwell-portable` and persists the adjacent `data` directory. |
| [4worlds4w-svg/inkwell](https://github.com/4worlds4w-svg/inkwell) | [inkwell-4worlds4w-svg](https://github.com/kiro5678/kirobucket/blob/master/bucket/inkwell-4worlds4w-svg.json) | 1.5.2 | Official Windows x64 ZIP; copied from the existing [Scoop Extras manifest](https://github.com/ScoopInstaller/Extras/blob/master/bucket/inkwell.json). |

### Manifest and package verification

- `inkwell-coros-hq` uses `inkwell_v3.2.1_x64-portable.zip`, SHA-256 `ef88c2d31f6ae6ec0b2c5a16947671d5cf5c8b44c376711369b32a10ae50f5b2`.
- `inkwell-4worlds4w-svg` uses `inkwell-windows-x64-v1.5.2.zip`, SHA-256 `6aa670696ec22da09e67d262c61a85e439a2ca470bfa182ac6469c04cfd0d797`.
- Both manifests include GitHub Checkver, autoupdate URLs, release-API JSONPath SHA-256 extraction, and distinct Start Menu shortcuts.
- The pull-request archive validator downloaded both ZIPs, confirmed both SHA-256 values, confirmed the second archive's `inkwell.exe` shortcut target and the first archive's `inkwell-portable` extraction directory and executable path; zero archive failures.
- Forced Scoop autoupdate validation exercised both update paths and extracted the exact matching SHA-256 value from each GitHub release API response; zero failures.
- PR validation reported `Lint`, `Description`, `License`, `Hashes`, `Checkver`, `Autoupdate`, and `Autoupdate Hash Extraction` as true for both manifests.
- [kirobucket PR #491](https://github.com/kiro5678/kirobucket/pull/491) was merged with squash commit [`b7e9e012e03ed7e6c0de87d7ec243d6f8017243a`](https://github.com/kiro5678/kirobucket/commit/b7e9e012e03ed7e6c0de87d7ec243d6f8017243a).
- [Post-merge archive validation](https://github.com/kiro5678/kirobucket/actions/runs/49962001374) passed. The full [Manifest Pipeline](https://github.com/kiro5678/kirobucket/actions/runs/49962001518), including the real Scoop install lifecycle, was still running when this log entry was written; no full install/uninstall success is claimed here.

### Category and platform coverage

- Both manifests are assigned to the existing **Notes & Knowledge** category.
- Both projects publish Windows builds and also support macOS/Linux. Neither is a non-Windows-only project, so no platform exclusion note is required.

### Final validation update — 2026-12-17

The full Windows Scoop installation tests have now passed for both manifests; this supersedes the earlier note that the lifecycle tests were still running.

- [Full Scoop install — inkwell-4worlds4w-svg](https://github.com/kiro5678/kirobucket/actions/runs/49962255103): PASS. Scoop downloaded the official 18.0 MiB ZIP, verified SHA-256, extracted it, linked the current directory, created the Start Menu shortcut, and confirmed 3 installed files.
- [Full Scoop install — inkwell-coros-hq](https://github.com/kiro5678/kirobucket/actions/runs/49962699453): PASS. Scoop downloaded the official 9.2 MiB portable ZIP, verified SHA-256, extracted `inkwell-portable`, linked the current directory, created the Start Menu shortcut, persisted `data`, and confirmed 4 installed files.
- [Checkver validation for inkwell-4worlds4w-svg](https://github.com/kiro5678/kirobucket/actions/runs/49962074284) and [inkwell-coros-hq](https://github.com/kiro5678/kirobucket/actions/runs/49962511872): both passed.
- [Post-merge autoupdate validation for inkwell-4worlds4w-svg](https://github.com/kiro5678/kirobucket/actions/runs/49962395252) and [inkwell-coros-hq](https://github.com/kiro5678/kirobucket/actions/runs/49962799428): both passed.
- [Post-merge archive validation for inkwell-4worlds4w-svg](https://github.com/kiro5678/kirobucket/actions/runs/49962165998) and [inkwell-coros-hq](https://github.com/kiro5678/kirobucket/actions/runs/49962607264): both passed with zero archive/path failures.
- The pull-request checks, including lint, description, license, source hashes, Checkver, autoupdate and autoupdate hash extraction, also passed before [kirobucket PR #491](https://github.com/kiro5678/kirobucket/pull/491) was merged.
- The sequential post-merge [Manifest Pipeline](https://github.com/kiro5678/kirobucket/actions/runs/49962001518) and regenerated [manifest documentation workflow](https://github.com/kiro5678/kirobucket/actions/runs/49962289178) had not yet reported their final conclusions when this update was written. The individual manifest checks and full Scoop install lifecycles above are already green.
