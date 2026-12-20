---
name: afk
version: 1.2.0
description: |
  Read-only end-of-session sweep: what did I leave behind before walking away from this machine?
  Triggers on "afk", "logging off", "done for today", "packing up", "switching to my other machine".
  Never commits, pushes or stops anything on its own — it reports, the user decides.
user-invocable: true
tags:
  - workflow
  - sync
  - cross-device
---

# AFK

The first of the three relay rituals: **`/afk` leaves the machine clean**, `/handoff` writes down
what only exists in the conversation, `/yourturn` picks the work back up.

## Why this exists

Broken handoffs almost never start at the arrival end. They start at the departure end — the
other machine pulls, finds nothing, and only then discovers the work was committed but never
pushed, or a service is still holding a port, or the one file that explained the state was never
written. By then you are somewhere else.

`/afk` is the checklist you run *before* that.

## Core principles

- **Read-only scan, then a list.** It tells you what is still loose. You decide what to do.
- **Never** commit, push, stash, reset, restore files, stop services or delete anything on its own.
- Keep a short record per check: **checked** (scope and finding, including problems),
  **not checked** (missing tool or access), **failed** (attempted, include the error), or
  **not applicable** (disabled or outside scope). Keep going after independent failures.
  Group successful checks and disabled adapters. Retain each failure and skipped check
  with its reason even when this exceeds the line budget. Local refs cannot prove remote state.

## Steps

### Step 0 — Platform, host, repo root

```bash
hostname
uname -s                                   # Darwin on macOS, MINGW*/MSYS* on Git Bash
REPO_ROOT=$(git rev-parse --show-toplevel 2>/dev/null)
```

If you are inside a git worktree rather than the main checkout, say so — the sweep still runs,
but the user should know which tree they are looking at:

```bash
[ "$(git rev-parse --path-format=absolute --git-dir)" != "$(git rev-parse --path-format=absolute --git-common-dir)" ] && echo "worktree session"
```

Always compare absolute paths: inside a subdirectory, `--git-dir` can be absolute while
`--git-common-dir` is relative (`../.git`), which would otherwise misreport a main checkout as a
worktree.

If `REPO_ROOT` is empty, fall back to the configured `repo_root` (`${user_config.repo_root}`).
If that is empty too, report the host and stop guessing.

Read the relay config at `${user_config.config_path}` if it exists. Its **Projects**, **Services**
and **Adapters** tables drive the rest of this sweep. If it does not exist, run the git checks
anyway and mention once that a config would make the sweep project-aware.

### Step 1 — Main repo sweep

```bash
git -C "$REPO_ROOT" status --short --branch
git -C "$REPO_ROOT" log @{u}..HEAD --oneline 2>/dev/null   # committed but not pushed
```

Report in this order of severity:

- **Committed but not pushed** — highest priority. This is the single most common way a handoff
  breaks: the work exists, and the other machine cannot see it.
- **Uncommitted changes** — list the files. Anything that is notes, docs or agent-facing state
  ranks above code here: those are exactly the files the next session reads first.
- **Untracked files** — list them, but separate "new files that should be tracked" from
  "junk that was never going to be committed" (lock files, local databases, build output).
  Do not nag about the second kind.
- **A branch with no upstream** — remind the user that pushing needs `-u` the first time.

### Step 1a — Work outside Git

Consider only outputs you know this session produced, including reports, previews and drafts.
Never search the machine or other sessions. Use explicit user decisions and check known paths
within scope without opening private content. Count each output once:

- **Saved** — confirmed at its intended destination. Say if availability elsewhere is unknown.
- **Pending** — a wanted output is temporary, unsaved or missing. Lead with this risk.
- **Discarded by choice** — the user explicitly declined to keep it. Leave it alone.
- **Unverified** — insufficient evidence or a failed check. Give the reason.

Omit this section if there were no known outputs. Never archive, move, open or delete anything.

### Step 2 — Drift on the projects you touched

Only check projects this session actually touched. Do not sweep the whole repo; that just makes
noise the user learns to skip.

Touched projects come from the union of: paths in `git status --short`, paths in
`git diff --name-only @{u}..HEAD`, and anything you know you edited this session.

For each one, look up its row in the relay config and compare timestamps:

```bash
git -C "$REPO_ROOT" log -1 --format=%ct -- <project>
git -C "$REPO_ROOT" log -1 --format=%ct -- <first-read path>
```

- Code or changelog newer than the first-read doc, or state changed this session while the entry
  document did not → **possible drift**.
- Both updated together → no drift.
- Not enough evidence → "unverified". Do not guess.

Drift is a **soft warning only**. `/afk` never edits the first-read document.

### Step 3 — Machine-local settings in a shared file

If `.claude/settings.json` is tracked by git, machine-local preferences written into it by the
UI will follow you to the other machine and cause a conflict there.

```bash
git -C "$REPO_ROOT" ls-files --error-unmatch .claude/settings.json >/dev/null 2>&1 \
  && git -C "$REPO_ROOT" diff --name-only -- .claude/settings.json
```

If it shows up as modified, say so and offer the fix — move the machine-local keys to
`.claude/settings.local.json`, which is git-ignored and still takes precedence. **Only after the
user says yes.** No hit, no line in the output.

**Before restoring `.claude/settings.json` after the user agrees:** `git checkout -- .claude/settings.json`
discards the whole file, including any other uncommitted edits (such as newly added permissions),
with no undo. Verify that *only* the machine-local keys changed before restoring:

```bash
# Replace the key regex with the actual machine-local key names being moved.
# Ignore trailing commas and whitespace so comma churn on the previous line does not false-positive.
norm() { grep -vE '"(agentPushNotifEnabled|inputNeededNotifEnabled)"' | sed 's/,[[:space:]]*$//; s/^[[:space:]]*//; s/[[:space:]]*$//' | grep -v '^$'; }
diff <(git -C "$REPO_ROOT" show HEAD:.claude/settings.json | norm) <(norm < "$REPO_ROOT/.claude/settings.json")
```

- No output → only those machine-local keys changed; safe to move them and restore the shared file.
- **Any output → stop and do not restore.** Show the extra diff lines to the user so they can keep
  or commit them first; moving the machine-local keys into `.claude/settings.local.json` is still
  safe.

### Step 4 — Running services

Ports come from the **Services** table in the relay config. With no config, skip this step
rather than guessing at ports.

```bash
ports='<port>|<port>'   # from the Services table, e.g. '5173|8000'
scan_rc=0
matches=
case "$(uname -s)" in
  MINGW*|MSYS*|CYGWIN*)
    listeners=$(netstat -ano 2>&1) || scan_rc=$?
    if [ "$scan_rc" -eq 0 ]; then
      matches=$(printf '%s\n' "$listeners" | awk -v ports="$ports" '$1=="TCP" && $2 ~ (":(" ports ")$") && $4=="LISTENING"')
    fi ;;
  *)
    listeners=$(lsof -nP -iTCP -sTCP:LISTEN 2>&1) || scan_rc=$?
    # lsof exits 1 with no output when nothing is listening — that is a clean result, not an error
    if [ "$scan_rc" -eq 1 ] && [ -z "$listeners" ]; then scan_rc=0; fi
    if [ "$scan_rc" -eq 0 ]; then
      matches=$(printf '%s\n' "$listeners" | awk -v ports="$ports" '$NF=="(LISTEN)" && $(NF-1) ~ (":(" ports ")$")')
    fi ;;
esac
if [ "$scan_rc" -ne 0 ]; then
  printf 'service scan unconfirmed (exit=%s)\n%s\n' "$scan_rc" "$listeners"
elif [ -n "$matches" ]; then
  printf '%s\n' "$matches"
else
  echo 'nothing listening on the configured ports'
fi
```

Judge the printed result, not a raw exit code: `lsof` uses exit 1 for both "nothing found" and
some errors, and a bare `grep` pipeline would turn a failed scan into "nothing listening". Match
on the listening column and an exact port at the end of the address, so `:5173` does not also
catch `:51730` or a remote port.

- Something still listening: name the port and its project, and note that the other machine
  will hit a port conflict or a locked database if it starts the same service.
- Nothing listening: one line saying so.
- **Scan unconfirmed**: report it as unverified with the exit code and the error text. Never
  report it as "nothing listening".

### Step 5 — Projects missing from the config

New top-level directories that never made it into the relay config are how the *next* session
ends up reading the wrong file.

```bash
CFG="$REPO_ROOT/${user_config.config_path}"
if [ -f "$CFG" ]; then
  cfg_text=$(cat "$CFG")
  _dir_nonempty() {
    local _f
    for _f in "$1"/* "$1"/.[!.]* "$1"/..?*; do
      [ -e "$_f" ] || [ -L "$_f" ] && return 0
    done
    return 1
  }
  for d in "$REPO_ROOT"/*/; do
    [ -d "$d" ] || continue
    name=${d%/}; name=${name##*/}
    case "$name" in .*|node_modules|dist|build|target|vendor) continue;; esac
    _dir_nonempty "$d" || continue
    case "$cfg_text" in
      *"$name"*) ;;
      *) echo "not in relay config: $name/" ;;
    esac
  done
fi
```

Pure bash (no `basename`, `ls`, or `grep` forks inside the loop): compatible with macOS bash 3.2
and avoids slow per-directory subprocess spawning on Windows Git Bash.

Offer to add the missing rows. **Wait for a yes.** Nothing missing → say nothing.

### Step 6 — Adapters

Run the checks enabled in the config's **Adapters** table, reading each one's instructions from
the plugin's `adapters/<name>.md`. Group disabled adapters on the scope line.

### Step 7 — The list, and the follow-up questions

End with the checklist, then any offers to act. Every offer waits for a yes; that is what keeps
this skill read-only by default.

If the repo keeps a daily journal and today's entry does not exist yet, mention it once. Do not
insist — `/afk` is an operational sweep, journalling is reflection, and they are different jobs.

## Output

Under 35 lines. Only flag things that will actually make the next session stumble; untracked junk
is not one of them. If everything is clean, say so in one line instead of padding a checklist.

```markdown
**AFK sweep**
- Host: <hostname> | Repo: <path> <(worktree) if applicable>
- Scope: local snapshot | <checks and results, including gaps and reasons>
- Session outputs: <saved / pending / discarded by choice / unverified counts and exceptions>

**Loose ends**
- Committed but not pushed: <N> commits — `git push`
- Uncommitted: <files>
- <nested repo / adapter findings>

**Services still up**
- :5173 web — the other machine will collide on this port
- (or "nothing listening", or "scan unconfirmed (exit=N)")

**Drift on projects you touched**
- `<project>` — first read: `<path>` | drift: none / possible / unverified
  - evidence: <what you compared>

**Other**
- Today's journal: written / not yet
- Relay config: all projects listed / `<name>/` missing
- <notes from the config's Notes section>

**Verdict**
- Pending outputs, unpushed work or failed Git checks: deal with these first. Otherwise list
  outstanding checks or say local checks clean only if all applicable checks succeeded.

**Next**
- On the other machine, run `/yourturn`
- Handing off to another tool or a fresh session? Run `/handoff` first
```
