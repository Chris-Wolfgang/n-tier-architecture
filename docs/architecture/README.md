# n-tier reference design

This folder explains the n-tier reference diagram,
[`docs/diagrams/n-tier Model Object Diagram.vsdx`](../diagrams/n-tier%20Model%20Object%20Diagram.vsdx)
([SVG export](../diagrams/n-tier%20Model%20Object%20Diagram.svg)). Page 2 of the file holds the repository
catalog ([SVG export](../diagrams/n-tier%20Model%20Object%20Diagram%20-%20Repository%20catalog.svg)): which
repository implementations exist and which databases each one talks to. On page 1, each
`<Aggregate>Repository` points to it with an off-page reference. Page 3 draws offline sync as a numbered
loop ([SVG export](../diagrams/n-tier%20Model%20Object%20Diagram%20-%20Offline%20sync.svg)), reached
from `SyncService` on page 1. Page 4 is the C4 system context
([SVG export](../diagrams/n-tier%20Model%20Object%20Diagram%20-%20System%20context.svg)) and page 5 the C4
containers ([SVG export](../diagrams/n-tier%20Model%20Object%20Diagram%20-%20Containers.svg)), page 6
the Web Service's components ([SVG export](../diagrams/n-tier%20Model%20Object%20Diagram%20-%20Components.svg)), page 7
the code for the Order slice ([SVG export](../diagrams/n-tier%20Model%20Object%20Diagram%20-%20Code.svg)), and page 8
the composition root ([SVG export](../diagrams/n-tier%20Model%20Object%20Diagram%20-%20Composition%20root.svg)); the C4 pages
are introduced in [C4 views](c4.md). Page 9 draws the object chains, one stack per host and setting
([SVG export](../diagrams/n-tier%20Model%20Object%20Diagram%20-%20Object%20chains.svg)). Clicking an off-page reference jumps to the other page only inside Visio,
not in the SVGs. The diagram shows *what* the parts
are and how they connect; these pages hold the rules and the reasons behind them, so the diagram can
stay visual.

The design is a set of swappable modules: one `IService` contract with several implementations
(in-process, cached, remote over gRPC or Web API, fake), and repository contracts with several data
stores behind them. Several user interfaces and an ETL tool reuse the same modules and backend.

## Pages

Read them in this order the first time:

1. [Overview](overview.md): the deliverables on the diagram and the swap rule.
2. [Layers and dependency direction](layers.md): which project references which, and why.
3. [Legend](legend.md): what each colour, marker and line means.
4. [Views and diagram sources](views.md): the poster, the C4 views, and Visio vs Mermaid.
5. [Error handling, errors on the wire, and validation](errors.md): `ServiceResult`, `ErrorCode`, and
   where validation runs.
6. [Composition root and DI choices](composition-root.md): what each DI choice box registers, per host.
7. [Remote proxies, resilience, and authentication](remote-proxies.md): mapping to the wire, retries
   and idempotency keys, and how each client signs in.
8. [Keys, search, paging, concurrency, soft delete, and database rights](data-access.md): the rules
   for the relational repositories and the databases behind them.
9. [Offline sync](offline-sync.md): the outbox, push and pull, conflicts, audit history, and app
   updates for the desktop and mobile client.
10. [C4 views](c4.md): the C4 pages (system context, containers, Web Service components, and the code
    for the Order slice), each with its Mermaid version.
11. [Caching](caching.md): where the cache proxies sit, the cache key, eviction, and local vs
    distributed.
12. [Observability](observability.md): OpenTelemetry, the trace ID as the correlation ID, logging
    rules, metrics, and health checks.
13. [Secrets](secrets.md): configuration only, sources per environment, who holds secrets, and the
    encrypted offline database.
14. [Deployment: scaling and tenancy](deployment.md): running more than one copy of a tier, and one
    deployment stamp per customer.
15. [ORM and audit choices](orm-and-audit-choices.md): NHibernate and linq2db in place of EF Core,
    migration tools per ORM, and audit libraries other than AuditTrail.

## When the doc and the diagram disagree

The Visio file is the source of truth for now (see [Views and diagram sources](views.md)). Some pages
describe decisions that the diagram has not been redrawn for yet; each one says so and links the
diagram issue that tracks the redraw.
