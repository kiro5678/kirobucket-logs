# Manifest investigation logs

## New workflow runs

New persistent inspection reports should be stored in unique paths under:

`manifests/runs/<run-id>/<report-name>.md`

This prevents a rerun from overwriting a historical report. Temporary runner diagnostics should remain GitHub Actions Artifacts rather than being committed here.
