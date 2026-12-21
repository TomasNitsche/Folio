---
name: write-test
description: Write or update the automated tests that cover a change in the Folio solution and run them - picks the right test project (Folio.Application.Tests or Folio.Infrastructure.Tests), follows the existing xUnit style, and reports exact pass/fail evidence. Use whenever code was added or changed and needs test coverage, when the develop-feature workflow's tester stage runs, or when the user says "cover this with tests" / "write tests".
---

# Write test (Folio)

This skill only decides *where* and *how* a test goes in this repository and how to run it. What a
feature must drag along (both persistence providers, audit, permissions, contract) is in
`.claude/skills/feature-with-tests/SKILL.md`.

## 1. Scope

Read what changed: `git status`, `git diff`, and `git diff main...HEAD` if work is already committed. When
called from the develop-feature workflow, also read `.claude/workflow/current/task.md` and `plan.md` - the
plan's "Test plan" section says what the tests must prove.

## 2. Pick the test project

| What changed | Where the test goes |
|---|---|
| Application service, domain rule helper, permission logic (`RolePermissions`, `EntityAccessService`, `EntityWorkflowState`, package versioning/naming) | `tests/Folio.Application.Tests/` - next to the closest existing one (`EntityAccessServiceTests`, `RolePermissionsTests`, `PackageWorkflowTests`, `EntityWorkflowStateTests`) |
| Static mapper in `Folio.Application/Mappings/` | `tests/Folio.Application.Tests/<Mapper>Tests.cs` (like `PeriodMapperTests`, `RegistryEntityMapperTests`) |
| Infrastructure code that runs without a server: integrations, options validators, InMemory repositories | `tests/Folio.Infrastructure.Tests/` (like `HttpRegistryEntityClientTests` with its stub `HttpMessageHandler`, `RegistryOptionsValidatorTests`) |
| Sql repositories, stored procedures, `database/*.sql` | No test can run them - the suite has no SQL Server. Say so under "Not covered"; never run scripts against a server |
| Controller in `Folio.Api` | No API test project exists. Test the Application service the controller delegates to; flag the controller itself as a gap |
| Razor component, CSS or JS in `Folio.Web` | No Web test project exists. Verify in the running app if browser preview tools are available (`.claude/launch.json`: `folio-api`, then `folio-web`), else mark the criterion MANUAL with what to check |

Before writing, read two existing tests in the chosen project in full and copy their shape:
- plain xUnit `[Fact]` / `[Theory]` + `[InlineData]`, `Assert.*` - no FluentAssertions, no mocking
  framework; build real objects or small in-memory fakes / stub handlers instead;
- `public sealed class <Thing>Tests`, one class per unit under test, namespace = the test project name;
- method names `Method_expected_outcome_in_lower_case`, e.g.
  `FilterEntitiesForUser_confirmer_sees_only_assigned_entities`;
- fixtures through small private static helpers (e.g. `CreateEntity()`, `Doc(...)`), not repeated
  initializer boilerplate;
- `GlobalUsings.cs` already has `global using Xunit;`.

Do not introduce a new library, test project or style unless the approved plan names it. Do not duplicate
coverage that already exists, and do not write tests that restate the implementation.

Cover the happy path, the edge case the change actually touches (null/empty collection, unassigned
entity, role boundary, default vs. non-default period, version/`Final` transition, audit entry written),
and every acceptance criterion in the task.

## 3. Run

PowerShell or Bash, from the repository root:

```
dotnet restore Folio.sln
dotnet build Folio.sln --no-restore
dotnet test tests/Folio.Application.Tests/Folio.Application.Tests.csproj --filter "FullyQualifiedName~<NewTestClass>"
dotnet test tests/Folio.Infrastructure.Tests/Folio.Infrastructure.Tests.csproj --filter "FullyQualifiedName~<NewTestClass>"
dotnet test Folio.sln
```

- `dotnet test Folio.sln` is what CI runs (`azure-pipelines.yml`).
- A new warning in a file the change touched counts as a failed build.
- The build regenerates `contracts/*`; that is expected and belongs to the change.

## 4. Report

Exact evidence, not a summary: each command run, its exit code, the `Passed/Failed/Skipped` totals line,
and for every failure the test name plus the first lines of the assertion message/stack. List the test
files added or changed and one line per new test saying what it proves.
