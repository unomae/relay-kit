# Adapter: worktree-hygiene

**Used by:** `/afk`, `/closeout`
**Turn it on if:** you routinely spin up git worktrees (from Claude Code, Codex, Orca, or
parallel feature branches) and want to catch stale worktrees, unmerged local branches, stashes,
and merged remote branches before they pile up.

## Why

Multi-agent and parallel-branch workflows create worktrees and feature branches faster than people
clean them up. Left unchecked, three problems appear:

1. Finished worktrees accumulate on disk and clutter every sweep.
2. Feature branches merged without a PR stay on `origin` forever.
3. Unmerged local branches and forgotten stashes silently strand work on one machine.

Inventorying all three read-only — and separating "safe to remove" from "needs human eyes" — keeps
cleanup boring and safe.

## Detect

### 1. Worktree inventory (read-only)

```bash
main_wt=$(git -C "$REPO_ROOT" worktree list --porcelain | awk '/^worktree /{sub(/^worktree /,""); print; exit}')
base=""
for cand in origin/main main origin/master master; do
  if git -C "$REPO_ROOT" rev-parse --verify "$cand" >/dev/null 2>&1; then base=$cand; break; fi
done

git -C "$REPO_ROOT" worktree list --porcelain | awk '
  /^worktree / { wt=substr($0,10); br=""; head="" }
  /^HEAD /     { head=$2 }
  /^branch /   { br=substr($0,8); sub(/^refs\/heads\//,"",br) }
  /^$/         { if (wt!="") print wt "\t" br "\t" head; wt="" }
  END          { if (wt!="") print wt "\t" br "\t" head }
' | while IFS=$'\t' read -r wt br head; do
  if [ "$wt" = "$main_wt" ] || [ "$wt" = "$REPO_ROOT" ]; then
    printf 'KEEP     %s (%s)\n' "$wt" "${br:-detached}"
    continue
  fi
  dirty=$(git -C "$wt" status --porcelain 2>/dev/null | wc -l | tr -d ' ')
  if [ "$dirty" = "0" ] && [ -n "$base" ] && git -C "$REPO_ROOT" merge-base --is-ancestor "$head" "$base" 2>/dev/null; then
    printf 'REMOVABLE %s (%s %s)\n' "$wt" "${br:-detached}" "${head:0:8}"
  else
    printf 'REVIEW    %s (%s dirty=%s %s)\n' "$wt" "${br:-detached}" "$dirty" "${head:0:8}"
  fi
done
```

### 2. Unmerged local branches and stashes (read-only)

```bash
git -C "$REPO_ROOT" branch --no-merged HEAD
git -C "$REPO_ROOT" stash list
```

### 3. Merged remote branches on `origin` (read-only, network check, no fetch)

```bash
git -C "$REPO_ROOT" ls-remote --heads origin | while read -r sha ref; do
  b="${ref#refs/heads/}"
  if [ "$b" = "main" ] || [ "$b" = "master" ]; then continue; fi
  if ! git -C "$REPO_ROOT" cat-file -e "$sha" 2>/dev/null; then
    printf '? %s (commit not present locally — unchecked)\n' "$b"
    continue
  fi
  git -C "$REPO_ROOT" merge-base --is-ancestor "$sha" origin/main 2>/dev/null || continue
  if git -C "$REPO_ROOT" worktree list --porcelain | grep -qx "branch refs/heads/$b"; then
    printf '  %s %s (merged; in use by worktree — report only)\n' "$b" "${sha:0:8}"
  else
    printf 'D %s %s (merged — deletable on approval)\n' "$b" "${sha:0:8}"
  fi
done
```

If `ls-remote` fails (offline or auth error), mark the remote-branch check **unchecked** with the
error — never substitute cached `git branch -r`, which retains branches already deleted remotely.

## Report

- Summarize worktrees as: `Worktrees: removable N | needs review N | active N`.
- List unmerged local branches (highlighting ones never pushed) and stash count.
- List `D` (merged, deletable) remote branches and note any merged branch still checked out by a
  worktree (`report only`).
- If everything is zero (0 removable, 0 review, 0 unmerged, 0 stashes, 0 deletable remote
  branches), collapse to one clean line or omit in `/afk`.

## Cleanup (only inside `/closeout` Phase B after explicit per-item approval)

- **Worktrees:** re-verify that each approved worktree is still clean and merged, then run
  `git -C "$REPO_ROOT" worktree remove "<path>"` — **never** pass `--force`, **never** run
  `git worktree prune`, and **never** delete local branches here.
- **Merged remote branches:** re-run the `ls-remote` check immediately before deleting, keep only
  approved items that still print `D`, and delete by explicit branch names (never unquoted shell
  word-splitting):
  ```bash
  git -C "$REPO_ROOT" push origin --delete <branch-1> <branch-2>
  ```
  Read back `git ls-remote --heads origin` to confirm removal, and record the deleted SHAs in the
  summary so any branch can be recreated from its commit if ever needed.

## Rules

- In `/afk`: strictly read-only. Report counts and candidates; never offer destructive cleanup
  without an explicit user request.
- Unmerged branches and `REVIEW` worktrees are **report only** — never propose deleting them.
- Never delete local branches automatically.
