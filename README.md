# KiroBucket Archive

Public support repository for [kirobucket](https://github.com/kiro5678/kirobucket).

## Branches

| Branch | Purpose |
| --- | --- |
| [`workflow-data`](https://github.com/kiro5678/kirobucket-logs/tree/workflow-data) | Canonical documentation and regression tests checked out by KiroBucket CI. |
| [`logs`](https://github.com/kiro5678/kirobucket-logs/tree/logs) | Persistent technical reports and workflow-generated records. |

## Start here

- [Manifest report index](https://github.com/kiro5678/kirobucket-logs/blob/logs/manifests/README.md)
- [Historical inspection reports](https://github.com/kiro5678/kirobucket-logs/tree/logs/manifests)
- [Documentation and tests](https://github.com/kiro5678/kirobucket-logs/tree/workflow-data)

New persistent reports are stored as individual files under `manifests/runs/<run-id>/` on the `logs` branch. Short-lived diagnostics remain in GitHub Actions Artifacts.
