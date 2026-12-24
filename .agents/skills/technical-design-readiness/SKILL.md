---
name: technical-design-readiness
description: Produce an implementation-ready technical design from confirmed requirements, repository evidence, API constraints, migration needs, and validation strategy. Use during technical design before implementation starts.
---

# Technical Design Readiness

## Goal

Make the implementation path concrete enough that another engineer or agent can
execute it without guessing architecture, file ownership, migration order, or
how the result will be verified.

## Workflow

1. Start from confirmed acceptance criteria and current-system evidence.
2. Use `fabriq.cdrQuery`, `fabriq.codegraphSearch`, and repo profiles to identify
   relevant entrypoints, modules, data stores, and cross-repository calls.
3. Define target modules, API / event / schema changes, data migration and
   rollback, failure handling, security implications, observability, and
   operational risks.
4. Map each design decision to an acceptance criterion or explicit non-goal.
5. Define implementation slices and the validation command for each slice.
6. Use `fabriq.writeDoc` to persist the design under the current artifact
   contract. Ask for human confirmation when a decision changes product scope,
   data semantics, or irreversible migration.

## Quality Gate

- No unresolved choice that blocks implementation is hidden as an assumption.
- Rollback and compatibility are addressed for persistent or API changes.
- Every major decision cites repository evidence or a stated requirement.
- The design identifies how validation will produce evidence.
