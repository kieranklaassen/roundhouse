The Mac brief for the second follow-up (one command, one tap)

Read first, write only what is listed, and nothing else: comment on nothing
else, resolve no thread, merge or approve nothing, start or re-run no check,
change no draft state, add no credit or co-author line, push nothing.

Texts are on the fork's `pr-texts` branch, at the TOP LEVEL of that branch.

```sh
set -euo pipefail
cd "$(mktemp -d)"
git clone -q --depth 1 --branch pr-texts https://github.com/kieranklaassen/roundhouse.git texts
cd texts

# 1. Read the state before writing anything.
gh pr view 3077 --repo roundhouse-rb/roundhouse --json state,mergedAt,title
git ls-remote https://github.com/kieranklaassen/roundhouse.git refs/heads/record-predicate-contracts

# 2. Open it as a DRAFT, from the fork's branch into main.
NEW=$(gh pr create --repo roundhouse-rb/roundhouse --draft \
  --base main --head kieranklaassen:record-predicate-contracts \
  --title "Ask the class, and leave a record's empty? alone" \
  --body-file record-predicates-2.md \
  | tee /dev/stderr | grep -oE '[0-9]+$')
echo "opened #$NEW"

# 3. Answer the four review threads on the merged #3077, the new number in place of #NEW.
for pair in \
  "5054237113:reply-3077-isa.md" \
  "5054544975:reply-3077-isa.md" \
  "5054237118:reply-3077-present.md" \
  "5054544979:reply-3077-major.md" \
  "5054237123:reply-3077-modules.md" ; do
  id="${pair%%:*}"; file="${pair#*:}"
  sed "s/#NEW/#$NEW/g" "$file" > /tmp/reply-body.md
  gh api -X POST "repos/roundhouse-rb/roundhouse/pulls/3077/comments/$id/replies" \
    -F body=@/tmp/reply-body.md --jq '.id'
done
```

If `gh pr view 3077` does not say MERGED, stop and report: the texts claim it
is. If `gh pr create` reports a pull request already open for that branch,
stop and report its number rather than opening a second one.
