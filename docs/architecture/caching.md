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
shared store is a separate registration: **both proxies take `HybridCache`**
(`Microsoft.Extensions.Caching.Hybrid`) in their constructor, and the host chooses the engine
([#131](https://github.com/Chris-Wolfgang/n-tier-architecture/issues/131) B5):

- **`AddHybridCache()` alone** keeps entries in memory only: the desktop and mobile client, and server
  installs with one instance.
- **`AddHybridCache()` plus a distributed cache** (for example Redis, through
  `AddStackExchangeRedisCache`) makes that cache the shared second level: scaled-out servers (see
  [Local or distributed](#local-or-distributed)).

Swapping local for distributed is a registration change, not a code change, so there is one class of
each proxy and the diagram doesn't draw two kinds. Each proxy is its own project
(`App.Service.Proxies.Cache`, `App.Repository.Proxies.Cache`; see [Layers](layers.md)) and keeps its
own key code: the service cache keys on the operation, its arguments and the user scope (see
[Scopes beyond the user](#scopes-beyond-the-user)); the repository cache keys on the entity type and
ID.

**Caching is opt-in per method.** `ServiceCacheProxy` caches only the methods that opt in; every
other method passes the request through to the inner service and the result back, untouched. It is
normal for a finished service to cache most of its read methods and not the rest: writes, large or
rarely repeated reads (such as the slices of an export) and anything whose freshness matters more than
its cost simply aren't cached. `RepositoryCacheProxy` works the same way, per read member
([#131](https://github.com/Chris-Wolfgang/n-tier-architecture/issues/131) B6).

## Where the cache sits

- **Inside authorization and validation.** On a local chain the order is `AuthorizationProxy` →
  `ValidationProxy` → `ServiceCacheProxy` → `Service`, so a cached result is never served before the
  access check and the input rules (see [Validation](errors.md#validation)).
- **Around the remote proxy** on an online-only client: `ServiceCacheProxy` → `GrpcRemoteProxy` or
  `WebApiRemoteProxy`. The Web Service still authorizes every call that reaches it; a per-user entry
  only holds what this user was already allowed to read, and a wider entry relies on its scope (see
  [Scopes beyond the user](#scopes-beyond-the-user)).
- **Around the repository** for `RepositoryCacheProxy`. On the desktop and mobile client it sits
  outside `OutboxRepositoryProxy` (see [Composition root and DI choices](composition-root.md)).

## Rules that hold for every cache

1. **The key is scope + method + arguments.** The scope is the user by default, so one user never sees
   another user's cached result, even when authorization would filter the two results differently.
   There is no tenant in the key: each customer runs in their own deployment stamp (see
   [Deployment](deployment.md)). Data that is the same for everyone takes a wider scope (see
   [Scopes beyond the user](#scopes-beyond-the-user)).
2. **Writes evict, after the commit, by tag** (see [Eviction](#eviction)). Expiry (TTL) stays as a
   backstop, in minutes rather than hours.
3. **Only successful results are cached.** A failure such as `NotFound` or `Unavailable` is returned
   and never stored.
4. **Cache misses, hits and failed evictions are counted** (see the custom metrics in
   [Observability](observability.md)).

## Eviction

Decided on [#130](https://github.com/Chris-Wolfgang/n-tier-architecture/issues/130) (A8).

**Entries are tagged** with the aggregates they contain (`order:123`) and their aggregate type
(`order`). A write evicts both tags with `HybridCache.RemoveByTagAsync`, so every list and search of
that type goes too. A write can't know every user's key or every search the row was in, but it always
knows the aggregate it changed. How tag removal reaches other instances' in-memory copies is to be
checked when building it; expect the same caveat as for `RemoveAsync` (see
[`HybridCache`](#hybridcache)).

**`ServiceCacheProxy` evicts after the inner call returns.** The service commits inside that call, so
this is already after the commit. It evicts whatever the outcome: a `Conflict` means the cached copy is
stale, and a timeout may hide a commit that succeeded.

```csharp
public async Task<ServiceResult> UpdateOrderAsync(Order order, CancellationToken ct)
{
    try
    {
        var result = await _inner.UpdateOrderAsync(order, ct);
        await TryEvictAsync(order.Id);
        return result;
    }
    catch
    {
        await TryEvictAsync(order.Id);
        throw;
    }
}
```

**`TryEvictAsync` never throws.** It uses `CancellationToken.None`, so a cancelled request still
evicts, and catches every exception, logs a warning and counts the failure. A failed eviction never
changes the write's outcome; the entry's expiry covers it. It isn't a `finally` block, because an
exception thrown there would replace the real outcome.

**`RepositoryCacheProxy` registers its evictions on the unit of work.** A repository write doesn't
commit, so evicting there would be too early: a read in the gap would cache the old row again. The
proxy hands its tags to the scoped `IUnitOfWork`, which runs them after `SaveChangesAsync` succeeds,
each with the same no-throw rule (see [The unit of work](data-access.md#the-unit-of-work)).

**What remains:** a reader that read just before the commit can store the old value just after the
eviction. The expiry backstop covers that race and any failed eviction.

Rejected: expiry-only caching (exact eviction is cheap on a local chain), and a version check on every
hit (a database round trip per hit defeats the cache).

## Scopes beyond the user

Some results are the same for everyone, such as the list of U.S. states. Caching one copy per user
wastes memory, so a method can opt in to a wider scope
([#130](https://github.com/Chris-Wolfgang/n-tier-architecture/issues/130) A9):

| Scope | Key | Allowed for |
|---|---|---|
| The user (default) | `{userId}:{method}:{arguments}` | Anything |
| `[authenticated-users]` | `[authenticated-users]:{method}:{arguments}` | Methods every signed-in user may call, with the same result for all of them |
| `[all-users]` | `[all-users]:{method}:{arguments}` | Methods anyone may call, signed in or not, with the same result for everyone |

- **Anything with a stricter rule stays per-user:** a role, a group, a permission or a row filter.
- **Why the scope must not be stricter than its name.** On a remote chain (the Web UI's BFF, an
  online-only client, the Console ETL) the cache sits straight on the remote proxy, with no
  `AuthorizationProxy` in front. A hit never reaches the Web Service, so nothing checks the caller. A
  per-user entry is still safe, because the server authorized exactly that user on the miss. A wider
  entry is safe only because every caller its name covers may call the method.
- **User IDs never contain square brackets,** so a scope can never be a real user. The scope is never
  blank: a blank user would let a call with no user ID read or write the wide entries.
- **A per-user or `[authenticated-users]` method with no user ID skips the cache** and logs a warning.
  It never falls back to a wider scope.
- **Writes still evict.** Editing reference data (an admin action) evicts its tags like any write.
- **Check before choosing a scope.** U.S. states are `[all-users]`. Shipping methods are
  `[authenticated-users]` only if no customer or user sees a different list and no role is needed;
  otherwise the method stays per-user.

Deferred until the rules get more complicated: scopes by group (the caller's full set of groups is safe
without any client-side check, at one copy per combination; a filtered set needs the declared groups
to match the server's rule exactly), and an `AuthorizationProxy` in front of caches on remote chains.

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
[Offline sync](offline-sync.md):

- **Applying a pulled page evicts its aggregates' tags,** so other devices' changes show at once.
- **Signing out, or another user signing in, clears the cache,** so two people on one installation
  never share an entry.

## Caches in front of a remote proxy

A cache around `GrpcRemoteProxy` or `WebApiRemoteProxy` never sees other writers, so expiry is its only
way to drop their changes, and a stale version makes every save fail with 412 until it expires (see
[Concurrency](data-access.md#concurrency)). So:

- **Short expiry,** from seconds to a minute.
- **A write through the proxy evicts its own tags,** as on any chain.
- **A `Conflict` or 412 evicts that aggregate's tag,** so the next read fetches the current version.

## Scaling out

When a Web Service host runs more than one copy, the cache rules above decide the registration: a
distributed cache, or `HybridCache` with a short L1 expiry or a backplane. The
[Deployment](deployment.md) page covers the other rules for running several copies.
