# Relay Config

> Read by the relay-kit rituals (`/afk`, `/closeout`, `/handoff`, `/yourturn`).
> **Agents read this file the way a human does — never write a parser for it.**
> Every section is optional. Delete what you do not use; the rituals degrade to
> "not configured" and keep going rather than failing.
>
> Copy this file to `.claude/relay.config.md` in your repo and edit the rows.

---

## Projects

One row per project or package a handoff might land in. This is the single
source of truth for "where does someone new start reading?".

`First read` is the one document that describes current state. `Verify command`
is what proves the project still works, and `Success evidence` is what that
command must print — without it, "I ran the tests" is unfalsifiable.

| Project | First read | Verify command | Success evidence | Warnings |
| :-- | :-- | :-- | :-- | :-- |
| `api` | `api/README.md` | `pytest -q` | exit 0, `0 failed`, no skips | migrations hit the shared staging DB |
| `web` | `web/PLAN.md` | `npm test` | exit 0, all suites pass | e2e opens a real browser |

<!-- Keep rows short. If a project needs more than the five columns above,
     put the detail in a "Before you touch this" section at the top of its
     First read document, and leave the pointer here. -->

---

## Services

Long-running local processes. `/afk` warns you they are still up before you
walk away; `/yourturn` lists them so the next machine knows what to start.

| Port | Project | Start command |
| :-- | :-- | :-- |
| 5173 | `web` | `npm run dev` |
| 8000 | `api` | `uvicorn app.main:app --reload` |

---

## Adapters

Optional checks. Off by default — turn on only what your setup actually has, so
nobody installs this kit and gets a screenful of checks that can never fire.
Each adapter is documented in the plugin's `adapters/<name>.md`.

| Adapter | Enabled | What it adds |
| :-- | :-- | :-- |
| `nested-repos` | no | Scans repos nested inside this one (vendored/submodule-ish checkouts the outer `git status` ignores). |
| `multi-repo-sweep` | no | Sweeps sibling git repos and registered worktrees under `workspace_root` (offline snapshot in `/afk`, safe `--ff-only` audit in `/yourturn`). |
| `worktree-hygiene` | no | Inventories safe-to-remove merged worktrees, unmerged local branches, stashes, and merged remote branches on `origin`. |
| `plan-hygiene` | no | Flags untracked or git-ignored `PLAN.md` files and reconciles recent `Plan:` commits against open plan items. |
| `symlink-repair` | no | Detects symlinks flipped into plain files by a Windows checkout, and offers to restore them. |
| `hooks-path` | no | Ensures `core.hooksPath` points at a versioned hooks directory so shared pre-commit hooks actually run. |
| `mirror-skills` | no | Syncs a skills directory into a second agent tool's mirror (such as `.agents/skills/`) after pulling. |
| `queue-check` | no | Reports scheduled-automation queue jams, open PRs, and multi-stage schedule transitions. |
| `vault-journal` | no | Journals live outside the repo (Obsidian vault, cloud-synced folder). Requires `vault_root` in plugin config. |

---

## Notes

Free text the rituals should surface, plus optional settings for non-Claude tools
that do not have plugin `userConfig`:

- Confirm cloud sync has finished before leaving this machine.
- `closeout_auto_git: no` (set to `yes` only if you want `/closeout` to commit and fast-forward push verified work in Phase A without pausing for confirmation).
- Optional paths when running outside Claude Code plugin `userConfig`: `workspace_root`, `vault_root`, `journal_dir`, `handoff_dir`.
