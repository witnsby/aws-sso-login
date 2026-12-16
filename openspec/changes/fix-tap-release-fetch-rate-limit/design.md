# Design

## Context

The tap updater is a single `package main` in `witnsby/homebrew-aws-sso-login/src/main.go`, standard library only. `fetchRelease(apiBase, repo, tag)` calls `http.Get` on `api.github.com/repos/witnsby/aws-sso-login/releases/{latest|tags/<tag>}`, maps 404 to "release ... not found" and any other non-200 status to `fetch release <name> of <repo>: <status>`, dropping the body. `downloadFile` fetches each `browser_download_url` with `http.Get`. `run()` wires these together with `githubAPI` and `RELEASE_TAG`. The tests in `src/main_test.go` point `fetchRelease` at an `httptest.Server` through `apiBase`.

The workflow `.github/workflows/publish_release.yml` runs `make run` with only `RELEASE_TAG` in its env. The job already has `permissions: contents: write`, which also lets its `GITHUB_TOKEN` read releases of public repositories.

See proposal.md for why this matters.

## Goals / Non-Goals

**Goals:**
- Authenticate the one API request per run when a token is available, without making a token mandatory locally.
- Make the next failure explain itself in the log.

**Non-Goals:**
- A general HTTP client abstraction, retries, or rate-limit header parsing.
- Authenticating asset downloads.

## Decisions

1. **Token source: the `GITHUB_TOKEN` environment variable.** It is the name GitHub Actions and `gh` already use, so the workflow only maps `secrets.GITHUB_TOKEN` into the Run step's `env`. A command-line flag was rejected: the updater has no flags and `make run` would need a new variable anyway. A dedicated name such as `TAP_GITHUB_TOKEN` was rejected as extra configuration with no benefit.

2. **Token passed in, not read inside `fetchRelease`.** The signature becomes `fetchRelease(apiBase, repo, tag, token string)`; `run()` reads `os.Getenv("GITHUB_TOKEN")`. Tests pass the token directly and assert on `r.Header.Get("Authorization")` in the fake server, without touching process env. The request is built with `http.NewRequest` and sent with `http.DefaultClient`; the header is set only when the token is not empty. `Accept: application/vnd.github+json` is added at the same time, since it is GitHub's documented media type and harmless.

3. **Downloads stay on `http.Get` without the token.** Release assets of a public repository need no authentication and are served from `github.com` with a redirect to object storage, not counted against the REST API limit. Not attaching the token means it never leaves GitHub's API host.

4. **Error reason from the body.** On a status other than 200 and 404, read at most 4 KiB of the body, decode `{"message": "..."}`, and fall back to the trimmed raw text when that fails or is empty. Collapse whitespace and cut the reason to 200 characters (runes). Format: `fetch release <name> of <repo>: <status>: <reason>`; with an empty reason the current text is kept. The token is never part of the formatted error. Parsing `X-RateLimit-*` headers was rejected: GitHub's message already says "rate limit exceeded", and the headers would add code without changing the action a maintainer takes.

5. **AWS CLI and platforms.** Nothing here reads AWS CLI config, credentials or cache files, or runs the AWS CLI. The updater runs on `ubuntu-latest` in CI and on macOS or Linux locally; the change uses only `net/http` and env access, which behave the same on both.

## Risks / Trade-offs

- [A stale `GITHUB_TOKEN` in a maintainer's shell turns a local run into `401 Unauthorized`] → The new error text shows GitHub's "Bad credentials"; the README says to unset the variable or use a valid token.
- [The token leaks into logs] → It is only placed in a request header, never formatted into errors or output; GitHub Actions also masks `secrets.GITHUB_TOKEN` in logs. A test asserts that the error text for a failed request does not contain the token.
- [GitHub's message for 403 includes the runner's IP address] → It is the runner's ephemeral public IP that GitHub already shows; acceptable in a public CI log.

## Migration Plan

Merge the tap PR; the next push to `main` runs "Fetch Release" with the token, which also confirms the fix. Rollback is a revert of the tap commit; no state or secret needs cleanup.
