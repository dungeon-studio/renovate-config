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

The `automerge-minor` preset merges minor, patch, pin, and digest
updates, and lock file maintenance, once required checks pass. Extend
it beside the default preset:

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

These updates still wait for review:

- Majors.
- Updates from a 0.x version.
- Other updates the versioning scheme marks as breaking.
- Updates in `.github/workflows/release.yml` and `.github/actions/**`,
  other than runner images, because a release job runs them beside its
  publishing credential.

To stop automerging, remove the preset from `extends`.

## Release-age wait

Renovate opens an update only once its release is 3 days old. The wait
gives upstream time to pull a hijacked or broken release. A digest
update ages from its tag's push date on Docker Hub, or from its commit
or release date on GitHub.

Renovate finds no release date for these digest updates, so they open
without waiting:

- Images from registries other than Docker Hub, such as GHCR and MCR.
- Docker Hub images with about 1000 or more tags, such as `node` and
  `postgres`.
- Tags that aren't versions, such as `latest` or `edge`.

Digest updates to `dungeon-studio/**` packages skip the wait too. A
branch pin ages from the branch's newest commit, so every merge to the
branch would restart the wait.

## Action version pins

Action and reusable workflow pins carry a full version, such as
`# v4.2.1`. Renovate opens a PR to move a `# v4` pin to its latest
release. A full version tag shouldn't move, so Renovate ignores a new
digest under one. New releases still arrive as version updates.

Docker images and branch pins, such as `# develop`, still get digest
updates.

## Update schedule

Renovate updates `renovatebot/pre-commit-hooks` pull requests only
between midnight and 06:00 Europe/London. The hooks release several
times a day, and updating on every Renovate run would keep the pull
request's checks from finishing.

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
