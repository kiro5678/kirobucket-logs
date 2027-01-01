# Unique technical issues encountered

This is the consolidated record for distinct manifest and workflow issues and the detailed MuMuPlayer Scoop upgrade procedure. The repository-wide problem-resolution knowledge base and workflow change log are maintained separately in [workflow-change-log.md](workflow-change-log.md). The original concise issue register is retained first, followed by the detailed MuMuPlayer procedure. Routine package-addition notes and duplicate issue summaries are not added as new unique-issue entries.
## 1. Portability inventory count did not reconcile — 2026-11-01

The bucket contained 873 root-level manifest JSON files, but the Portable / Nonportable / Review totals accounted for only 853. Assigning the remaining 20 to a class without reviewing them would have fabricated a result.

**Handling:** the summary now labels the 20 as **Not reconciled** rather than silently omitting them or assigning an unsupported portability class.

**Status:** guarded, not fully reconciled.

## 2. Manifest release metadata and Checkver defects — 2026-11-02

A repair batch exposed several independent manifest mistakes:

- **Bloatynosy:** release asset filename and executable shim target did not match the actual release.
- **Haruna:** Windows archive URLs used the gcc suffix instead of the published mingw suffix.
- **muCommander:** Checkver expected a browser URL fragment such as tag/..., although it reads GitHub release metadata. The check was changed to use the release tag field.
- **Sukut:** the manifest referenced an obsolete Inno Setup executable and incorrectly selected Inno extraction; it was changed to the current portable Windows ZIP.
- **ThisIsMyFile:** Checkver was moved to the official version-history page and its New in version ... heading.
- **VoiceStudio:** the installer asset filename and SHA-256 parsing were not aligned with the published Windows asset and SHA256SUMS.txt.

**Status:** manifest definitions were corrected. The historical failed Excavator run was not a valid way to verify the repair: its verification job replayed the completed log from that old run. A fresh full Excavator run is required for new end-to-end evidence.

## 3. Excavator treated transient DNS failure as a broken manifest — 2026-11-02

A temporary DNS error (No such host is known, observed for registry-finder.com) could fail the whole verification job even though it did not establish that the manifest URL was invalid.

**Fix:** the workflow reports DNS-resolution failures as transient network warnings. HTTP 403/404/408/429/5xx responses, Checkver mismatches, invalid URLs, and explicit update failures remain fatal.

**Status:** workflow logic updated; a fresh full run is needed to verify the repaired workflow against current network conditions.

## 4. Generated category index produced NaN labels and omitted entries — 2026-11-02

The category documentation had missing mappings for existing entries, and generated Category Index labels contained NaN.

**Fix:** rebuild labels and counts from actual table rows, restore the missing entries, and add explicit category mappings for Download Organizer and Winlestia.

**Status:** corrected; the documentation workflow completed successfully.

## 5. Autorun Organizer installation failed at shim creation — 2026-11-07

The manifest pointed its shim and shortcut at AutorunOrganizer,1.exe, but the extracted application executable was AutorunOrganizer.exe. The first live Scoop installation therefore failed after extraction when Scoop tried to create the shim.

**Fix:** change both targets to AutorunOrganizer.exe and add a post_install guard that checks the executable under $dir and reports discovered EXE files if it is missing.

**Status:** manifest corrected. The recorded note still identifies a real installation on the user's own Windows PC as a separate, unperformed check.

## 6. Archive inspector selected installer technology from the URL suffix — 2026-11-10

The review workflow selected Inno Setup extraction only when the download URL ended in .exe. FoxDesktop used a direct /download endpoint, so the inspector incorrectly attempted 7-Zip extraction.

Two related workflow defects were also found:

- A PowerShell expression using $appName followed by a colon was parsed as variable/scope syntax and stopped before package inspection. It was changed to use braced variable interpolation.
- bucket/purge.json was absent from the archive-validation workflow's push and pull-request path filters, so changes to that manifest did not trigger its validator.

**Fix:** select the installer engine from explicit manifest metadata, correct PowerShell interpolation, and add the missing path filters.

**Status:** corrected. Subsequent inspector and archive-validation runs passed.

## 7. Orfeo's advertised Portable EXE extracted and ran from TEMP — 2026-11-18 to 2026-11-19

A runtime test of the official Orfeo-1.7.3-portable.exe showed that the single-file launcher extracted its application payload into TEMP. During the isolated 40-second observation, four Orfeo.exe processes ran from temporary directories, six executable files appeared there, and 197 files were present under the isolated TEMP directory.

This was not Scoop extracting the download; it was the application's own launcher behavior.

**Fix:** use the official Setup package instead. Scoop extracts its outer NSIS container and nested $PLUGINSDIR/app-64.7z payload into the managed version directory. A generated launcher sets PORTABLE_EXECUTABLE_DIR so Orfeo chooses its portable data folder and starts from the Scoop directory instead of TEMP.

**Verification:** the later real Scoop lifecycle test confirmed the processes ran from apps/orfeo/current, data was written under Scoop persist, and uninstall/reinstall retained the data marker. See [TEMP observation](https://github.com/kiro5678/kirobucket/actions/runs/44318206990), [extraction experiment](https://github.com/kiro5678/kirobucket/actions/runs/44441542007), and [full lifecycle test](https://github.com/kiro5678/kirobucket/actions/runs/44448560834).

**Related test-harness issue:** early lifecycle-matrix attempts using Windows PowerShell 5.1 hit parser errors in the test script before the app lifecycle ran. The final workflow was restricted to PowerShell 7; this was a test-script compatibility limitation, not an Orfeo runtime failure.

## 8. StackDock documentation and prerelease version parsing disagreed with the actual package — 2026-11-20

Two independent failures appeared during validation:

- The README named StackDock.exe, but the ZIP contained StackDock_0.2.0-beta_x64_portable/StackDock_portable.exe. The manifest's extraction directory and shortcut were corrected to the archive's actual layout.
- Scoop's default GitHub tag regex truncated 0.2.0-beta to 0.2.0-. Checkver was changed to explicitly capture the complete prerelease suffix using the pattern ^v(?<version>[\d.]+-[\w.]+)$.

**Status:** both corrections were verified by subsequent Windows archive and forced-autoupdate runs. See [archive test](https://github.com/kiro5678/kirobucket/actions/runs/44650950721) and [autoupdate test](https://github.com/kiro5678/kirobucket/actions/runs/44651025234).

## 9. GitHub's latest release pointer did not identify the newest stable ytm-rs release — 2026-11-28

The GitHub Releases API latest pointer did not identify the most recently published stable release inspected (ytm-rs v0.4.0, published 2026-11-25).

**Handling:** select the newest release by publication timestamp while excluding drafts and prereleases, rather than assuming the API's latest pointer is always the newest stable version.

## 10. Kostricani Capture advertised a portable asset that was absent — 2026-11-28

RELEASE.json referred to a separate portable EXE, but that file was absent from the downloaded ZIP and its declared direct URL returned HTTP 404. The ZIP did contain an NSIS Setup executable with a nested application payload.

**Handling:** extract the nested NSIS payload from the real ZIP instead of relying on the missing portable EXE. Checkver and Autoupdate were omitted because the download page did not expose a stable versioned asset pattern or verified machine-readable release/hash endpoint; the inspected archive remains pinned for manual review.

## 11. EmberDeck's Inno Setup 7.1.1 payload was unsupported by the pinned extractor — 2026-12-10

7-Zip exposed only the bootstrap portion of the installer, while the pinned Scoop-compatible innounp 2.71.2 exited with code 2 and reported the Inno Setup 7.1.1 payload as unsupported.

**Handling:** do not claim portable extraction. Run the publisher's supported Inno installer silently in per-user mode and target $dir. Because the vendor installation and its per-user Windows registrations still run, the manifest remains Nonportable even though application data is persisted.

## 12. OddSnap's archive-validation workflow was left on an old release — 2026-12-08

The existing manifest was updated to OddSnap v0.10.2, but its archive-verification workflow still downloaded v0.9.0.

**Fix:** update the workflow's pinned download to the current v0.10.2 x64 portable ZIP so validation exercises the same release as the manifest.

## 13. FolderSkin's first PR checks exposed test and lint defects — 2026-12-17

The initial attempt had three unrelated issues: the PR title did not follow Scoop's <manifest-name>: <description> convention, the test workflow omitted checkout, and the script relied on a stale $LASTEXITCODE after invoking Scoop's PowerShell Checkver script.

**Fix:** correct the PR title, add checkout, and handle the Checkver script result explicitly rather than trusting the stale native-process exit code.

**Status:** corrected; the dedicated Windows Scoop installation test and related PR checks passed.

## 14. GitHub App API rate limiting prevented the serial pipeline from dispatching Checkver — 2026-12-18

The serial Manifest Pipeline could not dispatch its Checkver child workflow because the GitHub App installation API returned HTTP 403 rate limiting. This was an orchestration/API limit, not a manifest validation error.

**Workaround:** add and merge a reusable direct-install workflow that does not depend on the blocked child-workflow dispatch. Its six-job run passed.

**Status:** workaround verified; the underlying API rate limit is external.

## 15. ADB Device Manager attempted to extract a ZIP that Scoop had already removed — 2026-12-18

The v2.0 manifest repeated ZIP extraction in pre_install. Scoop's normal install sequence had already extracted the archive before running that hook, and its ZIP extraction routine removes the original archive. The redundant hook therefore attempted to read a file that no longer existed.

**Fix:** remove the redundant pre_install extraction. The real Scoop install then passed archive/hash, shim, shortcut, and extracted-file checks.

**Verification:** [Windows Scoop install](https://github.com/kiro5678/kirobucket/actions/runs/50348856319).

## 16. External asset 404s blocked unrelated broad validation jobs

These failures were recorded separately from the manifests being changed and were not evidence of defects in those changes:

- **BatteryHub v1.1.0:** its pre-existing portable ZIP URL returned HTTP 404 and blocked an older bucket-wide lifecycle run.
- **Quick Pill:** an unrelated package in the Notch Package Extraction Test returned HTTP 404; 20 packages were checked and one failed.

No repair for either upstream asset URL was recorded in these reports. Keep them classified as external blockers, not as manifest fixes.


## 17. MFTECmd manifest omitted the archive SHA-256 and lacked archive-layout verification — 2026-12-22

The existing `eric-mftecmd.json` referenced the official .NET 10 ZIP but did not declare a SHA-256 hash. The manifest also assumed `MFTECmd.exe` was at the archive root without recorded extraction evidence.

**Inspection:** the official `MFTECmd.zip` was downloaded and inspected with 7-Zip in GitHub Actions. The archive contains exactly three root-level files: `MFTECmd.dll`, `MFTECmd.exe`, and `MFTECmd.runtimeconfig.json`. No `extract_dir` is required. The calculated SHA-256 is `71449ed16c9c5c048a64f77f53535056fdfa660077be34b1305cce0c58a278c7`.

**Fix:** add the Scoop schema reference and the verified SHA-256 to `bucket/eric-mftecmd.json`. Keep `bin: MFTECmd.exe` and the existing stable-version/checkver/autoupdate URLs.

**Verification:**
- [Official archive inspection and calculated hash](https://github.com/kiro5678/kirobucket/actions/runs/51092044788).
- [Scoop Checkver validation — Windows PowerShell and PowerShell 7](https://github.com/kiro5678/kirobucket/actions/runs/51092579713).
- [Forced Scoop autoupdate validation — computed hash matched the manifest](https://github.com/kiro5678/kirobucket/actions/runs/51092579640).
- [Manifest archive/hash/path validation](https://github.com/kiro5678/kirobucket/actions/runs/51092579976).
- [Repeat archive hash and 7-Zip layout check](https://github.com/kiro5678/kirobucket/actions/runs/51092579602).

**Status:** corrected and verified. The automatic documentation-table updater was separately unable to find its configured canonical manifest-review document in `kirobucket-logs`; that failure is unrelated to the MFTECmd manifest and did not invalidate the tests above.

## 18. FileHound ZIP manifest and .NET single-file extraction classification — 2026-12-22

The existing `filehound.json` used the standalone `FileHound.exe` release asset. The upstream v1.4.2 release also publishes `FileHound-v1.4.2-win-x64.zip`, which contains the same executable.

**Archive verification:** GitHub Release metadata publishes SHA-256 `9afa389e0c04ac00debb732859076f00257c048822b3160c0d2ece1addc60b61`. GitHub Actions independently downloaded and extracted the 63,498,369-byte ZIP with 7-Zip. It contains exactly one root-level file, `FileHound.exe` (143,418,324 bytes); no `extract_dir` is needed.

**Portability classification:** the upstream build script publishes with `PublishSingleFile=true` and `IncludeNativeLibrariesForSelfExtract=true`. Microsoft's .NET single-file documentation states that Windows extracts those bundled native runtime components beneath `%TEMP%\.net` by default. Wrapping the same EXE in ZIP does not alter this behavior, so FileHound is classified as **Nonportable** under the bucket's portability rules. User settings, indexes and recovery logs remain in `%LOCALAPPDATA%\FileHound`; this user-data path alone does not determine the class.

**Fix:** change the existing `bucket/filehound.json` to the official ZIP URL and verified SHA-256; update the `autoupdate` ZIP template; retain the root-level `FileHound.exe` shim and shortcut; keep the runtime-extraction and data-location notes. Add FileHound to the canonical Nonportable source list and move it from the Portable EXE inventory to Nonportable ZIP.

**Verification:** all targeted checks passed: [7-Zip archive inspection](https://github.com/kiro5678/kirobucket/actions/runs/51093913689), [Scoop archive/hash/path validation](https://github.com/kiro5678/kirobucket/actions/runs/51093913615), [Checkver in Windows PowerShell and PowerShell 7](https://github.com/kiro5678/kirobucket/actions/runs/51093914512), and [Scoop install, shim/shortcut, and uninstall lifecycle](https://github.com/kiro5678/kirobucket/actions/runs/51093930860). The separate generated-documentation workflow failed during its initial setup because its expected canonical manifest-review document was missing; the Nonportable source list and portability inventory were updated directly.

## 19. Sediment Windows Scoop manifest, persisted settings and in-app updater — 2026-12-22

Added `bucket/sediment.json` for the upstream v0.1.1 Windows x64 and ARM64 release binaries. No existing matching manifest was found in the bucket or the checked Scoop Main/Extras/Versions repositories.

**Release verification:** GitHub Release metadata publishes SHA-256 digests for both Windows assets. GitHub Actions independently downloaded each binary and confirmed its SHA-256, PE product name (`Sediment`), description and file version (`0.1.1`). Both binaries are Authenticode `NotSigned`; this is disclosed rather than treated as a checksum failure.

**Manifest design:** use the standalone EXE assets directly; add the `sediment` command shim and Start Menu shortcut; use GitHub Release `tag_name` for Checkver and versioned URLs for both architectures. The manifest does not run the vendor `install.ps1` because that script installs into `%LOCALAPPDATA%`, adds a per-user PATH entry and creates its own shortcut.

**Persist handling:** Sediment stores settings and optionally remembered VirusTotal/Triage API keys in `%APPDATA%\Sediment`. The manifest migrates this directory into `$persist_dir\config` and creates a junction at the original path. Its pre-uninstall hook removes only the junction after verifying the target, leaving persisted settings in place. The lifecycle test simulates an existing settings directory and validates migration, uninstall retention and reinstall reconnection.

**Updater caveat:** Sediment's built-in updater is retained. Upstream code resolves the running executable's canonical path and replaces that executable in place after verifying the release checksum. On a Scoop installation this can update the binary inside the current version directory without updating Scoop's version metadata. The manifest note warns users to use Scoop for version updates; it does not silently disable the in-app feature.

**License:** `PolyForm-Small-Business-1.0.0`, not an OSI-approved open-source license. The manifest links the exact license and calls out its small-business and commercial-use eligibility terms.

**Verification:** [release binary inspection and SHA-256 checks](https://github.com/kiro5678/kirobucket/actions/runs/51095732608), [targeted Checkver](https://github.com/kiro5678/kirobucket/actions/runs/51096418168), [forced Scoop Autoupdate with both architecture hashes discovered](https://github.com/kiro5678/kirobucket/actions/runs/51096987257), [full Scoop installation validation](https://github.com/kiro5678/kirobucket/actions/runs/51096748614), and [settings migration, shim/shortcut, uninstall, and reinstall lifecycle](https://github.com/kiro5678/kirobucket/actions/runs/51096644674) all passed. The separate generated-documentation workflow remains blocked because its script expects `docs/Manifest Review and Unavailable Projects.md`, which is absent from the canonical support archive; the Forensics category and portability inventory were updated directly.

## 20. FileHound Inno Setup extraction manifest — 2026-12-22

The official v1.4.2 release also publishes `FileHound-Setup-v1.4.2.exe`. The upstream installer source identifies Inno Setup 6.2+; this is not an NSIS or MSI package.

**Release verification:** GitHub Release metadata publishes SHA-256 `2eed2bc9520cf644fc5b48ea60d3ce9e6ff3585432265987a7ec4db83d896007` for the Setup executable.

**Manifest design:** use the Setup EXE with `innosetup: true`, allowing Scoop's `innounp` helper to extract the application payload without executing vendor setup tasks. Keep the root-level `FileHound.exe` shim and Start Menu shortcut. Checkver follows the GitHub latest release; Autoupdate uses the release asset digest.

**Runtime and classification:** the Inno script packages a framework-dependent build and downloads the .NET 10 Desktop Runtime from Microsoft only when the actual installer runs. Scoop's extraction-only mode does not run that bootstrapper, so the .NET 10 Desktop Runtime must be installed separately. FileHound remains **Nonportable** because this required runtime is outside the Scoop application directory. The app's settings, indexes and recovery logs remain under `%LOCALAPPDATA%\\FileHound`.

**Verification:** the dedicated Windows lifecycle workflow now checks the Setup URL and publisher digest, asserts `innosetup: true`, and installs/uninstalls the manifest through Scoop. Its result is pending; no successful extraction or runtime launch is claimed until that workflow completes.


---

## MuMuPlayer Scoop Upgrade Handling

### Root cause

The MuMuPlayer NX-main installer stores its installation path in uninstall registration, service configuration and JSON configuration files. The earlier manifest attempted to avoid installer error 80011 by moving the complete application payload to:

$persist_dir\install

That avoided the original version-path conflict, but it put program binaries in Scoop's persistent-data directory. As a result, apps\mumuplayer\<version> contained only a launcher and Scoop metadata while the real application lived under persist\mumuplayer\install. This is not the intended Scoop layout.

### Corrected layout

The manifest now separates the stable registration path from the physical versioned payload:

apps\mumuplayer\<version>\       MuMu program files
apps\mumuplayer\current          Scoop junction to the active version
persist\mumuplayer\configs       user configuration
persist\mumuplayer\vms           virtual-machine data
persist\mumuplayer\nx_device     device/engine data

MuMu's Registry entries, service image path, install_config.json, VM configuration references and launcher use apps\mumuplayer\current. Scoop updates that junction to the active version, while the binary files remain in the version directory.

### Upgrade sequence

Scoop removes the old current junction before running the new install hook. The manifest then:

1. Reads the previous root from MuMu's uninstall registration/configuration. If those references are stale because they use the removed current junction, it searches the existing Scoop version directories for a complete MuMu installation.
2. Creates a temporary current junction pointing to the new empty version directory. The hook refuses to replace a non-junction or an unexpected existing target.
3. Moves the previous MuMu program files into the new version directory with Robocopy /MOVE. For installations created by the previous manifest, the source may be persist\mumuplayer\install.
4. Rewrites Registry, service and configuration paths to apps\mumuplayer\current.
5. Temporarily moves the persisted configs, vms and nx_device directories into the new version directory so the MuMu installer can access them through its stable current path.
6. Runs install_prepare and commit using the same final, unquoted NSIS argument: /D=<Scoop app path>\current.
7. After the hook returns, Scoop's normal persist_data stage moves those directories back to persist\mumuplayer and creates the version-local persist junctions. Scoop then links current to the installed version.

The installer executable is staged outside the destination directory so that the NSIS installer does not see its own setup file in the target.

### Rollback and uninstall

Before modifying the installation, the hook snapshots MuMu's uninstall Registry entries, configuration files and service image path. If install_prepare or commit fails, it reverses the program-file move, restores the persisted directories to their original location, restores the prior current link where possible, and restores the snapshots. If rollback is incomplete, the recovery directory is retained and its path is reported.

The legacy persist\mumuplayer\install directory is not recursively deleted during migration. Its program files are moved out; only known data junctions may remain. During full Scoop uninstall, the hook removes MuMu's service and uninstall registration only when they refer to the current or legacy root. It detaches only verified legacy data junctions and removes the legacy directory only if it is empty. Scoop remains responsible for deleting the version directory. The configs, vms and nx_device persist folders are retained.

### Applying the corrected manifest to the existing same-version installation

The upstream version is still 1.8.16.6114; the manifest does not invent a new upstream version just to force a reinstall. After refreshing the bucket, use Scoop's documented force-update option so the same version is reinstalled with the corrected manifest:

    scoop update
    scoop update mumuplayer -f

Do not manually delete persist\mumuplayer\install, configs, vms or nx_device. The migration hook needs the legacy install root and persisted data to move them safely. Do not use scoop uninstall -p for this migration.

### Regression coverage and limitations

.github/workflows/mumuplayer-scoop-upgrade-test.yml validates the manifest with Scoop's official checkver and parses the embedded PowerShell hooks. tests/mumuplayer-stable-root.Tests.ps1 simulates:

- Migration from the previous persist\install layout.
- An injected 80011 failure and reverse-move rollback.
- A successful migration with binaries in the version directory.
- Scoop's persist_data and current junction lifecycle.
- A subsequent upgrade after current has been unlinked.
- The existing 80002 prepare/commit retry paths.
- Preservation of VM, configuration and device data through a full Scoop uninstall.

The regression uses a mock installer. It does not run the real MuMu installer, boot Android, verify host virtualization drivers or validate a Windows reboot. The first real upgrade on the user's machine remains the final integration test.

---

## 21. Sukut ZIP's actual top-level directory differed from its documented/package-source name — 2026-12-24

The Sukut 0.6.0 Windows ZIP passed its SHA-256 check, but the manifest's extraction directory did not match the archive. The initial manifest expected `Sukut-0.6.0-win-x64`; removing `extract_dir` was also incorrect because the archive does not place `Sukut.exe` directly at the ZIP root. GitHub Actions' 7-Zip inspection showed the actual paths under `Sukut-0.6.0-r3-win-x64/\`, including `Sukut-0.6.0-r3-win-x64/Sukut.exe`.

**Fix:** set the current manifest's `extract_dir` to `Sukut-0.6.0-r3-win-x64` and its autoupdate template to `Sukut-$version-r3-win-x64`. Keep `bin` as `Sukut.exe`; Scoop strips the verified top-level directory before creating the shim and shortcut. The release asset hash remains `75b29fcab4b71aa5e28f665fde566239e286860d3d01f0312d34c12644e7138d`, matching the GitHub release asset digest.

**Verification:** [manifest archive/path validation passed](https://github.com/kiro5678/kirobucket/actions/runs/51591724186).

**Maintenance note:** the archive currently uses the literal `r3` package-directory suffix. The checkver script discovers the version, release tag and ZIP filename, not the ZIP's internal directory name. Reinspect the next release archive and update the suffix in both `extract_dir` and `autoupdate.extract_dir` if the publisher changes it.


## 2026-12-26 — Add four requested desktop apps with explicit lifecycle handling

- **DocPipe 0.4.4:** use the official Tauri NSIS setup with `/S` and `/D=$dir`, declare the Rust package executable, and run the generated Tauri uninstaller with the Scoop directory override. Classify Nonportable because WebView2 is a system runtime that the official setup may download and install.
- **Ghost Proxifier Pro 1.3.1:** use the official MSI rather than its ZIP because the product's Watchdog credential broker is a Windows service. Keep the MSI in the Scoop version directory for both `/i` and `/x`, stop the exact `GhostProxifier` service before removal, and check/remove a residual registration after MSI uninstall. Do not guess the main executable path.
- **Stillvale 0.10.0:** use the official Tauri NSIS setup and uninstaller. The application stores its wallpaper library under Tauri's app-local data directory, `%LOCALAPPDATA%\\studio.stillvale.desktop\\library`; migrate that directory into Scoop persist only when the destination is empty, reject conflicting data, and remove only a junction that still points to the expected persist directory. Keep the built-in updater enabled.
- **PUW Notch 1.0.64:** its custom installer has an auto-run CLI but keeps a completion window open until it receives `WM_CLOSE`. The manifest disables startup-task and vendor shortcut creation, waits for the payload and its HKCU uninstall entry, then closes the completed setup window. Do not invoke the vendor uninstaller: it always requests elevation, deletes its recorded registry entry, and schedules deletion of the entire supplied installation directory. The Scoop hook instead removes only its own registry/task entries that point inside the Scoop app root.
- **Verification boundary:** manifest JSON parsing and GitHub workflow syntax are separate from a successful Windows Scoop install/update/uninstall cycle. Do not mark any app lifecycle as passed until its dedicated GitHub Actions job completes successfully.

## 2027-01-01 — ToysRust native portable executable and pinned current URLs

- **Affected manifest:** `bucket/toysrust.json`, official release `v0.8.1`.
- **Package behavior:** ToysRust publishes standalone Windows x64 and ARM64 executables, not an installer or archive. The app enters portable mode when `ToysRust-data` exists beside the executable; declare that directory under Scoop `persist`, and expose `toysrust.exe` through `bin` and a Start Menu shortcut. Do not run the EXE with installer arguments or use an archive extraction marker.
- **Validation issue:** The archive-path validator rejects an unresolved `$version` variable in a manifest's current download URL. Pin the current architecture URLs to the literal release version (for example, `v0.8.1/toysrust-0.8.1-x64.exe`); keep `$version` in `autoupdate` URLs and the release-tag digest lookup.
- **SHA-256:** Use the official GitHub release asset digests for each architecture: x64 `eb76b3c7d02655393b296d998d7622f69f980939d0030d611258daf31e2d8a4e`; ARM64 `0a5f7ae03b13332dabb0b5f7965ee1281ea7f0bfc9a8e0911ee4ee9ebfbc29af`.
- **Verification:** Scoop install/uninstall, persisted-data setup, shim and shortcut creation passed in [run 53188652680](https://github.com/kiro5678/kirobucket/actions/runs/53188652680). Archive validation passed in [run 53188652661](https://github.com/kiro5678/kirobucket/actions/runs/53188652661), Checkver in [run 53188652750](https://github.com/kiro5678/kirobucket/actions/runs/53188652750), and autoupdate validation in [run 53188652646](https://github.com/kiro5678/kirobucket/actions/runs/53188652646).
