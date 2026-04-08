---
name: "spec-writer"
displayName: "Spec Writer"
description: "Transforms any combination of inputs — business requirements, screenshots, process diagrams, system architecture, functional specs, or leaf node IDs — into structured Kiro spec files optimised for agent-driven development."
keywords: ["spec", "requirements", "design", "tasks", "documentation", "spec-driven", "kiro"]
author: "Your Team"
---

# Spec Writer

## Overview

Spec Writer takes raw, messy, multi-format inputs and produces three clean spec files that Kiro can read and implement from directly:

- `requirements.md` — user stories, acceptance criteria, out-of-scope, dependencies
- `design.md` — architecture, components, data model, API design, sequence flows, key decisions
- `tasks.md` — ordered implementation tasks with explicit file paths, `#[[file:...]]` references, and dependency chains

The power is stack-agnostic. It adapts to whatever architecture and technology the project uses, inferring conventions from context (existing steering files, code references, or user-provided architecture docs).

## Accepted Input Formats

Spec Writer handles any combination of:

| Input Type | Examples |
|---|---|
| Business requirements | Word docs, emails, Confluence pages, bullet lists |
| Functional requirements | Feature specs, PRDs, user stories in any format |
| Screen designs | Screenshots, Figma links, wireframe descriptions |
| Process diagrams | BPMN diagrams, flowcharts, sequence diagrams |
| System architecture | Architecture docs, ADRs, steering files |
| System requirements | NFRs, SLAs, performance targets, security constraints |
| Leaf node IDs | Requirement IDs, ticket numbers, traceability references |
| Existing code | File paths, class names, API contracts, OpenAPI/GraphQL specs |

## How to Use

1. Attach or paste your inputs into the chat
2. Tell Kiro: "Generate a spec for [feature name]" or "Write the spec docs for this"
3. Kiro will ask clarifying questions if inputs are ambiguous, then generate all three files

You can generate all three files at once, or one at a time:
- "Generate requirements.md for this feature"
- "Now generate design.md"
- "Generate tasks.md based on the design"

## Available Steering Files

Load these on-demand for detailed generation guidance:

- **requirements** — Template, rules, and generation workflow for `requirements.md`
- **design** — Template, rules, and generation workflow for `design.md`
- **tasks** — Template, rules, and generation workflow for `tasks.md`

## Stack Adaptation

When generating design docs, Spec Writer adapts to the project's architecture:

- If a steering file describing the architecture exists (e.g., `application-architecture.md`), it will be used to map components to the correct layer names and patterns
- If no architecture context is available, Spec Writer uses generic layered architecture terms and asks the user to confirm component names
- Always prefer concrete file paths and class names over abstract descriptions

## Key Principles

- `#[[file:...]]` references in design and tasks give Kiro live codebase context — always include them where files are known
- Tasks must have explicit file paths so Kiro knows exactly what to create or modify
- `_Depends on_` chains let Kiro sequence work correctly
- Out-of-scope section in requirements prevents over-building
- Design decisions table stops Kiro from second-guessing choices mid-implementation
