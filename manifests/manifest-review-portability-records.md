# Manifest review



## Review before classifying




- **Notas-Rust — not added:** the supplied GitLab URL is a public support/issue tracker, not a release download. The upstream author says the source is closed for now and the Windows installer link is sent privately on request; there is no public package URL or SHA-256 to verify. See [Manifest Review](manifest-review.md).

- **USBCD — Nonportable:** `bucket/usbcd.json` runs the official v0.6.28 Inno Setup installer elevated and leaves the installed application in Program Files, outside Scoop's versioned folders. This is intentional: the vendor hardens its app directory for the USBCDHelper LocalSystem service and webcam DLL, installs the MttVDD display driver, and registers the webcam COM class under HKLM. Scoop updates and removal call the official Inno uninstaller rather than deleting the protected program directory directly. The manifest backs up `%LOCALAPPDATA%\USBCD\usbcd.toml` into Scoop `persist` before the vendor uninstaller removes that data, then restores it after installation. The optional VB-CABLE task is excluded from silent installation to avoid adding a separate third-party audio driver; tablet-speaker routing therefore needs VB-CABLE to be installed separately. UAC elevation is expected, and `/NORESTART` prevents automatic reboot. Evidence: [README](https://github.com/samuelgoestomars2607/USBCD/blob/main/README.md), [Inno Setup definition](https://github.com/samuelgoestomars2607/USBCD/blob/main/installer/USBCD.iss), [setup helper](https://github.com/samuelgoestomars2607/USBCD/blob/main/installer/setup-helper.ps1), [v0.6.28 release](https://github.com/samuelgoestomars2607/USBCD/releases/tag/v0.6.28).

- **Munder Difflin — Review:** the current `main` branch identifies the project as v0.6.0 and its README says public releases ship as source code. The latest prebuilt Windows assets that could be verified are from v0.5.5 (2026-10-01), which is behind the current source. A Windows source build requires Node 22 and a C/C++ toolchain for the native `node-pty` dependency, plus a separately installed and authenticated agent CLI. Do not package the older v0.5.5 binary as current or claim a source build is portable before a Windows build, launch, and Scoop lifecycle are verified. Evidence: [current README](https://github.com/HarnessMD/munder-difflin/blob/main/README.md), [current package metadata](https://github.com/HarnessMD/munder-difflin/blob/main/package.json), [v0.5.5 release](https://github.com/HarnessMD/munder-difflin/releases/tag/v0.5.5).



Review and unavailable projects are tracked in the separate [Manifest Review and Unavailable Projects](manifest-review.md) document.

## Association and browser-launcher manifests (2026-11-10)



These entries are proposed in the current PR. The generated portability summary and installer-type tables are maintained by the repository's manifest-table workflow when the PR reaches `master`.



- [`browser-picker`](https://github.com/kiro5678/kirobucket/blob/master/bucket/browser-picker.json) — **Portable**: uses the official portable ZIP without running an installer. Its per-user browser-candidate registration is application behavior on use, not an installation hook in this manifest.

- [`default-programs-editor`](https://github.com/kiro5678/kirobucket/blob/master/bucket/default-programs-editor.json) — **Portable**: uses the official ZIP and does not run setup. The Windows Scoop workflow verified the published download hash, extracted executable path, shortcut, and clean uninstall. Version 2.7.2676 dates from 2018; Windows 11 compatibility is not established.

- [`firefox-portable-default-browser`](https://github.com/kiro5678/kirobucket/blob/master/bucket/firefox-portable-default-browser.json) — **Portable (registry template)**: downloads a pinned `.reg` template and creates a launcher that opens it for editing. It does not import the file or change associations automatically. The user must replace the example Firefox Portable path before manually importing the registry file.

- [`pineapple-assoc-manager`](https://github.com/kiro5678/kirobucket/blob/master/bucket/pineapple-assoc-manager.json) — **Portable**: uses the upstream standalone ZIP. The release SHA-256 is verified; upstream build configuration identifies `passoc.exe` as the application executable. The archive's internal path is still subject to the archive-validation workflow.

- [`portable-registrator`](https://github.com/kiro5678/kirobucket/blob/master/bucket/portable-registrator.json) — **Portable**: the Windows Scoop workflow verified the official v1.5 ZIP hash, executable paths, shims, shortcut, and clean uninstall. The initial test caught and removed an incorrect `extract_dir`; the actual archive has no `RELEASE` root directory. Upstream lists Windows 7, 8, and 10 and explicitly says Windows 11 is untested.

- [`ps-sfta`](https://github.com/kiro5678/kirobucket/blob/master/bucket/ps-sfta.json) — **Portable (PowerShell script)**: downloads a script pinned to an upstream commit with a verified SHA-256. The manifest opens an interactive PowerShell session; association changes occur only when the user invokes its functions. Windows 11 protected default-app controls may block changes to protected types and protocols; the manifest does not disable UCPD or bypass those controls.

- [`win-link-router`](https://github.com/kiro5678/kirobucket/blob/master/bucket/win-link-router.json) — **Nonportable (Squirrel installer)**: runs the official Squirrel Setup.exe silently and installs under `%LOCALAPPDATA%\\win-link-router`. The Windows Scoop workflow verified the installed executable, generated launcher, successful Squirrel uninstall, and removal of residual installation files. User configuration and route logs under `%APPDATA%\\win-link-router` are retained. Its own updater is enabled by default; disable it in the app settings when Scoop should manage updates.

- [`nomad-launcher-chromium`](https://github.com/kiro5678/kirobucket/blob/master/bucket/nomad-launcher-chromium.json), [`nomad-launcher-floorp`](https://github.com/kiro5678/kirobucket/blob/master/bucket/nomad-launcher-floorp.json), [`nomad-launcher-helium`](https://github.com/kiro5678/kirobucket/blob/master/bucket/nomad-launcher-helium.json), [`nomad-launcher-librewolf`](https://github.com/kiro5678/kirobucket/blob/master/bucket/nomad-launcher-librewolf.json), [`nomad-launcher-mullvad`](https://github.com/kiro5678/kirobucket/blob/master/bucket/nomad-launcher-mullvad.json), and [`nomad-launcher-waterfox`](https://github.com/kiro5678/kirobucket/blob/master/bucket/nomad-launcher-waterfox.json) — **Portable**: each manifest downloads a standalone Nomad Launcher executable with SHA-256 values verified against the v1.0.9 upstream release. The launcher downloads and manages its browser inside its own application directory; the manifests persist the `Browser`, `Data`, and `Nomad` directories across updates. Floorp requires the Microsoft Visual C++ x64 runtime separately. These manifests do not run an installer or perform a GUI launch test.

- [`fta-manager`](https://github.com/kiro5678/kirobucket/blob/master/bucket/fta-manager.json) remains the existing Portable PowerShell-module manifest in `master`; it is listed in the Associations category rather than duplicated.



The dedicated Windows Scoop install/uninstall run passed all three installer-oriented association manifests: PortableRegistrator, Default Programs Editor, and win-link-router. The archive-validation workflow is configured to inspect all changed manifests in this PR.





## WinOverview (2026-11-13)



- [winoverview](https://github.com/kiro5678/kirobucket/blob/master/bucket/winoverview.json) — **Nonportable (self-extracting .NET single-file EXE)**: the published v1.0.0 app extracts its required native helper to `%LOCALAPPDATA%\WinOverview` and bundled native runtime files to `%TEMP%\.net\WinOverview`. The manifest cleans these code components and optional startup registrations on uninstall while preserving user settings under `%APPDATA%\WinOverview`.



## Awesome MyGo Developer tools (2026-11-13)



The five applications below use Scoop's `#/dl.7z` mode. Windows 7-Zip validation downloaded all eight published architecture assets, verified their SHA-256 values, and confirmed every declared shortcut/bin path after extraction. Scoop does not execute the vendor NSIS setup or its Windows registration routines, so these manifests are classified as **Portable**.



- [AxonHub](https://github.com/kiro5678/kirobucket/blob/master/bucket/axonhub.json) — **Portable**: extracts the official x64 and ARM64 payloads. It has signed in-app updates; use Scoop as the only update source.

- [GoShell](https://github.com/kiro5678/kirobucket/blob/master/bucket/goshell.json) — **Portable**: extracts the official x64 and ARM64 payloads. Upstream labels it WIP and says the Windows app requires administrator rights at runtime.

- [Mypack](https://github.com/kiro5678/kirobucket/blob/master/bucket/mypack.json) — **Portable**: extracts the official x64 and ARM64 payloads without running NSIS setup.

- [NekoSSH](https://github.com/kiro5678/kirobucket/blob/master/bucket/nekossh.json) — **Portable**: extracts the official Windows x64 payload. Host data and DPAPI-protected credentials remain in the current user's profile outside Scoop.

- [RNAxRay Desktop](https://github.com/kiro5678/kirobucket/blob/master/bucket/rnaxray.json) — **Portable**: extracts the official Windows x64 payload; the release bundles its CPython and scientific runtime.





KeyDepot and Repo Hopper remain under Review in [Manifest Review](manifest-review.md): their upstream documentation does not yet establish tested Windows support. Aurora Desktop remains unavailable because its latest release has no Windows desktop installer or desktop executable.







## Desk Widgets (2026-11-13)



- [desk-widgets](https://github.com/kiro5678/kirobucket/blob/master/bucket/desk-widgets.json) — **Nonportable (standalone Windows EXE with user-level integration)**: the first launch creates a `deskwidgets://` protocol registration and a Start Menu shortcut. The uninstall hook removes only registrations and the running process associated with this Scoop app directory; default settings and cache under `%APPDATA%\DeskWidgets` are preserved. Creating `widgets.ini` beside the executable switches to portable mode, whose data is stored in the app version directory and is replaced on update. The built-in updater can overwrite the Scoop-managed executable, so use Scoop for updates.



## Open Aria Exporter (2026-11-13)



- [open-aria-exporter](https://github.com/kiro5678/kirobucket/blob/master/bucket/open-aria-exporter.json) — **Nonportable (NSIS installer)**: runs the official setup with `/S /D=$dir`, requires elevation, and creates an all-users Start Menu shortcut plus an HKLM uninstall entry. Scoop skips the old-version uninstaller during updates and runs `Uninstall.exe` during removal. Settings and export history remain under `%LOCALAPPDATA%\OpenAriaExporter`. The 64-bit installer is unsigned; the manifest records the upstream license as `Unknown`.

## Desktop icon organizers (2026-11-14)


- [deskora](https://github.com/kiro5678/kirobucket/blob/master/bucket/deskora.json) — **Nonportable (vendor EXE installer; engine unconfirmed)**: the official v1.1.3.7 setup is a protected PE64 executable. Static inspection and 7-Zip extraction did not establish a portable application payload or conclusively identify the installer engine. The manifest runs the vendor setup interactively and uses the registered Windows uninstall command; no silent switches or portable extraction are assumed.

- [pickets](https://github.com/kiro5678/kirobucket/blob/master/bucket/pickets.json) — **Portable**: uses the official single-file, self-contained Windows x64 executable without running setup. Layouts and logs remain under `%APPDATA%\Pickets`.

- [pecofence](https://github.com/kiro5678/kirobucket/blob/master/bucket/pecofence.json) — **Portable**: uses the official portable ZIP and launches with `--portable`; the `config` directory is persisted across Scoop updates. Settings require the Microsoft Edge WebView2 Runtime.

- [glassdesk](https://github.com/kiro5678/kirobucket/blob/master/bucket/glassdesk.json) — **Portable (MSI payload extraction)**: Scoop extracts the MSI payload into its managed app directory without running Windows Installer. Settings remain in `%APPDATA%\GlassDesk`; on first run, GlassDesk enables its HKCU startup entry and hides desktop icons by default. These are app-level, per-user runtime behaviors and do not change the manifest's Portable classification.

## SideWidget and Windows Folder Icon Tool (2026-12-16)

- [sidewidget](https://github.com/kiro5678/kirobucket/blob/master/bucket/sidewidget.json) — **Portable**: uses the official full Windows x64 ZIP (v0.4.25), with the upstream SHA-256. Scoop extracts the complete application and bundled runtime into its managed version directory and creates the Start Menu shortcut. The Windows lifecycle workflow verified the archive layout, executable, `App\` directory, shortcut target, and uninstall. The app was not launched during the test. The 389.3 MiB download is the full package; the Lite archive was not selected because it obtains additional runtime components separately.

- [windows-folder-icon-tool](https://github.com/kiro5678/kirobucket/blob/master/bucket/windows-folder-icon-tool.json) — **Portable**: extracts the official v1.0.0 ZIP into Scoop's version directory. Its `post_install` hook registers only the two per-user Explorer context-menu entries under HKCU; `pre_uninstall` removes those entries before Scoop removes the version directory. The upstream scripts are called with `-KeepDeadMachineKeys` and `-KeepFiles` to avoid cleaning unrelated machine-wide keys or deleting user folder icon data. The Windows lifecycle workflow verified the release files, registry entries, registered script path, and uninstall cleanup.
