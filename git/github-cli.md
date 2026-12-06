# Github CLI

Github CLI is the way in which you can interact with github from the terminal.

It is a powerful tool that allows you to manage your repositories, issues, pull requests, and more without leaving the command line.

- [x] How is it going

## Features

- [x] Create and manage repositories (local to remote, public/private, and vice versa)
- [x] Create and manage issues and pull requests
- [x] View and manage notifications
- [x] Clone repositories and manage local branches
- [x] Delete a repo
- [x] plugins

## Install

[Install Guide is HERE.](https://github.com/cli/cli/blob/trunk/docs/install_linux.md)

After installation,

```bash
gh auth login # for authentication
```

## Basics

```bash
gh auth login # for login

gh repo list # to list your own repos

gh repo list username --limit 1000 --json name,url # list repos in JSON

gh repo list username  # lists another user’s repos
gh repo list org-name  # lists all repos in an org

```

## Upload a local repo to remote (GitHub)

To make a local repo into a remote one.

Go inside the local repo and run the following command:

```bash
cd repo-folder
gh repo create knowledge-mcp --source=. --public --push --clone=false
# gh repo create <repo-name> --source=. --public --push --clone=false
```

Flags:

- `--source=.`, use current dir as source
- `--public`, public repo (use --private for private)
- `--push`, push immediately after create
- `--clone=false`, don't clone locally after

## Change visibility of a repo

Change remote repo visibility.

For example to make the repo private, run the following command:

```bash
gh repo edit --visibility private # if you are in the repo folder (locally)
gh repo edit ch-arslanahmad/knowledge-mcp --visibility private  # by username/repo-name
```

> [!WARNING]
> To make a repo public, you must also pass `--accept-visibility-change-consequences` flag, otherwise it will fail with an error.:
>
> ```bash
> gh repo edit --visibility public --accept-visibility-change-consequences
> ```

## Delete a Repository

It is easier (hence dangerous) to delete a repository (if you have permission),

```shell
gh repo delete username/repo-name        # asks for confirmation
gh repo delete username/repo-name --yes  # no confirmation
```

## View and manage Issues of a repo

```bash
gh issue create      # open a new issue
gh issue list        # list issues
gh issue view <n>      # show one issue
gh issue comment <n>    # comment on an issue
gh issue close <n>       # close it
gh issue reopen <n>       # reopen it
gh issue edit  <n>       # edit title/body/labels
gh issue delete <n>     # delete it
```

## View and manage PRs of a repo

```bash
gh pr create         # open a pull request
gh pr list           # list pull requests
gh pr view           # show one PR (on branch by default otherwise mention PR number)
gh pr checkout       # switch to the PR's branch locally
gh pr diff           # show the PR's changes
gh pr checks         # CI status for the PR
gh pr review         # approve or request changes
gh pr merge          # merge it
gh pr ready          # mark a draft as ready for review
gh pr close          # close without merging
gh pr edit           # edit title/body
```

### View and manage workflows (CI, Github Actions) of a repo

```bash
gh run list # see all runs in a repo
gh run view 45013179247 --log-failed # see a repo, failed workflow log
gh workflow view # shows all workflows, CI runs happened inside the repo.

gh workflow view ci.yml --ref feat/ci-and-git-hooks --yaml # fetches the full YAML file of the repo of branch
```

## Github CLI Plugins

Github CLI has a wide-range of 3rd party plugins for example,

### `gh-worktree`

It allows you to create worktree via the CLI

```bash
gh extension install knqyf263/gh-worktree
```