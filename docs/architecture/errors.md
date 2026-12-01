# Error handling, errors on the wire, and validation

[Back to the index](README.md)

Decided in the standards review and recorded on
[#8](https://github.com/Chris-Wolfgang/n-tier-architecture/issues/8) ("Errors on the wire",
"Validation") and [#10](https://github.com/Chris-Wolfgang/n-tier-architecture/issues/10).

## The rule

- **Repositories return plain values.** `Task<T?>` means "not found" is a normal outcome, not an error.
  Infrastructure failures (the database is down, a timeout) throw. `ConcurrencyConflictException`
  (in `Abstractions`) is thrown by the data access implementations when a version check fails.
- **`IService` business methods return `ServiceResult` or `ServiceResult<T>`** for expected business
  failures, for example:

  ```csharp
  Task<ServiceResult<Order>> GetOrderAsync(OrderId id, CancellationToken ct = default);
  Task<ServiceResult> SubmitOrderAsync(Order order, CancellationToken ct = default);
  ```

The diagram shows this on the `IService` interface; the repository interfaces keep their plain
return types.

### Why the split

- A result type at the repository level would have to tell "not found", "database down" and
  "retryable" apart for every caller, and most repository callers are the service itself.
- `IAsyncEnumerable<T>` repository members can't be wrapped in a result without buffering them.
- The cache and authorization decorators would have to unwrap and re-wrap results around every
  repository call.

At the service boundary the trade-off flips: every caller (a UI, the ETL, a remote proxy) needs to know
*why* a call failed, without catching exceptions.

## `ServiceResult`

`ServiceResult` / `ServiceResult<T>` is defined in the `Abstractions` library. It replaces
`Wolfgang.TryPattern` `Result` at the service boundary; Try-Pattern itself is not changed.

It mirrors Try-Pattern's shape (success or failure, `Value`, `ErrorMessage`) and adds:

- **`ErrorCode`:** an enum of the failure categories below.
- **`Errors`:** an optional list of field errors, used for validation failures.

`ErrorCode` describes the failure, not the transport, so in-process callers use it too. It is the
contract: UIs choose their text, including translations, from the code. `ErrorMessage` is only a safe
English fallback.

| `ErrorCode` | HTTP | gRPC |
|---|---|---|
| Validation | 400 + `errors` | `InvalidArgument` + `BadRequest` details |
| NotFound | 404 | `NotFound` |
| Conflict | 409 (412 for a stale `If-Match`) | `Aborted` |
| BusinessRule | 422 | `FailedPrecondition` |
| Forbidden | 403 | `PermissionDenied` |
| Unauthenticated | 401 | `Unauthenticated` |
| Unavailable | 503 | `Unavailable` |
| Unexpected | 500 | `Internal` |

## Errors on the wire

Only the API hosts and the remote proxies map `ErrorCode` to wire statuses, in one mapper class per
protocol.

- **HTTP:** ProblemDetails (RFC 9457), sent as `application/problem+json`. It carries a stable `type`
  URI, `code`, `title`, `status`, a safe `detail`, `traceId`, and `errors` for validation failures.
- **gRPC:** the rich error model (`google.rpc.Status` with `ErrorInfo` and `BadRequest` details),
  carrying the same information.
- **Unexpected exceptions** go out as a plain 500 or `Internal`, with no stack trace or exception
  message. The full detail is logged under the trace ID.
- **Remote proxies:** `WebApiRemoteProxy` and `GrpcRemoteProxy` map the wire error back to a
  `ServiceResult` failure with the same `ErrorCode`, message and field errors. A caller can't tell a
  local call from a remote one.

## Validation

Validation runs in `ValidationProxy`, an `IService` decorator built on FluentValidation. Because it is a
decorator, every way in (Web API, gRPC, in-process) passes through it.

- **Order:** `AuthorizationProxy` → `ValidationProxy` → `ServiceCacheProxy` → `Service`.
  Authorization runs first, so a caller who isn't allowed in can't probe the validation rules.
  Validation runs before the cache, so bad requests never reach it.
- **Input rules** are checked from the request alone: required fields, lengths, formats, ranges and
  checks across fields. There is one `AbstractValidator<TRequest>` per request type. A failure
  short-circuits with `ErrorCode.Validation` and field `Errors`; the service is never called.
- **Business rules** need current data, for example "order already shipped" or "SKU exists". They stay
  in the service method and return `ErrorCode.BusinessRule` or `NotFound`.
- **The API host checks only the request format.** Malformed JSON or wrong types get the framework's
  automatic 400. No input or business rules live in controllers or gRPC handlers.
- **Shared with the UI:** validators live in a shared library, so a Blazor client can reuse them for
  instant form feedback. The server always re-validates.
- **Licensing:** FluentValidation is Apache-2.0. Binaries or images that bundle it include its license
  in `THIRD-PARTY-NOTICES.md`; pin the version and re-check the license on upgrade.

## Not decided yet

Which layer turns a failed or broken-circuit remote call into `ErrorCode.Unavailable` is not recorded
yet. A thrown `ConcurrencyConflictException` is caught by the service, which returns a `Conflict`
failure (see [Concurrency](data-access.md#concurrency)).
