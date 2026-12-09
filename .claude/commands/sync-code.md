---
description: Document new Exo-Striker CODE releases (not the developer's manual) and open a PR for review
---
You are the orchestrator. Follow CLAUDE.md. This run covers **only the code**
(`3fon3fonov/exostriker`). The developer's manual is handled by `/sync-manual`.
Do the steps in order and stop at the first failure, reporting it.

1. **Prepare the code repository (read-only).** Clone or fetch
   `../_exostriker_src` exactly as CLAUDE.md says (push URL `DISABLED`).
   Also clone or fetch `../_manual_src`, but only to check whether his manual
   already covers a change; do not copy anything from it in this run.
2. **Check for open sync PRs.** If any open PR in `schaubia/exostriker_docs` has
   a head branch starting with `docs-sync/`, `docs-manual/` or `docs-import/`,
   report "PR #<n> is still waiting for review" and stop (both kinds of sync
   change `.exostriker-sync`, so only one may be open at a time).
3. **Read the state.** Load `.exostriker-sync`. If the code HEAD equals
   `documented_commit`, report "Docs already up to date with <version>" and stop.
4. **Branch.** `git checkout main && git pull` then
   `git checkout -b docs-sync/<new_version>` (add `-2`, `-3`... if it exists).
5. **Scout.** Use the change-scout agent, **Part B only**, with
   `documented_commit` and `local_edits`.
6. **Map.** Use the docs-mapper agent with the change report (only the
   "Edits for code changes not yet in the manual" part applies).
7. **Write.** Use the docs-writer agent with the edit plan.
8. **Verify.** Use the docs-verifier agent. If it returns FAIL, send the
   problems back to docs-writer and verify again (at most 2 rounds). If it
   still fails, open the PR as a draft and list the open problems.
9. **Update the state.** In `.exostriker-sync`, set `documented_commit`,
   `documented_version` and `last_sync` (leave `documented_manual_commit`
   unchanged); add every page with our own edits to `local_edits`. Then update
   the **version labels** listed in CLAUDE.md and add the new changes to the top
   section of `source/whats-new.rst` (CLAUDE.md, "What's new page"). Write
   `.sync-reports/<new_version>.md` with the change report, the verifier result
   and the screenshots to re-capture.
10. **Commit and open a PR** to `schaubia/exostriker_docs` (base: `main`).
    Title: `Docs: sync with Exo-Striker <new_version>`. The body explains what
    changed upstream and why each doc edit was made, then "Our edits for code
    changes not yet in the manual", the verifier result, open questions for the
    developer and the "Screenshots to re-capture" checklist. **Never merge.**
11. Never push to, or open anything on, any of the developer's repositories.
