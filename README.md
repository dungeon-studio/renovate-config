<!-- SPDX-FileCopyrightText: 2026 Alex Brandt <alunduil@gmail.com> -->
<!-- SPDX-License-Identifier: MIT -->

# `renovate-config`

Shared Renovate preset for Dungeon Studio's repositories.

## Use the preset

Install the [Renovate GitHub app](https://github.com/apps/renovate) on the
repository, then extend the preset from `renovate.json`:

```json
{
  "$schema": "https://docs.renovatebot.com/renovate-schema.json",
  "extends": ["github>dungeon-studio/renovate-config"]
}
```

Add only repository-specific settings beside `extends`.

## Automerge updates

The `automerge-minor` preset merges every kind of update once required
checks pass, majors and 0.x updates included. Extend it beside the
default preset:

```json
{
  "$schema": "https://docs.renovatebot.com/renovate-schema.json",
  "extends": [
    "github>dungeon-studio/renovate-config",
    "github>dungeon-studio/renovate-config:automerge-minor"
  ]
}
```

Extend it only when the branch ruleset lets Renovate merge and its
required checks catch a broken dependency update. Renovate merges once
required checks pass, whatever other checks report, so without
required checks an update merges untested.

A version or digest update without a release date opens a PR that waits
for review, because the [release-age wait](#release-age-wait) can't
apply to it. These undated updates still merge:

- Development and CI dependencies: pre-commit hooks, GitHub Actions,
  and anything in `.devcontainer/`, `.github/`, `.mise/`, or
  `mise.toml`.
- Releases from `alunduil`, `dungeon-studio`, or `qua-world`.

If no required check exercises a dependency, turn off automerge for it
in the repository's `renovate.json`. Examples are a tool that only a
scheduled job runs, or a Terraform layer applied by hand.

To stop automerging, remove the preset from `extends`.

## Release-age wait

Renovate opens an update only once its release is 3 days old. The wait
gives upstream time to pull a hijacked or broken release. A digest
update ages from its tag's push date on Docker Hub, or from its commit
or release date on GitHub.

Renovate finds no release date for these images, so their updates open
without waiting:

- Images from registries other than Docker Hub, such as GHCR and MCR.
- Docker Hub images with about 1000 or more tags, such as `node` and
  `postgres`.
- Tags that aren't versions, such as `latest` or `edge`.

Under `automerge-minor`, their PRs wait for review unless an exemption
in [Automerge updates](#automerge-updates) applies.

Releases from `alunduil`, `dungeon-studio`, and `qua-world` skip the
wait too, including branch pins to their actions. A branch pin ages from the
branch's newest commit, so every merge to the branch would restart the
wait.

## Action version pins

Action and reusable workflow pins carry a full version, such as
`# v4.2.1`. Renovate opens a PR to move a `# v4` pin to its latest
release. A full version tag shouldn't move, so Renovate ignores a new
digest under one. New releases still arrive as version updates.

Docker images and branch pins, such as `# develop`, still get digest
updates.

## Pull request titles

A pre-commit update's pull request title names only the hook
repository, such as `Update renovatebot/pre-commit-hooks to v45`.

## Override the preset

A repository's `renovate.json` wins over the preset. Most fields replace the
preset's value; these merge with it instead:

| Field                 | Effect                                     |
| --------------------- | ------------------------------------------ |
| `packageRules`        | Appended after the preset's, so yours win. |
| `customManagers`      | Appended to the preset's managers.         |
| `addLabels`           | Adds to the preset's `labels`.             |
| `additionalReviewers` | Adds to the preset's `reviewers`.          |
