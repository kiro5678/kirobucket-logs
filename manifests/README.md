# Manifest investigation logs

Historical report files restored from `kirobucket` commit `ae31afaf8198d787dc111ff7898d6bb047163001`, immediately before the original `logs/manifests/` directory was removed in commit `510660bd78a398f584a6817544d214848c7cc198`.

All 16 historical reports were copied without content changes and verified by matching their Git blob SHA values.

## Historical reports

- [2026-11-01-game-overlay.md](2026-11-01-game-overlay.md)
- [2026-11-01-k-toolz.md](2026-11-01-k-toolz.md)
- [2026-11-01-layer-orfeo-pulse-monitor.md](2026-11-01-layer-orfeo-pulse-monitor.md)
- [2026-11-01-notch-additions.md](2026-11-01-notch-additions.md)
- [2026-11-02-excavator-repairs.md](2026-11-02-excavator-repairs.md)
- [2026-11-02-prism-download-manager-astraeus.md](2026-11-02-prism-download-manager-astraeus.md)
- [2026-11-02-winlestia-downloadorganizer.md](2026-11-02-winlestia-downloadorganizer.md)
- [2026-11-07-autorun-organizer.md](2026-11-07-autorun-organizer.md)
- [2026-11-10-purge-foxdesktop-whispra.md](2026-11-10-purge-foxdesktop-whispra.md)
- [2026-11-16-oo-msi-package-verification.md](2026-11-16-oo-msi-package-verification.md)
- [2026-11-16-oo-package-layout-inspection.md](2026-11-16-oo-package-layout-inspection.md)
- [2026-11-16-oo-products-static-inspection.md](2026-11-16-oo-products-static-inspection.md)
- [2026-11-18-orfeo-portable-temp-test.md](2026-11-18-orfeo-portable-temp-test.md)
- [2026-11-19-orfeo-scoop-extraction.md](2026-11-19-orfeo-scoop-extraction.md)
- [couch-launcher-1.0.0-installer-probe.md](couch-launcher-1.0.0-installer-probe.md)
- [orbit-0.0.18-installer-probe.md](orbit-0.0.18-installer-probe.md)

- [official-manifest-import-2026-10-30.txt](official-manifest-import-2026-10-30.txt) — complete 2026-10-30 import inventory from Scoop Main and Extras (4,090 imported manifests).

## Portability records migrated from `docs/manifest-portability.md`

Detailed investigation and portability records are stored here. The generated classification and installer-type tables remain in [`docs/manifest-portability.md`](../docs/manifest-portability.md).

- [Runtime behaviour checks](manifest-runtime-behaviour-checks.md)
- [Portable candidate lifecycle checks — November 19, 2026](2026-11-19-to-27-portable-candidate-lifecycle-records.md)
- [Summary](2026-11-19-openuu-isle-portability-records.md)
- [Manifest review](manifest-review-portability-records.md)
- [Classification rules for future manifest changes](manifest-portability-classification-rules.md)
- [Official references](2026-11-14-to-25-application-portability-records.md)
- [Requested desktop applications — November 28, 2026](2026-11-28-requested-desktop-applications.md)
- [Requested desktop applications — December 8, 2026](2026-12-08-requested-desktop-applications.md)
- [Requested Windows applications — December 9, 2026](2026-12-09-requested-windows-applications.md)
- [Windows privacy and utility candidates — December 10, 2026](2026-12-10-windows-privacy-utility-candidates.md)
- [Requested Windows applications — December 13, 2026](2026-12-13-requested-windows-applications.md)
- [Requested Windows application batch — December 15, 2026](2026-12-15-requested-windows-application-batch.md)
- [Nuvio Desktop 0.1.44-beta — Windows MSI extraction](2026-12-15-nuvio-desktop-portability.md)
- [Driver Hub 1.5.0 — NSIS payload extraction (2026-12-15)](2026-12-15-driverhub-and-related-portability-records.md)

## New workflow runs

New persistent inspection reports should be stored in unique paths under:

`manifests/runs/<run-id>/<report-name>.md`

This prevents a rerun from overwriting a historical report. Temporary runner diagnostics should remain GitHub Actions Artifacts rather than being committed here.
