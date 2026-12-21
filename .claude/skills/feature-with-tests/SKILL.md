---
name: feature-with-tests
description: Use this whenever you add or change a repository, service, mapper, controller endpoint, domain rule, permission or Blazor page in the Folio solution. It is the checklist of what else such a change drags along in this repo (InMemory + Sql pair, DI registration, stored procedures, audit entry, permission matrix, regenerated contract, tests, docs) - consult it before calling such work done, even if the user didn't ask for tests.
---

# Feature with tests (Folio)

A feature change in Folio isn't done until everything it drags along is in the same change. Most of these
steps fail silently: the app runs fine on the in-memory provider while the Sql one is missing, or a state
change works but never shows in the audit log. This skill is the checklist. It assumes you know the
architecture (`CLAUDE.md`, `AI/Skills/architecture-overview.md`); it only covers "don't forget".

## 1. What the change drags along

| What changed | Also required in the same change |
|---|---|
| New repository or service interface | Interface in `Folio.Application/Interfaces/{Repositories\|Services\|Integrations}`; **both** `Folio.Infrastructure/Persistence/InMemory/*` and `Persistence/Sql/*` implementations; both registered in `Folio.Infrastructure/DependencyInjection.cs` for their `Persistence:Provider` |
| Sql implementation | Dapper calling a stored procedure (`Folio_{Entity}_{Action}`, `CREATE OR ALTER`) added to `database/002_StoredProcedures.sql`; table/column changes in `database/001_Schema.sql` (or a new `004_*.sql`); row types in `SqlRows.cs`. Follow `database/README.md` → "Adding a new table / stored procedure". Never run the scripts against a server |
| Seed data (users, companies, demo period) | Both `database/003_SeedData.sql` and `Persistence/DevSeedData.cs` / `DevSeedService.cs` |
| DTO ↔ entity / external model mapping | Static method in `Folio.Application/Mappings/*Mapper.cs` (no AutoMapper) + a unit test like `PeriodMapperTests` |
| Business logic | In an Application service, not in the controller or the Razor page |
| Controller endpoint | Thin controller in `Folio.Api/Controllers`; rebuild so `contracts/Folio.Api.json`, `contract.json`, `contract.yaml` regenerate; keep the regenerated files; never hand-edit them |
| State change, upload, version creation | Audit entry (`AuditEntry` via the audit repository, Sql and in-memory) |
| New capability or role rule | `RolePermissions` / `EntityAccessService`, `PERMISSIONS.md` permission matrix, tests like `RolePermissionsTests` / `EntityAccessServiceTests` |
| Upload by a company user (Confirmer, Pack filler) | Only into the default period - enforced in `EntityAccessService` |
| Grid status / "updated" column | Derived via `EntityWorkflowState.DeriveStatus` / `LastActivityAt` from documents + latest package |
| Blazor UI | Radzen.Blazor components, `FolioApp.css` classes and colors, English text, no per-page `@rendermode` |
| NuGet package | Free/OSS license, named in the approved plan |
| Registry integration | Contract `IRegistryEntityClient`; mapping in `RegistryEntityMapper`; keep the Dev/InMemory fakes; see `AI/Skills/registry-integration.md` |

## 2. Tests

Where and how: `.claude/skills/write-test/SKILL.md`. In short: Application logic and mappers in
`tests/Folio.Application.Tests`, server-free infrastructure in `tests/Folio.Infrastructure.Tests`, plain
xUnit with hand-written fakes. Sql repositories, controllers and Razor pages have no test project - test
the Application service behind them and name the gap.

## 3. Before calling it done

- `dotnet build Folio.sln` - zero errors, no new warnings in the touched files; it also regenerates
  `contracts/*`.
- `dotnet test Folio.sln` - the way CI runs it.
- **Docs are part of done.** Run the update-docs skill: `CLAUDE.md` and `AI/*.md` are kept in sync by
  hand; also `PERMISSIONS.md`, `database/README.md` and `README.md`. In the report, name the pages you
  changed, or say explicitly why none needed it.
