# Keys, search, paging, concurrency, soft delete, and database rights

[Back to the index](README.md)

These rules apply to the relational repositories (EF, and Dapper for reads). Where they name EF, they
describe the EF Core reference implementation of the [contracts](#contracts). Document repositories
(Cosmos DB, MongoDB, CouchDB) implement no search, save whole aggregates and use ETags instead; the
Document repositories panel on page 2 of the diagram (the repository catalog) summarizes them.

On page 2, the Relational repositories panel shows the one choice every relational repository makes: an in-process
database (SQLite, opened by the app itself) or a database server reached over the network (SQL Server,
PostgreSQL, MySQL, MariaDB). Server icons mark the databases reached over the network; the SQLite
cylinder is a file the app opens in its own process.

## Contracts

The application depends on the contracts below, never on an ORM. **EF Core is the reference
implementation:** the sections after this one describe how EF meets each contract, and another ORM
can replace it by meeting the same ones
([#152](https://github.com/Chris-Wolfgang/n-tier-architecture/issues/152)). [ORM and audit
choices](orm-and-audit-choices.md) covers NHibernate and linq2db.

- **Repositories.** `IReadOnlyRepository`, `ISearchableRepository` and `IWriteOnlyRepository` (see
  [The repository catalog](#the-repository-catalog)). A write loads the aggregate for update through
  `IWriteOnlyRepository.GetForUpdateAsync`, so the ORM knows its original values.
- **One unit of work per use case.** `IUnitOfWork.SaveChangesAsync` commits every write of the use
  case in one transaction, retries it as a whole, and runs after-commit work only once it has
  committed (see [The unit of work](#the-unit-of-work)).
- **A version check on every write to an existing aggregate,** against the version the caller saw. A
  conflict surfaces as `ConcurrencyConflictException`; the ORM's own exception never leaks (see
  [Concurrency](#concurrency)).
- **Soft-deleted rows are hidden from reads by default.** Only sync and `IDeletedItemsRepository` see
  them (see [Soft delete](#soft-delete)).
- **On a synced type, each save reports its row changes to the outbox contract,** inside the same
  transaction (see [The outbox](offline-sync.md#the-outbox)). An audit library, if the app uses one,
  sees the same save.
- **Writes that skip these contracts skip the outbox and the audit.** A set-based or raw SQL write
  (`ExecuteUpdate`, `ExecuteDelete`, or the equivalent in another ORM) never reaches the outbox or an
  audit library that reads the ORM's changes. When such writes are allowed, and how they are audited
  and synced, is still open ([#151](https://github.com/Chris-Wolfgang/n-tier-architecture/issues/151)).
- **Schema changes are a deployment step** with a separate login, never run at server startup (see
  [Schema changes and database rights](#schema-changes-and-database-rights)).

Dapper never implements a write contract: it is an option for reads only.

## The repository catalog

Page 2 of the diagram in Mermaid, one `classDiagram` per panel. Each panel is entered from the
aggregate's repository interface on [page 1](overview.md).

### Relational repositories

**EF owns every write**, and `IUnitOfWork` applies
([#130](https://github.com/Chris-Wolfgang/n-tier-architecture/issues/130) A7). EF implements all three
interfaces. Reads default to EF with `AsNoTracking()` and projections. **Dapper is an option for later,
for reads only:** a `DapperRepository` implements just the read interfaces, behind a query that has been
measured as slow. There is no Dapper unit of work and no Dapper `IWriteOnlyRepository`.

- **Why:** published benchmarks put Dapper well ahead of tracked EF queries, but close to EF with
  `AsNoTracking()` and projections. In a line-of-business app the round trip and the query plan
  usually cost more than either library's mapping, so Dapper pays off for a hand-tuned report or
  search, not across the board.
- **A write loads through EF.** A write use case loads the aggregate with tracking through
  `IWriteOnlyRepository.GetForUpdateAsync`, changes it, and commits through `IUnitOfWork`, so a read
  interface implemented by Dapper never hands a write its data.

Either library works with any of these databases. An app is built for the database its company runs, and uses that product's best
features: being able to switch product is not a goal (see
[Storage is chosen per aggregate](overview.md#storage-is-chosen-per-aggregate)). Where a rule differs by
product, these pages say so.

```mermaid
classDiagram
    direction TB
    class IReadOnlyRepository {
        <<interface>>
    }
    class ISearchableRepository {
        <<interface>>
    }
    class IWriteOnlyRepository {
        <<interface>>
    }
    class EFRepository
    class DapperRepository
    EFRepository ..|> IReadOnlyRepository
    EFRepository ..|> ISearchableRepository
    EFRepository ..|> IWriteOnlyRepository
    DapperRepository ..|> IReadOnlyRepository
    DapperRepository ..|> ISearchableRepository
    note for DapperRepository "Optional, reads only"
    class Sqlite["SQLite (client, offline)"] {
        <<database>>
    }
    class SqlServer["SQL Server"] {
        <<database>>
    }
    class PostgreSql["PostgreSQL"] {
        <<database>>
    }
    class MySql["MySQL"] {
        <<database>>
    }
    class MariaDb["MariaDB"] {
        <<database>>
    }
    class DbChoice["DI choice: in-process database?"] {
        <<choice>>
    }
    EFRepository --> DbChoice
    DapperRepository --> DbChoice
    DbChoice --> Sqlite : Yes, in process
    DbChoice --> SqlServer : No, TCP / DB protocol
    DbChoice --> PostgreSql : No, TCP / DB protocol
    DbChoice --> MySql : No, TCP / DB protocol
    DbChoice --> MariaDb : No, TCP / DB protocol
```

### Document repositories

Cosmos DB, MongoDB and CouchDB implement the two document interfaces. There is no
`ISearchableRepository` (search isn't supported) and no `IUnitOfWork` (no cross-document transactions).
Optimistic concurrency uses an ETag (`_rev` in CouchDB), and `TId` carries the partition key. Switching
product means rewriting the repository.

```mermaid
classDiagram
    direction TB
    class IReadOnlyDocumentRepository~T, TId~ {
        <<interface>>
        +GetByIdAsync(TId id, CancellationToken ct) Task~T?~
        +GetManyAsync(IReadOnlyCollection~TId~ ids, CancellationToken ct) IAsyncEnumerable~T~
    }
    class IWriteOnlyDocumentRepository~T, TId~ {
        <<interface>>
        +SaveAsync(T aggregate, string? etag, CancellationToken ct) Task~string~
        +DeleteAsync(TId id, string? etag, CancellationToken ct) Task
    }
    note for IReadOnlyDocumentRepository "where T : class (both interfaces)<br>Defined in Abstractions, implemented in the Data Access Layer"
    note for IWriteOnlyDocumentRepository "SaveAsync upserts the whole aggregate and returns the new ETag"
    class CosmosRepository
    class MongoRepository
    class CouchDbRepository
    CosmosRepository ..|> IReadOnlyDocumentRepository
    CosmosRepository ..|> IWriteOnlyDocumentRepository
    MongoRepository ..|> IReadOnlyDocumentRepository
    MongoRepository ..|> IWriteOnlyDocumentRepository
    CouchDbRepository ..|> IReadOnlyDocumentRepository
    CouchDbRepository ..|> IWriteOnlyDocumentRepository
    class CosmosDb["Cosmos DB"] {
        <<database>>
    }
    class MongoDb["MongoDB"] {
        <<database>>
    }
    class CouchDb["CouchDB"] {
        <<database>>
    }
    CosmosRepository --> CosmosDb : HTTPS
    MongoRepository --> MongoDb : TCP
    CouchDbRepository --> CouchDb : HTTPS / REST
```

Page 2 also marks the databases reached over the network with server icons, colours the panels with
the repository's legend, and shows the DI choice as a decision box linked to page 8. `classDiagram` has
no way to draw those: the edge labels stand in for the icons, and a `<<choice>>` class for the decision box.

## Keys

The repository contracts are generic over the key (`IReadOnlyRepository<T, TId>`), so the design
doesn't force one key type. The default is a GUID:

- **Every aggregate and its children use `TId = Guid`,** time-ordered (version 7), made by an
  `IIdGenerator` registered in the composition root. **Every host that creates IDs (the client, the
  Web Service and the Console ETL) registers the generator for the stamp's server database,** not its
  own local store: the client's configuration names the server product next to the Web Service
  address ([#131](https://github.com/Chris-Wolfgang/n-tier-architecture/issues/131) B4). The client or
  service creates the ID before saving, so a record created offline already has its final key: nothing is renumbered
  after a sync, and the same ID is used on the client, on the wire and on the server. One set of DTOs
  serves both sides.
- **Static reference or lookup data** that clients only read may keep a small `int` or a natural code
  (for example `CountryCode = "US"`). An implementer can still choose another `TId`.
- **Why a default rather than "GUIDs only where needed":** one rule everywhere; moving an aggregate from
  `int` to `Guid` later means rewriting every foreign key, URL and stored reference; and a GUID can't
  be enumerated (owner checks still do the real protection).
- **Readable numbers are separate from the key.** Users and support calls see a number the server
  assigns, such as an `OrderNumber` when an order is submitted. It is a unique column, `NULL` while
  the order is a draft, and never the key. Where it comes from depends on the product
  ([#130](https://github.com/Chris-Wolfgang/n-tier-architecture/issues/130) A2):
  - **SQL Server, PostgreSQL and MariaDB:** a database sequence. Gaps (from rollbacks or the
    sequence's cache) are acceptable for an order number.
  - **MySQL and SQLite,** which have no sequences: a counter table, the same mechanism as the sync
    counter (see [Change tracking](offline-sync.md#the-counter-row-every-product)).
  - **Numbers that must have no gaps,** such as invoice numbers in some jurisdictions, use a counter
    table on every product, because a rollback rolls the counter back too.

**The storage cost.** A GUID is 16 bytes and an `int` 4, so each key value costs 12 bytes more: about
12 MB per million rows in the table's own key, and another 12 MB in every index that holds it (each
foreign-key column and its index in child tables, and on SQL Server every non-clustered index, since
each one carries the clustering key).

**Generating the GUID.** Version 7 starts with a 48-bit millisecond timestamp, so new keys sort after
old ones and are added at the end of an index instead of at random points:

- **SQL Server** compares `uniqueidentifier` values starting with the last 6 bytes, so a standard
  version 7 GUID still fragments a clustered index there. Its `IIdGenerator` puts the timestamp in the
  bytes SQL Server compares first. Strictly, that value is a version 8 (custom) GUID. The offline
  client of a SQL Server stamp uses this generator too, so the rows it pushes land at the end of the
  server's clustered index. The cost is accepted: in the client's SQLite database those keys don't
  sort by time, which is harmless for small local tables. A record created offline days earlier
  carries an old timestamp and inserts a little behind the newest keys, which is bounded.
- **PostgreSQL, MySQL, MariaDB and SQLite** compare from the first byte, so a standard version 7
  works, as long as the bytes are stored in the right order. .NET's `Guid.ToByteArray()` writes the
  first three groups little-endian; where a GUID is stored as raw bytes (`BINARY(16)`, a SQLite blob),
  write it big-endian (`ToByteArray(bigEndian: true)`) or set the provider's matching GUID format.
  PostgreSQL's `uuid` type, SQLite's default text storage in EF, and MySQL's `char(36)` already sort
  correctly.
- **A version 7 GUID shows when it was created** (to the millisecond). That is harmless for orders;
  where an ID must not reveal its creation time, such as a public share link, use a random version 4
  GUID for that value.

## Search

Generic search takes one parameter, `SearchFilter`, defined in `App.Abstractions`. A `SearchFilter` is
either:

- a **criterion**: a field, an operator and one or more values. The operators are `Equals`,
  `NotEquals`, `LessThan`, `GreaterThan`, `Contains`, `StartsWith` and `In`; or
- a **group**: `And` or `Or` over child filters, which can be criteria or more groups.

The tree makes precedence explicit, so `A AND (B OR C)` is never ambiguous. The filter is plain data,
so a search screen can send it through the web API unchanged.

**Safety rules:**

- Field names map to known properties through a whitelist per aggregate. They are never put into SQL
  text; values are always SQL parameters.
- Nesting depth and the total number of criteria are limited, so a caller can't send a pathological
  query. The exact limits are not set yet. Empty groups are rejected.

**Translation:** Dapper walks the tree into parenthesised SQL with parameters. EF builds the LINQ
expression itself from the whitelisted property map, so no expression supplied by a caller is ever
evaluated. An `Or` across different columns can stop the database using an index; prefer `In` for
"one of these values" on a single field.

**There is no `Expression<Func<T, bool>>` overload.** EF translates such expressions only partly, and
untranslatable ones fail at run time. Dapper can't translate them at all without a fragile
expression-to-SQL translator or filtering the whole table in memory. An expression parameter would
also hand callers an open query language.

**Named business queries** go on the aggregate's own repository, for example
`IOrderRepository.GetOpenOrdersAsync(customerId)`, and each implementation writes its own LINQ or SQL.
The specification pattern was considered and rejected: it is expression-based, so Dapper would need a
second, hand-written form of every specification.

## Paging

Screens and the API read **cursor (keyset) slices only**. Batch work inside the server streams
instead ([#131](https://github.com/Chris-Wolfgang/n-tier-architecture/issues/131) B3):

```csharp
// Screens and the API: one slice at a time
Task<Slice<T>> SearchAsync(SearchFilter filter, IReadOnlyList<SortBy> sort, string? cursor, int count, CancellationToken ct = default);
Task<long> CountAsync(SearchFilter filter, CancellationToken ct = default);

// Batch work inside the server (ETL, exports, cache warm-up): every match, streamed
IAsyncEnumerable<T> GetAllAsync(CancellationToken ct = default);
IAsyncEnumerable<T> SearchAsync(SearchFilter filter, CancellationToken ct = default);

public sealed record Slice<T>(IReadOnlyList<T> Items, string? NextCursor);
```

The type is called a **slice**, not a page, so it isn't confused with a web page. The streaming members
are never exposed through `IService` or the API; a caller across the wire loops over slices instead
(see [Resilience](remote-proxies.md#resilience)). There is no offset overload of `GetAllAsync`.

Why not offset paging:

- `OFFSET n` reads and throws away n rows, so deep pages get slower (and on Cosmos DB, more
  expensive).
- Pages drift when rows are inserted or deleted between requests.
- A cursor matches Cosmos DB continuation tokens and the offline-sync "changes since" token.

Rules:

- **A slice needs a sort.** The sort always ends with a unique tie-breaker, the ID, which the repository
  appends, so the query is `WHERE (sortKey, id) > (@last…)` on an index and the order is fully
  deterministic.
- **Consistent only while the data holds still.** Over unchanged data, pages never overlap or skip
  rows. Each slice is a fresh query, though, so concurrent writes still show through: a returned row
  whose sort key moves past the cursor appears again, and an unread row that moves before it, or newly
  matches the filter there, is missed. Unlike offset paging, inserts and deletes elsewhere don't shift
  the slices. A traversal that must be exact, such as an export, either reads from a database snapshot
  or sorts by a key that never changes (the ID, or a "changes since" token like offline sync).
- **The cursor is opaque:** base64, signed, and tied to the filter and sort. Reusing it with a
  different filter or sort is a `Validation` error.
- **The server caps the slice size,** for example at 100 for screens, and higher for a batch role
  such as the ETL (set per role in configuration).
- **Totals are opt-in,** through `CountAsync`.
- **On the wire:** REST uses `?cursor=…&limit=…` and returns `next`. gRPC uses `page_token`,
  `page_size` and `next_page_token` (Google AIP-158). The wire keeps these standard names; only the
  .NET types are called slices.

**Exception: bounded named queries may use numbered slices.** A named query may offer numbered slices
only when its results are naturally bounded, such as one customer's orders. It needs a supporting
index and an enforced maximum slice:

```csharp
Task<NumberedSlice<Order>> GetOrderHistoryAsync(CustomerId customerId, int sliceIndex, int sliceSize, CancellationToken ct = default);

public sealed record NumberedSlice<T>(IReadOnlyList<T> Items, int SliceIndex, int TotalSlices);
```

`SliceIndex` is 0-based, like every other .NET index, and runs to `TotalSlices - 1`; the UI shows
"Page {SliceIndex + 1} of {TotalSlices}". With an index on `(customerId, orderDate, id)`, the sixth
slice skips about 100 rows, not 100,000, and "page 6 of 12" is cheap.

**For history screens,** prefer a date jump (a year or month picker, "orders before March") or a search
by order number over page numbers. A date is a sort value, so the jump is a fast cursor seek at any
depth. The UI may remember the cursors of slices it has loaded, so the user can go back to any of them.

## Concurrency

Relational aggregates use optimistic concurrency with a version on the entity. The repository
signatures don't change.

- **Every relational aggregate has a version column.** On SQL Server it is a `rowversion`
  (`IsRowVersion()` in EF), which the engine changes on every write. Other products use a version the
  application manages (an integer or a GUID that changes on every write). The client and the wire
  treat the version as an opaque value.
- **EF enforces it.** The property is a concurrency token; an application-managed version is bumped
  on save (for example by a `SaveChanges` interceptor). A raw SQL write, if one is ever needed, runs
  `UPDATE … WHERE Id = @Id AND Version = @Version` and checks the affected row count.
- **One exception for a conflict.** The repository throws `ConcurrencyConflictException`, defined in
  `App.Repository.Abstractions`, so EF's `DbUpdateConcurrencyException` never leaks. The service catches it and returns a `ServiceResult` failure ("changed by someone else").
- **The version is an opaque `Version` value type.** On SQL Server it wraps the `rowversion` bytes;
  on other products it wraps the application's counter. Callers only pass it back.
- **Every write to an existing aggregate takes the version the caller saw**
  ([#130](https://github.com/Chris-Wolfgang/n-tier-architecture/issues/130) A5). Update methods carry it
  in the entity or DTO, and commands take it as a parameter, for example
  `CancelOrderAsync(OrderId id, Version expected)`. Creates take none.
- **The repository checks that version, not the one it loaded.** A use case loads the aggregate and
  changes it, so EF's original value would be the database's current version and the check would
  always pass. The repository sets `Entry(e).Property(x => x.Version).OriginalValue = expected` before
  saving, so a version that moved since the caller read it is a conflict.
- **The version travels with the data.** The Web API sends an `ETag` on reads and requires `If-Match`
  on writes; a stale write gets 412 Precondition Failed. gRPC messages carry a `version` field. Offline
  sync records the base version in each outbox entry, and the push passes it to the update (see
  [Applying a push](offline-sync.md#applying-a-push)).
- **A user's delete is conditional:** `DeleteAsync(items)` checks the versions of the items passed,
  like the optional `etag` on the document `DeleteAsync`. **`DeleteByIdUncheckedAsync(ids)`** deletes
  by ID with no version check, and is only for system jobs such as retention, never for a user's
  request.

## The unit of work

`IUnitOfWork` (in `App.Repository.Abstractions`) has one member:

```csharp
Task<int> SaveChangesAsync(CancellationToken ct = default);
```

- **The service owns it.** Each use case calls `SaveChangesAsync` once, and that call commits every
  repository write in the use case as one transaction.
- **Batches are all-or-nothing:** one concurrency conflict rolls back the whole `SaveChangesAsync`.
- **The commit is the retry unit.** `SaveChangesAsync` does all its work inside EF's execution
  strategy: open a transaction, `SaveChangesAsync(acceptAllChangesOnSuccess: false)`, stamp the sync
  cursor (see [Change tracking](offline-sync.md#change-tracking)), add the idempotency key row (see
  [Idempotency keys](remote-proxies.md#idempotency-keys)), commit, then `AcceptAllChanges()`. A
  transient error replays the whole transaction from the changes EF still tracks, never half of it.
- **Reads earlier in the use case are not replayed.** The concurrency check (see
  [Concurrency](#concurrency)) turns any stale read into a conflict. When the retries run out, the
  result is `Unavailable`.
- **Relational aggregates only.** Document repositories save each aggregate whole (one partition on
  Cosmos DB, with an ETag), so there are no cross-document transactions and no `IUnitOfWork`.
- **Offline writes on desktop and mobile** add outbox entries through `SyncOutboxInterceptor` on the
  local `DbContext`, with copies of the save's audit rows, so one `SaveChangesAsync` writes the data,
  the audit rows and the entries in one transaction (see [The outbox](offline-sync.md#the-outbox) and
  [Each entry carries its own history](offline-sync.md#each-entry-carries-its-own-history)).
- **After-commit work is registered on it.** `RepositoryCacheProxy` hands the unit of work the cache
  tags its writes affect, and `SaveChangesAsync` evicts them after the commit succeeds. Each eviction
  catches its own failure, so it never turns a successful commit into a failure (see
  [Eviction](caching.md#eviction)).

The diagram draws `IUnitOfWork` as an orange UML `<<Interface>>` box below the repository interfaces,
like every other contract, and with no RR / SR / WR marker, because it is not a repository
([#5](https://github.com/Chris-Wolfgang/n-tier-architecture/issues/5)). The rules above are not
repeated on the diagram.

## Soft delete

Relational aggregates are deleted **softly**: an `IsDeleted` flag. A delete sets it and bumps the
version, so offline sync sees it as an ordinary change (see [Offline sync](offline-sync.md)), and a
restore clears it the same way. Deleted rows stay forever in this version of the design: there is no
purge job and no retention setting. Purging, retention and privacy erasure are left for a later
document.

**Reads never return deleted rows,** with two exceptions: offline sync and the deleted-items contract
below.

- **EF:** each soft-deletable aggregate root gets `HasQueryFilter(x => !x.IsDeleted)`. Only sync and
  `IDeletedItemsRepository` call `IgnoreQueryFilters()`. If an aggregate also has an owner or tenant
  filter, `IgnoreQueryFilters()` would drop that too, and sync must never lose the owner check: use EF
  Core 10 named query filters to switch off only the soft-delete filter, if they behave as documented;
  otherwise sync applies the owner condition again by hand.
- **Dapper** has no global filter, so every query adds `IsDeleted = 0` itself. The `SearchFilter`
  translator adds it automatically.
- **One shared contract test suite proves it** for every implementation (EF, Dapper, Fake), in the same
  style as the owner A / owner B isolation tests. It seeds deleted and not-deleted rows across owners,
  then checks that every read member (`GetByIdAsync`, `GetAllAsync`, `GetManyAsync`, `SearchAsync`,
  `CountAsync` and each named query) returns **exactly** the expected rows: no deleted rows, no other
  owner's rows, nothing missing.

**Unique keys cover only rows that aren't deleted,** so a deleted customer's email can be used again.
SQL Server uses a filtered unique index and PostgreSQL a partial one (`WHERE IsDeleted = 0` /
`false`). MySQL and MariaDB have neither, so they get a generated column (for example
`ActiveEmail = CASE WHEN IsDeleted = 0 THEN Email END`) with the unique index on it: a deleted row's
value becomes `NULL`, and a unique index accepts any number of `NULL`s. This lives in each provider's
migrations, not in the repositories. Restoring a row whose unique value has since been taken is a
`Validation` error.

**Indexes:** ordinary queries use indexes limited to rows that aren't deleted where the database allows
it (as for unique keys), or include `IsDeleted`.

**Restoring is a separate contract.** `IDeletedItemsRepository<T, TId>`, in `App.Repository.Abstractions`:

```csharp
Task<Slice<T>> GetDeletedAsync(string? cursor, int count, CancellationToken ct = default);
Task RestoreAsync(IReadOnlyCollection<TId> ids, CancellationToken ct = default);
```

- It is the only contract that returns deleted rows. A repository that shouldn't support restoring
  simply doesn't implement it; RR / SR / WR are unchanged.
- Callers go through `IService` (for example `RestoreOrdersAsync`), so `AuthorizationProxy` decides who
  may restore, and the service returns `BusinessRule` when a unique value has been taken since the
  delete. Relational restores
  commit through `IUnitOfWork.SaveChangesAsync`; document repositories implement it too.
- The diagram marks it with a **DR** marker, styled like RR / SR / WR: the Web Service's
  `<Aggregate>Repository` and `FakeRepository` carry it, and `IDeletedItemsRepository` sits with the
  other contracts on page 1. The client's local repository doesn't: restoring goes through the server.

**Deletes cascade only inside an aggregate.** An order and its lines go together: a line is never read
without its order, so child tables need no `IsDeleted`, and removing one line is an update of the
order. Nothing cascades across aggregates. A database cascade bypasses the application, so sync would
never see the rows it removed, the history would be lost, and one mistaken delete could remove a great
deal.

- **Deleting a customer soft-deletes only the customer.** Their orders stay: they are records of what
  happened and keep a snapshot of the customer (name and address at the time) for display.
  `CustomerId` still points at a real row, so foreign keys stay valid and a restore reconnects
  everything.
- **Open orders block the delete** (`BusinessRule`: "customer has N open orders"); closed orders don't.
- Screens show "Customer (deleted)". A user allowed to restore can open it through
  `IDeletedItemsRepository`; ordinary reads of a deleted customer return `NotFound`.
- **"Delete a customer and all their orders"** exists only as an explicit use case in the service. It
  soft-deletes each order, then the customer, in one unit of work, and stamps a delete batch ID so a
  matching restore brings back exactly those orders.

## Foreign keys

Server databases keep foreign keys, and the application checks the same rules first. They do different
jobs:

- **The application's checks** return a clear `BusinessRule` error ("customer not found") before
  anything is written. It is not `NotFound`: that code is only for the item the call names by ID.
- **Foreign keys are the backstop.** "Check the customer exists, then insert the order" is two steps,
  and a concurrent delete can happen between them; a foreign key is checked inside the insert. Other
  writers (the Console ETL, a manual fix, a reporting tool with write access, a bug in a new service)
  never run the application's checks. The cost is one index lookup per insert, on an index usually
  wanted anyway. When a foreign key or unique index rejects a write that passed the service's check
  (a race), the service catches it and returns the same `BusinessRule`, never `Unexpected`.
- **Soft delete is application logic only.** `IsDeleted = 1` is an update, so a foreign key can't stop a
  customer with open orders being deleted; that rule lives in the service. Foreign keys stop hard
  deletes and IDs that point nowhere.
- **Document stores** have no foreign keys; the application is the only check there.
- **The offline client** leaves out foreign keys *between* aggregates in its local database, because
  pulled pages can deliver an order before its customer. Foreign keys inside an aggregate stay (see
  [Offline sync](offline-sync.md)).

## Schema changes and database rights

- **At run time, a server app's database login can only read and write data** (`SELECT`, `INSERT`,
  `UPDATE`, `DELETE`), plus the rights its product's features need: the right to use a sequence
  (`UPDATE` on the sequence object on SQL Server, `USAGE` on PostgreSQL, `INSERT` on the sequence in
  MariaDB) and, with SQL Server Change Tracking, `VIEW CHANGE TRACKING` on each synced table. A web or
  service host never calls `Migrate()`, `EnsureCreated()` or any other schema-changing method at
  startup.
- **Schema changes are a deployment step,** run by the pipeline with a separate login that has the
  rights to change the schema, before the new version of the app starts: EF migration bundles or
  idempotent SQL scripts for the app's tables, and the audit library's own tool or scripts for audit
  tables. Other ORMs use other tools under the same rules (see
  [Migrations per ORM](orm-and-audit-choices.md#migrations-per-orm)).
- **If the schema doesn't match what the app expects,** the deployment has failed and a person
  resolves it. The app doesn't try to fix it.
- **The offline client is the exception.** It owns its local SQLite file, so it creates and migrates it
  at startup; there is no shared server or database administrator. [Offline sync](offline-sync.md)
  describes how an app update migrates queued changes safely.
- **The client and server keep separate migrations** even though they share the domain model and
  entity configuration: EF migrations are per provider, and the client's database has tables the
  server doesn't (the outbox and sync state).
