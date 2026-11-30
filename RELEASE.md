# Release

This project uses [Changesets](https://github.com/changesets/changesets) for versioning and release notes.

## Release Flow

1. Ensure all intended changes are merged and CI is green.
2. Run `npm run version` to apply Changesets version and changelog updates.
3. Review the generated package and changelog changes.
4. Run the release command, if configured for the repository.

The `release` script runs `changeset publish` through the release workflow.

## Changesets

Add a changeset for user-facing package behavior changes:

```sh
npm run changeset
```

Documentation-only, test-only, and internal refactor PRs usually do not need a changeset unless they describe or accompany a release-worthy behavior change.

## Changesets version baseline

The package version is aligned with the last published npm release (1.0.6).
Keep that baseline before applying a Changeset; `0.0.0-development` is a
semantic-release placeholder and must not be published by Changesets.
The release workflow rejects that placeholder before running the action.
