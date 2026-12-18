# Remote proxies, resilience, and authentication

[Back to the index](README.md)

`GrpcRemoteProxy` and `WebApiRemoteProxy` implement `IService` by calling the Web Service across the
wire. The desktop and mobile client (when it is online-only), the Web UI and the Console ETL use them. A caller
can't tell them from the in-process chain (see the swap rule in the [Overview](overview.md)).

## Contracts and mapping

Domain entities never cross the wire. Each side maps between its domain types and the wire contracts:

- **`GrpcRemoteProxy`** maps proto messages to and from domain entities, through the generated client
  and a mapper.
- **`WebApiRemoteProxy`** maps JSON DTOs to and from domain entities.
- **The Web Service hosts** (Controller API, Minimal API, gRPC host) map in the other direction.
- **The contracts are versioned on their own.** They live in the `Contracts` project, which does not
  reference `Domain` (see [Layers](layers.md)).

Errors are mapped the same way: the proxies turn a ProblemDetails response or a gRPC status back into
a `ServiceResult` failure with the same `ErrorCode` and the server's trace ID (see
[Errors on the wire](errors.md#errors-on-the-wire)).

## Resilience

Resilience is set up in each proxy's client pipeline, not added as another `IService` decorator. Each
proxy has **exactly one retry owner**, because two retry layers multiply the attempts.

- **`WebApiRemoteProxy`: the standard HTTP resilience handler.** `AddStandardResilienceHandler()` from
  `Microsoft.Extensions.Http.Resilience` gives a total timeout, a per-attempt timeout, retries with
  exponential backoff and jitter (honouring `Retry-After` on 429), and a circuit breaker. It judges
  each attempt by its HTTP status, which is right for a web API.
- **`GrpcRemoteProxy`: gRPC-aware policies, not the HTTP handler.** A gRPC failure such as
  `Unavailable` usually arrives as HTTP 200 with the error in the `grpc-status` trailer, so the HTTP
  handler sees a success: it would neither retry it nor count it toward the circuit breaker (see
  [dotnet/extensions#4923](https://github.com/dotnet/extensions/issues/4923)). The gRPC client's own
  retry policy (`RetryPolicy` in the channel's service config, retrying `Unavailable`) is the retry
  owner instead, and no HTTP retry handler is added to its `HttpClient`. The circuit breaker is a
  client interceptor that counts failed gRPC status codes (`Unavailable`, `DeadlineExceeded`).
- **Only what is safe to repeat is retried.** Reads are always safe. Every write carries an
  **idempotency key**, unique per operation and sent as a header or gRPC metadata, so a retried write
  is applied once (see [Idempotency keys](#idempotency-keys)). gRPC sends every call as an HTTP POST,
  so it is the key, not the HTTP method, that makes a call safe to retry. The offline-sync outbox uses
  the same keys.
- **`IService` has no streaming members.** A large read across the wire, such as an ETL export, is a
  loop over cursor slices (see [Paging](data-access.md#paging)). Each slice is its own call with its
  own `ServiceResult` and retries, and a failed slice is retried from its own cursor, so nothing is
  lost or delivered twice. The slice cap is configurable per client role: small for screens, larger
  (for example 1,000) for batch callers such as the ETL
  ([#131](https://github.com/Chris-Wolfgang/n-tier-architecture/issues/131) B6). Where streams do
  exist (the repositories' `IAsyncEnumerable` members inside the server, and the gRPC retry policy),
  a call is retried only before the first item, because a retry after that would deliver items twice.
- **If a very large export is ever measured to be too slow as slices,** add a separate export
  contract, for example `IExportService.ExportOrdersAsync(filter, sinceCursor)`, exposed on gRPC to
  the batch role only. It has its own rule: it may throw partway through, and the caller resumes from
  the last cursor it received. It stays out of the `IService` chain and its decorators.
- **Cancellation and deadlines are separate.** A `CancellationToken` only signals "stop"; it carries
  no time budget the proxy can read. So the proxies do both:
  - **Cancellation propagates.** The caller's token is passed to the gRPC call and to `SendAsync`, so
    an abandoned call is cancelled on the wire, and the server stops through
    `ServerCallContext.CancellationToken` or `HttpContext.RequestAborted`.
  - **The time budget is set explicitly.** `GrpcRemoteProxy` sets a `deadline` on every call, which
    is sent to the server and reaches it as `ServerCallContext.Deadline`. `WebApiRemoteProxy` relies
    on the resilience handler's total timeout. The budgets come from configuration per operation.
    When the Web Service calls on to another gRPC service, it passes its own deadline and
    cancellation on (`EnableCallContextPropagation()`), so the budget shrinks along the chain
    instead of restarting.
- **A failure that retries can't fix**, such as a timeout or an open circuit, comes back to the caller
  as a `ServiceResult` failure, not an exception. On desktop and mobile, an open circuit also puts the
  client's connection mode into Offline (see [Connection mode](#connection-mode-desktop-and-mobile)).
  Which layer maps it to `ErrorCode.Unavailable` is still open (see
  [Not decided yet](errors.md#not-decided-yet)).

Data access has its own retries: EF Core uses its execution strategy (`EnableRetryOnFailure`) for
transient database errors, and the whole commit runs inside the strategy, so a retry never replays
half a unit (see [The unit of work](data-access.md#the-unit-of-work)). Dapper, which only reads, retries
each query through a resilience pipeline around the connection and command.

### Idempotency keys

The Web Service records each key **in the same transaction as the write**, so "the key is recorded"
always means "the write committed"
([#130](https://github.com/Chris-Wolfgang/n-tier-architecture/issues/130) A4):

1. **`IdempotencyProxy` owns them.** It is an `IService` decorator on the Web Service, between
   `ValidationProxy` and `Service`, so a request that fails validation is never recorded, and a retry
   is validated again. Clients' local chains don't have it, because nothing local crosses a network.
2. **The key row commits with the data.** The proxy adds an `IdempotencyKey(UserId, Key, RequestHash,
   CreatedAt)` row to the scoped unit of work and calls `Service`; the service's own
   `SaveChangesAsync` commits the row with the write. If the service fails (a business rule, a
   transient error, a rollback), the key row goes with it, so only writes that happened are recorded.
3. **The outcome is stored after the commit,** in a small second write that is allowed to be lost. A
   repeat that finds the key:
   - returns the stored outcome;
   - with no stored outcome, returns success built from the current state, because the write is known
     to have committed;
   - with a different request hash, returns `Validation` ("idempotency key reused for a different
     request").
4. **A duplicate still in flight** hits the unique constraint at commit. It gets `Unavailable` with
   retry-after, so the client retries and then finds the key.
5. **Keys are unique per user** (`UserId`, `Key`), so a key can't be replayed under another identity.
6. **Keys are kept at least as long as the longest supported offline period,** because a device can
   lose a reply and stay offline for weeks. A purge job deletes older keys. The exact period is set
   with the example application
   ([#24](https://github.com/Chris-Wolfgang/n-tier-architecture/issues/24)).
7. **A conflict resolution resend is a new entry with a new key** (see
   [Conflicts](offline-sync.md#conflicts)); the old key would only replay the rejection.
8. **The Console ETL derives its keys** from a hash of the job, the source record's ID and the source
   record's version. A duplicate run is a no-op, and a real change at the source still applies.
9. **Document stores have no unit of work,** so there the recent keys are kept in the aggregate's own
   document and written atomically with it. This is to be confirmed per product in
   [#24](https://github.com/Chris-Wolfgang/n-tier-architecture/issues/24).

Rejected: host middleware that records keys (it sits outside the unit of work, so it can't commit
with the write), and storing transient failures (a repeat must try those again).

## Connection mode (desktop and mobile)

The desktop and mobile client works offline. Its DI choices don't change at runtime: an
offline-capable service always runs the local chain, and an online-only service always gets a remote
proxy (see [The choices per host](composition-root.md#the-choices-per-host)). What changes is whether
the device may talk to the server right now
([#131](https://github.com/Chris-Wolfgang/n-tier-architecture/issues/131) B1). A client singleton,
`IConnectionMode`, holds:

- **The user's setting:** Automatic (the default), Online or Offline, set from a toggle in the UI. A
  forced setting is kept across restarts.
- **The effective state:** Online or Offline, with the reason (the user, no network, or the server
  can't be reached).

How it behaves:

- **Automatic detection.** The state goes Offline when the OS reports no network (MAUI
  `Connectivity`, Windows `NetworkChange`) or when the remote calls' circuit breaker opens. It goes
  back Online only when a health call (`GET /health`) succeeds; that call runs when the OS reports the
  network is back, and on a backoff timer while offline. The OS event alone never declares Online,
  because a network with no route to the server (a hotel Wi-Fi sign-in page) looks the same.
- **Forced Online** ignores detection: calls are always tried, and failures come back as errors
  instead of changing the mode. **Forced Offline** makes no network calls at all.
- **While Offline,** a gate in the remote call path makes online-only calls fail at once with
  `ErrorCode.Unavailable`, without touching the network. The UI shows a banner and disables the
  screens that need the server. Offline-capable services don't notice: they read and write the local
  database, and their writes queue in the outbox. Sync doesn't run.
- **Offline to Online,** from the toggle or from detection, starts a sync: the outbox is pushed first,
  then changes are pulled (see [Offline sync](offline-sync.md)).

## Trace IDs

`HttpClient`, and so gRPC, sends a W3C `traceparent` header only when the caller has a current
`Activity`. Then the Web Service continues that trace, and both sides log the same trace ID. A client
without OpenTelemetry often has no current activity, so the server would start a new trace with a
different ID.

- **Each remote proxy starts an `Activity` for the call when none is current,** so a `traceparent` is
  always sent. It uses `new Activity(…).Start()`, not `ActivitySource.StartActivity`, because the
  latter returns null when no listener is registered, which is exactly the case without OpenTelemetry.
  It sets `ActivityTraceFlags.Recorded`, because a new activity's flag is "not sampled", and a server
  that follows its caller would then record nothing. Our own Web Service decides for itself anyway
  (see [Sampling](observability.md#sampling)).
- **Hosts that run OpenTelemetry** already have a current activity, so nothing changes for them.
- **The server's ID still wins.** On a failure the proxy copies the `traceId` from the response into
  `ServiceResult.TraceId`, so the ID is right even when a server ignores `traceparent`. When the
  server never answered, the proxy uses its own activity's trace ID (see
  [`ServiceResult`](errors.md#serviceresult)).

## Authentication by client type

Every client ends up sending a bearer token to the Web Service. JWT bearer middleware in the Web
Service host validates it before `AuthorizationProxy` runs. How each client gets that token differs:

| Client | How it signs in | Where the tokens live |
|---|---|---|
| Browser-run UIs (Blazor WebAssembly, React) | Through the Web UI host's BFF, which is an OIDC confidential client | On the server, in the BFF. The browser gets an HttpOnly, SameSite cookie, and state-changing calls carry an anti-forgery header. |
| Server-rendered UIs (MVC, Razor, Blazor Server) | OIDC confidential client | On the server. The browser gets a cookie. |
| Desktop and mobile (WPF, WinUI 3, Windows Forms, MAUI, Blazor Hybrid) | The system browser with PKCE, as a native app | The OS secure store. A cached sign-in works offline. |
| Console ETL | A service account with client credentials | Its secret is in a vault, or a managed identity replaces it. |

Because no token reaches the browser, a script injected into the page can't steal one. The BFF
refreshes the tokens, and it forwards calls to the Web Service with the bearer token, so gRPC works
for browser clients without gRPC-Web (see
[Browser-run UIs go through a BFF](overview.md#browser-run-uis-go-through-a-bff)).

The shared interfaces are `IAuthenticationClient` (sign in and out), `IAccessTokenProvider` (gives the
remote proxies' `BearerTokenHandler` the access token, refreshing on a 401) and `ICurrentUser` (gives
`AuthorizationProxy` the signed-in user). The Console ETL implements only `IAccessTokenProvider`. See
[What is not an `IService`](legend.md#what-is-not-an-iservice).

## Sign-in sequences

One sequence per row of the table above. Each one ends with the same check on the Web Service: JWT
bearer middleware validates the token before `AuthorizationProxy` runs.

### Desktop and mobile

The app signs in through the system browser with PKCE, keeps the tokens in the OS secure store, and
refreshes the access token when the Web Service answers 401.

```mermaid
sequenceDiagram
    actor U as User
    participant AC as IAuthenticationClient
    participant SB as System browser
    participant IdP as Identity provider
    participant ST as OS secure store
    participant RP as Remote proxy + BearerTokenHandler
    participant TP as IAccessTokenProvider
    participant WS as Web Service
    U->>AC: Sign in
    AC->>SB: open the authorize URL (PKCE code challenge)
    SB->>IdP: user signs in
    IdP-->>AC: redirect back to the app with an authorization code
    AC->>IdP: exchange the code + code verifier
    IdP-->>AC: access, refresh and ID tokens
    AC->>ST: save the tokens
    Note over U,ST: ICurrentUser reads the user from the token's claims
    RP->>TP: get the access token
    TP->>ST: read
    RP->>WS: call with Bearer token
    alt token valid
        WS-->>RP: response
    else 401: access token expired
        RP->>TP: refresh
        TP->>IdP: refresh token grant
        IdP-->>TP: new tokens
        TP->>ST: save
        RP->>WS: retry once with the new token
        WS-->>RP: response
    end
```

- **Offline:** a cached sign-in from the secure store lets the app start and run the local chain. The
  token is refreshed on reconnect, before the outbox is pushed (see
  [Sign-in and more than one user](offline-sync.md#sign-in-and-more-than-one-user)).
- **An expired or revoked refresh token** means signing in again. Nothing in the outbox is lost.

### Browser-run UIs through the BFF

Blazor WebAssembly and React never hold a token. The BFF in the Web UI host is the OIDC confidential
client, keeps the tokens server-side, and gives the browser a cookie (see
[Browser-run UIs go through a BFF](overview.md#browser-run-uis-go-through-a-bff)).

```mermaid
sequenceDiagram
    actor U as User
    participant B as Browser UI
    participant BFF as BFF (Web UI host)
    participant IdP as Identity provider
    participant RP as Remote proxy + BearerTokenHandler
    participant WS as Web Service
    U->>B: Sign in
    B->>BFF: GET login
    BFF-->>B: redirect to the identity provider
    B->>IdP: user signs in
    IdP-->>B: redirect to the BFF callback with a code
    B->>BFF: callback with the code
    BFF->>IdP: exchange the code (client secret + PKCE)
    IdP-->>BFF: access, refresh and ID tokens, kept server-side
    BFF-->>B: HttpOnly, SameSite session cookie
    B->>BFF: UI-shaped JSON call + cookie (+ anti-forgery header if it changes state)
    BFF->>RP: IService call through the client chain
    RP->>WS: call with Bearer token
    alt token valid
        WS-->>RP: response
    else 401: access token expired
        RP->>IdP: refresh token grant (through IAccessTokenProvider)
        IdP-->>RP: new tokens, kept server-side
        RP->>WS: retry once with the new token
        WS-->>RP: response
    end
    RP-->>BFF: ServiceResult
    BFF-->>B: JSON
```

No token reaches the browser, so a script injected into the page can't steal one.

### Server-rendered UIs

MVC, Razor Pages and Blazor Server sign in the same way as the BFF, but the page itself runs on the
server, so there is no browser app and no JSON hop.

```mermaid
sequenceDiagram
    actor U as User
    participant B as Browser
    participant WH as Web UI host (MVC, Razor, Blazor Server)
    participant IdP as Identity provider
    participant RP as Remote proxy + BearerTokenHandler
    participant WS as Web Service
    U->>B: open a page
    B->>WH: GET page (no cookie yet)
    WH-->>B: redirect to the identity provider
    B->>IdP: user signs in
    IdP-->>B: redirect to the host's callback with a code
    B->>WH: callback with the code
    WH->>IdP: exchange the code (client secret + PKCE)
    IdP-->>WH: access, refresh and ID tokens, kept server-side
    WH-->>B: session cookie + the page
    B->>WH: next request + cookie
    WH->>RP: IService call from the page handler
    RP->>WS: call with Bearer token (refreshed on a 401, as above)
    WS-->>RP: response
    RP-->>WH: ServiceResult
    WH-->>B: rendered HTML
```

### Console ETL

The ETL has no user. It gets a token for its service account with client credentials, and asks again
when the token expires: client credentials issue no refresh token.

```mermaid
sequenceDiagram
    participant ETL as Console ETL
    participant TP as IAccessTokenProvider
    participant V as Vault or managed identity
    participant IdP as Identity provider
    participant RP as Remote proxy + BearerTokenHandler
    participant WS as Web Service
    ETL->>TP: first call needs a token
    TP->>V: client secret (or a managed identity token)
    TP->>IdP: client credentials grant
    IdP-->>TP: access token, no refresh token
    loop each batch
        ETL->>RP: IService call
        RP->>TP: get the access token
        alt token expired or 401
            TP->>IdP: client credentials grant again
            IdP-->>TP: new access token
        end
        RP->>WS: call with Bearer token
        WS-->>RP: response
        RP-->>ETL: ServiceResult
    end
```
