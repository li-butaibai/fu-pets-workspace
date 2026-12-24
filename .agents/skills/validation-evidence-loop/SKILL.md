---
name: validation-evidence-loop
description: Convert acceptance criteria into executable validation, run it inside the Feature workspace, diagnose failures from real evidence, and record a trustworthy pass/fail result. Use during implementation and acceptance.
---

# Validation Evidence Loop

## Goal

Replace "tests probably passed" with reproducible commands, observed results,
and artifact evidence that a human can audit.

## Workflow

1. Read `tests/testability.md`, the task ledger, and the implementation diff.
2. Ensure every critical acceptance criterion maps to at least one case.
3. Use `fabriq.validationGenerateCases` when cases are missing.
4. Prefer the repository's own test command for repo-test cases. Run inside
   `features/<feature>/repos/<repo>/`.
5. After code changes, use `fabriq.devLoop` for runtime-driven Features, then
   `fabriq.validationRun` for the full selected case set.
6. On failure, capture the failing command and concise output, identify the
   first real failure, fix the root cause, and rerun.
7. Record skipped cases as skipped with a reason. Never convert unavailable
   runtime or missing credentials into a pass.

## Quality Gate

- A green result contains at least one executed passing case.
- The latest source revision is covered unless the report states why not.
- Failures and skips retain evidence and next actions.
- Completion claims cite fresh command output.
