---
description: Generate English-only commit messages from staged changes, with optional branch + PR flow
disable-model-invocation: true
allowed-tools: Bash, Read, Grep
---

# /commit — English Commit Message

Generate an English-only commit message from all staged and unstaged changes. Optionally create a feature branch and PR when committing on a protected branch.

## Steps

1. Run `git status` and `git diff` to analyze all changes (staged + unstaged).
2. Check current branch with `git branch --show-current`:
    - If on a **protected branch** (`main`, `develop`, `master`), create a new feature branch before committing. Name it by change type: `<type>/<short-kebab-summary>` (e.g. `refactor/claude-rules-cleanup`). Use the same type prefix as the commit `<type>`.
    - Otherwise, stay on the current branch.
3. Identify the nature of changes: new feature, enhancement, bug fix, refactoring, etc.
4. Draft a commit message in this exact format:

```
<type>: <English title>

- <English change 1>
- <English change 2>
```

- Title only is fine when the change is small. Body bullets are optional.
- Where `<type>` is one of: `feat`, `fix`, `hotfix`, `perf`, `refactor`, `style`, `chore`, `docs`, `test`
- If your repo automates releases (e.g. release-drafter), the `<type>` typically maps to a release label and version bump: `feat` → minor, `fix`/`hotfix`/`perf` → patch, `chore`/`docs`/`style`/`refactor`/`test` → no bump. For a breaking change, use `<type>!: …` or open the body with `BREAKING CHANGE: …`.

5. Stage relevant files (prefer specific files over `git add -A`). Never stage `.env`, credentials, or large binaries.
6. Commit with the drafted message (always append the `Co-Authored-By` trailer).
7. **Push + PR** (only when a new branch was created in step 2, or when the user explicitly asks):
    - `git push -u origin <branch>`
    - `gh pr create --base <integration-branch> --title "<type>: <English title>" --body "<pr body>"` (base defaults to the repo's main integration branch — commonly `main` or `develop`)
    - PR body: `## Summary` (English bullets — what changed and why) then `## Test plan` (checklist with `[ ]` items). If your team works bilingually, add a localized summary section between them.
    - Return the PR URL.

## Rules

- English-only commit messages — no Korean in title or body
- Keep title under 50 characters
- Body (optional): short English bullets, each listing a concrete change
- Always append the Co-Authored-By trailer
- Branch prefix must match commit `<type>` (e.g. `refactor:` → `refactor/...`)
- PR base defaults to the repo's main integration branch unless the user specifies otherwise
- Never push to a protected branch directly; always go through a PR
