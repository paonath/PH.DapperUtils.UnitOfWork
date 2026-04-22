# PH.DapperUtils.UnitOfWork — Agent Instructions

## Project Overview

A .NET Standard 2.0 NuGet library (`PH.DapperUtils.UnitOfWork`) that wraps `IDbConnection` + `IDbTransaction` in an `IDisposable` Unit-of-Work pattern, exposing Dapper query methods alongside `Commit()` / `RollBack()`.

All source lives under `src/PH.DapperUtils.UnitOfWork/PH.DapperUtils.UnitOfWork/`.

## Build & Pack

```sh
# from solution root
dotnet build src/PH.DapperUtils.UnitOfWork/PH.DapperUtils.UnitOfWork.sln
dotnet pack  src/PH.DapperUtils.UnitOfWork/PH.DapperUtils.UnitOfWork.sln
```

> `GeneratePackageOnBuild` is `false` — pack must be triggered explicitly.
> GitInfo is required at build time; it injects branch/commit/tag into `SourceRevisionId`.

## Architecture

| Type | Role |
|------|------|
| `DapperBase` (abstract) | Holds `IDbConnection` / `IDbTransaction`; exposes them only as `internal` to `DapperUnitOfWorkSqlMapper` |
| `DapperUnitOfWork` | Concrete `DapperBase` + `IDapperUnitOfWork`; owns `Commit()` / `RollBack()` and the `Active` lifecycle flag |
| `DapperUnitOfWorkSqlMapper` | `static partial` class of extension methods on `DapperBase`; wraps every Dapper `SqlMapper` method |
| `IUnitOfWork` | `IDisposable` + `Commit()` + `RollBack()` |
| `IDapperUnitOfWork` | `IUnitOfWork` + `CancellationTokenSource` |

## Tests

There is **no test project** in the solution. Do not search for or create one without explicit instruction.

## Key Conventions

- **Never expose `IDbConnection` or `IDbTransaction` publicly.** All access goes through extension methods in `DapperUnitOfWorkSqlMapper`.
- **`ThrowIfReadOnly()` before every mutating operation.** Read-only is determined by `IsolationLevel` (Chaos, ReadUncommitted, Unspecified). `DapperUnitOfWork` overrides this to also call `TrowIfInactive()`.
- **`IfReadOnly()` defaults to `true`.** The switch in `DapperBase.IfReadOnly()` has no `default` case; the method returns `true` after the switch for any unrecognized `IsolationLevel`. Keep this behavior when modifying isolation-level logic.
- **`Active` flag lifecycle.** Set to `false` by `Commit()` or `RollBack()`. Any subsequent call must guard with `TrowIfInactive()`.
- **`CancellationToken` check on connection access.** `DapperBase.GetConn()` disposes and throws if the token is cancelled.
- **Constructor signature** (all constructors follow this shape):
  ```csharp
  (IDbConnection dbConnection, IDbTransaction dbTransaction, string id,
   CancellationToken cancellationToken = default)
  ```
- **XML doc comments required** on all `public` and `internal` members (project has `GenerateDocumentationFile=true`).
- **`#region` blocks** are used in some files — match the style of the file being edited.
- **`DapperUnitOfWorkSqlMapper` is a `partial` class** — add new extension method groups in separate partial files, not by appending to the existing file.

## Dependencies

| Package | Constraint |
|---------|-----------|
| Dapper | `[2.0.123,)` |
| Dapper.Contrib | `[2.0.78,)` |
| GitInfo | `2.3.0` (build-time only) |
| Microsoft.SourceLink.GitHub | `1.1.1` (build-time only) |

## README

See [README.md](README.md) for usage examples (MySql init, query patterns, `DapperBase` vs `DapperUnitOfWork` cast).
