# Adapter: multi-repo-sweep

**Used by:** `/afk`, `/yourturn`, `/closeout`
**Turn it on if:** you work across multiple sibling git repositories under one workspace folder
(plus git worktrees registered to them), and a single-repo sweep keeps missing commits left in a
neighbouring repo.

## Why

A single-repo `/afk` or `/yourturn` only sees the checkout you ran it in. When you keep several
parallel repositories under one workspace root — or spin up temporary git worktrees across
them — unpushed work in a sibling repo stays invisible until you arrive at the other machine,
and an offline local snapshot (`unpushed=0`) cannot prove you are not behind `origin`.

Splitting the check in two solves both halves: `/afk` runs a fast offline local snapshot;
`/yourturn` fetches per shared Git directory and fast-forwards only clean, strictly-behind
checkouts.

## Configure

Set `workspace_root` in the plugin's machine-level configuration (or in `.claude/relay.config.md`
**Notes** when using a non-Claude tool):

```
multi-repo-sweep: workspace_root = ~/dev
```

Keep sibling experimental repos directly one level under `workspace_root` (no extra wrapper
folder), or the top-level discovery will not see them.

## Detect

### In `/afk` (offline, read-only local snapshot)

Discover top-level git repos under `workspace_root`, expand each repo's registered worktrees via
`git worktree list --porcelain` (deduplicated by absolute path), and report branch, dirty count,
unpushed commits, unmerged local branches, and stashes:

```bash
WS="<workspace_root>"
seen=""
for d in "$WS"/*/; do
  [ -e "$d/.git" ] || continue
  while IFS= read -r wt; do
    case "$seen" in *"|$wt|"*) continue ;; esac
    seen="${seen}|$wt|"
    branch=$(git -C "$wt" symbolic-ref -q --short HEAD 2>/dev/null || echo "DETACHED")
    dirty=$(git -C "$wt" status --porcelain 2>/dev/null | wc -l | tr -d ' ')
    if git -C "$wt" rev-parse --abbrev-ref '@{u}' >/dev/null 2>&1; then
      ahead=$(git -C "$wt" rev-list --count '@{u}..HEAD' 2>/dev/null || echo "?")
    else
      ahead="no-upstream"
    fi
    stashes=$(git -C "$wt" stash list 2>/dev/null | wc -l | tr -d ' ')
    printf '%s | %s | dirty=%s | ahead=%s | stash=%s\n' "$wt" "$branch" "$dirty" "$ahead" "$stashes"
  done < <(git -C "$d" worktree list --porcelain 2>/dev/null | awk '/^worktree /{sub(/^worktree /,""); print}')
done
```

For `ahead=no-upstream` with `dirty=0`, check whether `HEAD` is already an ancestor of
`origin/main` or `main` (or `master`); if so, treat it as clean/merged rather than unpushed work.

### In `/yourturn` (network-aware audit + safe fast-forward)

Fetch once per shared Git directory (non-interactive credentials), then check every worktree's
ahead/behind counts. Only when a checkout is **clean**, has an upstream, and is **strictly behind**
(`ahead=0`, `behind>0`), run `git -C "$wt" pull --ff-only`:

```bash
# Per shared git-common-dir:
GIT_TERMINAL_PROMPT=0 GCM_INTERACTIVE=never git -C "$wt" fetch --quiet

# Per worktree (only after fetch succeeds):
counts=$(git -C "$wt" rev-list --left-right --count '@{u}...HEAD' 2>/dev/null) || counts=""
# counts prints: "<behind>\t<ahead>"
```

Leave dirty, diverged, detached, and no-upstream worktrees completely untouched and report them.
If a fetch fails (offline, auth required), mark that repo **unverified** — never infer `behind=0`
from stale tracking refs.

## Report

- **In `/afk`:** group clean worktrees into one line (`Checked: N worktrees, no uncommitted or
  unpushed work in local snapshot — remote sync not verified`). List every dirty, unpushed, or
  unverified worktree individually.
- **In `/yourturn`:** always include one mandatory summary line even when everything is clean:
  `Multi-repo audit: N worktrees, M behind (P pulled), K unverified`. List each pulled, skipped,
  dirty, diverged, or failed worktree with its reason.

## Rules

- `/afk` stays strictly offline and read-only. Never fetch, pull, commit, push, or stash.
- `/yourturn` only runs `--ff-only` on clean, strictly-behind checkouts. Never auto-merge,
  auto-stash, or guess an upstream for untracked branches.
- A read-only backup or mirror repo listed in Notes must be skipped by any write or pull step.
