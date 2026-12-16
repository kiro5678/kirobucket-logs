# Reviewed GitHub projects without a Windows Scoop manifest

Review date: 2026-12-16.

This note records submitted repositories that are not standalone Windows desktop programs, do not provide a relevant Windows build, or provide only content for another program. They were excluded from the Windows Scoop bucket rather than represented by misleading manifests.

## Non-Windows projects

| Repository | Platform or purpose | Reason not added to the Windows bucket |
| --- | --- | --- |
| [bsreeram08/folico](https://github.com/bsreeram08/folico) | macOS Finder | macOS folder-icon customization; no Windows build. |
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

## Windows projects deferred

FolderTintCM was subsequently added as `foldertintcm` in the Windows Scoop bucket as a Nonportable per-user MSI. Its WiX package installs Explorer context-menu registry entries under HKCU, so the Scoop manifest retains and invokes the MSI for installation and uninstallation instead of treating it as portable extraction.

Other submitted Windows projects remain deferred. A release containing only a one-file executable that extracts its application into the Windows temporary directory was not accepted as a portable package. Projects with setup-only releases were left out rather than silently classified as portable; they require a separate installer-extraction or Nonportable review.
