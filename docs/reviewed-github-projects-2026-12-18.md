# Requested GitHub project review — 2026-12-18

This review covers the 12 repositories submitted for Scoop manifest creation. Existing matching manifests were retained. Only one new manifest was added; projects without a suitable Windows package were documented rather than forced into a misleading portable or installer manifest.

## Project results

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

## EndTask10 manifest details

- Upstream release: [v1](https://github.com/mvxine/EndTask10/releases/tag/v1), published 2026-05-10.
- Official archive: `EndTask10-v1-x64.zip`.
- SHA-256: `01bcc1f0215fd8b9fd756fc084ed470829b583373a5cc2ec50378c3dc1008bc4`.
- The archive places `EndTask10Launcher.exe` and `EndTask10Hook.dll` under `build/bin/Release`; the manifest's `extract_dir` maps those files to the Scoop app root.
- The vendor `setup.bat` was deliberately not used: it copies files to a fixed LocalAppData path and registers a startup Run value. The launcher can load the adjacent DLL directly from the Scoop-managed app directory.
- `pre_uninstall` invokes the launcher's `/unload` command before Scoop removes the app directory.
- The app injects a DLL into `explorer.exe`; the manifest includes a brief warning because security software may flag this behavior. The GitHub workflow does not launch the app on the runner.

## Pull request and verification

- [KiroBucket PR #498](https://github.com/kiro5678/kirobucket/pull/498) was merged by squash.
- Merge commit: [`9b5c31167ad59db7c490f258befcf536aedabfa0`](https://github.com/kiro5678/kirobucket/commit/9b5c31167ad59db7c490f258befcf536aedabfa0).
- [EndTask10 Scoop lifecycle test](https://github.com/kiro5678/kirobucket/actions/runs/50322528923) passed: forced Checkver, official archive SHA-256 and file layout, Scoop install, Start Menu shortcut target, and uninstall cleanup.
- [Scoop Autoupdate Validation](https://github.com/kiro5678/kirobucket/actions/runs/50322528633) passed.
- [Archive path validation](https://github.com/kiro5678/kirobucket/actions/runs/50322528589) passed.
- [Workflow lint](https://github.com/kiro5678/kirobucket/actions/runs/50322528610), [PR handler](https://github.com/kiro5678/kirobucket/actions/runs/50322528645), and [PR-title lint](https://github.com/kiro5678/kirobucket/actions/runs/50322691703) passed.


## Additional requested batch — 2026-12-18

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

### Release SHA-256 values

- Swift Explorer 0.10.0 `SwiftExplorer.exe`: `8678759ab561c602ddcf093f930782c8d7505f0d2fe1e26d6891d4bc2635f752`.
- OpenWren 0.2.1 `OpenWren_0.2.1_x64-setup.exe`: `5317135fe27740f3c90e968b5a7af0ab10617553a9e6b352840e6b9ed820ebf5`.
- Solinear 0.3.0 `Solinear-windows.msi`: `62622fe84e322d16c7c5b95e6979fb9d2cd2cc3827e3505303d1b09996d04e35`.
- WinGetCatalogue 0.1.6 `WinGetCatalogue-0.1.6-win-x64-portable.zip`: `f0935b14654b19515d78340221221fbe5ac95ed3a6682b61e85ad6c29c465ac9`.
- BlocNote 1.0.0 `BlocNote-win-x64-portable.zip`: `c3bdebe30e48438a49506d2a323859245c4c39262bb978d3379a43f1cee2dfb7`.
- GlyphHue 1.0.0 `GlyphHue-win-x64.zip`: `2957e7b595411d93058a83079a38c04d65c435f5bca0d03457ff123cb1461ca1`.

### Portability decisions

- Swift Explorer, WinGetCatalogue, BlocNote, and GlyphHue use their official standalone Windows executable or portable ZIP.
- OpenWren uses its official per-user NSIS setup because no Windows portable archive is published.
- Solinear uses the official MSI because its WiX service lifecycle must run; it is not treated as a portable MSI extraction.
- Nuvio-KE is recorded as Android TV-only and intentionally has no Scoop manifest.
- Existing CoolDesk and Bevel95 manifests were retained rather than duplicated.

### Validation results

- [KiroBucket PR #504](https://github.com/kiro5678/kirobucket/pull/504) was squash-merged as commit [`d3a621f`](https://github.com/kiro5678/kirobucket/commit/d3a621fc9466b534ae71223819039d10d4b187fe).
- [Manifest archive validation](https://github.com/kiro5678/kirobucket/actions/runs/50342134568) passed after correcting GlyphHue's `extract_dir` to `GlyphHue`.
- [Scoop Autoupdate Validation](https://github.com/kiro5678/kirobucket/actions/runs/50342134466) passed for all six new manifests; all six forced update paths were exercised.
- [Requested Manifest Scoop Installation Tests](https://github.com/kiro5678/kirobucket/actions/runs/50343556047) passed all six Windows Scoop installations. The workflow confirmed a non-empty installed file inventory and creation of the declared Start Menu shortcut for each manifest. File counts reported: BlocNote 526, Swift Explorer 3, OpenWren 5, WinGetCatalogue 309, GlyphHue 460, and Solinear 1,574.
- The dedicated installation test installs each manifest but does not launch the applications or run `scoop uninstall`; uninstall behavior was therefore not verified by this run.
- The repository's serial Manifest Pipeline could not dispatch its child `scoop-checkver-validation.yml` workflow because GitHub returned `403 API rate limit exceeded for installation` ([push run](https://github.com/kiro5678/kirobucket/actions/runs/50342420368)). Retrying the pipeline encountered the same limit. This was an Actions API dispatch failure, not a manifest failure. The direct reusable installation workflow was added and merged through [PR #506](https://github.com/kiro5678/kirobucket/pull/506), bypassing that dispatch dependency.
- The generic PR file-detection workflow also encountered the same GitHub App installation rate limit on the original manifest PR; the later workflow PR's file detection succeeded.
