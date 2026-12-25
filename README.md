<!-- markdownlint-disable MD033 -->

# Relay Kit

**Cross-device, multi-tool relay rituals that keep context alive across machines, tools, and sessions.**

[繁體中文](README.zh-TW.md)

Your agent session ends. The work does not. Relay Kit is the handover protocol for the gap in
between: inspecting a machine read-only before you leave, wrapping up a day or a single session,
writing down what only exists in the conversation, and picking it all back up somewhere else.

---

## The problem

Whoever picks up your work **cannot see your conversation**. They can only read the disk.

That splits everything you know into two layers, and only one of them survives:

| | Lives in | Survives the session? |
| :-- | :-- | :-- |
| **Durable** — commits, plans, READMEs, notes | The disk | Yes. Point at it, don't copy it. |
| **Volatile** — decisions you settled, questions still open, approaches you already proved don't work | The conversation only | **No. It evaporates.** |

Every painful handover is the same story: the volatile layer was lost, so the next session
re-litigated a settled decision, or walked back into a dead end you already mapped.

And the failure usually starts at the *departure* end, not the arrival end — work committed but
never pushed, a service still holding a port, a `PLAN.md` quietly hidden by `.gitignore`, or a
plan document that no longer matches the code.

```mermaid
flowchart TB
    C["This conversation"] --> V["<b>Volatile layer</b><br/>decisions · open questions · dead ends"]
    C --> D["<b>Durable layer</b><br/>git · plan docs · notes"]
    V -->|session ends| X["gone forever"]
    V -->|<b>/handoff</b> writes it out| N["handoff note on disk"]
    D -->|already on disk| P["referenced by path, not copied"]
    N --> R["next session reads both"]
    P --> R
    style X stroke-dasharray: 4 4
```

---

## The rituals

Three **read-only** core rituals plus one opt-in **closeout** orchestrator:

| Ritual | Mode | When | What it does |
| :-- | :-- | :-- | :-- |
| **`/afk`** | Read-only | Before you walk away | Zero-risk departure sweep with a 3-tier verdict (and rush mode): unpushed commits, dirty files, services still up, plan drift, and cross-machine verification gaps. Never mutates anything. |
| **`/closeout`** | Explicit wrap-up (`full` / `-mini`) | Wrapping up the day or checkpointing one session | Two-phase wrap-up: Phase A scans and prepares (or runs pre-authorized fast-forward Git saves and facts-first journalling); Phase B batches every pending decision into **one** confirmation turn. `-mini` stays strictly inside the current session. |
| **`/handoff`** | Read-only (writes note only) | Switching tool, model, or starting a fresh session | Squeezes the volatile layer into one self-starting, redacted note with pointers to the durable layer. Supports session-scoped mode for parallel checkouts and prints the single best-fit version by default. |
| **`/yourturn`** | Read-only sync + triage | When you sit back down | Fast-forward syncs safely, recovers from interrupted pickups, and triages actions into *this machine / other machine / human-only / needs decision* — with zero duplicate items. |

Two supporting skills come along:
- **`/journal`** — **facts-first by default** (builds a structured `Worklog` + `What got done` + YAML frontmatter entry directly from verified session evidence and today's commits); pass **`/journal -guided`** for the classic 7-question reflection interview.
- **`/project-sync`** — safe fast-forward sync + repository structure scan.

```mermaid
flowchart LR
    subgraph A["Machine A · Session A"]
        W1["working"] --> AFK["<b>/afk</b> (read-only)<br/>or <b>/closeout</b> (full / -mini)"]
        W1 --> HO["<b>/handoff</b><br/>squeeze volatile memory"]
    end

    AFK -->|"you push (or approve)"| DISK[("git · plan docs<br/>journal · handoff note")]
    HO -->|"writes the note"| DISK
    HO -.->|"paste into another tool"| OTHER["a different model<br/>or a fresh session"]

    DISK --> YT["<b>/yourturn</b><br/>sync &amp; triage"]

    subgraph B["Machine B · Session B"]
        YT --> W2["working"]
    end

    W2 -.->|"and around again"| AFK
```

---

## What it actually prints

A real `/afk` run in a demo repo that has one unpushed commit and a stray file:

![Terminal output of /afk: an unpushed commit flagged first, an untracked note file, services checked, and drift found between api/retry.py and the README someone reads first](docs/media/afk.svg)

---

### Two checks you can reproduce

These panels show command output from two isolated test repos. In the first, the report
has been committed locally, but the draft is still untracked.

![Departure check showing one local commit, modified notes and an untracked draft](docs/media/departure.png)

In the second, the first pull succeeded but pickup stopped before confirmation. The retry
lists both commits once and records the new starting point.

![Recovery test showing the same two commits before interruption and on retry](docs/media/pickup.png)

## Quick start

### Option 1 — Claude Code plugin (recommended for Claude Code)

Run these commands inside an interactive Claude Code session:

```
/plugin marketplace add unomae/relay-kit
/plugin install relay-kit@relay-kit
```

For a per-repo install from the CLI, run these commands from the repo root:

```bash
claude plugin marketplace add unomae/relay-kit --scope local
claude plugin install 'relay-kit@relay-kit' --scope local
claude plugin list
```

Confirm that the list shows `relay-kit@relay-kit` with `Scope: local` and
`Status: enabled`. Adding the marketplace only registers the source; the install
command is still required.

### Option 2 — Codex, Antigravity, Cursor, Orca, or any Agent Skills tool

All six skills in [`plugins/relay-kit/skills/`](plugins/relay-kit/skills/) are plain `SKILL.md`
directories with portable Bash snippets. Clone this repo and copy or symlink the skill folders
into your tool's skills directory (for example `~/.agents/skills/` or `<repo>/.agents/skills/`):

```bash
git clone https://github.com/unomae/relay-kit.git ~/relay-kit
mkdir -p ~/.agents/skills
for s in afk closeout handoff yourturn journal project-sync; do
  ln -s ~/relay-kit/plugins/relay-kit/skills/"$s" ~/.agents/skills/"$s"
done
```

Because non-Claude tools do not have Claude Code's plugin `userConfig` UI, place optional paths
(`workspace_root`, `vault_root`, `journal_dir`, `handoff_dir`) in the **Notes** section of your
repo's `.claude/relay.config.md`.

### Add the per-repo config

Copy the config template into your repo and edit the tables:

```bash
mkdir -p .claude
curl -o .claude/relay.config.md https://raw.githubusercontent.com/unomae/relay-kit/main/templates/relay.config.md
```

Or create `.claude/relay.config.md` by hand from
[`templates/relay.config.md`](templates/relay.config.md).

Skills load at session start, so open a fresh session first. Then try:

```
/relay-kit:afk
```

(Or `$afk` / `afk` in Codex, Antigravity, or Orca.)

The rituals work with no config at all. You get the git checks and nothing project-specific.
With the config, they can say *"the api's plan doc hasn't moved since you rewrote its retry
logic"*.

### Updating

An installed Claude Code plugin does not follow new releases on its own. Refresh the
marketplace first, then update the plugin:

```bash
claude plugin marketplace update relay-kit
claude plugin update relay-kit@relay-kit
```

If you installed with `--scope local`, run both commands from that repo's root and add
`--scope local` to the second one. For symlinked `.agents/skills/` installs, `git -C ~/relay-kit pull --ff-only` updates every skill in place.

Open a fresh session afterwards. Your `.claude/relay.config.md` is not touched by updates.
See [`CHANGELOG.md`](CHANGELOG.md) for what changed.

---

## Configuration

One file per repo, `.claude/relay.config.md`, with three tables plus **Notes**. It is Markdown
because **agents read it the way you do**: there is no parser, so a malformed row degrades into
"not configured" instead of an error.

**Projects** — where does someone new start reading, and what proves the project still works?

| Project | First read | Verify command | Success evidence | Warnings |
| :-- | :-- | :-- | :-- | :-- |
| `api` | `api/README.md` | `pytest -q` | exit 0, `0 failed`, no skips | migrations hit shared staging |

`Success evidence` is the column people skip and then regret. Without it, *"I ran the tests"*
cannot be checked by anyone — including the next agent, which will happily believe itself.

**Services** — ports and start commands, so `/afk` can warn you they are still up and
`/yourturn` can tell the next machine what to start.

**Adapters** — optional checks, off by default. See below.

Machine-level values (a workspace root, a notes vault outside the repo, a fallback repo root,
where `/handoff` writes its notes) are set once at install time via `/plugin` → Relay Kit →
configure in Claude Code, or in the **Notes** section for other tools.

---

## Safety boundaries

**In `/afk`, `/handoff`, and `/yourturn` (strictly read-only by default):**

- Never `commit`, `push`, `stash`, `reset`, or discard a working-tree change
- Never resolve a conflict for you
- Never stop a running service, or delete anything
- Never overwrite uncommitted work

**In `/closeout` (explicit wrap-up behind authorization):**

- Default is confirm-first in Phase B; automatic Phase A Git saves only run if you explicitly
  authorize them (or set `closeout_auto_git: yes` in Notes)
- Never `--force` push, `reset --hard`, `clean -f`, auto-merge, auto-stash, or stop services
- Never stage blind (`git add -A`) — always inspects `git diff --cached --name-only` before committing
- Never deletes unmerged branches, local branches, or another session's journal text

The sweep reports what it checked, what failed, what it could not check, and what was
out of scope. A failed sync stops pickup. Local checks cannot prove what reached another machine.

### What survives an interruption?

- **Leaving.** `/afk` flags known drafts and reports still in temporary storage, plus cross-machine
  verifications missing a plan or journal pointer. It never moves or edits them.
- **Wrapping up.** `/closeout -mini` checkpoints only the current session without sweeping parallel
  sessions; `/closeout` full runs a two-phase sweep and reads back every pushed remote SHA.
- **Handing off.** `/handoff` writes a redacted Markdown note with the source revision and
  required attachments. Give the note to `/yourturn` explicitly to check availability on
  arrival. A committed file may still be missing on the other machine.
- **Picking up.** Before a fast-forward pull, `/yourturn` records the starting commit under
  `$XDG_CACHE_HOME/relay-kit/` (default `~/.cache/relay-kit/`). Retry on the same checkout
  and branch to recover commits from an interrupted pickup. The bookmark advances once
  the summary is prepared, even if delivery then fails. A missing cache loses that history.
  A busy or unreadable cache stops the pull. Inspect active writers before handling a stale lock.
- **Journalling.** `/journal` rereads the entry after confirmation and pauses on conflicts.
  Without conditional writes, another editor can still race the final save.

---

## Why each check exists

Every one of these came from a real failure:

| The check | The failure it came from |
| :-- | :-- |
| Committed-but-not-pushed, ranked above everything else | Arrived at the other machine, pulled, found nothing. The work had been committed the night before and never pushed. |
| Multi-repo and nested repo scan | Sibling or nested repos sat beside or inside the main one. The main `git status` looked clean while another repo had a day of unpushed work. |
| Untracked / git-ignored `PLAN.md` detection | Updated a plan file that matched `.gitignore`. Everything pushed cleanly, and the other machine never saw the plan. |
| Worktree & merged remote-branch hygiene | Multi-agent sessions left dozens of finished worktrees and post-merge remote branches cluttering every sweep. |
| Flattened symlink detection | A Windows checkout wrote tracked symlinks as plain text files. Nothing warned; the next commit broke them for everyone else. |
| "This pull changed the relay setup itself" | Instructions load *before* the pull. A pull that updates them leaves you running the old version — output looks perfectly normal and is quietly wrong. |
| Drift between code and its plan doc | The plan said one thing, the code said another, and the next session trusted the plan. |
| Queue-jam detection, ranked above open PRs | A finished item left in the queue made a fail-closed runner skip *every* subsequent night, silently. |
| "The query failed" reported loudly, never as "nothing found" | `timeout` does not exist on macOS by default. Command-not-found got swallowed by a redirect, an empty result printed as "all clear", and the check had been dead for days. |

That last row is the rule the whole kit is built on: **the dangerous output is not an error,
it is a clean report from a check that never ran.**

---

## Adapters

Optional checks, off by default, so that installing the kit does not hand you a screenful of
checks that can never fire in your setup. Turn one on in the config's Adapters table.

| Adapter | Adds |
| :-- | :-- |
| `nested-repos` | Scans git checkouts nested inside your repo |
| `multi-repo-sweep` | Sweeps sibling git repos and registered worktrees under `workspace_root` (offline snapshot in `/afk`, safe `--ff-only` audit in `/yourturn`) |
| `worktree-hygiene` | Inventories safe-to-remove merged worktrees, unmerged local branches, stashes, and merged remote branches on `origin` |
| `plan-hygiene` | Flags untracked or git-ignored `PLAN.md` files and reconciles recent `Plan:` commits against open plan items |
| `symlink-repair` | Detects and offers to restore symlinks flattened by a Windows checkout |
| `hooks-path` | Ensures shared, versioned git hooks actually run on this machine |
| `mirror-skills` | Regenerates a second agent tool's skills mirror (such as `.agents/skills/`) after pulling |
| `queue-check` | Reports scheduled-automation queue jams, open PRs, and multi-stage schedule transitions |
| `vault-journal` | Journals living outside the repo (Obsidian, cloud-synced folders) |

Each is documented in [`plugins/relay-kit/adapters/`](plugins/relay-kit/adapters/).

---

## Works with

- **Claude Code** — install as a plugin; skills are namespaced `/relay-kit:afk`, `/relay-kit:closeout`, and friends.
- **Codex, Antigravity, Cursor, Orca** — load `plugins/relay-kit/skills/*` directly via `.agents/skills/` (standard `SKILL.md` format, zero runtime dependencies).
- **Any other agent tool** — `/handoff` emits a self-contained, redacted note. Paste it into a different model, a fresh session, or a teammate's chat. No repo access required.
- **A human colleague** — the note is plain Markdown written for a reader who knows nothing about your session.

---

## Not a fit if

- You work on one machine, in one tool, and never lose a session. The rituals would be ceremony.
- You want something that force-pushes, auto-merges, or silently rewrites history for you. Even `/closeout` stops at fast-forward saves and explicit human gates.
- You need a full project-management layer. This is a handover protocol, not a tracker — it points at your plan documents rather than replacing them.

---

## Contributing

The most useful contribution is a new adapter: an optional check for a failure mode your setup
has and most setups do not. See [CONTRIBUTING.md](CONTRIBUTING.md).

---

## Credits

Extracted from a working two-machine, multi-tool setup and generalized. The guided `/journal -guided`
question set is adapted from a daily-journal skill by Raymond Hou.

MIT licensed — see [LICENSE](LICENSE).
