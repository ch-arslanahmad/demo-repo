# Modifying Local Git Commits

A guide to rewriting local (+remote) commit history safely.

---

## Why Modify Commits?

- Fix a typo in a commit message
- Add forgotten files to a commit
- Combine or reorganize commits
- Remove sensitive data from a commit

> [!WARNING]
> Only modify commits that haven't been pushed to shared branches!

---

## Scenario 1: Modify the Last Commit

Use `git commit --amend` to change the most recent commit.

### Change the commit message:

```bash
git commit --amend -m "New commit message"
```

### Add new changes to the last commit:

```bash
git add forgotten_file.txt
git commit --amend --no-edit
```

`--no-edit` keeps the same message. Remove it to also change the message.

---

## Scenario 2: Modify an Older Commit (Not the Last)

Use interactive rebase to modify commits deeper in history.

### Example: Modify the 2nd commit from HEAD

```bash
git rebase -i HEAD~3
```

This shows the last 3 commits:

```
pick abc123 Commit message 1
pick def456 Commit message 2
pick ghi789 Commit message 3
```

### Steps:

1. Change `pick` to `edit` on the line you want to modify:

```
pick abc123 Commit message 1
edit def456 Commit message 2
pick ghi789 Commit message 3
```

2. Save and exit the editor

3. Make your changes:

```bash
git add your_files
git commit --amend
```

4. Continue the rebase:

```bash
git rebase --continue
```

---

## Scenario 2b: Squash Multiple Commits

Squash combines multiple commits into one. Useful when several commits do the same logical thing (e.g. "moved files", "moved files again", "moved files to correct folder"). Use Squash ONLY to combine repeating commits.

### The Quick Way (soft reset)

```bash
git reset --soft HEAD~3    # undo last 3 commits, keep changes staged
git commit -m "docs: reorganize file structure" # commit them all as one
```

However, now you need to force push if you've already pushed the original commits:

```bash
git push --force-with-lease
```

### The Interactive Way (rebase)

You can start interactive rebase from **any point** in history:

```bash
git rebase -i HEAD~4          # last 4 commits
git rebase -i abc1234         # after a specific commit
git rebase -i main            # all commits on branch not in main
```

This opens an editor:

```
pick abc123 first commit
pick def456 second commit
pick ghi789 third commit
pick jkl012 fourth commit
```

Change `pick` to `squash` (or `s`) on the commits you want to combine:

```
pick abc123 first commit
squash def456 second commit
squash ghi789 third commit
pick jkl012 fourth commit
```

- `squash` (or `s`) = combine into the commit above, merge messages
- `fixup` (or `f`) = combine into the commit above, discard that commit's message

Save and exit. Git opens another editor to write the combined commit message.

### Non-adjacent commits

Squashing only works on adjacent lines, so combining commit A with commit C means reordering them in the editor first. That is fiddly and conflict-prone, and in practice rarely worth it. Squash what's already adjacent, or leave the extra commit alone.

### Reset Flags Cheat Sheet

- `--soft`: undo the commits, keep the changes staged
- `--mixed`: undo the commits, keep the changes unstaged
- `--hard`: undo the commits and **delete** the changes

`--soft` is the safe default; `--hard` destroys uncommitted work.

---

## Scenario 2c: Squash on Merge

`git merge --squash <branch>` stages the whole branch as one change, then you commit once; its individual commits never enter main's history.

---

## Scenario 3: Commit Already Pushed

### If it's the most recent commit on the branch:

```bash
git commit --amend
git push --force
```

> [!CAUTION]
> This will rewrite history. If others have pulled, they'll have issues. Coordinate with your team!

### If it's an older pushed commit:

```bash
git rebase -i HEAD~n
# make your changes
git push --force
```

### Safer alternative (create new commit to revert):

```bash
git revert <commit-hash>
git push
```

This creates a new commit that undoes the changes, preserving history.

---

## Common Scenarios Quick Reference

| Scenario                           | Command                                            |
| ---------------------------------- | -------------------------------------------------- |
| Fix last commit message            | `git commit --amend -m "New message"`              |
| Add files to last commit           | `git add <files> && git commit --amend --no-edit`  |
| Modify middle commit               | `git rebase -i HEAD~n` → change `pick` to `edit`   |
| Squash last N commits              | `git reset --soft HEAD~N && git commit`            |
| Squash with rebase                 | `git rebase -i HEAD~N` → change `pick` to `squash` |
| Undo last commit (keep changes)    | `git reset --soft HEAD~1`                          |
| Undo last commit (discard changes) | `git reset --hard HEAD~1`                          |
| Revert a pushed commit             | `git revert <commit-hash>`                         |
| Force push amended commit          | `git push --force`                                 |

---

## Visual: Interactive Rebase Flow

```
Before rebase -i HEAD~3:

HEAD
  ↓
ghi789 (3rd commit - newest)
  ↓
def456 (2nd commit - target)
  ↓
abc123 (1st commit - oldest)

After marking "edit" on def456 and amending:

HEAD
  ↓
ghi789' (replayed on top - new hash, same content)
  ↓
def456' (modified - new hash)
  ↓
abc123 (unchanged)
```

rebasing def456 does not leave ghi789 alone. Every commit _after_ the one you edit gets replayed onto the new parent, so it comes out with a new hash too, same content, different commit (as long as later commit does not conflict), i.e., rewritten history.

## Best Practices

1. **Backup first:** Create a branch backup before rewriting history

   ```bash
   git branch backup-branch
   ```

2. **Use `--force-with-lease`** instead of `--force` for safer pushes

   ```bash
   git push --force-with-lease
   ```

> [!NOTE]
> `--force-with-lease` flag means, only overwrite if no one else updated the branch after I last fetched (pulled).

3. **Never rewrite public/shared history** unless absolutely necessary

4. **Use `git reflog`** if things go wrong - it tracks all HEAD movements

   ```bash
   git reflog
   git reset --hard HEAD@{n} # to go back to a previous state
   ```

5. **Interrupted rebase?** Use `git rebase --abort` to cancel completely and start fresh.

---

## When to Use Rebase vs When It's Overkill

Rebase to fix local commit messages, squash WIP, or reorder before opening a PR. Skip it when you only need to add a missed file, when the change is a small fix, when the commits are already pushed (revert instead), or when you're in a hurry.

> [!TIP]
> If you're spending more than 5 minutes on rebase for simple changes, just make a new "fix" commit. Clean history is nice, but not worth hours of debugging.
