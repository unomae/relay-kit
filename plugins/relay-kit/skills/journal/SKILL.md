---
name: journal
version: 2.0.0
description: |
  Daily engineering journal with frontmatter the relay rituals can read cheaply.
  Default mode ("journal", "log today") drafts a structured facts-first entry from confirmed
  session evidence and today's commits. Use "journal -guided" for the classic 7-question
  reflection interview. Also reminds you of yesterday's unfinished items at the start of a day.
user-invocable: true
tags:
  - journal
  - reflection
  - productivity
---

# Journal

A daily engineering log written to one dated Markdown file with YAML frontmatter that `/yourturn`
reads cheaply.

- **Default mode (`/journal`) — facts-first:** builds a structured log directly from confirmed
  session evidence and today's commits (no Q&A ceremony).
- **Guided mode (`/journal -guided`) — 7-question reflection:** walks through seven questions in
  the order **facts → feeling → reflection → improvement → action**, one question at a time.

> The guided question set is adapted from a daily-journal skill by Raymond Hou.

## Where entries go

- Vault root: `${user_config.vault_root}` — if empty, the repo root is used instead.
- Journal directory: `${user_config.journal_dir}` (default `journal`), relative to whichever of
  those applies.
- Full path: `<root>/<journal_dir>/YYYY-MM/YYYY-MM-DD.md`.

Create the month directory only after confirmation (or in `/closeout` authorized auto-facts mode),
if needed. Never run `git init`, `git add`, `git commit`, or `git push` inside an external vault.

## Scope modes

- **Standalone `/journal` or `/closeout` full:** gathers confirmed facts from this session plus
  today's commits as memory prompts (`git log --since=midnight --oneline`, or `multi-repo-sweep`
  when enabled). Commits are prompts only — never paste raw commit lists as prose, and never claim
  a commit prompt as confirmed context you did not inspect.
- **Session-scoped (`/closeout -mini`):** uses only this session's conversation, tool results,
  and user-supplied facts. Does **not** read yesterday's todos or sweep other repos. Reads
  existing sections of today's journal solely to avoid duplicates and preserve prior text.
- **Unrecognized flags** (e.g. `journal -foo`): do not guess; report that only `/journal` and
  `/journal -guided` are supported.

## Writing an entry

### Step 0 — Date, existing entry, and yesterday's carryover

1. Run `date` — never assume today's date.
2. Resolve today's exact path as `ENTRY`. Record the revision below before reading the file
   and again after. If it changed, reread. Keep that baseline and the user's requested changes
   separate.
   - In standalone mode: if `ENTRY` already exists, ask whether to **append to it** or
     **rewrite it** (a rewrite requires explicit approval of the exact replacement).
   - In `/closeout` authorized auto-facts mode: create exclusively if absent, or deduplicate and
     append if present — never overwrite prior sections.
   - An unreadable or malformed entry blocks saving.
3. Unless in session-scoped `-mini` mode, read yesterday's entry if there is one. If its
   frontmatter `todos` (or "tomorrow" list) has items, mention them once before starting:

   > Yesterday you wanted to: <items>. Worth checking off while we do this.

   Keep "missing" and "failed" apart. No file for yesterday → skip quietly; a skipped day is
   normal. A file that exists but cannot be read (permissions, a cloud-sync placeholder not on
   disk yet) → say once that yesterday's entry could not be read, with the error, and carry on.
   Never turn a failed read into "nothing carried over from yesterday".

Use this check at each read and just before saving. A failed command, unexpected file type
or inaccessible parent means unknown, never permission to create a replacement. Resolve a
missing month directory separately by inspecting its parent before treating a day as new.

```bash
(
set -eu
parent=$(dirname "${ENTRY:?}")
[ -d "$parent" ] && [ -x "$parent" ] && [ -r "$parent" ] || exit 1
[ ! -L "$ENTRY" ] || exit 1
if [ -f "$ENTRY" ]; then
  git hash-object --no-filters -- "$ENTRY"
elif [ ! -e "$ENTRY" ]; then
  echo absent
else
  exit 1
fi
)
```

### Step 1 — Gather input (Facts-first vs Guided)

- **Default (`/journal` — facts-first):** skip Q1–Q7. Collect confirmed facts from this session
  and (outside `-mini`) today's git commits as prompts:
  ```bash
  git log --since=midnight --format='%ad %h %s' --date=format:'%H:%M' 2>/dev/null || true
  ```
  If there are no verifiable facts at all, ask once: *"What happened today that you want to log?"*
  Do not switch automatically to guided mode.
- **Guided (`/journal -guided`):** wait for each answer before asking the next. "Skip" means skip.
  1. **What did you do today? What happened?** — anything counts: installed, tried, changed, read.
  2. **Anything that surprised or delighted you?** — a tool doing something unexpected, a concept
     finally clicking.
  3. **What got you stuck? How did you get out?** — including things still unsolved. Problems are
     worth more here than wins.
  4. **What is unfinished and carries over?**
  5. **What went well? How did the day feel overall?**
  6. **One small thing you control that you could do better tomorrow?**
  7. **Top three for tomorrow?**

### Step 2 — Draft the entry

Read [the entry format contract](references/entry-format.md) and
[frontmatter edge cases](references/frontmatter.md) before drafting.

The frontmatter comes first and is not optional:

```yaml
---
date: YYYY-MM-DD
device: <hostname or short machine label>
tldr: one sentence, under 20 words, the single most important outcome today
todos:            # high-priority items only, at most 5, one line each
  - ...
blockers:         # unsolved external blockers. Omit the whole key if none
  - ...
next_hint: ...    # one line: the first thing to do next session. Omit the key if unclear
---
```

Frontmatter rules:

- `tldr` is for a human scanning in two seconds. Detail belongs in the body.
- **Point at projects, do not copy them.** A project with its own plan gets one pointer line
  (`api: acceptance pending → see api/PLAN.md`). Only one-off items get expanded here.
- Omit `blockers` and `next_hint` entirely when empty. Never leave empty keys.
- Never put `[unverified]` status tags into frontmatter `todos` — keep verification caveats in
  `## What got done`.

Body structure (omit any section with no content; never imitate a drifted layout from an earlier
day):

- `## Worklog` — strict 3-column table (`| Time | Project / Topic | Progress |`), only when
  reliable timestamps exist; never put detailed bullets under Worklog.
- `## Carrying over` — grouped by project (`- [ ] <next step> — <stop point / gap>`).
- `## What got done` — grouped by `### <Project> | <Concrete outcome>`, merged across sessions by
  `<project> + <same outcome>`. Prefix AI-assisted work with `[AI]`, and add `[unverified]` when
  built/committed without verification.
- `## What got stuck` — `**<problem>** — <fix or status>` (skip problems already explained above).
- `## Reflection` — keep the user's own words only; never invent feelings, takeaways, or lessons.
- `## Top priorities for tomorrow` — `- [ ] ...`

### Step 3 — Confirm, recheck revision, and save

1. **Standalone mode:** show a short **data coverage receipt** (sources actually read, sources
   unavailable, field gaps) plus the proposed changes, and wait for confirmation. On cancellation
   write nothing. (In `/closeout` authorized auto-facts mode, skip the extra prompt; if sources
   were incomplete, append a concise `> [!warning] Data gaps` callout to the added section.)
2. Reread the latest entry, checking its revision as in Step 0. If another writer added
   unrelated text, apply only your confirmed additions to that version. Follow
   [the merge rules](references/frontmatter.md#same-day-updates). If the same field or task
   changed differently, show both versions and ask. Never replay an old rewrite over new text.
3. Recheck the latest revision immediately before saving. On change, stop and reconcile again.
   Prefer an edit tool that rejects stale reads; create new files exclusively. Without conditional
   writes a race remains between the check and save — disclose this limitation and defer if
   another writer is active. Never claim an atomic merge.
4. Read back the saved entry. Verify prior text, unknown fields, and `## Worklog` 3-column table
   structure survived intact and the approved changes appear exactly once. Report any mismatch;
   do not retry blindly.

### Step 4 — Offer to commit

Only if the journal lives inside a git repo (never an external vault), and only as an offer:
`journal: YYYY-MM-DD`.

## Next-day reminder

When a new session starts and yesterday's entry has unfinished items, mention them once. Read the
frontmatter `todos` first; only fall back to scanning the body if there is no frontmatter.

Include the "one small improvement" line if there was one — that is the part about *how* the work
gets done rather than *what* got done.

## Notes

- In `-guided` mode, ask like a friend, not like a form. Do not chase short answers with
  follow-up questions.
- Never pressure the user into writing. A skipped day is fine.
- The entry is private. Keep it honest and concrete, never inflated.
