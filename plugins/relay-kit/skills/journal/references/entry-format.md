# Journal entry format contract

Read this before drafting a new entry or appending facts. Frontmatter edge cases live in
[`frontmatter.md`](frontmatter.md); this file governs body structure, status vocabulary,
cross-session merging, and readability.

## Section order

Omit any section with no content. Never leave blank headings, and never imitate a drifted layout
copied from a previous day's entry.

```markdown
# YYYY-MM-DD

## Worklog

| Time | Project / Topic | Progress |
| :-- | :-- | :-- |
| HH:MM | <project or topic> | <meaningful state transition at this time> |

## Carrying over

### <Project or Topic>

- [ ] <next step> — <where it stopped / what is still missing>

## What got done

### <Project> | <Concrete outcome>

[AI] <final verified state of the outcome; append [unverified] if built/committed without verification.>

- **Changes**: <distinct concrete changes; fold into the first sentence for tiny fixes.>
- **Decisions**: <choices with reasons and who decided (user / AI proposal / open); omit if none.>
- **Verification & limits**: <what was verified, what remains failed/skipped/unverified.>
- **Evidence**: `<relative path>`, `<commit>`, or plan ID.

## What got stuck

- **<Problem>** — <fix or end-of-day status>

## Reflection

<User's own words only — feelings, surprises, what went well, one small improvement. Omit when not supplied.>

## Top priorities for tomorrow

- [ ] <merged carryover and next-day priorities>
```

## Worklog rules

- `## Worklog` holds **only** the 3-column table (`| Time | Project / Topic | Progress |`). Never
  place `### Project | Outcome` subheadings or bullet lists under `## Worklog`; detailed outcomes
  belong in `## What got done`.
- Include `## Worklog` only when reliable timestamps exist. If no timestamps are available, omit
  the section and note "timestamps unavailable" in the coverage receipt. If a few rows lack times
  in a mixed log, write `time unrecorded` — never invent times.
- One row per meaningful state transition (e.g. `draft -> tested -> shipped`), not one row per
  message or tool call.

## Completion status vocabulary

Judge each outcome by the last verifiable evidence of the day — never upgrade status on optimistic
wording. A local commit is not "shipped".

| State | Test |
| :-- | :-- |
| `[discussion only]` | Direction, options, or decisions only; no draft or runnable artifact yet |
| `[draft]` | Readable or runnable draft exists, awaiting completion or approval |
| `[built]` | Implementation or artifact exists on disk/Git; check `[unverified]` separately |
| `[shipped]` | Remote, release, or target-environment evidence confirms delivery |

- Keep `[AI]` on AI-assisted work.
- Add `[unverified]` in `## What got done` whenever work is saved or committed without running
  its verification. Do **not** place `[unverified]` in `## Carrying over` or frontmatter `todos` —
  a journal records today's snapshot while the project's plan remains the source of truth.

## Cross-session merging

1. Merge by **`<project> + <same outcome>`**, not by session title or tool name.
2. Keep chronological transitions in `## Worklog`, and keep the final verified state of the day in
   `## What got done` (preserving distinct changes rather than collapsing three changes into one
   version bump).
3. Never rewrite or delete another session's existing paragraphs. When appending, state clearly
   where the previous state left off and what changed next. If two sources conflict without clear
   ordering, record the more conservative state and note the conflict as a data gap.

## Coverage receipt

- **Standalone `/journal`:** show the receipt in the pre-save preview (sources read, sources
  unavailable, missing timestamps/evidence); do not write it into the entry.
- **`/closeout` auto-facts:** if sources were complete, report in the closeout summary only. If
  sources were incomplete, append a concise callout at the end of the newly added section:

```markdown
> [!warning] Data gaps
> <Which sources were unavailable or lacked evidence; never guess.>
```

## Readability

- Keep the user's own words in `## Reflection`. Never fabricate feelings, wrap-up slogans, or
  lessons the user did not express.
- Skip routine tool noise (file reads, searches, retries, stage/commit/push choreography) unless
  it caused a decision or a pitfall worth remembering.
- Keep secrets, tokens, raw transcripts, and personal identifiers out of the entry.
