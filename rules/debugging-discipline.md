# Debugging Discipline

Rules learned from real incidents where shipping a "plausible fix" wasted a full round of rebase / force-push / PR rewrite. Follow these in order when handling a bug report.

1. **Reproduce first, read code second.** When given a bug report, verify the symptom in the actual running environment before opening any source file. If you cannot reproduce, ask for exact steps — do not start guessing at fixes from the description alone.

2. **A plausible gap is a hypothesis, not a root cause.** Spotting a "missing" invalidate, cleanup, or guard is a starting point — not a fix. Before changing anything, search for an alternative mechanism that might already handle the case (e.g. a memo dependency, an existing effect, a cache-key structure). Trace the full causal chain from "expected behavior" to "actual behavior" before deciding what is broken.

3. **"It used to work" → check git history.** When a regression is reported, run `git log --all -p -S "<symbol>" -- <file>` (or similar) on the mechanism you think is missing. If that code never existed, the working behavior being remembered comes from a different code path — find that path before writing anything.

4. **Don't write "root cause identified" until the causal chain is complete.** A note that says "root cause: missing X" without a trace of "why the current code produces the observed output" is a guess. Mark it as a hypothesis until verified against the running system.

5. **When in doubt, revert is cheap. Wrong fixes are not.** Shipping an unnecessary change to a shared branch costs a rebase + force-push + PR rewrite + reviewer time. Reproducing first costs five minutes.
