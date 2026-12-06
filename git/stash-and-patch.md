# Stash and Patch Files

## Stash

Saves your uncommitted changes so you can switch branches, pull, or fix a hotfix, then come back to your work.

```bash
git stash          # save tracked changes (modified + staged)
git stash -u       # also grab untracked files
git stash list     # see all saved stashes
git stash pop      # restore (stash in branch) and remove from stash
git stash apply    # restore but keep it in the stash list
```

Untracked files are **not** stashed by default. Forgetting `-u` is the classic way to loose your uncommited work.

A stash is commit objects behind `refs/stash`, never attached to a branch, which is why a dropped stash is usually still recoverable. It is local only, so there is no normal way to move it to another machine; if `git stash drop` was a mistake, keep the SHA it printed.

If `pop` or `apply` hits a conflict, the stash is **not** dropped. If the branch has moved too far, `git stash branch <name>` replays it on the exact commit it was created from.

## Patch Files

A patch file is plain text holding raw differences.

### Creating a Patch

```bash
git diff > my-changes.patch            # unstaged tracked changes only
git diff HEAD > my-changes.patch       # staged + unstaged tracked changes
git diff --binary > my-changes.patch   # same, but include binary files
git add -N <file>                      # include untracked files first
git stash show -p > my-stash.patch     # tracked changes, from a stash
git stash show -p -u > my-stash.patch  # + untracked files
```

`git diff` alone skips anything you already `git add`ed; `git diff HEAD` catches both.

### Applying a Patch

```bash
git apply my-changes.patch          # apply to the working tree, nothing staged
git apply --index my-changes.patch  # apply and stage it
```

If the file has changed since you made the patch, `git apply -3` does a three-way merge and leaves normal conflict markers instead of failing. It needs blob IDs, which plain `git diff` provides.

If that fails too, `git apply --reject my-changes.patch` applies what it can and leaves `.rej` files for the parts that failed; fix those and delete them. They are not tracked and do not apply themselves. Binary hunks can't be rejected.
