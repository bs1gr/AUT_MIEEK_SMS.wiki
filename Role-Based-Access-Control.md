# Role-Based Access Control

← [[Analytics-and-Predictive-Modelling]] | Next: [[Attendance-and-Daily-Performance]] →

---

## Permission Architecture

```
User ──── UserRole ──── Role ──── RolePermission ──── Permission
                                                      (resource:action)
User ──── UserPermission ────────────────────────────  Permission
          (direct grant, optional expires_at)
```

A user's effective permissions are the permissions of their roles plus any unexpired direct grants. Permissions and role mappings are seeded by `src/backend/scripts/seed_permissions.py` and can be re-applied from the UI with **Ensure defaults** (`POST /admin/rbac/ensure-defaults`).

---

## Permissions (54)

Permissions follow the `resource:action` convention:

| Resource | Actions |
|---|---|
| `students` | view · view_all · create · edit · delete · export |
| `courses` | view · create · edit · delete · export |
| `grades` | view · view_all · create · edit · delete · export · bulk_import |
| `attendance` | view · view_all · create · edit · delete · export |
| `performance` | view · view_all · create · edit · delete |
| `highlights` | view · view_all · create · edit · delete |
| `reports` | generate · export · schedule |
| `analytics` | view · export |
| `users` | view · create · edit · delete · manage_roles · manage_permissions |
| `audit` | view · export |
| `security` | view · manage |
| `backups` | view · create · restore |
| `maintenance` | execute |
| `sessions` | manage (semester session export / import / rollback / backup) |

`view` means your own or assigned records; `view_all` means every record.

---

## Built-in Roles

| Role | Permissions | Summary |
|---|---|---|
| `admin` | 54 (all) | Full access, including users, security, backups, maintenance, and sessions |
| `staff` | 37 | All academic data (students, courses, grades, attendance, performance, highlights) + reports/analytics + `users:view` |
| `teacher` | 27 | View all academic data; create/edit grades, attendance, performance, highlights; bulk-import grades; reports and `analytics:view`. No delete permissions |
| `student` | 8 | Self-access only: own profile (`students:view` / `edit`), courses, grades (+ export), attendance, performance, highlights |

---

## Enforcement at Route Level

Most routes use the `require_permission` decorator from `backend/rbac.py`. It is applied about 200 times across the routers:

```python
@router.put("/{grade_id}")
@limiter.limit(RATE_LIMIT_WRITE)
@require_permission("grades:edit")
async def update_grade(...): ...
# Returns HTTP 403 "Missing permission: grades:edit" if the user lacks it.
```

Admin and system endpoints use `optional_require_role("admin")` (or `optional_require_permission(...)`), which follows the runtime auth settings:

| `AUTH_MODE` | Behaviour |
|---|---|
| `strict` | A valid bearer token is required on every protected route. **Default for the Docker stack and for Native Lite (since v1.18.47); use it for any networked deployment** |
| `permissive` | Application default, intended for development. Tokens are validated and permissions enforced for authenticated users |
| `disabled` (or `AUTH_ENABLED=false`) | Test/emergency mode: requests act as a built-in admin, **except** `/admin*` paths, which still return 401 |

The Control Panel's `/control/api/*` routes are also authenticated (since v1.18.35). `/api/v1/admin/health` requires an administrator (since v1.18.42).

---

## Direct Permission Grants with Expiry

Administrators can grant one permission directly to a user, optionally for a limited time:

```json
POST /api/v1/permissions/users/grant
{
  "user_id": 15,
  "permission_key": "reports:export",
  "expires_at": "2026-12-31T00:00:00Z"
}
```

Expired grants are excluded when permissions are resolved, so no cron job is needed. Related endpoints: `/permissions/users/revoke`, `/permissions/roles/grant`, `/permissions/roles/revoke`, `/admin/rbac/assign-role`, `/admin/rbac/bulk-assign-role`, `/admin/rbac/bulk-grant-permission`.

---

## Audit Trail

Role and permission changes are recorded and visible via `GET /admin/rbac/change-history`. General mutations are written to `AuditLog`, with the acting user, the target resource, old/new values, and a UTC timestamp.

---

## Documentation

| Document | Contents |
|---|---|
| `docs/admin/PERMISSION_MATRIX.md` | Permission × endpoint mapping |
| `docs/admin/RBAC_OPERATIONS_GUIDE.md` | Daily ops, audits, incident runbooks |
| `docs/admin/PERMISSION_MANAGEMENT_GUIDE.md` | Permission seeding, role management, troubleshooting |
| `docs/user/RBAC_GUIDE.md` | English user-facing guide |
| `docs/user/RBAC_GUIDE_EL.md` | Greek user-facing guide (Οδηγός ρόλων & δικαιωμάτων) |

The in-app Help page also has a **Roles & Permissions** FAQ section (v1.18.42).

---

## Test Coverage

```
src/backend/tests/test_rbac.py
src/backend/tests/test_permissions_api.py
src/frontend/src/features/admin/__tests__/PermissionsPage.test.tsx
```

---

← [[Analytics-and-Predictive-Modelling]] | Next: [[Attendance-and-Daily-Performance]] →
