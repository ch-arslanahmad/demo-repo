# GitHub Collaboration with authorization

> This doc is about **who is allowed to do what** when you work on a project with other people on GitHub.
>
> Git/GitHub lets anyone on a team push code, close issues, or merge changes (or so it seems), which is risky when you're the one responsible for the project.

"Authorization" here just means: _setting rules so only certain people can do certain things_ (like only you closing an issue, or only reviewed code landing on `main` via pull requests).

Below are the problems and mistakes i did, I hit as a first-time team lead, and how to solve them with GitHub's settings (Rulesets and Branch protection).

In a personal repository, you can add members as collaborators (default: write access) and it cannot be changed. As long as it's a public repo, they can fork and make PRs, but if it's private, they cannot fork and must be collaborators to contribute.

In organization, you can manage access to repos via teams and roles. You can also set rulesets and branch protection rules to enforce certain workflows.

### Lessons from Leading My First Team Repository on GitHub

These are the problems I encountered or wanted to prevent while managing a GitHub repository with a team for the first time:

My first mistake was making all the members collaborators.

1. **Anyone can close an issue:** Someone (collaborator) can close an issue I created without actually completing the work. Ideally, I want to control when an issue is considered resolved, while still allowing issues to be closed automatically when a linked PR is merged (requiring approval for the merge, PR too).

This cannot be solved, unless i remove them as collaborators (personal repos have no read tier to demote to, so removal is the only downgrade).

This could be solved by making them fork the repo and make PRs (as only a contributor) as the repo was public. However, this is not a good solution as it makes the workflow more complex.

Just make it a respectful rule that contributors should not close issues without proper justification or PR, and if they do, you can reopen it. This is a social solution, not a technical one.

Whereas an organization with teams and roles can solve this problem. You can make them a team member with read access, so they cannot close issues, but they can still comment on issues.

People can work even with only read access via fork + PR, suitable for (personal/org) public repos, but this works for (org) private repos too.

2. **Anyone can push to or delete `main`:** I want to prevent contributors from pushing directly to `main` or deleting the branch.

   **Ans:** This can be enforced through repository settings under `Settings` → `Rules` → `Rulesets` or `Settings` → `Branches` → `Branch protection rules`.

3. **A contributor/collaborator can approve and merge their own PR:** If a PR requires approval, can its author still merge it themselves? I want to ensure that the required review actually comes from another eligible person, rather than the PR author bypassing the intended review process.

   **Ans:** Author can never approve their own PR (GitHub enforces this), but they CAN merge it once someone else's approval is in. To block that too, ruleset option "Require approval from someone other than the last pusher" or the CODEOWNERS approach below.

4. **PRs targeting feature branches:** Not every PR needs to affect `main`. If contributors open PRs targeting their own feature branches, should those PRs require approval too, or should the approval requirements apply only to PRs targeting `main`?

   **Ans:** Rules apply per target branch. Scope the ruleset/protection rule to `main` only; PRs targeting feature branches stay unaffected.

## Diff b/w Rulesets / Branches (protection rules)

For both, within a repo, you can create,

- Rulesets
- Branches (protection rules)

Rulesets can exist for a whole organization which encompasses all the repos within an org for consistent rules.

GitHub themselves are encouraging to migrate to Rulesets, so it's better to use it.

### Rulesets

1. `Settings` → `Rules` → `Rulesets` → `New ruleset` → `New branch ruleset`
2. Name it, set Enforcement = Active

<img width="1890" height="2577" alt="branch-rulesets" src="https://github.com/user-attachments/assets/6f694011-3a79-4028-8702-af4e90d5de26" />


> [!tip]
> A ruleset can be imported and exported in JSON.

### Branches (protection rules)

1. `Settings` → `Branches` → next to "Branch protection rules" → `Add classic branch protection rule`
2. Under "Branch name pattern", type the branch name (e.g. `main`)
3. Tick options as per your preference, more confusing however.

For example,
Tick,

- Require a pull request before merging (approvals ≥ 1.),
- Require review from Code Owners,

> [!important]
> GitHub has added a “Convert to ruleset” button.

Branch protections are only viewable by the admin, repo owner. whereas people with read access can view the active rulesets.

Rulesets can apply across many repos, rulesets are a newer feature and more extensive, however does not encompass issues.

## Only the code owner can approve a PR

In ruleset, there is no option for a PR requiring Admin or specific person approval, however it supports the use of CODEOWNERS approval.

So what you can do is make the admin the CODEOWNER by making a file at `.github/CODEOWNERS` must be on the default branch (`main`)

```text
* @username1 @username2
```

<img width="1561" height="352" alt="codeowner-file-in-repo" src="https://github.com/user-attachments/assets/4d52b0f6-dfb5-4430-bc64-5bc67a610794" />


- File must be on the default branch to take effect.
- The "Require review from Code Owners" setting (ticked above) must be ON, plus at least 1 required approval, otherwise CODEOWNERS is ignored.
- Every listed owner counts, `@username1 @username2` means _either_ can approve. List only yourself if you want "ONLY me".
- Admin bypass differs by mechanism:
  - Classic branch protection: admins bypass **by default**, blocked only if you tick "Include administrators".
  - Rulesets: bypass list is **empty by default** → admins do NOT bypass unless you add them to the bypass list (Bypass list → Add bypass).
