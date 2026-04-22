## [Unreleased] - 2026-04-22 UTC
Branch: release/v.0.0.2 | Commit: d6b1ef6

### Added
- Multi-targeting: support for .NET 8 and .NET 10 (targets: `net8.0`, `net10.0`, retaining `netstandard2.0`).
- NuGet packaging improvements: include `README.md` in package, package icon, symbol package (`snupkg`), and SourceLink support (`Microsoft.SourceLink.GitHub`).

### Changed
- Project metadata: `PackageVersion`, `AssemblyVersion`, and `FileVersion` set to `0.0.2` in the project file.
- Solution: include solution items (AGENTS.md, CHANGELOG.md, LICENSE, README.md).

### Fixed
-

## [v.0.0.2] - 2026-04-22 UTC
Branch: release/v.0.0.2 | Commit: d6b1ef6

### Added
- Support for .NET 8 and .NET 10 (multi-targeting alongside `netstandard2.0`).
- Packaging metadata for improved NuGet artifacts (package readme, icon, SourceLink, symbol packages).

### Changed
- Bumped package/project version to `0.0.2`.

### Fixed
-

## [v.0.0.1] - 2023-01-19 UTC
Branch: main | Commit: ba02308

### Added
- Initial release of the library (first_rel / v.0.0.1).

