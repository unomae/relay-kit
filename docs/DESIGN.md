# Design notes

Why the kit is shaped the way it is. Read this before forking or adding a check.

## 1. Read-only is the default; writes live behind an explicit boundary

The three core rituals — `/afk`, `/handoff`, and `/yourturn` — never mutate your repository on
their own. It would be easy to make `/afk` push for you, or `/yourturn` stash your dirty tree
before pulling. Both remain deliberately off-limits in those rituals.

The reason is asymmetry of cost. A missed warning costs you one confused minute at the other
machine. An automatic `git stash` on a tree you forgot about, or a push of a commit you were not
finished with, costs you an evening — and it happens on the run where you were *least* paying
attention, because you were leaving.

So the core rituals earn trust by being safe to run without reading the output first.
`/yourturn` keeps one local record per checkout and branch in `$XDG_CACHE_HOME/relay-kit/`
(default `~/.cache/relay-kit/`). Before pulling it saves the original base and a pending run ID.
After preparing the summary it atomically replaces that record with the confirmed SHA and
timestamp. A retry can recover even the first pull. Legacy one-line bookmarks remain readable
and untouched. The cache holds no report text. The only unconditional write among the three
core rituals is `/handoff` creating a new file, which cannot destroy anything.

**What changed in v2.0.0:** once people trust the sweep, the next friction is running five manual
wrap-up steps every night (commit, push, journal, plan pointers, cleanup). Instead of weakening
`/afk`, v2.0.0 puts all wrap-up writes into a separate opt-in skill — **`/closeout`** (`full` and
`-mini`). `/afk` stays 100% read-only. `/closeout` runs in two phases: Phase A scans and
prepares; Phase B batches every unapproved write or cleanup into **one** confirmation turn.
Git saves only run automatically in Phase A when you explicitly authorize them, and destructive
operations (`--force`, `reset --hard`, auto-merge, deleting unmerged or local branches) remain
forbidden everywhere.

**If you add a check or adapter, it reports. It does not fix.**

## 2. Pointer vs payload

The rule that keeps this kit from turning into a second project tracker:

> Anything already on disk gets referenced by path. Only what exists nowhere else gets written out.

A handoff note that copies the contents of your plan document creates a second source of truth,
and the copy starts rotting immediately. Worse, the next session cannot tell which one is current.

This is also why `/afk`'s drift check only ever warns, and why `/journal` keeps project status as
pointers to `PLAN.md` rather than duplicating task lists. The moment a ritual starts rewriting
your plan document silently, the plan stops being something a human wrote and becomes something
generated — and nobody trusts generated state documents.

## 3. Config is Markdown, and nothing parses it

`relay.config.md` is a Markdown file with tables, read by the agent the same way a human reads it.
There is no schema and no parser. That is intentional:

- A malformed row degrades into "I could not read that" rather than an exception, so a typo cannot
  take down the whole ritual.
- The same file is useful to a person onboarding onto the repo. A JSON config would need a
  human-readable document beside it, and then those two would drift.
- New columns and Notes keys can be added without a migration. The agent reads what is there.

The cost is that you cannot validate it in CI. That trade is worth it for a file that exists to
orient a reader, not to configure a runtime.

## 4. Adapters default to off

Every check that cannot possibly fire in someone's setup is a line they learn to skip, and skipping
is a habit that generalises to the lines that matter.

So the base rituals contain only what is true for everyone with a git repo. Anything conditional —
nested checkouts, sibling multi-repo workspaces, heavy worktree cleanup, plan tracking, Windows
symlinks, scheduled runners, a notes vault outside the repo — is an adapter, off until turned on.

The same logic applies inside a check: **when there is nothing to report, report nothing.** A
section that only appears when it has content is a section people actually read.

## 5. A failed check must never look like a passed check

The most dangerous output this kit can produce is not an error. It is a clean report from a check
that silently never ran — a missing command swallowed by a redirect, a network call that timed out,
an empty variable that made a loop iterate zero times, or an ignored `PLAN.md` hidden by plain
`git status`.

A **checked** item has evidence, with or without a finding. **Not checked** means a step
could not start. **Failed** means it ran without a reliable result. **Not applicable** covers
disabled checks and things outside the chosen scope. Keep the reason visible for each gap.

This is also why `/yourturn` warns when a pull updated the relay setup itself: instructions load
before the pull, so that run used the previous version, and its output looks perfectly normal.
Normal-looking wrong output is the failure mode worth spending a whole check on.

## 6. Clean separation between standalone rituals and the `/closeout` orchestrator

`/afk` does not call `/handoff`. `/handoff` does not commit so that `/afk` has nothing to find.
`/yourturn` never runs `/afk` or mutates your journal. They stay independent because they answer
to different people at different moments: `/afk` serves the person inspecting before leaving,
`/handoff` serves the next reader, and `/yourturn` serves the person arriving.

`/closeout` is the **only** skill allowed to orchestrate the departure side (`/afk` sweep +
authorized Git save + facts-first `/journal` + optional `/handoff` and approved cleanup), and
even it strictly separates `full` (whole machine) from `-mini` (current session only) so a
mid-day checkpoint never sweeps parallel sessions' work.

## 7. Multi-tool by design (portable `SKILL.md`)

Everything in `plugins/relay-kit/skills/` is plain Markdown plus portable Bash snippets (macOS
bash 3.2 and Windows Git Bash). Claude Code loads it natively as a plugin with `userConfig`;
Codex, Antigravity, Cursor, and Orca can load the exact same `SKILL.md` directories via
`.agents/skills/` and read machine-level paths from `.claude/relay.config.md` Notes.
