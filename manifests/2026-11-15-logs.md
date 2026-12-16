# Portability records — 2026-11-15

## ByteDrop

- [bytedrop](https://github.com/kiro5678/kirobucket/blob/master/bucket/bytedrop.json) — **Nonportable (single-file Windows EXE)**: the release ships one `ByteDrop.exe`, and the source explicitly supports PyInstaller one-file resource extraction through `_MEIPASS`, which places bundled runtime files under `%TEMP%`. The manifest sets `BYTEDROP_APPDATA` to `$persist_dir\data`, preserving settings, history, logs, and the downloaded `cloudflared` helper in Scoop's persistent data. Cloud Link downloads the helper on demand and verifies its SHA-256 before execution. File transfers default to `%USERPROFILE%\Downloads\ByteDrop`; the manifest does not run a vendor installer.
