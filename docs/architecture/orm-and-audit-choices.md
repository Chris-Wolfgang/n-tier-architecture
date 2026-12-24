# ORM and audit choices

[Back to the index](README.md)

The design stays in .NET, but it doesn't force an ORM or an audit library
([#152](https://github.com/Chris-Wolfgang/n-tier-architecture/issues/152)). The application depends on
the [data-access contracts](data-access.md#contracts) and the
[outbox contract](offline-sync.md#the-outbox); **EF Core is the reference implementation** of both,
and the other pages describe it, with AuditTrail as the reference audit library. This page covers the
alternatives that meet the same contracts: [ORMs](#orms) and [audit libraries](#audit-libraries).

- **A full section** says how the option meets each contract, what it costs, and gives a short
  registration sketch.
- **A mention** says where the option fits and its limits.
- **Sketches are illustrative, not compiled.** Their API names were checked against each library's
  source or docs when this page was written (December 2026); check them again against the version
  you use.

| Option | Role | Depth |
|---|---|---|
| EF Core | Reference ORM | The other pages |
| [NHibernate](#nhibernate) | Write and read ORM | Full |
| [linq2db](#linq2db) | Write and read ORM, no change tracker | Full |
| [Dapper](#dapper) | Reads only | Mention |

## ORMs

Every full section answers the same rows, so they can be compared side by side.

### NHibernate

NHibernate has a change tracker (the session), a version column of its own, and event listeners that
see each row's old and new state. It is the closest fit to the EF reference.

| Contract | How NHibernate meets it |
|---|---|
| Unit of work | `ISession` plus a transaction, scoped per use case. `IUnitOfWork.SaveChangesAsync` flushes and commits; a transient error replays the whole use case's save. |
| Version check | A `<version>` mapping (`Version(x => x.Version)` in mapping by code or FluentNHibernate). The repository compares the caller's version with the loaded one before the flush, and NHibernate's own check covers the time between load and commit. `StaleStateException` (and its subclass `StaleObjectStateException`; batched updates can raise the base type) becomes `ConcurrencyConflictException`. |
| Outbox adapter | Post-insert, post-update and post-delete event listeners report each row of a synced type as a `RowChange` (`PostUpdateEvent` has `OldState` and `State`, matched by `Persister.PropertyNames`). The first row of a transaction registers a before-transaction-completion process on the session's `ActionQueue`; that process calls `Complete()` once and writes the outbox rows through a child session on the same connection and transaction. |
| Soft delete | A `<filter-def>` enabled per session (`EnableFilter`). Filters apply to queries and collections, **not** to `Get`/`Load` by ID, so the repository's get-by-ID checks `IsDeleted` itself. |
| Migrations | FluentMigrator or DbUp (see [Migrations per ORM](#migrations-per-orm)). Not `SchemaUpdate`. |
| AOT and trimming | Not designed for NativeAOT: lazy loading builds proxies at run time. Fine for the Web Service; check before using it on a trimmed or AOT client. |
| Costs | A second mapping style to learn, and a smaller ecosystem than EF. AuditTrail doesn't work with it (it is an EF interceptor). |

```csharp
// Illustrative, not compiled. One listener for the three post- events; insert and delete
// follow the same pattern with State and DeletedState.
public sealed class NhOutboxListener : IPostUpdateEventListener
{
    private readonly IOutboxWriter _writer;



    public NhOutboxListener(IOutboxWriter writer)
    {
        _writer = writer;
    }



    public Task OnPostUpdateAsync(PostUpdateEvent e, CancellationToken ct)
    {
        OnPostUpdate(e);
        return Task.CompletedTask;
    }



    public void OnPostUpdate(PostUpdateEvent e)
    {
        if (!SyncedTypes.Contains(e.Entity.GetType()))
        {
            return;
        }

        var names = e.Persister.PropertyNames;
        var change = new RowChange
        (
            e.Persister.EntityName,
            new object?[] { e.Id },
            RowState.Modified,
            ToMap(names, e.OldState),
            ToMap(names, e.State)
        );

        CurrentSave(e.Session).Record(new[] { change });
    }



    // The first call in a transaction calls _writer.BeginSave() and registers, once,
    // e.Session.ActionQueue.RegisterProcess(new CompleteOutboxProcess(save, e.Session)).
    // CompleteOutboxProcess.ExecuteBeforeTransactionCompletion() calls save.Complete() and writes
    // the OutboxWrites through e.Session.SessionWithOptions().Connection().OpenSession().
}

// Registration, in the host's composition root:
configuration.AppendListeners(ListenerType.PostUpdate, new[] { outboxListener });
```

The client's audit library has to run before the outbox's before-completion process so its rows can be
copied; with NHibernate that pairing is
[NHibernate.Envers](https://github.com/nhibernate/nhibernate-envers).

### linq2db

linq2db translates LINQ to SQL and maps results, with **no change tracker**. It meets the write
contracts through the snapshot unit of work
([#152](https://github.com/Chris-Wolfgang/n-tier-architecture/issues/152) C2), which is the pattern any
ORM without a change tracker can copy.

| Contract | How linq2db meets it |
|---|---|
| Unit of work | `Linq2DbUnitOfWork`, scoped per use case, holding a `DataConnection`. `GetForUpdateAsync` takes a snapshot of the aggregate (root and children, keyed by type and key); `AddAsync`, `UpdateAsync` and `DeleteAsync` only register it. `SaveChangesAsync` compares, writes and commits in one transaction (`BeginTransactionAsync`). It holds everything it needs, so a transient error replays the whole save. Snapshots are dropped after the save or at the end of the scope. |
| Version check | `UPDATE … SET <changed columns> WHERE Id = @id AND Version = @expected`, written as `table.Where(...).Set(...).UpdateAsync()`, which returns the rows affected. Zero rows means `ConcurrencyConflictException`. The expected version comes from the caller, as in the reference. |
| Outbox adapter | The comparison is the adapter: changed fields become `Modified` row changes, children are compared as sets (added, removed, changed), and an unchanged aggregate gives no row change and no SQL. On a synced type, an update of an aggregate with no snapshot throws. On the server, which has no outbox, it updates every column, still behind the version check. |
| Soft delete | A global query filter (`HasQueryFilter` on the fluent mapping), bypassed with `IgnoreFilters()` only by sync and `IDeletedItemsRepository`. |
| Migrations | linq2db has none: FluentMigrator or DbUp (see [Migrations per ORM](#migrations-per-orm)). |
| AOT and trimming | No AOT or trimming claim from the project, and it relies on expression trees and reflection; treat it as not AOT-safe. |
| Costs | The snapshot unit of work is code the app owns and tests. In return, set-based statements, CTEs, window functions and `MERGE` are first-class. |

Snapshots and the comparison read fields through linq2db's own mapping, so there is no per-save
reflection: `MappingSchema.GetEntityDescriptor(type).Columns` gives each column's `MemberName`,
`IsPrimaryKey` and a `MemberAccessor` to read the value.

```csharp
// Illustrative, not compiled. The core of Linq2DbUnitOfWork.SaveChangesAsync for one updated root.
public async Task<int> SaveChangesAsync(CancellationToken ct = default)
{
    await using var tx = await _db.BeginTransactionAsync(ct);
    var save = _outbox?.BeginSave();
    var rows = 0;

    foreach (var (entity, snapshot, expected) in _updated)
    {
        var changed = Compare(snapshot, entity);   // columns whose values differ
        if (changed.Count == 0)
        {
            continue;
        }

        var affected = await BuildUpdate(entity, changed, expected)   // .Where(Id, Version).Set(...)
            .UpdateAsync(ct);
        if (affected == 0)
        {
            throw new ConcurrencyConflictException(entity);
        }

        save?.Record(ToRowChanges(entity, snapshot, changed));
        rows += affected;
    }

    // Inserts, deletes and children follow the same pattern.
    if (save is not null)
    {
        await WriteOutboxAsync(save.Complete(), ct);
    }

    await tx.CommitAsync(ct);
    _snapshots.Clear();
    return rows;
}
```

**Auditing with linq2db.** No audit library integrates with it, so the same row changes can feed an
audit store through a small `IAuditWriter` the app owns, called with the row changes before the
commit, in the same transaction.

### Dapper

**Reads only** (see [The repository catalog](data-access.md#relational-repositories)). A
`DapperRepository` implements the read interfaces behind a query measured as slow; it never implements
`IWriteOnlyRepository` or `IUnitOfWork`, whichever ORM does the writes.

## Migrations per ORM

The rules don't change with the ORM (see
[Schema changes and database rights](data-access.md#schema-changes-and-database-rights)): migrations are
versioned, repeatable and run by the pipeline with a separate login; a server host never migrates at
startup; changes go expand, then contract; the offline client migrates its own SQLite file at startup.
Only the tools differ.

| ORM | App tables on the server | The client's SQLite file, at startup |
|---|---|---|
| EF Core (reference) | EF migration bundles, or `dotnet ef migrations script --idempotent` | EF migrations (`Migrate()`) |
| NHibernate | FluentMigrator or DbUp. **Not** `SchemaUpdate`: it only adds, guesses from the mapping, and can't express expand then contract. | The same tool, run in-process |
| linq2db | FluentMigrator or DbUp (linq2db has no migrations) | The same tool, run in-process |

- **These are examples, not requirements.** grate or hand-written versioned scripts work too.
  FluentMigrator runs in-process through `IMigrationRunner.MigrateUp()` and has runners for SQLite,
  SQL Server, PostgreSQL and MySQL (MariaDB through the MySQL runner); DbUp has one package per engine
  (`dbup-sqlserver`, `dbup-sqlite`, `dbup-postgresql`, `dbup-mysql`).
- **One migration tool per database.** Two tools keep two histories that disagree about what has been
  applied. Switching tools is done once, with a baseline migration.
- **The outbox and sync-state tables are the app's own migrations,** created by whichever tool the app
  uses, like any other client table.
- **Audit tables use the audit library's own tool or scripts.**

## Audit libraries

Auditing is optional, and the client and the server each choose whether to audit (see
[When either side doesn't audit](offline-sync.md#when-either-side-doesnt-audit)). For a device's
history to reach the server, the client's audit library must do two things:

1. **Write its rows in the same transaction as the data.**
2. **Offer a point after its rows are final and before the commit,** where they can be handed to
   `IOutboxSave.AttachAuditRows` so each outbox entry carries copies of them (see
   [Each entry carries its own history](offline-sync.md#each-entry-carries-its-own-history)).

A library that can't do both still keeps the device's local history, but for sync the client counts as
one that doesn't audit: the server records the apply itself.

| Option | Works with | Depth |
|---|---|---|
| None | Any ORM | Covered by [When either side doesn't audit](offline-sync.md#when-either-side-doesnt-audit) |
| [AuditTrail](#audittrail) | EF Core only | Reference |
| [Audit.NET](#auditnet) | EF Core (no NHibernate or linq2db package) | Full |
| [NHibernate.Envers](#nhibernateenvers) | NHibernate only | Full |
| [Temporal tables, CDC or triggers](#temporal-tables-cdc-or-triggers) | Any ORM, server only | Mention |
| An `IAuditWriter` the app owns | linq2db, or any ORM without a library | Mention, in [linq2db](#linq2db) |

### AuditTrail

[AuditTrail](https://github.com/Chris-Wolfgang/AuditTrail) is the reference, and the other pages
describe it.

| Question | AuditTrail |
|---|---|
| ORM | EF Core only: it captures changes with an EF `SaveChanges` interceptor. |
| Same transaction | Yes: the unit of work's transaction, or one it opens itself. |
| Copy point | A post-write hook, called once a save's rows are final and before the commit; `SyncOutboxInterceptor` implements it ([AuditTrail#687](https://github.com/Chris-Wolfgang/AuditTrail/issues/687)). |
| Saves | Two by default; `SinglePass` on the client and `Automatic` on the Web Service ([AuditTrail#688](https://github.com/Chris-Wolfgang/AuditTrail/issues/688)). |
| Values kept | New values only, which is one reason the outbox keeps its own original values. |
| Migrations | Its own CLI, `audittrail migrate`. |
| Reading history | No read API yet; a model-driven history reader is proposed in [AuditTrail#699](https://github.com/Chris-Wolfgang/AuditTrail/issues/699). |

### Audit.NET

[Audit.NET](https://github.com/thepirat000/Audit.NET) is widely used, and its `Audit.EntityFramework.Core`
package audits EF Core saves. It has no NHibernate or linq2db package; with those ORMs it is used by
hand through `AuditScope.Create`, which is the `IAuditWriter` route.

| Question | Audit.NET with EF Core |
|---|---|
| ORM | EF Core, through `AuditDbContext` or `AuditSaveChangesInterceptor`. |
| Same transaction | Only inside an explicit transaction: the Entity Framework data provider saves the audit entities in a second `SaveChanges` after the data. The reference unit of work already opens a transaction around the save, so the rows commit with the data. |
| Copy point | `Audit.Core.Configuration.AddCustomAction(ActionType.OnEventSaving, ...)`, or `OnScopeSaving` on an `AuditDbContext`. There is no hook that calls the outbox, so the unit of work calls `Complete()` after `SaveChangesAsync` returns and before the commit, when Audit.NET's rows are final. |
| Values kept | Original and new values for updates (`EventEntry.Changes`, with `ColumnName`, `OriginalValue` and `NewValue`). |
| Migrations | Its audit entities are ordinary entities in the app's model (`UseEntityFramework(...)` with an audit type mapper), so the app's own EF migrations create them. |
| Costs | Configuration is global and static (`Audit.Core.Configuration`), so a custom action has to find the current save itself, for example through the audited context's services. |

```csharp
// Illustrative, not compiled. Copies Audit.NET's EF entries into the current outbox save.
Audit.Core.Configuration.AddCustomAction(ActionType.OnEventSaving, scope =>
{
    if (scope.GetEntityFrameworkEvent() is { } ef)
    {
        var save = CurrentOutboxSave(ef);   // resolved from the audited DbContext's scope
        save.AttachAuditRows(ToAuditRowCopies(ef.Entries));
    }
});
```

### NHibernate.Envers

[NHibernate.Envers](https://github.com/nhibernate/nhibernate-envers) is the audit pairing for
[NHibernate](#nhibernate). It keeps a revision table and an `_AUD` table per audited entity, each row a
copy of the whole entity at that revision.

| Question | NHibernate.Envers |
|---|---|
| ORM | NHibernate only (`cfg.IntegrateWithEnvers(...)`). |
| Same transaction | Yes: its listeners queue the work, and a before-transaction-completion process writes the revision and the `_AUD` rows before the commit. |
| Copy point | `IEntityTrackingRevisionListener.EntityChanged(entityClass, entityName, entityId, revisionType, revisionEntity)`. It gives the type, the key, the kind of change and the revision, **not** the values; the copy pairs the revision with the row's state the outbox adapter already recorded. The outbox's before-completion process has to run after Envers' one. They run in the order they were registered, and that has to be proven with a test before it's relied on. |
| Values kept | The whole row at each revision, so a history screen compares consecutive revisions. |
| Migrations | No tool of its own: the audit mappings join the NHibernate configuration, so `SchemaExport` can generate their DDL, which goes into the app's FluentMigrator or DbUp migrations. |
| Reading history | `AuditReaderFactory.Get(session)` (or `session.Auditer()`), then `CreateQuery().ForRevisionsOfEntity(...)`. |

```csharp
// Illustrative, not compiled. Registered with [RevisionEntity(typeof(OutboxRevisionListener))]
// or FluentConfiguration.SetRevisionEntity<T>(...).
public sealed class OutboxRevisionListener : IEntityTrackingRevisionListener
{
    public void NewRevision(object revisionEntity)
    {
        // Stamp the user and time on the revision.
    }



    public void EntityChanged
    (
        Type entityClass,
        string entityName,
        object entityId,
        RevisionType revisionType,
        object revisionEntity
    )
    {
        // Pair (entityName, entityId, revisionType, revision) with the row state the outbox
        // listener recorded, and attach it as an audit-row copy to the current save.
    }
}
```

### Temporal tables, CDC or triggers

SQL Server temporal tables, change data capture and audit triggers keep history in the database,
whatever ORM wrote the row.

- **Server only.** SQLite has none of them, so the client doesn't audit, and for sync that is the
  "client doesn't audit" row: the server records each push like an online write.
- **Not rows the app sees in the save,** so they can't be copied into the outbox.
- **Temporal tables** record no user, keep history forever unless a retention policy is set, and
  restrict schema changes while versioning is on.
- **CDC** is asynchronous (captured from the log every few seconds, cleaned up after three days by
  default), needs SQL Server Agent on SQL Server, and on Azure SQL Database needs S3 or above, or a
  vCore tier.
- **Triggers** can record the user only if the app passes it in, for example through `SESSION_CONTEXT`.
