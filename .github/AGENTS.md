# Purpose

Mirror newly opened GitHub issues to Codeberg.

## Ownership

`workflows/mirror-issue-to-codeberg.yml` passes event data and credentials to the Python scripts in `scripts/post-new-issue-to-codeberg/`.

## Local Contracts

- Issue creation writes `codeberg_issue_number` and `codeberg_issue_url` to `GITHUB_OUTPUT`. The label step consumes the number and the GitHub comment links to the URL.
- `CODEBERG_TOKEN` authorizes Codeberg writes. The comment step receives `MY_GITHUB_TOKEN` as `GITHUB_TOKEN`.

## Work Guidance

Keep issue content in environment variables, not shell commands. Preserve `DRY_RUN=true` support without external writes.

## Verification

Use `just test-gh-action--post-issue` with `act` for the dry run.

## Child DOX Index

No child scopes.
