# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

Jellyfin's backend media server (C# / ASP.NET Core / EF Core). The web client lives in a separate repo (jellyfin-web).

## Commands

Requires the .NET 11 SDK (pinned in `global.json`; the README's mention of .NET 10 is outdated) and [jellyfin-ffmpeg](https://github.com/jellyfin/jellyfin-ffmpeg) at runtime.

```bash
dotnet build Jellyfin.slnx
dotnet format --verify-no-changes --verbosity minimal   # CI format check; drop --verify-no-changes to fix

# Run without a web client (API docs at http://localhost:8096/api-docs/swagger/index.html)
dotnet run --project Jellyfin.Server -- --nowebclient
# Run hosting a built web client (needed for the setup wizard)
dotnet run --project Jellyfin.Server -- --webdir /absolute/path/to/jellyfin-web/dist

# Tests (xUnit v3, Moq, AutoFixture, FsCheck)
dotnet test Jellyfin.slnx --configuration Release       # what CI runs
dotnet test tests/Jellyfin.Naming.Tests/Jellyfin.Naming.Tests.csproj
dotnet test tests/Jellyfin.Extensions.Tests/Jellyfin.Extensions.Tests.csproj --filter "FullyQualifiedName~ShuffleExtensionsTests"

# Add an EF Core schema migration (run `dotnet tool restore` first)
dotnet ef migrations add MIGRATION_NAME --project "src/Jellyfin.Database/Jellyfin.Database.Providers.Sqlite" --output-dir Migrations -- --migration-provider Jellyfin-SQLite
```

The server exits at startup if it is set to host the web client and the web directory is missing or empty. Startup configuration can also come from `JELLYFIN_`-prefixed environment variables, e.g. `JELLYFIN_HOSTWEBCLIENT=false`.

## Build constraints

- Warnings are errors. Debug builds are stricter than Release: they enable all .NET analyzers plus the custom ones in `src/Jellyfin.CodeAnalysis` (e.g. JF0001: async-created `IAsyncDisposable`s need `await using`). Build in Debug before considering a change done, since CI tests use Release.
- `BannedSymbols.txt` forbids `Task<T>.Result`, and `==`, `!=` and `Equals(object)` on `Guid` (use `Equals(Guid)`).
- Package versions are managed centrally in `Directory.Packages.props`; don't put versions in csproj files.

## Architecture

### Layers

The `Emby.*`, `MediaBrowser.*` and `Jellyfin.*` prefixes are historical, not architectural. Dependencies run roughly bottom to top:

- **Database**: `src/Jellyfin.Database/Jellyfin.Database.Implementations` has the EF entities and `JellyfinDbContext`; provider-specific code and schema migrations are in `Jellyfin.Database.Providers.Sqlite`.
- **Contracts and domain**: `MediaBrowser.Model` (DTOs, configuration, enums), `MediaBrowser.Common`, and `MediaBrowser.Controller`, which holds most service interfaces and the domain entities (`BaseItem`, `Folder`, `Video`, ...). Despite the name, it contains no API controllers. These, along with `Jellyfin.Data`, `Emby.Naming` and `Jellyfin.Extensions`, are published as NuGet packages for plugins, so changes to their public API can break plugins.
- **Implementations**: `Emby.Server.Implementations` (library manager and scanning, sessions, scheduled tasks, plugins, localization), `Jellyfin.Server.Implementations` (EF-backed services: item repositories, users, devices, trickplay), `MediaBrowser.Providers` (remote metadata), `MediaBrowser.LocalMetadata` / `MediaBrowser.XbmcMetadata` (local and NFO metadata), `MediaBrowser.MediaEncoding` and `src/Jellyfin.MediaEncoding.*` (ffmpeg, HLS), `src/Jellyfin.LiveTv`, `src/Jellyfin.Networking`, `src/Jellyfin.Drawing*`.
- **API**: `Jellyfin.Api` has the controllers, deriving from `BaseJellyfinApiController`, plus auth policies, middleware and WebSocket listeners.
- **Host**: `Jellyfin.Server` has the entry point, ASP.NET `Startup`, and data migrations.

### Service registration and part discovery

Services are wired in two ways:

1. **Explicit DI registration** in `ApplicationHost.RegisterServices` (`Emby.Server.Implementations/ApplicationHost.cs`) and its override in `Jellyfin.Server/CoreAppHost.cs`. Plugins add services through `IPluginServiceRegistrator`.
2. **Reflection-based discovery**: `ApplicationHost` scans its composable assemblies and plugins for public concrete types, and `FindParts` passes `GetExports<T>()` results to managers via `AddParts`. Resolvers (`IItemResolver`), metadata and image providers, metadata savers, comparers, external IDs and `IScheduledTask`s are found this way. A new one needs no registration, but it must be `public` and live in a scanned assembly.

Domain entities are not created through DI. `BaseItem` and its subclasses reach services through static properties (`BaseItem.LibraryManager`, etc.) set in `ApplicationHost.SetStaticProperties`; unit tests that exercise entities may need to set these themselves.

### Items: domain vs. persistence

Library content exists as both a domain `BaseItem` subclass (`MediaBrowser.Controller/Entities`) and a `BaseItemEntity` row. `BaseItemMapper` in `Jellyfin.Server.Implementations/Item` converts between them, and `BaseItemRepository` (split across partial files) translates an `InternalItemsQuery` into EF queries. A new persisted property or query filter generally touches the entity, the mapper, `TranslateQuery`, and a schema migration.

### Startup and migrations

`Jellyfin.Server/Program.cs` first runs a temporary `SetupServer` that shows startup progress, then builds the real host, running migrations in stages (`JellyfinMigrationStageTypes`) between startup steps:

- `PreInitialisation`: before services exist; avoid if possible.
- `CoreInitialisation`: EF schema migrations, interleaved by timestamp with code migrations.
- `AppInitialisation`: after services are initialised; the default for code migrations.

There are two kinds of migration. **Schema** migrations are EF-generated, per provider. **Code/data** migrations are classes in `Jellyfin.Server/Migrations/Routines` implementing `IAsyncMigrationRoutine` or `IDatabaseMigrationRoutine`, annotated with `[JellyfinMigration("<ISO timestamp>", name)]` and optionally `[JellyfinMigrationBackup(...)]`. They are skipped on fresh installs unless `RunMigrationOnSetup` is set.

### Integration tests

`tests/Jellyfin.Server.Integration.Tests` boots the server in memory through `JellyfinApplicationFactory`, with temporary data directories and ffmpeg validation disabled. Its `OpenApiSpecTests` writes the `openapi.json` that CI uses for the API spec, so controller signatures, attributes and XML docs are part of the public contract.

## Pull requests

Use short, imperative titles ("Fix X", not "Fixed X"). The PR template has a **Code assistance** section for describing how an LLM contributed.
