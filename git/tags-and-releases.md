# Git Tags & GitHub Releases

A **GitHub Release** is a release attached to a specific tag. It can hold notes, binaries, a changelog and other assets.

> [!NOTE]
> Tags live in local Git. Release notes and assets exist only on GitHub: a platform feature built on top of _git_. GitLab, Bitbucket and Gitea have the same idea.

## Git Tags

A tag is a named bookmark on a commit. Think `v1.0`, `v2.3.1`.

```
git tag v1.0
git push origin v1.0
```

- `git push` does **not** push tags
- `git push --tags` sends all tags
- `git push --follow-tags` sends only annotated tags reachable from pushed commits

### Tag Types

```
git tag v1.0                  # lightweight: quick bookmark, no extra data
git tag -a v1.0 -m "msg"      # annotated: author, date, message
```

- Lightweight: personal bookmarks
- Annotated: public tags and releases
- Signed (`git tag -s`): proves authorship, matters only if people verify

### Amending a Tag

```
git tag -f v1.0 <new-commit-sha>
git push --force origin v1.0
```

Tags can't be amended, only force-moved

- Fine on personal repos; warn people on shared ones
- Release is tied to tag **name**, not SHA: force-move = same download URL, different bytes
- Delete the tag → release becomes a draft
- Immutable releases block tag moves

## GitHub Releases

A release is a tag with attachments:

- release notes
- binaries
- a changelog

It's GitHub's layer on top of plain git.

You start with a tag. Then you add notes, upload files, and hit publish. GitHub sends notifications to watchers. Shows up on the repo's front page.

The flow is:

- tag → add notes → upload files → publish
- Watchers get notified; shows on repo front page

![Repo Latest Release subsection](https://docs.github.com/assets/cb-90524/mw-1440/images/help/releases/release-link.webp)

- Editable after publish: notes, assets, target tag

![editable latest release page](https://docs.github.com/assets/cb-33857/mw-1440/images/help/releases/edit-release-pencil.webp)

> [!NOTE]
> Tags without releases are common (internal markers, CI checkpoints). But releases without tags are impossible: a release is always tied to a tag.

### Creating One from the CLI

```bash
gh release create v1.0 --title "v1.0" --notes "first stable release"
gh release create v1.0 --generate-notes          # notes generated from merged PRs
gh release create v1.0 ./dist/app.tar.gz         # attach build assets
gh release create v1.0 --draft                   # save it, publish later
gh release create v1.0 --prerelease              # mark it unstable
```

- Creates the tag by default; `--target` picks a branch or commit
- `--verify-tag` aborts if the tag doesn't exist

> [!important]
> CI can trigger on tag push or release publish (different triggers)
