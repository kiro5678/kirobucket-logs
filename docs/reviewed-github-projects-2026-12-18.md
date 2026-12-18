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
