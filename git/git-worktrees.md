# Git Worktrees

One repo, many working directories, each on its own branch, all sharing the same object store.

Use it for two branches at once without stashing or cloning: a hotfix while a feature is half-done, or an agent that needs its own isolated checkout (most common use case).

## Commands

```bash
git worktree add <path> <branch>   # branch in a new dir
git worktree add <path>            # new dir + branch named after it
git worktree add -b <new> <path>   # new dir + explicitly named branch
git worktree list                  # show all worktrees
git worktree remove <path>         # refuses if dirty; --force overrides
git worktree prune                 # drop stale entries
```

`lock`, `move`, and `repair` cover edge cases (removable drives, manual renames).

### Caveats

- One branch can only be checked out in one worktree (`add` refuses unless `--force`).
- The main worktree holds the real `.git/` directory. A linked worktree gets a `.git` file that points into `.git/worktrees/<name>` and shares the same object store — so deleting the main repo directory loses everything, while deleting a linked worktree only leaves a stale admin entry.
- Deleting a worktree with `rm -rf` instead of `git worktree remove` leaves that stale entry. `git worktree prune` cleans it up (Git also does this automatically after `gc.worktreePruneExpire`).
- `git worktree remove` refuses unclean worktrees and the main worktree. Dirty ones need `--force`.
- Submodules across worktrees are still incomplete; the man page advises against multiple checkouts of a superproject.

## What a clone costs that a worktree doesn't

### 1. Disk space & duplication

A clone copies the entire .git directory, all objects, all history, all branches. For a big repo (say 500 MB of history), your second clone is another 500 MB. A worktree shares the same .git object database; it only adds a working directory + a small index. So 10 worktrees ≈ one repo's worth of objects.

### 2. Network / time

A clone re-downloads from the remote (or copies locally). A worktree is instant, no transfer, no fetch.

### 3. Staying in sync

This is the big one. With two clones, you have two independent repositories. A commit on main in clone A does not exist in clone B until you fetch/pull. Branches, tags, stashes, remotes, all separate. You end up babysitting two repos and accidentally working against stale state.

With a worktree, everything is one repository. All worktrees share the same branches, the same commits, the same refs. Commit on main in one worktree and it's immediately visible from the other, no fetch, no push/pull between them.
