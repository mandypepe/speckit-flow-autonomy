# Command details

## constitution

Run `before_constitution` hooks when present, then:

```bash
.specify/scripts/bash/resolve-template.sh constitution-template --json
```

Parse `TEMPLATE_CONTENT` as the active template. The resolver applies project overrides, preset layers, and extension layers before the core template fallback; it must succeed before continuing. If it fails, stop and report the resolution error. Load `.specify/memory/constitution.md` when it exists as the source of current values and amendments; otherwise use the resolved template as the initial document. Do not write back to any versioned template layer.

Classify user input as constitution content or non-governance intent. Do not execute feature implementation, code generation, refactoring, building, or deployment requests; extract them as deferred intents and list them in a `Next Actions` section with the suggested follow-up command without invoking it.

Increment `CONSTITUTION_VERSION` by semantic versioning: MAJOR for backward-incompatible principle removals or redefinitions, MINOR for new principles or materially expanded guidance, PATCH for clarifications and non-semantic refinements. Set `RATIFICATION_DATE` to the original adoption date (ask or mark TODO if unknown) and `LAST_AMENDED_DATE` to today when changes are made.

Produce a Sync Impact Report as an HTML comment at the top of the file: version change, modified principles, added and removed sections, and deferred TODOs. It is temporary review material, expected to be removed before commit.

Validate before writing: no unexplained bracket tokens, version line matches the report, dates in ISO `YYYY-MM-DD` format, and principles are declarative and testable. Write only `.specify/memory/constitution.md`. Run `after_constitution` hooks when present.

## specify

Check `hooks.before_specify` in `.specify/extensions.yml` when the file exists. Branch creation is handled by the `before_specify` hook (git extension), not by this command; if the user explicitly provides `GIT_BRANCH_NAME`, pass it through to the hook so the branch script uses the exact value.

Generate a two-to-four-word short name in action-noun format, preserving technical terms and acronyms. Create the feature directory inline, never via the hook:

1. Resolve the active spec template:

   ```bash
   .specify/scripts/bash/resolve-template.sh spec-template --json
   ```

   Parse `TEMPLATE_CONTENT`. The resolver composes project overrides, preset layers, and extension layers over the core template; if it fails, stop and report the resolution error.
2. Determine the feature directory. If the user explicitly provides `SPECIFY_FEATURE_DIRECTORY`, use it as-is. Otherwise read `feature_numbering` from `.specify/init-options.json` (fall back to deprecated `branch_numbering` with a one-line warning): `timestamp` gives a `YYYYMMDD-HHMMSS` prefix, `sequential` or absent gives the next available 3-digit number after scanning `specs/`. The directory is `specs/<prefix>-<short-name>`.
3. `mkdir -p` the feature directory and write `TEMPLATE_CONTENT` to `spec.md`. Do not copy a template file from disk: a composed preset template may not exist as a single file.
4. Persist the resolved path to `.specify/feature.json` as `{"feature_directory": "<resolved dir>"}` so downstream commands locate the feature without relying on branch naming conventions.

Load `.specify/memory/constitution.md` when it exists for project principles and governance constraints. Create only one feature per invocation; the spec directory name and the git branch name are independent.

After writing the spec, create `checklists/requirements.md` and validate against it, iterating up to 3 times. When `[NEEDS CLARIFICATION]` markers remain, present at most 3 questions together in a table with suggested options, wait for the user's answers, update the spec, and re-validate. Run `after_specify` hooks when present.

## clarify

Run `before_clarify` hooks when present, then:

```bash
.specify/scripts/bash/check-prerequisites.sh --json --paths-only
```

Parse `FEATURE_DIR` and `FEATURE_SPEC`; if JSON parsing fails, abort and instruct the user to re-run `/speckit-specify`. Load `.specify/memory/constitution.md` when it exists.

Scan the spec for ambiguity across ten categories: functional scope, domain and data model, interaction and UX flow, non-functional quality attributes, integrations and external dependencies, edge cases and failure handling, constraints and tradeoffs, terminology and consistency, completion signals, and placeholders. Mark each category Clear, Partial, or Missing.

Ask at most 5 questions total, one at a time, prioritized by impact times uncertainty. Each question must be answerable as a multiple-choice selection (2-5 mutually exclusive options with a recommended option and reasoning) or a short answer of at most 5 words with a suggested answer. Never reveal future queued questions. Stop early when all critical ambiguities are resolved or the user signals completion.

After each accepted answer, integrate it immediately: ensure a `## Clarifications` section with a `### Session YYYY-MM-DD` subheading exists, append a `- Q: <question> -> A: <answer>` bullet, apply the clarification to the most appropriate spec section, replace any now-obsolete statement instead of duplicating it, and save the spec file.

After the questioning loop, re-validate `FEATURE_DIR/checklists/requirements.md` when it exists: toggle only the checkbox markers whose pass/fail state changed, and record before/after pass counts. Run `after_clarify` hooks when present.

## plan

Run `before_plan` hooks when present, then:

```bash
.specify/scripts/bash/setup-plan.sh --json
```

Parse `FEATURE_SPEC`, `IMPL_PLAN`, `FEATURE_DIR`, and `BRANCH`. The script creates the feature directory when missing and copies the plan template (filling `[DATE]`) when `plan.md` does not exist yet; it skips the copy when the plan already exists.

Load `FEATURE_SPEC` and `.specify/memory/constitution.md`. Fill the Technical Context, marking unknowns as NEEDS CLARIFICATION, then fill the Constitution Check section from the constitution and evaluate its gates; ERROR on unjustified violations.

Phase 0 (research): turn each unknown, dependency, and integration into a research task and consolidate the findings in `research.md` using Decision / Rationale / Alternatives considered entries, resolving every NEEDS CLARIFICATION.

Phase 1 (design, requires `research.md` complete): extract entities into `data-model.md` (fields, relationships, validation rules, state transitions), define interface contracts in `contracts/` when the project exposes external interfaces (skip for purely internal projects), and create `quickstart.md` as a runnable end-to-end validation guide without implementation code. Re-evaluate the Constitution Check after design. Run `after_plan` hooks when present.

## tasks

Run `before_tasks` hooks when present, then:

```bash
.specify/scripts/bash/setup-tasks.sh --json
```

Parse `FEATURE_DIR`, `AVAILABLE_DOCS`, `TASKS_TEMPLATE`, and `TASKS_TEMPLATE_CONTENT`. The script errors when `plan.md` or `spec.md` is missing, directing the user to run `/speckit-plan` or `/speckit-specify` first. Load `plan.md` and `spec.md` (required), the documents listed in `AVAILABLE_DOCS` (optional), and `.specify/memory/constitution.md` when it exists.

Extract the tech stack and project structure from `plan.md` and the user stories with priorities from `spec.md`. Map entities, interface contracts, and research decisions to the user stories that need them. Generate tasks organized by user story with a dependency graph and parallel execution examples, and validate that each story is independently testable. When `data-model.md` defines constrained fields, cite each one explicitly with its `Entity.field` in at least one implementing task; use citations instead of duplicated constraint prose.

Write `tasks.md` using `TASKS_TEMPLATE_CONTENT` as the structure: Phase 1 setup, Phase 2 foundational prerequisites, one phase per user story in priority order, and a final polish phase. Every task follows the strict format `- [ ] T### [P?] [US#?] Description with file path`; the `[US#]` label is required only in user story phases, and `[P]` only for genuinely parallel work without dependency or file conflicts. Generate test tasks only when the specification or the user explicitly requests them. Run `after_tasks` hooks when present.

## analyze

Run `before_analyze` hooks when present, then:

```bash
.specify/scripts/bash/check-prerequisites.sh --json --require-spec --require-tasks --include-tasks
```

Parse `FEATURE_DIR` and `AVAILABLE_DOCS`, derive the spec, plan, tasks, and optional `data-model.md` paths, and abort with an error when a required file is missing. Load the minimal necessary context from each artifact plus `.specify/memory/constitution.md`.

The analysis is strictly read-only: never modify files. Run six detection passes: duplication, ambiguity, underspecification, constitution alignment, coverage gaps, and inconsistency. When `data-model.md` exists, also verify that every constrained field is cited by exact `Entity.field` in at least one implementing task and that task-stated constraints do not contradict the canonical definition.

Assign severity: CRITICAL for constitution MUST violations, missing core artifacts, or zero-coverage requirements that block baseline functionality; HIGH for duplicates, conflicts, ambiguous security or performance attributes, untestable criteria, and missing or contradictory field citations; MEDIUM for terminology drift and missing non-functional coverage; LOW for style and minor redundancy.

Return a compact in-session Markdown report (no file writes) with a findings table (stable ID, category, severity, location, summary, recommendation), a requirement-to-task coverage summary, a constrained-field coverage table when applicable, constitution alignment issues, unmapped tasks, and metrics. Limit the findings table to 50 rows and aggregate the remainder in an overflow summary. End with a Next Actions block and offer remediation suggestions for the top issues without applying them automatically. Run `after_analyze` hooks when present.

## checklist

Run `before_checklist` hooks when present, then:

```bash
.specify/scripts/bash/check-prerequisites.sh --json --require-spec --template checklist-template
```

Parse `FEATURE_DIR`, `AVAILABLE_DOCS`, and `TEMPLATE_CONTENT`. Load `.specify/memory/constitution.md` when it exists, and read the relevant portions of `spec.md`, `plan.md`, and `tasks.md` (when present) with progressive disclosure.

Checklists are unit tests for requirements writing: every item validates the quality of the requirements themselves, never the implementation. Prohibited item patterns include "Verify", "Test", or "Confirm" followed by implementation behavior, code execution, or system behavior. Required patterns are questions about requirement quality, such as "Are [requirement type] defined for [scenario]?" or "Is [vague term] quantified with specific criteria?"

Ask up to 3 initial clarifying questions generated dynamically from the user's phrasing and signals in the spec, plan, and tasks, plus up to 2 follow-ups when scenario classes remain unclear; never exceed 5 total questions.

Group items into the quality dimensions: requirement completeness, clarity, consistency, acceptance criteria quality, scenario coverage, edge case coverage, non-functional requirements, dependencies and assumptions, and ambiguities and conflicts. Write each item as a question with its quality dimension in brackets and a traceability reference to a spec section or a `[Gap]`, `[Ambiguity]`, `[Conflict]`, or `[Assumption]` marker; at least 80 percent of items must include a traceability reference. Consolidate near-duplicates and keep the item count near a soft cap of 40.

Create `FEATURE_DIR/checklists/` when missing and use a short descriptive filename such as `ux.md` or `security.md`. When the file does not exist, create it and number items from `CHK001`; when it exists, append new items continuing from the last `CHK` ID. Never delete or replace existing content, and leave every newly generated item unchecked: checkbox state belongs to the reviewer, and this command must not mark generated items `[x]`. An agent may evaluate items only when the reviewer explicitly asks. Run `after_checklist` hooks when present.

## implement

Run `before_implement` hooks when present, followed by:

```bash
.specify/scripts/bash/check-prerequisites.sh --json --require-tasks --include-tasks
```

Parse `FEATURE_DIR` and `AVAILABLE_DOCS`. When `FEATURE_DIR/checklists/` exists, treat the checklists as a read-only gate: scan every checklist file, count total, checked, and unchecked items, and report a status table. Never modify checklist files or markers; `[x]` means the reviewer approved the requirements-quality criterion, not that implementation work is complete. When all checklists pass, proceed automatically; when any checklist has unchecked items, stop and ask the user whether to proceed, and halt on a negative answer.

Load `tasks.md` and `plan.md` (required) plus `data-model.md`, `contracts/`, `research.md`, `.specify/memory/constitution.md`, and `quickstart.md` when they exist. Create or verify the ignore files implied by the detected project setup (for example `.gitignore`, `.dockerignore`, `.eslintignore`, `.prettierignore`), appending only missing critical patterns to existing files.

Execute the task plan phase by phase, completing each phase before the next. Run sequential tasks in order, run `[P]` tasks together, execute test tasks before their corresponding implementation tasks, and keep tasks that touch the same files sequential. Report progress after each completed task, mark completed tasks `[X]` in `tasks.md`, halt when a non-parallel task fails, and continue with successful parallel tasks while reporting the failed ones.

Before reporting completion, validate that all required tasks are done, the implemented features match the specification, tests pass, and the implementation follows the technical plan. If tasks are incomplete or missing, suggest running `/speckit-tasks` first. Run `after_implement` hooks when present.

## converge

Run `before_converge` hooks when present, then:

```bash
.specify/scripts/bash/check-prerequisites.sh --json --require-spec --require-tasks --include-tasks
```

Parse `FEATURE_DIR` and `AVAILABLE_DOCS`, derive the spec, plan, tasks, and constitution paths, and stop with an actionable message naming the prerequisite command when a required file is missing. Convergence is not a diff tool: it assesses the present state of the code against the artifacts, with no git, branch comparison, or history.

Load the minimal context from each artifact: functional requirements, buildable success criteria (excluding post-launch KPIs), user stories with acceptance scenarios, plan decisions and named touch-points, task IDs, and constitution principles. When the constitution is an unfilled template, skip constitution checks gracefully rather than failing.

Build a traceable intent inventory and a code-scope map bounded to the file paths and concepts the artifacts define; do not infer scope beyond them. Include every existing task in the inventory regardless of checkbox state: completion claims are not evidence. Verify current behavior against the spec, plan, tasks, and constitution, checking both unmet obligations and implementation that contradicts, exceeds, or falls outside the stated intent.

Classify each finding by gap type: `missing`, `partial`, `contradicts`, or `unrequested`. Grade severity: CRITICAL for constitution MUST violations or gaps blocking a P1 user story baseline, HIGH for missing or partial gaps on core requirements, MEDIUM for secondary partial gaps or unrequested work with unclear justification, LOW for minor gaps and polish. For `unrequested` findings, never delete code; append a task to review, justify, or remove it.

Before writing, present an in-session findings summary table (ID, gap type, severity, source, evidence, remaining work) with summary metrics. When findings exist, calculate the maximum existing task ID and next phase number, then append a single `## Phase N: Convergence` section using:

```markdown
- [ ] T### <imperative description> per <source-ref> (<gap-type>)
```

Order constitutional MUST conflicts first, then CRITICAL and HIGH, and never reuse or renumber existing IDs; if a prior Convergence phase exists, add a new separately-numbered one below it. When no actionable finding exists, leave `tasks.md` byte-for-byte unchanged and report a clean converged result. Recommend `/speckit-implement` when tasks were appended, or code review and pull request when converged. Run `after_converge` hooks when present.
