# Portability records — 2026-11-16

## Disk monitoring and forensic parsers

- [`diskwatch`](https://github.com/kiro5678/kirobucket/blob/master/bucket/diskwatch.json) — **Portable (TAR.GZ archive)**: already present in the bucket at the current official Windows x64 release; its manifest and SHA-256 were retained without creating a duplicate.

- [`triagesuite`](https://github.com/kiro5678/kirobucket/blob/master/bucket/triagesuite.json) — **Portable (ZIP archive)**: uses the official Windows x64 and ARM64 release ZIPs. The main executable is `TriageSuite.exe`; SHA-256 values come from the GitHub release asset digests.

- [`syscap`](https://github.com/kiro5678/kirobucket/blob/master/bucket/syscap.json) — **Portable (ZIP archive)**: uses the publisher's explicit portable ZIP rather than its Inno Setup installer. The `runtime` folder is persisted; the publisher documents it as the location for settings and scan data.

- [`eric-srumecmd`](https://github.com/kiro5678/kirobucket/blob/master/bucket/eric-srumecmd.json) — **Portable (ZIP archive)**: updates the existing manifest to the official .NET Framework 4.7.2 build. The SHA-256 is listed by WSCC for this exact vendor download URL; the manifest's autoupdate hash mode downloads and calculates the next archive hash.

- [`diskdrift`](https://github.com/kiro5678/kirobucket/blob/master/bucket/diskdrift.json) — **Nonportable (Inno Setup)**: the official setup installs a LocalSystem service, tray startup registration, and binaries in the administrator-protected `%ProgramFiles%\DiskDrift` directory. The manifest runs the vendor installer and uninstaller silently, requires an elevated Scoop session, and preserves `%ProgramData%\DiskDrift` history. Extracting `{app}` alone would omit required service registration; `/DIR=$dir` is intentionally not used because it would put a LocalSystem service executable in a user-writable Scoop directory.

- [`disk-activity-monitor`](https://github.com/kiro5678/kirobucket/blob/master/bucket/disk-activity-monitor.json) — **Nonportable (Inno Setup)**: the official installer registers a LocalSystem Windows service, installs service and tray binaries under `%ProgramFiles%\Disk Activity Monitor`, and stores its database and settings outside Scoop. The manifest uses the vendor uninstaller to stop/remove the service and application files; monitoring data under `%ProgramData%\DiskActivityMonitor` and user settings under `%LocalAppData%\DiskActivityMonitor` are retained. The installer requires elevation.

- [`diskmonitor`](https://github.com/kiro5678/kirobucket/blob/master/bucket/diskmonitor.json) — **Portable (source-built .NET single-file)**: pins upstream commit `70b93aa644d4045395b4e4482ba954009422b482` and builds a self-contained Windows x64 executable inside the Scoop app directory using the `dotnet-sdk` dependency. Native TraceEvent libraries are included in the single-file bundle and extracted at runtime into the app's `bundle` subdirectory via its Scoop launcher, not into `%TEMP%`. Windows Actions verifies the source build, Scoop installation, launch, extraction path, and uninstall. The optional `io_monitor.csv` log is linked into Scoop's `persist` directory and survives updates and uninstallation. No vendor installer or persistent system service is registered. Live ETW attribution requires an elevated terminal.
