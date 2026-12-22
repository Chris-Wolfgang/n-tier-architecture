# Offline sync

[Back to the index](README.md)

The Client Application keeps working without a network. It has its own business and data access layers
over an encrypted SQLite file (see [Overview](overview.md)), records every offline write in an outbox,
and syncs with the Web Service when it is back online: **push the outbox, then pull the changes**.

On page 1 of the diagram this is `SyncService`, the outbox interceptor and the green dashed line. The
detail is on **page 3, "Offline sync"**
([SVG export](../diagrams/n-tier%20Model%20Object%20Diagram%20-%20Offline%20sync.svg)), reached from
page 1 by the "Offline sync (page 3)" off-page reference beside `SyncService`. Page 3 draws the sync
cycle below as one numbered loop: the push across the top (steps 1–5), a rejection coming back (6–7),
and the pull across the bottom (8–9), with a key to the steps.

## The parts

**On the client:**

- **`ConnectivityMonitor`** implements `IConnectionMode`: it holds the user's Automatic / Online /
  Offline setting, detects lost and restored connections, and starts `SyncService` when the device
  goes back online (see [Connection mode](remote-proxies.md#connection-mode-desktop-and-mobile)).
  A reconnect pushes the outbox first, then pulls.
- **`SyncService`** (a background worker with its own `ISyncService`) runs the sync cycle.
- **`SyncOutboxInterceptor`** is an EF Core `SaveChanges` interceptor on the client's local
  `DbContext`. It builds the outbox from the change tracker and copies each save's audit rows into
  the entries, so the same `IUnitOfWork.SaveChangesAsync` writes the data, the audit rows and the
  outbox entries in one transaction (see [The outbox](#the-outbox)).
- **`IOutbox`** lets a service record a command, such as "add 5 to stock on hand", in the same unit
  of work.
- These live in the `App.Sync` project with `SyncService` and `ConnectivityMonitor` (see
  [Layers](layers.md)).
- **The outbox and the sync state** (the last token for each aggregate type) live in the same
  encrypted SQLite file as the data.
- **Conflict screens:** a prompt (keep my change or the server's) and a merge screen. The client only
  shows them; the server decides which are allowed (see [Conflicts](#conflicts)).

**On the server (the Web Service):**

- **`POST /api/v{n}/sync/push`** takes a batch of outbox entries.
- **`GET /api/v{n}/sync/changes`** returns pages of changes since a token.
- **Change tracking** in the database: a change cursor per product and soft delete (see
  [Change tracking](#change-tracking)).
- **A conflict policy per aggregate type,** registered in the Web Service's composition root.
- **The push handler,** which applies each entry through the normal `IService` chain with a
  non-auditing context (see [Applying a push](#applying-a-push)). Sync runs on the Web Service's REST
  host.

## The sync cycle

```mermaid
sequenceDiagram
    participant CM as ConnectivityMonitor
    participant SS as SyncService
    participant DB as Local SQLite
    participant WS as Web Service
    CM->>SS: online
    loop Push: outbox in order, in batches
        SS->>DB: read next entries, each with its own audit rows
        SS->>WS: POST /sync/push (idempotency key per entry)
        WS-->>SS: per entry: applied (new version) or rejected (server copy, allowed actions)
        SS->>DB: mark applied entries Pushed (drop their audit copies), park rejected ones
    end
    loop Pull: until caught up
        SS->>WS: GET /sync/changes?token=…
        WS-->>SS: page of whole aggregates + audit rows + next token
        SS->>DB: one transaction: apply page, import history, save token
    end
    SS->>DB: purge Pushed entries older than the retention period
    SS-->>CM: idle until the next change or reconnect
```

Push comes first, so a pull rarely brings back something this device has already changed. Each push
entry is retried with backoff and carries an idempotency key, so a retry after a lost reply is applied
once (see [Resilience](remote-proxies.md#resilience)).

**Pushed entries are kept for a while, then purged**
([#131](https://github.com/Chris-Wolfgang/n-tier-architecture/issues/131) B10 follow-up):

- **On a successful push,** the entry is marked **Pushed**, with `PushedAtUtc` and the server's reply
  (the new version, or which conflict policy applied). Its audit-row copies are deleted: the device's
  audit tables still hold that history, and the copies only existed to make the push self-contained.
- **After each sync cycle,** `SyncService` deletes Pushed entries older than the retention period:
  **7 days** by default, set in the client's composition root.
- **Parked entries are never purged automatically;** they wait for the user.
- **What they're for:** support and diagnostics ("what did my device send, and when?"), a sync
  status screen ("Synced at 10:42"), and tracing a server-side problem back to a push through its
  idempotency key. Building and pushing the outbox only reads Pending entries, so kept entries change
  nothing else.
- **Not a recovery mechanism.** Re-pushing kept entries after the server is restored from a backup
  would hit base versions newer than the restored data and an idempotency store without those keys.
  Recovering from a server restore would need its own design.

## Change tracking

A pull asks "what changed since my token?" The answer must never skip a change. A plain sequence or
`rowversion` can't promise that on its own: values are taken when a row is written, not when the
transaction commits, so a value can become visible after a higher one was already pulled. Each
product therefore uses a cursor that only moves past committed changes
([#130](https://github.com/Chris-Wolfgang/n-tier-architecture/issues/130) A1):

| Product | Cursor |
|---|---|
| SQL Server, Azure SQL | **Change Tracking** (recommended), or `rowversion` with `MIN_ACTIVE_ROWVERSION()` as a simpler alternative |
| PostgreSQL, MySQL, MariaDB, SQLite | **A counter row per aggregate type** |
| Cosmos DB, MongoDB, CouchDB | Their native change feeds (Cosmos DB change feed, MongoDB change streams, CouchDB `_changes`) |

All the options sit behind one interface (for example `ISyncChangeTracker`), chosen in the Web
Service's composition root per provider, like `IIdGenerator`. Only the server serves pulls, so the
client's SQLite never needs one.

- **Deletes are soft** (see [Soft delete](data-access.md#soft-delete)). A delete bumps the version, so
  every cursor sees it as an ordinary change, and a restore does the same.
- **A pull returns changes after the token,** for one aggregate type and only the caller's rows, in
  cursor order. **History** (audit headers) uses the same cursor as the data, so one token covers both.

### The counter row (every product)

- **`SyncCounter(AggregateType, Value)`**, a table on the server. Each write transaction that changes
  a synced aggregate runs `UPDATE SyncCounter SET Value = Value + 1 WHERE AggregateType = @t` and uses
  the result as its `ChangeSeq`.
- **It is taken last,** inside `SaveChangesAsync` just before the commit, and followed by one
  `UPDATE … SET ChangeSeq = @n WHERE Id IN (…)` for the roots the transaction changed. The row lock is
  held only from the counter update to the commit, so commit order equals `ChangeSeq` order.
- **One number per transaction, per type.** Every root a transaction changes gets the same
  `ChangeSeq`: A–D added one at a time get 1–4, and updating A–D in one transaction gives all four 5.
  A rollback rolls back the increment, so there are no gaps.
- **The pull token is `(ChangeSeq, Id)`,** so a page can stop partway through one transaction's rows.
  The query is `WHERE (ChangeSeq, Id) > @token ORDER BY ChangeSeq, Id`, on an index over
  `(ChangeSeq, Id)`.
- **Audit headers carry the same `ChangeSeq`** as the change they record.
- **Long transactions.** Batch work commits in chunks of at most N aggregates (for example 500). The
  counter update has a short lock timeout; a timeout is transient and the whole commit is retried (see [The unit of work](data-access.md#the-unit-of-work)). Pulls never touch the counter, and
  different aggregate types never block each other.
- **Only writes through the unit of work are stamped.** A manual fix in SQL must bump the counter too,
  or devices never see it.

### SQL Server: Change Tracking (recommended)

- **Setup, in migrations:** `ALLOW_SNAPSHOT_ISOLATION ON`, and Change Tracking on for the database,
  each synced root table and the audit header table. Retention is set above the longest supported
  offline period.
- **A pull runs in one snapshot transaction:** check `CHANGE_TRACKING_MIN_VALID_VERSION()`, read
  `CHANGE_TRACKING_CURRENT_VERSION()`, and query `CHANGETABLE(CHANGES <Root>, @token)` joined to the
  table with the caller's owner filter. The new token is the current version read in that transaction.
- **A token older than the minimum valid version** means a full re-pull, after the device has pushed
  its outbox. That is safe, because a pull is an idempotent replace.
- **No echo:** a push applies its changes `WITH CHANGE_TRACKING_CONTEXT(@deviceId)`, and the pull
  leaves out rows whose `SYS_CHANGE_CONTEXT` is the caller's device.
- **Column filter:** with column tracking on, `CHANGE_TRACKING_IS_COLUMN_IN_MASK` skips changes to
  columns sync doesn't carry.
- **History** comes from `CHANGETABLE` on the audit header table, with the same token.
- **The runtime login** gains `VIEW CHANGE TRACKING` on each synced table.
- **Pull from the primary;** readable secondaries are not covered here.
- **Operations:** monitor the side tables and auto-cleanup, and keep snapshot transactions short,
  because long ones anywhere on the instance hold back cleanup.

Neither side waits: writers never queue on a counter, and a long transaction doesn't hold back pulls.
Writes made outside the app are tracked by the engine. The costs are snapshot isolation, an extra
right, side tables to watch, and a token that can expire.

### SQL Server: `rowversion` (simpler alternative)

For teams that don't want snapshot isolation or a token that can expire:

- **The concurrency `rowversion` column** (see [Concurrency](data-access.md#concurrency)) is the cursor
  too, converted to `long` for the token. The engine stamps it on every insert and update, and a
  root's version bumps whenever a child changes.
- **A pull reads only below the watermark:** `WHERE ChangeSeq > @token AND ChangeSeq <
  MIN_ACTIVE_ROWVERSION() ORDER BY ChangeSeq`. `MIN_ACTIVE_ROWVERSION()` is the lowest value still held
  by an open transaction, so nothing skipped can commit later.
- **History:** the audit header table has its own `rowversion` column, pulled with the same watermark.
- **Pull from the primary;** the watermark is local to each replica.
- **The trade-off:** writers never wait, but any open transaction in the database, even on a table
  sync doesn't use, holds pulls back for every aggregate type until it commits. Any update to a root
  row causes a pull, including changes to columns sync doesn't carry.

### Restores and moving product

Restoring an older backup moves every cursor backward, and changing the cursor (for example moving off
SQL Server) changes what a token means. Both reset every device's token, which means a full re-pull.

**Rejected:** a separate change-log table (an extra insert per write, and it grows), `UpdatedAt`
timestamps (clock skew and ties), a database sequence with a settle delay (sequence values commit out
of order, so no delay is provably long enough), and a message bus (too large a step for sync alone).

## The outbox

**The outbox is built from each save's row changes, through a contract that doesn't depend on the
ORM** ([#152](https://github.com/Chris-Wolfgang/n-tier-architecture/issues/152) C1). The ORM's part is
small, and the rules that decide what an entry holds are written once:

- **An adapter per ORM reports facts.** For each added, modified or deleted row of a synced type, roots
  and children alike, it reports a `RowChange`: the entity type, the key, the state, and the original
  and current values by property name. It never merges or maps.
- **`OutboxBuilder` decides,** once, in `App.Sync`. It maps each row to its aggregate root through a
  per-type `IAggregateMap`, merges the change into that aggregate's pending entry, applies commands and
  attaches the copies of the audit rows.
- **The adapter writes the result** (`OutboxWrites`) with its own ORM inside the same save, so the
  entries commit in the same transaction as the data. The contract never touches connections or
  transactions.

```csharp
public sealed record RowChange
(
    string EntityType,
    IReadOnlyList<object?> Key,
    RowState State,
    IReadOnlyDictionary<string, object?> Original,
    IReadOnlyDictionary<string, object?> Current
);

public interface IOutboxWriter
{
    IOutboxSave BeginSave();
}

public interface IOutboxSave
{
    void Record(IReadOnlyList<RowChange> changes);

    void AddCommand(OutboxCommand command);

    void AttachAuditRows(IReadOnlyList<AuditRowCopy> rows);   // only when the app audits

    OutboxWrites Complete();                                   // once per save
}
```

- **`Complete()` is called once per save,** after every change, command and audit row is in. Each
  adapter finds that point in its ORM, and the builder doesn't depend on the order of the other calls.
- **`IOutbox.AddCommand(...)` stays the service's API** and routes to the current save.

**In the EF Core reference, the adapter is `SyncOutboxInterceptor`,** a `SaveChanges` interceptor on
the client, not a repository decorator
([#131](https://github.com/Chris-Wolfgang/n-tier-architecture/issues/131) B10). A repository decorator
only sees the entity being saved, after the service has already turned a command into a value; EF's
change tracker has every row's state and its original and current values. The EF adapter builds the
`IAggregateMap`s from the model's foreign keys to the root, so most types need no hand-written map. It
also copies each save's audit rows (see
[Each entry carries its own history](#each-entry-carries-its-own-history)).

**An ORM without a change tracker** (linq2db, for example) has no original values to report, so its
unit of work takes a snapshot of each aggregate a repository loads with `GetForUpdateAsync`, and
compares at save time ([#152](https://github.com/Chris-Wolfgang/n-tier-architecture/issues/152) C2).
On a synced type, an update of an aggregate that wasn't loaded that way throws: the outbox needs the
original values, and guessing them would break the conflict check (see
[linq2db](orm-and-audit-choices.md#linq2db)).

**One entry per aggregate, holding the net change:** for each changed field, its original value at the
base version and its current value. If a user changes field 1 three times and field 2 once, the entry
holds two fields.

- **Create, then edits:** still one create, with the latest values.
- **Create, then delete:** both are dropped; nothing is sent.
- **Edits, then delete:** one delete, with the base version.
- **An entry already being pushed is frozen.** A later edit starts a new entry, because the in-flight
  entry's idempotency key belongs to exactly what was sent.
- **Entries push in the order of their first change.** A customer created before an order for that
  customer is pushed first, even if the customer was edited again later.
- **Exception: operations that aren't "set the value",** such as "add 5 to stock on hand". Two devices
  each adding 5 should add 10, so these are queued as commands, one per operation, in order. Only the
  service knows the intent, so it records the command through `IOutbox.AddCommand(...)` in the same
  unit of work. A field changed by a command is marked command-driven and left out of the net
  change, so it isn't applied twice.
- **Any change whose rules depend on the path, not only the end state, is a command.** For example, a
  status that must go Pending → Shipped → Delivered: a netted Pending → Delivered would be rejected,
  so each transition is recorded through `IOutbox.AddCommand(...)` and the server replays them in
  order.
- **Each entry records `FirstChangedAtUtc` and `LastChangedAtUtc`,** the device times of its first and
  last change, so the server can date the change even when the entry carries no history (see
  [When either side doesn't audit](#when-either-side-doesnt-audit)).
- **Each entry lists the rows it touched** (the root's and the children's keys). The push checks the
  entry's audit rows against this list (see [Audit history](#audit-history)).

**Why not use the audit log as the change log?** The local audit rows are an ordered log of the same
changes, but they store only each field's new value, not the original the conflict check needs; they
record the result of a command, not the command; and a column marked as not audited would silently stop
syncing. The outbox is written in the same transaction as the data, so keeping both costs little, and
sync stays correct whatever the audit configuration is, or with no audit library at all. The adapter
reads the ORM's changes the same way an audit library does, without depending on its settings. If the audit library ever
guarantees old values and sync can force its columns to be audited, deriving the net change from
audit could be revisited.

### Each entry carries its own history

The net change keeps only the first and last value of each field. **The steps in between are kept as
copies of the audit rows,** in the entry itself, so the net change loses nothing a user would want to
see ([#131](https://github.com/Chris-Wolfgang/n-tier-architecture/issues/131) B10 follow-up). This
section describes the EF Core + AuditTrail reference. With no audit library on the client,
`AttachAuditRows` is never called and entries carry no history (see
[When either side doesn't audit](#when-either-side-doesnt-audit)).

- **How the copies are made:** the audit library calls a post-write hook once a save's audit rows
  are final and before the transaction commits
  ([AuditTrail#687](https://github.com/Chris-Wolfgang/AuditTrail/issues/687)).
  `SyncOutboxInterceptor` implements that hook: it copies the rows into the entry of the aggregate
  each row belongs to. A failure in the copy rolls the whole save back.
- **One save, not two:** the client's audit library runs in `SinglePass` mode
  ([AuditTrail#688](https://github.com/Chris-Wolfgang/AuditTrail/issues/688)), so the data, the audit
  rows and the outbox entries are written by one `SaveChanges`. That needs every audited value to be
  set by the app before the save, which holds on the client: IDs come from `IIdGenerator`, the version
  is an application counter, and `ChangeSeq` and `Version` aren't audited (see
  [Audit history](#audit-history)). A column the database fills in fails at startup instead of
  silently taking a second save.
- **No ordering between interceptors:** the hook is called by the audit library at the right point,
  so `SyncOutboxInterceptor` doesn't depend on its registration order or on the unit of work opening
  the transaction.
- **Only this device's rows:** rows a pull imports come through the plain context, which runs neither
  the audit library nor the hook, so they never get into an entry.
- **The copies are dropped when the entry is pushed.** A Pushed entry is kept for a while without
  them (see [The sync cycle](#the-sync-cycle)); the device's audit tables keep the history for the
  user.

Copying instead of linking by transaction ID means the push reads nothing but the entry, and trimming
the device's audit history can never remove rows still waiting to be pushed.

## Conflicts

A push whose base version is older than the server's (the device edited v12, the server is on v14) is
a conflict. **The policy is chosen per aggregate type by the implementer and enforced by the server**,
so every client follows the same rules whatever version it runs:

- **A. Server wins.** The push is rejected with the server's current copy; the client takes it.
- **B. The user chooses.** The same rejection; the user either discards their change or resends it with
  `overwrite: true, expectedVersion: 14`, the version they were shown. A resend is a new outbox entry
  with a new idempotency key. If someone saved v15 in the
  meantime, the overwrite is rejected again with v15, so nobody overwrites a change they never saw.
  The server refuses an overwrite when the aggregate's policy doesn't allow it.
- **C. Manual merge.** The client shows four columns: field name, my value, original value, server
  value. The user builds the merged record, which is sent like B's overwrite, with `expectedVersion`
  set to the server version the user merged against.
- **D. Automatic merge, with C as the fallback.** The server checks each changed field: if its current
  value still equals the original the device sent, nobody else touched it. If every field passes, the
  change is applied as a new version; otherwise the push is rejected listing the fields changed on
  both sides, and the client shows the C screen.

**Each rejection lists the actions allowed next** (`none`, `overwrite`, `merge`), so the server decides
what the client offers.

- **A conflicting entry is parked** while it waits for the user. Other entries keep syncing, and pulls
  don't overwrite the pending local edit; the server's copy is kept beside the entry as the "server
  value".
- **Delete against edit can't be merged field by field,** so C and D fall back to B's choice for it.
- **Permissions are checked at push time,** against the user's current rights. A change the user is no
  longer allowed to make is rejected for that entry only and parked as "not authorized"; the only
  option is to discard it.

## Applying a push

**A push uses the same services and repositories as any other write. The only difference is that its
`DbContext` has auditing turned off**
([#130](https://github.com/Chris-Wolfgang/n-tier-architecture/issues/130) A3). That holds for an entry
that carries the device's history; an entry without history is applied through the normal, auditing
context (see [When either side doesn't audit](#when-either-side-doesnt-audit)).

- **The chain:** for each entry, the push handler calls `AuthorizationProxy` → `ValidationProxy` →
  `IdempotencyProxy` → `Service` → cache proxy → repository → unit of work, the same chain as an online
  write, with the entry's idempotency key and base version. Input rules,
  business rules, authorization (including the owner check), cache eviction, the version check and
  change tracking all run as normal.
- **The context:** the same `AppDbContext` class and entity configuration, built without the audit
  interceptor and registered only in the push handler's scope, so nothing else can resolve it. There is
  one context type and one set of migrations.
- **Field changes:** the push loads the aggregate, applies the net change from the entry, and calls
  that aggregate's update method on `IService` (for example `UpdateOrderAsync`), so the merged aggregate
  is validated and checked like any other update. Every synced aggregate's `IService` has that update
  method.
- **Authorization runs before any reply that carries server data,** such as the server's copy in a
  conflict reply.
- **A create whose ID already exists** (another user's row, or a soft-deleted one) is rejected, never
  turned into an update.
- **The device's history** is added on the same context, after the checks in
  [Audit history](#audit-history), so it commits in the same transaction as the data.

Operations that aren't field changes, such as submitting an order (which assigns an `OrderNumber`) or
"add 5 to stock", are decided in
[#131](https://github.com/Chris-Wolfgang/n-tier-architecture/issues/131) (B10).

## Pulling changes

- **One SQLite transaction per page,** covering the page's data, its history rows and its token. There
  is no separate inbox table. If the connection drops, only the incomplete page rolls back; pages
  already committed stay, and the next pull resumes from the last committed token.
- **Whole aggregates.** The server returns each changed aggregate complete (an order with all its
  lines) and the client replaces its local copy, writing the parent and then its children. An aggregate
  is saved atomically on the server with one version and one change position, so it is never split
  across pages or seen half-applied on the client.
- **No foreign keys between aggregates in the client database,** because an order can arrive on an
  earlier page than its customer. Foreign keys inside an aggregate stay. A first sync may pull
  aggregate types in dependency order (reference data, customers, orders), so the UI rarely shows a
  reference that hasn't arrived yet.
- **A record with a pending local edit isn't overwritten;** see [Conflicts](#conflicts).
- **Deletes:** a pulled `IsDeleted = 1` removes the record locally; restoring goes through the server.
  The record's local history stays until the user prunes it.
- **Records that leave the user's scope** (reassigned, or no longer shared): when ownership or sharing
  changes, the server writes a "removed from your scope" row for each user who lost access, in a small
  scope-exit table. Their next pull removes the local copy **and its local history**, since keeping it
  on a device is the leak that access control prevents. A pending outbox entry for that record is
  rejected as "not authorized" at push time and discarded when the record is removed, and the user is
  told why.
- **Pulled changes are applied through a plain context** on the client, with neither the audit
  interceptor nor `SyncOutboxInterceptor`, so they aren't recorded as this device's own edits and
  never create outbox entries. Applying a page evicts the cached copies of its aggregates (see
  [Caching](caching.md#the-desktop-and-mobile-client)).

**The first sync on a new device** is a normal pull with no token (from the beginning), paged until
caught up. Pages are in cursor order, so a row edited during the download comes back on a later page
with its new value. A pull with no token skips deleted rows. A separate snapshot download is left
for later, if a dataset outgrows paging.

## Audit history

A record created on Monday and edited on Tuesday on an offline device, then synced on Wednesday,
should show **a create on Monday and an update on Tuesday, and no "sync" entry.**

**The client records its own history** (this section assumes both sides audit; see
[When either side doesn't audit](#when-either-side-doesnt-audit) for the rest). It runs the audit
library ([AuditTrail](https://github.com/Chris-Wolfgang/AuditTrail)) on its local SQLite database, so
each local save writes audit rows with the device's user and time. Resolving a conflict is a local save
too, so overwrites and merges are in that history.

**Sync bookkeeping isn't audited.** `ChangeSeq` and `Version` change on every write and say nothing a
user would want in a history, so they are excluded with the audit library's fluent `.NotAudited()`
([AuditTrail#690](https://github.com/Chris-Wolfgang/AuditTrail/issues/690)). On the client that keeps
every audited value set by the app, so the one-save mode applies; on the Web Service it lets
`Automatic` mode use one save for aggregates whose other columns aren't filled in by the database.

**When both sides audit, the push carries that history, and the server imports it:**

- The push handler applies the data through the normal service chain with a **non-auditing context**
  (see [Applying a push](#applying-a-push)). The device's audit rows are added on that same context, so
  one `SaveChangesAsync` writes the net change and the device's history in one transaction, and nothing
  is recorded for the apply itself.
- **The data is applied as the net change,** not by replaying each step: the steps are in the imported
  history, and replaying them would bump the version and check for conflicts once per step for the
  same final data.

**Before importing, the push handler checks every device row:**

1. Its `UserId` equals the user authenticated for the push. Any mismatch rejects the whole push and is
   logged as a security event; nothing is silently corrected.
2. Its `OnBehalfOfUserId` is empty; a device never acts for someone else.
3. Its entity type and key are one of the rows its outbox entry touched (root or child), so a
   tampered client can't add history for records it didn't change.
4. The device clock goes in `OccurredAtUtc` (when it happened), and `AuditedAtUtc` becomes the server's
   receive time (when it was recorded). Device clocks can be wrong; the server's time is always kept.
5. The row keeps its `HeaderId`, transaction ID and order, so a retried push skips rows already
   imported.

`OccurredAtUtc` is proposed for the audit library in
[AuditTrail#566](https://github.com/Chris-Wolfgang/AuditTrail/issues/566), and this import pattern is
documented there by [AuditTrail#570](https://github.com/Chris-Wolfgang/AuditTrail/issues/570).

**The client also shows other people's changes.** A pull brings the server's audit rows for the
aggregates on the page, and the client imports them through its plain context in the page's
transaction. They must never be pushed back (rule 1 would reject the push), and they aren't: **a
push sends each outbox entry with the copies of its audit rows** (see
[Each entry carries its own history](#each-entry-carries-its-own-history)). Imported rows come through
the plain context, so they are never copied into an entry, and a push that carries only some entries
never carries another entry's history.

**History is limited per aggregate type,** set in the composition root next to the conflict policy. An
order has little history, so all of it comes down; a customer of 30 years might bring only the last one
to five years.

- The limit is measured on `AuditedAtUtc`.
- History uses the same cursor as the data (see [Change tracking](#change-tracking)), so later pulls
  send only history recorded since the token; the full window is sent only the first time a record
  reaches a device.
- **Older history is fetched on demand** ("load more", online only) and **kept** in the local history,
  since a user who needed it once may need it again.
- **Pruning is manual only.** The user, or an admin setting, can clear local history older than a
  chosen date. Rows waiting to be pushed are safe: their copies are in the outbox.

### When either side doesn't audit

The client and the server each choose whether to audit, and history is optional in the sync protocol
([#152](https://github.com/Chris-Wolfgang/n-tier-architecture/issues/152) C3). **The server decides per
entry, not per deployment**, so clients on different versions or settings can't leave gaps or
duplicates.

| Client audits? | Server audits? | Push | Server records | Pull |
|---|---|---|---|---|
| Yes | Yes | Entry + copies of its audit rows | The device's rows, imported as above, on a non-auditing context | Data + server history |
| No | Yes | Entry only | The apply itself, through the normal auditing context, like an online write | Data only |
| Yes | No | Entry + copies of its audit rows | Data only; the copies are discarded | Data only |
| No | No | Entry only | Data only | Data only |

- **An entry with no history is recorded as one change,** by the pushing user. `OccurredAtUtc` is the
  entry's `LastChangedAtUtc` and `AuditedAtUtc` is the server's time. The steps in between are lost,
  since the device kept none.
- **The security checks don't change.** Rules 1–5 guard what device history claims, so they apply
  only to entries that carry it. The data always goes through `AuthorizationProxy`.
- **The client sends history only to a server that keeps it.** The pull reply says so
  (`serverKeepsHistory`), and the client stops attaching copies when it's false. A server that gets
  copies it can't keep discards them.
- **No history screen without client auditing,** even if the server audits: there are no local audit
  tables to show. Fetching the server's history on demand while online could come later.

## Sign-in and more than one user

- **An expired access token** is refreshed silently on reconnect with the refresh token from the OS
  secure store, then the push runs.
- **An expired or revoked refresh token** (a password change, a disabled account) means signing in
  again. The outbox stays in the encrypted database and is pushed afterwards; nothing queued is lost.
- **One encrypted SQLite file per user,** each with its own key in the OS secure store. If someone else
  signs in on the same device, the first user's queued edits stay with them and wait until they sign in
  again; data never mixes, and signing out discards nothing.

## Versions and app updates

Breaking changes use the API's versions: a break ships as `/api/v2/sync/…` while older clients keep
calling `/api/v1/sync/…`, which the server maps onto the current model.

- **Adding an optional field needs no new version.** A push sends only the fields the user changed, so
  an older client can't wipe a field it doesn't know about; unknown fields are ignored on pull.
- **A deprecated version still works but warns.** Responses carry `Deprecation` and `Sunset` headers,
  and the client tells the user to update.
- **A removed version returns "upgrade required"** (HTTP 426 with a ProblemDetails error code), not a
  404. Nothing is applied and the outbox is kept. How long an old version stays supported is the
  implementer's choice.
- **An app update pushes the outbox before migrating it.** The client first tries to push with the old
  contract, so a migration problem can't lose queued edits. Whatever can't be pushed (offline, or
  parked conflicts) is migrated to the new contract by the client's local migration, and the old
  database file is kept as a backup until the migrated entries have been pushed.

## Edge cases

- **A crash during a push:** applied entries were removed when acknowledged; the rest are sent again
  with the same idempotency keys, and the server returns the original outcome for any it already
  applied.
- **A crash during a pull:** only the page in progress rolls back.
- **The user edits while a sync runs:** a new edit to an entry being pushed starts a new entry, and a
  pulled change never overwrites a pending local edit.
- **A record deleted on the server while edited offline:** a delete against an edit is a conflict, and
  the user chooses (policy B's choice).

## Left for a later version

- A snapshot download for very large first syncs.
- Purging deleted rows: retention per aggregate type, a purge worker, and a "resync required" answer
  (`410 Gone`) for tokens older than the purge.
- Privacy erasure (anonymising a customer and the snapshots that copy them).
