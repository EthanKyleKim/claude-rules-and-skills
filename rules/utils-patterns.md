---
paths:
    - 'src/utils/*.ts'
    - 'src/utils/*.tsx'
---

# Utils Patterns

Rules for shared utility functions in the project's utils directory.

## Pure Functions

All utils must be pure — no side effects, no DOM access, no global mutation.

**Exception**: render utilities that return JSX are acceptable (file extension `.tsx`).

## Null/Undefined Guards

Accept nullable inputs and return safe defaults rather than crashing:

```typescript
// Good — handles undefined gracefully
export const formatExample = (input?: string): string => {
    if (!input) return '-';
    // ...
};

// Bad — crashes on undefined
export const formatExample = (input: string): string => { ... };
```

## Search Before Creating

Before adding a new util function, search existing files in the utils directory to avoid duplicates:

```bash
rg 'export (const|function)' src/utils/
```

Group utils by concern (formatting, scoring, security, color, device, etc.) — one file per concern.

## CSS Variable Usage

Color/style utils must use CSS variables (or design tokens), never hardcoded hex/rgba values:

```typescript
// Good — uses CSS variables
const COLOR_SUCCESS = 'var(--states-success)';

// Bad — hardcoded color (breaks dark mode)
const COLOR_SUCCESS = '#22c55e';
```

## Testing

- Co-locate test files with source: `foo.ts` → `foo.test.ts`
- Apply the project's testing policy: test only functions that break silently (security boundaries, business logic, data transforms)
- Skip simple formatters and color mappings (presentational utilities)
