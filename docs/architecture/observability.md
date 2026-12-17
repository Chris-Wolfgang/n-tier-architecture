# Observability

[Back to the index](README.md)

Decided in the standards review (item 8) and recorded on
[#8](https://github.com/Chris-Wolfgang/n-tier-architecture/issues/8) ("Observability", with the
logging correction from "Tenancy").

## OpenTelemetry, exported over OTLP

Traces, metrics and logs use **OpenTelemetry**. .NET emits the data (`ActivitySource`, `Meter` and
`ILogger`), and the OpenTelemetry SDK collects it and exports it over **OTLP**. The backend is a
deployment choice: the Aspire dashboard in development, or Grafana, Azure Monitor or Jaeger in
production. No code changes when the backend does.

The diagram doesn't draw telemetry: every component emits it, and trace context flows on every arrow.

## The trace ID is the correlation ID

There is no custom correlation header. `HttpClient`, gRPC, ASP.NET Core and EF Core propagate the W3C
`traceparent` header, so one trace runs from the client through the BFF and the Web Service to the
database.

- The trace ID is returned in error responses (`traceId` in ProblemDetails, `TraceId` on
  `ServiceResult`), so a user can quote it to support. See [Errors on the wire](errors.md).
- A remote proxy starts an `Activity` when none is current, so a client without OpenTelemetry still
  sends a `traceparent`. See [Trace IDs](remote-proxies.md#trace-ids).

## No telemetry decorator

There is no `TelemetryProxy` in the chain. Auto-instrumentation already times every HTTP, gRPC and
database call. On top of that:

- `Service` adds one span per use case, for example `SubmitOrder`;
- the cache proxies count hits and misses (see [Caching](caching.md));
- `AuthorizationProxy` logs every denial, as the security audit trail.

## Logging rules

- **Structured message templates,** not interpolated strings, so the values are searchable fields.
- **Never log secrets or personal data:** no tokens, no connection strings, no names or contact
  details. Redaction uses `Microsoft.Extensions.Compliance.Redaction`.
- **The user appears as an ID, never a name.** Application logs carry no tenant ID: each customer runs
  in their own stamp, and the stamp ID comes from the telemetry resource attributes (see
  [Deployment](deployment.md)).

## Custom metrics

| Metric | Emitted by |
|---|---|
| Cache hit ratio | `ServiceCacheProxy`, `RepositoryCacheProxy` |
| Cache eviction failures (`cache.eviction.failures`), alerted on any | `ServiceCacheProxy`, `RepositoryCacheProxy` (see [Eviction](caching.md#eviction)) |
| Circuit-breaker state | the HttpClient resilience pipeline of the remote proxies |
| Outbox depth and sync lag | the desktop and mobile client ([Offline sync](offline-sync.md)) |
| Rows processed per run | the Console ETL |

## Health checks

| Endpoint | Means | Checks |
|---|---|---|
| `/health/live` | The process is up | Nothing else |
| `/health/ready` | The host can serve requests | Its dependencies: the database and the distributed cache; for the BFF, the Web Service |

The endpoints return status only, with no detail exposed publicly. An orchestrator uses them to restart
a stuck instance and to route traffic only to ready ones (see [Deployment](deployment.md)).

## Per client

- **Desktop and mobile:** logs locally. It sends telemetry only when online, and only with the user's
  consent.
- **Console ETL:** one trace per run, with a span per batch.

## Sampling

Decided on [#130](https://github.com/Chris-Wolfgang/n-tier-architecture/issues/130) (A11).

**The server decides, not the caller.** The sampled flag in an incoming `traceparent` comes from the
client. A client without OpenTelemetry sends "not sampled", and the SDK's default `ParentBased`
sampler would then record nothing for its calls; any client could also force full recording by sending
"sampled". So the Web Service ignores the caller's flag:

```csharp
var ratio = new TraceIdRatioBasedSampler(0.10);
tracing.SetSampler(new ParentBasedSampler(
    rootSampler: ratio,
    remoteParentSampled: ratio,
    remoteParentNotSampled: ratio));
```

Spans inside the server still follow their in-process parent, so a trace stays whole on the server.
The ratio is decided from the trace ID, so services with the same ratio agree. A trace may then lack
the client's root span; that is expected.

**Keeping every trace with an error needs tail sampling.** A head sampler decides when a trace starts,
before anyone knows it will fail. Where errors must always be kept:

- **An OpenTelemetry Collector is part of the deployment.** Services export every span (`AlwaysOn`,
  still ignoring the caller's flag), and the Collector's `tail_sampling` processor keeps every trace
  with an error, every trace slower than a threshold, and a percentage of the rest.
- **With more than one Collector instance,** a load-balancing exporter in front routes by trace ID, so
  all of a trace's spans reach the same instance.
- **A small deployment may skip the Collector and keep everything,** which keeps every error too. The
  ratio sampler above without a Collector keeps errors only at the ratio.

**The trace ID is in every log line,** so an error is still found in the logs when its trace was
sampled out.
