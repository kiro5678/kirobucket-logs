# Manifest review — 2026-12-15

## Scope

Reviewed the six requested upstream projects and checked the KiroBucket bucket, Scoop Main/Extras, and relevant third-party Scoop buckets for existing manifests before making changes.

## Results

| Project | Decision | Notes |
| --- | --- | --- |
| [DeskPods](https://github.com/MatanBoo/DeskPods) | Added as `DeskPods` | Windows 11 app; uses the official `DeskPods-v0.10.0-beta.zip` portable package. The manifest persists `settings.json`, `folders`, `icons`, `items`, `games`, and `hostlnk` so data remains in Scoop's persist area. |
| [Lighter](https://github.com/416rehman/Lighter) | Added as `lighter` | Used the official upstream Scoop manifest/package pattern. Includes x64 and ARM64 portable ZIPs, CLI bin shim, and GUI shortcut. |
| [QNotch](https://github.com/Somafet/qnotch) | Updated existing `qnotch` | Replaced the framework-dependent EXE package with the official self-contained ZIP; no separate .NET Desktop Runtime prerequisite in the manifest. |
| [SnowAir](https://github.com/CM-idea/SnowAir) | Existing manifest retained | No duplicate created. Updated the documentation record to v0.1.33. |
| [atrium-desktop](https://github.com/wynter-yaxley/atrium-desktop) | Existing manifest retained | Existing KiroBucket entry; no duplicate created. |
| [Macro Deck](https://github.com/Macro-Deck-App/Macro-Deck) | Existing manifest retained | Existing KiroBucket portable ZIP entry; no duplicate created. |
| [WhatsAppGo](https://github.com/shukiv/whatsappgo) | Not added | Upstream project is a native Linux client; no Windows package was found. |

## Package sources and hashes

- DeskPods v0.10.0-beta portable ZIP: `2a2d1458ce9c0347f211d4d302cdf4d7e45743d8c99f8e29904ca695fdf524c7`.
- Lighter v1.0.2 x64 portable ZIP: `267c8cfcc2c6ff2dec752e92a4e99383cb7a43585b92db049132c077b3cb5227`.
- Lighter v1.0.2 ARM64 portable ZIP: `3e6ca001a5e5960fda753fd6dc490567a2113acc7c1879de9e2bcb36759a44c3`.
- QNotch v0.15.0 self-contained ZIP: `61d043d2cc38dbcf1b966c36a769ef946fbba852e8a9837d7ce23d77f50350f4`.

The hashes above match the SHA-256 digests published with the corresponding official GitHub release assets.

## Validation

- PR [#459](https://github.com/kiro5678/kirobucket/pull/459) passed its required PR checks and was squash-merged into `master` as commit `d9eb4e17ac17078d8436e26f09b2f57b2ee7b45a`.
- The post-merge checkver, archive-path/hash extraction, and autoupdate validations completed successfully for DeskPods, Lighter, and QNotch.
- The repository CI completed successfully in both Windows PowerShell and PowerShell 7.
- The independent `Notch Package Extraction Test` workflow failed on an unrelated upstream asset request: `Quick Pill` returned HTTP 404. Its log reports 20 packages tested and one failure. This did not fail the manifest archive validation, per-manifest checkver/autoupdate runs, PR notch validation, or CI.

## Documentation

Functional categories were updated in [docs/categories.md](https://github.com/kiro5678/kirobucket-logs/blob/main/docs/categories.md):
- DeskPods → Desktop Organizers & Fences.
- Lighter → Media & Audio/Video.
- SnowAir's entry refreshed to v0.1.33.

The manifest inventory generation/publishing workflow was triggered by the merge and was still processing when this report was written; see [the post-merge Actions runs](https://github.com/kiro5678/kirobucket/actions).
