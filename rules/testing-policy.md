# Testing Policy

## When to Write Tests

Write tests ONLY when the logic meets ALL of these criteria:

1. **Breaks silently** — bug won't be caught by visual QA or build errors
2. **Has real branching** — multiple code paths, edge cases, or null guards
3. **Low mock cost** — pure functions or simple fetch mocks, not full React Query + Context setup

## When NOT to Write Tests

- UI components (visual breakage is immediately obvious)
- Simple formatters, color mappings, style lookups (switch/map level complexity)
- Constants, config files, type definitions
- Thin wrapper hooks that just delegate to context or React Query
- **E2E tests follow the same rules** — an E2E test whose setup is >50% `page.route()` mocks is testing the mock, not the system. Prefer real backend integration or delete

## Modifying Existing Tests

**Default mode is ADD, never EDIT.** Existing tests encode behavior the team has already agreed on; silently rewriting them turns the test suite from a guardrail into a yes-man.

- When you need to cover new behavior, **add new `it`/`describe` blocks** alongside the existing ones. Do not rewrite existing tests to fit the new shape.
- If a code change causes an **existing test to fail**, STOP. Do not edit the test to make it pass. The failure is a signal — either the change is wrong, or the test's expectation is genuinely outdated.
    - Surface the failure to the user explicitly: which test, what it asserted, what the new behavior produces, and which interpretation you think is correct.
    - Wait for the user's call before touching the test. Two valid resolutions:
        1. The change is wrong → revert the production code.
        2. The expectation is outdated → user authorizes the test edit, then update.
- The only edits that don't need this conversation: **non-behavioral cleanup** (rename a fixture variable, fix a typo in a description string, dedupe a helper). If it changes what's asserted or which inputs are exercised, ask.

This rule exists because passing tests after a silent rewrite _look_ like proof the change is safe, but they actually prove nothing.

## Test Priority by Category

| Priority   | Category                       | Definition                                                                                          |
| ---------- | ------------------------------ | --------------------------------------------------------------------------------------------------- |
| **Must**   | Security boundaries            | Anything that prevents unsafe operations (open redirect, XSS sanitization, auth checks, CSRF)       |
| **Must**   | API client core                | Network adapter behavior — retry, timeout, token refresh, error normalization                       |
| **Must**   | Business filter/sort logic     | Rules that decide what data appears or in what order                                                |
| **Must**   | Data transformation pipelines  | Pure functions that convert one shape to another, especially with branching or null handling        |
| **Should** | Domain-specific formatters     | Formatters with branching or null guards (currency, percentages, conditional units)                 |
| **Skip**   | Pure presentational utilities  | Formatters, color/style maps, constant lookups — anything at switch/map complexity with no branches |
| **Skip**   | UI components and animations   | Visual breakage caught by review; behavior covered by integration tests if needed                   |
| **Skip**   | Display-only string transforms | One-way formatters with no branches and no null handling                                            |

> Categories define _what kind of code qualifies_, not which specific functions are members. Decide membership at the call site by checking the function against the category definition.

## Test Structure

- Co-locate test files with source: `foo.ts` → `foo.test.ts`
- Use Vitest (`describe`/`it`/`expect`)
- Mock `fetch` with `vi.fn()` for API tests
- Use `vi.useFakeTimers()` for time-dependent tests
- Prefer `renderHook` from `@testing-library/react` for hook tests

## Edge Case Checklist

Before marking a test suite complete, verify:

- [ ] null/undefined inputs handled
- [ ] NaN passthrough checked (NaN passes `== null` guard)
- [ ] Error response with `error` field (not just `message`)
- [ ] Non-JSON error bodies (HTML from proxy/CDN)
- [ ] All-null data from API failures (crash safety)

## Run Command

```bash
yarn test                    # all tests
yarn test path/to/file.test.ts  # single file
yarn test --reporter=verbose    # detailed output
```
