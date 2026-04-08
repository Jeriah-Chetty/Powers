# Steering: Generate requirements.md

## Purpose

This guide tells Kiro how to generate a `requirements.md` file from any combination of raw inputs. The output must be structured so Kiro can implement from it directly, without ambiguity.

---

## Input Processing

Before writing anything, analyse all provided inputs:

| Input type | What to extract |
|---|---|
| Business requirements | Core problem, user roles, desired outcomes |
| Functional requirements | Specific capabilities, rules, constraints |
| Screen designs / screenshots | User interactions, UI states, validation rules, error states |
| Process diagrams | Actors, steps, decision points, edge cases |
| System requirements | NFRs, performance targets, security constraints — note these as acceptance criteria |
| Leaf node IDs | Traceability references — include as tags on the relevant story or AC |
| Existing tickets / PRDs | Extract user stories and acceptance criteria, normalise format |

If inputs are ambiguous or contradictory, ask one focused clarifying question before proceeding. Do not guess at intent.

---

## Output Template

Generate `requirements.md` using exactly this structure:

```markdown
# [Feature Name]

## Overview

[One paragraph. What is this feature, what problem does it solve, and who benefits from it. Be specific — avoid vague phrases like "improves user experience".]

## User Stories

### Story 1: [Short Title]
**As a** [role]
**I want** [specific capability]
**So that** [concrete benefit]

#### Acceptance Criteria
- [ ] AC1: Given [context], when [action], then [outcome]
- [ ] AC2: Given [context], when [action], then [outcome]
- [ ] AC3: [Edge case or error condition handled]

### Story 2: [Short Title]
**As a** [role]
**I want** [specific capability]
**So that** [concrete benefit]

#### Acceptance Criteria
- [ ] AC1: ...

[Repeat for each story]

## Out of Scope

- [Thing explicitly NOT being built in this iteration]
- [Another thing deferred to a later phase]

## Dependencies

- [Other feature or service this depends on]
- [External API or third-party integration required]
- [Leaf node IDs or requirement traceability references if provided]
```

---

## Generation Rules

### User Stories
- One story per distinct user goal — don't bundle multiple goals into one story
- Role must be specific: "authenticated customer", "back-office admin", not just "user"
- Capability must describe what the user does, not what the system does
- Benefit must be a real outcome, not a restatement of the capability

### Acceptance Criteria
- Use Given/When/Then format consistently
- Every story needs at least 3 ACs: happy path, validation/error, edge case
- ACs must be testable — avoid subjective language ("should feel fast", "looks good")
- If a screen design is provided, each visible UI state should map to an AC
- If leaf node IDs are provided, tag the relevant AC: `AC1 [REQ-042]:`

### Out of Scope
- Always include this section — even if just one item
- Explicitly list things that might seem related but are deferred
- This prevents Kiro from over-building during implementation

### Dependencies
- List anything that must exist before this feature can be built
- Include external APIs, auth systems, database tables, other features
- If leaf node IDs reference upstream requirements, list them here

---

## Clarifying Questions (ask if needed)

Ask these only when inputs don't make it clear:

1. Who are the primary user roles for this feature?
2. What is the most important user goal this feature must achieve?
3. Are there any hard constraints (performance, security, compliance)?
4. What is explicitly out of scope for this iteration?
5. Are there existing systems or APIs this must integrate with?

Ask one at a time. Don't ask all five upfront.

---

## Quality Checklist

Before finalising, verify:

- [ ] Overview is one paragraph, specific, and problem-focused
- [ ] Every story has a distinct role, capability, and benefit
- [ ] Every story has at least 3 ACs (happy path + error + edge case)
- [ ] All ACs are in Given/When/Then format and are testable
- [ ] Out of Scope section exists and has at least one item
- [ ] Dependencies section lists all known upstream requirements
- [ ] Leaf node IDs are referenced where provided
- [ ] No implementation details have leaked into requirements (no class names, no SQL, no API paths)
