# PH.DapperUtils.UnitOfWork Copilot Instructions

## Build and test commands

Run commands from the repository root.

```sh
dotnet build src/PH.DapperUtils.UnitOfWork/PH.DapperUtils.UnitOfWork.sln
dotnet pack src/PH.DapperUtils.UnitOfWork/PH.DapperUtils.UnitOfWork.sln
dotnet test src/PH.DapperUtils.UnitOfWork/PH.DapperUtils.UnitOfWork.sln
```

- `GeneratePackageOnBuild` is `false`, so packaging is a separate `dotnet pack` step.
- The project uses `GitInfo` during build to populate `SourceRevisionId`.
- There is currently **no test project** in the solution, so there is no meaningful single-test command yet.

## High-level architecture

- This repository contains a single .NET Standard 2.0 NuGet library under `src/PH.DapperUtils.UnitOfWork/PH.DapperUtils.UnitOfWork/`.
- `DapperBase` is the core wrapper around `IDbConnection` and `IDbTransaction`. It keeps both hidden from consumers, stores the unit-of-work `Id`, tracks `Disposed` / `Active`, and centralizes cancellation handling. `GetConn()` checks the linked cancellation token, disposes the wrapper, and throws if cancellation has been requested.
- `DapperUnitOfWork` extends `DapperBase` with the lifecycle operations in `IUnitOfWork`: `Commit()` and `RollBack()`. Those methods flip `Active` to `false`, record the terminating operation, and then act on the underlying transaction.
- `DapperUnitOfWorkSqlMapper` is the main API surface. It is a `static partial` extension class on `DapperBase` that forwards Dapper `SqlMapper` and `Dapper.Contrib` calls while always supplying the hidden connection and transaction. Consumers are expected to perform reads and writes through these extensions instead of accessing `IDbConnection` directly.
- `IUnitOfWork` defines the minimal transaction lifecycle contract. `IDapperUnitOfWork` extends it by exposing the `CancellationTokenSource`.
- The README examples show the intended consumer split: work with `DapperUnitOfWork` when transaction control is needed, and treat it as `DapperBase` when only query/command extensions are required.

## Key conventions

- Do **not** expose `IDbConnection` or `IDbTransaction` publicly. New behavior should go through `DapperUnitOfWorkSqlMapper` extension methods.
- Call `ThrowIfReadOnly()` before every mutating wrapper (`Execute`, `Insert`, `Update`, `Delete`, async write methods, and similar APIs). In `DapperUnitOfWork`, this also enforces the active/inactive lifecycle through `TrowIfInactive()`.
- Preserve the current read-only policy in `DapperBase.IfReadOnly()`: `Chaos`, `ReadUncommitted`, and `Unspecified` are read-only, and any unrecognized `IsolationLevel` should still fall through to `true`.
- Once `Commit()` or `RollBack()` has been called, the unit of work is inactive. Any later operation that depends on an active transaction must keep honoring that guard.
- Disposing the wrapper also disposes the underlying connection and transaction; that behavior is part of the public usage model described in `README.md`.
- Keep constructor signatures aligned with the existing pattern:

  ```csharp
  (IDbConnection dbConnection, IDbTransaction dbTransaction, string id,
   CancellationToken cancellationToken = default)
  ```

- `GenerateDocumentationFile` is enabled, so public and internal members need XML documentation.
- Match the repository’s existing `#region` style in files that already use it.
- Treat `DapperUnitOfWorkSqlMapper` as an extension surface that can be split by concern: add new extension groups in separate partial files instead of continuing to grow the existing large mapper file.
- Do not assume a test harness exists. There is no test project in the solution today; only add one if the task explicitly calls for it.
