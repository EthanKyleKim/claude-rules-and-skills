---
paths:
    - 'src/utils/api/**/*.ts'
    - 'src/utils/queries/**/*.ts'
    - 'src/hooks/use*Data.ts'
    - 'src/features/**/use*Data.ts'
    - 'src/contexts/**/*.tsx'
---

# API & Data Fetching Patterns

## API Layer

- **Domain-split**: one file per domain. Never combine unrelated domains in a single file. A _domain_ is an independently cached logical feature group — separate domains when their cache strategies (staleTime, refetch policy) differ
- **Direct imports**: import API functions directly from their domain file. No barrel `index.ts` re-exports
- **Typed errors**: throw a structured error class (e.g., `ApiError(status, statusText, message)`) from the network adapter. Never throw raw strings
- **Spec-first verification**: before modifying request/response types, cross-check field names against the canonical API specification document. Never assume field names from frontend code alone

## Server Data Cache (TanStack Query v5)

### Query Keys

- All keys defined centrally in a `queryKeys` object with factory functions
- Use `as const` for type safety
- Structure: `[domain, scope, ...params]`
- Invalidate by prefix: `queryClient.invalidateQueries({ queryKey: queryKeys.<domain>.all })`

### Query Options

- **Always use `queryOptions()` factory** — never inline queryKey/queryFn in components
- One factory file per domain
- Export named factory functions
- Override per-domain cache (`staleTime`, `gcTime`, `refetchInterval`) inside the factory, not in components

```typescript
// Good — centralized factory
export const exampleListOptions = () =>
    queryOptions({
        queryKey: queryKeys.example.list(),
        queryFn: () => getExample(),
        staleTime: 5 * 60 * 1000
    });

// Bad — inline in component
useQuery({ queryKey: ['example'], queryFn: getExample, staleTime: 300000 });
```

### `useQuery` in Components

- **Spread factory + override `enabled`**: `useQuery({ ...exampleOptions(params), enabled: !!id })`
- **Default fallback**: `const { data: items = [] }` — always provide a fallback to avoid null checks
- **Parallel fetches by default** — never chain with `await` unless dependent
- **Conditional fetching**: use the `enabled` flag, never `if (id) useQuery(...)` (violates hooks rules)

### `useInfiniteQuery`

- Use `initialPageParam` + `getNextPageParam`
- **Flatten pages with `useMemo`** + `Set` for deduplication (prevents duplicates on background refetch)
- Never read `data.pages` directly in render — always derive via `useMemo`

### Mutations

- **Optimistic updates**: `onMutate` → cancel queries → snapshot → optimistic set → return context
- **Rollback on error**: `onError` → restore from snapshot in context
- **Invalidate on success**: `onSuccess` → `queryClient.invalidateQueries()`
- **Mutation options factory**: define alongside query factories, spread in component with local `onSuccess`/`onError`

```typescript
// Factory
export const exampleMutationOptions = () => ({
    mutationFn: (id: string) => updateExample(id)
});

// Component — spread factory + local handlers
const mutation = useMutation({
    ...exampleMutationOptions(),
    onSuccess: () => queryClient.invalidateQueries({ queryKey: queryKeys.example.all })
});
```

**Optimistic update full pattern:**

```typescript
const mutation = useMutation({
    mutationFn: toggleItem,
    onMutate: async (id: string) => {
        await queryClient.cancelQueries({ queryKey: queryKeys.example.all });
        const prev = queryClient.getQueryData(queryKeys.example.all);
        queryClient.setQueryData(queryKeys.example.all, (old) => (old?.includes(id) ? old.filter((x) => x !== id) : [...(old ?? []), id]));
        return { prev }; // snapshot for rollback
    },
    onError: (_err, _vars, context) => {
        queryClient.setQueryData(queryKeys.example.all, context?.prev);
    },
    onSettled: () => queryClient.invalidateQueries({ queryKey: queryKeys.example.all })
});
```

### Cache Strategy

Define a small set of cache tiers based on **how the data behaves**, not which feature uses it:

| Data behavior         | Typical staleTime | Typical gcTime  | refetchInterval |
| --------------------- | ----------------- | --------------- | --------------- |
| Static reference data | minutes           | tens of minutes | —               |
| User-owned data       | a couple minutes  | ~10 minutes     | —               |
| Live feed             | a couple minutes  | ~10 minutes     | ~60s polling    |
| Market / metric data  | a couple minutes  | ~10 minutes     | a few minutes   |

- Set `refetchOnWindowFocus: false` globally if your app prefers manual control — do not override per-query
- `keepPreviousData` (or equivalent) as the global default smooths transitions during refetch/pagination

## Data Hooks (`use*Data.ts`)

- **Single responsibility**: one hook per page/feature. Fetches data, computes derived state, returns a flat object
- **Derived state in `useMemo`**: never compute in render body. Transform query data into business models inside `useMemo`
- **Return flat object**: `return { data, loading, error, refetch, ... }` — not nested structures
- **Co-locate with feature**: data hooks live alongside the feature they serve, not in a global hooks folder
