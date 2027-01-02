# renovate-config

This repository now uses `mise upgrade --pr` and the [shared update rules](https://github.com/jdx/workflows#shared-update-rules).
The existing preset remains available during migration, along with the reusable workflows that
regenerate lockfiles on Renovate branches:

- `.github/workflows/aube-lock.yml` regenerates `aube-lock.yaml`
- `.github/workflows/mise-lock.yml` regenerates `mise.lock`

Each workflow's header comment shows the caller setup.

## Releases

The Renovate preset is read from `main`. The reusable workflows are
released as `vX.Y.Z` tags, and callers pin the tag's commit with the
version as a comment:

```yaml
uses: jdx/renovate-config/.github/workflows/mise-lock.yml@<sha> # v1.0.0
```

Don't pin with a `# main` comment. Renovate reads the version in the
comment to bump the pin, and a branch name there goes stale as soon as `main`
moves past the pinned commit. Renovate bumps pinned tags like any other
action, and this preset releases them without the usual delay.

Releases run with
[communique](https://communique.jdx.dev/guide/release-branches).
`start-release.yml` runs every day. If the previous release is two days old and a
`feat` or `fix` is pending, it cuts `release/<version>` from the newest commit on
`main` that passed its checks, with the version from the commit titles (`feat` bumps
the minor, `fix` the patch) and a new section in `CHANGELOG.md`. By hand, a release
starts whenever there is something to release. `release.yml` tests exactly that
commit, and waits until the maintainer has confirmed it. Then it tags `vX.Y.Z`,
creates the GitHub release, moves `v1`, and merges the branch back with a merge
commit. Never squash or merge a release pull request by hand.
