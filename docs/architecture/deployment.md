# Deployment: scaling and tenancy

[Back to the index](README.md)

Decided in the standards review (items 17 and 12) and recorded on
[#8](https://github.com/Chris-Wolfgang/n-tier-architecture/issues/8) ("Horizontal scaling" and
"Tenancy").

## Horizontal scaling

Containers make each tier easy to run as identical copies. An orchestrator (Kubernetes, Azure Container
Apps or ECS) spreads the load across them and adds or removes copies. Docker Compose runs on one
machine and is for "download and run". The rules below apply whenever a tier runs more than one copy.

### Web hosts hold no state, except Blazor Server circuits

This covers the Web API host, the gRPC host, the BFF and the Web UI. MVC and Razor Pages are stateless
like the others; Blazor Server is the one exception
([#131](https://github.com/Chris-Wolfgang/n-tier-architecture/issues/131) B11).

- **No in-memory session state.**
- **The BFF persists its ASP.NET Data Protection keys to a shared store** (Redis, blob storage or the
  database), so a cookie issued by one instance works on all of them. Its server-side token storage is
  shared too.
- **Blazor Server keeps each user's UI state in a circuit** in that instance's memory, over a SignalR
  connection. With more than one instance:
  - it needs **session affinity** (sticky sessions), so a reconnect reaches the same instance;
  - a deploy or scale-in **drops that instance's circuits:** users reconnect to a new circuit, and UI
    state that wasn't saved is lost. Newer .NET versions can persist some circuit state across this;
    check what the version in use supports;
  - SignalR messages sent to many users need a **backplane** (Azure SignalR Service or Redis) to reach
    clients connected to other instances.
- **Graceful shutdown on SIGTERM:** stop taking new work and finish the requests in flight. The
  orchestrator uses the liveness and readiness checks (see [Observability](observability.md)).

### Caching

A local in-memory cache becomes N separate caches, and a write evicts the entry on one instance only.

- **One instance (or the desktop client):** `HybridCache` in memory only.
- **More than one instance:** add a distributed cache (for example Redis) as the shared second level
  and keep the local expiry short, because evicting an entry clears it on this instance and in the
  distributed cache, but other instances keep their local copy until it expires.

See [Caching](caching.md#hybridcache).

### gRPC

Long-lived HTTP/2 connections defeat connection-level (L4) load balancing: every request on a
connection goes to the same instance. Use a load balancer that balances individual HTTP/2 requests (L7:
Envoy, YARP, or an ingress with gRPC support), or client-side load balancing in `Grpc.Net.Client`.

### The database

- **Set the connection-pool size per instance on purpose.** Instances × pool size must stay under the
  database's connection limit.
- **The database is usually the bottleneck.** Scale it with read replicas, Cosmos throughput (RU) and
  caching, not with more containers.
- **Migrations never run when a copy starts up.** They run as a separate one-off job or an init
  container.

### The ETL host

Two copies must never run the same job. Use a queue with competing consumers, or a lease or distributed
lock. Idempotency keys derived from the job, the source record and its version (see
[Idempotency keys](remote-proxies.md#idempotency-keys)) make a duplicate run safe.

### Offline sync

A retried push may land on any instance. The outbox idempotency keys keep that safe, because the
server stores them in the database in the same transaction as the write, never only in memory (see
[Idempotency keys](remote-proxies.md#idempotency-keys)). See [Offline sync](offline-sync.md).

### Telemetry

Where every trace with an error must be kept, an OpenTelemetry Collector runs beside the hosts and
does tail sampling; with more than one Collector, a load-balancing exporter routes each trace to one
instance (see [Sampling](observability.md#sampling)). A small deployment can export straight to the
backend and keep everything.

### Autoscaling signals

- **Web hosts:** CPU or request rate.
- **ETL:** queue length, for example with KEDA.

## Tenancy

### Single-tenant code, one stamp per customer

The code is **single-tenant**. Each customer gets their own **deployment stamp**: their own database,
their own containers running the same image, and their own configuration. The code has no tenant logic:
no `ITenantContext`, no tenant ID in cache keys, and no cross-tenant tests.

**Trade-off:** this gives the strongest isolation, plus backup, data residency and scaling per
customer. The cost is that each customer pays for a full stack even when it's idle (scale-to-zero
helps), and the number of things to operate grows with the number of customers. That is why one shared
image and scripted onboarding are required.

### Adding a customer

One scripted step, with per-tenant values for Bicep, Terraform or Helm:

1. Create the database.
2. Run the migration job against it, and seed any reference data.
3. Start the containers from the same image as every other customer. Only the configuration differs:
   - the connection string and secrets (see [Secrets](secrets.md));
   - the identity-provider registration (app, realm or client);
   - the hostname or route, and its TLS certificate;
   - a Redis for the cache and the Data Protection keys;
   - a stamp ID tag on the telemetry, for a shared monitoring backend.

### Upgrades

Upgrades roll out one stamp at a time, in rings: an internal or test stamp, then a friendly customer,
then everyone else.

- **Within a stamp:** migrate the database, then swap the containers.
- **Migrations follow expand, then contract.** A release only adds. Old columns and tables are removed
  in a later release, once no running code uses them. This allows swaps without downtime and keeps
  rolling the containers back safe.
- **Desktop and offline clients update on their own schedule.** Each stamp's API supports the client
  versions still in use (API versioning), and the client's encrypted SQLite file has its own schema
  migration when the app updates (see [Offline sync](offline-sync.md)).

### Redis

- **Default: one Redis per stamp.** Keys carry no prefix, and the cache key is
  `user + method + arguments`.
- **Cost-saving alternative: one Redis shared across stamps.** Each stamp gets a prefix, in
  configuration only:
  - `AddStackExchangeRedisCache(o => o.InstanceName = "<stamp>:")`;
  - `PersistKeysToStackExchangeRedis(redis, "<stamp>:dp-keys")` plus `SetApplicationName("<stamp>")`;
  - a Redis ACL user per stamp, limited to `~<stamp>:*`.

  Don't use numbered Redis databases to separate stamps. Sharing means accepting the noisy-neighbour
  and shared-failure risk.

### Rules

- **Never create a per-customer code branch.** Customers differ only in configuration.

### Out of scope: multi-tenant code

A shared database with a `TenantId` column and row-level security, or a database per tenant inside one
deployment, is out of scope. If it's ever needed: the tenant comes from a token claim, it's read through
an `ITenantContext` in `App.Abstractions`, and it scopes the data layer, the cache keys, the offline file and
the ETL jobs.
