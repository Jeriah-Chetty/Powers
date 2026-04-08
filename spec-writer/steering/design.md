# Steering: Generate design.md

## Purpose

This guide tells Kiro how to generate a `design.md` file from requirements, architecture context, and any other inputs. The output must give Kiro enough context to implement without making architectural decisions mid-task.

---

## Input Processing

Before writing, gather and analyse:

| Input | What to extract |
|---|---|
| `requirements.md` | Feature scope, user stories, constraints — drives what components are needed |
| Architecture steering files | Layer names, component types, naming conventions, dependency rules |
| Process diagrams / BPMN | Sequence flows, actors, decision points, async steps |
| System architecture docs | Existing services, integration points, infrastructure constraints |
| Screen designs | API shapes inferred from UI interactions, request/response data |
| Existing code references | Actual file paths, class names, interfaces to extend or modify |
| OpenAPI / GraphQL specs | Endpoint definitions, request/response schemas |

If the project has an architecture steering file (e.g., `application-architecture.md`), read it first and map all components to the correct layer and naming conventions defined there. If no architecture context is available, use generic layered terms (Controller, Service, Repository) and note that the user should confirm naming.

---

## Output Template

Generate `design.md` using exactly this structure:

```markdown
# Design: [Feature Name]

## Architecture Overview

[1-2 paragraphs. Describe the overall approach: which layers are touched, what new components are introduced, what existing components are modified, and any significant architectural decisions. Reference the project's architecture pattern if known.]

## Components

### New Components

| Component | Type | Responsibility |
|---|---|---|
| [ClassName] | [Layer/Type] | [Single-sentence responsibility] |

### Modified Components

| Component | File | Change |
|---|---|---|
| [ClassName] | #[[file:path/to/file]] | [What changes and why] |

## Data Model

### New Entities / Schema Changes

```[language]
// Describe the new or changed data structure
[entity or schema definition]
```

### Database Migrations

[Describe schema changes. Note whether migrations are additive (safe) or breaking (requires coordination).]

## API Design

### Endpoints

```
POST   /api/[resource]          - [purpose]
GET    /api/[resource]/:id      - [purpose]
PUT    /api/[resource]/:id      - [purpose]
DELETE /api/[resource]/:id      - [purpose]
```

### Request / Response Shapes

[For each endpoint, show the request body and response shape. Use the language/format appropriate to the project.]

## Sequence / Flow

```
[Actor] → [Component] → [Component] → [Data Store]
                ↓
          [External System]
```

[Describe the happy path step by step, numbered. Reference component names from the Components section.]

## Error Handling

| Layer | Error Condition | Response to Client |
|---|---|---|
| [Layer] | [What can go wrong] | [HTTP status + error shape] |

## Key Design Decisions

| Decision | Options Considered | Chosen | Reason |
|---|---|---|---|
| [Decision topic] | [Option A vs Option B] | [Chosen option] | [Why] |

## References

[List all relevant existing files using #[[file:...]] syntax]
#[[file:path/to/relevant/file]]
#[[file:path/to/another/file]]
```

---

## Generation Rules

### Architecture Adaptation

The design must reflect the project's actual architecture. Apply these rules:

**If an architecture steering file is present:**
- Map every new component to the correct layer (Front-End, Business Logic, Data — or whatever the project uses)
- Use the project's naming conventions exactly (e.g., `AccountDAOUsingJPA`, not `AccountRepository`)
- Respect dependency rules — never suggest a component that violates layer boundaries
- For Java/Spring Boot projects with the three-layer architecture: Controllers dispatch Commands, Handlers contain business logic, DAOs handle persistence

**If no architecture context is available:**
- Use generic layered terms: Controller, Service, Repository
- Add a note: "Confirm component names and layer conventions with your architecture docs"
- Still enforce the principle that business logic does not live in controllers or data access objects

### Components Table
- Every component that will be created or modified must appear in the table
- Type must be specific: Controller, CommandHandler, DAO, Entity, Worker, etc. — not just "class"
- Responsibility is one sentence — if you need more, the component is doing too much
- Modified components must use `#[[file:...]]` references with the actual file path

### Data Model
- Show the actual structure (interface, class, schema) in a code block
- Use the project's language and conventions
- If the project uses standard entity fields (id, version, createdAt, etc.), include them
- Note whether new tables need migrations and whether they're additive or breaking

### API Design
- Only include if the feature exposes or modifies an API
- Show all endpoints, not just new ones if existing ones are modified
- Request/response shapes must match what the UI or consumers actually need
- Infer shapes from screen designs if provided

### Sequence Flow
- Show the complete happy path from entry point to data store
- Use component names from the Components section — not generic terms
- If async (Kafka, Camunda), show the async boundary explicitly
- Keep it to one diagram — complexity belongs in the step-by-step description below it

### Key Design Decisions
- Every non-obvious architectural choice must have an entry
- "Options Considered" must have at least two real options
- "Reason" must be specific — not "it's better" but "shared across instances" or "avoids N+1 queries"
- This table stops Kiro from re-evaluating decisions during implementation

### References
- Include `#[[file:...]]` for every existing file that is relevant to implementation
- Typical references: existing controllers/handlers being extended, route files, auth middleware, OpenAPI specs, type definition files
- If you don't know the exact path, use a placeholder and note it: `#[[file:src/TODO/confirm-path]]`

---

## Clarifying Questions (ask if needed)

1. What is the project's architecture pattern? (e.g., three-layer, hexagonal, microservices)
2. Are there existing components this feature should extend rather than replace?
3. Are there performance or scalability constraints that affect the design?
4. Should this feature be synchronous or does it involve async processing (queues, workflows)?
5. Are there existing API contracts (OpenAPI, GraphQL) that must be followed?

---

## Quality Checklist

Before finalising, verify:

- [ ] Architecture Overview references the project's actual architecture pattern
- [ ] Every new component is in the New Components table with a specific type and single-sentence responsibility
- [ ] Every modified component has a `#[[file:...]]` reference
- [ ] Data model shows actual structure in a code block, not just a description
- [ ] API endpoints are listed with request/response shapes (if applicable)
- [ ] Sequence flow covers the complete happy path with named components
- [ ] Error handling table covers each layer
- [ ] Key Design Decisions table has at least one entry for every non-obvious choice
- [ ] References section lists all relevant existing files
- [ ] No business logic has leaked into the data layer description, and no infrastructure concerns into the business logic description
