# Proposal

## Why

The tap's "Fetch Release" workflow (`witnsby/homebrew-aws-sso-login`) started failing intermittently: the scheduled runs of 2026-12-13 and 2026-12-15 stopped with `fetch release latest of witnsby/aws-sso-login: 403 Forbidden`. The updater in `src/main.go` calls the GitHub REST API without authentication, so it shares the 60 requests per hour limit of the runner's IP address with other GitHub Actions users. When that budget is spent, GitHub answers 403 and the formula update for a new release silently waits for a lucky run. The error also hides GitHub's explanation, so the cause is not visible in the log.

## What Changes

- The tap updater sends `Authorization: Bearer <token>` on GitHub API requests when the `GITHUB_TOKEN` environment variable is set, which moves it to the authenticated per-repository limit. Without the variable it keeps working unauthenticated, so `make run` on a developer machine needs no token.
- The "Fetch Release" workflow passes `secrets.GITHUB_TOKEN` to the step that runs the updater. It already has `contents: write`; no new permission or secret is needed.
- When the release request fails with a status other than 200 or 404, the error names the status and includes GitHub's `message` from the response body (for example "API rate limit exceeded ..."), shortened to a bounded length. The token is never printed.
- Binary downloads from `browser_download_url` stay unauthenticated; they are public release assets and not subject to the REST API limit.
- Unit tests cover the header with and without the token and the error text for a rate-limited response.
- The tap's README and AGENTS.md describe the optional `GITHUB_TOKEN` for local runs.

No change to the `aws-sso-login` CLI itself: `console`, `export`, `import` and `process` behave exactly as before, and no flag, default, stdout format or exit code changes. Nothing here is **BREAKING**.

Out of scope:
- Retrying or backing off on rate-limit responses; with authentication the limit is far above the updater's one request per run.
- Changing the daily schedule, the upstream dispatch from `aws-sso-login`, or the formula format.
- A CHANGELOG entry in `aws-sso-login`: the fix lives in the tap and does not change a released `aws-sso-login` binary.

## Capabilities

### New Capabilities
- `release-automation`: adds a requirement that the tap updater authenticates its GitHub API requests and reports GitHub's error message. The capability is also introduced by the in-flight change `auto-release-on-main`; both changes only add requirements, so either can be archived first.

### Modified Capabilities
None.

## Impact

- `witnsby/homebrew-aws-sso-login`: `src/main.go` (request construction in `fetchRelease`, error text), `src/main_test.go`, `.github/workflows/publish_release.yml` (env of the Run step), `README.md`, `AGENTS.md`.
- `witnsby/aws-sso-login`: this OpenSpec change only.
- No new dependencies; the tap stays on the Go standard library.

## Related issues

None found. Searched `witnsby/aws-sso-login` with `gh issue list --state all --search "homebrew tap"` and `--search "rate limit"`, and listed all issues of `witnsby/homebrew-aws-sso-login`.
