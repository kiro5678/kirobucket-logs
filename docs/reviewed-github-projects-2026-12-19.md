# Requested GitHub project review — 2026-12-19

This review covers the five repositories submitted for Scoop manifest work. Four matching manifests already existed in KiroBucket and were updated in place; no duplicate manifest files were created. The remaining project publishes an Android APK only and is documented without a Windows package.

## Project results

| Upstream project | KiroBucket result | Package and decision |
| --- | --- | --- |
| [apixelsnet/huedra](https://github.com/apixelsnet/huedra) | [`huedra-apixelsnet.json`](https://github.com/kiro5678/kirobucket/blob/master/bucket/huedra-apixelsnet.json) — updated | Portable Windows x64 ZIP, v1.3.1. The upstream README identifies `huedra.exe` as the app. Upstream source confirms that a `portable` file beside the executable switches settings/log paths to the app folder; the Scoop manifest creates this marker and persists `data`. The official upstream Scoop manifest was checked as a reference. |
| [gabrielmfern/Calculator](https://github.com/gabrielmfern/Calculator) | [`calculator-gabrielmfern.json`](https://github.com/kiro5678/kirobucket/blob/master/bucket/calculator-gabrielmfern.json) — updated | Standalone Windows `Calculator.exe`, v0.2.0; no installer. Kept the official single-file executable and corrected automatic hash extraction to strip the GitHub API `sha256:` digest prefix. |
| [rheme18/WinIsland](https://github.com/rheme18/WinIsland) | [`winisland-rheme18.json`](https://github.com/kiro5678/kirobucket/blob/master/bucket/winisland-rheme18.json) — updated | Windows Inno Setup 6.7+ package, v0.9.15. `innosetup: true` extracts the payload into the Scoop version directory without running the vendor setup. The optional desktop icon and post-install launch actions are skipped; its Inno script has no Registry section. The installer language picker is also skipped. **Formal portability status remains Review** until first-launch behavior, notifications, media controls, and system integrations are tested. |
| [vastadev/vantel](https://github.com/vastadev/vantel) | [`vantel.json`](https://github.com/kiro5678/kirobucket/blob/master/bucket/vantel.json) — updated | Windows Inno Setup package, v2.1.2. The manifest extracts the app into Scoop and creates the upstream `sin-actualizaciones-auto` marker, which the application source explicitly checks to disable its built-in updater. Scoop remains the update authority. Updated the description and SPDX license to GPL-3.0. |
| [sunraku-dev7/handset-store](https://github.com/sunraku-dev7/handset-store) | No Windows manifest | Android-only Kotlin/Jetpack Compose application. The v1.0.1 release contains `handset-store-v1.0.1.apk`; no Windows executable, archive, MSI, or setup package is published. Excluded from KiroBucket. |

## Official release checks

| Project | Version | Official Windows asset | SHA-256 |
| --- | ---: | --- | --- |
| Huedra | 1.3.1 | `huedra-1.3.1-windows-x64.zip` | `51c87d8443592db4d6f8ca6f6480d3bb0ee3ac2901a1d9a58c1ed1311bd7b40a` |
| Calculator | 0.2.0 | `Calculator.exe` | `17a336edb73a8833c6116bc2bbb3b9bbd12d04b7d0754d4352e4a9acfd3bdf9f` |
| WinIsland | 0.9.15 | `WinIsland-Setup-0.9.15.exe` | `54d4ca9d4c39aae73587af800dbcb12062ead7db29c211919ef06028d637d88b` |
| Vantel | 2.1.2 | `Vantel-Setup.exe` | `f01a6d9d4a22293eb36e413c0834f5e77e027c9399ec40ed0fead0303670f4db` |
| Handset Store | 1.0.1 | `handset-store-v1.0.1.apk` (Android only) | `81a798ea1ebe37003626f51cab2d7c9d4988d597fae2e9c9e17eba0a13a9d507` |

Huedra, Calculator, and Vantel are classified Portable. WinIsland's Inno Setup payload is extracted into Scoop without running the vendor installer, but its formal portability inventory remains Review until first-launch and runtime integrations are tested. Its optional desktop icon and post-install launch actions are skipped, and its installer script has no Registry section. No vendor installer is executed for these four packages. No manifest was created for the Android-only application.

## Duplicate review

- Huedra's official repository already contains `extras/packaging/scoop/huedra.json`; it was reviewed as the upstream manifest reference. The KiroBucket manifest was retained and aligned with the upstream executable, release URL, digest, and update channel.
- The four existing KiroBucket manifests were updated in place. The Calculator, WinIsland, and Vantel searches did not identify another exact matching manifest to copy from the checked public bucket results.
- No manifest was created for Handset Store.

## Validation

KiroBucket PR [#508](https://github.com/kiro5678/kirobucket/pull/508) was squash-merged successfully. Merge commit: [`b1d0644d41fe1788c44abbe1c77fa633e8d75347`](https://github.com/kiro5678/kirobucket/commit/b1d0644d41fe1788c44abbe1c77fa633e8d75347).

- [Scoop Autoupdate Validation](https://github.com/kiro5678/kirobucket/actions/runs/50488731968): passed.
- [Manifest archive validation](https://github.com/kiro5678/kirobucket/actions/runs/50488731922): passed.
- [Workflow lint](https://github.com/kiro5678/kirobucket/actions/runs/50488731960): passed.
- [PR title validation](https://github.com/kiro5678/kirobucket/actions/runs/50488731939): passed.
- [Pull Request Handler](https://github.com/kiro5678/kirobucket/actions/runs/50488731920): passed.
- [Windows Scoop install/uninstall test](https://github.com/kiro5678/kirobucket/actions/runs/50488731929): passed. Eleven desktop apps installed and uninstalled; executable and shortcut targets, Huedra portable marker/data junction, Vantel updater marker, persisted-data survival, and cleanup were checked.
