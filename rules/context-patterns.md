# Context Patterns

Rules for React Context usage.

## Creation

- **Initialize with `undefined`**: `createContext<Type | undefined>(undefined)` — never pass a default object
- **Custom hook with guard**: every context must export a `useX()` hook that throws if used outside its Provider

```tsx
// Required pattern
export const useExample = () => {
    const context = useContext(ExampleContext);
    if (!context) throw new Error('useExample must be used within ExampleProvider');
    return context;
};
```

## Context vs Server Data Cache

- **Context**: auth state, theme, cross-cutting UI concerns — data that doesn't come from an API, or must be synchronously available everywhere
- **Server data cache** (e.g., TanStack Query): fetched, cached, refetched automatically
- **Bridge pattern**: a context that combines auth-gated mutations with a server data cache is acceptable when auth logic must wrap the server data

## Performance

- **Memoize context value**: wrap the value object in `useMemo` to prevent consumer re-renders on every provider render
- **`useCallback` for methods**: all functions passed through context must be wrapped in `useCallback`

## Provider Order

Providers nest at the app root in **dependency order** — a provider that depends on another's state must be nested inside it. Independent providers (e.g., theme) can sit at the outermost layer.
