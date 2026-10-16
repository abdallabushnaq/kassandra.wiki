# Audit log

## Basic idea

Kassandra uses Hibernate Envers for audit history as well as planning undo/redo. Each change to an audited entity writes a row to that entity's `_AUD` table. The row refers to an `AuditRevisionEntity` in `audit_revisions`, which holds the revision time, actor (normally the authenticated user's email), an optional planning operation ID, and a flag for undo/redo replay. A revision can contain multiple changed entities; the Audit page shows **one row per entity change**, not one row per revision or HTTP request.

```mermaid
flowchart LR
    request[Database change] --> envers[Hibernate Envers]
    envers --> entity[Entity_AUD row: revision, type, audited fields]
    envers --> revision[audit_revisions: time, actor, replay]
    entity --> query[AuditLogService: filter, sort, count, page]
    revision --> query
    query --> details[Historical names and safe field differences for page]
    details --> api[Admin-only GET /api/audit]
    api --> view[Audit page]
```

`AuditRevisionListener` takes the actor from the current security context; changes made without an authenticated user can therefore show `Guest` (for example, initialization). Envers revision types become `CREATE`, `UPDATE`, and `DELETE`. The `replay` flag marks changes caused by planning undo/redo; those changes remain in the log. Unlike undo/redo history, the Audit page is read-only and has no replay actions.

`AuditLogService` combines the supported audit tables with a SQL `UNION ALL`, joins their rows to `audit_revisions`, and sorts newest first with deterministic tie-breakers. If an Envers delete row no longer contains the entity's name, the query uses its most recent earlier audited name. After pagination, the service resolves Relation endpoints using the owning Task association and both Task names at that revision, displayed as `Predecessor -> Dependent Task` (falling back to IDs when history is missing). UPDATE details compare allowlisted, audited fields against the last state before the revision, including undo/redo revisions. Group membership and Task predecessor changes are compared from their audited association tables. Each result is an entity change, not a complete record of every database write.

## Using the page

Administrators open **Audit** from the user menu (`/ui/audit`). Both the Vaadin route and `GET /api/audit` are restricted to admins.

| Control | Behavior |
| --- | --- |
| User name or email | Case-insensitive substring match on the recorded actor email or a matching name in audited user history, including names of deleted users. |
| Action | All, CREATE, UPDATE, or DELETE. This filters the Envers revision type. |
| Search | Case-insensitive substring match on actor email/name, affected entity label or type, action, affected user's historical email, or a `YYYY-MM-DD` date. `%` and `_` are treated as literal search characters. |
| From / To | Optional date and time bounds. From is inclusive; To is exclusive. The controls interpret entered times in the server's local time zone. |
| Apply | Applies all controls together and returns to the first page. |
| Previous / Next | Navigates database-paged results; the page shows 50 changes at a time and a matching total count. |
| Page number / Go | Jumps to a one-based page number within the filtered result count. |
| Origin | `Change` for ordinary changes; `Undo/redo` for planning replays. |
| Update row details | Click an update row to see recorded fields as `old -> new`; unavailable historical values are not reconstructed. |

Dates in the grid are displayed in **UTC** (`When (UTC)`); `YYYY-MM-DD` searches use that UTC date. The REST endpoint accepts optional `user`, `action`, `search`, `from`, `to`, `page` (zero-based), and `size` (1 to 100). `from` and `to` are instants. Filtering and counting occur in the database before pagination: the UI does not load all revisions and truncate them.

## Coverage and limitations

| Audited area | Entities |
| --- | --- |
| Existing planning history | Product, Version, Feature, Sprint, Task, Worklog, Relation |
| Administration | OIDC identity provider, User, User Group, Server Setting |

Creation, updates, and deletion of these entities are tracked from the time their Envers auditing is enabled. User group membership changes are part of the audited group. Server setting changes show the **setting key**; non-secret settings additionally show safe old/new values captured from now on. User-associated availability, locations, days off, and work weeks are not brought into the audit merely by enabling user auditing. Other database entities, such as OIDC identity links, avatars, ACL entries, and configuration records, are **not** covered unless they are separately marked audited and added to the audit query.

This is not a record of every database write. Only audited, allowlisted fields are shown in update details; older setting values predating the safe-value mirror cannot be reconstructed. Non-audited changes and history predating Envers tracking are not backfilled. Envers revisions describe persistence changes rather than user intent; for example, an update to a planning row that sets a soft-delete flag is reported by its Envers revision type (`UPDATE`). The Audit page does not replace product-scoped undo/redo history or its operation summaries.

## Secret handling

`OidcProviderDAO.clientSecretEncrypted` and `ServerSettingDAO.value` carry sensitive data. Both are annotated `@NotAudited`, so their columns and their old/new values are **not stored in the corresponding Envers audit tables**. An additional audited `auditValue` mirror is populated only for catalogue entries declared non-secret; secret settings always have a null mirror, including on initialization and secret clearing. Older non-secret values are not backfilled. User associations outside this audit scope are also `@NotAudited`.

The read path independently limits exposure: `AuditLogService` selects only allowlisted audited fields for differences, never raw or encrypted secrets. `AuditEvent` contains display strings rather than JPA entities or Envers snapshots. Access controls restrict the endpoint and view to administrators. These safeguards do not remove sensitive data from any pre-existing logs or database backups.

## Implementation entry points

| Concern | Class |
| --- | --- |
| Revision actor and replay metadata | `AuditRevisionEntity`, `AuditRevisionListener` |
| Audited data and excluded fields | `*DAO` entities listed above |
| Combined query and pagination | `AuditLogService` |
| Admin REST boundary and client | `AuditLogController`, `AuditLogApi` |
| Menu, filters, and grid | `MainLayout`, `AuditLogView` |
