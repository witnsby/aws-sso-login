# Tasks

Code tasks run in `witnsby/homebrew-aws-sso-login` (the tap); this file and the change live in `witnsby/aws-sso-login`. Each group commits its code in the tap and ticks its boxes here in a `chore(openspec): ...` commit. No GitHub issue is related, so commits carry no `Refs`/`Closes`.

## 1. Authenticate the release request

- [x] 1.1 Change `fetchRelease` to take a `token` argument, build the request with `http.NewRequest`, set `Accept: application/vnd.github+json`, and set `Authorization: Bearer <token>` only when the token is not empty; `run()` passes `os.Getenv("GITHUB_TOKEN")`. Verify with `go build ./...` in the tap.
- [x] 1.2 Add tests in `src/main_test.go`: the fake server records `Authorization`; with a token it equals `Bearer <token>`, without one it is empty. Update existing `fetchRelease` calls to pass `""`. Verify with `make tests`.
- [x] 1.3 Add `GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}` to the `env` of the Run step in `.github/workflows/publish_release.yml`, keeping `RELEASE_TAG`. Verify the YAML parses (`python3 -c 'import yaml,sys; yaml.safe_load(open(sys.argv[1]))' .github/workflows/publish_release.yml`).
- [x] 1.4 Commit in the tap: `fix: authenticate GitHub API requests of the formula updater`; then tick 1.1-1.4 here and commit `chore(openspec): mark fix-tap-release-fetch-rate-limit auth tasks done` after `openspec validate fix-tap-release-fetch-rate-limit --strict` passes.

## 2. Report GitHub's reason on failed release requests

- [x] 2.1 On a status other than 200 and 404, read at most 4 KiB of the body, take the JSON `message` or else the trimmed text, collapse whitespace, cut it to 200 runes, and return `fetch release <name> of <repo>: <status>: <reason>` (without `: <reason>` when it is empty). Keep the 404 message. Verify with `go build ./...`.
- [x] 2.2 Add tests: a 403 with `{"message":"API rate limit exceeded for 203.0.113.7."}` yields an error containing `403 Forbidden: API rate limit exceeded`; a 502 with a long HTML body yields a reason of at most 200 runes; the error for a request made with a token does not contain the token; the 404 test still passes. Verify with `make tests`.
- [x] 2.3 Commit in the tap: `fix: show GitHub's reason when the release request fails`; then tick 2.1-2.3 here and commit `chore(openspec): mark fix-tap-release-fetch-rate-limit error tasks done` after `openspec validate fix-tap-release-fetch-rate-limit --strict` passes.

## 3. Document the token

- [ ] 3.1 In the tap's `README.md`, next to `make run`, say that `GITHUB_TOKEN` is optional locally, raises the API rate limit (for example `GITHUB_TOKEN=$(gh auth token) make run`), and that a stale value causes `401 Bad credentials`. In the tap's `AGENTS.md`, add to "Updating the Formula" that the API request uses `GITHUB_TOKEN` when set and that CI passes the workflow token. Verify by reading both sections.
- [ ] 3.2 Confirm no `CHANGELOG.md` entry is needed in `aws-sso-login` (no released binary changes) and that its `README.md` does not describe the tap updater's internals (`grep -n -i 'rate limit\|GITHUB_TOKEN' README.md`).
- [ ] 3.3 Commit in the tap: `docs: describe GITHUB_TOKEN for the formula updater`; then tick 3.1-3.3 here and commit `chore(openspec): mark fix-tap-release-fetch-rate-limit docs tasks done` after `openspec validate fix-tap-release-fetch-rate-limit --strict` passes.

## 4. Verification

- [ ] 4.1 In the tap: `make tests`, `go vet ./...` and `gofmt -l ./src` (no output) pass. In `aws-sso-login`: `make tests`, `go vet ./...`, `gofmt -l ./src` (no output) and `openspec validate fix-tap-release-fetch-rate-limit --strict` pass.

## 5. Pull requests

- [ ] 5.1 Run `openspec validate --all --strict` in `aws-sso-login`, then open a ready-for-review PR in `witnsby/homebrew-aws-sso-login` with the code and docs, and one in `witnsby/aws-sso-login` with this change. Each description links the change id `fix-tap-release-fetch-rate-limit`, names the failing runs 49169129951 and 49444290177, links the other PR, and states that no related issue exists (no `Closes`/`Refs`).

## Workflow follow-up

- After the tap PR is merged, confirm the "Fetch Release" run for the merge commit on `main` succeeds.
- Archive the change after both PRs are merged; `auto-release-on-main` also adds to `release-automation`, so check the archived spec contains both changes' requirements.
