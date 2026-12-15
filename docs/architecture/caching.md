# Caching

[Back to the index](README.md)

Decided in the design review and recorded on
[#8](https://github.com/Chris-Wolfgang/n-tier-architecture/issues/8) ("Caching: local vs distributed",
with the cache-key correction from "Tenancy").

## One proxy of each kind

The diagram has one `ServiceCacheProxy` and one `RepositoryCacheProxy`. Each is a decorator over the
same interface it caches (`IService` or the repository interface), so callers can't tell it's there.

Whether a cache is used at all is a DI choice ("Cache Enabled?", "Repository Cache Enabled?"; see
[Composition root and DI choices](composition-root.md)). Whether it keeps its entries in memory or in a
shared store is a DI choice too: the proxy depends on a cache abstraction, and the host registers the
backing store. Swapping local for distributed is a registration change, not a code change, so the
diagram doesn't draw two kinds of cache proxy.

## Where the cache sits

- **Inside authorization and validation.** On a local chain the order is `AuthorizationProxy` →
  `ValidationProxy` → `ServiceCacheProxy` → `Service`, so a cached result is never served before the
  access check and the input rules (see [Validation](errors.md#validation)).
- **Around the remote proxy** on an online-only client: `ServiceCacheProxy` → `GrpcRemoteProxy` or
  `WebApiRemoteProxy`. The Web Service still authorizes every call that reaches it; the client cache
  only holds what this user was already allowed to read.
- **Around the repository** for `RepositoryCacheProxy`. On the desktop and mobile client it sits
  outside `OutboxRepositoryProxy` (see [Composition root and DI choices](composition-root.md)).

## Rules that hold for every cache

1. **The key is user + method + arguments.** The user is part of the key, so one user never sees
   another user's cached result, even when authorization would filter the two results differently.
   There is no tenant in the key: each customer runs in their own deployment stamp (see
   [Deployment](deployment.md)). Data that is the same for every user takes the `[shared]` scope in
   place of the user (see [Shared reference data](#shared-reference-data)).
2. **Writes evict the keys they affect.** A service or repository write removes the cached entries it
   changes before it returns. Expiry (TTL) is a backstop, not the way stale data is removed.
3. **Cache misses and hits are counted** (see the custom metrics in [Observability](observability.md)).

### Shared reference data

Some results are the same for everyone, such as the list of U.S. states. Caching one copy per user
wastes memory, so these use a shared scope:

- **The method opts in.** Per-user is the default. A method is marked shared only when its result is
  identical for every user who passes authorization.
- **The user slot holds `[shared]`.** A per-user key is `{userId}:{method}:{arguments}`; a shared key
  is `[shared]:{method}:{arguments}`. User IDs never contain square brackets, so `[shared]` can never
  be a real user. The scope is never blank: a blank user would let a call with no user ID read or
  write the shared entries.
- **A per-user method with no user ID skips the cache** and logs a warning. It never falls back to
  `[shared]`.
- **Authorization still runs first.** The cache sits inside `AuthorizationProxy`, so a shared entry is
  served only to callers that passed the access check.
- **Writes still evict.** Editing reference data (an admin action) removes its `[shared]` entries,
  as rule 2 says.
- **Check before marking a method shared.** U.S. states are shared. Shipping methods are shared only if
  no customer or user sees a different list; if the list varies, the method stays per-user.

## Local or distributed

**Local (in memory)** is fine for a single instance and for the desktop and mobile client.

**Local is wrong, not just slower, once a host runs more than one copy.** Each instance has its own
cache, and a write evicts the entry only on the instance that handled it. The other instances keep
serving the old value until it expires. So with more than one instance, either:

- use a **distributed** cache (Redis), shared by every instance; or
- accept the staleness window on purpose, and keep the expiry short enough that it doesn't matter.

### `HybridCache`

`HybridCache` (`Microsoft.Extensions.Caching.Hybrid`) combines both: an in-memory cache in each
instance (L1) and an optional shared distributed cache (L2) such as Redis. Adding L2 is registration
only.

It does **not** remove the multi-instance problem on its own. Microsoft's
[HybridCache documentation](https://learn.microsoft.com/aspnet/core/performance/caching/hybrid) says
that removing an entry clears it on the current server and in the distributed cache, but the in-memory
cache in other servers isn't affected. Those servers keep their L1 copy until it expires. The page
doesn't describe any backplane that tells other instances to drop their copy. So with `HybridCache`
and more than one instance:

- keep `LocalCacheExpiration` short, so an evicted entry is gone from every L1 quickly; or
- use an implementation with a backplane, such as
  [FusionCache](https://github.com/ZiggyCreatures/FusionCache/blob/main/docs/MicrosoftHybridCache.md),
  which can stand in for `HybridCache` and sends evictions to the other instances.

Checked against the Microsoft Learn page as updated on 2026-12-03.

## The desktop and mobile client

The client is a single instance, so its local chain uses an in-memory cache. It never shares a cache
with the server: the server's cache and the client's cache are separate, and each evicts its own
entries on its own writes. Changes made on other devices reach the client through
[Offline sync](offline-sync.md).

## Scaling out

When a Web Service host runs more than one copy, the cache rules above decide the registration: a
distributed cache, or `HybridCache` with a short L1 expiry or a backplane. The
[Deployment](deployment.md) page covers the other rules for running several copies.
