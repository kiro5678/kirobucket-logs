# Additional folder-icon project review — 2026-12-17

This report supplements [the 2026-12-16 review](reviewed-github-projects-2026-12-16.md). Projects already classified there are not repeated here. Repeated URLs in the submitted list were reviewed once.

## Added to the Windows Scoop bucket

| Project | Result |
| --- | --- |
| [prajwal-svm/folderskin](https://github.com/prajwal-svm/folderskin) | Added as [`folderskin`](https://github.com/kiro5678/kirobucket/blob/master/bucket/folderskin.json), version 0.1.14. The official Windows x64 NSIS setup is used because no verified portable archive is published. Scoop directs the NSIS installation into its managed version directory. The lifecycle test passed, including Checkver, SHA-256, installation, executable and shortcut checks, and clean uninstall. |

## Additional Windows projects not added

| Repository | Finding | Decision |
| --- | --- | --- |
| [Peteboii/Prysm-Folder](https://github.com/Peteboii/Prysm-Folder) | The official `Prysm.Folder.exe` is a small self-installing launcher. The README says it installs to the fixed `%LOCALAPPDATA%\\Programs\\Prysm Folder` path; the source does not document a custom install directory or a portable mode. | Do not wrap the launcher in a portable manifest: it would install outside Scoop. Revisit only if upstream provides a supported portable build or documented custom-path install. |
| [ZetlHNem/FolderMarker](https://github.com/ZetlHNem/FolderMarker) | The official v3.1.2 release is an Inno Setup installer. Upstream documents a fixed `%LOCALAPPDATA%\\Programs\\FolderMarker` install path. The modern Explorer integration relies on a self-signed development certificate and a machine-level trust step. | Not added. It is not a portable payload and would require security-sensitive machine trust changes. The unrelated `folder-marker` manifest in Scoop Extras is for Folder Marker by a different publisher; any future manifest for this repository must use a distinct developer-qualified name. |
| [EasyXploit/Foldicon](https://github.com/EasyXploit/Foldicon) | The Inno Setup source requires administrator privileges, installs under Program Files, trusts its development certificate in the machine Trusted People store, and registers Explorer shell integration. | Not added. Do not silently trust a development certificate or turn its machine-wide installer into a purported portable package. |
| [gvastethecreator/icon-replacer](https://github.com/gvastethecreator/icon-replacer) | The current v1.0.0-rc.1 Windows candidate is an x64 MSIX signed with a development certificate. Upstream installation instructions require importing that certificate into the LocalMachine TrustedPeople store before installing the MSIX. | Not added. Prerelease package and machine-level certificate trust are unsuitable for an unattended Scoop manifest. |
| [FlyFlexCoder/FolderColor](https://github.com/FlyFlexCoder/FolderColor) | The project distributes an installer with certificate and Explorer integration requirements; no verified standalone portable package was found. | Not added as portable. |
| [TriptoAfsin/win-11-folder-colors](https://github.com/TriptoAfsin/win-11-folder-colors) | Requires Python dependencies, an elevated setup flow, Resource Hacker, and Windows resource modifications. No self-contained Windows release was verified. | Not a standalone Scoop application. |
| [Ramonvdo/folder-colors](https://github.com/Ramonvdo/folder-colors) | No versioned Windows release asset was found. The setup is path-dependent PowerShell/Explorer menu logic. | No reproducible versioned package to pin. |
| [JacobW2205/DirIco](https://github.com/JacobW2205/DirIco) | A Windows CLI EXE release exists, but the release packaging/build workflow and runtime extraction behavior were not sufficiently verified to exclude temporary self-extraction. | Deferred rather than risk a false portable classification. |
| [Malasuerte94/fast-folder-icon](https://github.com/Malasuerte94/fast-folder-icon) | The official ZIP contains an EXE that self-installs into LocalAppData when run normally. Full Explorer integration uses an elevated setup and publisher-certificate flow. | ZIP is not a Scoop-portable application; no manifest created. |
| [cleitinhodev/dosye](https://github.com/cleitinhodev/dosye) | The Windows release is a PyInstaller one-file executable, whose runtime unpacks application files into a temporary directory. | Rejected as a portable Scoop package under the repository's TEMP-extraction rule. |
| [zorenthdsp/foldo](https://github.com/zorenthdsp/foldo) | Windows release provides `Foldo-Setup.exe`; no verified portable archive or documented Scoop-targetable installer path was found. | Not added as portable; no nonportable manifest was created. |
| [prajwal-svm/folderskin-community](https://github.com/prajwal-svm/folderskin-community) | Community skin packs consumed by FolderSkin, not a separate Windows application. | Content, not a Scoop application. |
| [Oceanitesbibliotist97/FolderHighlight](https://github.com/Oceanitesbibliotist97/FolderHighlight) | Source history overlaps the previously reviewed [L-at-nnes/FolderHighlight](https://github.com/L-at-nnes/FolderHighlight); no independent verifiable release was found. | Avoid duplicate manifest. |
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

