# KiroBucket Logs

Public, persistent archive for inspection reports and workflow-generated technical records from [kirobucket](https://github.com/kiro5678/kirobucket).

## Branch layout

- `logs` — durable report archive. Historical manifest reports live in `manifests/`; new workflow runs are stored separately under `manifests/runs/<run-id>/`.
- `workflow-data` — shared documentation and regression-test source used by KiroBucket workflows.

## Archive rules

- Keep one report per file; do not append unrelated reports into one large document.
- Preserve historical reports and use unique run IDs for new execution records.
- Do not commit temporary binaries or downloaded installers into this archive. Keep short-lived diagnostics as GitHub Actions Artifacts.
- Update the report index when adding historical or manually curated reports.

## Main links

- [Manifest report index](manifests/README.md)
- [Historical manifest reports](manifests/)
- [Workflow data branch](https://github.com/kiro5678/kirobucket-logs/tree/workflow-data)
