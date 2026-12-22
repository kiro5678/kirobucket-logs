# Portability classification rules

1. Inspect the actual downloaded asset and its archive contents. The `.exe`, `.msi`, or `.msix` extension alone does not determine the class.

2. If the manifest uses `installer` to run the vendor setup, classify it as Nonportable unless the setup is explicitly being used only as a file extractor or the vendor's documented portable mode is selected.

3. An MSI with no deprecated `msi` install block is normally treated as an archive by Scoop. An explicit `msiexec /i` command is a real installation and is Nonportable.

4. `#/dl.7z` tells Scoop to save the downloaded asset with an archive filename and extract it. It does not prove that the resulting files are a working portable application; inspect the extracted payload and launch target.

5. `innosetup: true` selects Inno Setup extraction. It does not mean that the vendor installation routine ran.

6. A normal installer that writes its files to `$dir` is still Nonportable if the manifest executes the vendor installation routine or installs/registers required system-level components such as services, drivers, AppX/MSIX packages, or fonts. User-level settings and registry entries created by the application itself when launched (for example, an HKCU startup entry) do not by themselves make the manifest Nonportable.

7. A Portable manifest may have data outside the Scoop directory. Record that as a data/persistence note, not as a reason to mark the manifest Nonportable.

8. A single-file executable that extracts required native DLLs or runtime binaries into `%LOCALAPPDATA%`, `%TEMP%`, or other Windows paths outside Scoop is Nonportable, even when the manifest does not run vendor setup. Distinguish these executable components from user settings, cache, and logs, which may remain outside Scoop under rule 7.

9. Reclassify a manifest whenever its URL, installer arguments, extraction method, or install hooks change. Update this document in the same commit.

## Verified Nonportable example: USBCD

[USBCD manifest](https://github.com/kiro5678/kirobucket/blob/master/bucket/usbcd.json) is a concrete example of a package that must remain Nonportable. The historical v0.6.28 review confirmed that the official Inno Setup installer requires elevation, installs under Program Files, registers the `USBCDHelper` service as LocalSystem, installs the MttVDD virtual display driver, and registers the webcam COM class under HKLM.

The manifest intentionally leaves the vendor-managed application directory outside Scoop's versioned folders because the vendor protects it with restrictive ACLs. Scoop updates and uninstall invoke the official Inno Setup uninstaller to remove the service, display driver/device package, webcam registration, and application files safely. The manifest preserves `%LOCALAPPDATA%\\USBCD\\usbcd.toml` through Scoop `persist`; the optional VB-CABLE task is excluded from unattended installation, and `/NORESTART` prevents a driver-triggered automatic reboot.

The 2026-12-05 review verified the downloaded setup and manifest hooks but did not execute the driver/service installer on a CI runner. Supporting evidence: [v0.6.28 release](https://github.com/samuelgoestomars2607/USBCD/releases/tag/v0.6.28), [Inno Setup definition](https://github.com/samuelgoestomars2607/USBCD/blob/main/installer/USBCD.iss), [privileged setup helper](https://github.com/samuelgoestomars2607/USBCD/blob/main/installer/setup-helper.ps1), and [application configuration path](https://github.com/samuelgoestomars2607/USBCD/blob/main/host/src/config.rs).

