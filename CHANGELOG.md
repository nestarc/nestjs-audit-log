# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/),
and this project adheres to [Semantic Versioning](https://semver.org/).

## [0.9.1] - 2026-12-18

### Fixed

- Derive the `excludeRoutes` object type from the public NestJS middleware API so
  strict NodeNext consumers on NestJS 12 can resolve the packaged declarations.
  The NestJS 12 installation test now checks valid and invalid route types.
- Keep PostgreSQL query and scan date ranges and returned timestamps in UTC when
  Prisma runs in a database session with a different time zone.
- Refresh the development lockfile for NestJS 12.7.3, its Express adapter,
  Prisma 7.10.1 and related build and test dependencies.

## [0.9.0] - 2026-11-15

### Added

- Add opt-in PostgreSQL audit delivery through `createOutboxAuditDelivery()` and shared `delivery`
  configuration for managed manual transactions and `atomic-required` automatic tracking. Audit
  and Outbox rows use the same transaction; enqueue failure prevents commit even when caught.
- Emit the fixed `nestarc.audit.recorded.v1` summary with stable audit identity and explicit tenant
  scope. Exclude full changes, arbitrary metadata, and actor IP; require consumer deduplication
  for at-least-once worker delivery.
- Add a consumer example with pinned audit-log 0.9.0 and Outbox 0.4.1, two tenants, rollback, the actual
  Outbox poller, recovery after producer termination following commit, and a lost-acknowledgement
  retry with durable consumer deduplication.

### Boundaries

- Delivery configuration rejects standalone/caller-owned manual logging, SQL Server delivery,
  and `best-effort` automatic tracking. Existing behavior without delivery is preserved.
- No required Outbox runtime dependency, historical backfill, exactly-once execution, or
  commit-order guarantee. These APIs are introduced in 0.9.0 and are absent from 0.8.0.

### Validation

- Add PostgreSQL cases for business/audit/Outbox rollback, including caught enqueue failures,
  and RLS tenant isolation. Keep these database isolation assertions separate from the
  runnable example's two-tenant attribution checks.
- Exercise the actual Outbox poller with lost acknowledgements, durable consumer deduplication,
  and recovery after terminating the producer following commit. Verify a separate standalone
  installation can load audit-log without Outbox installed.
- Add the packed-consumer gate to CI and the release workflow, plus a post-publication registry
  check of the published artifact and integrity. These configured gates do not by themselves
  establish a successful CI run or registry publication.

## [0.8.0] - 2026-10-26

Version 0.8.0 adds managed manual transactions, validation and diagnostics, and SQL Server history
queries. See the [release notes](https://github.com/nestarc/nestjs-audit-log/blob/v0.8.0/docs/releases/0.8.0.md) for compatibility and validation scope.

### Added

- Add `AuditService.withManualTransaction(client, callback, options?)` with a typed transaction
  and bound manual writer. Caught audit failures prevent commit; started writes settle before
  completion and expired writers reject. Keep `log(input, tx?)` available for caller-owned transactions.
- Add opt-in `strictManualValidation` and `maxMetadataBytes` for event validation and a redacted
  metadata UTF-8 byte budget, structured `AuditInputError` diagnostics, `onAuditOperation` observers,
  and provider capability discovery through `AuditService.getCapabilities()`.
- Add SQL Server tenant-scoped history queries and ID lookup with full-precision cursors,
  exact binary text filters, and JSON/UTC normalization. Provide optional additive read indexes
  and read-only storage inspection without expanding runtime logging privileges.
- Add a runnable SQL Server consumer example and clearer provider adoption paths, with examples
  pinned to 0.8.0 and the new APIs covered in the [feature guide](https://github.com/nestarc/nestjs-audit-log/blob/v0.8.0/docs/product-quality.md).
- Add controlled PostgreSQL benchmarks with A/A calibration, package/load/order crossover and
  independent process replicates, an offline confidence-bound comparator, and separate CPU-profile
  analysis with validated clock alignment.

### Changed

- Report manual validation, context, serialization and INSERT failures with phase/code/duration
  diagnostics while preserving the original error. Isolate asynchronous diagnostic observer
  failures as well as synchronous exceptions.
- Run performance checks for library and dependency changes, compare against an explicit
  registry baseline, and support opt-in calibrated performance budgets alongside raw evidence.
- Verify the SQL Server Quick Start against a packed candidate before publication, with an
  explicit registry mode after publication. Run the PostgreSQL product-quality assertions in
  both packed and registry consumer modes.
- Separate optional soft-delete ecosystem compatibility from standalone CI and publication.
  Keep core and MSSQL release checks, and provide a manually dispatched compatibility workflow.
  Candidate integration checks require an explicit exact published soft-delete version, retain
  strict peer validation, and must pass before claiming support for that package tuple.

### Validation

- Record the 2026-10-26 approval of the tested candidate's seven individual local PostgreSQL
  performance scenarios under unchanged mean/P95/throughput limits. A predeclared controlled
  comparison replaces the automatic-create measurement; the other six scenarios retain both
  formal passes. Results and boundaries are in
  the [repository validation record](https://github.com/nestarc/nestjs-audit-log/blob/v0.8.0/docs/2026-10-26-performance-resolution.md); see also the
  [benchmark guide](https://github.com/nestarc/nestjs-audit-log/blob/v0.8.0/docs/benchmarks.md).

## [0.7.1] - 2026-10-25

Version 0.7.1 adds SQL Server manual audit logging. See the
[release notes](https://github.com/nestarc/nestjs-audit-log/blob/v0.8.0/docs/releases/0.7.1.md) for validation and support boundaries.

### Security

- Require Node.js 22.23.4+ within 22.x or 24.22.1+ within 24.x for the upstream
  [CVE-2026-111497 Brotli decoder fix](https://nodejs.org/en/blog/vulnerability/october-2026-security-releases).
  Pin CI runtimes and add a version/Brotli regression gate. Package installation does not upgrade
  a running Node process; update deployment runtimes, rebuild artifacts or images, and restart applications.

### Added

- Add explicit `provider: 'sqlserver'` for manual `AuditService.log(input, tx?)` and schema utilities.
  Manual events use the supplied transaction directly, preserve actor/tenant/redaction policy, and
  bind JSON text without PostgreSQL casts. Omitting `provider` keeps PostgreSQL behavior.
- Add SQL Server flat-table DDL with Unicode `NVARCHAR(MAX)` storage, JSON checks, UTC timestamps,
  a `(created_at, id)` clustered index, and UPDATE/DELETE rejection triggers. Install batches
  separately, validate existing layouts, and restore trigger enforcement on reapplication.
- Carry `provider` through `defineAuditConfig()` and reject unsupported SQL Server automatic
  tracking, reads, export, retention, partitions, GIN indexes, and rule enforcement before database
  access. See the [SQL Server guide](https://github.com/nestarc/nestjs-audit-log/blob/v0.8.0/docs/sql-server.md) for configuration and current boundaries.

## [0.7.0] - 2026-09-29

### Added

- Extend packed-consumer verification with 0.7.0 adoption assertions for concurrent HTTP/worker
  context, shared masking/tenant policy, custom storage, caught policy/audit failures, manual
  transaction boundaries, and tracking exclusions; run the gate before publishing.

- Add a published-0.6.0 Quick Start and [incremental adoption guide](https://github.com/nestarc/nestjs-audit-log/blob/v0.8.0/docs/adoption-guide.md),
  separated from candidate build/pack instructions. Expand the packaged example with manual-only
  transactions, tenant-scoped role changes and authorized history reads, plus runnable assertions
  for actor, tenant, redaction and rollback. The consumer gate executes the packaged example and
  supports an explicit pinned-registry validation mode. Site publication remains a release task.
  The [current Quick Start](README.md#quick-start) now targets the published 0.7.0 package.

- Add `defineAuditConfig()` and public configuration types to build module, optional extension,
  schema and partition options from one shared definition. The synchronous factory preserves
  defaults, requires explicit extension consistency, rejects misplaced shared fields, and copies
  mutable configuration independently while retaining callback/logger/Prisma namespace identity.
  It performs no client creation, DB I/O or Nest registration. See the
  [configuration factory](https://github.com/nestarc/nestjs-audit-log/blob/v0.8.0/docs/api-reference.md#common-configuration-factory).
- Add opt-in `actorRequired` to module and extension shared options (default `false`). All actor
  types require a non-blank string ID, preserved without trimming. Automatic writes snapshot
  identity before the business query. Atomic policy failures reject before mutation and mark
  helper completion as failed even when caught; best-effort preserves business behavior, reports
  the error, and omits the audit row. Manual `log()` rejects before INSERT but leaves transaction
  rollback to the caller. Reads and intentional automatic tracking exclusions retain existing
  behavior. See the [actor policy](https://github.com/nestarc/nestjs-audit-log/blob/v0.8.0/docs/context-and-tenancy.md#requiring-an-identifiable-actor).

### Breaking Changes

- Reject tracked `createManyAndReturn` and `updateManyAndReturn` operations in `atomic-required`
  before the business query, inside or outside `withAuditTransaction()`. Catching this policy error
  inside the helper still rolls back the entire transaction, including prior business and audit rows.
  Excluded models and `@NoAudit()` retain their intentional bypass. See the
  [0.6 to 0.7 migration guidance](https://github.com/nestarc/nestjs-audit-log/blob/v0.8.0/docs/transactions.md#migrating-from-06-to-07).

### Changed

- Warn once per model/operation per extension instance for unsupported returning bulk operations
  in `best-effort`, preserving their business results and errors even if the logger fails. These
  operations still produce no automatic audit rows. Older Prisma peers without these APIs remain
  supported; the guard does not expand coverage to raw SQL, base clients, or future Prisma APIs.

### Fixed

- Cast partition-existence lookup results to text in `ensurePartitions()` so Prisma can decode
  PostgreSQL `regclass` values, including when using the factory's custom `partitionOptions`.

## [0.6.0] - 2026-09-10

### Added

- Add opt-in `actorExtractionStage: 'interceptor'` so authenticated actor extraction can run
  once after Nest Guards, while retaining middleware extraction as the default.
- Add a runnable Prisma 7/NestJS Quick Start, isolated packed-consumer documentation checks,
  a version-scoped agent guide, and an `llms.txt` documentation index.

### Fixed

- Validate nested tracked writes through untracked parent models and intermediate relations.
- Remember atomic audit failures and reject transaction completion even when the caller
  catches the audit error inside `withAuditTransaction()`.
- Treat equal scan checkpoints (`after === until`) as a completed range without replay.
- Replace obsolete benchmark claims with an executable per-mode benchmark, correct query
  examples and retention lock descriptions, and document timestamp-tail late-commit limits.

### Documentation

- Separate current usage guides from historical plans and maintainer procedures, and include
  current usage documentation and examples in package artifacts. The new actor option and
  fixes above are introduced in 0.6.0 and are absent from the published 0.5.0 package.

### Release tooling

- Update the exact published ecosystem fixture to `@nestarc/soft-delete@0.7.3`, whose optional
  peer range supports audit-log 0.6.0, and verify the packed audit-log candidate with strict peers.
- Add an explicit packed tenancy `0.16.x` candidate mode to the consumer-owned PostgreSQL
  ecosystem gate. Published, audit-log candidate, and tenancy candidate modes now use strict peer
  installation and assert tenancy/audit-log/soft-delete version, source, and integrity separately.

## [0.5.0] - 2026-08-28

### Breaking Changes

- Remove the deprecated `AuditExtensionOptions.experimentalTxAudit` private Prisma transaction
  routing in 0.5.0. Version 0.4.1 is the last release accepting the option. Migrate authoritative
  automatic tracking to `atomic-required` plus `withAuditTransaction()`, or remove the option and
  retain explicit non-atomic `best-effort`. During 0.5.x, JavaScript or untyped options that retain
  their own legacy key, including `false`, fail fast instead of silently downgrading; see the
  [removal ADR](https://github.com/nestarc/nestjs-audit-log/blob/v0.8.0/docs/2026-08-28-experimental-tx-audit-removal-adr.md).
- Drop Node.js 20 after its end of life and require Node.js 22.13+ within the 22.x line,
  or Node.js 24.x. Version 0.4.1 remains the final Node.js 20-compatible release; this
  contract change is reserved for 0.5.0.

### Added

- Support NestJS 12.0.1+ while retaining NestJS 10/11 compatibility, with NestJS 12 × Prisma 5/6/7
  peer-matrix coverage and a CommonJS runtime smoke test.
- A consumer-owned PostgreSQL ecosystem release gate that installs the exact published
  `@nestarc/tenancy`, `@nestarc/audit-log`, and `@nestarc/soft-delete` tuple, logs registry
  integrity, and repeats the atomic lifecycle suite with the current packed audit-log candidate
  before tag publishing.

### Changed

- Promote `atomic-required` automatic tracking from Preview to Supported after exact-tip CI and the
  coordinated tenancy `0.15.0` / audit-log `0.5.0` candidate / soft-delete `0.7.1` PostgreSQL
  release gate. Explicit `best-effort` remains intentionally non-atomic and is outside this atomic
  support claim.
- Upgrade the repository lint gate from EOL ESLint 9 to ESLint 10.
- Move CI and release workflows to Node.js 24-based `actions/checkout@v7`,
  `actions/setup-node@v7`, and `softprops/action-gh-release@v3`.

### Fixed

- Isolate `AuditStreamRunner` observability hooks from delivery control flow: synchronous throws,
  rejected thenables, and mutation of reported errors no longer alter retry, DLQ, or checkpoint
  semantics; completed retry backoffs also remove their abort listeners.
- Resolve the installed NestJS major without importing the private `@nestjs/core/package.json`
  subpath, which is unavailable under NestJS 12 package exports.
- Preserve the original database failure as the error `cause` when partition pruning fails.

## [0.4.1] - 2026-08-27

### Added

- `getAuditCapabilities()` so cross-package lifecycle integrations can fail closed unless the
  client advertises `atomic-required` consistency and atomic lifecycle support.

### Fixed

- Scope lifecycle suppression to the matching outer delete operation and remove failed callback
  tokens, preventing a caught lifecycle failure from suppressing a later physical delete audit.
- Reject `withAuditLifecycle()` on best-effort clients before invoking the lifecycle callback.

## [0.4.0] - 2026-08-21

### Added

- `AuditStreamRunner`, a host-scheduled one-shot durable tailer with at-least-once delivery,
  deterministic entry-ID batch keys, sequential backpressure, bounded retry/backoff with
  `Retry-After`, terminal failure handling, DLQ support, redaction, metrics, and error hooks.
- `PostgresAuditStreamStore` plus `applyAuditStreamStoreSchema()` for resumable checkpoint,
  in-progress high-watermark, and idempotent dead-letter persistence.
- Generic JSON/NDJSON `HttpAuditStreamSink`, provider-neutral conditional-create
  `ObjectStorageAuditStreamSink`, and Datadog HTTP Logs / Splunk HEC mappings.
- Phase 7 PostgreSQL release gates for durable progress, at-least-once redelivery after checkpoint
  failure, and terminal-batch DLQ persistence before checkpoint advancement.

- `AuditService.scan()` for explicit tenant-scoped or intentional all-tenant forward scans with
  resumable `(created_at, id)` checkpoints, a fixed high-watermark, bounded batches, filters, and
  `AbortSignal` cancellation. The scan path never runs `COUNT(*)`.
- `AuditService.exportCsv()` as a backpressure-aware Node.js `Readable`, with a published CSV `v1`
  column schema, RFC 4180 escaping and CRLF records, canonical JSON, optional UTF-8 BOM, and Excel
  formula-injection defense.
- PostgreSQL streaming-export coverage for tenant isolation, checkpoint resume, high-watermark
  stability, filtering, and CSV serialization.
- `withAuditLifecycle()` as the same-transaction integration point for `@nestarc/soft-delete`,
  including rewritten outer-operation suppression so each affected record receives exactly one
  `Model.softDeleted`, `Model.restored`, or `Model.purged` row.
- PostgreSQL cross-package coverage for lifecycle commit/rollback, repeated operations, cascade,
  bulk mutation, purge, and tenant metadata.
- `createAuditedClient()` and its typed `withAuditTransaction(callback, options)` API. The helper
  binds the official Prisma interactive transaction client through `AsyncLocalStorage`, forwards
  `timeout`, `maxWait`, and `isolationLevel`, and keeps callback/result type inference.
- PostgreSQL trigger-enforced atomic E2E coverage for helper guards, commit, rollback,
  transaction-local create/update diffs, delete, and audit INSERT failure rollback.
- Atomic single-row update/delete/upsert row locking with refreshed immediate preimages, plus
  `databaseMapping` for mapped PostgreSQL table/schema/primary-key identifiers when public Prisma
  DMMF mapping metadata is unavailable.
- Atomic `deleteMany` row locking and per-record evidence, bounded by `maxBatchRecords`, with
  PostgreSQL release gates for success, rollback, overflow, and audit insert failure.
- `batchOverflow` for an explicit best-effort `deleteMany` summary fallback.

### Breaking Changes

- `AuditExtensionOptions.consistency` is now required. Choose `atomic-required` for fail-closed
  transaction-first tracking or explicitly select `best-effort` for the legacy behavior.
- In `atomic-required`, tracked mutations outside `withAuditTransaction()` fail before the
  business query executes. Nested `withAuditTransaction()` calls are not supported.
- Atomic array `$transaction([...])`, `createMany`, and `updateMany` calls are rejected before
  mutation. Use sequential single-record operations inside `withAuditTransaction()`.
- Atomic nested writes targeting tracked related models are rejected before mutation. Use explicit
  related-model mutations inside `withAuditTransaction()`.

### Changed

- `AuditService.prune()` accepts `requiredCheckpoints` and rejects retention cutoffs that would
  pass the slowest required durable stream checkpoint.

- Atomic audit pre/post reads and inserts use the same transaction as the business mutation and
  fail closed without private Prisma APIs or silent fallback.
- `experimentalTxAudit` is deprecated in favor of `atomic-required` and
  `withAuditTransaction()`; it remains available only with explicit `best-effort` mode.
- Best-effort bulk summary metadata now identifies `auditKind`, `operation`, `recordCount`, and
  `recordsAudited: false`; per-record `deleteMany` rows identify their batch origin and size.
- `createManyAndReturn` and `updateManyAndReturn` are explicitly outside the automatic tracking
  contract for both consistency modes.
- Sensitive keys are redacted recursively within nested JSON objects and arrays in automatic diffs
  and manual metadata.
- Flat-prune trigger/RULE discovery is scoped to the target table OID, preventing same-named catalog
  objects on another table from selecting the wrong maintenance path.
- `olderThan`, transaction `timeout`/`maxWait`, and prune `timeoutMs`/`maxWaitMs` are validated before
  database work starts.
- Retention and database-hardening guidance now covers rollback-safe enforcement restoration,
  `TRUNCATE`, table-owner/superuser bypass, and runtime/maintenance role separation.

## [0.3.0] - 2026-08-02

### Added

- Prisma 7.9 primary development and CI coverage using the `prisma-client` generator,
  an explicit generated output, `prisma.config.ts`, and the PostgreSQL driver adapter.
- Prisma 7 setup guidance while retaining declared Prisma 5/6 peer compatibility.

### Changed

- The minimum supported Node.js version is now 20.19.
- Array `$transaction([...])` automatic auditing is explicitly best-effort: a rolled-back
  batch may leave an orphan success audit row from an earlier operation.

### Fixed

- PostgreSQL catalog `relkind` queries cast the internal `char` value to `text`, avoiding
  Prisma 7 driver-adapter deserialization failures in partition setup and pruning.
- Reapplying legacy RULE enforcement now removes existing append-only triggers first.

## [0.2.0] - 2026-06-12

### BREAKING CHANGES

- **Tracking default changed**: `createAuditExtension({})` now audits all models when neither `trackedModels` nor `ignoredModels` is configured. Set `trackedModels` explicitly to keep a narrow allowlist.
- **Empty allowlist wins**: `trackedModels: []` now audits no models even when `ignoredModels` is also set.

### Added

- Shared configuration types: `AuditSharedOptions`, `AuditErrorContext`, `AuditErrorPhase`, and `AuditLogger`.
- `onAuditError` and `logger` options for observable automatic audit failures.
- `logFailures` for best-effort `result='failure'` audit rows when business writes throw.
- `ignoreTimestampOnlyUpdates` to suppress `@updatedAt`-only update audit entries.
- `tenantResolver`, explicit `query({ tenantId })`, and intentional cross-tenant `query({ allTenants: true })`.
- `sensitiveFieldsByModel` and metadata redaction for `AuditService.log()`.
- Async `ActorExtractor`, `excludeRoutes`, `registerGlobalInterceptor`, `correlationIdHeader`, and `correlationIdGetter`.
- `AuditContext.runAs()`, `setMetadata()`, `getMetadata()`, `setReason()`, and `getReason()`.
- `@AuditReason()` decorator and public `AuditInterceptor` / `AuditActorMiddleware` exports.
- `tableName`, dynamic `getAuditTableSQL(options)`, partitioned DDL, optional GIN indexes, and `ensurePartitions`.
- `AuditService.prune` for flat and partitioned retention maintenance.
- `AuditService.query(): keyset cursor pagination` with `nextCursor`, `hasMore`, `actorType`, `source`, `result`, and `includeTotal: false`.
- `AuditService.getById(id, options?)` with tenant scoping.
- `experimentalTxAudit` for opt-in transaction-aware audit routing when compatible Prisma internals are available, with safe fallback warning.
- Nested-write boundary warnings for tracked top-level mutations.
- E2E characterization coverage for the current transaction behavior, plus release-gate coverage
  for HTTP middleware/interceptor paths, batch/upsert operations, append-only enforcement, and the
  Nest/Prisma peer matrix. The transaction cases document orphan/stale best-effort behavior; they
  do not establish transaction-atomic automatic auditing.

### Changed

- append-only default enforcement changed from silent PostgreSQL RULEs to fail-loud trigger enforcement.
- `getAuditTableSQL()` no longer depends on a bundled static SQL file.
- Automatic audit inserts are explicitly documented as best-effort outside caller transactions unless `experimentalTxAudit` is active.
- `query()` ordering is deterministic: `ORDER BY created_at DESC, id DESC`.
- `query({ limit: 0 })` now throws `[@nestarc/audit-log] limit must be a positive integer.`.
- `AuditQueryResult.total` is optional at the type level and omitted when `includeTotal: false`.

### Fixed

- Audit pre-read failures no longer abort business mutations.
- `select` / `omit` projections that hide primary keys no longer produce null `targetId` rows for create/update/upsert.
- `update` no longer records the literal string `"null"` as a target id.
- Wildcard action filters escape literal `%` and `_`.
- Nest 11 middleware wildcard registration avoids the legacy route warning.

## [0.1.0] - 2026-04-05

### Added

- `AuditLogModule` with `forRoot()` and `forRootAsync()` registration
- `AuditService.log()` for manual audit event recording with optional transaction client (`tx`) parameter
- `AuditService.query()` with wildcard action filters, date ranges, and pagination
- `createAuditExtension()` Prisma extension for automatic CUD tracking (create, update, delete, upsert, createMany, updateMany, deleteMany)
- `@NoAudit()` and `@AuditAction()` decorators — work on both handler and controller class level
- `AuditContext` with `AsyncLocalStorage` for request-scoped actor propagation
- `AuditActorMiddleware` for extracting actor information from HTTP requests
- `AuditInterceptor` for bridging decorator metadata to audit context (reads both handler and class)
- Before/after diff computation with deep comparison (`isDeepEqual`) for JSON fields, arrays, and Dates
- Sensitive field masking (`[REDACTED]`) via `sensitiveFields` option
- Configurable per-model primary key via `primaryKey` option (defaults to `id`)
- Optional `@nestarc/tenancy` integration with `tenantRequired` fail-closed mode
- `getAuditTableSQL()`, `getAuditTableStatements()`, and `applyAuditTableSchema()` schema utilities
- Shipped `audit-log-schema.sql` with CREATE TABLE, append-only rules (SOC2), and performance indexes
- GitHub Actions CI (Node.js 18/20/22 matrix) and Release (tag-triggered npm publish) workflows

### Security

- Append-only enforcement via PostgreSQL rules (no UPDATE/DELETE on audit_logs)
- Parameterized raw SQL to prevent injection
- Tenant isolation when `@nestarc/tenancy` is installed; `tenantRequired` option for fail-closed behavior

### Design Decisions

- **Caller transaction participation**: automatic tracking uses `query(args)` to join caller's `$transaction`. Audit insert is best-effort and runs independently after the business write. This preserves caller rollback semantics while ensuring business operations are never blocked by audit failures.
- **Module options vs extension options**: `AuditLogModuleOptions` contains only module-level concerns (`prisma`, `actorExtractor`, `tenantRequired`). Tracking configuration (`trackedModels`, `sensitiveFields`, `primaryKey`) belongs exclusively in `createAuditExtension()`.
