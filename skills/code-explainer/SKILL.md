---
name: code-explainer
description: Use when opening or updating a PR, or writing a PR description, for a change that spans multiple files or has a non-obvious causal chain — any handoff where a human reviewer must rebuild the mental model behind the change, not just see which lines moved. Symptoms it prevents: PR bodies that list files, dive into per-cluster detail, assume the reader already knows the subsystem, and ship no diagram.
---

# code-explainer

## Overview

Agents generate correct code faster than humans can understand it. On an agent-driven codebase the bottleneck is no longer writing or even verifying the change — it is the human rebuilding the **mental model** behind it. A PR body that only says *what changed* leaves that reconstruction as unpaid work; the "why" is the part that decays from memory and is hardest to recover later.

**Core principle: an explainer builds the reader's model _before_ it shows the diff — concrete terrain before change, one concept over a file list, a diagram for the data flow.** The reader should be able to close the PR and re-derive the change from memory.

**Ground everything concretely.** The reader has never opened these files. For each thing you touch, answer the plain questions a human asks: **where is it used** (which screen/component/flow — name it), **how did it work before** (the actual prior mechanism), **what was wrong** (the concrete symptom), **why did it need fixing**, **how is it fixed / what is the new usage**. Never write a sentence that only makes sense to someone who already knows the internals.

**Calibrate to the zero-knowledge reader, not the subsystem owner.** The test is not "would a senior engineer on this team follow it" — it is **"would someone who has never opened this repo follow it".** Two rules follow, and they are the ones most often skipped:

- **The first paragraph must land without any codebase knowledge.** Open with the change a *user of the running app* would notice, in one plain sentence — "Clicking download used to dim the whole screen; now only the clicked button shows a spinner." Only after that does machinery appear. Never open on a meta sentence about the PR itself ("What shaped this PR is…", "There is one key idea here…"): the reader cannot evaluate that claim yet, so it reads as filler and pushes the real content down.
- **Define every in-house term at first use, in the same sentence.** Project-local vocabulary — coined names, internal state shapes, nicknames for UI behavior — is invisible to a new reader even when it is obvious to you. Terms like `requestIds`, "the global dim", "the tracker", "the gate", "the slice" all need a defining clause the first time: "When the array of in-flight request ids (`requestIds`) is non-empty, a translucent black layer covers the whole screen. This is referred to below as the global dim." If a term needs more than a clause, it needs its own short background paragraph.

This skill defines the *content* method only. The PR **wrapper** — release labels, the test-plan section, the QA gate — belongs to your repo's own PR conventions. This skill does not restate that wrapper; it fills the PR body with an explainer instead of a file list.

## When to Use

- Opening/updating a PR whose diff spans multiple files, shifts an interface, or fixes a non-obvious causal chain (crash, hang, race, argument shift, state-shape bug).
- Any change where a reviewer would otherwise have to reverse-engineer *why* it exists.

**Skip** (a plain one-line description is correct): single-file one-liners, pure formatting, mechanical rename/type-annotation with no logic change, dependency bumps.

## The Explainer Recipe

Produce these parts **in this order**. Parts 1 and 3–5 are always required; part 2 is conditional.

1. **One-line summary — the change a user sees.** One plain sentence describing what someone using the running app would notice, with zero internal vocabulary. Before/after in the same sentence when possible. If the change is invisible to users (types, dead-code removal, internal refactor), say so explicitly and state what it enables instead — "Behavior is unchanged. This is preparation that makes it possible to delete X in the next step."

2. **The unifying idea — conditional, only when one genuinely exists.** If two or more clusters truly share one root cause, or one concept makes the whole change click, state it in one concrete sentence and name that root: *"Both bugs have the same root cause: the `options` slot."* **If the change is simply several related edits in one area with no single "aha" — e.g. moving three unrelated dashboard fields off the global store — SKIP this. Do not manufacture an abstract "why these belong together" line; a forced insight reads as filler.** Place it *after* part 1, never before: an insight only lands once the reader knows what changed.

3. **Background / current behavior (concrete terrain).** Establish the world the diff edits, grounded in real names: which screen/component uses the thing, and the actual prior mechanism — "`DashBoard.tsx` called `getDashboard()` on mount, put the result in the global store, and `ContractCountTab` read it back with a selector." Never abstract; the reader must not need to already know the subsystem. **This is where in-house terms get defined**; a term first used in part 4 or 5 without a definition here is a defect.

4. **Concept diagram (almost always).** A `mermaid` or ASCII diagram of the data flow / causal chain / argument shift. For any change that moves where data comes from, or fixes a spatial or sequential chain, include it — prose alone hides these. Skip only for a genuinely flat, single-step change. **Rules for before/after diagrams — these are the difference between a diagram that is read and one that is skipped:**
   - **Two separate ```mermaid blocks, each under its own "Before" / "After" heading.** Never one diagram containing both as `subgraph`s. Subgraphs force the reader to hold two systems in one visual field and to read edge labels to tell them apart, and mermaid lays them out unpredictably (side-by-side or stacked depending on width).
   - **Same node names and same shape in both diagrams**, so the delta is visible by comparison rather than by re-reading. Only what actually changed should differ.
   - **`flowchart TD` for a sequential chain; `flowchart LR` only for 3 nodes or fewer.** Long `LR` chains overflow horizontally on most PR viewers.
   - **Node labels are short noun phrases, not sentences.** Put the explanation in the prose above the diagram; a label over ~25 characters means the diagram is carrying prose. Quote any label containing `(`, `/`, or `.`.
   - **One idea per diagram.** If before/after each need more than ~7 nodes, the change has two concepts — draw two pairs under separate headings.

5. **Literate diff by concept, not by file.** Walk the change as prose organized by **concept**. Group lines from different files that serve one idea together; split one file's lines across concepts if they serve different ideas. Each concept states the concrete problem it solves and the new usage, not just which lines moved. The reader reads top-to-bottom and ends with one model, not five file summaries.

Then fold parts 1–5 into the PR body, each concept still carrying its reason and its observable effect. Also write the explainer to a greppable in-repo location (e.g. `docs/explainers/YYYY-MM-DD-<topic>.md`) and commit it — the copy the team re-reads after the PR page has scrolled away.

## Register

Pick one register and hold it for the whole body. The rules below are language-independent; apply them in whatever language your team writes PR descriptions in.

- **One language, once.** If your team writes descriptions in a language other than English, write the body in that language only — do not ship a translated second copy that will drift. Keep the PR *title* in whatever form your release automation parses.
- **Full sentences only.** No noun-stop fragments ("Fixed.", "Guard.", "Inserted."). Every bullet is a sentence.
- **State observable behavior and its cause.** No hype, no rhetoric, no emphatic adjectives.
- **No figurative, poetic, or emotive language.** Banned: metaphor, personification, dramatization. Concrete offenders and their fix:

  | Instead of | Write |
  | --- | --- |
  | "leaves the request hanging forever" | "the promise is never resolved or rejected" |
  | "the dispatch gets swallowed" | "the action is not dispatched" |
  | "the signature lies" | "the declaration does not match the actual call sites" |
  | "they share a root" | "the root cause is identical" |
  | "a wild value shows up" | "an incorrect value is passed" |

- Code identifiers, technical terms, and diagram labels stay as-is; only the prose follows the register.

> Example of pinning a register concretely: a Korean-writing team may fix the body to 합쇼체 (`-습니다`), full sentences only, no 개조식 noun-stops. The point is not which register — it is that one is chosen and never mixed.

## Self-check before posting

Read your draft back as someone who has never seen this repo. Every "no" is a rewrite, not a note.

- [ ] Does the **first sentence** describe something a user of the app would see, with no internal vocabulary?
- [ ] Is **every** project-local term defined at first use? Scan every noun; if you cannot point at the defining clause, it is undefined.
- [ ] Are before/after diagrams in **two separate blocks** with matching node names?
- [ ] Does any node label exceed ~25 characters or contain a full sentence?
- [ ] Could the reader, having only read this, explain **why the obvious simpler fix was wrong**? That is usually the whole value of the explainer.
- [ ] Are the sections ordered so nothing forward-references a term or mechanism explained later?

## Worked Example

Diff: `call()` in `request.ts` dereferenced `options.byPassErrorHandling` without optional chaining, but callers omit `options`. Plus three call sites that dropped the `{}` options slot and so shifted every later argument by one position.

A file-listing PR body reports four files. The explainer instead:

> **What changed for the user:** requests that previously hung forever now fail with a visible error.
>
> **The unifying idea:** both clusters have the same root cause — call sites that do not honor the `options` slot in `post(api, data, options, actions, error)`.
>
> **Background:** `call()` is the shared core behind get/post/put/delete/form. Its third argument is `options`, the fourth is the success action, the fifth is the error action. `call()` reads `options.byPassErrorHandling` on both the success and failure paths. The signature declares `options` as required, but many call sites omit it, so the declaration does not match the actual call sites.
>
> **Before**
> ```mermaid
> flowchart TD
>   A["call() without options"] --> B["error path reads options.byPassErrorHandling"]
>   B --> C["TypeError inside executor"]
>   C --> D["promise never settles"]
>   D --> E["request hangs"]
> ```
>
> **After**
> ```mermaid
> flowchart TD
>   A["call() without options"] --> B["error path reads options?.byPassErrorHandling"]
>   B --> C["no TypeError"]
>   C --> D["promise rejects"]
>   D --> E["error surfaces to caller"]
> ```
>
> **By concept:**
> - *Make the signature match reality.* `options` becomes `options?` in get/post/put/delete/form and in `call()`. Runtime behavior is unchanged; this removes the false guarantee that misled the call sites.
> - *Guard the paths that read it.* Optional chaining on both the success and catch paths, and on the two progress callbacks. This is what stops the hang.
> - *Correct the argument shift.* Three call sites passed an action string into the `options` position, shifting later arguments by one. Inserting `{}` restores the intended positions.
> - *Prevent regression.* Three tests assert that an options-less call rejects rather than hangs on both server error and network failure.

Note the shape: the reader who has never opened `request.ts` still ends with one model — "the `options` slot was not honored, in two different ways" — and can explain why merely adding a `try/catch` would have hidden the argument shift instead of fixing it.

## Common Mistakes

| Mistake | Fix |
| --- | --- |
| Opening on a meta claim about the PR | Open on the user-visible before/after in one plain sentence |
| Using a project-local term with no definition | Define it in a clause at first use, in the background section |
| One diagram with `subgraph before` / `subgraph after` | Two separate ```mermaid blocks under "Before" / "After" headings, same node names |
| Node labels carrying a full sentence or a `<br/>` explanation | Short noun phrases; move the explanation to the prose above |
| Ordering by file | Order by concept; let one idea pull lines from many files together |
| Forcing a unifying-idea line when there is no real shared root | Skip part 2; go from the one-line summary straight to background |
| Abstract concept names the reader cannot place | Name the actual screen/component and the concrete prior mechanism |
| Dropping the diagram on a data-flow or where-used change | Include before/after data-flow diagrams; they are what the reader scans first |
| Assuming the reader knows the subsystem | Establish terrain (where it is used, how it worked) first |
| Restating the diff line by line | Explain the *idea* each line group serves plus the new usage, not the lines |
| Explaining only what you did, not why the simpler alternative failed | State the fix you rejected and the evidence that killed it |

## Quick Reference

User-visible one-liner → (unifying idea — only if a real shared root exists) → concrete terrain (where used, prior mechanism, term definitions) → **separate Before / After mermaid blocks** → concept-flow diff (problem + new usage), one register throughout → self-check → PR body → commit a copy to an in-repo explainers directory.
