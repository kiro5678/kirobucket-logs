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

## Source of truth and automation

The `main` branch is the single canonical branch for documentation, tests, and reports.

- Edit and maintain documentation only in this repository's `docs/` directory.
- KiroBucket uses the manifests in `kirobucket/bucket/` as input and publishes generated manifest views back into this repository's `docs/`.
- The primary bucket repository does not maintain a second `docs/` directory.
- Changes under `docs/` request a manifest-view refresh in `kirobucket`; generated-view commits are excluded from redispatch to prevent a loop.

The refresh workflow requires the `KIROBUCKET_LOGS_TOKEN` Actions secret in this repository. It must be allowed to dispatch workflows in `kirobucket`.

## Manifests

- [Complete manifest inventory](docs/manifests.md)
- [Functional categories](docs/categories.md)
- [Portability inventory](docs/manifest-portability.md)
- [Manifest review](docs/manifest-review.md)
