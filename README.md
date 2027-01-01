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

The `automerge-minor` preset merges updates, including majors and 0.x
updates, once required checks pass. Extend it beside the default
preset:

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

If a version or digest update has no release date, it waits for review,
because the [release-age wait](#release-age-wait) can't screen it. These
undated updates still merge:

- Development and CI dependencies: pre-commit hooks, GitHub Actions,
  and anything in `.devcontainer/`, `.github/`, `.mise/`, or
  `mise.toml`.
- Releases from `alunduil`, `dungeon-studio`, or `qua-world`.

Each waiting pull request carries a note that cites the
[merge policy](https://github.com/alunduil/renovate-config/issues/292)
and gives the next step. Clear the note in any `packageRules` entry that
turns automerge back on for undated updates:

```json
"prBodyDefinitions": { "holdNote": "" }
```

In the repository's `renovate.json`, turn off automerge for any
dependency that required checks don't exercise, such as a tool that
only a scheduled job runs.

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
- Images with a tag that isn't a version, such as `latest` or `edge`.

Updates from `alunduil`, `dungeon-studio`, and `qua-world` also skip
the wait, including actions pinned to a branch. A branch pin ages from
the branch's newest commit, so every merge would restart the wait.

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

## lychee updates

For a `github:lycheeverse/lychee` tool in `mise.toml`, Renovate opens an
update only once the release has an `x86_64-unknown-linux-musl` build.
For a musl install, mise can't write `mise.lock` for a release without
that build. A repository that installs the glibc build waits
for the musl build too. Other ways of installing lychee are unaffected.

Set `version_prefix = "lychee-v"` on the tool. Renovate reads the
version from each `lychee-v` tag and skips the `lychee-lib` tags that
the preset's lychee release list also holds.

## Override the preset

A repository's `renovate.json` wins over the preset. Most fields replace the
preset's value; these merge with it instead:

| Field                 | Effect                                     |
| --------------------- | ------------------------------------------ |
| `packageRules`        | Appended after the preset's, so yours win. |
| `customManagers`      | Appended to the preset's managers.         |
| `prBodyNotes`         | Appended to the preset's notes.            |
| `addLabels`           | Adds to the preset's `labels`.             |
| `additionalReviewers` | Adds to the preset's `reviewers`.          |
