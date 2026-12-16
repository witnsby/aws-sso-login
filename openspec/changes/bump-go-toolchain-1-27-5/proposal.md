# Proposal

## Why

CI's `govulncheck` step now fails on every pull request: the pinned `toolchain go1.27.3` has five standard-library vulnerabilities reachable from this tool (GO-2026-7052, GO-2026-7051, GO-2026-7049 and GO-2026-7038, fixed in Go 1.27.5; GO-2026-6859, fixed in Go 1.27.4) in `net/http`, its HTTP/2 implementation and `encoding/json`. Released binaries are built with the same toolchain, so they carry these vulnerabilities too.

## What Changes

- Pin `toolchain go1.27.5` in `go.mod`. The `go 1.27` minimum stays, so users with any Go 1.27 can still build from source.
- CI and release workflows pick the new toolchain from `go.mod` without workflow edits, as the existing "Supported Go toolchain" requirement in `build-release` already specifies; `make check-toolchain` guards it.
- Record the rebuilt binaries in the `Unreleased` section of `CHANGELOG.md`.

No user-visible change to `console`, `export`, `import` or `process`: flags, defaults, stdout and exit codes stay the same. Nothing is **BREAKING**.

Out of scope:
- Upgrading `govulncheck` or any module dependency; the scan reports the module-level findings as not called.
- Changing the `go` minimum version or the workflows.

## Capabilities

### New Capabilities
None.

### Modified Capabilities
None. The change applies the existing `build-release` requirements ("Supported Go toolchain", "CI checks") to a new patch release, so `.openspec.yaml` sets `skip_specs: true`.

## Impact

- `go.mod` (`toolchain` directive), `CHANGELOG.md`.
- CI, release builds and the next release's binaries use Go 1.27.5.

## Related issues

Refs #34 (CI hardening, which added the `govulncheck` gate) and Refs #45 (the `toolchain` directive); both are closed and stay closed. No open issue found with `gh issue list --state all --search "govulncheck"` and `--search "toolchain"`.
