# Overview

[Back to the index](README.md)

## The deliverables

The diagram has four containers. Each one is a separate deliverable, built and deployed on its own.

| Container | What it is | Has its own BLL and DAL? |
|---|---|---|
| Client Application | Desktop and mobile app: WPF, WinUI 3, Windows Forms, MAUI, or Blazor Hybrid hosted in WPF, Windows Forms or MAUI | Yes, so it can work offline against SQLite |
| Web UI | Server-rendered: MVC, Razor or Blazor Server. Browser-run: Blazor WebAssembly or React, through the Web UI's BFF host | No. It calls the Web Service. |
| Web Service | The backend: Minimal API, Controller API or gRPC host | Yes. This is the only tier that touches the server databases. |
| Console ETL | Batch loads | No. It always calls the Web Service, so the server's business rules and authorization apply to every load. |

Above the Web UI, a dashed, pale-rose **Browser** region holds Blazor WebAssembly and React. It marks where that
code runs, not a fifth deliverable: the files are built and shipped with the Web UI, and its host
serves them. The blue wires from the Browser region into the BFF are the only calls that cross from
the user's machine into the Web UI.

## Browser-run UIs go through a BFF

Blazor WebAssembly and React run in the browser, so they reach the Web Service through the Web UI's
backend-for-frontend (BFF) host. The BFF is not a separate deployable: its endpoints run in the Web UI
host, which also serves the Blazor WebAssembly or React files, so one installation holds the OIDC
client secret. (A variant serves the React files from static hosting or a CDN and runs the BFF as its
own service behind a reverse proxy on the same origin; the diagram shows the default.) The browser calls UI-shaped JSON endpoints on the BFF, same origin as the
page, over HTTPS with an HttpOnly, SameSite cookie. Each endpoint calls `IService` through the same client
chain the server-rendered UIs use, ending at `GrpcRemoteProxy` or `WebApiRemoteProxy` with the bearer
token. The BFF is the OIDC confidential client and keeps the access and refresh tokens server-side, so no
token reaches the browser. This is also why gRPC works for browser clients without gRPC-Web. Live updates
to the browser use SignalR or Server-Sent Events from the BFF; when the BFF needs a server stream, it
consumes gRPC server streaming from the Web Service and relays it.

## The swap rule

Every box that implements `IService` (light blue, **S1** marker) can be replaced by any other box
that implements it:

- `Service`: the real business logic;
- `AuthorizationProxy`, `ValidationProxy` and `ServiceCacheProxy`: decorators around `Service`, in
  that order from the outside in. `ValidationProxy` runs the FluentValidation validators for the
  request and short-circuits with a `ServiceResult` Validation error and its field errors.
  `ServiceCacheProxy` is optional. The desktop and mobile client's local chain uses the same order,
  with or without the cache; an online-only client puts the cache around the remote proxy instead;
- `IdempotencyProxy`: on the Web Service only, between `ValidationProxy` and the cache. It records
  each write's idempotency key in the write's own transaction;
- `GrpcRemoteProxy` and `WebApiRemoteProxy`: call the Web Service across the wire. Their resilience
  (timeout, retry, circuit breaker) is configured in the HttpClient pipeline, not added as another
  `IService` decorator, and every write carries an idempotency key so a retried write is applied once;
- `FakeService`: canned data for tests and UI work.

Repositories follow the same rule (orange, **RR / SR / WR** markers): any implementation with the same
markers can replace another, for example `EFRepository`, `DapperRepository`, `RepositoryCacheProxy`
or `FakeRepository`.

The caller never knows which implementation it has. A UI that calls `IService` works the same whether
the call stays in process, goes through a cache, or crosses the wire.

## The choices are made once, at startup

The DI choice boxes on the diagram ("Use fakes?", "Cache Enabled?", "Online-only service?", "Use gRPC?") are not
runtime `if` statements. Each one is answered once, in the host's composition root (`Program.cs` or
the host builder), by registering a different implementation in DI. Production code never asks about
the environment. [Composition root and DI choices](composition-root.md) lists the choice for each
host.

## Storage is chosen per aggregate

Each aggregate has its own repository and store, for example a cart in a document database and an
order in a relational one. The storage model is chosen at design time and stays fixed:

- **Relational** (SQL Server, PostgreSQL, MySQL, MariaDB, SQLite): EF, with Dapper as a later option
  for reads only. The design works on
  any of them, and an app uses the best features of the one it runs on. A line-of-business app runs on
  its company's database, so being able to switch product is not a goal; a vendor that supports several
  databases decides which ones, and which features to hide behind interfaces.
- **Document** (Cosmos DB, MongoDB, CouchDB): switching product means rewriting the repository.
