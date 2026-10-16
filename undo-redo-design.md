# Kassandra Design Notes

This document is a starting point for understanding the system's more involved designs. It deliberately records
responsibilities, invariants, and limitations rather than every implementation detail.
Please use embedded mermaid.js for any diagrams, and avoid screenshots or other images.

## Planning undo and redo

### Purpose

Undo/redo restores planning data after a user-visible change. It covers the planning hierarchy:

```mermaid
flowchart TD
    product[Product] --> version[Version]
    product --> permission[Product ACL entry]
    version --> feature[Feature]
    feature --> sprint[Sprint]
    sprint --> task[Task]
    task --> childTask[Child task]
    task --> worklog[Worklog]
    task -->|predecessor| predecessor[Task]
    task --> relation[Relation]
```

Task predecessors are planning dependencies rather than tree children. They are stored through `RelationDAO` and are
restored independently from task scalar values because Envers cannot read the restricted association audit table.

```mermaid
flowchart LR
    operation[UndoableOperationDAO] -->|contains| entry[UndoableOperationEntryDAO]
    entry -->|entity type and ID| audit[Audited planning entity]
    entry -->|revisionNumber| auditRow[Entity_AUD row]
    auditRow -->|REV| revision[AuditRevisionEntity]
    revision -. operation ID .-> operation
```

The mechanism is product-scoped and durable: history survives server restarts and can restore a soft-deleted planning
tree. Hibernate Envers is the authoritative store of planning state; the operation journal adds the user-visible
grouping, product cursor, and replay order that Envers does not provide.

### Model

`UndoableOperationDAO` is one user-visible action. Its immutable identity, actor, timestamp, product, summary, and
per-product sequence number define the history order. `undone` is the history cursor: applied operations have
`undone = false`; reverted operations have `undone = true`.

Each operation owns `UndoableOperationEntryDAO` records. An entry contains:

- the entity type and ID;
- the exact Envers revision that changed the entity;
- a restore order.

The Envers revision type identifies creation, update, and deletion. Undo loads the entity's last non-deleted state before
the entry revision; redo loads the exact entry revision. This removes duplicate JSON history while retaining
deterministic replay.

ACL entries are explicitly audited and physically deleted from the live permission table. Undoing a grant removes its
row; redoing a grant recreates it with the original application-assigned UUID. Undoing a revocation recreates its row
from the complete deletion revision; redoing a revocation removes it again. This preserves the existing product/user
and product/group uniqueness constraints without tombstone-reuse rules.

`org.hibernate.envers.store_data_at_delete=true` retains deletion values for all audited entities. It increases deletion
audit storage but allows restoration of existing ACL entries even when they have no earlier complete ACL audit state.
Planning-tree entities continue using soft deletion; physically deleting an ACL does not erase its audit history.

`restoreOrder` is important for trees: children are restored before their parents are removed, and parents are restored
before their children are needed again. A task-tree delete also captures updates to inbound predecessor relations.

### Write and replay flow

`PlanningChangeService` is the only owner of journal creation and replay:

1. A planning mutation reserves an Envers revision and captures references to every affected planning entity.
2. The service creates or reuses one `UndoableOperationDAO` for the resolved product and persists entries with their exact
   revision number. A UI operation spanning REST transactions therefore has multiple entry revisions.
3. Undo restores the last non-deleted Envers state before each entry revision; redo restores the exact revision state.
4. Replaying historic state first revives a soft-deleted row when necessary, then merges the restored entity state.
   ACL replay instead recreates or removes the live permission row. Pending permission removals are flushed before
   inserting another row into the same unique permission slot.

Product creation and its creator permission are captured as one transaction, revision, and operation. Product
deletion, whether requested by ID or name, includes every active ACL entry in the tree operation. Undo restores
the product before its permissions; redo removes permissions before the product.

Explicit user/group grants and revocations go through the same journal. An absent-permission revocation is an
idempotent no-op and does not discard redo history. The startup Default-product/All-group permission is audited
without becoming a user-visible undoable operation. Permission caches are invalidated after committed journal
mutations and replay.

New mutations after an undo discard the redo branch for that product. This keeps the history linear, matching the
familiar desktop-application undo model.

```mermaid
sequenceDiagram
    participant UI
    participant PlanningChangeService
    participant Journal as Operation journal
    participant Envers
    UI->>PlanningChangeService: Planning mutation
    PlanningChangeService->>Envers: Reserve source revision
    PlanningChangeService->>PlanningChangeService: Persist planning entities
    PlanningChangeService->>Journal: Record entity and source revision
    UI->>PlanningChangeService: Undo or redo operation
    PlanningChangeService->>Envers: Load original state, excluding replay revisions
    PlanningChangeService->>PlanningChangeService: Restore entities in restore order
    PlanningChangeService->>Envers: Persist replay revision (replay = true)
```

The service has dedicated tree-deletion methods for task and planning roots. Do not replace these with repository
deletion calls: the journal must see every affected row, including descendants, worklogs, and relations.

Undo and redo create Envers revisions as well. `AuditRevisionEntity.replay` marks those revisions so that subsequent
replay resolves only the immutable source revisions captured by the journal.

### API and security

`UndoRedoController` exposes product-scoped undo, redo, range replay, history, and replay preview endpoints. It
delegates all state changes to `PlanningChangeService`.

The preview endpoint is the authority for the range that a selected history item affects. A request to undo or redo an
older item replays every consecutive operation required to reach that history position. Clients must never calculate
that range themselves.

All history and replay endpoints enforce `AclSecurityService.hasProductHistoryAccess(...)`; aggregate history validates
every requested product. Live products use their current ACL exclusively. For an absent product, non-admin access
requires permissions captured at the journal lifecycle boundary explaining its absence: the ACL deleted with an
applied product deletion, or the creator ACL created with an undone product creation. Lookups use the source revision
and current journal cursor, never any permission the user happened to hold in older history.

Historical group permissions use current group membership. Incomplete or missing lifecycle evidence denies non-admin
access; administrators retain their override. Ordinary product access and ACL management never use this historical
authorization. Once a product is restored, its current ACL governs again.

A replay authorized at request entry returns its history response even if that replay removes the caller's own live
permission. This does not authorize subsequent requests. Stored Envers states are never exposed by the API.
`UndoRedoHistory` projects only display metadata and derived field changes, including named user/group permissions.

The aggregate history endpoint accepts a limit. The database query is paged before results are returned; clients must
not fetch and truncate history themselves. Replay preview is intentionally unbounded because confirmation must disclose
every operation that will be replayed.

The product-list view obtains its aggregate history scope from the authorized `/history/product-ids` endpoint instead
of the live product list. Lifecycle-scoped historical authorization keeps deleted products and undone creations
recoverable without retaining active permissions for absent products.

### UI flow

`MainLayout` owns the global action-history toggle and its right-side `UndoHistoryPanel`. Routed views publish their
active product scope through `setActiveProductId(s)`; views must use `MainLayout.findParent(this)` because routed
content is hosted inside a `SplitLayout`.

`UndoHistoryPanel` retrieves the bounded history and displays applied and undone operations as collapsed summaries.
Opening an operation reveals every affected entity and field, plus its explicit Undo or Redo action. This lets users
inspect large batch operations without accidentally replaying them. The action opens `UndoHistoryConfirmationDialog`
after loading the server preview.

`MainLayout` keeps the active product scope separate from the history scope. Product-specific views use the same scope
for both; the product-list view uses all authorized history product IDs so soft-deleted products remain redoable.

`UndoHistoryConfirmationDialog` shows every operation in the server-selected replay range as a collapsed summary.
Users can expand each operation to inspect all affected entities and fields; its footer is the single action that
confirms the complete range. Confirmation triggers the appropriate range endpoint, closes the panel, and reloads the
current view.

`MainLayout` caches active product DTOs and encountered actor DTOs for the Vaadin session. Avatar resolvers read that
cache only; history and preview loading warm the actor cache. This avoids a REST call for every rendered history row
while retaining hash-based avatar URLs.

### Important limitations

- History is linear **per product**. Multi-product pages aggregate entries for display, but replay always affects the
  selected operation's original product.
- Undo restores historical state, not intent. Concurrent edits to the same planning data can be overwritten by a later replay.
  Conflict detection is not implemented.
- Planning-tree replay still requires soft-deleted rows. ACL entries are the physical-deletion exception and are
  reconstructed from Envers. Retention/GDPR processing must handle audit data separately and can make expired history
  non-replayable.
- Operations recorded before ACL journal support do not acquire fabricated ACL entries. Absent products without
  trustworthy lifecycle ACL evidence are admin-recoverable only. New revocations and deletions of existing live ACLs
  retain complete deletion state and are reversible.
- `updateBatch(...)` currently journals every supplied entity, including unchanged entries. A completely unchanged batch
  can therefore appear in history; the UI labels it “No updates in any fields.” Avoiding all-no-op operations at write
  time is a future improvement.
- Historic relation values normalize nested IDs and collection order when deriving display field changes. This
  prevents internal relation UUID changes from being presented as planning changes.

### Where to start

| Concern                                                   | Primary class                                       |
|-----------------------------------------------------------|-----------------------------------------------------|
| Envers revision capture, tree deletion, history ordering, replay | `PlanningChangeService`, `EnversPlanningStateService` |
| Persistent operation and entry schema                     | `UndoableOperationDAO`, `UndoableOperationEntryDAO` |
| Authorized REST projection and replay endpoints           | `UndoRedoController`                                |
| Live versus lifecycle-scoped permission checks            | `AclSecurityService`, `PlanningChangeService`        |
| REST client used by the UI                                | `UndoRedoApi`                                       |
| Global history scope, toggle, and avatar caches           | `MainLayout`                                        |
| History list and selected-operation handling              | `UndoHistoryPanel`                                  |
| Confirmation rendering for the server preview             | `UndoHistoryConfirmationDialog`                     |
