---
name: fixing-up-earlier-commits
description: Use when a change belongs in an earlier commit of an existing branch (including the user's own branch), or when asked to autosquash fixup!/squash! commits - especially when `git rebase -i` seems unavailable because there is no interactive terminal
---

# Fixing up earlier commits

`git rebase -i` works without a terminal: the todo-list editor is the only interactive part, and `GIT_SEQUENCE_EDITOR` replaces it with a command. Always add `</dev/null` and set `GIT_EDITOR=true` so nothing waits for input. If the harness refuses a command that sets `GIT_SEQUENCE_EDITOR`, use the cherry-pick fallbacks below instead.

Never rebase in the user's checkout. Build a rewritten copy of their branch in your own worktree, then apply it to their branch in a single step at the end, or hand it over. The session can be moved to the background at any moment, and this way the user's checkout is never left mid-rebase.

## Whose commits

A commit whose subject doesn't start with `[CLAUDE] ` belongs to the user. That includes commits you wrote that they've taken over: they remove the prefix to mark it. Never amend, reword, reorder or drop such a commit. Change it only through `fixup!` commits, plus a `squash!` with proposed message text if its message needs to change. The user folds them in.

## Setup

1. Record the user's branch:
   ```bash
   BRANCH=<user's branch>; ORIG=$(git rev-parse $BRANCH)
   USER_CHECKOUT=<path that has $BRANCH checked out, from `git worktree list`; empty if none>
   ```
   The user's work may be split across stacked branches (e.g. `dgms/<ticket>/first-part`, then `dgms/<ticket>/second-part` on top of it). List them with `git branch --list '*<ticket>*'`. Put each fixup on the branch that contains its TARGET, then rebuild the branches above it on top, and hand over a command for each branch.
2. Work in your own worktree (EnterWorktree, or `git worktree add .claude/worktrees/<topic>`). Check it's clean and not mid-rebase (see Checks), then:
   ```bash
   git switch -C claude/<topic> $ORIG
   ```

## Adding a fixup

Write the change against the code as it is at the target commit. Don't commit at the tip and move it back: that replays a diff onto code it wasn't written against.

1. Find the commit that introduced the problem (`git log -S`, `git blame`): `TARGET=<sha>`.
2. `ANCHOR=$TARGET`, or, if `fixup!`/`squash!` commits for TARGET already sit directly after it, the last of those.
3. Stop the rebase at ANCHOR (it is always the first todo line):
   ```bash
   GIT_SEQUENCE_EDITOR="sed -i '1s/^pick/edit/'" git rebase -i --no-autosquash $ANCHOR^ </dev/null
   ```
4. Make the change, then commit it, choosing the type:
   - **`fixup!` (preferred):** correcting a mistake, or where TARGET's message still describes the commit. `git commit --fixup=$TARGET`
   - **`squash!`:** when your commit's message says something that should survive in TARGET's message, such as why the change was needed. A `fixup!` body is thrown away on autosquash. `git commit --squash=$TARGET -m "<what to add to the message>"`. Pass `-m`, because without it git opens an editor.
   - **A separate commit, not a fixup:** when the change is subtle or debatable, or the user might want to revert it on its own. Commit it on top of the branch with its own message.
5. `GIT_EDITOR=true git rebase --continue </dev/null`
6. Verify: `git log --oneline` shows the new commit directly after TARGET (or its existing fixups), and `git diff $ORIG HEAD` shows only the fix.

On a conflict in step 5, assess it:
- If it's trivial to resolve in a way that clearly integrates the original intent of the code with the new change, resolve it.
- If there's any ambiguity, ask the user how the conflict should be resolved, showing up to 50 lines of the diff.

After resolving, `git add` the resolved files and repeat step 5. To give up, run `git rebase --abort`.

### Fallback: replay with cherry-pick

Same result as steps 3–5, without `GIT_SEQUENCE_EDITOR`:

```bash
git switch -C claude/<topic> $ANCHOR
# make the change, then commit the fixup! or squash! as in step 4
git cherry-pick $ANCHOR..$ORIG </dev/null
```

On a conflict, resolve it as above, `git add` the resolved files, then `GIT_EDITOR=true git cherry-pick --continue </dev/null`. To give up, `git cherry-pick --abort`.

## Autosquash: only when the user explicitly asks

Otherwise, `fixup!`/`squash!` commits stay as separate commits.

1. Check that every `fixup!`/`squash!`/`amend!` sits directly after its target, because autosquash silently moves a misplaced one next to its target (and the fallback below would fold it into the wrong commit). If this prints anything, fix the placement or ask:
   ```bash
   git log --reverse --format=%s $BASE..HEAD | awk '/^(fixup|squash|amend)! /{t=$0; sub(/^(fixup|squash|amend)! /,"",t); if (t != last) print "MISPLACED: " $0; next} {last=$0}'
   ```
   `BASE` is the commit the branch starts from: usually `main`, or the branch below it for a stacked branch. Ask if it's unclear.
2. `GIT_SEQUENCE_EDITOR=: GIT_EDITOR=true git rebase -i --autosquash $BASE </dev/null`
3. Verify: `git diff $ORIG HEAD` is empty and no `fixup!`/`squash!` subjects remain. Each `squash!` commit's `-m` text is now appended to its target's message.

If step 2 is refused, replay instead, folding each `fixup!`/`amend!` into the commit before it (only after step 1 printed nothing):

```bash
git log --reverse --format='%H %s' $BASE..HEAD > "$CLAUDE_JOB_DIR/tmp/commits.txt"
git switch -C claude/<topic>-squashed $BASE
while read -r sha subject; do
  case "$subject" in
    "fixup! "*) git cherry-pick -n --allow-empty "$sha" && git commit -q --amend --no-edit --allow-empty ;;
    "amend! "*) git cherry-pick -n --allow-empty "$sha" &&
                git log -1 --format=%B "$sha" | tail -n +3 > "$CLAUDE_JOB_DIR/tmp/msg.txt" &&
                git commit -q --amend --allow-empty -F "$CLAUDE_JOB_DIR/tmp/msg.txt" ;;
    *) git cherry-pick --allow-empty "$sha" > /dev/null ;;
  esac || break
done < "$CLAUDE_JOB_DIR/tmp/commits.txt"
```

It handles `fixup!` and `amend!` only; fold a `squash!` by hand. It stops at the first conflict: resolve it, then continue the loop from the next commit.

## Applying to the user's branch

If the branch is part of a stack, rebuild every branch above it too, and apply or give a command for each one.

Apply it yourself only if all of these hold:
- This is a foreground session (you have not been told you are running as a background job).
- `git rev-parse $BRANCH` still equals `$ORIG`.
- If `USER_CHECKOUT` is set, it passes the Checks below (run them with `git -C "$USER_CHECKOUT"`).

Then:
```bash
git branch -f $BRANCH claude/<topic>   # if it isn't checked out anywhere
```
If $BRANCH is checked out in `$USER_CHECKOUT`, step off it, move it and step back:
```bash
git -C "$USER_CHECKOUT" switch --detach
git branch -f $BRANCH claude/<topic>
git -C "$USER_CHECKOUT" switch -
```

Otherwise, leave `claude/<topic>` and tell the user:
- why you didn't apply it (backgrounded, branch moved, or checkout dirty or mid-rebase)
- `git log --oneline $BASE..claude/<topic>`
- the command to apply it, naming $BRANCH: `git branch -f $BRANCH claude/<topic>` if $BRANCH isn't checked out anywhere. If it is checked out (usually in the user's main folder), give the three commands above with that folder's full path. They put the user back on $BRANCH, moved, with uncommitted changes kept. Never use `reset --keep`, which moves whatever branch the folder has checked out by the time the user runs it.
- if the branch moved: what changed since `$ORIG`, and an offer to redo the work on the new tip

## Checks

Stop and tell the user if any of these print anything. Never abort or reset anything to make them pass.

```bash
test -z "$(git status --porcelain)" || echo "DIRTY"
for f in rebase-merge rebase-apply CHERRY_PICK_HEAD MERGE_HEAD REVERT_HEAD; do
  test -e "$(git rev-parse --git-path $f)" && echo "IN PROGRESS: $f"
done
```

## Never

- Rebase, stash, or `reset --hard` in the user's checkout
- Push or force-push unless asked
- Run `git commit --amend` while a rebase is stopped on a conflict. The conflicting commit doesn't exist yet, so it rewrites the commit before it. Resolve, `git add`, then `git rebase --continue`.
- Squash commits that the user hasn't asked to squash
- Amend, reword, reorder or drop a commit whose subject doesn't start with `[CLAUDE] `
