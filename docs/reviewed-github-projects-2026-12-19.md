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

## Additional requested projects — 2026-12-19

| Project | Manifest | Version | Windows package | SHA-256 |
| --- | --- | --- | --- | --- |
| Turbo Reader | `bucket/turbo-reader.json` (existing) | 0.39.0 | `Turbo.Reader_0.39.0_x64_portable.zip` | `99f29f85542a889f34710f76edefe6bdff9d082d1709aa6444c8a125c82de8e7` |
| Reims-Go | `bucket/reims-go.json` (updated) | 0.3.0 | `reims-go-v0.3.0-windows-amd64.zip` | `681f210e31b7217f2539c6589907da4eee9f9c4e6b39b96bf4337207d7018270` |
| MyXterm | `bucket/myxterm.json` (new) | 0.1.3 | `myxterm-windows-x86_64-v0.1.3.zip` | `22a6a2b4e8c0495b86b565c488c8ef7094664cfd69149e4cef325e41396c06be` |
| ClipRec | `bucket/cliprec.json` (new) | 0.4.2 | `cliprec.exe` | `e4a7128bb0d34bda89787b3d8b5b52cdecbb8508f68ebd3cbea0b5a64a0fbf18` |
| TubeHaus | `bucket/tubehaus.json` (new) | 3.0.0 | `TubeHaus-3.0.0-win-x64-portable.zip` / `TubeHaus-3.0.0-win-arm64-portable.zip` | `f01270453b49499e57e809e08839316fa0fb30106faa1752ebbdc452d851027e` / `c4e3377e16e305b60edd267d4bb1a1ad58bab475079a59d0405ce0a9735219ee` |

### Duplicate and source review

- Turbo Reader already existed in KiroBucket and exactly matched the upstream Scoop manifest in `t21dev/scoop-bucket`; it was retained and added to the category index.
- Reims-Go already existed in KiroBucket. Its existing portable ZIP manifest was retained; the license was corrected to Apache-2.0 from the upstream `LICENSE` file.
- MyXterm and TubeHaus had upstream Scoop manifests in `adramelech/scoop-bucket` and `biolend83/tubehaus`; their official portable ZIP configurations were used as the starting point.
- ClipRec is a different project from the existing `cliprecorder` manifest. Its standalone `cliprec.exe` was chosen instead of `ClipRec-Setup.exe`, which performs an application install. No license file was published in its source repository; the manifest records the license as Unknown rather than blocking the package.

### Packaging decisions

All five projects publish Windows binaries. MyXterm and TubeHaus use portable ZIPs, Turbo Reader and Reims-Go use portable ZIPs already represented in KiroBucket, and ClipRec uses its standalone executable. TubeHaus includes separate x64 and ARM64 archives. Reims-Go requires hardware virtualization and a Vulkan-capable discrete GPU. MyXterm preserves its `data` folder through Scoop persistence; Turbo Reader already does the same.

### Validation

KiroBucket PR [#509](https://github.com/kiro5678/kirobucket/pull/509) was squash-merged successfully. Merge commit: [`a2aef500ef71b5bc583b12c6322f179a8d23a9a0`](https://github.com/kiro5678/kirobucket/commit/a2aef500ef71b5bc583b12c6322f179a8d23a9a0).

#### Windows Scoop lifecycle test

- [Dedicated five-manifest install/verify/uninstall test](https://github.com/kiro5678/kirobucket/actions/runs/50506992959): passed. Turbo Reader, Reims-Go, MyXterm, ClipRec and TubeHaus installed. Executable paths, Start Menu shortcuts, persisted-data folders and uninstall cleanup were verified.
- The same dedicated workflow also passed Scoop manifest formatting, SHA-256 structure checks, `checkver` and `autoupdate` tests for all five manifests.

#### Post-merge checks by changed manifest

All listed workflows completed successfully on the post-merge master history. The unrelated Excavator commit changed only three other manifests; it did not modify the requested projects.

| Manifest | checkver | Archive extraction | Full Scoop install | Autoupdate |
| --- | --- | --- | --- | --- |
| ClipRec | [PASS](https://github.com/kiro5678/kirobucket/actions/runs/50508358014) | [PASS](https://github.com/kiro5678/kirobucket/actions/runs/50508432338) | [PASS](https://github.com/kiro5678/kirobucket/actions/runs/50508504511) | [PASS](https://github.com/kiro5678/kirobucket/actions/runs/50508611088) |
| MyXterm | [PASS](https://github.com/kiro5678/kirobucket/actions/runs/50508669068) | [PASS](https://github.com/kiro5678/kirobucket/actions/runs/50508743801) | [PASS](https://github.com/kiro5678/kirobucket/actions/runs/50508818024) | [PASS](https://github.com/kiro5678/kirobucket/actions/runs/50508906146) |
| Reims-Go | [PASS](https://github.com/kiro5678/kirobucket/actions/runs/50508984276) | [PASS](https://github.com/kiro5678/kirobucket/actions/runs/50509056282) | [PASS](https://github.com/kiro5678/kirobucket/actions/runs/50509111169) | [PASS](https://github.com/kiro5678/kirobucket/actions/runs/50509213418) |
| TubeHaus | [PASS](https://github.com/kiro5678/kirobucket/actions/runs/50509294762) | [PASS](https://github.com/kiro5678/kirobucket/actions/runs/50509384652) | [PASS](https://github.com/kiro5678/kirobucket/actions/runs/50509441184) | [PASS](https://github.com/kiro5678/kirobucket/actions/runs/50509549061) |

Turbo Reader already existed and was retained without duplication; it was included in the five-manifest PR lifecycle workflow above.

#### Repository-level validation and documentation

- [GitHub Actions workflow validation](https://github.com/kiro5678/kirobucket/actions/runs/50507155781): passed.
- [Push-triggered archive validation](https://github.com/kiro5678/kirobucket/actions/runs/50507155821): passed.
- [Manifest newline normalization](https://github.com/kiro5678/kirobucket/actions/runs/50507155852): passed.
- [Logs repository documentation refresh](https://github.com/kiro5678/kirobucket-logs/actions/runs/50507271472): passed.
- [Repository-dispatch generated documentation refresh](https://github.com/kiro5678/kirobucket/actions/runs/50507289833): passed. The resulting main-branch `categories/manifests.md` contains all five manifests, and `categories/manifest-portability.md` includes the three newly added manifests as Portable (1,786 Portable / 23 Nonportable / 115 Review / 1,924 total).

The first push-triggered [Update Manifest Documentation](https://github.com/kiro5678/kirobucket/actions/runs/50507155827) attempt failed while rebasing generated inventory files over a concurrent documentation update. A separate repository-dispatch refresh then completed successfully, and the generated inventory and portability totals were verified on `kirobucket-logs/main`.

The first push-triggered aggregate [Manifest Pipeline](https://github.com/kiro5678/kirobucket/actions/runs/50507155792) completed with a failure in its final generic CI stage, after all four changed manifests had passed their individual checkver, archive, Scoop install and autoupdate stages. The CI failure was unrelated to this batch: the repository-wide trailing-whitespace test identified three whitespace-only blank lines in `bucket/intelligent-terminal.json`.

That unrelated CI issue was fixed in KiroBucket PR [#510](https://github.com/kiro5678/kirobucket/pull/510), squash-merged as [`9173ed20becf37fa3ec2b5b25e8bd10b10643a5f`](https://github.com/kiro5678/kirobucket/commit/9173ed20becf37fa3ec2b5b25e8bd10b10643a5f). The same PR also filled three previously empty fixed-XAML autoupdate hash entries using the SHA-256 values already present in the validated current manifest. All PR checks passed: [Pull Request Handler](https://github.com/kiro5678/kirobucket/actions/runs/50510318989), [Lint](https://github.com/kiro5678/kirobucket/actions/runs/50510317714), [archive validation](https://github.com/kiro5678/kirobucket/actions/runs/50510317791), [six-app Scoop install/verify/uninstall](https://github.com/kiro5678/kirobucket/actions/runs/50510317719), and [autoupdate validation](https://github.com/kiro5678/kirobucket/actions/runs/50510317745).

After that merge, [push-triggered archive validation](https://github.com/kiro5678/kirobucket/actions/runs/50510510500), [newline normalization](https://github.com/kiro5678/kirobucket/actions/runs/50510510543), and [Scoop Autoupdate Validation](https://github.com/kiro5678/kirobucket/actions/runs/50510511045) passed. The push-triggered [Manifest Pipeline](https://github.com/kiro5678/kirobucket/actions/runs/50510510488) was cancelled while an older workflow-dispatch pipeline remained active; the retry of the original aggregate run is pending behind that active run. The individual requested-manifest validation results above remain successful. An earlier separate manual pipeline run also reported an archive-path issue in `neuber-security-task-manager`, which is outside this batch.
