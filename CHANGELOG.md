# Changelog

All notable changes to this project will be documented in this file.

The format is based on Keep a Changelog, and this project follows Semantic
Versioning.

## Unreleased

### Added

- Initial Go command-line scaffold.
- FerricStore Go SDK integration boundary.
- OSS username/password login with hidden terminal input, stdin support,
  profile storage, and operating-system keyring storage.
- HTTPS username/password support through the FerricStore HTTP API, including
  HTTP/2, reverse-proxy base paths, private CA files, per-command ACL coverage,
  plaintext credential rejection, and cross-origin redirect protection.
- Real protected-mode OSS login integration tests and mocked Enterprise
  authentication provider contracts.
- Docker-backed protected-mode OSS CLI integration for FQL, query plans,
  query-index status, convenience reads, and typed schedules.
- Saved-profile connection routing and the `ferric server ping` connectivity
  command.
- AWS-style ephemeral environment credentials for OSS passwords and Enterprise
  API-token providers, including bounded Docker/Kubernetes secret-file input.
- Profile list, show, use, and delete commands with dynamic shell completion.
- Connection-verified authentication status and idempotent local logout.
- Redis-shaped FerricStore helpers across strings, collections, streams,
  expiry, probabilistic structures, geospatial data, locks, rate limits, and
  other Ferric-native operations, plus a one-command escape hatch.
- JSON/stdin MULTI/EXEC transactions with cluster-slot routing and WATCH.
- FerricFlow queue commands with send/receive/ack aliases, lease and fencing
  safety, delayed work, history, statistics, and policy management.
- Workflow start, search, describe, claim, signal, transition, lineage,
  history, value, rewind, terminal, and failure commands.
- Direct bounded FQL1 query, explain/analyze, and OSS query-index status
  commands with typed parameters, file/stdin input, diagnostics, quality, and
  resource-usage output.
- Partition-scoped FQL convenience reads and workflow search predicates for
  attributes and per-state metadata.
- Workflow-owned one-shot, delayed, interval, and cron schedule management.
- FerricStore Go SDK v0.11.11 contracts, including HTTP execution, interval
  catch-up, overlap/coalescing state, and rich recurrence status output.
- Server diagnostics and configuration, cluster operations, OSS ACL
  administration, namespace/quota usage, and one-shot Pub/Sub operations.
- Workflow governance commands for approvals, circuit breakers, effects,
  budgets, and distributed limits.
- Shared auto/JSON/raw output, global network timeouts, file/stdin payloads,
  destructive-operation confirmation, examples, and dynamic completion.
- Context-aware cross-process profile locking and failure-reporting credential
  rollback for safe concurrent login and profile updates.
- Central raw-command and transaction safety classification, with explicit
  confirmation before destructive commands can open a connection.
- Compile-time validation of every advertised official SDK capability and
  explicit CLI-owned schemas for typed SDK output.
- Focused command-safety and output-contract packages that keep policy and
  presentation concerns out of command construction.
- Go 1.26.7 minimum and release builds, excluding known reachable
  standard-library vulnerabilities in older supported toolchains.
- Formatting, linting, unit, race, vulnerability, and CodeQL checks.
- Cross-platform release packaging for Linux, macOS, and Windows.
- A distroless, non-root Ferric utility image for Linux amd64 and arm64 with
  Docker/Kubernetes environment authentication, contract tests, and protected
  OSS integration coverage.
- GHCR release publishing with FerricStore-aligned tags, an SBOM, and build
  provenance plus a GitHub artifact attestation.
- Lockstep CLI release tags that are validated against the declared
  FerricStore OSS compatibility line and pinned Go SDK version.
- `ferric store` helpers for data commands FerricStore gained up to 0.12.17,
  which before needed `ferric store command`: `lcs`; `hgetdel`, `hgetex`,
  `hsetex`; `lmpop`; `zunion`, `zunionstore`, `zinter`, `zinterstore`,
  `zintercard`, `zdiff`, `zdiffstore`, `zrangestore`, `zlexcount`,
  `zrangebylex`, `zrevrangebylex`, `zremrangebylex`, `zremrangebyrank`,
  `zremrangebyscore`, `zmpop`, `bzpopmin`, `bzpopmax`, `bzmpop`; `xpending`,
  `xclaim`, `xautoclaim`, `xsetid`; `expiretime`, `pexpiretime`, `touch`,
  `unlink`, `sort`, `sort_ro`; `bitfield`, `bitfield_ro`, `bf.insert`,
  `cf.insert`, `cf.insertnx` and `topk.count`. The blocking ones refuse a wait
  longer than `--timeout`, like `blpop`.
- `ferric cluster features` and `ferric cluster features raise <level> --yes`
  (commands from newer releases stay refused until the level is raised);
  `ferric pubsub spublish`, `shard-channels` and `shard-subscribers` for
  sharded Pub/Sub; `ferric acl cat`, `genpass`, `log`, `log-reset --yes` and
  `dryrun`; and `ferric server latency` (`latest`, `history`, `graph`,
  `doctor`, `histogram`, `reset --yes`).

### Changed

- Use FerricStore Go SDK v0.13.1 (from v0.11.11) and run the integration tests
  against FerricStore 0.12.19 (from 0.11.17). CLI release tags follow the
  pinned Go SDK version.
- Use FerricStore Go SDK v0.14.1 (from v0.13.1), whose HTTP transport sends
  `FLOW.SPAWN_CHILDREN` as a structured command, so `ferric workflow
  spawn-children` with child values works over HTTPS. Integration tests run
  against FerricStore 0.12.20 (from 0.12.19).
- Use FerricStore Go SDK v0.17.0 (from v0.14.1), which brings large claimed
  payloads (over 64 KiB) to workers, Flow forks, `CompleteAndClaim` and
  credit-based push delivery.
- Run the integration tests against FerricStore 0.12.25 (from 0.12.20).

### Fixed

- `ferric workflow claim` failed on every call with "include state requires
  job only": it asked for full records but kept the job-only state option,
  which the Go SDK rejects before sending. Its tests used a fake claimer, so
  they never ran that check; a new test claims through a real SDK client.

### Security

- Build with Go 1.26.10 (from 1.26.7). Go 1.26.7's standard library has
  reachable vulnerabilities GO-2026-6617 (`net/http`, fixed in 1.26.9) and
  GO-2026-6809 (`crypto/x509`, fixed in 1.26.10), which govulncheck reports in
  the HTTPS and Platform API paths.
- Build with Go 1.26.11 (from 1.26.10), which fixes GO-2026-6859 in
  `net/http`; govulncheck reported it as reachable.
- Build with Go 1.26.12 (from 1.26.11), which fixes GO-2026-7049,
  GO-2026-7051 and GO-2026-7052 in `net/http`.
