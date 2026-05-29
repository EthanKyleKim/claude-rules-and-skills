# Testing Fundamentals

Universal principles for writing good unit tests. Pairs with the project's testing policy (which decides _when_ to write a test) by answering _how_ to write one well.

## F.I.R.S.T. — five properties of a good test

| Property            | Meaning                               | Symptom when violated                          |
| ------------------- | ------------------------------------- | ---------------------------------------------- |
| **F**ast            | Runs in milliseconds                  | Slow tests get skipped → guardrail dies        |
| **I**ndependent     | No order or shared-state dependency   | One break cascades, flakiness creeps in        |
| **R**epeatable      | Same result regardless of environment | Time/network/random dependency causes flakes   |
| **S**elf-validating | Pass/fail is unambiguous              | "Looks right in console" is not a test         |
| **T**imely          | Written close to (or before) the code | Late tests just confirm the bug-laden behavior |

## AAA — Arrange / Act / Assert

One test = three blocks, in order. Don't intermix.

```ts
it('returns null when input is empty', () => {
    // Arrange — set up inputs/state
    const input = '';

    // Act — call the unit under test (ideally one line)
    const result = parse(input);

    // Assert — single logical verification
    expect(result).toBeNull();
});
```

**Anti-patterns**: assertions inside the Act block, 50-line Arrange, multi-line Act with side effects.

## Test behavior, not implementation

| ❌ Implementation test                          | ✅ Behavior test                          |
| ----------------------------------------------- | ----------------------------------------- |
| Asserts on `spy.toHaveBeenCalledWith(...)` only | Asserts on the returned/observable result |
| Calls private functions directly                | Calls only the public API                 |
| Inspects internal state fields                  | Inspects observable outputs               |

**Litmus test**: refactor the implementation without changing behavior. If the test still passes, it's a behavior test. If it fails, it's coupled to the implementation.

## Name tests like a spec

Pattern: `should + outcome + when + condition` — or `given / when / then`.

```
✅ shouldReturnNullWhenInputIsEmpty
✅ returnsZeroForNegativeBalance
✅ throwsValidationErrorOnMalformedEmail

❌ test1
❌ parseWorks
❌ edgeCase
```

A failing test name should be enough to understand what broke without reading the test body.

## One concept per test

Not a strict "one assertion per test" — but one **failure reason** per test.

```ts
// ❌ Verifies many concerns at once — ambiguous on failure
it('parses user', () => {
    expect(user.name).toBe('foo');
    expect(user.age).toBe(20);
    expect(user.email).toMatch(/@/);
    expect(api.call).toHaveBeenCalled();
});

// ✅ Each test pinpoints one cause
it('extracts name from payload', ...)
it('coerces age to number', ...)
it('validates email format', ...)
```

## Derive edge cases methodically

Don't guess — use formulas:

- **Equivalence partitioning**: split the input domain into classes (negative / zero / positive; empty / short / long)
- **Boundary value analysis**: probe boundary ±1 (`0`, `1`, `MAX`, `MAX+1`)
- **Null/undefined/NaN/empty array**: the four-way trap is the most-missed bucket
- **Error path**: testing only the happy path is the most common omission

## Mock at the boundary, never inside

| ✅ Mock                        | ❌ Don't mock                       |
| ------------------------------ | ----------------------------------- |
| HTTP / DB / file system        | Helper functions in the same module |
| Time (`vi.useFakeTimers()`)    | The function under test             |
| External SDKs / 3rd-party APIs | Your own business logic             |
| Random / UUID generation       | Pure data transformers              |

**Litmus test**: if a test setup is >50% mock construction, the unit boundary is wrong — either move the test to integration scope, or shrink the unit.

## No logic in tests

```ts
// ❌ Loops/conditions in tests introduce bugs in the tests themselves
items.forEach((item) => {
    if (item.type === 'A') expect(item.value).toBe(1);
    else expect(item.value).toBe(2);
});

// ✅ Spell each case out — table-driven
it.each([
    { type: 'A', expected: 1 },
    { type: 'B', expected: 2 }
])('returns $expected for type $type', ({ type, expected }) => {
    expect(handle({ type })).toBe(expected);
});
```

A test should be **obviously correct**. The smarter the test, the lower its trustworthiness.

## Red → Green → Refactor (the real TDD cycle)

```
1. RED   — write a failing test first (and watch it fail)
2. GREEN — write the smallest code that turns it green
3. REFACTOR — clean up while keeping it green
```

**Skipping RED is the most common cheat**: a test written _after_ the code merely confirms what was just written. Always make the test fail at least once to prove it actually verifies something.

For agentic coding, the RED step doubles as a guardrail — it forces the agent to generate a falsifiable target before writing the implementation.

## What NOT to test

Knowing what to skip is part of the skill:

- ❌ The language / framework itself (`Array.map` already works)
- ❌ Internals of third-party libraries (trust their test suite)
- ❌ Trivial getters / setters / constants
- ❌ UI visual structure (cover with visual tests, not unit tests)
- ❌ Specs that change weekly (test maintenance cost > value)
