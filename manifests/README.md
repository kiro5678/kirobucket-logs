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

## Portability records by date

All portability and installer investigation logs are grouped into one Markdown file per date. Undated material and the standing classification rules are kept separately.

- [2026-11-10-portability-records](2026-11-10-portability-records.md)
- [2026-11-13-portability-records](2026-11-13-portability-records.md)
- [2026-11-14-portability-records](2026-11-14-portability-records.md)
- [2026-11-15-portability-records](2026-11-15-portability-records.md)
- [2026-11-16-portability-records](2026-11-16-portability-records.md)
- [2026-11-17-portability-records](2026-11-17-portability-records.md)
- [2026-11-18-portability-records](2026-11-18-portability-records.md)
- [2026-11-19-portability-records](2026-11-19-portability-records.md)
- [2026-11-20-portability-records](2026-11-20-portability-records.md)
- [2026-11-22-portability-records](2026-11-22-portability-records.md)
- [2026-11-25-portability-records](2026-11-25-portability-records.md)
- [2026-11-27-portability-records](2026-11-27-portability-records.md)
- [2026-11-28-portability-records](2026-11-28-portability-records.md)
- [2026-12-08-portability-records](2026-12-08-portability-records.md)
- [2026-12-09-portability-records](2026-12-09-portability-records.md)
- [2026-12-10-portability-records](2026-12-10-portability-records.md)
- [2026-12-13-portability-records](2026-12-13-portability-records.md)
- [2026-12-15-portability-records](2026-12-15-portability-records.md)
- [2026-12-16-portability-records](2026-12-16-portability-records.md)
- [Undated portability records](undated-portability-records.md)
- [Portability classification rules](portability-classification-rules.md)

## New workflow runs

New persistent inspection reports should be stored in unique paths under:

`manifests/runs/<run-id>/<report-name>.md`

This prevents a rerun from overwriting a historical report. Temporary runner diagnostics should remain GitHub Actions Artifacts rather than being committed here.
