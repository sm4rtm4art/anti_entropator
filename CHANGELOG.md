# Changelog

All notable changes to Anti-Entropator will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Security

- Upgraded the lakehouse stack to `iceberg` 0.11 (`iceberg-catalog-rest`,
  `iceberg-storage-opendal`, `iceberg-datafusion`), `datafusion` 54,
  `opendal` 0.58, and `object_store_opendal` 0.58. This removes
  `quick-xml` 0.39.4 from the tree and resolves `RUSTSEC-2026-0194` and
  `RUSTSEC-2026-0195`; their ignores are deleted from `.cargo/audit.toml`.
- Updated transitive `arrow-data`, `arrow-buffer`, and `arrow-schema` to
  58.4.1 (`Cargo.lock` only) to resolve `RUSTSEC-2026-0442`.
- Updated transitive `rustls` to 0.23.46, `quinn` to 0.11.12, and `quinn-proto`
  to 0.11.19 (`Cargo.lock` only) to resolve `RUSTSEC-2026-0338` through
  `RUSTSEC-2026-0342` and `RUSTSEC-2026-0346` through `RUSTSEC-2026-0349`.
- Updated transitive `ctutils` to 0.4.5, `rustls-webpki` to 0.103.16,
  `webpki-roots` to 1.0.11, and `webpki-root-certs` to 1.0.11 (`Cargo.lock`
  only) to resolve `RUSTSEC-2026-0385`, `RUSTSEC-2026-0382`,
  `RUSTSEC-2026-0381`, and `RUSTSEC-2026-0383`.
- Updated transitive `zstd-sys` to 2.1.2 (`Cargo.lock` only) to resolve
  `RUSTSEC-2026-0410`. `RUSTSEC-2026-0391`, `RUSTSEC-2026-0398`, and
  `RUSTSEC-2026-0403` (`zstd` 0.13.3 / `zstd-safe` 7.2.4) are temporarily
  ignored: Parquet 57 through 59 require `zstd ^0.13`, and Parquet 60.0.0 is
  the first release that allows `zstd ^0.14`.
- Updated `arrow` and `parquet` to 58.4.1 (`Cargo.lock` only).
  Parquet 58.4.1 requires `thrift` 0.23, so the lockfile moves from `thrift`
  0.17.0 to 0.23.0. This resolves `RUSTSEC-2026-0435`, and its ignore is
  deleted from `.cargo/audit.toml`.
- Updated `serde_json` to 1.0.157, `url` to 2.5.9, and transitive `quinn-udp`
  to 0.5.16 (`Cargo.lock` only) to resolve `RUSTSEC-2026-0538`,
  `RUSTSEC-2026-0592`, `RUSTSEC-2026-0649`, `RUSTSEC-2026-0650`, and
  `RUSTSEC-2026-0659`.

### Changed

- Pre-commit hook: the check for staged Markdown files no longer pipes into
  `grep -q`, which newer ShellCheck versions report as `SC2337`.
- Compose: the Lakekeeper image moves from `v0.13.6` to `v0.15.0` and the
  RustFS image from `1.0.0` to `1.0.4`. On an existing stack, run
  `docker compose pull` and `docker compose up -d`; the `lakekeeper-migrate`
  service migrates the catalog database before Lakekeeper starts.
- Docs: decision records, `README.md`, and `docs/design/architecture.md` now
  match the code. ADR-009 and ADR-003 say that a table from before v0.3.0 is
  refused, not upgraded in place, and that the single-writer lease is not
  implemented. ADR-008 records the `v0.3.x` tag runs and lists what is not
  implemented (runtime image baseline, SBOM and provenance). ADR-006 names the
  signed bucket setup call. ADR-004 gives the host port 8100, and the ADR-005
  example uses `content_hash`. The README and the architecture document no
  longer present time travel, schema evolution, or `scan --dry-run` as working
  CLI features, and the architecture diagram shows only the current state.
- Agent guidance: `project-architecture.mdc` describes the two OpenDAL
  constructions the way ADR-006 does: `storage::create_operator` for blobs,
  run journals, and queries, and `lakehouse::s3_storage_factory` for Iceberg
  files. It names the signed bucket setup call as the only S3 request outside
  OpenDAL. `AGENTS.md` names both always-on rules. `AGENTS.md`,
  `CONTRIBUTING.md`, `scripts/README.md`, and the PR template now agree on the
  pre-commit hook, the coverage command, commit prefixes, and branch names.
- Agent guidance: the Rust error rule now matches the code. It uses `anyhow`
  by default and allows typed errors only where a caller matches on them. The
  editing rule names no agent-specific tools. `CLAUDE.md` falls under the docs
  rule. `AGENTS.md` takes the current state from `CHANGELOG.md` `[Unreleased]`
  and GitHub issues. It forbids copying content from untracked local
  directories, such as `.local/` or `.private/`, into tracked files, commits,
  PRs, or issues.
- Docs: wording cleanup in `docs/ROADMAP-v0.3.0.md` and the work-block issue
  template.
- Docs: ADR-003 no longer names a pinned `iceberg` version and records that
  the crate offers no overwrite, replace or delete (checked for 0.11.0).
- Docs: `docs/evidence/v0.3.2-release-candidate.md` records the `v0.3.2` tag
  run (release workflow `38090289370`).
- Agent guidance: `AGENTS.md` and `.cursor/rules/*.mdc` rewritten as short,
  version-free rules (status no longer lives in rules). `AGENTS.md` adds a
  deletion guard and a definition of done. The review format moves to
  `.cursor/commands/findings-review.md`.
- Agent guidance: `CLAUDE.md` imports `AGENTS.md`. `.claude/rules/` and
  `.claude/commands/` link to the files in `.cursor/`, so Claude Code, Codex,
  and Cursor share one rule set. The scoped rules gain a `paths:` list equal to
  `globs:`.
- Contributing: `CONTRIBUTING.md` describes tracking issues, stacked and draft
  PRs. The `stabilization_block.yml` issue template is replaced by the generic
  `work_block.yml`; the PR template asks for a tracking issue.

### Removed

- The direct macOS dependency on `xattr`. No code used it. `Cargo.lock` keeps
  `xattr` as a transitive dependency of `opendal-service-fs`.

## [0.3.2] - 2026-10-10

### Changed

- Dependencies: `tokio` 1.53.2, `uuid` 1.27.0, `comfy-table` 8.0.1,
  `test-case` 3.4.0, `tokio-test` 0.4.6, `insta` 1.49.0 (patch and minor,
  `Cargo.lock` only); CI actions `dtolnay/rust-toolchain` and
  `taiki-e/install-action` 2.87.21.
- Docs: ADR-005 no longer says the CLI rewrites `FROM files` (it is a
  registered alias table); `rust-standards.mdc` no longer lists stack tests as
  planned; `AGENTS.md` states what pre-commit and pre-push actually run.
- `scripts/check-compose-local-bindings.sh` now also fails when the `rustfs`
  service bind-mounts `/data` (default file or delivery override), and the
  Docs & Shell Quality workflow runs it on Compose changes. Until now the
  script was never executed by CI, and the bind mount removed in #230 was
  protected only by a comment.
- Pre-commit hook runs `markdownlint-cli2` when staged files include
  `.md`/`.mdc` (skipped with a notice if the tool is not installed), so
  markdown lint failures surface before CI.

- `doctor`: the RustFS check and `init` now share one reachability rule (HTTP
  403 means the endpoint is up), and `doctor` says what each check proves:
  RustFS "reachable, credentials not validated", credentials "set, presence
  only". Help text and README row say both.
- File category is decided in one place, `FileCategory::classify(extension,
  mime)`: a MIME type wins when present, otherwise the extension decides.
  `from_extension` and `from_mime` are private. `ingest --type` and `profile`
  have no MIME at that point and keep their extension-based behavior; the
  `profile` category table is now labelled "from file extension". Scan and
  ingest still store the MIME-derived category.

### Removed

- `init` no longer upgrades pre-v0.3.0 `file_catalog` tables in place. Upgraded
  tables could not be queried with `SELECT *` (iceberg-rust 0.10 cannot
  null-fill the missing `run_id` UUID column). Such a table cannot exist after
  the 0.3.0 upgrade reset and is now refused with reset instructions by `init`
  and by connected `ingest`, which checks the table schema before reading
  catalog state (it used to fail there with an opaque missing-column error).
- Dead code: `Config`, `Config::load` and the unused `ProfileConfig`,
  `IgnoreConfig`, `ExternalToolsConfig` types (no caller; the CLI reads the
  environment only), the unused `FileEntry` scaffold, and the `toml`
  dependency (`Cargo.lock` changes accordingly). `LakehouseConfig` stays and
  is no longer serde-deserializable.

### Fixed

- Onboarding: the documented setup failed at `init` with "Missing S3
  credentials. Set ... in .env" although `.env` was filled in. Docker Compose
  reads `.env`; the CLI reads the process environment only and never loaded
  it. The `make` targets that talk to the stack now export `.env`, the manual
  adds the `set -a; source .env; set +a` step, and the error message says the
  CLI does not read `.env`.
- `doctor` now fails when `RUSTFS_ACCESS_KEY` / `RUSTFS_SECRET_KEY` are not
  set in the environment (presence only; the RustFS check is unauthenticated,
  so wrong values still surface in `init`). Until now it passed while `init`
  failed, and the README claimed it checked credentials. The warnings footer
  no longer says "some optional features are unavailable" for any warning.
- `make`: a positional path (`make scan ~/Documents`) was taken as a target
  and the default folder was scanned instead; unknown targets now fail with a
  hint. CLI flags are passed with `ARGS="..."`.
- README: the dry-run is no longer described as an exact preview. It counts
  files with identical content inside one folder as separate uploads; the
  real ingest deduplicates them.
- The `observed_at` tie comment in `src/ingest/state.rs` claimed ties cannot
  occur; it now states the wall-clock ordering limitation.

## [0.3.1] - 2026-09-20

### Fixed

- Docker-gated `ingest_then_query_flow` reads the 9 MiB multipart object back
  from RustFS through a fresh operator and compares length, bytes, and
  SHA-256 with the source file. Until now the flow proved the upload by
  catalog counts only; the byte-level round trip was covered by the in-memory
  service alone.

- Ingest recovery: a run that ended in `commit_failed` is now open for
  reconciliation like an interrupted run. The catalog may have applied the
  batch and lost the response, so the next ingest for the source counts the
  rows that run actually has (`reconciled`, the `commit_failed` entry stays in
  the history) and supersedes it on completion. Until now such a run was
  treated as terminal and never reconciled. `runs list --open` includes these
  runs; `committed` in the summary is the acknowledged count and
  `observed - committed` is an upper bound on missing rows, not an exact loss.
  Docker-gated test `commit_failed_run_is_reconciled_by_the_next_ingest` uses a
  v0.3.0-format journal fixture and proves the application path, not a
  transport failure. (#226)
- Path identity: file names and the default `source_id` (the canonical root)
  are converted to catalog strings losslessly. A name that is not valid UTF-8
  was previously passed through `to_string_lossy`, so two distinct on-disk
  names could map to one `relative_path` and collide into one observation.
  Such a file is now a per-file error (run ends `incomplete`, exit non-zero,
  the file is neither observed nor counted as unchanged); a non-UTF-8 root
  without `--source` refuses to start. Valid UTF-8 identities are unchanged.
  Tests are Linux-only at the CLI level because APFS refuses such names.

### Added

- Release path: `container-verify` gains an opt-in `app-smoke` input, enabled
  in `release.yml` for `verify-container` and `publish-container`. It runs
  `init -> ingest -> query` with the built image against an ephemeral green
  Compose slot (`scripts/delivery-sim.sh deploy green <image>
  --ephemeral-env`) before the Trivy scan and destroys the slot afterwards, so
  the image object that is scanned and pushed has executed the end-to-end
  path (Stack Tests cover cargo-built binaries only). The smoke log is
  uploaded as `<artifact>-app-smoke`. `security.yml` is unchanged (`--help`
  smoke).

- CI: reusable `Stack Tests` workflow starts the Compose stack (RustFS,
  Postgres, Lakekeeper) with per-run throwaway credentials and runs the
  Docker-gated CLI tests serialized. Required on code changes in `ci.yml`
  (docs-only changes skip it) and unconditional in `release.yml`, where the
  container publish and dispatch verify jobs depend on it. Until now these
  tests were `#[ignore]` only and did not run on the `v0.3.0` tag.

### Changed

- Container tags: the `main` CI publish (`ci.yml`) pushes `:edge` and
  `:<sha>` instead of `:latest`. `:latest` is written only by `release.yml`
  for non-prerelease `v*` tags after the in-job smoke and Trivy verify
  (`latest=auto`, now explicit), so it always names the last verified
  release. Until now every merge to `main` overwrote `:latest` with an
  unscanned build; after the `v0.3.0` release that happened four times.
- `profile` duplicate estimate is reported as what it is: "Quick-hash
  candidate groups" (equal size and equal first 64 KiB; not full-content
  verified) instead of "confirmed groups", reclaimable bytes as an upper bound
  within the examined files, and the examined count next to its cap
  (`--max-hash-files`) and, only when the scanner actually skipped
  candidates, how many the cap left unexamined (reaching the cap with nothing
  left is not reported as truncation). JSON field names are unchanged
  (`quickhash_confirmed_groups` keeps its name for compatibility); additive
  fields `hash_cap` (absent in older reports; a configured `0` is a real
  value) and `files_not_examined`. Markdown snapshot updated.
- CLI: `scan --format` accepts only `table` (the default). `json` and
  `markdown` were accepted and silently answered with the table; they are now
  rejected by the parser with a non-zero exit. `scan --dry-run` is still
  accepted but has no effect and says so in `--help`; the closing line no
  longer suggests that dropping `--dry-run` would persist anything, because
  scan never writes.
- Docs state the catalog model's limits explicitly: `file_catalog` counts
  observations, not files or blobs; the current-state query does not detect
  deletions; "latest" is wall-clock `observed_at` ordering (clock rollback
  and ties are ambiguous, no `run_id` tie-breaker); batch success is not run
  atomicity; memory scales with candidate count and history size, not file
  size; the local stack and delivery simulation do not establish deployment
  readiness. README no longer hard-codes the number of Docker-gated tests.
- Docs truth pass after the `v0.3.0` tag: README badge and engineering-practice
  claims match the shipped binary (Rust 1.94, nine ADRs, no placeholder
  commands, three Docker-gated tests); `docs/design/architecture.md` describes
  the bounded pipeline, verified CAS upload, run journal, and `runs` command
  instead of the pre-3c sequential engine; roadmap criterion 6 records the tag
  run and the RustFS `1.0.0` backlog row is closed. No code changes.

## [0.3.0] - 2026-09-18

A correct local lakehouse for file ingest and query. Ingest is idempotent
(one observation per path per source, unchanged re-ingest appends nothing),
mutation-safe (streamed, re-hashed, conditional CAS writes), bounded (worker
pool + batched commits), and honest about failure (durable run journal;
interrupted or partial runs never exit 0 and are reconciled by the next run).
The binary contains only implemented commands. The S1-S6 stabilization track
and the S6A correctness slices (ADR-009 slices 1, 3, 4a) are included below.
Maintenance primitives, a single-writer lease, and deletion/rename
observations are v0.4.0 work; interactive SQL, duplicate management, and
branch merge are v0.5.0+.

### Added

- Thin `Makefile` wrappers for common local setup, stack, CLI, and quality-check
  commands.
- Docs/shell quality workflow configuration under `.config/lint/`.
- One-shot DataFusion queries over
  `iceberg.anti_entropator.file_catalog`, including the optional `files` CLI
  shorthand.
- Docker-backed `init` → `ingest` → `query` integration coverage that can be
  run explicitly against the local Compose stack.
- CI coverage enforcement at the v0.3 floor, Trivy filesystem/image evidence,
  Zizmor workflow analysis, and release-gate checks.
- A native-runner multi-architecture build rehearsal and an opt-in blue/green
  delivery simulation.
- An experimental distroless runtime target; Debian Bookworm remains the
  default runtime.
- `ingest --format json` emits one machine-readable run summary on stdout.
- ADR-009 defines `file_catalog` as an append-only file observation log with
  explicit blob, observation, and ingest-run semantics.
- ADR-009 slice 1 and the blob half of slice 3: `file_catalog` gains five
  optional observation columns (`source_id`, `relative_path`, `run_id`,
  `observation_status`, `observed_at`; field ids 21-25). `init` adds them to
  existing tables in place and is idempotent. Row `id` is now a deterministic
  UUIDv5 over `(source_id, relative_path, content_hash, status)`. Every ingest
  run has a `run_id`, shown in the human report and in the JSON summary
  (`format_version` 2).
- Durable ingest run journal and `runs` command (ADR-009 slice 4a): every
  writing ingest keeps `_runs/<run_id>.json` in the data bucket and rewrites
  it on each transition (`started`, `committing`, `batch_committed`,
  `completed` | `incomplete` | `commit_failed`). A killed run leaves a
  non-terminal last entry, which is how "interrupted" is identified; nothing
  is inferred beyond that. A run that cannot write its `started` entry does
  not start. The next ingest for the same source warns about unfinished runs,
  records how many rows each actually has in the catalog (`reconciled`), and
  marks them `superseded_by` itself on completion. New read-only
  `runs list [--source] [--open]` and `runs show <run_id>`, both with
  `--format json`. Docker-gated test SIGKILLs the CLI after its first batch
  commit and verifies exit status, journal, catalog count, and the recovery
  run (4/4 stable). No `--resume`; no single-writer lease yet.
- Bounded ingest pipeline with batched commits (S6A slice 3c): files are
  processed by a `tokio` worker pool of `--concurrency` (default 4) and
  observation rows are committed every `--batch-size` rows (default 1000),
  each batch one Parquet file and one Iceberg snapshot. A failed commit stops
  the run: earlier batches stay committed, in-flight files finish, nothing
  else starts, exit is non-zero. The summary gains `committed`,
  `batches_committed`, `batches_failed`, and `skipped` (`format_version` 4).
  Measured on a synthetic 5000-file / 1.98 GiB tree: 5 batches, 16.9 s,
  peak RSS 128 MiB; the same 1000-file tree took 8.4 s at `--concurrency 1`
  and 3.5 s at 4.
- ADR-009 observation per path (slice 3 complete, slice 4 partial): ingest
  reads the latest `present` observation per path for the source at run start
  and appends a row only when a path is new or its content changed. Identical
  bytes at a second path now produce a second catalog row referencing the same
  blob; re-running an unchanged ingest appends nothing and attempts no commit.
  If the catalog cannot be read, connected runs stop instead of guessing.
  `ingest --source <name>` overrides `source_id` (default: canonical root
  path). The summary reports paths (`observed`, `unchanged`) and blobs
  (`uploaded`, `already_exists`) separately and includes `source_id`
  (`format_version` 3). Deleted and rename observations are not yet recorded.
- Mutation-safe CAS upload: files are streamed in bounded chunks (no
  whole-file read), re-hashed in flight, and stored only through a conditional
  `if_not_exists` write; a file that changes during upload is aborted (nothing
  is stored), rescanned, and retried once. Existing blobs are verified by size
  and, when present, `sha256` object metadata before being reported as
  already stored; a mismatch is a per-file error, never an overwrite. New
  blobs carry `sha256` and `size` metadata.
- `ingest --dry-run` is now a connected preview: it checks connectivity and
  which objects already exist, uploads nothing, commits nothing, and fails if
  the lakehouse is unreachable. `ingest --dry-run --offline` restores the
  previous no-network behavior and states that the store was not checked. The
  JSON summary `mode` values are `dry_run`, `dry_run_offline`, and `ingest`.

### Changed

- Compose: RustFS `1.0.0-beta.2` → `1.0.0`; RustFS data moved from the
  `./data/rustfs` bind mount to the named volume `rustfs-data` (1.0.0 does
  not support Docker Desktop bind mounts and fails writes with `EBADF`); the
  RustFS healthcheck probes `/health/ready` instead of the liveness-only
  `/health`. **Breaking for existing local stacks:** there is no in-place
  migration; see the manual's upgrade section for the reset and re-ingest.
- Ingest into a table created before the observation columns now fails with
  `run anti_entropator init to upgrade it` until `init` has been re-run once.
- Include/exclude ingest filters use their documented glob semantics.
- Ingest summaries distinguish uploaded and existing objects, and partial
  processing failures, including a failed catalog commit after upload, exit
  non-zero.
- `ingest --max-size` rejects invalid values at the CLI boundary instead of
  silently disabling the size limit.
- SQL shorthand rewriting is restricted to table references instead of global
  text replacement.
- Placeholder `sql`, `duplicates`, and `merge` workflows first failed
  explicitly instead of reporting success, then were removed (see Removed).
- Lakekeeper catalog and query setup share project-aware configuration and the
  required `X-Project-Id` behavior.
- Documentation, CLI status, security profiles, and delivery claims were
  synchronized for the public local-first scope.
- README landing-page narrative updated to reflect the current local-first
  scope, planned work, and Makefile quick start.
- ADR-001 to ADR-005 gained `Status` lines and dated `Current State` sections;
  stale or unverifiable claims were corrected or removed (ADR-002 vendor
  benchmark and star count, MinIO now recorded as archived; ADR-003 duplicated
  schema replaced by a pointer to `src/lakehouse/schema.rs`, table recorded
  as unpartitioned, crate version corrected; ADR-004 "planned" labels on
  shipped commit/query steps removed). Decisions are unchanged.
- CI caches and runner cleanup were bounded to reduce cross-job disk pressure.
- Roadmap `v0.3.0` re-scoped (2026-09-17): the release is a correct local
  lakehouse for file ingest and query; success criteria now name their
  evidence. Maintenance primitives, query UX, and pipeline concurrency tuning
  moved to `v0.4.0`; interactive SQL, duplicate workflow, and branch merge to
  `v0.5.0+`. Stale M2/backlog statuses corrected; the MinIO test-harness
  fallback was removed from M2.

### Fixed

- `ingest --format json` printed three Iceberg-writer progress lines to stdout
  ahead of the JSON document whenever an upload and commit happened, so the
  machine-readable summary was unparsable on the success path. Tracing
  diagnostics now go to stderr for every command and the writer reports
  through `tracing` instead of `println!`.

### Removed

- ADR-007 (`dataflow-rs` as an optional second ingest engine behind
  `--engine`) is superseded: the crate published under that name is a
  JSONLogic rules engine, not a DAG executor, and the ADR's reference link is
  dead. Roadmap M4 now delivers bounded stage concurrency and per-stage tracing
  inside the single procedural pipeline. Nothing shipped was removed.

### Security

- Compose services remain localhost-bound and require explicit local
  credentials.
- GitHub Actions use least-privilege defaults, concurrency controls, pinned
  third-party actions, audit checks, and staged Trivy enforcement.
- Release publication is separated from container verification and guarded by
  quality and security checks.
- Updated transitive `event-listener` to 5.4.2 to resolve
  `RUSTSEC-2026-0221`.

### Deferred

- A single-writer lease per ingest source (ADR-009 slice 4b) and deletion or
  rename observations remain open.
- Queries that read `run_id` over data files written before the observation
  columns existed fail in iceberg-rust 0.10 (`unexpected target column type
  FixedSizeBinary(16)`); a `source_id = …` predicate prunes those files. To be
  re-checked on the `iceberg 0.11` bump.
- Iceberg `expire`/`vacuum` maintenance and the M4 pipeline event schema
  remain required roadmap work and are not shipped.
- Active multi-architecture publication, distroless promotion, and
  SBOM/provenance enforcement remain gated follow-ups.
- `RUSTSEC-2026-0195` and `RUSTSEC-2026-0194` remain temporarily ignored:
  `opendal-core 0.57` resolves `quick-xml 0.39.4`, and `iceberg-storage-opendal
  0.10.1` pins `opendal ^0.57`. Exit: the `iceberg 0.11` stack bump (`opendal
  0.58`, `datafusion 54`), then delete the ignores in `.cargo/audit.toml`.
- The transitive `thrift 0.17` advisory (GHSA-2f9f-gq7v-9h6m, Dependabot only,
  no RUSTSEC id) remains open: `parquet 58` requires `thrift ^0.17`. Exit: the
  `iceberg 0.12` stack bump (`arrow`/`parquet 59`, `datafusion 55`); `parquet
  59` has no `thrift` dependency. The `paste` unmaintained warning
  (`RUSTSEC-2024-0436`, via `datafusion-common 53`) clears with `datafusion
  54`. Verified 2026-09-17 by resolving and auditing a scratch lockfile against
  upstream `iceberg-rust` `main`: zero findings.

### Planned

- Interactive SQL, duplicate management, and ingest branch merge workflows
  (roadmap; no commands exist for them).

## [0.2.0] - 2026-03-14

### Added

- Unified object storage I/O through **OpenDAL** for core read/write/list/head/delete paths.
- `src/storage/mod.rs` operator factory to centralize storage configuration.
- DataFusion object store bridge using `object_store_opendal` under `s3://`.
- Lakekeeper project bootstrapping and project-aware catalog request headers.
- Storage contract tests for write/read/exists/list/delete behavior on memory backend.

### Changed

- Replaced `aws-sdk-s3` core data paths with a single OpenDAL boundary.
- Updated compose image selection for `lakekeeper-migrate` to resolve schema mismatch during setup.

### Verified

- End-to-end local flow: `init` -> `ingest` (Iceberg commit) -> `query` (DataFusion read path).

## [0.1.0] - 2026-01-19

### Added

- **Core Commands**
  - `profile` - Read-only directory analysis with file type distribution, size statistics, and duplicate estimation
  - `doctor` - Preflight checks for Docker, RustFS, Lakekeeper, and external tools
  - `scan` - File metadata enrichment using ffprobe, exiftool, and pdfinfo
  - `ingest` - Upload files to S3-compatible object storage with content-addressed keys
  - `init` - Initialize full lakehouse stack (S3 bucket, Lakekeeper warehouse, Iceberg namespace & table)
  - `up` - Verify lakehouse services are running

- **Docker Compose Stack**
  - RustFS for S3-compatible object storage
  - Lakekeeper for Apache Iceberg REST Catalog
  - PostgreSQL for catalog state

- **Developer Experience**
  - Comprehensive unit tests for domain types
  - CLI integration tests using assert_cmd
  - CI pipeline with fmt, clippy, and test checks
  - Multi-platform release builds (Linux x86/ARM, macOS Intel/ARM)
  - Container image published to GitHub Container Registry

- **Documentation**
  - Architecture Decision Records (ADRs)
  - Getting started guide
  - Architecture documentation with Mermaid diagrams

### In Development

- `query` - SQL queries via DataFusion
- `sql` - Interactive SQL REPL
- `duplicates` - Find and report duplicate files
- Iceberg catalog commit integration

[Unreleased]: https://github.com/sm4rtm4art/anti_entropator/compare/v0.3.2...HEAD
[0.3.2]: https://github.com/sm4rtm4art/anti_entropator/compare/v0.3.1...v0.3.2
[0.3.1]: https://github.com/sm4rtm4art/anti_entropator/compare/v0.3.0...v0.3.1
[0.3.0]: https://github.com/sm4rtm4art/anti_entropator/compare/v0.2.0...v0.3.0
[0.2.0]: https://github.com/sm4rtm4art/anti_entropator/compare/v0.1.0...v0.2.0
[0.1.0]: https://github.com/sm4rtm4art/anti_entropator/releases/tag/v0.1.0
