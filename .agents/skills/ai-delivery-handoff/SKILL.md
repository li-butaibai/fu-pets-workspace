---
name: ai-delivery-handoff
description: Turn a product goal and its evidence into a reviewable handoff for Codex, Qabirc, and an execution agent such as OMP, then verify the delivered result with tests, artifacts, UI/API/runtime observations, and real-agent evidence where claimed. Use for multi-agent Feature delivery or when a long AI conversation must become scoped executable work.
---

# AI Delivery Handoff

## Goal

Produce a delivery loop that another agent can execute without guessing the product
intent, source of truth, write boundary, acceptance condition, or required proof.

## Workflow

1. **Orient from current truth.** Read the Feature objective, stage documents,
   memory, task ledger, relevant ADRs, and repository entry points. Treat old plans
   and chat transcripts as evidence, not as the current contract.
2. **Frame the decision.** State the user problem, outcome, non-goals, risk level,
   and what a human must decide. Separate confirmed facts, inferences, and unknowns.
3. **Map the work.** Locate the smallest coherent change surface with
   `fabriq.codegraphSearch`, `fabriq.cdrQuery`, repo profiles, and direct code
   inspection. Name affected paths and existing behavior before proposing edits.
4. **Create the handoff.** Give the execution agent the contract below. Keep the
   execution scope narrow enough that a failure can be located and resumed.
5. **Execute inside the boundary.** Use the Feature worktree for code. Persist
   stage documents through the declared capability. Preserve human edits when
   regenerating or revising a document.
6. **Verify by evidence level.** Match every acceptance criterion to at least one
   executed proof. Re-run affected checks after fixes and report failures that
   remain outside the scope truthfully.
7. **Close the loop.** Return changed artifacts, evidence paths, unresolved risks,
   and the next human decision. Promote only stable reusable lessons into rules,
   ADRs, knowledge, or Skills.

## Handoff Contract

| Field             | Required content                                                                      |
| ----------------- | ------------------------------------------------------------------------------------- |
| Objective         | The observable product or engineering result                                          |
| Non-goals         | Scope intentionally excluded                                                          |
| Context refs      | Current requirement, design, ADR, source paths, prior decisions                       |
| Evidence map      | Fact, inference, unknown, and source for each important claim                         |
| Write scope       | Feature, repo/worktree, and allowed paths                                             |
| Acceptance        | Conditions a human can judge                                                          |
| Required proof    | Tests, artifacts, UI, API, runtime, or real-agent evidence                            |
| Stop conditions   | Ambiguity, permission, irreversible action, conflicting evidence, or exhausted budget |
| Execution profile | Backend/model selector, timeout, and budget when supported by runtime                 |
| Return contract   | Diff summary, evidence, failures, unknowns, and requested decision                    |

Do not place volatile model display names in the task. Resolve selectors through
the runtime's model catalog and record the actual backend/model/session used.

## Evidence Ladder

- **Targeted tests** prove a rule or path, not the whole product path.
- **Disk artifacts** prove state and schema, not user behavior.
- **UI/API/runtime observations** prove the exercised path, not the packaged or
  real-agent path.
- **Real ACP/agent, packaged app, CI, and release checks** prove the claimed
  production-like path.

State the highest level actually exercised. A mock or isolated workspace cannot
support a claim about the real agent or real runtime.

## Stop and Escalate

Stop before consequential writes when the target dimension is unclear, a required
source is missing, two authoritative sources conflict, a migration is irreversible,
or the result would exceed the allowed scope or budget. Return the exact missing
decision; do not silently fill it with an assumption.

## Quality Gate

- The execution agent did not need to infer product intent or write scope.
- Every completion claim names fresh evidence and its level.
- `done` has an existing non-empty artifact; unexecuted work is `skipped` with a reason.
- Generated content preserves human edits unless replacement was explicitly chosen.
- The result is resumable from structured state rather than a private chat.
