---
description: Copy the developer's own manual updates (exostriker-manual) into our docs and open a PR for review
---
You are the orchestrator. Follow CLAUDE.md. This run covers **only the
developer's manual** (`3fon3fonov/exostriker-manual`). New code releases are
handled by `/sync-code`. Do the steps in order and stop at the first failure,
reporting it.

1. **Prepare the manual repository (read-only).** Clone or fetch
   `../_manual_src` exactly as CLAUDE.md says (push URL `DISABLED`). Also clone
   or fetch `../_exostriker_src`, but only to check whether our `local_edits`
   are still correct; do not document new code changes in this run.
2. **Check for open sync PRs.** If any open PR in `schaubia/exostriker_docs` has
   a head branch starting with `docs-sync/`, `docs-manual/` or `docs-import/`,
   report "PR #<n> is still waiting for review" and stop.
3. **Read the state.** Load `.exostriker-sync`. If the manual HEAD equals
   `documented_manual_commit`, report "The developer's manual has not changed
   since <date of that commit>" and stop.
4. **Branch.** `git checkout main && git pull` then
   `git checkout -b docs-manual/<short manual HEAD hash>`.
5. **Scout.** Use the change-scout agent, **Part A only**, with
   `documented_manual_commit` and `local_edits`.
6. **Map.** Use the docs-mapper agent with the change report ("Copy from
   manual" and "Merge" parts).
7. **Write.** Use the docs-writer agent with the edit plan. His text wins; pages
   in `local_edits` are merged by hand, keeping our addition only if his new
   text does not cover it and it is still correct for the documented code.
8. **Verify.** Use the docs-verifier agent (same rules as for code syncs). If it
   returns FAIL, send the problems back to docs-writer and verify again (at most
   2 rounds). If it still fails, open the PR as a draft and list the problems.
9. **Update the state.** In `.exostriker-sync`, set `documented_manual_commit`
   and `last_sync` (leave `documented_commit` and `documented_version`
   unchanged); update `local_edits` (drop the additions his manual now covers).
   The **version labels** listed in CLAUDE.md must still show
   `documented_version`, even if his copied files show another version.
   Write `.sync-reports/manual-<short hash>.md`.
10. **Commit and open a PR** to `schaubia/exostriker_docs` (base: `main`).
    Title: `Docs: copy the developer's manual updates (<short hash>, <date>)`.
    The body lists his commits (hash, date, message), then "Copied from the
    developer's manual", "Merged pages", "Dropped local edits", the verifier
    result and the "Screenshots to re-capture" checklist. **Never merge.**
11. Never push to, or open anything on, any of the developer's repositories.
