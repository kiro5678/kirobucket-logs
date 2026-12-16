# Classification rules for future manifest changes



1. Inspect the actual downloaded asset and its archive contents. The `.exe`, `.msi`, or `.msix` extension alone does not determine the class.

2. If the manifest uses `installer` to run the vendor setup, classify it as Nonportable unless the setup is explicitly being used only as a file extractor or the vendor's documented portable mode is selected.

3. An MSI with no deprecated `msi` install block is normally treated as an archive by Scoop. An explicit `msiexec /i` command is a real installation and is Nonportable.

4. `#/dl.7z` tells Scoop to save the downloaded asset with an archive filename and extract it. It does not prove that the resulting files are a working portable application; inspect the extracted payload and launch target.

5. `innosetup: true` selects Inno Setup extraction. It does not mean that the vendor installation routine ran.

6. A normal installer that writes its files to `$dir` is still Nonportable if the manifest executes the vendor installation routine or installs/registers required system-level components such as services, drivers, AppX/MSIX packages, or fonts. User-level settings and registry entries created by the application itself when launched (for example, an HKCU startup entry) do not by themselves make the manifest Nonportable.

7. A Portable manifest may have data outside the Scoop directory. Record that as a data/persistence note, not as a reason to mark the manifest Nonportable.

8. A single-file executable that extracts required native DLLs or runtime binaries into `%LOCALAPPDATA%`, `%TEMP%`, or other Windows paths outside Scoop is Nonportable, even when the manifest does not run vendor setup. Distinguish these executable components from user settings, cache, and logs, which may remain outside Scoop under rule 7.

9. Reclassify a manifest whenever its URL, installer arguments, extraction method, or install hooks change. Update this document in the same commit.
