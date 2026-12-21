---
name: folio-grilling
description: Map the decisions a Folio feature implies, research the codebase precedent first, then ask the open decisions in numbered rounds with a recommended answer each. Used by the planner and reviewer of the develop-feature workflow, and whenever the user asks for a non-trivial Folio change (new report type, role or permission, period/package workflow change, endpoint, table, Registry change) whose prompt leaves decisions unstated, or asks to stress-test a plan. Do NOT use for trivial mechanical edits or work whose design is already spelled out.
---

# Grilling (Folio)

A prompt describing a Folio feature is never the whole design. "Let pack fillers re-open a final package"
silently implies a dozen decisions: which roles, assigned entities only or all, any period or only the
default one, what happens to the version number, what the grid shows, what the audit log records. Every
one you don't ask about is one you answer on the user's behalf - and those answers surface in review,
after the code exists.

So: research first, ask second, implement third.

## Method

Treat the request as the root of a decision tree. The **frontier** is the set of questions answerable
right now; questions depending on an unanswered question wait for a later round.

Each round:

1. **Research everything researchable first.** Find the nearest existing precedent and read how it is
   wired end to end: controller -> Application service -> interface -> InMemory and Sql repository ->
   stored procedure -> Razor page. That answers most of the frontier without asking. Never ask the user
   something the code or `AI/Architect.md` already says.
2. Ask the **whole frontier in one message**, numbered, each with your **recommended answer** and a
   one-line reason, so "1b, 2 yes, 3 your call" clears the round.
3. Skip anything that doesn't change the implementation - decide it yourself and mention it.

Two or three rounds is usually enough. Facts are your job; decisions are the user's.

## The Folio checklist

Not every item applies to every change - use it to find the frontier, not as a questionnaire.

**Roles and access**
- Which roles may do it (Administrator, ReportingLead, Contributor, Confirmer, PackFiller)? Where does the
  permission matrix in `PERMISSIONS.md` change, and how does `RolePermissions` express it?
- Company users: only entities assigned to them (`EntityAccessService`)? Only the default period?
- What does the DEV user switch need to show it (a seed user with that role)?

**Period and package workflow**
- Which confirmation type (`ConfirmationTypeKind`: Transfers, Budget, Annual) - one or all?
- Default period only, or any period? What about a `Draft` or `Closed` period (`PeriodStatus`)?
- Effect on package versions and `Final`: new version, overwrite, re-open? On the grid's derived status
  (`EntityWorkflowState`: Draft -> Pending -> Confirmed) and "updated" timestamp?
- File storage: where does a new file go under `ReportFilesPath`, how is it named, what if it exists?

**Audit**
- Which audit entries does it write (action name, who, which entity/period, what detail)? Every state
  change, upload and version creation needs one.

**Persistence**
- New table/column or existing one? Both InMemory and Sql implementations, stored procedure name
  (`Folio_{Entity}_{Action}`), seed data in `003_SeedData.sql` and `DevSeedData.cs`?
- Existing rows: what do rows created before this change look like - nullable column, default value?

**API and UI**
- New endpoint or extend an existing one? DTO shape, mapper, regenerated `contracts/*`.
- Which page/dialog shows it, which Radzen component, which roles see the control (hidden vs. disabled)?
- English wording of labels and messages.

**Registry**
- Does it need data the Registry snapshot does not carry yet (`RegistryEntitySnapshot`)? Dev/InMemory
  fakes updated too?

**Definition of done**
- Which tests prove it (`tests/Folio.Application.Tests`, `tests/Folio.Infrastructure.Tests`), and what can
  only be checked in the running app?
- Which docs change (`PERMISSIONS.md`, `AI/Architect.md` implementation status, `CLAUDE.md` in sync)?
- Anything explicitly out of scope, so it can be said out loud in the final report?

## When to stop

Stop when the frontier is empty. Summarise the settled design - decisions, answers, and what is out of
scope - then implement (or, inside the develop-feature workflow, write it into the plan). If the user cuts
it short ("just build it"), stop asking, decide with the precedent, and state the assumptions in the
report rather than burying them.
