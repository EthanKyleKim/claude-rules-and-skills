---
paths:
    - 'src/**/*.tsx'
    - 'src/**/*.ts'
---

# React Code Rules

Follow these rules when writing or reviewing React/TypeScript code.

## Bundle Optimization

- **barrel-imports forbidden**: Import directly from file paths instead of re-exporting via `index.ts`
- **dynamic-imports**: Split heavy components using `React.lazy()`
- **routes-lazy-by-default**: Non-critical routes (about, legal, 404, settings) default to `React.lazy()`. Don't trust comments like "lightweight components" — verify with a production build and look at the chunk impact. Past incident: a route tagged "lightweight" actually pulled a ~500-line animation component into the main bundle for every page load, including users who never visited that route.
- **bundle-budget**: `yarn check:bundle-size` (driven by `.bundle-budget.json`) is the last gate before production. On a violation, root-cause the regression first — do NOT raise the budget to silence an unrelated change. The only valid budget raise is in the same PR that introduced intentional growth (new feature, new dep), with the reason stated in the commit message.
- **defer-third-party**: Load analytics, logging, and non-critical third-party scripts after hydration.

## Async

- **parallel**: Run independent API calls in parallel with `Promise.all()`
- **defer-await**: Move `await` into the branch where the value is actually used — avoid blocking unrelated code paths.
- **cheap-condition-first**: Check cheap sync conditions before `await`ing async operations.

## Preventing Re-renders

- **memo + displayName = atomic pair**: Apply `React.memo()` to list items, cards, table rows, and any component rendered inside `.map()`. **Never** write `React.memo()` without setting `displayName` on the next line — these are a single atomic operation. Skip memo for tiny stateless components with no callbacks.
    ```tsx
    export const MyRow = React.memo(MyRowInner);
    MyRow.displayName = 'MyRow';
    // For default exports:
    const Memoized = React.memo(Comp);
    Memoized.displayName = 'Comp';
    export default Memoized;
    ```
- **stable-instance-memo trap**: Never `React.memo` a component whose render reads from a stable instance reference (virtualizer, store, observable). Identity never changes → memo skips re-renders → DOM freezes at first paint. Drop the memo, or pass the derived value (e.g. `virtualizer.getVirtualItems()`) as a fresh prop alongside the instance.
- **memo-default-value**: Hoist non-primitive defaults to module-scope constants (e.g., `const NOOP = () => {}; const EMPTY = [] as const;`).
- **derived-state**: Compute derived state during render instead of using effect + setState.
- **functional-setState**: Use `setState(prev => ...)` instead of `setState(value)` — prevents stale closures and eliminates callback dependencies.
- **no-inline-components**: Never define components inside other components — causes remount every render.
- **lazy-state-init**: Pass function to `useState` for expensive initial values: `useState(() => computeExpensive())`.
- **use-ref-transient-values**: Use `useRef` for frequently changing values (mouse position, scroll offset) that don't need re-render.
- **split-combined-hooks**: Split hooks with independent dependencies into separate hooks to avoid unnecessary re-renders.
- **defer-reads**: Don't subscribe to state that's only used inside callbacks — read it via ref instead.
- **use-deferred-value**: Use `useDeferredValue` to defer expensive renders and keep input responsive.

## Rendering Safety

- **conditional-render**: Use `{condition ? <Component /> : null}` instead of `{condition && <Component />}`
- **hoist-jsx**: Extract static JSX to module-scope constants (`const SKELETON = <div>...</div>`), not as separate components.

## UX

- **transitions**: Use `startTransition` for non-urgent updates like tab switches and filter changes

## Client-Side Optimization

- **cache-storage**: Read `localStorage` only once at the top of the component; no repeated access
- **event-listeners**: Deduplicate global event listeners — share a single listener across components.
- **passive-event-listeners**: Use `{ passive: true }` for scroll/touch event listeners.

## JavaScript Performance

- **set-map-lookups**: Use `Set`/`Map` for O(1) lookups instead of `Array.includes()` or `Array.find()` in hot paths.
- **combine-iterations**: Combine consecutive `filter().map()` into a single loop or `flatMap`.

## Typography

- **utility-classes-only**: Do not set `fontSize`, `fontFamily`, `lineHeight`, `letterSpacing` directly via `className` or `style`. Always use the design system's typography utility classes.

## TypeScript

- **No `any`**: Use proper types or `unknown`. No exceptions
- **Strict config**: enable the strict family via `"strict": true` in `tsconfig` — not a hand-rolled list of individual flags. Manual lists go stale across TS releases (`useUnknownInCatchVariables` and `strictPropertyInitialization` are easy to silently miss for this reason). Stricter flags beyond `strict` (e.g. `noImplicitReturns`, and follow-ups for `noUncheckedIndexedAccess` / `exactOptionalPropertyTypes`) are explicit additions on top.
- **`as const`**: Prefer for literal types and discriminated unions
- **No `ReturnType<typeof fn>` on generic functions**: When exposing a generic function's result through an interface, prop type, or any cross-module surface, pin the generic explicitly. `ReturnType` discards call-site inference and instantiates type parameters with their constraints (or defaults if any), producing a _different_ type from what the call actually inferred. If the result type contains invariant generics (mutable properties or contravariant callbacks — e.g. `Virtualizer<TScrollElement>`), the mismatch isn't widenable and every consumer fails to compile.

    ```ts
    // ✅ Good — matches what useVirtualizer({ getScrollElement: () => divRef.current }) actually infers
    import { useVirtualizer, type Virtualizer } from '@tanstack/react-virtual';

    // ❌ Bad — collapses to Virtualizer<Element, Element>, breaks consumers
    interface UseFeedResult {
        virtualizer: ReturnType<typeof useVirtualizer>;
    }

    interface UseFeedResult {
        virtualizer: Virtualizer<HTMLDivElement, Element>;
    }
    ```

## Code Style (ESLint + Prettier enforced)

- 4-space indent, single quotes, no trailing commas, 140 char width
- Import order: node → react → third-party → types → utils → components → relative

## Design Principles

- **single-responsibility**: Each component handles one concern. Separate data fetching from UI rendering — extract data logic into custom hooks (`use*Data.ts`)
