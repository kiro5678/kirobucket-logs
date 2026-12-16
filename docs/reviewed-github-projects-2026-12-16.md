# Reviewed GitHub projects without a Windows Scoop manifest

Review date: 2026-12-16.

This note records submitted repositories that are not standalone Windows desktop programs, do not provide a relevant Windows build, or provide only content for another program. They were excluded from the Windows Scoop bucket rather than represented by misleading manifests.

## Non-Windows projects

| Repository | Platform or purpose | Reason not added to the Windows bucket |
| --- | --- | --- |
| [bsreeram08/folico](https://github.com/bsreeram08/folico) | macOS Finder | macOS folder-icon customization; no Windows build. |
| [NarekMynell/PrettyFolder](https://github.com/NarekMynell/PrettyFolder) | macOS Finder | Adds pictures to Finder folder icons; macOS-only app. |
| [VladyslavChernyshov/yaru-folder-icons](https://github.com/VladyslavChernyshov/yaru-folder-icons) | GNOME / Nautilus | Linux folder-icon assets, not a Windows executable. |
| [inxomnyaa/morewaita-folders](https://github.com/inxomnyaa/morewaita-folders) | GNOME Files | Linux folder-icon theme assets. |
| [Gor3pig/Custicon](https://github.com/Gor3pig/Custicon) | Linux desktops | Flatpak app for GNOME, KDE Plasma, Cinnamon, MATE, and LXQt; no Windows build. |
| [JulesMellot/opencloud-folder-icons](https://github.com/JulesMellot/opencloud-folder-icons) | OpenCloud Web | Customizes folder icons in the OpenCloud web interface, not Windows Explorer. |
| [adman234/unraid-icons](https://github.com/adman234/unraid-icons) | Unraid | Docker and container icon assets for Unraid. |

## Content packs, extensions, and templates

| Repository | Type | Reason not added as a separate Scoop application |
| --- | --- | --- |
| [prajwal-svm/folderskin-community](https://github.com/prajwal-svm/folderskin-community) | FolderSkin community packs | Content packs consumed by FolderSkin; not the application itself. |
| [sadex17/png-convert-icons](https://github.com/sadex17/png-convert-icons) | Icon collection | Folder and desktop icon assets, not an executable program. |
| [moxwel/custom-folder-icons](https://github.com/moxwel/custom-folder-icons) | Icon collection | Icon assets for other programs. |
| [ahoy-c/rainbow-folder-icons](https://github.com/ahoy-c/rainbow-folder-icons) | VS Code extension | Styles folders in Visual Studio Code rather than the Windows Explorer shell. |
| [solidinvent-dev/inventexplorer](https://github.com/solidinvent-dev/inventexplorer) | Obsidian plugin | File/folder icon and style extension inside Obsidian. |
| [AtomMaterialUI/a-file-icon-idea](https://github.com/AtomMaterialUI/a-file-icon-idea) | JetBrains plugin | IDE icon theme/plugin, not a system-level Windows application. |
| [wpy030414/init-codes](https://github.com/wpy030414/init-codes) | Cross-platform scripts | Helper scripts/templates for creating code folders and applying icons; not a separately versioned Windows app. |

## Windows projects added in a later batch

The following Windows projects were added to the Scoop bucket after the initial review:

| Repository | Scoop manifest | Package type |
| --- | --- | --- |
| [AhmedRoza/icona](https://github.com/AhmedRoza/icona) | [icona](https://github.com/kiro5678/kirobucket/blob/master/bucket/icona.json) | Portable self-contained EXE; its `icona-data` directory is persisted by Scoop. |
| [RAJ-IITROORKEE/FolderHue](https://github.com/RAJ-IITROORKEE/FolderHue) | [folderhue](https://github.com/kiro5678/kirobucket/blob/master/bucket/folderhue.json) | Nonportable current-user NSIS installer directed into the Scoop version directory. |
| [LoganthP/IconMorph](https://github.com/LoganthP/IconMorph) | [iconmorph](https://github.com/kiro5678/kirobucket/blob/master/bucket/iconmorph.json) | Nonportable current-user NSIS installer directed into the Scoop version directory. |
| [Kelltomal/SideWidget](https://github.com/Kelltomal/SideWidget) | [sidewidget](https://github.com/kiro5678/kirobucket/blob/master/bucket/sidewidget.json) | Portable full Windows x64 ZIP; bundles runtime dependencies. |
| [Rk85783/windows-folder-icon-tool](https://github.com/Rk85783/windows-folder-icon-tool) | [windows-folder-icon-tool](https://github.com/kiro5678/kirobucket/blob/master/bucket/windows-folder-icon-tool.json) | Portable ZIP; Scoop manages per-user Explorer menu registration and removes it on uninstall. |

## Existing Windows manifests kept (not duplicated)

The submitted projects below already have matching manifests in the bucket, so no duplicate manifests were created: [RcloneExplorer](https://github.com/kiro5678/kirobucket/blob/master/bucket/rclone-explorer.json), [IconPicker](https://github.com/kiro5678/kirobucket/blob/master/bucket/icon-picker.json), [Sidelight](https://github.com/kiro5678/kirobucket/blob/master/bucket/sidelight.json), [FolderHue](https://github.com/kiro5678/kirobucket/blob/master/bucket/folderhue.json), [IconMorph](https://github.com/kiro5678/kirobucket/blob/master/bucket/iconmorph.json), [FolderTintCM](https://github.com/kiro5678/kirobucket/blob/master/bucket/foldertintcm.json), [FolderHighlight](https://github.com/kiro5678/kirobucket/blob/master/bucket/folderhighlight.json), [FolderHeat](https://github.com/kiro5678/kirobucket/blob/master/bucket/folderheat.json), [Cromaleta](https://github.com/kiro5678/kirobucket/blob/master/bucket/cromaleta.json), [Icona](https://github.com/kiro5678/kirobucket/blob/master/bucket/icona.json), and [LIBENS Icon Changer](https://github.com/kiro5678/kirobucket/blob/master/bucket/libens-iconchanger.json). [Folder Colorizer](https://github.com/kiro5678/kirobucket/blob/master/bucket/folder-colorizer.json) also matches the submitted abochaomer repository. The existing `folder-icon-maker` manifest points to a different upstream project, so it was not treated as a duplicate of mohammadjafari-dev/folder-icon-maker.

## Windows projects deferred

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

## Additional Windows candidates reviewed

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
