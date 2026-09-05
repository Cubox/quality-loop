---
name: quality-loop
description: Explicitly invoked iterative codebase quality improvement workflow inspired by Desloppify, without requiring Desloppify or extra tooling. Use only when the user explicitly invokes `$quality-loop` or `quality-loop` by name. Do not infer this skill from broad cleanup, hardening, refactoring, technical-debt, code-quality, repository-improvement, or review requests.
---

# Quality Loop

## Overview

Use this skill for an evidence-driven improvement loop: inspect, queue, fix, validate, and rescan within the requested scope. Use the completion criteria for the active mode below.

The goal is concrete quality improvements supported by source inspection and repo-native validation, not a numeric score or a claim that the repository has no defects.

Simplification is often an improvement. Prefer removing unnecessary machinery over adding it. Optimize for clarity, correctness, and maintenance cost, not lines removed, test counts, coverage percentages, or finding volume. Leaving sound code alone is a valid outcome.

## Invocation Modes

Ordinary invocation improves the requested scope until its actionable queue is resolved and the ordinary stop gate passes. It does not require a repository-wide search or three clean sweeps.

Use long-running goal mode only when the user explicitly requests it, including invocation through `/goal`. Naming this skill alone does not create a goal or select goal mode.

### Goal Mode Contract

When invoked through `/goal` with only this skill name, treat the active goal as:

> Keep improving the current repo or scoped project for as long as there is concrete, valuable code-quality work to do. After each validated batch, actively look for the next independent issue instead of stopping.

Do not mark the goal complete after one fix, one clean command, or one reviewed area. One pass only proves the last batch; it does not prove the repo is clean.

In goal mode, completion requires the ordinary stop gate plus three consecutive, distinct discovery sweeps with no actionable findings:

1. A repo-native validation sweep.
2. A source-structure sweep across files not touched in the last batch, where available. If the entire scope was touched, review its contracts and call paths from a different angle and disclose this coverage limit; do not expand scope just to find untouched files.
3. A changed-area and duplicate-pattern sweep.

A fresh sweep adds a different kind of evidence or examines different coverage; repeating an unchanged command or search is not a new sweep. The validation sweep may reuse passing results for the current code and environment. If a sweep finds an actionable issue, resolve it before starting the three-sweep sequence again.

If one area is blocked, too risky, or low value, record the reason and move to a different independent area. Do not get stuck retrying the same item unless new evidence changes the plan.

## Core Loop

Repeat this cycle until the stop gate passes:

1. Define the scope.
2. Inspect the repo and its local instructions.
3. Build a short prioritized queue of concrete issues.
4. Fix the highest-impact issue or coherent batch.
5. Run the relevant validation.
6. Rescan the changed area and queue.
7. In goal mode, run a fresh discovery sweep following the goal-mode contract.
8. Stop when the criteria for the active mode pass.

Keep the queue small and live. Prefer fixing the next best thing over cataloging everything. For longer runs, keep a compact record of areas inspected, validation results, and deferred issues so discovery adds evidence instead of repeating work. Do not create permanent tracking artifacts unless requested.

## Step 1: Scope

Identify the coherent project or package to improve. In monorepos, handle one app/package/service at a time unless the user explicitly asks for the whole workspace.

Before changing code, read:

- Repo instructions: `AGENTS.md`, `CLAUDE.md`, `.cursor/rules`, package docs, or equivalent.
- Build/test entry points: `package.json`, `pyproject.toml`, `Cargo.toml`, `go.mod`, `Makefile`, CI files.
- Existing architecture docs if present.

Respect the user's explicit scope. If the scope is unclear but the repo structure makes a safe choice obvious, proceed with that choice and state it briefly.

Inspect the working-tree state before editing and distinguish existing changes from your own. Establish the relevant baseline with repo-native checks when practical; if unavailable, do not later label a failure pre-existing without evidence. Identify affected entry points, consumers, and external contracts before choosing a fix.

## Step 2: Inspect

Use repo-native truth before inventing checks.

Run or inspect the available commands for:

- Lint/format/type checks.
- Tests relevant to touched code.
- Build or compile checks.
- Static checks already configured in the repo.

Also inspect the code directly. Look for:

- Dead code, unused exports, stale compatibility paths, duplicated logic.
- Overlarge files/functions, confusing ownership, unclear boundaries.
- Inconsistent error handling, naming drift, weak typing, hidden side effects.
- Missing tests around behavior being changed, and existing tests that add maintenance cost without useful regression protection.
- Comments or docs that no longer match behavior.

Do not treat linter output as the whole problem. Use it as input to a broader engineering pass.

For long-running cleanup, rotate discovery focus between:

- Static output: lint, type, test, build, dead-code, dependency, or security tools already present.
- Search patterns: TODO/FIXME, deprecated names, duplicate helpers, broad `any`/unchecked casts, ignored errors, disabled tests, stale compatibility aliases.
- Hotspots: large files, high-churn modules, public APIs, error boundaries, persistence, auth, billing, concurrency, migrations.
- Tests and docs: behavior changed without coverage, low-value or redundant tests, stale examples, setup docs that no longer match commands.

## Step 3: Queue

Maintain a short working queue in the conversation or a scratch note if the task is long. Each item should include:

- `id`: stable short name.
- `evidence`: file/line, command output, or observed pattern.
- `impact`: why this matters.
- `plan`: the intended fix.
- `validation`: how to prove the fix.
- `status`: open, in progress, fixed, blocked, or intentionally deferred.

Queue an issue only when evidence shows a concrete consequence: incorrect behavior, meaningful duplication, a specific maintenance burden, or violation of an established project convention. File size, naming preferences, TODOs, or speculative improvements alone are not findings.

Prioritize demonstrated correctness and safety problems, then high-confidence simplifications and maintainability fixes. Weigh benefit against regression risk and validation effort; do not let easy cosmetic wins displace consequential issues. Group related issues when one coherent patch solves them cleanly. If behavior is ambiguous, inspect callers, docs, and history before changing it; ask only when the unresolved intent materially affects correctness.

When the queue empties, evaluate the stop gate for the active mode. In goal mode, run the distinct discovery sweeps; if they find actionable work, add the best item and continue.

## Step 4: Fix

Make the smallest coherent change that actually resolves the issue. Prefer existing repo patterns, helpers, and conventions.

For each fix, consider whether deletion, inlining, consolidation, or an existing helper solves it more clearly. Cut unnecessary abstractions, indirection, configuration, dependencies, and duplicated setup. Do not replace a little duplication with a generic framework unless the shared behavior and maintenance benefit are concrete.

Before removing apparently unused code or defensive branches, check runtime registration, configuration, generated consumers, and external contracts where relevant; no search hits alone do not prove something is unused. Preserve checks that enforce trust boundaries or meaningful failure handling. Update affected docs, config examples, and generated artifacts through repo-native commands when their source changes.

Avoid:

- Style churn unrelated to the queue.
- Suppressing warnings without fixing the cause.
- Keeping deprecated paths unless an external contract requires them.
- Large rewrites unless the current design blocks a clean fix.

If a fix reveals a better adjacent cleanup, add it to the queue instead of silently expanding scope.

If an item stalls, record what failed and why. Try a focused alternative only when evidence suggests it can help; otherwise defer it and pick an independent item. Revisit it only with new evidence. Do not work around an approval or safety boundary.

### Test usefulness

Evaluate tests in the inspected scope as code to maintain, not assets to preserve automatically. For each test added, changed, or considered for removal, identify the behavior or contract it protects and a plausible regression that would make it fail.

- Prefer observable outcomes, meaningful invariants, boundary cases, and failure paths. Mock external boundaries when needed, but exercise the real behavior under test.
- Rework tests that only confirm mock setup, mirror the implementation, assert incidental internal details, or use broad snapshots without meaningful assertions. Interaction assertions are useful when the interaction itself is a required contract.
- Consolidate redundant cases and remove tests for obsolete behavior or tests with no distinct regression value. Similar assertions at different layers can protect different wiring or contracts; compare failure modes, not just wording. Simplify fixtures and setup that obscure the behavior being checked.
- Before removal, inspect assertions and overlapping coverage. Preserve unique, useful protection by rewriting or replacing the test; record why outright deletion loses no required coverage. A small or simple test can still protect an important contract.
- Never delete or weaken a test merely because it fails, is inconvenient, or slows validation. Diagnose failures and fix flaky or expensive tests when they protect useful behavior.

## Step 5: Validate

Run validation after each coherent batch:

- Select checks that establish the changed behavior and satisfy the required gates for the touched area. Run narrow checks first when useful; do not add an overlapping check solely to follow a sequence.
- Reuse passing results while the relevant code, dependencies, configuration, and environment remain unchanged. Broaden or repeat validation when a new change or unresolved concern requires it.
- For a bug fix, prefer a focused regression test that fails on the original defect and passes with the fix when the repo has a suitable test setup. For behavior-preserving simplification, validate the relevant contract, including affected consumers; compilation alone does not establish runtime equivalence.
- If a validation command fails, classify it with evidence as caused by your change, pre-existing, environmental, or unresolved. Fix caused failures before moving on; do not hide them with weaker assertions or configuration.
- After test removal or rework, run the affected suite and check that useful regression protection remains. For new or rewritten assertions, verify they would detect the intended failure. If using a temporary fault, isolate it or precisely restore only your edit and rerun the affected checks; never leave deliberate faults in the final patch.

If validation cannot run, record exactly which command was skipped, why, and what remains unverified. Apply the stop gate's distinction between a qualified handoff and clean completion.

## Step 6: Rescan

After validation, inspect again:

- Confirm the original issue is resolved using the validation result or a targeted search not already covered. Do not rerun a passing check merely because this is the rescan step.
- Review the diff for accidental scope creep and net complexity: did this remove the original burden, or merely move it into new helpers, flags, fixtures, or fallback paths?
- Search for duplicate patterns that should receive the same fix.
- Check whether the change created cascade work.

If new concrete issues appear, queue them and continue.

## Stop Gate

### Ordinary invocation

- Every queued item is fixed or explicitly deferred with evidence and a reason; no known, safe, worthwhile in-scope fix remains unaddressed.
- Required repo-native validation passes. If checks cannot run or have proven unrelated failures, report a qualified handoff with exact gaps and residual uncertainty rather than a clean validation result. Failures caused by the change or whose cause remains unknown prevent completion.
- Review of the changed area and relevant duplicate patterns finds no further concrete issue to address in scope.
- Your patch contains only intended edits and preserves unrelated existing changes. Temporary faults and task-created debugging artifacts are gone.

### Long-running goal mode

Also complete the three distinct clean discovery sweeps from the goal-mode contract, using its alternative when no untouched area exists within scope. A validated fix alone is not goal completion.

If only blocked or deferred issues remain, report them and the reason work cannot usefully continue. Deferral is not resolution: do not call that a clean result or mark an active goal complete while required work remains, including required validation. Optional work explicitly excluded from the goal does not prevent completion; disclose that exclusion. Follow the active goal tool's rules for blocked status.

Stop searching when the applicable gate passes. Do not invent speculative objections to prolong the loop, and do not claim exhaustive coverage beyond the areas inspected.

## Final Response

Report:

- What scope was improved.
- The important changes and why they help, including the rationale for removed tests.
- The validation commands run and their result.
- Any deferred item or residual risk.

Keep the final concise unless the user asks for a detailed audit trail.
