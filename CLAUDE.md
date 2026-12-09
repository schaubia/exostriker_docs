# Exo-Striker documentation — rules for Claude

This repository holds the Read the Docs manual for **The Exo-Striker**.
It is published at **https://exostriker-docs.readthedocs.io** (Read the Docs
project `exostriker_docs`), which rebuilds from `main` of this repo.

It follows two upstream repositories by Trifon Trifonov, the developer:

- **Code:** https://github.com/3fon3fonov/exostriker (the tool itself).
- **Manual:** https://github.com/3fon3fonov/exostriker-manual (his own manual,
  published at https://exostriker-manual.readthedocs.io). Our `source/` is a
  copy of his `docs/source/`, kept in sync with his changes and with new
  versions of the code.

## Hard rules (never break these)

1. **Both upstream repositories are read-only.** Never edit, commit, push, open
   issues or PRs on `3fon3fonov/exostriker`, `3fon3fonov/exostriker-manual` or
   the fork `schaubia/exostriker`. They are maintained by the developer.
   We only read them.
2. Work only inside this repository. Allowed to change: `source/**`,
   `.exostriker-sync`, `.sync-reports/**`, `.readthedocs.yaml`,
   `requirements-docs.txt`, `README*`. Never touch `.claude/**` or `.git/**`.
3. Every change goes to a **branch + Pull Request**. Never commit to `main`
   directly, and never merge. The maintainer of these docs (Desislava Antonova)
   reviews and merges every PR herself.
4. **Never invent facts.** Every statement about the tool (a menu name, a button,
   a parameter, a command, a dependency, a version) must be traceable to a file
   and line in the Exo-Striker source or the developer's manual. If unsure,
   leave a `.. todo::` with the question instead of guessing.
5. Minimal, targeted edits. Keep the existing page structure, headings,
   tone and images. Rewrite only what is outdated or wrong.
6. **The developer's manual wins.** When he changes a page in
   `exostriker-manual/docs/source/`, copy his version into `source/`. Only if
   that page also has our own later edits, merge by hand: keep his text, re-apply
   our edit only if it is still correct, and list the page in the PR.

## Where the upstream repositories live

Clone them next to this repo (never inside it), with push disabled:

```bash
git clone --depth 200 https://github.com/3fon3fonov/exostriker ../_exostriker_src
git -C ../_exostriker_src remote set-url --push origin DISABLED
git clone --depth 200 https://github.com/3fon3fonov/exostriker-manual ../_manual_src
git -C ../_manual_src remote set-url --push origin DISABLED
```

If a folder already exists, run `git -C <folder> fetch` and
`git -C <folder> checkout origin/HEAD` instead.

## Sources of truth, in order

1. The developer's manual `../_manual_src/docs/source/` for wording, structure
   and images.
2. `exostriker/__init__.py` → `__version__` (the README version line is
   sometimes behind; trust `__init__.py`).
3. `pyproject.toml` → Python version, dependencies, extras, console scripts.
4. `README_install.md` → installation steps.
5. `exostriker/lib/help_content.py` → the in-app help pages.
6. `README.md` → feature list ("What works") and "Changes in X.Y" notes.
7. The code itself (`exostriker/gui.py`, `exostriker/lib/*.py`, `UI/*.ui`
   for button and menu labels).

## Sync state

`.exostriker-sync` (JSON) records which code commit/version and which manual
commit our docs describe, and `local_edits`: the pages where we added text for
code changes not yet in his manual. Update it in the same PR as the doc changes.

## Version labels (update in every sync PR)

The version the site shows must match `documented_version` in
`.exostriker-sync`, even when the developer's manual still shows an older one:
- `source/conf.py`: `version` and `release`
- `source/index.rst`: the "reviewed on <date> ... package version is <version>" line
- `source/documentation.rst`: the "checked against the local source on <date>
  (package metadata <version>)" line

Use `last_sync` as the date. Do not change version numbers that describe history
or images (e.g. "0.97.1: manual update by Trifon Trifonov", "captures of version 0.97.1").

## What's new page (update in every code sync PR)

`source/whats-new.rst` lists the newest changes first. Every code sync adds one
bullet per user-visible change to the top section (`<first> – <new version>: code
changes documented since ...`; widen the range in its heading), each starting with
**<version>** and ending with `See :doc:`<page>`.` for the pages it changed. Only
changes we documented, in one or two short sentences. The developer's own sections
below it stay as he wrote them; when he adds a new section to his manual, keep our
section on top and his below it.

## Style of the .rst pages

- Follow the style of the developer's manual: reStructuredText, Sphinx with
  `sphinx_rtd_theme`, pages in `source/`, built with
  `python -m sphinx -n -W --keep-going -b html source /tmp/docs_build`.
- Shell commands in a `.. code-block:: bash` block (or `sh`, as he uses).
- GUI labels in **bold** (e.g. **Plot opt. → Activity**).
- English, plain and beginner-friendly.

## Screenshots and images

Agents cannot capture the GUI. Images come from the developer's manual (copy
them with his pages). Many are still empty placeholders; never replace them
with invented examples. When a code change makes an image outdated, list it
under "Screenshots to re-capture" in the PR and in `.sync-reports/<version>.md`.

## Workflow

There are two kinds of sync, each with its own scheduled task and PR branch:

- **Code** → `/sync-code` (`.claude/commands/sync-code.md`), Mondays and
  Thursdays, branch `docs-sync/<version>`: documents new Exo-Striker releases.
- **Developer's manual** → `/sync-manual` (`.claude/commands/sync-manual.md`),
  monthly, branch `docs-manual/<hash>`: copies his manual updates into ours.

Only one sync PR may be open at a time (both change `.exostriker-sync`).
`/sync-docs` does both at once, for manual use only. All of them use the agents
in `.claude/agents/`: change-scout → docs-mapper → docs-writer → docs-verifier.
