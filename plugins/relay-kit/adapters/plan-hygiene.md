# Adapter: plan-hygiene

**Used by:** `/afk`, `/yourturn`, `/closeout`
**Turn it on if:** your repo tracks work in `PLAN.md` files (root or per-project) and uses plan
IDs (such as `P-12` or `Plan: P-12` commit trailers) to keep plans aligned with commits.

## Why

Two quiet failures break plan-driven handoffs:

1. **An untracked or `.gitignore`d `PLAN.md`.** You update a plan on machine A, commit and push
   everything else, and arrive on machine B where the plan either does not exist or shows last
   week's version. Standard `git status` hides ignored files completely.
2. **Stale unchecked items.** Commits land referencing a plan item, but nobody ticks it off or
   moves it to the changelog, so the next session wastes time re-checking finished work.

## Detect

### 1. Plan file tracking check (untracked or git-ignored `PLAN.md`)

Check all `PLAN.md` / `plan.md` files in the repo (skipping `node_modules`, `.git`, build outputs,
and known local pointer/template paths listed in your config's **Notes**):

```bash
# Untracked PLAN files (will not sync via Git until added and committed)
git -C "$REPO_ROOT" ls-files --others --exclude-standard -- 'PLAN.md' '*/PLAN.md' '*/*/PLAN.md' 'plan.md' '*/plan.md' \
  | awk '{ print "?? " $0 }'
# Git-ignored PLAN files (matched by .gitignore; descends into ignored directories too)
git -C "$REPO_ROOT" ls-files --others --ignored --exclude-standard -- 'PLAN.md' '*/PLAN.md' '*/*/PLAN.md' 'plan.md' '*/plan.md' \
  | awk '{ print "!! " $0 }'
```

- `?? <path>` → **untracked PLAN** (will not sync via Git until added and committed).
- `!! <path>` → **ignored PLAN** (matched by `.gitignore`; will never sync via Git).
- Empty output with exit 0 → all discovered plan files are tracked in Git (note: tracking does
  not prove they have been pushed).

### 2. Recent commits vs open plan items (last 7–14 days)

If your repo tags commits with a `Plan: <ID>` trailer (or `<ID>` in the subject):

```bash
# Commits in the last 14 days carrying a Plan: trailer
git -C "$REPO_ROOT" log --since='14 days ago' --format='%h %s | %(trailers:key=Plan,valueonly,separator=,)' \
  | awk -F' [|] ' 'NF>=2 && $2 ~ /[^[:space:]]/ { print }'
```

Compare those IDs against unchecked items in `PLAN.md`:
- **Open item with progress commits** → flag as a reminder ("likely ready to update or close —
  verify evidence before ticking off"). Never treat a progress commit alone as proof of completion.
- **Orphan ID** (referenced in commits, not found in `PLAN.md` or `CHANGELOG.md`) → flag once.

## Report

- **Tracking check:** always report the raw counts in `/yourturn` (and in `/afk` whenever > 0):
  `PLAN tracking: untracked N, ignored M`. List every relative path that is untracked or ignored.
  **Never read or print the contents of ignored files**, and never auto-`git add` them.
- **Reconciliation:** list open items with progress commits and any orphan IDs; if none, report
  `Plan reconciliation: N open items, no drift signals`.
- If either command fails, report **unchecked** with the error — never print "all tracked".

## Rules

- Read-only. Never stage, move, edit, or check off plan items automatically.
- In `/closeout` Phase B, only close or update plan items after showing per-item commit and
  verification evidence and receiving explicit approval.
- Respect any excluded template or local-pointer paths documented in `.claude/relay.config.md`
  **Notes**.
