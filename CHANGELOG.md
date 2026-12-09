<!-- SPDX-FileCopyrightText: 2026 Noyalib -->
<!-- SPDX-License-Identifier: MIT OR Apache-2.0 -->

# Changelog

All notable changes to `noyalib-serde-yaml` are documented here.

Format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).
This project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html)
and versions in strict lockstep with the
[`noyalib`](https://github.com/sebastienrousseau/noyalib) core crate
(ADR-0005) — see that repository's `CHANGELOG.md` for release-wide
notes.

## [Unreleased]

### Changed

- serde, serde_core and serde_derive move from 1.0.229, which was
  yanked upstream, to 1.0.230 in both lockfiles, with cargo-vet delta
  audits.

## [v0.0.65] - 2026-12-07

### Security

- `serde_json` 1.0.157, now the minimum in the manifest, so no
  version affected by RUSTSEC-2026-0649 (a `RawValue` taken from a
  `Map` skips JSON validation) or RUSTSEC-2026-0650 (stack overflow
  parsing deeply nested input into a `Value`) can resolve. Every
  lockfile moves from 1.0.154 or earlier.

### Changed

- The exact core pin advances to `=0.0.65`. The core now reports a
  non-printable character in a scalar or comment at the character
  itself, not where scanning stopped (noyalib #552), and its
  `validate-schema` feature moves to jsonschema 0.63.

### Dependencies

- GitHub Actions group update (#53).
- `regex` 1.13.2 in the lockfiles, which jsonschema 0.63 needs.

## [v0.0.64] - 2026-11-24

### Changed

- The exact core pin advances to `=0.0.64`. Nothing this crate exports
  changes: the core's change in this release is a faster path in the
  scanner for printable-ASCII plain and block scalars, which accepts and
  refuses exactly what v0.0.63 did.

### Dependencies

- GitHub Actions: `taiki-e/install-action` 2.90.5 (#49).

## [v0.0.63] - 2026-11-20

### Changed

- The exact core pin advances to `=0.0.63`. Nothing this crate exports
  changes: the core's one fix in this release, where
  `cst::Document::insert_entry_value` double-quotes a multi-line string
  holding a C1 control instead of writing a `|` block the v0.0.62 parser
  refuses (noyalib#533), is in the CST editing API, which this crate
  does not re-export.

### Dependencies

- GitHub Actions: the github-actions group's 17 pin updates (#47);
  the shared core workflows run from the v0.0.62 release commit.
- cargo-vet records the core 0.0.62 -> 0.0.63 delta
  (`supply-chain/reviews/v0.0.63.md`).

## [v0.0.62] - 2026-11-17

v0.0.61 was never published: on 2026-11-15 the maintainer folded it into
this release, in lockstep with the core, so the registry goes from
v0.0.60 to v0.0.62. Every v0.0.61 change below ships here.

### Changed

- **Breaking:** error paths that open with a root sequence index now
  read as serde_yaml 0.9 prints them, `.[1]: invalid type` and
  `.[1][0]: JSON number out of range`, instead of `[1]` and `1.0`.
- A byte order mark inside plain or block scalars and comments reads as
  text, as serde_yaml 0.9 does, including one that opens a scalar after
  other text on its line (`a: \u{feff}b`), which was refused. Anchor
  names and tags refuse it, also as upstream does.
- The exact core pin advances to `=0.0.62`.
- **Breaking:** a `%TAG` handle or prefix holding a byte order mark is
  refused, as libyaml refuses it. It was read as text, and a tag built
  from that prefix was then written in a form the reader refused (found
  by `fuzz_roundtrip`).

### Dependencies

- GitHub Actions: the github-actions group's four pin updates (#45).

## [v0.0.61] - Not published

Folded into v0.0.62 (2026-11-15); there is no v0.0.61 tag or registry
release.

### Changed

- Preserve unsigned radix string keys during serialization. Escalate CST
  root shape changes to a full parse to preserve UTF-8 token boundaries.
- Separate equivalent compatibility entry-point benchmarks from resolver
  profile comparisons.
- Add the standalone captured-contract target and extended Value, tag,
  number and location cases. Document compatibility boundaries explicitly.
- Core parsing now preserves anchor declaration order and clips only a
  final line break present in the input. These are breaking parse behavior
  corrections under the family's patch-version policy.
- Release dry runs guard signing and GitHub release creation. Version
  checks include every tracked Cargo lock.
- Prepare the next lockstep version for the ecosystem assurance work.
  Release dates and completed changes are recorded after verification.

- Document the facade's std requirement separately from core alloc-only
  compatibility. Preserve the renamed Cargo consumer contract.
- Audit nested locks and retain bounded fuzz campaign evidence.

## [v0.0.60] - 2026-11-10

### Changed

- Track the exact published `noyalib = "=0.0.60"` dependency and align
  package and installation metadata. Public APIs, features and Rust 1.89.0
  support remain unchanged.

## [v0.0.59] - 2026-11-10

### Changed

- Tracks `noyalib` 0.0.59 under the exact lockstep pin, so the core's
  0.0.59 fixes reach this crate unchanged; the core's CHANGELOG lists
  them.

### Dependencies

- `serde_json` 1.0.154, from Dependabot #38, and the GitHub Actions
  pins in CI, from Dependabot #40, each with its `cargo vet` record.

## [v0.0.58] - 2026-10-16

### Changed

- Tracks `noyalib` 0.0.58 under the exact lockstep pin, so the core's
  0.0.58 fixes reach this crate unchanged; the core's CHANGELOG lists
  them. One shows in this crate's API: an unknown or missing field that
  `serde_yaml::from_str` rejects now carries its field path and
  location, as a type mismatch already did: `server.porrt: unknown
  field: porrt at line 3 column 10`, where 0.0.57 said `unknown field:
  porrt`. Code that matches the error text sees the longer message.
  `from_value` has no source to locate against and still returns the
  bare error.

### Changed: MSRV 1.86 to 1.89

- **The minimum supported Rust version is now 1.89.0** (was 1.86.0),
  in lockstep with noyalib v0.0.58. The raise has no toolchain reason;
  it puts the family on one floor with the maintainer's other Rust
  crates (noyalib ADR-0014). If you are pinned below 1.89, stay on
  v0.0.57.
- **`scripts/verify-release-versions.sh` checks the MSRV.** Every
  statement of the floor (README, policies, rustdoc, CI) must match
  `rust-version`; each failed against the old statements.

### Dependencies

- `dtolnay/rust-toolchain` moves to `e2a55d2` in CI, from Dependabot
  #36.

## [v0.0.57] - 2026-10-09

### Changed

- Tracks `noyalib` 0.0.57 under the exact lockstep pin. The core's parse
  fixes reach this crate unchanged, including the breaking ones: `0X1F`
  and `0x-1` load as strings, folded scalars keep whitespace-only lines
  indented past their content, a control character in a comment is an
  error, empty lines after an escaped line break are line feeds, and
  `- &a\n- x` loads as two items.

## [v0.0.56] - 2026-10-08

### Changed

- Tracks `noyalib` 0.0.56 under the exact lockstep pin.
- **Breaking:** a struct target refuses a repeated field with serde_yaml
  0.9's wording (``duplicate field `role` ``), through the core's shim.
  It used to keep the last entry. Map targets still keep the last entry
  and `Value` targets still refuse every duplicate, both as upstream.

## [v0.0.55] - 2026-10-08

### Changed

- Tracks `noyalib` 0.0.55 under the exact lockstep pin.
- The yaml-test-suite check counts duplicate-key refusals (case 2JQS)
  as part of the serde_yaml 0.9 contract, which the core now keeps for
  `Value` targets. Upstream serde_yaml 0.9.34 refuses the same case.

## [v0.0.54] - 2026-10-07

### Changed

- Tracks `noyalib` 0.0.54 under the exact lockstep pin.
- The release gate refuses a tag while `deny.toml` allows any git source,
  next to its refusal of the pre-release `[patch]`, so cargo-deny can
  allow the core's branch during the iteration without that allowance
  reaching a release.

## [v0.0.53] - 2026-10-06

### Changed

- Lockstep release with noyalib core 0.0.53: the exact core pin moves to
  `=0.0.53`. No functional change in this crate beyond the version.

## [v0.0.52] - 2026-09-22

### Changed

- Tracks `noyalib` 0.0.52 under the exact lockstep pin.

## [v0.0.51] - 2026-09-22

### Changed

- Tracks `noyalib` 0.0.51 under the exact lockstep pin.

## [v0.0.50] - 2026-09-22

### Changed

- Tracks `noyalib` 0.0.50 under the exact lockstep pin.

## [v0.0.49] - 2026-09-22

### Changed

- Tracks `noyalib` 0.0.49 under the exact lockstep pin.

## [v0.0.48] - 2026-09-22

### Changed

- Tracks `noyalib` 0.0.48 under the exact lockstep pin.

## [v0.0.47] - 2026-09-21

### Changed

- Tracks `noyalib` 0.0.47 under the exact lockstep pin.

## [v0.0.46] - 2026-09-20

### Changed

- Tracks `noyalib` 0.0.46 under the exact lockstep pin.
- Reworked the README to the ecosystem template while retaining the complete
  behavioural-parity and migration discussion in `docs/README-REFERENCE.md`.

### Added

- Local comparison, benchmark-method, engineering-policy, and compliance-grade
  pages for the rendered manual.

## [v0.0.45] - 2026-09-18

### Changed

- Tracks `noyalib` 0.0.45. The core release fixes `Spanned<T>` dropping
  the parser toggles it was given and the borrowed graph ignoring an
  explicit `!!str` tag — both on the deserialisation path this shim
  re-exports. The fixes arrive via the version pin; no source change.

  See the core crate's `CHANGELOG.md` for the full release notes.

## [v0.0.44] - 2026-09-17

### Changed

- Tracks `noyalib` 0.0.44, which fixes a serializer defect that moved a
  struct's fields up a level when it was wrapped in `SpaceAfter` or
  `Commented` — the output stayed valid YAML while meaning something
  else. The façade re-exports noyalib's serializer, so the fix reaches
  this crate through the version pin; no source change here.

  See the core crate's `CHANGELOG.md` for the full release notes.


## [v0.0.43] - 2026-09-08

### Changed

- Lockstep release with noyalib 0.0.43: a hardening pass on the
  VS Code extension publish step. No local code change unless listed
  below.

## [v0.0.42] - 2026-09-08

### Changed

- Lockstep release with noyalib 0.0.42: the VS Code extension
  gains a publish path. No local code change unless listed below.

## [v0.0.41] - 2026-09-07

### Changed

- Lockstep release with noyalib 0.0.41: the September GitHub
  Actions bumps, cherry-picked from Dependabot with authorship intact.
  No local code change unless listed below.

## [v0.0.40] - 2026-09-07

### Changed

- Lockstep release with noyalib 0.0.40: this crate is now
  registered on bestpractices.dev and passing at 100%, and the README
  carries its badge. No local code change unless listed below.

## [v0.0.39] - 2026-09-07

### Changed

- Lockstep release with noyalib 0.0.39: fifteen spec-torture
  documents and the three parser defects they found. No local code
  change unless listed below.

## [v0.0.38] - 2026-09-06

### Added

- **The ultra-complex fixture through `from_str` and `apply_merge`**
  (`tests/fixtures/ultra-complex/`) projects onto exactly its expected
  JSON. The README names and links the official yaml-test-suite.

### Changed

- Lockstep release with noyalib 0.0.38: the Scorecard pinned-dependency
  fixes across the family. No local code change unless listed below.

## [v0.0.37] - 2026-09-06

### Changed

- Lockstep release with noyalib 0.0.37: the line opened for the
  noyalib-wasm npm package gate repair (its 0.0.36 npm publish failed
  inside the gate under npm 12). No local code change unless listed
  below.

## [v0.0.36] - 2026-09-06

### Changed

- Lockstep release with noyalib 0.0.36: stream parse errors located in
  the stream (core #408) and jsonschema 0.53 (core #405). No local code
  change unless listed below.

## [v0.0.35] - 2026-09-06

### Changed

- Lockstep release with noyalib 0.0.35: the 10/10 programme (formal
  budget proofs, a wasip2 build, scorecard hardening, the cookbook) and
  the family gaps closed in this cycle. No local code change unless
  listed below.

## [v0.0.34] - 2026-09-05

### Changed

- Lockstep release with noyalib 0.0.34: property tests for the emitter
  and path grammar, structure-aware and alloc-only fuzzing, the
  `arbitrary` feature, and an unterminated-verbatim-tag parser fix
  (core #396). No local code change unless listed below.
- yaml-test-suite conformance gate: `tests/yaml_test_suite.rs` drives all
  406 official cases through this crate's own entry point and CI runs it
  via the family's shared `yaml-test-suite` workflow, so the surface
  cannot drift from the core (which passes 406/406).

## [v0.0.33] - 2026-09-05

### Changed

- Repository hygiene for the family standard: the community files
  (code of conduct, governance, support, agent invariants, citation),
  `docs/ARCHITECTURE.md`, a rendered manual deployed to Pages, and a
  seed corpus replayed by CI on every push for the fuzz targets, which this crate gains for the first time.
- Lockstep release with noyalib 0.0.33: bracket-quoted path segments
  (core #389), located duplicate-key errors (core #393), and serializer
  fixes for tag-like keys, non-printable characters, and block scalars
  (core #381, #391, #392). No local code change.

## [v0.0.32] - 2026-09-03

### Changed

- Lockstep release with noyalib 0.0.32: block sequence spans report
  their full extent (core #375). No local behaviour change.

## [v0.0.31] - 2026-09-03

### Changed

- **Repository layout, Phase 1 of the family structure plan**:
  `doc/` renamed to `docs/`, `DEVELOPMENT.md` added as the developer
  entry point, `.editorconfig` / `.markdownlint.yaml` /
  `.codespellrc` land with a per-push `docs-lint` CI gate consuming
  the core repo's shared-docs-lint.yml.

## [v0.0.30] - 2026-09-02

### Changed

- Lockstep release with noyalib 0.0.30 (exact serde_yaml location
  parity: tagged/anchored node spans anchor at their properties;
  the `custom-explicit-tag` contract case now pins `1:8:7`). No
  satellite-local changes.

## [v0.0.29] - 2026-09-01

### Added

- **Initial release: the package-rename drop-in.** A re-export of
  `noyalib::compat::serde_yaml` under a package name Cargo can
  substitute for `serde_yaml`:

  ```toml
  serde_yaml = { package = "noyalib-serde-yaml", version = "=0.0.29" }
  ```

  Zero source changes, with behavioural parity pinned by the core's
  18-case `serde_yaml` contract suite (expectations captured live
  from `serde_yaml 0.9.34+deprecated`). Ships when the core's
  v0.0.29 ships; the `=0.0.29` pin resolves only against the
  published core, so CI on this repository is red by design until
  that release lands on crates.io.
