---
description: Safely remove files/features with full dependency analysis before deletion
allowed-tools: Read, Grep, Glob, Edit, Bash
---

# /cleanup — Safe File/Feature Removal

Safely remove a file or feature by finding and cleaning up ALL references first.

## Steps

1. Ask the user which file or feature to remove (if not already specified).
2. **Impact analysis**: Grep the entire codebase for every reference to the target:
    - `import` / `require` statements
    - Re-exports in `index.ts` or barrel files
    - Route definitions in router config
    - Mock data references
    - Type references
    - Context or hook usage
3. **Show the full list** of affected files to the user before making any changes.
    - < 3 files: Low impact — proceed with confidence
    - 3-10 files: Medium impact — show list, confirm before proceeding
    - 10+ files: High impact — suggest alternatives (refactoring vs deletion)
4. After user confirms, make ALL changes together:
    - Remove the target file(s)
    - Update every referencing file
    - Remove unused imports that result from the cleanup
5. **Verification**: Run a final grep for the deleted filename/export names to confirm zero remaining references.
6. Run `npx tsc --noEmit` to verify no type errors.

## Rules

- NEVER delete a file without completing the full impact analysis first
- NEVER leave partial deletions — all reference updates must happen in the same session
- If the impact is larger than expected, warn the user before proceeding
