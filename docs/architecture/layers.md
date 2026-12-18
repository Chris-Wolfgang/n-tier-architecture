# Layers and dependency direction

[Back to the index](README.md)

The design uses dependency inversion, with the abstractions split by level and **one project per
reusable piece**, so each host references only what it wires up
([#131](https://github.com/Chris-Wolfgang/n-tier-architecture/issues/131) B5). The diagram shows the
runtime call flow; this page shows the compile-time references, which the diagram does not.

```mermaid
flowchart BT
    Domain["Domain<br/>entities, no dependencies"]
    Abs["App.Abstractions<br/>SearchFilter, SortBy, Slice, NumberedSlice,<br/>Version, ICurrentUser"]
    SvcAbs["App.Service.Abstractions<br/>IService, ServiceResult, ErrorCode"]
    RepoAbs["App.Repository.Abstractions<br/>repository interfaces, IUnitOfWork,<br/>ConcurrencyConflictException, IIdGenerator"]
    EdgeAbs["App.Authentication.Abstractions<br/>App.Connectivity.Abstractions"]
    Rules["App.Validation.Rules<br/>validators, shared with UIs"]
    Service["App.Service<br/>business logic"]
    SvcProxies["App.Service.Proxies.*<br/>Authorization, Validation,<br/>Idempotency, Cache"]
    Remote["App.Service.Proxies.Grpc / .WebApi<br/>remote proxies"]
    RepoProxies["App.Repository.Proxies.Cache"]
    Sync["App.Sync<br/>outbox interceptor, SyncService"]
    DAL["Infrastructure.*<br/>EF, Dapper, Cosmos, Mongo, CouchDB"]
    Fakes["App.Fakes<br/>non-Release builds only"]
    Contracts["Contracts<br/>DTOs and .proto files"]
    Hosts["Hosts<br/>Web API, gRPC host, BFF, Desktop / mobile, ETL"]

    SvcAbs --> Abs
    SvcAbs --> Domain
    RepoAbs --> Abs
    RepoAbs --> Domain
    Rules --> SvcAbs
    Service --> SvcAbs
    Service --> RepoAbs
    SvcProxies --> SvcAbs
    SvcProxies --> Rules
    Remote --> SvcAbs
    Remote --> EdgeAbs
    Remote --> Contracts
    RepoProxies --> RepoAbs
    Sync --> RepoAbs
    Sync --> EdgeAbs
    Sync --> Contracts
    DAL --> RepoAbs
    Fakes --> SvcAbs
    Fakes --> RepoAbs
    Fakes --> EdgeAbs
    Hosts --> Service
    Hosts --> SvcProxies
    Hosts --> Remote
    Hosts --> RepoProxies
    Hosts --> Sync
    Hosts --> DAL
    Hosts --> Fakes
```

An arrow means "references". Hosts reference only what they wire up; for example the ETL host
references `App.Service.Abstractions`, `App.Service.Proxies.Cache` and one of the remote proxy
projects, but not `App.Service`, any repository project or `Infrastructure.*`.

## The projects

| Decorates or implements | Projects |
|---|---|
| `IService` | `App.Service.Proxies.Authorization`, `App.Service.Proxies.Validation`, `App.Service.Proxies.Idempotency`, `App.Service.Proxies.Cache` |
| `IService` over the wire | `App.Service.Proxies.Grpc`, `App.Service.Proxies.WebApi` |
| repositories | `App.Repository.Proxies.Cache` |
| business logic | `App.Service` |
| validators (shared with UIs) | `App.Validation.Rules` |
| offline sync (client) | `App.Sync`: the outbox interceptor, `IOutbox`, `SyncService` (see [Offline sync](offline-sync.md)) |
| fakes | `App.Fakes`, referenced only by non-Release builds (see [Fakes](composition-root.md#fakes)) |

Class names stay as on the diagrams (`ServiceCacheProxy`, `RepositoryCacheProxy`, `GrpcRemoteProxy`,
…). Each project is named by the interface it decorates or implements, so a host that needs one
piece doesn't pull in the others.

## The abstractions

| Project | Holds | Referenced by |
|---|---|---|
| `App.Abstractions` (shared vocabulary) | `SearchFilter`, `SortBy`, `Slice<T>`, `NumberedSlice<T>`, `Version`, `ICurrentUser` | the projects below |
| `App.Service.Abstractions` | `IService`, `ServiceResult` / `ServiceResult<T>`, `ErrorCode` | `App.Service`, every `App.Service.Proxies.*`, the UIs, the ETL |
| `App.Repository.Abstractions` | the repository interfaces (`IReadOnlyRepository`, `ISearchableRepository`, `IWriteOnlyRepository`, `IDeletedItemsRepository`, the document repository interfaces), `IUnitOfWork`, `ConcurrencyConflictException`, `IIdGenerator` | `App.Service`, `Infrastructure.*`, `App.Repository.Proxies.Cache`, `App.Sync` |
| `App.Authentication.Abstractions` | `IAuthenticationClient`, `IAccessTokenProvider` | client and Web UI hosts, the remote proxies |
| `App.Connectivity.Abstractions` | `IConnectionMode` (see [Connection mode](remote-proxies.md#connection-mode-desktop-and-mobile)) | client hosts, the remote proxies (the offline gate), `App.Sync` |

## Rules

1. **The service interfaces live in `App.Service.Abstractions`, not in `App.Service`.** Clients without
   business logic (ETL, BFF, web UIs) need `IService` for the remote proxies. If it lived in
   `App.Service`, they would have to reference the business logic too, which would break "the ETL has
   no BLL" at the package level.
2. **The repository interfaces live in `App.Repository.Abstractions`,** which the Web UI and the
   Console ETL never reference. They must never touch a database, and with the split the compiler
   enforces it: they can't even see a repository interface.
3. **The business logic and the data access never reference each other.** Both reference the
   repository abstractions. Repository code can't call business logic, and `App.Service` compiles
   without EF, Dapper or any database package, so the compiler enforces "no direct database access
   from the BLL". `App.Service` is the only project that references both the service and the
   repository level.
4. **Shared types sit at the lowest level that uses them:** `SearchFilter` and `SortBy` are used by
   both service methods and repositories, so they are in `App.Abstractions`; `ICurrentUser` is used by
   authorization (service level) and audit stamping (data level), so it is there too.
   `ConcurrencyConflictException` sits with the repositories that throw it; the service catches it.
5. **Proxy projects reference abstractions only, never `App.Service`,** so the same proxy can wrap a
   local service, a remote proxy or a fake.
6. **`Contracts` never references `Domain`.** Domain entities never cross the wire; the remote proxies
   and the API hosts map between contracts and entities, and contracts are versioned on their own.
7. **Hosts are the composition roots.** They are the only projects that reference everything they
   wire together.
8. **The desktop and mobile host references the most,** because it has its own business logic and data
   access for offline use.

Precedents for the pattern: `Microsoft.Extensions.Logging.Abstractions`,
`Microsoft.Extensions.Caching.Abstractions` and `Wolfgang.Etl.Abstractions`.
