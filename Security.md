# Security

← [[CI-CD-Pipeline]] | Next: [[Release-History]] →

---

## Authentication

| Mechanism | Implementation |
|---|---|
| Password hashing | **bcrypt**. Legacy PBKDF2-SHA256 hashes are still verified through `passlib` and re-hashed to bcrypt on login |
| Token format | JWT (PyJWT 2.13.0), HS256 |
| Access token | Short-lived (`ACCESS_TOKEN_EXPIRE_MINUTES`, default 30), held **in memory** on the client, not in `localStorage` |
| Refresh token | HTTP-only cookie, tracked server-side (`RefreshToken` model) so it can be revoked |
| Login protection | slowapi rate limits + `AUTH_LOGIN_MAX_ATTEMPTS` lockout |
| CSRF protection | `fastapi-csrf-protect` + SameSite cookies |
| Secret key | Enforced in production (`SECRET_KEY_STRICT_ENFORCEMENT`). Docker setup and Lite generate keys with a cryptographic RNG |

Authorization modes and roles are described in [[Role-Based-Access-Control]].

---

## Input Validation

All API inputs are validated by **Pydantic v2** before reaching the service layer. Validation failures return structured error responses with an error code and a `request_id`, never Python tracebacks.

### Path Traversal Protection

File operations (backup download/restore, static SPA files) resolve the requested path and require it to stay inside the allowed directory:

```python
resolved = os.path.realpath(os.path.join(allowed_dir, filename))
if not resolved.startswith(os.path.realpath(allowed_dir) + os.sep):
    raise HTTPException(400, "Invalid path")
```

Since v1.18.45 this `realpath` + `startswith` form is used for the restore and SPA static paths. It is the form CodeQL recognises as a sanitiser; inline suppression comments did not work. Regression tests: `test_control_database_credentials.py`, `test_database_manager_security.py`.

### Backup Restore Cannot Execute Data

PostgreSQL backups are **data-only, COPY-format** files. They are restored in-app without `psql`, and the file is parsed structurally rather than executed. A value such as `x;DELETE FROM users;y` in a backed-up row is restored as text, never run as SQL (fixed in v1.18.44). Before the fix, a restore could execute backup contents and report success while restoring nothing. `test_database_manager_restore_safety.py` guards this.

### Stack Trace Exposure

Production error responses never expose Python tracebacks. The global exception handler maps unhandled exceptions to a generic `500` with a `request_id` for log correlation. An unreachable database returns `503 DATABASE_UNAVAILABLE`, so it is no longer mistaken for bad credentials.

---

## Endpoint Exposure

Past audits closed these gaps:

| Version | Fix |
|---|---|
| v1.18.35 | 13 Control Panel routes (`/control/api/*`, incl. exit/restart and auth-settings write) required no authentication · IDOR fixes |
| v1.18.37 | Unauthenticated `/search/*` routes; a `fetch()` path that bypassed the auth client |
| v1.18.42 | `/api/v1/admin/health` exposed student/course counts to anonymous callers · non-cryptographic RNG for Docker secrets · code-signing password removed from the repo · `.env` excluded from production images |
| v1.18.47 | **Native Lite required no login for its API.** It ran in `permissive` auth mode while listening on all network interfaces, so any machine on the same network could read and modify data. Lite now runs in `strict` mode; its shutdown endpoints accept local callers only; `debug.log` no longer records the database password. **Upgrade every Lite installation.** |

---

## Dependency Security

Dependabot scans `src/backend/requirements.txt`, `src/backend/pyproject.toml`, and `src/frontend/package.json`. Security-relevant pins include:

| Package | Pinned version | Reason |
|---|---|---|
| starlette | 1.3.1 | CVE fixes |
| PyJWT | 2.13.0 | CVE-2024-33663…33666 |
| pytest | ≥ 9.0.3 | CVE-2025-71176 |
| vitest | 4.1.11 | Path-traversal advisory |

**Current state: 0 open Dependabot alerts · 0 open CodeQL alerts.** CodeQL runs on pull requests and on a schedule, not on direct pushes to `main`. After pushing a fix straight to `main`, dispatch `codeql.yml` manually to confirm the alert closes.

---

## Container Security

Trivy scans the Docker images (scheduled and on demand) and the CI pipeline's `security-scan-docker` job. Results are uploaded to GitHub Security as SARIF. Gitleaks scans every CI run for committed secrets. A `.trivyignore` file records deliberate suppressions and the reason for each.

---

## Backup Security

`EncryptionService` / `BackupServiceEncrypted`:
- **AES-256-GCM** authenticated encryption (`cryptography` AESGCM), with keys derived by PBKDF2-HMAC (100,000 iterations)
- Path-containment validation on every backup filename
- Retention pruning (keeps the 10 most recent backups by default)
- Restore requires the `backups:restore` permission

---

## Security Headers Middleware

All responses include:

| Header | Value |
|---|---|
| `X-Frame-Options` | `DENY` |
| `X-Content-Type-Options` | `nosniff` |
| `Referrer-Policy` | `strict-origin-when-cross-origin` |
| `Permissions-Policy` | camera, microphone, geolocation disabled |
| `Content-Security-Policy` | `default-src 'self'`, `object-src 'none'`, `frame-ancestors 'none'`, … |
| `Strict-Transport-Security` | `max-age=31536000; includeSubDomains` (when `COOKIE_SECURE` is on) |

---

## Release Integrity

Installers are Authenticode-signed (*CN=AUT MIEEK*), and APKs are signed with the release keystore. GitHub records a SHA-256 digest for every release asset. See [[Release-History]] for how to verify a download.

---

← [[CI-CD-Pipeline]] | Next: [[Release-History]] →
