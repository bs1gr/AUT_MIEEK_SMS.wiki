# Release History

← [[Security]] | Back to: [[Home]] →

---

## Current Release

**v1.18.32** — June 21, 2026

- 8 CI/CD workflow correctness bugs fixed (post-v1.18.31 audit)
- E2E: all page navigation paths corrected for HashRouter
- Android: release signing configured
- i18n: 43 missing analytics keys added to `el/` namespace
- ruff pinned to exact version (prevents WinError 5 on Windows upgrade)

---

## Release Milestones

| Version | Date | Key Milestone |
|---|---|---|
| **v1.18.32** | Jun 2026 | CI audit · E2E HashRouter fix · 43 i18n keys |
| **v1.18.31** | Jun 2026 | Docker stack restored · Android signed APK · esbuild fix |
| **v1.18.30** | Jun 2026 | Checkpoint: 31 releases archived · 25 CVEs resolved |
| **v1.18.29** | Jun 2026 | 8 chart types · email delivery · SMTP SSL/TLS · 18 new tests |
| **v1.18.28** | Jun 2026 | Email status badge · HMR fix (AuthContext named export) |
| **v1.18.26** | Jun 2026 | Directory flatten · 50 CodeQL alerts resolved · CSV header fix |
| **v1.18.25** | Jun 2026 | First post-flatten clean release · version gate hardening |
| **v1.18.22** | May 2026 | Analytics export RBAC fix · fast-uri security update |
| **v1.18.21** | Apr 2026 | Weighted special participation · custom score display |
| **v1.18.25** | Apr 2026 | QNAP PostgreSQL hardening · installer SQLite/QNAP selection |
| **v1.18.25** | Mar 2026 | Control Panel · auto-updater · offline queues · notification bell |
| **v1.18.25** | Mar 2026 | **Analytics Revival** — 5,587 lines: dashboards, 20+ endpoints, ML predictions |
| **v1.18.25** | Mar 2026 | **First official public release** · 0 Dependabot alerts |
| **v1.18.3** | Feb 2026 | RBAC Phase 2 · QNAP ARMv7 deployment |
| **v1.18.3** | Jan 2026 | Auto-activation scheduler · Phase 1 complete (8 improvements) |
| **v1.18.0** | Jan 2026 | **Initial production release** · RBAC Phase 1 |

---

## Release Asset Policy

Every published release contains **exactly two assets**:

```
SMS_Installer_<version>.exe         (Authenticode-signed Windows installer)
SMS_Installer_<version>.exe.sha256  (SHA256 checksum sidecar)
```

The `release-asset-sanitizer.yml` workflow automatically removes any asset not on the allowlist. This prevents accidental publication of CI artefacts, source archives, or debug builds.

---

## Installer Verification

Every installer is signed with the **AUT MIEEK** Authenticode certificate:

```powershell
Get-AuthenticodeSignature .\SMS_Installer_1.18.31.exe
# Status              : Valid
# SignerCertificate   : CN=AUT MIEEK, O=AUT MIEEK, L=Limassol, C=CY
# TimeStamperCertificate: DigiCert SHA2 Assured ID Timestamping CA
```

Verify SHA256 integrity:
```powershell
$expected = Get-Content .\SMS_Installer_1.18.31.exe.sha256
$actual = (Get-FileHash .\SMS_Installer_1.18.31.exe -Algorithm SHA256).Hash
if ($expected -eq $actual) { "MATCH" } else { "MISMATCH" }
```

---

## Versioning Rules

- Format: `v1.MINOR.PATCH` — strictly enforced by pre-commit hooks, CI, and release workflows
- `v2.x.x` and non-`v`-prefixed tags are rejected
- Historical tags `v1.18.0` – `v1.18.29` are archived prereleases on GitHub
- Tag creation is the single trigger for installer building and release publishing

---

## Documentation per Release

Every release ships with four documentation files in `docs/releases/`:

| File | Purpose |
|---|---|
| `RELEASE_NOTES_v<ver>.md` | Internal comprehensive notes |
| `GITHUB_RELEASE_v<ver>.md` | Public-facing release body |
| `RELEASE_MANIFEST_v<ver>.md` | Artifact tracking and integrity gates |
| `DEPLOYMENT_CHECKLIST_v<ver>.md` | 10-phase deployment verification |

---

← [[Security]] | Back to: [[Home]] →
