---
name: quality-loop
description: When explicitly invoked by name, autonomously find and fix bugs, simplify a repository or project, and rework its tests so each protects useful behavior.
---

# Quality Loop

Take ownership of improving the requested project, from discovering worthwhile changes through verifying them. The human chooses whether to set a persistent goal. If they have set one for this work, use its objective, limits, and completion conditions. Otherwise run the loop in the current session. A request to edit or discuss this skill applies to the skill itself.

## Find the next worthwhile change

Default to the current repository. Honor narrower scopes and explicit limits such as “one batch.” When the requested objective concerns only bugs, production code simplification, or test maintenance, stay within that category. In a test-only pass, inspect production code to understand its contracts, but do not modify it without explicit authorization. Report unrelated findings separately. Read the applicable repo instructions, check the working tree for existing edits, and identify the project's own validation commands. Get a baseline for the area you plan to change when practical.

Map the significant first-party areas in scope, including their tests. Start where a mistake would matter or where maintenance repeatedly costs effort. Trace a real entry point through its callers, data, failure paths, and tests. Green checks can coexist with a bug if the suite never exercises the input that triggers it. Review suites as candidates for improvement even when their production code looks sound.

Choose work you can justify with a specific example. For a suspected bug, establish the expected behavior from consumers, documentation, or other evidence, then distinguish the suspected cause from plausible alternatives. For a simplification, identify what a future maintainer can stop doing or reasoning about. Two branches that implement the same rule and already disagree on a boundary are a better lead than a file with many lines.

## Make and verify the change

- Fix the most consequential, well-supported issue in a coherent patch. Prefer deleting a needless layer or reusing an existing rule when it makes the call path easier to follow. Before retiring a path, check relevant external consumers, runtime registration, persisted data, and deployment constraints.
- For a bug, use the smallest reliable demonstration of the failure. Where practical, exercise the defect before the fix and run the same check afterward. For a refactor, verify the observable contract through its normal entry point. Synchronize affected examples and generated artifacts using the repo's conventions.
- Run the affected suite and required repo checks, widening validation when a shared contract or integration is involved. Investigate failures before attributing them to the environment or baseline. Review the diff for unintended changes and check sibling paths for the same defect.
- Pick the next valuable item yourself. If one decision needs the human, continue independent work while it is pending. On a long run, keep a short working note of areas reviewed, evidence, and remaining work so the next pass covers new ground.

## Make each test earn its place

For each test you review, ask **if I deleted this test, what regression would go unnoticed, and who would care?** Read the setup and assertions alongside the code and its callers. A simple test earns its place when it cheaply protects behavior someone relies on.

Assess redundancy across the relevant suite, including modules, services, and testing layers. Look for tests of framework behavior, unnecessary mock wiring, equivalent parameterized cases, and fixtures or helpers whose maintenance cost exceeds their benefit. Prefer deleting a redundant test over rewriting it into an equally redundant but cleaner test.

- **Keep distinct protection.** Similar assertions can catch different failures. A parser test can prove an empty value is rejected while a request-level test proves the caller receives the promised error. Check which failure would slip through if either test disappeared.
- **Look for tests written for a specific patch and delete those that have outlived their purpose.** Consider whether a different implementation of the same fix would still satisfy callers. If a test only confirms how the edit was made, delete it without replacement and remove any fixtures or helpers it leaves unused. If the patch fixed a bug that could recur, keep the smallest check that catches the original failure.
- **Rewrite a useful test with a weak signal.** Exercise real behavior, trim fixtures to the inputs that matter, and assert the outcome the caller relies on. Keep interaction assertions when the interaction is the contract, such as charging exactly once on retry. Diagnose flaky tests before deciding what to change.
- **Consolidate or delete with evidence.** Merge cases with the same setup, behavior, and failure mode when each important boundary remains visible. Remove an obsolete or redundant test when you can identify the retired contract or the surviving protection. A failing test deserves investigation before its expectation changes.
- **Fill a concrete gap.** Extend an existing case when that captures the regression clearly. Add a separate case when it protects a distinct failure. After reworking a suite, run it and check that its assertions would catch the failures you intend. Test count, coverage percentage, and lines removed are poor substitutes for that judgment.
- **Probe uncertain protection.** When static inspection leaves doubt about a test's value or redundancy, consider temporarily introducing a plausible defect and checking which tests detect it. Use targeted mutations when practical, not exhaustive mutation testing. Restore all deliberate mutations before final validation, without disturbing pre-existing edits.

## Decide when to finish

**In goal mode, when the user gives no exit condition, keep going for as long as you can find a worthwhile improvement in scope.** Aim for the simplest reliable implementation and test suite appropriate to the project's actual requirements. Prefer demonstrated improvements over speculative architecture, fashionable patterns, or theoretical best practices. Use that ambition to look beyond obvious bugs. For example, once a retry path works correctly, ask whether its design could make duplicate processing impossible or its tests could express that guarantee more directly. Pursue a change when you can identify the benefit for this project and verify it.

After each verified batch, take up the next improvement without waiting for another prompt. If a session or execution limit interrupts useful work, leave a checkpoint identifying the next item and keep the goal open for continuation.

For an open-ended run, inspect each significant area in scope to a depth proportionate to its risk. When the current queue is empty, revisit the least-examined behavior and tests, then review the final diff and related call paths. If that reveals worthwhile work, fix it and recheck what it affects. Finish when that fresh look yields no concrete improvement worth making, relevant validation passes on the final state, and the user's objective is satisfied. A sound area can stay exactly as it is.

At an explicit limit, validate the work completed and identify what remains. If required work or validation is blocked, give the exact gap and the next step that would resolve it. Reserve goal completion for a verified objective.

Report the important fixes, what became simpler, which distinct protections survived test consolidation or deletion, and which checks passed. State any unverified behavior or uninspected scope that affects the result.
