# KiroBucket Support Archive

Unified support repository for [kirobucket](https://github.com/kiro5678/kirobucket).

## Contents

- [`docs/`](docs/) — canonical project documentation, manifest inventories, authoring guidance, and reference catalogs.
- [`tests/`](tests/) — regression tests and experimental Scoop manifest fixtures.
- [`manifests/`](manifests/) — historical investigation reports and workflow-generated technical reports.\n- [`under review scoop bucket/`](under%20review%20scoop%20bucket/) — staged Scoop manifests retained for review; not an active bucket.\n- [`backup/`](backup/) — manifest snapshots, retired-manifest notes, and import reports.

## Report archive

- [Manifest report index](manifests/README.md)
- [Historical and manually curated reports](manifests/)
- [Workflow run reports](manifests/runs/)

New persistent reports are stored under `manifests/runs/<run-id>/` on this repository's `main` branch. Each run uses its own directory so reports are not overwritten. Short-lived diagnostics remain in GitHub Actions Artifacts.

## Repository layout

The `main` branch is the single canonical branch for documentation, tests, and reports. KiroBucket workflows read and update this branch.
