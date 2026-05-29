---
name: running-review-campaigns
description: Use when asked to review, audit, or improve a codebase across multiple dimensions (bugs, security, performance, quality, maintainability) and then apply many fixes — any task that means "find and fix a large batch of issues", act on a broad code review, or harden/clean up a project wholesale.
---

# Running Review-and-Fix Campaigns

## Overview

A review-and-fix campaign is not "list problems, then change a lot of files." It is a pipeline with two non-obvious disciplines: **every finding is a hypothesis until verified against the real code**, and **the fixes ship as several small conflict-free units, never one mega-change**.

Core principle: **The batch that fixes the most is worthless if it's wrong, unreviewable, or self-conflicting. Optimize for verified + landable, not for volume.**

## The campaign loop

```dot
digraph campaign {
    rankdir=TB;
    "Find: fan out by dimension" [shape=box];
    "Verify EACH finding vs real code" [shape=box];
    "real?" [shape=diamond];
    "Drop (false positive)" [shape=box];
    "Scope ONCE with human: which to apply + branching" [shape=box];
    "Partition into file-disjoint units" [shape=box];
    "Apply + verify each unit" [shape=box];
    "Integration check: units merge clean + combined green" [shape=box];

    "Find: fan out by dimension" -> "Verify EACH finding vs real code";
    "Verify EACH finding vs real code" -> "real?";
    "real?" -> "Drop (false positive)" [label="no / can't confirm"];
    "real?" -> "Scope ONCE with human: which to apply + branching" [label="yes"];
    "Scope ONCE with human: which to apply + branching" -> "Partition into file-disjoint units";
    "Partition into file-disjoint units" -> "Apply + verify each unit";
    "Apply + verify each unit" -> "Integration check: units merge clean + combined green";
}
```

## The disciplines (each earned from a real failure mode)

1. **Verify every finding before accepting it — a finding is a hypothesis.** Reviewers (human or LLM) emit plausible-but-wrong findings. Before accepting one, open the cited code and answer: *Is there already a mechanism that handles this? Is this an "allowed exception" the rule explicitly carves out? Is the blast radius actually nil?* Drop anything you can't confirm. Expect a real false-positive rate (~3% in practice) — surfacing zero rejects means you didn't verify. Use independent adversarial verification (a separate pass that tries to *refute* the claim), not the finder confirming itself.

2. **Never apply a large batch as one change — partition into file-disjoint units.** A 50-file mega-commit is unreviewable AND maximizes merge conflicts — the very thing a "reduce churn" campaign is supposed to prevent. Group fixes so each unit touches a disjoint set of files; assign any shared file to exactly ONE unit. Each unit becomes its own branch/PR, independently mergeable. (To execute the units in parallel, see `parallel-refactor`.)

3. **Prefer the fix that breaks the fewest tests and touches the fewest files.** The root-cause fix (e.g. converging several readers onto one source of truth) is usually cleaner AND safer than a surface patch (e.g. broadcasting writes to every divergent copy). When two fixes are equivalent in correctness, pick the one with the smaller blast radius.

4. **When a fix requires changing a test that encodes current behavior, STOP and surface it — do not silently rewrite.** A green suite after a silent test rewrite proves nothing. Name the test, what it asserted, what the new behavior produces, and ask: is the change wrong, or is the test's expectation outdated? Only edit the test after that's answered. (A test that asserts a *vulnerable* or *buggy* output "documents known behavior" is exactly this case — flag it, don't quietly flip it.)

5. **Scope once, then execute autonomously.** The human's call is *which findings to apply and how to branch them* — make that one decision explicitly, up front. After that, don't re-prompt between units; note risks and proceed.

6. **Don't stack speculative optimizations.** Apply the structural, certain wins (memoize a context value, hoist a hook out of a hot loop, gate an animation on visibility). Defer "might help" micro-optimizations to measurement rather than shipping five unproven changes "just in case."

7. **Verify the unit AND the integrated whole.** Per-unit green (typecheck/lint/test/build) is necessary but not sufficient. Before declaring done, prove the units **merge into the base with zero conflicts** and that the *combined* tree still typechecks/tests/builds — that's what actually catches cross-unit collisions.

## Red flags — STOP

- "I'll put all the fixes in one branch/commit." → Partition by disjoint files first.
- "The finding looks right, I'll just fix it." → Open the code and try to refute it first.
- "This test now fails, I'll update it to match." → Surface it; the failure is a signal, not a chore.
- "I verified each branch, so the set is fine." → Run the integration merge + combined build.
- "Let me ask the human about each fix." → Scope once; then proceed.
- Reporting 0 false positives from a large finding set → you skipped verification.

## Common mistakes

| Mistake | Consequence | Instead |
| --- | --- | --- |
| Trusting raw findings | Ship plausible-but-wrong fixes; visual/logic regressions | Adversarially verify each vs real code |
| One giant change | Unreviewable; merge conflicts; all-or-nothing risk | Disjoint units → independent PRs |
| Silent test rewrite | False confidence; loses a real guardrail | Surface the conflict, get the call |
| Per-unit verify only | Cross-unit collisions slip through | Add an integration merge + combined gate |
| Stacking speculative perf | Complexity with no measured benefit | Structural wins now; speculative → measure |

## Real-world impact

A campaign run this way turned 91 raw findings into 88 verified (3 refuted as false positives), landed as 6 file-disjoint branches that merged into the base with **zero conflicts** and a green combined build — instead of one sprawling, conflict-prone, partly-wrong change.
