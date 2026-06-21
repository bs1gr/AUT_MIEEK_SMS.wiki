# Security

← [[CI-CD-Pipeline]] | Next: [[Release-History]] →

---

## Authentication

| Mechanism | Implementation |
|---|---|
| Password hashing | `passlib[bcrypt]` |
| Token format | JWT (PyJWT 2.13.0) |
| Algorithm | HS256 (development) · RS256 (production) |
| Token expiry | Configurable `ACCESS_TOKEN_EXPIRE_MINUTES` |
| Login rate limiting | slowapi · per-IP · configurable per endpoint class |
| CSRF protection | SameSite cookie policy |

---

## Input Validation

All API inputs are validated by **Pydantic v2** with strict types before reaching any service layer. Validation failures return structured RFC 7807 problem-detail responses — never Python tracebacks.

### Path Traversal Protection

`database_manager.py` and `routers/control/database.py` apply filename containment checks before any file operation:

```python
# Reject any filename that would escape the allowed directory
if ".." in filename or filename.startswith("/"):
    raise HTTPException(400, "Invalid filename")
resolved = (allowed_dir / filename).resolve()
if not str(resolved).startswith(str(allowed_dir)):
    raise HTTPException(400, "Path traversal rejected")
```

Regression test: `test_control_database_credentials.py` verifies download traversal is rejected.

### ReDoS Protection

CodeQL SAST identifies ReDoS-vulnerable regex patterns. 50 alerts were resolved in v1.18.26, covering `database_manager.py`, `routers/control/maintenance.py`, and `routers/control/database.py`. Current state: **0 open CodeQL alerts**.

### Stack Trace Exposure

Production error responses never expose Python tracebacks. The global exception handler maps all unhandled exceptions to a generic `500` response with a `request_id` for log correlation.

---

## Dependency Security

Dependabot scans three manifest files continuously:

| Manifest | Scope |
|---|---|
| `src/backend/requirements.txt` | Python runtime dependencies |
| `src/backend/pyproject.toml` | Python dev dependencies |
| `src/frontend/package.json` | Node.js dependencies |

**v1.18.30 resolved 25 Dependabot alerts**, including:

| Package | Severity | Fix |
|---|---|---|
| starlette | High (CVEs) | Upgraded 1.0.1 → 1.3.1 |
| cryptography | High (OpenSSL) | Upgraded 46.0.7 → 49.0.0 |
| python-multipart | High + Low | Upgraded 0.0.27 → 0.0.32 |
| PyJWT | Medium | Pinned to 2.13.0 in all manifests |
| js-yaml | High | Pinned ≥ 4.2.0 via npm overrides |

**Current state: 0 open Dependabot alerts · 0 open CodeQL alerts.**

---

## Container Security

Trivy scans the Docker image on every push. Results are uploaded to GitHub Security as SARIF. The scan is non-blocking on `main` (pipeline does not fail on informational findings) but blocks on critical CVEs. A `.trivyignore` file documents intentional suppressions with justifications.

---

## Access Control

See [[Role-Based-Access-Control]] for full RBAC documentation.

Key security properties:
- Every write operation is **audit logged** with `old_values` / `new_values` JSON
- `AUTH_MODE=open` is the only bypass — it is explicitly documented as an emergency mechanism and requires immediate reversal
- Direct permission grants support expiry timestamps — no permanent accidental over-provisioning

---

## Backup Security

`BackupServiceEncrypted`:
- AES encryption via `cryptography.Fernet` (symmetric, PKCS#7 padding)
- `.sha256` checksum sidecar for every backup file
- Gzip validation before storage
- Retention pruning: `BACKUP_KEEP_COUNT` environment variable
- Path-containment guard on all backup filenames

---

## Security Headers Middleware

All responses include:

| Header | Value |
|---|---|
| `X-Frame-Options` | `DENY` |
| `X-Content-Type-Options` | `nosniff` |
| `Referrer-Policy` | `strict-origin-when-cross-origin` |
| `Content-Security-Policy` | Configured per environment |

---

← [[CI-CD-Pipeline]] | Next: [[Release-History]] →
