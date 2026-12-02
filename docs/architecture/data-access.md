# Search, paging, concurrency, and the unit of work

[Back to the index](README.md)

These rules apply to the relational repositories (EF and Dapper). Document repositories (Cosmos DB,
MongoDB, CouchDB) implement no search, save whole aggregates and use ETags instead; the Document
repositories panel on page 2 of the diagram (the repository catalog) summarizes them.

On page 2, the Relational repositories panel shows the one choice EF and Dapper share: an in-process
database (SQLite, opened by the app itself) or a database server reached over the network (SQL Server,
PostgreSQL, MySQL, MariaDB). Server icons mark the databases reached over the network; the SQLite
cylinder is a file the app opens in its own process.

## Search

Generic search takes one parameter, `SearchFilter`, defined in `Abstractions`. A `SearchFilter` is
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

Generic search uses **cursor (keyset) paging only**:

```csharp
Task<IReadOnlyList<T>> SearchAsync(SearchFilter filter, CancellationToken ct = default);
Task<Page<T>> SearchAsync(SearchFilter filter, IReadOnlyList<SortBy> sort, string? cursor, int count, CancellationToken ct = default);
Task<long> CountAsync(SearchFilter filter, CancellationToken ct = default);

public sealed record Page<T>(IReadOnlyList<T> Items, string? NextCursor);
```

Why not offset paging:

- `OFFSET n` reads and throws away n rows, so deep pages get slower (and on Cosmos DB, more
  expensive).
- Pages drift when rows are inserted or deleted between requests.
- A cursor matches Cosmos DB continuation tokens and the offline-sync "changes since" token.

Rules:

- **Paging needs a sort.** The sort always ends with a unique tie-breaker, the ID, which the repository
  appends, so the query is `WHERE (sortKey, id) > (@last…)` on an index and the order is fully
  deterministic.
- **Consistent only while the data holds still.** Over unchanged data, pages never overlap or skip
  rows. Each page is a fresh query, though, so concurrent writes still show through: a returned row
  whose sort key moves past the cursor appears again, and an unread row that moves before it, or newly
  matches the filter there, is missed. Unlike offset paging, inserts and deletes elsewhere don't shift
  the pages. A traversal that must be exact, such as an export, either reads from a database snapshot
  or sorts by a key that never changes (the ID, or a "changes since" token like offline sync).
- **The cursor is opaque:** base64, signed, and tied to the filter and sort. Reusing it with a
  different filter or sort is a `Validation` error.
- **The server caps the page size,** for example at 100.
- **Totals are opt-in,** through `CountAsync`.
- **On the wire:** REST uses `?cursor=…&limit=…` and returns `next`. gRPC uses `page_token`,
  `page_size` and `next_page_token` (Google AIP-158).

**Exception: bounded named queries may use page numbers.** A named query may offer numbered pages only
when its results are naturally bounded, such as one customer's orders. It needs a supporting index
and an enforced maximum page:

```csharp
Task<NumberedPage<Order>> GetOrderHistoryAsync(CustomerId customerId, int pageNumber, int pageSize, CancellationToken ct = default);

public sealed record NumberedPage<T>(IReadOnlyList<T> Items, int PageNumber, int TotalPages);
```

With an index on `(customerId, orderDate, id)`, page 6 skips about 100 rows, not 100,000, and
"page 6 of 12" is cheap.

**For history screens,** prefer a date jump (a year or month picker, "orders before March") or a search
by order number over page numbers. A date is a sort value, so the jump is a fast cursor seek at any
depth. The UI may remember the cursors of pages it has loaded, so the user can go back to any of them.

## Concurrency

Relational aggregates use optimistic concurrency with a version on the entity. The repository
signatures don't change.

- **Every relational aggregate has a version column,** managed by the application (an integer or a
  GUID that changes on every write). SQL Server's `rowversion` is not used: it exists only on SQL
  Server and would break "switching product = provider + connection string".
- **EF and Dapper enforce it the same way.** In EF the property is a concurrency token, bumped on save
  (for example by a `SaveChanges` interceptor). Dapper runs
  `UPDATE … WHERE Id = @Id AND Version = @Version` and checks the affected row count.
- **One exception for a conflict.** Both implementations throw `ConcurrencyConflictException`, defined
  in `Abstractions`, so EF's `DbUpdateConcurrencyException` never leaks and EF and Dapper behave
  alike. The service catches it and returns a `ServiceResult` failure ("changed by someone else").
- **The version travels with the data.** The Web API sends an `ETag` on reads and requires `If-Match`
  on writes; a stale write gets 412 Precondition Failed. gRPC messages carry a `version` field. Offline
  sync records the version in each outbox entry.
- **`DeleteByIdAsync(ids)` is unconditional:** delete by ID always wins, with no version check.
  `DeleteAsync(items)` checks the versions of the items passed, like the optional `etag` on the
  document `DeleteAsync`.

## The unit of work

`IUnitOfWork` (in `Abstractions`) has one member:

```csharp
Task<int> SaveChangesAsync(CancellationToken ct = default);
```

- **The service owns it.** Each use case calls `SaveChangesAsync` once, and that call commits every
  repository write in the use case as one transaction.
- **Batches are all-or-nothing:** one concurrency conflict rolls back the whole `SaveChangesAsync`.
- **Retries cover the whole unit.** EF runs the unit inside its execution strategy, so a transient
  error never replays half a unit (see [Resilience](remote-proxies.md#resilience)).
- **Relational aggregates only.** Document repositories save each aggregate whole (one partition on
  Cosmos DB, with an ETag), so there are no cross-document transactions and no `IUnitOfWork`.
- **Offline writes on the desktop** add an outbox entry through `OutboxRepositoryProxy`, and the same
  `SaveChangesAsync` writes the data and the outbox entry in one transaction.

The diagram draws `IUnitOfWork` as an orange UML `<<Interface>>` box below the repository interfaces,
like every other contract, and with no RR / SR / WR marker, because it is not a repository
([#5](https://github.com/Chris-Wolfgang/n-tier-architecture/issues/5)). The rules above are not
repeated on the diagram.
