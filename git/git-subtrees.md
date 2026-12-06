# Git Subtrees

A subtree puts one repo inside another as a normal folder, keeping its full commit history. Git treats it as ordinary files whose history came from somewhere else.

Use it when you want to combine repos into one without losing history.

## Basic Commands

```bash
git subtree add  --prefix=<folder> <repo> <branch>    # import, full history
git subtree pull --prefix=<folder> <repo> <branch>    # pull later changes
git subtree split --prefix=<folder> -b <branch>       # extract folder as its own branch
```

**Subtree never "remembers" a remote link.** It only records the source in the merge commit’s message. If you later run `git subtree pull`, you must type the source again.

## --squash

`--squash` collapses the imported history into one "add <folder>" commit: cleaner log, but the source's individual commits are gone.

Pick one mode and stay in it. After a squashed `add`, pass `--squash` to every `pull` and `split --rejoin`; mixing modes makes Git merge the whole upstream history, which shows up as duplicated commits or unrelated-history errors.

## Example: moving a repo into a folder

```bash
cd ~/Desktop/github/vault/knowledge-base
git subtree add --prefix=java ~/Desktop/github/vault/java-learnings main
# push to remote when ready
```

Now `java/` is a normal folder and every commit from `java-learnings` is in the log. Keep the old clone around if you want to `subtree pull` from it later.

## Splitting back out

```bash
# 1. Extract the java/ folder's history into a new local branch
git subtree split --prefix=java -b java-learnings

# 2. Push that branch to a new repo on GitHub
#    The `:main` refspec means: take my local java-learnings branch
#    and make it the main branch in the new repo"
git push <new-repo-url> java-learnings:main
```

These two commands extract the `java/` folder from a monorepo and push it as a standalone repository, with its own clean history, not the whole monorepo's history.

## Subtree vs Submodule

|                | Subtree                      | Submodule                               |
| -------------- | ---------------------------- | --------------------------------------- |
| Content        | Merged into your repo        | Referenced, not merged                  |
| History        | Preserved in parent repo     | Separate                                |
| Workflow       | Normal (just files), no sync | Extra commands to sync                  |
| Split back out | Possible                     | Not needed (already separate)           |
| Use when       | You want one repo            | You want to reference but keep separate |

**`subtree add` records no remote**, only the merge commit that says where the history came from, so every later `pull` needs the path typed again. Adding a remote is convenience only.

Deleting the folder removes files, not history. There is no `.gitmodules` to clean up.

## See Also

- [git-worktrees.md](git-worktrees.md): many working directories, one repo.
