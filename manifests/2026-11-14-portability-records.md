# Portability records — 2026-11-14

## Desktop icon organizers

- [deskora](https://github.com/kiro5678/kirobucket/blob/master/bucket/deskora.json) — **Nonportable (vendor EXE installer; engine unconfirmed)**: the official v1.1.3.7 setup is a protected PE64 executable. Static inspection and 7-Zip extraction did not establish a portable application payload or conclusively identify the installer engine. The manifest runs the vendor setup interactively and uses the registered Windows uninstall command; no silent switches or portable extraction are assumed.

- [pickets](https://github.com/kiro5678/kirobucket/blob/master/bucket/pickets.json) — **Portable**: uses the official single-file, self-contained Windows x64 executable without running setup. Layouts and logs remain under `%APPDATA%\Pickets`.

- [pecofence](https://github.com/kiro5678/kirobucket/blob/master/bucket/pecofence.json) — **Portable**: uses the official portable ZIP and launches with `--portable`; the `config` directory is persisted across Scoop updates. Settings require the Microsoft Edge WebView2 Runtime.

- [glassdesk](https://github.com/kiro5678/kirobucket/blob/master/bucket/glassdesk.json) — **Portable (MSI payload extraction)**: Scoop extracts the MSI payload into its managed app directory without running Windows Installer. Settings remain in `%APPDATA%\GlassDesk`; on first run, GlassDesk enables its HKCU startup entry and hides desktop icons by default. These are app-level, per-user runtime behaviors and do not change the manifest's Portable classification.

## File and media utilities, local transcription and notes

- [file-arbor](https://github.com/kiro5678/kirobucket/blob/master/bucket/file-arbor.json), [vidray](https://github.com/kiro5678/kirobucket/blob/master/bucket/vidray.json), [sablate](https://github.com/kiro5678/kirobucket/blob/master/bucket/sablate.json), and [khaoyu-note](https://github.com/kiro5678/kirobucket/blob/master/bucket/khaoyu-note.json) use the official Windows setup assets as 7-Zip-extractable payloads. The Scoop manifests extract the application files without executing the vendor installers. File Arbor, Sablate and TextFold contain a nested `\$PLUGINSDIR\\app-64.7z`; VidRay and Khaoyu Note expose their application executables directly in the outer package.

- [textfold](https://github.com/kiro5678/kirobucket/blob/master/bucket/textfold.json) is **Nonportable** because its packaged app registers the `textfold://` URL protocol under the current user's registry on first launch. Its guarded `pre_uninstall` removes only a registration that still points to the Scoop-managed executable; because the hook also runs during upgrades, launch TextFold again after updating to restore the protocol handler.

- The five setup assets passed published SHA-256 verification and 7-Zip payload extraction on the Windows GitHub Actions runner. These checks did not execute the installers or test application runtime behavior.
