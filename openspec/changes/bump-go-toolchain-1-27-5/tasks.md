# Tasks

No design.md: a one-line toolchain bump within the existing `build-release` requirements needs no technical decisions.

## 1. Toolchain go1.27.5

- [ ] 1.1 Change `toolchain go1.27.3` to `toolchain go1.27.5` in `go.mod`, keeping `go 1.27`; verify `make check-toolchain` passes with Go 1.27.5 and `go run golang.org/x/vuln/cmd/govulncheck@v1.9.0 ./...` reports no vulnerability in called code.
- [ ] 1.2 Add a `### Security` entry to the `[Unreleased]` section of `CHANGELOG.md` saying release binaries are built with Go 1.27.5, which fixes the listed standard-library vulnerabilities; README needs no change (it names no patch version, verify with `grep -n '1\.27\.' README.md`).
- [ ] 1.3 Run `make tests`, `go vet ./...`, `gofmt -l ./src` (no output), `make build-all` and `openspec validate bump-go-toolchain-1-27-5 --strict`; all pass.
- [ ] 1.4 Commit `fix(build): build with Go 1.27.5 to pick up standard-library security fixes` with `Refs #34` and `Refs #45`, including `go.mod`, `CHANGELOG.md` and this tasks.md with 1.1-1.4 ticked.

## 2. Pull request

- [ ] 2.1 Push to the branch of witnsby/aws-sso-login#56, whose CI the vulnerable toolchain blocks, add this change id and `Refs #34`, `Refs #45` to its description after `openspec validate --all --strict` passes, and confirm the `build-and-test` check passes.
