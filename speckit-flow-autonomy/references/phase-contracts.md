# Phase contracts

## speckit.constitution

Input: governance updates, principle changes, or constitutional change requests.

Output: `.specify/memory/constitution.md` only. Dependent templates and commands read the constitution at runtime and are not modified by this phase.

Scope guard: classify every part of the user input as constitution content or a separate non-governance intent. Do not execute feature implementation, code generation, refactoring, building, or deployment requests; extract them as deferred intents and report them in a `Next Actions` section with the suggested follow-up command, without invoking it.

Validate that placeholders are resolved, `CONSTITUTION_VERSION` follows semantic versioning, dates use ISO `YYYY-MM-DD` format, the version line matches the Sync Impact Report, and principles are declarative and testable. Produce a temporary Sync Impact Report as an HTML comment at the top of the file for human review; it is expected to be removed before commit.

Next phase: `speckit.specify`.

## speckit.specify

Input: free-form feature description from user input. Optional: an explicit `SPECIFY_FEATURE_DIRECTORY` override, a `GIT_BRANCH_NAME` passthrough to the branch hook, and `.specify/memory/constitution.md` when it exists.

Outputs:

- `specs/<feature>/spec.md`
- `specs/<feature>/checklists/requirements.md`
- `.specify/feature.json` recording the resolved feature directory

Create only one feature per invocation. Branch creation is delegated to the `before_specify` hook; the spec directory and files are always created by the command itself.

Validate that the specification is complete, testable, bounded, focused on user value, and contains no more than three unresolved `[NEEDS CLARIFICATION]` markers. Iterate quality validation up to three times.

Next phase: `speckit.clarify` when material ambiguity remains; otherwise `speckit.plan`.

## speckit.clarify

Input: the active feature's `specs/<feature>/spec.md`, resolved via `check-prerequisites.sh --json --paths-only`. Optional: `.specify/memory/constitution.md` when it exists.

Output: the same specification updated with a `## Clarifications` section (dated session subheading and one bullet per accepted answer) plus inline updates to the affected sections, and a re-validated `checklists/requirements.md` when it exists.

Ask at most 5 questions, one at a time, and integrate each accepted answer into the spec immediately. Validate that material ambiguity is resolved, contradictions and stale alternatives are removed, and remaining clarification markers are limited to the smallest justified set. Do not create a missing specification.

Next phase: `speckit.plan`.

## speckit.plan

Inputs:

- clarified `specs/<feature>/spec.md`
- `.specify/memory/constitution.md`

Outputs:

- `specs/<feature>/plan.md`
- `research.md`, `data-model.md`, `contracts/`, and `quickstart.md` when applicable

Work in two phases: Phase 0 resolves design unknowns in `research.md`, and Phase 1 produces the design artifacts from it. Validate the constitution gate before design and re-evaluate it after design; treat unjustified gate violations as errors. Document technical assumptions and keep artifacts consistent with the specification and repository conventions.

Next phase: `speckit.tasks`.

## speckit.tasks

Mandatory inputs:

- `specs/<feature>/spec.md`
- `specs/<feature>/plan.md`

Optional inputs include `research.md`, `data-model.md`, `contracts/`, `quickstart.md`, and `.specify/memory/constitution.md` when it exists.

Output: `specs/<feature>/tasks.md`.

Validate dependency order, immediate executability, user-story grouping, file paths, and the required task format:

```markdown
- [ ] T### [P?] [US#?] Description including file path
```

The `[US#]` label is required only in user story phases, not in setup, foundational, or polish phases. Test tasks are optional and appear only when the specification or the user explicitly requests them. Constrained fields from `data-model.md` must be cited by `Entity.field` in at least one implementing task.

Next phase: `speckit.analyze` or `speckit.implement`.

## speckit.analyze

Inputs:

- `spec.md`
- `plan.md`
- `tasks.md`
- constitution
- `data-model.md` when it exists (for constrained-field citation and consistency checks)

Output: read-only in-session report.

Validate coverage, ambiguity, duplication, inconsistencies, and constitution conflicts, and verify constrained-field citations against `data-model.md` when present. Do not modify files. Treat conflicts with constitutional MUST requirements as CRITICAL. Offer remediation suggestions for the top findings without applying them automatically.

Next phase: repair affected artifacts or run `speckit.checklist` when the analysis is acceptable.

## speckit.checklist

Input: the active feature's requirements, resolved via `check-prerequisites.sh --json --require-spec --template checklist-template`, a checklist domain, and optional plan or task context. Optional: `.specify/memory/constitution.md` when it exists.

Output: `specs/<feature>/checklists/<domain>.md`, created new or appended to with continuing `CHK###` identifiers.

Checklists are unit tests for requirements writing: validate requirement completeness, clarity, consistency, measurability, and coverage, never implementation behavior. Append rather than replace existing content, and leave every generated item unchecked; checkbox state belongs to the reviewer, and this phase must not mark items `[x]`.

Next phase: `speckit.implement`.

## speckit.implement

Mandatory input: `specs/<feature>/tasks.md`. Optional context: `plan.md`, `data-model.md`, `contracts/`, `research.md`, `quickstart.md`, and `.specify/memory/constitution.md` when they exist.

Outputs:

- code changes within planned scope
- updated completion markers in `tasks.md`
- created or verified ignore files for the detected project setup

Treat checklists as a read-only gate: report their status, stop and ask the user when any item is unchecked, and never modify checklist markers. Execute tasks phase by phase in dependency order with safe `[P]` concurrency, and validate completion against the specification, tests, and plan. Do not mark a task complete until its work and checks pass.

Next phase: `speckit.converge` after a full implementation pass.

## speckit.converge

Mandatory inputs, resolved via `check-prerequisites.sh --json --require-spec --require-tasks --include-tasks`:

- `specs/<feature>/spec.md`
- `specs/<feature>/plan.md`
- `specs/<feature>/tasks.md`

Optional input: `.specify/memory/constitution.md` when it exists and is not an unfilled template.

Outputs:

- an in-session Convergence Findings report;
- a newly appended `## Phase N: Convergence` section in `tasks.md` only when findings exist.

Convergence is not a diff tool: it assesses the present state of the code against the artifacts, with no git or history, and treats completion claims as non-evidence. Validate all functional requirements, buildable success criteria, acceptance scenarios, plan decisions, and constitution MUST principles. Classify gaps as `missing`, `partial`, `contradicts`, or `unrequested`, grade severity, and emit exactly one appended task per actionable finding; for `unrequested` work, append a review task instead of deleting code.

Convergence is append-only. Never rewrite, delete, or renumber existing tasks, and never modify `spec.md`, `plan.md`, or application code. When no actionable finding exists, leave `tasks.md` byte-for-byte unchanged.

Next phase: `speckit.implement` when tasks were appended; otherwise code review or pull request.
