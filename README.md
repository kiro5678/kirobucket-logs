# KiroBucket Support Archive

Unified support repository for [kirobucket](https://github.com/kiro5678/kirobucket).

## Contents

- [`docs/`](docs/) — project guidance, authoring rules, review records, and technical documentation.
- [`categories/`](categories/) — functional category assignments, developer index, portability classifications, and generated manifest inventory views.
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
- The manifest workflow generates the manifest inventory, its sorted views, and the portability inventory directly in `categories/`. These generated category views are not copied into `docs/`.
- Changes to documentation or category source files request a manifest-view refresh in `kirobucket`. Generated category-view commits are excluded from redispatch to prevent a loop.

The refresh workflow requires the `KIROBUCKET_LOGS_TOKEN` Actions secret in this repository. It must be allowed to dispatch workflows in `kirobucket`.

## Manifests

- [Complete manifest inventory](categories/manifests.md)
- [Functional categories](categories/categories.md)
- [Developer index](categories/categories%20Developer%20Index.md)
- [Portability inventory](categories/manifest-portability.md)
- [Nonportable classification source](categories/manifest-portability-nonportable.md)
- [Reviewed GitHub projects](docs/reviewed-github-projects.md)
