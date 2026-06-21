# Role-Based Access Control

← [[Analytics-and-Predictive-Modelling]] | Next: [[Attendance-and-Daily-Performance]] →

---

## Three-Tier Permission Architecture

```
Role ──────────── RolePermission ──────── Permission
                                          (resource:action)

User ──────────── UserPermission ──────── Permission
                  (direct grant,
                   optional expiry)
```

Every protected endpoint is guarded by a `@require_permission("resource:action")` decorator. The middleware resolves the calling user's effective permissions by merging their role permissions and any direct grants, checking for expiry.

---

## Permission Strings

Permissions follow the `resource:action` convention:

| Permission | Scope |
|---|---|
| `students:view` | Read student profiles |
| `students:edit` | Create / update student records |
| `grades:view` | Read grade records |
| `grades:edit` | Create / update grades |
| `attendance:edit` | Mark attendance |
| `reports:generate` | Access all analytics endpoints |
| `reports:export` | Download PDF / Excel / CSV exports |
| `admin:users` | User management |
| `admin:system` | System configuration |
| `permissions:manage` | Grant / revoke permissions |
| `search:advanced` | Advanced search and query builder |
| `imports:run` | Bulk CSV import |
| `exports:schedule` | Schedule automated reports |

---

## Built-in Roles

| Role | Permissions |
|---|---|
| `admin` | All 13 permissions |
| `teacher` | students:view · grades:edit · attendance:edit · reports:generate |
| `viewer` | students:view · grades:view |
| `student` *(self-access guard)* | Own record only via `self_access` checks |

---

## Enforcement at Route Level

Every protected route uses one of two decorators:

```python
@require_permission("grades:edit")
# Hard-requires the permission; returns HTTP 403 if not held.

@optional_require_role("admin")
# Respects AUTH_MODE env var.
# AUTH_MODE=jwt  → full RBAC enforced
# AUTH_MODE=open → all admin routes pass (emergency maintenance mode)
```

`AUTH_MODE=open` is the safety valve for single-operator deployments where the admin password has been lost. It is documented as requiring immediate reversal after recovery.

---

## Direct Permission Grants with Expiry

Administrators can grant a specific permission directly to a user for a fixed period:

```json
POST /permissions/grant
{
  "user_id": 15,
  "permission": "reports:export",
  "expires_at": "2026-09-01T00:00:00Z",
  "reason": "Temporary access for audit committee"
}
```

Expired grants are automatically excluded at query time — no cron job required.

---

## Audit Trail

Every permission grant, revocation, and role change is recorded in `AuditLog` with:
- `action` (GRANT / REVOKE / ROLE_ASSIGN)
- `user_id` of the administrator who performed the action
- `resource_id` (target user)
- `old_values` / `new_values` JSON snapshots
- `timestamp` (UTC)

---

## Documentation

| Document | Contents |
|---|---|
| `docs/admin/PERMISSION_MATRIX.md` | 25 permissions × 148 endpoints fully mapped |
| `docs/admin/RBAC_OPERATIONS_GUIDE.md` | Daily ops, weekly audits, monthly compliance, incident runbooks |
| `docs/admin/PERMISSION_MANAGEMENT_GUIDE.md` | Permission seeding, role management, troubleshooting guide |
| `docs/user/RBAC_GUIDE.md` | English user-facing guide |
| `docs/user/RBAC_GUIDE_EL.md` | Greek user-facing guide (Οδηγός ρόλων & δικαιωμάτων) |

---

## Test Coverage

```
src/backend/tests/test_rbac.py
src/backend/tests/test_permissions.py
src/frontend/src/features/admin/__tests__/PermissionsPage.test.tsx
```

---

← [[Analytics-and-Predictive-Modelling]] | Next: [[Attendance-and-Daily-Performance]] →
