# Secrets

[Back to the index](README.md)

Decided in the standards review (item 11) and recorded on
[#8](https://github.com/Chris-Wolfgang/n-tier-architecture/issues/8) ("Secrets" and "Secrets: offline
SQLite encryption package").

## Configuration only

All code reads secrets through `IConfiguration` and the options pattern. Where a value comes from is a
deployment choice, not a code change. The example ships no vault; this page describes how to plug one
in.

**Nothing secret is in the repo or in an image:** no secrets in `appsettings*.json`, Dockerfiles or
compose files.

## Where secrets come from, per environment

| Environment | Source |
|---|---|
| Development | `dotnet user-secrets`, and Aspire parameters for the AppHost |
| Docker "download and run" | A gitignored `.env`, with a committed `.env.example` that holds throwaway sample values. Docker secrets are an option for the database password. |
| Production | A vault, through its `IConfiguration` provider: Azure Key Vault, AWS Secrets Manager, or OpenBao / Vault. Use managed or workload identity where possible, so there is no secret to hold at all. |

HashiCorp Vault has been BSL-licensed since 2023; OpenBao is its MPL-2.0 fork.

## Who holds secrets

The key icons on the diagram show this (see [Legend](legend.md)).

- **Server-side hosts hold credentials:** the Web API host, the gRPC host, the BFF and the ETL host.
  The ETL signs in with client credentials, and its secret comes from configuration or a vault.
- **Clients hold no server secrets.** The desktop and mobile app sign in with OAuth PKCE (see
  [Authentication by client type](remote-proxies.md#authentication-by-client-type)). Browser-run UIs
  (Blazor WebAssembly, React) hold no tokens: they sign in through the BFF, which keeps the tokens on
  the server ([#131](https://github.com/Chris-Wolfgang/n-tier-architecture/issues/131) B7).

## The offline client's local database

On the desktop and mobile client the SQLite connection string is only a file path. The data is
encrypted at rest.

- **The file is encrypted** with SQLCipher-compatible encryption (package below).
- **The key is random,** generated on each device on first run, and kept in the OS secure store for the
  current user: DPAPI or Credential Manager on Windows, MAUI `SecureStorage` where it applies.
- **The key is never in the binary or in configuration.** It is supplied to the connection string at
  runtime.
- **Each user has their own file and key** (see [Offline sync](offline-sync.md)).
- **A remote wipe deletes the key,** which makes the file unreadable.
- **The minimum, if a deployment can't encrypt:** the file lives in the user profile, readable only by
  that user, and the device requires disk encryption such as BitLocker.

### The encryption package

**`SQLite3MC.PCLRaw.bundle`** (MIT), with `Microsoft.Data.Sqlite.Core` (MIT), configured for
SQLCipher-compatible encryption. Licences checked on 2026-11-18 against the NuGet registration data and
the upstream repositories:

| Package | Licence | Status |
|---|---|---|
| `SQLitePCLRaw.bundle_e_sqlcipher` | Apache-2.0 | Deprecated ("Legacy"). The last version is 2.1.11 (2025-03); SQLitePCLRaw 3.0 no longer ships free encryption builds. |
| `SQLitePCLRaw.bundle_e_sqlite3mc` | Apache-2.0 | Deprecated, for the same reason. |
| `SQLitePCLRaw.bundle_zetetic` | Apache-2.0 | Binding code only. It needs Zetetic's native SQLCipher library, which comes in their commercial packages. |
| SQLCipher source | BSD-3-Clause | Free, but you build the native library yourself for every platform. |
| **`SQLite3MC.PCLRaw.bundle`** | **MIT** | Active (2.7.1, 2026-11-15), targets netstandard2.0. |

- SQLite3MC reads and writes the SQLCipher file format, so moving to Zetetic's supported SQLCipher later
  only means changing the bundle reference.
- When the example application adds the package, SQLite3MC goes into `THIRD-PARTY-NOTICES.md`.

Source: the SQLitePCLRaw maintainer's wiki page,
[SQLite encryption options for use with SQLitePCLRaw](https://github.com/ericsink/SQLitePCL.raw/wiki/SQLite-encryption-options-for-use-with-SQLitePCLRaw),
and the nuget.org package metadata.

## Rotation and hygiene

- **Secrets rotate without a rebuild:** change the secret in the vault or configuration, then do a
  rolling restart (no downtime with two or more instances). Values read through `IOptionsMonitor`
  from a source that reloads can pick up the change without a restart, but don't rely on that for
  anything built at startup ([#131](https://github.com/Chris-Wolfgang/n-tier-architecture/issues/131)
  B8). How each host proves who it is to the vault and the databases (platform identity, gMSA,
  rotation with overlap) is being worked out in
  [#142](https://github.com/Chris-Wolfgang/n-tier-architecture/issues/142).
- **Secrets are never logged** (see the logging rules in [Observability](observability.md)).
- **Secret scanning and push protection** are on for the repository.
