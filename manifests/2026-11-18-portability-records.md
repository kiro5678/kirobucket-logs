# Portability records — 2026-11-18

## Fort Firewall

- [`fort-firewall`](https://github.com/kiro5678/kirobucket/blob/master/bucket/fort-firewall.json) — **Portable (Inno Setup payload extraction)**: Scoop extracts the `{app}` payload without running the vendor setup, creates the upstream-required `README.portable` marker, persists `Data`, and adds a shortcut to `FortFirewall.exe`. Fort's portable mode requires Administrator rights when the optional Windows Service is not installed; installing that service also registers the driver. This manifest does not install the service.

- The archive-validation workflow now uses the same `innounp` 2.71.3 package and SHA-256 as Scoop Main. It validates the Inno payload, release checksums, and the declared executable path.
