# Spec Delta

## Purpose

Releases `aws-sso-login` without manual steps: every green push to `main` that contains user-facing Conventional Commits is versioned, recorded in `CHANGELOG.md`, tagged, published with generated notes, and handed to the Homebrew tap.

## ADDED Requirements

### Requirement: Authenticated GitHub API requests in the tap updater
The tap updater SHALL send the token from the `GITHUB_TOKEN` environment variable as a bearer token on its GitHub REST API requests, and the tap's "Fetch Release" workflow SHALL provide its workflow token in that variable. When `GITHUB_TOKEN` is unset or empty, the updater SHALL send the requests without authentication. The token SHALL NOT appear in the updater's output or errors.

#### Scenario: Workflow run
- **WHEN** "Fetch Release" runs on its schedule, on a push to `main` or on dispatch
- **THEN** the request for the release carries `Authorization: Bearer` with the workflow token, and the run is subject to the authenticated rate limit instead of the runner IP's unauthenticated one

#### Scenario: Local run without a token
- **WHEN** a maintainer runs `make run` with `GITHUB_TOKEN` unset
- **THEN** the release request carries no `Authorization` header and the formula is updated from the public API

#### Scenario: Release assets
- **WHEN** the updater downloads the platform binaries from their `browser_download_url`
- **THEN** the downloads are made without the token

### Requirement: GitHub's reason in release fetch errors
When the release request fails with a status other than 200 or 404, the tap updater SHALL exit non-zero with an error on stderr that names the release, the HTTP status and the `message` field of GitHub's JSON response, or the start of the response body when it is not JSON. The reason SHALL be limited to 200 characters. A 404 SHALL keep reporting that the release was not found.

#### Scenario: Rate limited
- **WHEN** GitHub answers the release request with `403 Forbidden` and the message `API rate limit exceeded`
- **THEN** the updater exits non-zero, stderr shows `fetch release latest of witnsby/aws-sso-login: 403 Forbidden: API rate limit exceeded`, and the formula is unchanged

#### Scenario: Non-JSON error body
- **WHEN** GitHub answers with `502 Bad Gateway` and an HTML body
- **THEN** the error names the status and at most the first 200 characters of the body

#### Scenario: Unknown tag
- **WHEN** the request for `tag=v9.9.9` returns 404
- **THEN** the error still reads that release `v9.9.9` was not found in `witnsby/aws-sso-login`
