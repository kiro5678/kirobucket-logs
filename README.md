# KiroBucket Support Archive

Unified support repository for [kirobucket](https://github.com/kiro5678/kirobucket).

## Contents

- [`docs/`](docs/) — canonical project documentation and generated manifest views.
- [`categories/`](categories/) — functional category assignments, the developer index, Nonportable classification source data, and synchronized manifest-view copies.
- [`tests/`](tests/) — regression tests and experimental Scoop manifest fixtures.
- [`manifests/`](manifests/) — historical investigation reports and workflow-generated technical reports.
- [`under review scoop bucket/`](under%20review%20scoop%20bucket/) — staged Scoop manifests retained for review; not an active bucket.
- [`backup/`](backup/) — manifest snapshots, retired-manifest notes, and import reports.

## Report archive

- [Manifest report index](manifests/README.md)
- [Historical and manually curated reports](manifests/)
- [Dated workflow reports](manifests/)

Persistent reports are grouped into one `manifests/YYYY-MM-DD-logs.md` file per Cairo calendar date. Multiple project and workflow results from the same date are appended as sections in that daily file; short-lived diagnostics remain in GitHub Actions Artifacts.

## Source of truth and automation

The `main` branch is the single canonical branch for documentation, category data, tests, and reports.

- Maintain project guidance and manually curated documentation in `docs/`.
- Maintain functional category assignments in `categories/categories.md`, developer groupings in `categories/categories Developer Index.md`, and Nonportable classification inputs in `categories/manifest-portability-nonportable.md`.
- KiroBucket reads manifests from `kirobucket/bucket/` and category data from this repository.
- The manifest workflow publishes the category index, developer index, portability inventory, and generated manifest views into `docs/`. Generated sorting views are also mirrored under `categories/` for compatibility; the `docs/` copies are the canonical published views.
- Changes to documentation or category source files request a manifest-view refresh in `kirobucket`. Generated-view commits are excluded from redispatch to prevent a loop.

The refresh workflow requires the `KIROBUCKET_LOGS_TOKEN` Actions secret in this repository. It must be allowed to dispatch workflows in `kirobucket`.

## Manifests

- [Complete manifest inventory](docs/manifests.md)
- [Functional categories](docs/categories.md)
- [Developer index](docs/categories-developer-index.md)
- [Portability inventory](docs/manifest-portability.md)
- [Nonportable classification source](docs/manifest-portability-nonportable.md)
- [Manifest review](docs/manifest-review.md)
