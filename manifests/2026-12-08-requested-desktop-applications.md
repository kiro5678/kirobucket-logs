# Requested desktop applications — December 8, 2026

## Font Wizard 6.0 — Inno Setup payload extraction

- The official v6.0 Windows release asset is `Font_Wizard_6.exe` (44,613,055 bytes); its published SHA-256 is `d886bf0e295705e1b05a6f99b4349a86175c5839764042e48f3c0b8535dc61c1`.
- The upstream `App/installer.iss` confirms Inno Setup 6. Its `[Files]` section places `FontWizard.exe` in `{app}`; the Scoop manifest uses `innosetup: true` and does not execute the vendor setup routine.
- The manifest exposes `FontWizard.exe` and creates a Start Menu shortcut. Because the app can change Windows system fonts, restore the original fonts in the app before uninstalling if those changes should be reverted.
- Evidence: [upstream release](https://github.com/karnyadavdev/FontWizard/releases/tag/v6.0), [Inno Setup script](https://github.com/karnyadavdev/FontWizard/blob/main/App/installer.iss), and [manifest](https://github.com/kiro5678/kirobucket/blob/master/bucket/font-wizard.json).

## PulseWin11 2.4.0 — Official portable ZIP

- Uses the official `PulseWin11-portable.zip` (122,487 bytes) with SHA-256 `20ba1c96eee0b1715c3cfdd085c7281e360dfb706ff5ac0b91cb98c262cd7483`; it is a standalone Windows executable using Windows/.NET Framework components.
- The app saves registry and service backups under `%LOCALAPPDATA%\\PulseWin11\\Snapshots`, outside the Scoop app directory. The `--auto-heal` option can apply changes without the normal interactive review, so do not use it unintentionally.
- Evidence: [upstream release](https://github.com/huseyinyalciinn/pulsewin11/releases/tag/v2.4.0), [README](https://github.com/huseyinyalciinn/pulsewin11/blob/main/README.md), and [manifest](https://github.com/kiro5678/kirobucket/blob/master/bucket/pulsewin11.json).

## OddSnap 0.10.2 — Updated existing portable ZIP manifest

- Updated the existing `bucket/odd-snap.json` instead of creating a duplicate. The publisher provides x64, x86 and ARM64 portable ZIPs and publishes SHA-256 digests for each architecture.
- Updated the existing archive-verification workflow from its stale v0.9.0 download to the current v0.10.2 x64 portable ZIP. The Scoop lifecycle test verifies its executable and that persisted settings/screenshots survive uninstall.
- Evidence: [upstream v0.10.2 release](https://github.com/jasperdevs/odd-snap/releases/tag/v0.10.2), [manifest](https://github.com/kiro5678/kirobucket/blob/master/bucket/odd-snap.json), and [Scoop test workflow](https://github.com/kiro5678/kirobucket/blob/master/.github/workflows/test-odd-snap-batterytray.yml).


## Sculta 0.4.6 — Official npm WebAssembly package

- The GitHub release provides Linux-only native binaries, so the Windows manifest uses the project's official cross-platform npm package `sculta-3d` rather than misusing a Linux executable. The npm package includes the CLI, MCP server, and WebAssembly engine and declares no external npm dependencies.
- The package requires Node.js 18 or newer. Node.js is a prerequisite that users must install separately; the manifest does not install it. A pre-install check verifies that a compatible `node.exe` is available. The manifest creates Scoop command shims for `sculta`, `sculta-3d`, `sculta-mcp`, and `sculta-3d-mcp` using small launchers generated before Scoop creates shims.
- The official 0.4.6 npm tarball is 634,947 bytes. Its published SHA-512 integrity value is pinned as `457ec2455ce6dd82406949074c8eda4452c0f83c0afe60402438ae3ba7e6f6f5134ff53b628b1be03ed349cd012e5db2b45fe50eb43e3278b99d305e3340444f`.
- Classification: Portable. Scoop extracts the npm package into the managed application directory and does not run a vendor installer. This is the npm/WASM distribution, not a native Windows GUI or release executable.
- Evidence: [upstream v0.4.6 release](https://github.com/wrong-nebula/sculta/releases/tag/v0.4.6), [upstream package metadata](https://github.com/wrong-nebula/sculta/blob/main/package.json), [CLI entry point](https://github.com/wrong-nebula/sculta/blob/main/bin/sculta.mjs), and [npm package](https://www.npmjs.com/package/sculta-3d).

## EchoPhrase 1.3.3 — Official Tauri NSIS installer

- The official Windows x64 setup is `Echophrase_1.3.3_x64-setup.exe` (21,796,240 bytes). Its published SHA-256 is `c0ea726a9aa301c9ee32f9c6a9e94ae0854ce19440456d082f9fd1b1b14b865e`.
- The upstream Tauri configuration selects an NSIS bundle with `installMode: currentUser`. The manifest runs the vendor installer silently with `/S` and directs it to `$dir` using the final `/D=$dir` argument. This is a real per-user installation, so the manifest is classified Nonportable.
- The manifest marks the install as Scoop-managed to disable the app's self-updater and invokes the official NSIS uninstaller with `/S` and `_?=$dir`. The install path must not contain spaces; the current `D:\\Scoop` root is compatible.
- Settings remain under `%APPDATA%\\com.imperium42.echophrase`; downloaded speech models remain under `%USERPROFILE%\\.cache\\huggingface\\hub`. Both are outside the Scoop app directory and survive uninstall.
- Evidence: [upstream v1.3.3 release](https://github.com/Imperium42/echophrase-releases/releases/tag/v1.3.3), [Tauri configuration](https://github.com/Imperium42/echophrase/blob/main/src-tauri/tauri.conf.json5), [upstream Scoop manifest](https://github.com/Imperium42/echophrase/blob/main/packaging/scoop/echophrase.json), and [upstream README](https://github.com/Imperium42/echophrase/blob/main/README.md).


## WinCompositorGuard 1.1.2 — Standalone native Windows x64 daemon

- The latest stable release is v1.1.2, published on 2026-12-08. Its single x64 executable is 523,264 bytes (511 KiB); GitHub release metadata publishes SHA-256 `2b5dc805c63b7662d76cf428c9afdf1d9d8150c97edcb59399d59ff2ef5aea15`.
- The upstream CMake project builds a single native C++20 Windows GUI executable with the static MSVC runtime. The Scoop manifest downloads that EXE directly and does not execute the upstream `--install` or `--uninstall` routines.
- Classification: Portable at the package-installation level. Scoop places the executable in its managed version directory and creates a command shim and Start Menu shortcut. The default tray daemon requests UAC elevation, changes MMCSS `SystemResponsiveness` from 0 to 10 if found, and can change process affinities/priorities and WDDM GPU scheduling; auto-heal can restart `dwm.exe` after a detected stall. The upstream `--install` routine and tray **Start with Windows** option copy a separate executable to `%ProgramFiles%\\WinCompositorGuard` and register a Task Scheduler logon task, which Scoop does not manage.
- The app stores its configuration at `%LOCALAPPDATA%\\WinCompositorGuard\\config.ini`, outside the Scoop directory. The release EXE is unsigned; the manifest pins the SHA-256 from GitHub release metadata. The upstream release workflow also publishes GitHub build-provenance attestations.
- Evidence: [v1.1.2 release](https://github.com/LoreanXavier/WinCompositorGuard/releases/tag/v1.1.2), [release workflow](https://github.com/LoreanXavier/WinCompositorGuard/blob/main/.github/workflows/release.yml), [application manifest](https://github.com/LoreanXavier/WinCompositorGuard/blob/main/src/app.manifest), [installer behavior](https://github.com/LoreanXavier/WinCompositorGuard/blob/main/install.ps1), and [upstream safety notes](https://github.com/LoreanXavier/WinCompositorGuard#safety-and-limits).


## ZeroHook 1.3.5 — Official standalone Windows x64 executable

- The v1.3.5 release (published 2026-12-08) provides `ZeroHook.exe` (2,496,512 bytes) and publishes SHA-256 `699a8dcc5535b4cccc8a041f88d81e77556aa4013c7b53843c26ec033e0e5460` for that executable.
- The EXE embeds the official `ZeroHook.ps1` script in the project's own C# launcher. The upstream build targets x64 and .NET Framework 4.8; Windows PowerShell 5.1 is built into supported Windows 10/11 installations. The Scoop manifest downloads the release EXE directly, without running the temporary PowerShell installer or compiling from source.
- Classification: Portable package layout, with significant user-selected Windows changes at runtime. The app requests UAC when changing services, scheduled tasks, registry settings, file permissions, or Defender exclusions. Review selected blocks before applying them; overlay, vendor-service, startup, task, and DLL-permission changes can affect launchers, peripherals and anti-cheat compatibility.
- Auto-Run can create scheduled tasks and a protected copy under `%ProgramData%\\ZeroHook`, outside Scoop's control. Use ZeroHook's Restore Everything / Auto-Run controls before uninstalling. User settings, exclusions and logs are stored under `%LOCALAPPDATA%\\ZeroHook` and survive Scoop uninstall.
- The release EXE is unsigned. The manifest pins the SHA-256 published in GitHub release metadata. Scoop updates the managed EXE; the app's own update and Auto-Run options are separate.
- Evidence: [v1.3.5 release and asset hashes](https://github.com/GS-ZeroHook/ZeroHook/releases/tag/v1.3.5), [README requirements, rollback and code-signing policy](https://github.com/GS-ZeroHook/ZeroHook#requirements), [PowerShell source](https://github.com/GS-ZeroHook/ZeroHook/blob/main/ZeroHook.ps1), [C# launcher](https://github.com/GS-ZeroHook/ZeroHook/blob/main/launcher/ZeroHookLauncher.cs), and [release build workflow](https://github.com/GS-ZeroHook/ZeroHook/blob/main/.github/workflows/release.yml).
