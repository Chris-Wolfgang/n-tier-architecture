# Legend

[Back to the index](README.md)

This table is the legend for the diagram. The diagram carries the same legend as a box on the right
of the page.

| Element | Meaning |
|---|---|
| Light-blue box with **S1** | Implements `IService`. Any blue can be swapped for another blue. |
| Orange box with **RR / SR / WR / DR** or **UoW** | Implements `IReadOnlyRepository` / `ISearchableRepository` / `IWriteOnlyRepository` / `IDeletedItemsRepository` (**DR**, restoring soft-deleted rows), or `IUnitOfWork` (**UoW**). Swappable for any implementation with the same markers. Repository contracts (relational, document, `IUnitOfWork`) are also orange. |
| White box, heavy border, ⚙ «worker» | Background worker: runs on its own trigger or schedule and does not implement `IService`, for example `SyncService : ISyncService`. No S1 marker. |
| White box, thin border | Plain component: a supporting component that is neither a service nor a repository, for example the authentication interfaces `IAuthenticationClient`, `IAccessTokenProvider` and `ICurrentUser`. No S1 marker. |
| Pale-blue region with a blue edge | Business Logic Layer |
| Pale-orange region with an orange edge | Data Access Layer |
| Edge weight | Three levels: a deliverable has a heavy border and a header band, a layer region (BLL, DAL) a thin coloured edge, and a component box a thin black border. |
| Container with a coloured header band and a heavy border | One deliverable, each with its own colour: Client Application (plum), Web Service (teal), Web UI (green), Console ETL (purple). The band and border use the dark shade, the fill a pale tint of it. Page 3 uses the same containers, and page 9 the same pale fills for each host's column. |
| Dashed, rose-edged, pale-rose region with a title | Where code runs, not a deliverable: the **Browser** region holds the browser-run UIs (Blazor WebAssembly, React), whose files the Web UI host serves. |
| Pale-orange panel with an orange edge | Repository catalog, on page 2: the Relational and Document repository panels. |
| Off-page reference (pentagon pointing down) | The flow continues on another page, and the label names what is on the other side: each `<Aggregate>Repository` points to the Repository catalog on page 2, and page 2's "<Aggregate>Repository (page 1)" references lead into the relational and document repositories. `SyncService` points to Offline sync on page 3, and page 3's "Overview (page 1)" leads back. Clicking one jumps to the other page in Visio only. |
| Plum group with technology icons | UI technology options for the desktop and mobile client (Windows Desktop: WPF, WinUI 3, Windows Forms, Blazor Hybrid (WPF / WinForms); Cross Platform: MAUI, Blazor Hybrid (MAUI)). The Web UI and Web Service show their options as icons inside the container. |
| Grey box | Data store |
| Yellow box | Note. Yellow is used for nothing else. |
| Dashed line, hollow triangle | Implements (UML realization), pointing at the interface |
| Solid black arrow | Calls or depends on, in process |
| Blue line labelled `«HTTPS / REST»`, `«gRPC»`, `«HTTPS / JSON»` or `«TCP / DB protocol»` | Call across the wire (`«HTTPS / JSON»`: a browser-run UI calling the BFF; `«TCP / DB protocol»`: a repository calling its database server). On page 2 the document stores are labelled with their own protocol (`«HTTPS»`, `«TCP»`, `«HTTPS / REST»`). |
| Green dashed line | Offline sync: push the outbox, then pull changes |
| Black numbered circle | A step in a numbered flow, on page 3; the key on the page explains each step |
| Rounded white box labelled "DI choice" | DI registration, decided once at startup, never per call. In Visio it links to page 8 (Composition root) |
| Key icon | Holds secrets. The Web Service host, the Web UI host (BFF) and the Console ETL hold app secrets in config or a vault. The Client Application holds no app secrets (it signs in with PKCE), but keeps the user's tokens and the local database key in the OS secure store. |
| Crossed-out key | Holds no secrets: browser clients (Blazor WebAssembly, React) never see a token. The BFF host signs in as an OIDC confidential client, keeps the tokens server-side and gives the browser an HttpOnly, SameSite cookie. |

**Rule:** colour is never the only signal. Every colour or line style also differs by a label, an icon
or a pattern, so the diagram still reads in greyscale and for colour-blind readers.

## What is not an `IService`

Two components that earlier versions of the diagram drew in blue are not `IService` implementations
([#38](https://github.com/Chris-Wolfgang/n-tier-architecture/issues/38)):

- **`SyncService`** moves data between the client's SQLite database and the server. It is a
  background worker with its own `ISyncService`. Recording offline changes is done by
  `SyncOutboxInterceptor`, an EF Core interceptor on the client's local `DbContext` (see
  [The outbox](offline-sync.md#the-outbox)).
- **`AuthenticationProxy`** is split into three plain components (`IAuthenticationClient` and `IAccessTokenProvider` in
  `App.Authentication.Abstractions`, `ICurrentUser` in `App.Abstractions`), shared by the
  desktop and mobile client and the Web UI:
  - `IAuthenticationClient` signs the user in and out;
  - `IAccessTokenProvider` gives the remote proxies' `BearerTokenHandler` the access token;
  - `ICurrentUser` gives `AuthorizationProxy` the signed-in user.

  JWT bearer middleware in the Web Service host validates the token. The Console ETL implements only
  `IAccessTokenProvider`, with client credentials. "Use fakes?", in non-Release builds only (see
  [Fakes](composition-root.md#fakes)), registers `FakeAuthenticationClient`,
  `FakeCurrentUser` and `FakeAccessTokenProvider` in their place. `AuthorizationProxy` stays blue as
  the first link of the `IService` chain.

[Offline sync](offline-sync.md) covers `SyncService` and the outbox in detail, and
[Remote proxies, resilience, and authentication](remote-proxies.md) covers signing in.
