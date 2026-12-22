# Composition root and DI choices

[Back to the index](README.md)

The DI choice boxes on page 1 of the diagram ("Use fakes?", "Cache Enabled?", "Repository Cache Enabled?",
"Online-only service?", "Use gRPC?") and the "In-process database?" box on page 2 are DI registrations,
not runtime `if` statements. Each question is answered **once, at startup**, in the host's composition
root (`Program.cs` or the host builder). The answer picks which implementation is registered for
`IService`, a repository interface or the database provider.

## Rules

- **Production code never asks about the environment.** No class checks a flag to decide whether it
  is a fake, cached or remote. It gets the implementation the host registered.
- **Each host is its own composition root.** The Web Service, the Web UI host (and its BFF), the
  desktop and mobile client and the Console ETL each answer the questions for themselves. They are the only
  projects that reference everything they wire (see [Layers](layers.md)).
- **Tests compose their own container.** A test registers the fakes it needs directly.
- **Production builds can't turn fakes on.** The fakes and the switch for them are compiled only into
  non-Release builds (see [Fakes](#fakes)).

## The choices per host

This table is the composition-root view (see [Views](views.md)): the same choices as the DI choice
boxes on page 1, without the flowchart. Page 8 of the diagram draws it
([SVG export](../diagrams/n-tier%20Model%20Object%20Diagram%20-%20Composition%20root.svg)), and each DI
choice box on page 1 links to that page in Visio.

| Question | Client Application (desktop and mobile) | Web UI | Web Service | Console ETL |
|---|---|---|---|---|
| Use fakes? (`IService`; `FAKES` builds only) | `FakeService` | `FakeService` | `FakeService` | `FakeService` |
| Cache Enabled? | `ServiceCacheProxy` inside `ValidationProxy` (local chain) or around the remote proxy | `ServiceCacheProxy` around the remote proxy | `ServiceCacheProxy` inside `IdempotencyProxy` | `ServiceCacheProxy` around the remote proxy |
| Online-only service? | No: the local chain (`AuthorizationProxy` → `ValidationProxy` → `Service`). Yes: a remote proxy | Always remote | Not asked: it is the server | Always remote |
| Use gRPC? | `GrpcRemoteProxy`, otherwise `WebApiRemoteProxy` | `GrpcRemoteProxy`, otherwise `WebApiRemoteProxy` | Not asked | `GrpcRemoteProxy`, otherwise `WebApiRemoteProxy` |
| Use fakes? (repositories; `FAKES` builds only) | `FakeRepository` | No repositories | `FakeRepository` | No repositories |
| Repository Cache Enabled? | `RepositoryCacheProxy` | No repositories | `RepositoryCacheProxy` | No repositories |
| In-process database? | Encrypted local SQLite | No repositories | A server database: SQL Server, PostgreSQL, MySQL or MariaDB | No repositories |
| ORM? | EF Core (the reference), NHibernate or linq2db | No repositories | EF Core (the reference), NHibernate or linq2db | No repositories |
| Audit library? | AuditTrail in `SinglePass` (the reference), another library, or none | No repositories | AuditTrail in `Automatic` (the reference), another library, or none | No repositories |

The ORM and the audit library are chosen once for the app, not switched per build, and the client and
the server may choose differently; [ORM and audit choices](orm-and-audit-choices.md) covers the
alternatives. Page 8 of the diagram doesn't draw these two rows yet.

"Cache Enabled?" only adds or leaves out the proxy. Where the cache keeps its entries is a separate
registration in each host: `AddHybridCache()` alone for memory only, plus a distributed cache such as
Redis when the host runs more than one instance (see [Caching](caching.md#one-proxy-of-each-kind)).

An aggregate with named queries registers its own thin subclasses, for example
`OrderRepositoryCacheProxy` and `FakeOrderRepository`, which add the named queries of `IOrderRepository`
to the generic `RepositoryCacheProxy` and `FakeRepository` (see [Level 4](c4.md#level-4-code-the-order-slice)).

"Use fakes?" also registers `FakeAuthenticationClient`, `FakeCurrentUser` and
`FakeAccessTokenProvider` in place of the real authentication components (see
[What is not an `IService`](legend.md#what-is-not-an-iservice)).

## Fakes

Fakes exist so that a developer can build and test the UI with nothing else running (no database, no
server), and so that testers can try use cases with data that may not exist in a real database. They
also replace the signed-in user, so they must never reach production
([#130](https://github.com/Chris-Wolfgang/n-tier-architecture/issues/130) A10):

1. **A `FAKES` build symbol,** defined for every configuration except Release, in
   `Directory.Build.props`:

   ```xml
   <PropertyGroup Condition="'$(Configuration)' != 'Release'">
     <DefineConstants>$(DefineConstants);FAKES</DefineConstants>
   </PropertyGroup>
   ```

   Debug has it, and so does a `Test` build configuration for a QA server; the production Release
   build doesn't. It is a separate symbol rather than `DEBUG`, so a QA server can run fakes without
   debug settings.
2. **The fakes live in their own project,** `App.Fakes`, referenced under the same condition, so a
   Release build doesn't contain the fake classes at all:

   ```xml
   <ProjectReference Include="..\App.Fakes\App.Fakes.csproj" Condition="'$(Configuration)' != 'Release'" />
   ```

3. **Configuration switches them on,** in the composition root only:

   ```csharp
   #if FAKES
   if (configuration.GetValue<bool>("UseFakes"))
   {
       services.AddScoped<IService, FakeService>();
       // FakeRepository, FakeCurrentUser, FakeAccessTokenProvider, …
       logger.LogWarning("FAKES ON: fake services and a fake user are registered");
       return;
   }
   #endif
   ```

   For UI work, a Debug build with `UseFakes: true` in `appsettings.Development.json` or the launch
   profile. For testing specific data, a `Test` build with `UseFakes` on and fake repositories seeded
   for the scenario.
4. **Fakes are visible when they are on:** the warning at startup and a banner in the UI.
5. **A CI check fails if the Release output contains `App.Fakes.dll`.**
6. **Automated tests** keep registering the fakes they need directly.

Rejected: a plain configuration flag (the fakes would ship, and one wrong setting turns them on), and
`#if DEBUG` alone (a QA server running a Release-like build couldn't use fakes, and the classes would
still ship).

## What each host ends up with

This is the object chain view: what a caller gets when it resolves `IService` or a repository
interface, for each combination of the choices above. Page 9 of the diagram draws it
([SVG export](../diagrams/n-tier%20Model%20Object%20Diagram%20-%20Object%20chains.svg)), one stack
per setting in a column per host, and links to page 8 and back. Each chain below is listed outermost
first; each class calls the next.

### `IService`

| Host | Setting | Chain |
|---|---|---|
| Client Application | Fakes | `FakeService` |
| | Local, cache off | `AuthorizationProxy` → `ValidationProxy` → `Service` |
| | Local, cache on | `AuthorizationProxy` → `ValidationProxy` → `ServiceCacheProxy` → `Service` |
| | Remote, cache off | `GrpcRemoteProxy` or `WebApiRemoteProxy` → the Web Service |
| | Remote, cache on | `ServiceCacheProxy` → `GrpcRemoteProxy` or `WebApiRemoteProxy` → the Web Service |
| Web UI, Console ETL | Fakes | `FakeService` |
| | Cache off | `GrpcRemoteProxy` or `WebApiRemoteProxy` → the Web Service |
| | Cache on | `ServiceCacheProxy` → `GrpcRemoteProxy` or `WebApiRemoteProxy` → the Web Service |
| Web Service | Fakes | `FakeService` |
| | Cache off | `AuthorizationProxy` → `ValidationProxy` → `IdempotencyProxy` → `Service` |
| | Cache on | `AuthorizationProxy` → `ValidationProxy` → `IdempotencyProxy` → `ServiceCacheProxy` → `Service` |

- **A remote chain stops at the proxy.** The call crosses the wire (`«gRPC»` or `«HTTPS / REST»`), and
  the Web Service then runs its own chain from the Web Service rows. "Use gRPC?" picks which proxy.
- **The cache always sits inside authorization and validation** when both are in the chain (see
  [Validation](errors.md#validation)), so a cached result never skips either.

### Repositories

| Host | Setting | Chain |
|---|---|---|
| Client Application | Fakes | `FakeRepository` |
| | Cache off | `<Aggregate>Repository` → encrypted local SQLite (its `DbContext` has `SyncOutboxInterceptor`) |
| | Cache on | `RepositoryCacheProxy` → `<Aggregate>Repository` → encrypted local SQLite (its `DbContext` has `SyncOutboxInterceptor`) |
| Web Service | Fakes | `FakeRepository` |
| | Cache off | `<Aggregate>Repository` → a server database, over `«TCP / DB protocol»` |
| | Cache on | `RepositoryCacheProxy` → `<Aggregate>Repository` → a server database, over `«TCP / DB protocol»` |
| Web UI, Console ETL | | No repositories |

- **`SyncOutboxInterceptor`** records each offline write on the client in the outbox. It is
  registered on the client's local `DbContext`, not as a repository decorator (see
  [The outbox](offline-sync.md#the-outbox)), and also as the audit library's post-write hook, which
  copies each save's audit rows into the entries
  ([AuditTrail#687](https://github.com/Chris-Wolfgang/AuditTrail/issues/687)). The hook is called by
  the audit library, so the order the interceptors are registered in doesn't matter.
- **The audit library's save mode** is set per host
  ([AuditTrail#688](https://github.com/Chris-Wolfgang/AuditTrail/issues/688)):
  - **Client Application:** `SinglePass`. Data, audit rows and outbox entries are one `SaveChanges`,
    and a column the database fills in fails at startup.
  - **Web Service:** `Automatic`. One save where no audited column is filled in by the database, two
    where one is. `ChangeSeq` and `Version` are excluded with `.NotAudited()`
    ([AuditTrail#690](https://github.com/Chris-Wolfgang/AuditTrail/issues/690)) on both hosts.
- **Pushed outbox entries are kept for 7 days by default.** The client's composition root sets the
  retention period; `SyncService` purges older Pushed entries after each sync cycle (see
  [The sync cycle](offline-sync.md#the-sync-cycle)).
- **The names are generic.** An aggregate with named queries registers its own subclasses, for
  example `OrderRepositoryCacheProxy` and `FakeOrderRepository`.

## Lifetimes per host

"Scoped" means one scope per request on a server. A desktop or mobile app has no requests, so without
a rule every scoped service would be resolved from the root and live as long as the app: the UI and
`SyncService` would share one `DbContext` (the `IUnitOfWork`), which isn't thread-safe, and a failed save
would leave tracked changes behind for the next action
([#130](https://github.com/Chris-Wolfgang/n-tier-architecture/issues/130) A6).

| Host | One scope per |
|---|---|
| Web Service, Web UI's BFF | Request (the ASP.NET Core default) |
| Desktop and mobile client | Use case: each UI action creates `IServiceScopeFactory.CreateAsyncScope()`, resolves `IService` from it, and disposes it when done |
| Blazor Server | Use case, as on the client, because its own scope lasts as long as the circuit |
| `SyncService` | Pushed outbox entry, and pull page: each is its own unit of work |
| Console ETL | Batch |

- **The chain is the same as on the server.** Inside a use case's scope, the client resolves the same
  `IService` chain and gets its own unit of work, so the push and online rules apply unchanged.
- **View models never hold a scoped service.** They get a small use-case runner that creates the scope,
  runs the call and disposes it.
- **Singletons:** caches, `IHttpClientFactory`, configuration, the outbox signal and, on the desktop
  and mobile client, `IConnectionMode` (see
  [Connection mode](remote-proxies.md#connection-mode-desktop-and-mobile)). A singleton never holds a
  scoped service.
- **Every host turns on `ValidateScopes` and `ValidateOnBuild`,** so a singleton that captures a
  scoped service fails at startup instead of misbehaving later.
- **The client's SQLite uses WAL mode and a busy timeout,** because the UI and sync now write through
  separate contexts.

Rejected: `IDbContextFactory` alone (the rest of the chain would still live as long as the app), and a
scope per window or page (it lives too long, with the same shared-context problem).

## Example: the Web Service

This example uses [Scrutor](https://github.com/khellang/Scrutor)'s `Decorate`. Each `Decorate` wraps
the registration before it, so the last one is the outermost:

```csharp
services.AddSingleton<IIdGenerator, SqlServerIdGenerator>(); // the stamp's server database
services.AddHybridCache();
if (scaledOut)
{
    services.AddStackExchangeRedisCache(o => o.Configuration = redisConnectionString);
}

services.AddScoped<IService, Service>();
if (cacheEnabled)
{
    services.Decorate<IService, ServiceCacheProxy>();
}
services.Decorate<IService, IdempotencyProxy>();
services.Decorate<IService, ValidationProxy>();
services.Decorate<IService, AuthorizationProxy>();
```

A caller resolving `IService` gets `AuthorizationProxy` → `ValidationProxy` → `IdempotencyProxy` →
`ServiceCacheProxy` → `Service`, the order explained in [Validation](errors.md#validation) and
[Idempotency keys](remote-proxies.md#idempotency-keys). With the cache off, the
`ServiceCacheProxy` link is simply missing. `cacheEnabled` and `scaledOut` come from configuration
and are read here, once.

**The ID generator follows the stamp's server database on every host that creates IDs.** The Web
Service, the Console ETL and the desktop and mobile client all register the generator for the
server's product (the SQL Server one for a SQL Server stamp, standard version 7 for the others),
even though the client stores its data in SQLite. The client's configuration names the server product
next to the Web Service address (see [Keys](data-access.md#keys);
[#131](https://github.com/Chris-Wolfgang/n-tier-architecture/issues/131) B4).

On the Web Service, `ServiceCacheProxy` and `RepositoryCacheProxy` can add a distributed cache such as
Redis as `HybridCache`'s second level, so every instance of a scaled-out host shares the same entries.
Redis is optional: a single instance keeps its cache in memory. A scaled-out Web UI host can add it
the same way. The [Containers view](c4.md#level-2-containers) draws it
dashed for that reason.

The diagram's composition-root note keeps only the rules and points here. The registration snippet it
used to carry moved to this page ([#6](https://github.com/Chris-Wolfgang/n-tier-architecture/issues/6)):
the diagram holds no code.
