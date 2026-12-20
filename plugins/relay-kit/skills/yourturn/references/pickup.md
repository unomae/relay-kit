# Pickup transaction

Run this block in Bash at the selected checkout, first with `RELAY_PHASE=begin`, then
with `RELAY_PHASE=finish` **only** at Step 9. For finish supply the exact `RELAY_RUN`
printed by begin and the synced `RELAY_AFTER`. Pass values as quoted data. Use the
same cache root both times. Each invocation is independent. Never source cache data.

```bash
(
set -eu
set -o pipefail
umask 077
fail() { printf 'Pickup not recorded: %s\n' "$1" >&2; exit 1; }
root=$(git rev-parse --show-toplevel)
branch=$(git symbolic-ref -q HEAD) || fail 'detached HEAD'
head=$(git rev-parse --verify HEAD)
cache=${XDG_CACHE_HOME:-"$HOME/.cache"}/relay-kit
case "$cache" in /*|[A-Za-z]:/*) ;; *) fail 'cache path must be absolute' ;; esac
case "$cache/" in "$root/"*) fail 'cache inside checkout' ;; esac
# Include the checkout, not just the shared Git directory.
key=$(printf '%s\0%s\0' "$root" "$branch" | git hash-object --stdin)
state="$cache/pickup-$key"
mkdir -p "$cache" || fail 'cache unavailable'
mkdir "$state.lock" || fail 'cache busy or unavailable'
trap 'rmdir "$state.lock" 2>/dev/null || :' EXIT
trap 'exit 1' HUP INT TERM
base=$head
stamp=-
owner=-
legacy="$cache/last-relay-$(printf '%s\n' "$root" | LC_ALL=C sed 's|[^A-Za-z0-9._-]|_|g')"
if [ -e "$state" ]; then
  [ "$(wc -l < "$state" | tr -d ' ')" = 1 ] || fail 'invalid pickup record'
  IFS=$'\t' read -r base stamp owner < "$state" || fail 'unreadable record'
  printf '%s\t%s\t%s\n' "$base" "$stamp" "$owner" | cmp -s - "$state" || fail 'invalid record'
elif [ -f "$legacy" ]; then
  IFS=$'\t' read -r base stamp < "$legacy" || fail 'unreadable legacy bookmark'
  printf 'Legacy checkout bookmark (branch unknown); verify range.\n'
fi
[[ $base =~ ^[0-9a-f]{40}$ || $base =~ ^[0-9a-f]{64}$ ]] || fail 'invalid base'
[[ $stamp = - || $stamp =~ ^[0-9]{4}-[0-9]{2}-[0-9]{2}\ [0-9]{2}:[0-9]{2}\ [+-][0-9]{4}$ ]] || fail 'invalid date'
[[ $owner = - || $owner =~ ^[0-9a-f]{40}$ || $owner =~ ^[0-9a-f]{64}$ ]] || fail 'invalid run'
git merge-base --is-ancestor "$base" "$head" || fail 'base absent or history changed'
case "${RELAY_PHASE:-}" in
  begin)
    # Preserve the original base and date even if the last pull already landed.
    owner=$(printf '%s\n' "$key" "$owner" "$base" "$head" "$$" "$RANDOM" "$(date +%s)" | git hash-object --stdin)
    ;;
  finish)
    [ "$owner" != - ] && [ "$head" = "${RELAY_AFTER:?}" ] || fail 'HEAD changed or already finished'
    [ "$(git hash-object --stdin < "$state")" = "${RELAY_RUN:?}" ] || fail 'superseded run or changed base'
    base=$head
    stamp=$(date '+%Y-%m-%d %H:%M %z')
    owner=-
    ;;
  *) fail 'unknown phase' ;;
esac
[ "$(git symbolic-ref -q HEAD)" = "$branch" ] && [ "$(git rev-parse HEAD)" = "$head" ] || fail 'checkout changed'
# One atomic replacement carries both the bookmark and pending status.
tmp=$(mktemp "$state.lock/next.XXXXXXXX")
trap 'if [ -f "$tmp" ]; then rm -- "$tmp"; fi; rmdir "$state.lock" 2>/dev/null || :' EXIT
printf '%s\t%s\t%s\n' "$base" "$stamp" "$owner" > "$tmp"
mv "$tmp" "$state"
if [ "$RELAY_PHASE" = begin ]; then
  printf 'RELAY_BASE=%s\nRELAY_STAMP=%s\nRELAY_BEFORE=%s\nRELAY_KEY=%s\nRELAY_RUN=%s\n' \
    "$base" "$stamp" "$head" "$key" "$(git hash-object --stdin < "$state")"
else
  printf 'recorded pickup anchor %.8s\n' "$head"
fi
)
```

A nonzero exit or missing receipt means unconfirmed. Stop before pulling if begin fails.
Report the failed operation; never delete a lock or discard a bookmark to make a retry pass.
A hard kill during the short cache update may leave a lock. Ask the user to inspect it after
checking for other writers. The lock serializes pickup records, not unrelated Git commands.
Legacy records have no branch identity; import only a verified ancestor and disclose the limit.
