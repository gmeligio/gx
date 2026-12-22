# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [0.8.6](https://github.com/gmeligio/gx/compare/v0.8.5...v0.8.6) - 2026-12-22

### Fixed

- *(deps)* bump serde_json and pin-project-lite for RustSec advisories ([#274](https://github.com/gmeligio/gx/pull/274))

### Other

- *(domain)* give the version-naming convention a single owner ([#253](https://github.com/gmeligio/gx/pull/253))

## [0.8.5](https://github.com/gmeligio/gx/compare/v0.8.4...v0.8.5) - 2026-10-24

### Added

- *(audit)* detect tags moved since pinning (tj-actions attack signature) ([#216](https://github.com/gmeligio/gx/pull/216))
- *(audit)* flag actions with known vulnerabilities from the GitHub Advisory Database ([#215](https://github.com/gmeligio/gx/pull/215))
- *(audit)* warn on actions from archived repositories ([#214](https://github.com/gmeligio/gx/pull/214))
- *(registry)* retry rate-limited resolution with bounded backoff ([#199](https://github.com/gmeligio/gx/pull/199))
- *(domain)* decide when a vulnerability fix is provably reachable ([#194](https://github.com/gmeligio/gx/pull/194))
- *(audit)* add gx audit command shell and GitHub advisory network seam ([#200](https://github.com/gmeligio/gx/pull/200))

### Fixed

- *(deps)* patch rustls advisories and scope cargo-deny to release targets ([#228](https://github.com/gmeligio/gx/pull/228))

### Other

- *(.claude)* use personal workflows and project-owned CLI ([#220](https://github.com/gmeligio/gx/pull/220))
- *(lint)* lift the diagnostics framework out of the lint command ([#197](https://github.com/gmeligio/gx/pull/197))
- *(output)* make the render boundary own user-facing vocabulary ([#193](https://github.com/gmeligio/gx/pull/193))
- *(domain)* model a lock row so audit checks share one dependency view ([#192](https://github.com/gmeligio/gx/pull/192))
- collapse eight registry doubles into one configurable fake ([#198](https://github.com/gmeligio/gx/pull/198))
- *(domain)* carry the forge as data instead of naming it in messages ([#196](https://github.com/gmeligio/gx/pull/196))
- *(infra)* split resolve.rs, unblocking three queued issues ([#191](https://github.com/gmeligio/gx/pull/191))
- *(upgrade)* ship a reference gx-upgrade.yml consuming gx upgrade --json ([#190](https://github.com/gmeligio/gx/pull/190))

## [0.8.4](https://github.com/gmeligio/gx/compare/v0.8.3...v0.8.4) - 2026-08-05

### Added

- *(scan)* pin actions used inside composite actions ([#151](https://github.com/gmeligio/gx/pull/151))

### Other

- *(domain)* carry FileKind from discovery instead of re-deriving it ([#166](https://github.com/gmeligio/gx/pull/166))
- *(domain)* split Location into site::Id and Origin ([#165](https://github.com/gmeligio/gx/pull/165))

### Changed

- *(scan)* gx now manages `uses:` references inside composite actions
  (`.github/actions/**/action.yml`), not workflows alone
  ([#150](https://github.com/gmeligio/gx/issues/150)). In a repository with composite
  actions this changes existing behavior:
  - `gx tidy` **adds** actions it previously pruned as unreferenced, and rewrites
    `.github/actions/**/action.yml` files to pin them.
  - `gx upgrade` advances those pins.
  - `gx lint` may report new diagnostics (typically `unpinned`) and so may begin exiting
    non-zero on a repository that passed before. Narrow it with an `ignore` entry naming
    the file if that is not wanted.
  - Discovery order is now sorted and deterministic, which changes the order files are
    listed in output.
  - The human-readable summary counter reads "files" instead of "workflows"; the `--json`
    field name is unchanged.

- *(manifest)* An `[actions.overrides]` entry with `step` but no `job` on a workflow file
  no longer errors when the manifest is read
  ([#154](https://github.com/gmeligio/gx/issues/154)). It addresses a composite action's
  step, so it never applied to a workflow — it now parses and selects nothing. Reporting
  overrides that match no file needs a scan; tracked in
  [#163](https://github.com/gmeligio/gx/issues/163).

## [0.8.3](https://github.com/gmeligio/gx/compare/v0.8.2...v0.8.3) - 2026-07-13

### Added

- *(upgrade)* add --json output with resolved from/to and compare links ([#122](https://github.com/gmeligio/gx/pull/122))
- *(lint)* show file:line in diagnostics via saphyr Spanned ([#106](https://github.com/gmeligio/gx/pull/106))

### Fixed

- *(tidy)* re-resolve out-of-range pinned SHA within manifest range ([#95](https://github.com/gmeligio/gx/pull/95)) ([#113](https://github.com/gmeligio/gx/pull/113))

### Other

- *(renovate)* document the honest gx <-> Renovate coexistence model ([#120](https://github.com/gmeligio/gx/pull/120))
- *(domain)* remove orphaned SHA version-correction path ([#119](https://github.com/gmeligio/gx/pull/119))
- *(domain)* type the parsed reference to end parse-side kind-discrimination ([#115](https://github.com/gmeligio/gx/pull/115)) ([#118](https://github.com/gmeligio/gx/pull/118))
- *(domain)* type the resolved reference to end runtime kind-discrimination ([#114](https://github.com/gmeligio/gx/pull/114)) ([#116](https://github.com/gmeligio/gx/pull/116))
- *(scan)* capture uses comments via saphyr Commented<String> ([#105](https://github.com/gmeligio/gx/pull/105))
- *(deps)* bump serde-saphyr to 0.0.27 ([#102](https://github.com/gmeligio/gx/pull/102))

## [0.8.2](https://github.com/gmeligio/gx/compare/v0.8.1...v0.8.2) - 2026-06-06

### Added

- *(lint)* add run-shellcheck rule ([#93](https://github.com/gmeligio/gx/pull/93))

### Fixed

- *(deps)* bump gix-discover to 0.51 to patch gix-fs symlink escape (CVE-2026-44471) ([#98](https://github.com/gmeligio/gx/pull/98))

## [0.8.1](https://github.com/gmeligio/gx/compare/v0.8.0...v0.8.1) - 2026-06-06

### Added

- *(hooks)* add prek local lockfile hooks bootstrapped per worktree ([#94](https://github.com/gmeligio/gx/pull/94))
- *(lint)* add workflow-validity rules (dangling-reference, invalid-expression) ([#92](https://github.com/gmeligio/gx/pull/92))

### Fixed

- *(release)* anchor package include to exclude non-cargo lockfiles ([#96](https://github.com/gmeligio/gx/pull/96))

### Added

- *(lint)* add two workflow-validity rules: `dangling-reference` and `invalid-expression` (both default: error). They flag `needs:` entries and `${{ needs.* }}`/`${{ steps.* }}` references that resolve to nothing at run time. **Breaking for CI**: workflows with a pre-existing dangling reference or unresolved expression now produce error-level diagnostics and fail `gx lint`; opt out per-rule with `level = "off"` in `gx.toml`.
- *(lint)* add the `run-shellcheck` rule (default: warn). It runs the [`shellcheck`](https://www.shellcheck.net/) static analyzer over each bash/sh `run:` body — neutralizing `${{ }}` expressions first (actionlint parity) — and reports findings scoped to the workflow/job/step. `shellcheck` is an **optional dependency**: when it is not on `PATH`, the rule emits a single skip diagnostic and does not fail the run. Set `run-shellcheck = { level = "error" }` to make findings block CI.

### Removed

- [**breaking**] drop `x86_64-apple-darwin` (Intel Mac) release target; macOS distribution is now Apple Silicon only — Intel-Mac users build from source via `cargo install`

## [0.8.0](https://github.com/gmeligio/gx/compare/v0.7.2...v0.8.0) - 2026-05-31

### Added

- *(lint)* [**breaking**] make excessive-permissions default to error ([#89](https://github.com/gmeligio/gx/pull/89))

## [0.7.2](https://github.com/gmeligio/gx/compare/v0.7.1...v0.7.2) - 2026-05-26

### Added

- *(lint)* add six workflow-security rules (0.8.0) ([#87](https://github.com/gmeligio/gx/pull/87))

## [0.7.1](https://github.com/gmeligio/gx/compare/v0.7.0...v0.7.1) - 2026-05-01

### Fixed

- *(lint)* accept SHA pin with version comment as pinned ([#83](https://github.com/gmeligio/gx/pull/83))

### Other

- *(deps)* bump rustls-webpki from 0.103.10 to 0.103.13 in the cargo group across 1 directory ([#84](https://github.com/gmeligio/gx/pull/84))
- *(deps)* bump rand from 0.9.2 to 0.9.4 in the cargo group across 1 directory ([#82](https://github.com/gmeligio/gx/pull/82))
- code and tests in smaller files ([#81](https://github.com/gmeligio/gx/pull/81))
- clean up domain model types and composition ([#79](https://github.com/gmeligio/gx/pull/79))
- deny clone_on_ref_ptr ([#78](https://github.com/gmeligio/gx/pull/78))
- conciser readme ([#77](https://github.com/gmeligio/gx/pull/77))

## [0.7.0](https://github.com/gmeligio/gx/compare/v0.6.1...v0.7.0) - 2026-03-16

### Added

- [**breaking**] use resolved version in workflow comment ([#74](https://github.com/gmeligio/gx/pull/74))

## [0.6.1](https://github.com/gmeligio/gx/compare/v0.6.0...v0.6.1) - 2026-03-15

### Added

- introduce domain newtypes for stringly-typed fields ([#72](https://github.com/gmeligio/gx/pull/72))
- slim crate packaging and lock store simplification ([#70](https://github.com/gmeligio/gx/pull/70))

## [0.6.0](https://github.com/gmeligio/gx/compare/v0.5.10...v0.6.0) - 2026-03-10

### Added

- [**breaking**] use semver specifier in manifest ([#63](https://github.com/gmeligio/gx/pull/63))

### Fixed

- fix clippy and ignored tests ([#61](https://github.com/gmeligio/gx/pull/61))

### Other

- prepare for worktree parallel agent ([#60](https://github.com/gmeligio/gx/pull/60))
- do not upload checksum files ([#59](https://github.com/gmeligio/gx/pull/59))
- update REAMDE.md ([#58](https://github.com/gmeligio/gx/pull/58))

## [0.5.10](https://github.com/gmeligio/gx/compare/v0.5.9...v0.5.10) - 2026-03-06

### Added

- simplify output UX ([#57](https://github.com/gmeligio/gx/pull/57))
- add graceful degradation to errors ([#54](https://github.com/gmeligio/gx/pull/54))

### Fixed

- check vulnerabilities with cargo deny ([#56](https://github.com/gmeligio/gx/pull/56))

## [0.5.9](https://github.com/gmeligio/gx/compare/v0.5.8...v0.5.9) - 2026-03-04

### Fixed

- ShaIndex to cache Github API calls ([#52](https://github.com/gmeligio/gx/pull/52))
- use verified commit in homebrew ([#51](https://github.com/gmeligio/gx/pull/51))

## [0.5.8](https://github.com/gmeligio/gx/compare/v0.5.7...v0.5.8) - 2026-03-03

### Fixed

- use app-slug output instead of /app API for Homebrew publish ([#48](https://github.com/gmeligio/gx/pull/48))

### Other

- add failing e2e tests for SHA-first lock version resolution ([#50](https://github.com/gmeligio/gx/pull/50))

## [0.5.7](https://github.com/gmeligio/gx/compare/v0.5.6...v0.5.7) - 2026-03-03

### Added

- use verified GitHub App commits for Homebrew formula push ([#47](https://github.com/gmeligio/gx/pull/47))
- SHA-first lock resolution from workflow SHAs ([#45](https://github.com/gmeligio/gx/pull/45))

## [0.5.6](https://github.com/gmeligio/gx/compare/v0.5.5...v0.5.6) - 2026-03-02

### Fixed

- update release_commits ([#43](https://github.com/gmeligio/gx/pull/43))
- correct release-plz regex ([#42](https://github.com/gmeligio/gx/pull/42))
- use iterators ([#41](https://github.com/gmeligio/gx/pull/41))

## [0.5.5](https://github.com/gmeligio/gx/compare/v0.5.4...v0.5.5) - 2026-03-01

### Fixed

- use manifest as source of truth ([#38](https://github.com/gmeligio/gx/pull/38))

## [0.5.4](https://github.com/gmeligio/gx/compare/v0.5.3...v0.5.4) - 2026-02-28

### Added

- add lint command ([#33](https://github.com/gmeligio/gx/pull/33))

### Other

- read config from a single place ([#31](https://github.com/gmeligio/gx/pull/31))
- split into cargo workspace (gx + gx-lib) ([#30](https://github.com/gmeligio/gx/pull/30))

## [0.5.3] - 2026-02-26

### Features

- Add actions overrides ([#19](https://github.com/gmeligio/gx/pull/19))

### Bug Fixes

- Serialize action overrides with correct TOML  ([#21](https://github.com/gmeligio/gx/pull/21))

### Documentation

- Split agents.md into skills ([#22](https://github.com/gmeligio/gx/pull/22))

### Miscellaneous

- Automated releases ([#20](https://github.com/gmeligio/gx/pull/20))
- Use github app token ([#23](https://github.com/gmeligio/gx/pull/23))
