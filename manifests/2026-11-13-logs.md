# Portability records — 2026-11-13

## WinOverview

- [winoverview](https://github.com/kiro5678/kirobucket/blob/master/bucket/winoverview.json) — **Nonportable (self-extracting .NET single-file EXE)**: the published v1.0.0 app extracts its required native helper to `%LOCALAPPDATA%\WinOverview` and bundled native runtime files to `%TEMP%\.net\WinOverview`. The manifest cleans these code components and optional startup registrations on uninstall while preserving user settings under `%APPDATA%\WinOverview`.

## Awesome MyGo Developer tools

The five applications below use Scoop's `#/dl.7z` mode. Windows 7-Zip validation downloaded all eight published architecture assets, verified their SHA-256 values, and confirmed every declared shortcut/bin path after extraction. Scoop does not execute the vendor NSIS setup or its Windows registration routines, so these manifests are classified as **Portable**.



- [AxonHub](https://github.com/kiro5678/kirobucket/blob/master/bucket/axonhub.json) — **Portable**: extracts the official x64 and ARM64 payloads. It has signed in-app updates; use Scoop as the only update source.

- [GoShell](https://github.com/kiro5678/kirobucket/blob/master/bucket/goshell.json) — **Portable**: extracts the official x64 and ARM64 payloads. Upstream labels it WIP and says the Windows app requires administrator rights at runtime.

- [Mypack](https://github.com/kiro5678/kirobucket/blob/master/bucket/mypack.json) — **Portable**: extracts the official x64 and ARM64 payloads without running NSIS setup.

- [NekoSSH](https://github.com/kiro5678/kirobucket/blob/master/bucket/nekossh.json) — **Portable**: extracts the official Windows x64 payload. Host data and DPAPI-protected credentials remain in the current user's profile outside Scoop.

- [RNAxRay Desktop](https://github.com/kiro5678/kirobucket/blob/master/bucket/rnaxray.json) — **Portable**: extracts the official Windows x64 payload; the release bundles its CPython and scientific runtime.





KeyDepot and Repo Hopper remain under Review in [Manifest Review](manifest-review.md): their upstream documentation does not yet establish tested Windows support. Aurora Desktop remains unavailable because its latest release has no Windows desktop installer or desktop executable.

## Desk Widgets

- [desk-widgets](https://github.com/kiro5678/kirobucket/blob/master/bucket/desk-widgets.json) — **Nonportable (standalone Windows EXE with user-level integration)**: the first launch creates a `deskwidgets://` protocol registration and a Start Menu shortcut. The uninstall hook removes only registrations and the running process associated with this Scoop app directory; default settings and cache under `%APPDATA%\DeskWidgets` are preserved. Creating `widgets.ini` beside the executable switches to portable mode, whose data is stored in the app version directory and is replaced on update. The built-in updater can overwrite the Scoop-managed executable, so use Scoop for updates.

## Open Aria Exporter

- [open-aria-exporter](https://github.com/kiro5678/kirobucket/blob/master/bucket/open-aria-exporter.json) — **Nonportable (NSIS installer)**: runs the official setup with `/S /D=$dir`, requires elevation, and creates an all-users Start Menu shortcut plus an HKLM uninstall entry. Scoop skips the old-version uninstaller during updates and runs `Uninstall.exe` during removal. Settings and export history remain under `%LOCALAPPDATA%\OpenAriaExporter`. The 64-bit installer is unsigned; the manifest records the upstream license as `Unknown`.
