# Manifest investigation references

This folder contains the curated records retained from the former `manifests/` directory.

## Manifest-specific issues

- [Consolidated unique issues and resolution history](manifest-unique-issues.md) — the concise issue register, detailed MuMuPlayer upgrade procedure, full repository incident history, workflow change log, and required incident-record format.

## Project review

- [Projects under review](reviewed-github-projects.md) — the current queue of projects whose Scoop packaging or runtime checks remain pending.
- [Project review history](project-review-history.md) — dated research, packaging decisions, release details, and validation records.
- [Unavailable manifest candidates](unavailable-manifest-candidates.md) — the current unavailable-candidate list and unresolved Windows packaging blockers; dated batch research is kept in project review history.


## Cross-platform package notes

- [Cross-platform apps and release packages](cross-platform-packages.md) — records non-Windows release packages for projects that also have Windows Scoop manifests, so the Windows bucket is not mistaken for the complete upstream distribution.

## Portability classification

- [Portability classification rules](portability-classification-rules.md) — a concise reference for classifying Scoop manifests.
- [Manifest authoring guide](manifest-authoring.md) — the full Arabic guide covering Portable / Nonportable / Review decisions, installer extraction, Checkver, Autoupdate, persistence, and validation.

## Future maintenance

Add only a distinct issue with evidence-supported symptoms and causes. When a failure repeats with the same root cause, update its existing entry or the main problem-resolution knowledge base rather than creating another copy. Do not store routine additions, successful-run transcripts, or repeated raw workflow output as incident records.