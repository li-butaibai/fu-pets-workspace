---
name: requirements-to-acceptance
description: Turn a Feature objective, business context, and existing-system evidence into implementation-ready scope and testable acceptance criteria. Use during requirement analysis or solution design before technical design is finalized.
---

# Requirements to Acceptance

## Goal

Produce a shared delivery contract: what the Feature changes, what it explicitly
does not change, and how completion will be proven.

## Workflow

1. Read the Feature objective, `context/feature-context.md`, existing decisions,
   risks, and the current stage document.
2. Use `fabriq.cdrQuery` or `fabriq.codegraphSearch` when repository behavior is
   relevant. Do not infer existing implementation from names alone.
3. Separate confirmed facts, assumptions, explicit non-goals, and unresolved
   questions.
4. Convert every user-visible or system-visible requirement into
   Given/When/Then acceptance criteria.
5. For each criterion, name the evidence that can prove it: API response,
   browser behavior, repository test, runtime log, artifact, or human approval.
6. Write the result through `fabriq.writeDoc` or the current artifact contract.
   Update the task ledger only for the current stage.

## Quality Gate

- No requirement without a verifiable completion condition.
- No acceptance criterion based only on "code exists".
- No later-stage task list is pre-generated.
- Unknowns remain explicit; never invent business rules.
