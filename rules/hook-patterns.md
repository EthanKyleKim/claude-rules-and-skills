---
paths:
    - 'src/hooks/**/*.ts'
    - 'src/features/**/use*.ts'
    - 'src/features/**/use*.tsx'
---

# Hook Patterns

Rules for custom React hooks.

## Shared vs Feature Hooks

- **Shared hooks directory** (e.g., `src/hooks/`): hooks used by 2+ features. Generic behavior/UI logic only
- **Feature directory** (e.g., `src/features/<name>/`): feature-specific hooks. Data fetching hooks (`use*Data.ts`) always live alongside their feature

Before creating a new shared hook, search for existing ones to avoid duplicates:

```bash
rg 'export.*use[A-Z]' src/hooks/
```

## Naming

- `use` prefix always
- Data hooks: `use*Data.ts` — co-located with feature
- Behavior hooks: `use<Action>.ts` — verb describes what it does
- Media query hooks: `useIs<Breakpoint>` — boolean-returning convention

## React 18 Patterns

- **External subscriptions**: use `useSyncExternalStore` (not `useEffect` + `useState`)
- **Transient values**: use `useRef` for values that change frequently but don't need re-render (mouse position, scroll offset)
- **Expensive initial state**: use `useState(() => compute())` lazy initializer

## Cleanup

- **Always clean up**: effects that add event listeners or create timers must return a cleanup function
- **Abort signals**: long-running async effects should use `AbortController`

## No Data Fetching in Shared Hooks

Shared hooks must not call REST APIs directly. Data fetching belongs in `use*Data.ts` hooks that use the project's data layer (e.g., TanStack Query), co-located with the feature that owns the data.

**Exception**: real-time subscriptions (WebSocket, SSE) are acceptable as shared hooks because they don't fit the request/response cache model.
