# Offline sync

[Back to the index](README.md)

The Client Application keeps working without a network. It has its own business and data access layers
over an encrypted SQLite file (see [Overview](overview.md)), records every offline write in an outbox,
and syncs with the Web Service when it is back online: **push the outbox, then pull the changes**.

On page 1 of the diagram this is `SyncService`, `OutboxRepositoryProxy` and the green dashed line. The
detail is on **page 3, "Offline sync"**
([SVG export](../diagrams/n-tier%20Model%20Object%20Diagram%20-%20Offline%20sync.svg)), reached from
page 1 by the "Offline sync (page 3)" off-page reference beside `SyncService`. Page 3 draws the sync
cycle below as one numbered loop: the push across the top (steps 1–5), a rejection coming back (6–7),
and the pull across the bottom (8–9), with a key to the steps.

## The parts

**On the client:**

- **`ConnectivityMonitor`** notices when the app goes online or offline and starts `SyncService`.
- **`SyncService`** (a background worker with its own `ISyncService`) runs the sync cycle.
- **`OutboxRepositoryProxy`** is a WR decorator on the local repository. Each offline write adds an
  outbox entry, and the same `IUnitOfWork.SaveChangesAsync` writes the data and the entry in one
  transaction.
- **The outbox and the sync state** (the last token for each aggregate type) live in the same
  encrypted SQLite file as the data.
- **Conflict screens:** a prompt (keep my change or the server's) and a merge screen. The client only
  shows them; the server decides which are allowed (see [Conflicts](#conflicts)).

**On the server (the Web Service):**

- **`POST /api/v{n}/sync/push`** takes a batch of outbox entries.
- **`GET /api/v{n}/sync/changes`** returns pages of changes since a token.
- **Change tracking** in the database: `ChangeSeq` and soft delete (see
  [Change tracking](#change-tracking)).
- **A conflict policy per aggregate type,** registered in the Web Service's composition root.
- **`SyncApplyDbContext`**, a context used only by the push handler (see [Audit history](#audit-history)).

## The sync cycle

```mermaid
sequenceDiagram
    participant CM as ConnectivityMonitor
    participant SS as SyncService
    participant DB as Local SQLite
    participant WS as Web Service
    CM->>SS: online
    loop Push: outbox in order, in batches
        SS->>DB: read next entries and their device audit rows
        SS->>WS: POST /sync/push (idempotency key per entry)
        WS-->>SS: per entry: applied (new version) or rejected (server copy, allowed actions)
        SS->>DB: remove applied entries, park rejected ones
    end
    loop Pull: until caught up
        SS->>WS: GET /sync/changes?token=…
        WS-->>SS: page of whole aggregates + audit rows + next token
        SS->>DB: one transaction: apply page, import history, save token
    end
    SS-->>CM: idle until the next change or reconnect
```

Push comes first, so a pull rarely brings back something this device has already changed. Each push
entry is retried with backoff and carries an idempotency key, so a retry after a lost reply is applied
once (see [Resilience](remote-proxies.md#resilience)).

## Change tracking

- **Every synced aggregate root's table has a `ChangeSeq` column,** set from a database sequence
  whenever the aggregate's version changes, in the same EF `SaveChanges` interceptor or Dapper
  `UPDATE` that bumps the version (see [Concurrency](data-access.md#concurrency)).
- **Deletes are soft** (see [Soft delete](data-access.md#soft-delete)). A delete bumps the version and
  `ChangeSeq`, so sync sees it as an ordinary change, and a restore does the same.
- **A pull returns rows with `ChangeSeq` above the token,** for one aggregate type and only the
  caller's rows, ordered by `ChangeSeq`. It skips the last few seconds (a settle delay), because
  sequence values can commit out of order.
- **Document stores** use their native change feeds instead (Cosmos DB change feed, MongoDB change
  streams, CouchDB `_changes`).
- Rejected: a separate change-log table (an extra insert per write, and it grows), `UpdatedAt`
  timestamps (clock skew and ties), database-native CDC (product-specific), and a message bus (too large
  a step for sync alone).

## The outbox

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
  each adding 5 should add 10, so these are queued as commands, one per operation, in order.

The history of each step is kept separately, in the audit tables (see [Audit history](#audit-history)),
so the net change loses nothing a user would want to see.

**Why not use the audit log as the change log?** The local audit rows are an ordered log of the same
changes, but they store only each field's new value, not the original the conflict check needs; they
record the result of a command, not the command; and a column marked as not audited would silently stop
syncing. The outbox is written in the same transaction as the data, so keeping both costs little, and
sync stays correct whatever the audit configuration is.

## Conflicts

A push whose base version is older than the server's (the device edited v12, the server is on v14) is
a conflict. **The policy is chosen per aggregate type by the implementer and enforced by the server**,
so every client follows the same rules whatever version it runs:

- **A. Server wins.** The push is rejected with the server's current copy; the client takes it.
- **B. The user chooses.** The same rejection; the user either discards their change or resends it with
  `overwrite: true, expectedVersion: 14`, the version they were shown. If someone saved v15 in the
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

## Pulling changes

- **One SQLite transaction per page,** covering the page's data, its history rows and its token. There
  is no separate inbox table. If the connection drops, only the incomplete page rolls back; pages
  already committed stay, and the next pull resumes from the last committed token.
- **Whole aggregates.** The server returns each changed aggregate complete (an order with all its
  lines) and the client replaces its local copy, writing the parent and then its children. An aggregate
  is saved atomically on the server with one version and one `ChangeSeq`, so it is never split across
  pages or seen half-applied on the client.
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
- **Pulled changes are applied through a plain, non-auditing context** on the client, so they aren't
  recorded as this device's own edits.

**The first sync on a new device** is a normal pull with no token (from the beginning), paged until
caught up. Pages are ordered by `ChangeSeq`, so a row edited during the download comes back on a later
page with its new value. A pull with no token skips deleted rows. A separate snapshot download is left
for later, if a dataset outgrows paging.

## Audit history

A record created on Monday and edited on Tuesday on an offline device, then synced on Wednesday,
should show **a create on Monday and an update on Tuesday, and no "sync" entry.**

**The client records its own history.** It runs the audit library
([AuditTrail](https://github.com/Chris-Wolfgang/AuditTrail)) on its local SQLite database, so each
local save writes audit rows with the device's user and time. Resolving a conflict is a local save
too, so overwrites and merges are in that history.

**The push carries that history, and the server imports it:**

- The push handler applies the data through **`SyncApplyDbContext`**: a plain `DbContext`, not the
  auditing one, that applies the same entity configurations as the main context and maps the audit
  tables. One `SaveChangesAsync` writes the net change and the device's audit rows in one transaction,
  and nothing is recorded for the apply itself. It is registered only for the push handler, and the
  main context owns the migrations.
- **The data is applied as the net change,** not by replaying each step: the steps are in the imported
  history, and replaying them would bump the version and check for conflicts once per step for the
  same final data.

**Before importing, the push handler checks every device row:**

1. Its `UserId` equals the user authenticated for the push. Any mismatch rejects the whole push and is
   logged as a security event; nothing is silently corrected.
2. Its `OnBehalfOfUserId` is empty; a device never acts for someone else.
3. Its entity type and key match an aggregate in this push, so a tampered client can't add history
   for records it didn't change.
4. The device clock goes in `OccurredAtUtc` (when it happened), and `AuditedAtUtc` becomes the server's
   receive time (when it was recorded). Device clocks can be wrong; the server's time is always kept.
5. The row keeps its `HeaderId`, transaction ID and order, so a retried push skips rows already
   imported.

`OccurredAtUtc` is proposed for the audit library in
[AuditTrail#566](https://github.com/Chris-Wolfgang/AuditTrail/issues/566), and this import pattern is
documented there by [AuditTrail#570](https://github.com/Chris-Wolfgang/AuditTrail/issues/570).

**The client also shows other people's changes.** A pull brings the server's audit rows for the
aggregates on the page, and the client imports them through its plain context in the page's
transaction. They must never be pushed back (rule 1 would reject the push), so:

- a sync-owned table, `ImportedAuditHeader(HeaderId)`, records each imported row in the same
  transaction; and
- a push sends local audit rows after the last-pushed position, minus the imported ones.

**History is limited per aggregate type,** set in the composition root next to the conflict policy. An
order has little history, so all of it comes down; a customer of 30 years might bring only the last one
to five years.

- The limit is measured on `AuditedAtUtc`.
- The token also carries the time of the pull, so later pulls send only history recorded since then;
  the full window is sent only the first time a record reaches a device.
- **Older history is fetched on demand** ("load more", online only) and **kept** in the local history,
  since a user who needed it once may need it again.
- **Pruning is manual only.** The user, or an admin setting, can clear local history older than a
  chosen date. It never removes rows still waiting to be pushed.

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
