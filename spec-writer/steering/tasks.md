# Steering: Generate tasks.md

## Purpose

This guide tells Kiro how to generate a `tasks.md` file from `requirements.md` and `design.md`. The output must be a sequenced, dependency-ordered implementation plan where every task gives Kiro enough context to execute without guessing.

---

## Input Processing

Before writing, read and cross-reference:

| Input | What to extract |
|---|---|
| `requirements.md` | Scope boundaries, acceptance criteria to satisfy, out-of-scope items to avoid |
| `design.md` | Component list, file paths, data model, API shapes, sequence flow, design decisions |
| Architecture steering | Layer order (data → business → front-end), naming conventions, standard patterns |
| Existing code references | Actual file paths from `#[[file:...]]` in design.md |

The task order must follow the dependency chain in the design. For layered architectures, this is always bottom-up: data layer first, then business logic, then front-end/API, then cross-cutting concerns (auth, tests, docs).

---

## Output Template

Generate `tasks.md` using exactly this structure:

```markdown
# Tasks: [Feature Name]

## Implementation Order

Tasks are ordered by dependency. Complete them top to bottom.

---

- [ ] 1. [Task title — data layer]
  - [Specific action with file path]
  - [Specific action with file path]
  - [Specific action with file path]
  - _Depends on_: nothing

- [ ] 2. [Task title — business logic layer]
  - [Specific action with file path]
  - [Specific action with file path]
  - _Depends on_: Task 1

- [ ] 3. [Task title — API / front-end layer]
  - [Specific action with file path] — see #[[file:path/to/existing/file]]
  - [Specific action with file path]
  - _Depends on_: Task 2

- [ ] 4. [Task title — cross-cutting concern]
  - [Specific action with file path] — see #[[file:path/to/existing/file]]
  - _Depends on_: Task 3

- [ ] 5. [Task title — tests]
  - Unit tests for [component] in `[path/to/test/file]`
  - Integration tests for [scope]
  - _Depends on_: Task 2, Task 3

- [ ] 6. [Task title — documentation]
  - Update `[path/to/doc/file]` with [what to add]
  - _Depends on_: Task 3
```

---

## Generation Rules

### Task Ordering

Always order tasks bottom-up through the architecture layers:

1. Data layer (entities, migrations, DAOs, repositories)
2. Business logic layer (domain objects, commands/queries, handlers, services)
3. Front-end / API layer (controllers, workers, routes, DTOs)
4. Cross-cutting concerns (auth, middleware, validation)
5. Tests (unit → integration → e2e)
6. Documentation (OpenAPI, README, changelogs)

For projects using Camunda or async workflows, insert workflow/worker tasks between business logic and front-end layers.

If the project has a different architecture, adapt the order to match — the principle is always: implement what a layer depends on before implementing the layer itself.

### Task Granularity

Each task should represent a coherent unit of work that:
- Can be completed and tested independently
- Maps to one layer or one cross-cutting concern
- Takes roughly 30 minutes to a few hours to implement

Don't create tasks that are too coarse ("implement the whole feature") or too fine ("add one field to a class"). If a task has more than 6 bullet points, consider splitting it.

### Bullet Points (Sub-tasks)

Every bullet point must:
- Start with an action verb: Create, Add, Implement, Update, Wire, Write, Extend
- Include the exact file path where the work happens
- Reference existing files with `#[[file:...]]` when modifying them
- Be specific enough that Kiro knows exactly what to do without reading the design doc again

Good: `- Create \`src/repositories/feature.repository.ts\` with \`findById\`, \`save\`, \`delete\` methods`
Bad: `- Add repository`

Good: `- Wire routes in \`src/routes/index.ts\` — see #[[file:src/routes/index.ts]]`
Bad: `- Update routes`

### _Depends on_ Notes

- Every task must have a `_Depends on_` line
- First task: `_Depends on_: nothing`
- Subsequent tasks: list task numbers, e.g., `_Depends on_: Task 1, Task 2`
- If a task has no hard dependency but should come after another for logical reasons, still list it

### File Paths

- Use exact paths from `design.md` wherever possible
- For new files, use the project's existing directory conventions (infer from `#[[file:...]]` references in design.md)
- For modified files, always use `#[[file:...]]` reference syntax
- If a path is uncertain, use a placeholder and note it: `src/TODO/confirm-path/feature.service.ts`

### Scope Enforcement

- Cross-check every task against the Out of Scope section in `requirements.md`
- Do not create tasks for anything listed as out of scope
- If a design component seems to require out-of-scope work, add a note rather than a task: `// Note: [X] is out of scope — stub only`

### Tests Task

Always include a tests task. It should cover:
- Unit tests for the business logic / service layer
- Integration tests for the API layer (if applicable)
- Reference the exact test file paths using the project's test file conventions

### Documentation Task

Always include a documentation task if the feature:
- Adds or modifies API endpoints (update OpenAPI/Swagger)
- Changes user-facing behaviour (update README or user docs)
- Introduces new architectural patterns (update architecture docs)

---

## Clarifying Questions (ask if needed)

1. Are there existing test patterns or test file locations to follow?
2. Should migrations be run automatically or manually reviewed before applying?
3. Are there CI/CD steps that need updating (e.g., new environment variables)?
4. Is there a specific deployment order required (e.g., DB migration before code deploy)?

---

## Quality Checklist

Before finalising, verify:

- [ ] Tasks are ordered bottom-up through architecture layers
- [ ] Every task has a clear title that names the layer or concern
- [ ] Every bullet point has an action verb and an exact file path
- [ ] Modified files use `#[[file:...]]` reference syntax
- [ ] Every task has a `_Depends on_` line
- [ ] No task covers work listed as Out of Scope in requirements.md
- [ ] A tests task exists covering unit and integration tests
- [ ] A documentation task exists if API or user-facing behaviour changes
- [ ] Task count is reasonable — not one giant task, not 20 micro-tasks
- [ ] File paths are consistent with the project's directory conventions
