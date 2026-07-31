# CrawlKit product and extension contract for vkcrawl

## Question

What should a new VK business-community crawler preserve from CrawlKit and
representative sibling crawlers, and which choices must remain owned by
`vkcrawl`?

## Decision

Build `vkcrawl` as a local-first Go CLI whose canonical archive is SQLite.
Consume CrawlKit for provider-neutral mechanics: runtime/config paths, SQLite
hygiene, cursor/freshness storage, snapshot packing and sidecars, Git mirror
operations, control/status metadata, machine-readable output/progress, and
optionally the shared TUI. Keep the VK API and browser/session fallbacks,
authorization/scopes, rate limits, source precedence, domain schema,
completeness rules, deletion inference, media acquisition, privacy policy, and
public CLI vocabulary inside `vkcrawl`.

The archive should preserve normalized current rows, lossless source payloads,
immutable observed revisions, tombstones, and media bytes. Human/agent views
(Markdown, search/FTS, reports, and TUI projections) are derived and
rebuildable. Initial backfill and incremental sync should share one idempotent
write path keyed by stable VK identities, but a cursor or “complete”
observation may advance only after its corresponding batch is committed.

## Evidence base

This investigation used the following repository states:

- CrawlKit: [`aaf590fc6e9b900f9901ecc882a029ed9666f61c`](https://github.com/openclaw/crawlkit/tree/aaf590fc6e9b900f9901ecc882a029ed9666f61c)
- gitcrawl: [`dcdf9470354060ee486d2e53acfc97b0abf4fb14`](https://github.com/openclaw/gitcrawl/tree/dcdf9470354060ee486d2e53acfc97b0abf4fb14)
- notcrawl: [`711fb94b854246c3dee7b400fe41e278b73c9701`](https://github.com/openclaw/notcrawl/tree/711fb94b854246c3dee7b400fe41e278b73c9701)
- wacrawl: [`9f60800dd0f89b65150cfbd1cddefaaf149f8dec`](https://github.com/openclaw/wacrawl/tree/9f60800dd0f89b65150cfbd1cddefaaf149f8dec)
- telecrawl: [`57f85e896baa56a2bbdb363520f00fc672b09e24`](https://github.com/openclaw/telecrawl/tree/57f85e896baa56a2bbdb363520f00fc672b09e24)

All citations below are commit-pinned first-party source or documentation.

## The actual extension boundary

CrawlKit explicitly defines itself as a mechanics layer, and accepts shared
behavior only when it is provider-neutral, used by at least two apps, and can
preserve existing database and CLI contracts. Provider schemas, authentication,
API clients, cache parsers, and ranking stay in the app
([boundary, lines 3–10](https://github.com/openclaw/crawlkit/blob/aaf590fc6e9b900f9901ecc882a029ed9666f61c/docs/boundary.md#L3-L10)).
Its detailed ownership list includes SQLite connection hygiene, snapshot
packing, Git mirror mechanics, sync freshness, generic FTS helpers, control
metadata, and read-only cache snapshots
([lines 26–64](https://github.com/openclaw/crawlkit/blob/aaf590fc6e9b900f9901ecc882a029ed9666f61c/docs/boundary.md#L26-L64)).
It explicitly excludes provider clients, auth/scopes, rate-limit policy,
normalization, domain schemas, app-specific FTS, and command contracts
([lines 66–87](https://github.com/openclaw/crawlkit/blob/aaf590fc6e9b900f9901ecc882a029ed9666f61c/docs/boundary.md#L66-L87)).

That means there is no generic crawler interface to implement. `vkcrawl`
should be its own module and compose selected packages. A sensible first
dependency set is:

- `config`, `store`, `state`, `control`, `output`, and `progress` for the
  always-present local product;
- `snapshot` and `mirror` for portable exports/sharing;
- `cache` only for safe snapshots of browser/desktop state;
- `tui` only after the VK entity hierarchy and useful browsing lanes are known;
- `backup` if encrypted, historical Git snapshots become a product requirement.

The package inventory confirms these are independent facilities rather than an
application framework
([CrawlKit README, lines 36–58](https://github.com/openclaw/crawlkit/blob/aaf590fc6e9b900f9901ecc882a029ed9666f61c/README.md#L36-L58)).
Do not build VK ingestion inside CrawlKit, and do not wait for CrawlKit to grow
a VK abstraction.

## Product and CLI contract

The reusable product shape is a local CLI with a stable automation surface, not
gitcrawl's GitHub-specific command list. CrawlKit's `crawlctl` discovers apps by
executing `metadata --json`, then schedules their declared commands
([README, lines 60–80](https://github.com/openclaw/crawlkit/blob/aaf590fc6e9b900f9901ecc882a029ed9666f61c/README.md#L60-L80);
[scheduler discovery, lines 45–76](https://github.com/openclaw/crawlkit/blob/aaf590fc6e9b900f9901ecc882a029ed9666f61c/scheduler/discover.go#L45-L76)).
The `crawlkit.control.v1` manifest describes the binary, paths, commands,
capabilities, mutability, and privacy, while status describes state, counts,
freshness, archive paths, warnings, and errors
([control contract, lines 9–79](https://github.com/openclaw/crawlkit/blob/aaf590fc6e9b900f9901ecc882a029ed9666f61c/control/control.go#L9-L79)).

Therefore `vkcrawl` should, from its first usable version, provide:

- `init`, `doctor`, `metadata --json`, and `status --json`;
- `sync` as the schedulable mutating command;
- local read commands such as `search`, entity listing/showing, and read-only
  SQL or export;
- global `--json`/`--format json`, with stable field names;
- human diagnostics on stderr and requested data on stdout.

The last two conventions are demonstrated by gitcrawl's first-class JSON
contract and stdout/stderr separation
([automation docs, lines 16–33](https://github.com/openclaw/gitcrawl/blob/dcdf9470354060ee486d2e53acfc97b0abf4fb14/docs/automation.md#L16-L33)).
Command names beyond the shared control surface remain a vkcrawl decision.
Gitcrawl's clustering, GitHub-compatible query flags, portable pruning, and
remote publishing are sibling-specific product choices, not inherited
requirements.

## Archive layout and derived views

CrawlKit standardizes path categories—config, database, cache, logs, and
share—but not an app's entity layout
([config types and defaults, lines 10–36 and 89–113](https://github.com/openclaw/crawlkit/blob/aaf590fc6e9b900f9901ecc882a029ed9666f61c/config/config.go#L10-L113)).
Its SQLite opener supplies WAL, foreign keys, normal synchronous writes,
in-memory temp storage, mmap, a busy timeout, read-only mode, transactions,
schema version checks, and mode-0600 database files
([store, lines 17–72](https://github.com/openclaw/crawlkit/blob/aaf590fc6e9b900f9901ecc882a029ed9666f61c/store/store.go#L17-L72);
[lines 119–159](https://github.com/openclaw/crawlkit/blob/aaf590fc6e9b900f9901ecc882a029ed9666f61c/store/store.go#L119-L159);
[lines 217–223](https://github.com/openclaw/crawlkit/blob/aaf590fc6e9b900f9901ecc882a029ed9666f61c/store/store.go#L217-L223)).

Notcrawl supplies the clearest sibling precedent for the desired two-layer
archive: SQLite is canonical and Markdown is the durable human/agent surface;
raw provider payloads are retained alongside normalized rows
([README, lines 5–17](https://github.com/openclaw/notcrawl/blob/711fb94b854246c3dee7b400fe41e278b73c9701/README.md#L5-L17);
[safety model, lines 145–164](https://github.com/openclaw/notcrawl/blob/711fb94b854246c3dee7b400fe41e278b73c9701/README.md#L145-L164)).
Its deterministic Markdown paths include a short stable ID and stale generated
files are pruned without deleting unrelated sidecars
([spec, lines 123–153](https://github.com/openclaw/notcrawl/blob/711fb94b854246c3dee7b400fe41e278b73c9701/SPEC.md#L123-L153)).

For vkcrawl, use a layout conceptually like:

```text
<runtime>/
  vkcrawl.db
  media/sha256-prefix/sha256
  views/communities/.../*.md
  cache/
  logs/
  share/
```

The exact platform root should come from `crawlkit/config`. SQLite is the source
of truth; `views/` and FTS are rebuildable. Store original JSON responses (or
losslessly encoded source records) separately from normalized entity rows so
normalization and rendering can improve without re-fetching unavailable
history. Do not promise that a Markdown export or portable share contains every
private/raw field unless its schema says so.

CrawlKit snapshots provide `manifest.json`, compressed JSONL table shards,
row filters, SHA-256 file fingerprints, and registered sidecars
([snapshot types, lines 24–96](https://github.com/openclaw/crawlkit/blob/aaf590fc6e9b900f9901ecc882a029ed9666f61c/snapshot/snapshot.go#L24-L96)).
Imports run in a transaction and roll back on failure
([lines 187–247](https://github.com/openclaw/crawlkit/blob/aaf590fc6e9b900f9901ecc882a029ed9666f61c/snapshot/snapshot.go#L187-L247)).
Snapshot filtering and the list of included tables remain app policy; privacy
filters must stay in the app layer
([boundary, lines 135–148](https://github.com/openclaw/crawlkit/blob/aaf590fc6e9b900f9901ecc882a029ed9666f61c/docs/boundary.md#L135-L148)).

## Identity, idempotency, observations, and deletion

Gitcrawl's schema is strong evidence for an archive pattern, not a schema to
copy. It stores stable upstream IDs, domain-scoped unique keys, raw payloads,
semantic hashes, source timestamps, local observation order, immutable
revisions, and tombstones
([schema, lines 8–90](https://github.com/openclaw/gitcrawl/blob/dcdf9470354060ee486d2e53acfc97b0abf4fb14/internal/store/schema.go#L8-L90);
[lines 145–157](https://github.com/openclaw/gitcrawl/blob/dcdf9470354060ee486d2e53acfc97b0abf4fb14/internal/store/schema.go#L145-L157)).
Its upsert rejects stale observations by comparing upstream `updated_at` and a
local monotonic observation sequence, and treats an identical replay as a
no-op
([thread upsert, lines 83–220](https://github.com/openclaw/gitcrawl/blob/dcdf9470354060ee486d2e53acfc97b0abf4fb14/internal/store/threads.go#L83-L220)).
Comment revisions are appended only when the observed payload differs from the
latest revision
([comments, lines 130–160](https://github.com/openclaw/gitcrawl/blob/dcdf9470354060ee486d2e53acfc97b0abf4fb14/internal/store/comments.go#L130-L160)).

Apply those invariants to VK:

1. Give every row a source identity built from the stable VK owner/community ID,
   entity kind, and stable VK object ID. Human screen names and URLs are mutable
   attributes, never primary identity.
2. Upsert current normalized state on that identity. A repeated page or sync
   must not duplicate rows or media.
3. Compute a canonical content hash after excluding retrieval-only noise. Add an
   immutable revision only when semantically preserved source content changes.
4. Record source timestamps/cursors and a monotonic local observation sequence
   so an older concurrent run cannot overwrite a newer one.
5. Tombstone only from authoritative evidence: an explicit deleted flag/event,
   or absence from a completed exhaustive observation whose source contract
   makes absence meaningful. Never infer deletion from a partial page, failed
   request, retention-limited endpoint, or browser cache.

The last point is important. Gitcrawl records the exact members returned by a
completed child observation
([observation memberships, lines 166–258](https://github.com/openclaw/gitcrawl/blob/dcdf9470354060ee486d2e53acfc97b0abf4fb14/internal/store/thread_observation.go#L166-L258)),
and its capture refuses to claim completeness when the all-state sync or current
comment observation is missing
([capture docs, lines 17–44](https://github.com/openclaw/gitcrawl/blob/dcdf9470354060ee486d2e53acfc97b0abf4fb14/docs/capture.md#L17-L44)).
Notcrawl likewise preserves rows missing from a later desktop snapshot because
cache eviction is not a deletion signal
([README, lines 147–152](https://github.com/openclaw/notcrawl/blob/711fb94b854246c3dee7b400fe41e278b73c9701/README.md#L147-L152)).

## Initial backfill and incremental synchronization

CrawlKit's generic state shape is
`(source_name, entity_type, entity_id) -> value, updated_at`, with cursor-shaped
adapters available for existing schemas
([state, lines 10–19 and 58–106](https://github.com/openclaw/crawlkit/blob/aaf590fc6e9b900f9901ecc882a029ed9666f61c/state/state.go#L10-L106);
[cursor adapter, lines 20–30 and 158–225](https://github.com/openclaw/crawlkit/blob/aaf590fc6e9b900f9901ecc882a029ed9666f61c/state/adapters.go#L20-L30)).
Use separate cursor/freshness records per community, source, and entity family;
one “last sync” timestamp for the entire archive cannot represent partial
coverage.

Gitcrawl distinguishes an all-state historical backfill from cheap incremental
refresh, supports exact targeted repair, and exposes hydration depth and
coverage
([sync docs, lines 16–89](https://github.com/openclaw/gitcrawl/blob/dcdf9470354060ee486d2e53acfc97b0abf4fb14/docs/sync.md#L16-L89)).
This distinction should carry over:

- first run enumerates every supported entity family and all available pages;
- later runs use the strongest API cursor or update boundary available;
- periodic overlap scans catch edits/deletions that cursors do not expose;
- targeted repair can re-fetch one post/comment/story/album/etc.;
- status reports coverage independently for each entity family and acquisition
  source, including unsupported, forbidden, expired, missing, partial, current,
  and failed counts.

Do not copy gitcrawl's single in-memory fetch followed by one large transaction.
VK archives and media can be much larger. Preserve the invariant instead:
persist bounded pages/entities transactionally and advance the relevant cursor
or “complete observation” marker in the same transaction. On restart, replaying
the last page is safe because writes are idempotent.

CrawlKit's snapshot incremental planner is for importing changed snapshot
shards, not for crawling VK. It can choose skip, replace, or file-merge and
distinguishes exact replacement from monotonic merge
([snapshot planner, lines 250–328](https://github.com/openclaw/crawlkit/blob/aaf590fc6e9b900f9901ecc882a029ed9666f61c/snapshot/snapshot.go#L250-L328)).
Use it for portable archive import/export, not as the VK API cursor.

## Media contract

Media acquisition is explicitly app-owned in the CrawlKit boundary
([boundary table, lines 19–24](https://github.com/openclaw/crawlkit/blob/aaf590fc6e9b900f9901ecc882a029ed9666f61c/docs/boundary.md#L19-L24)).
CrawlKit sidecars can register already-created media trees, but do not download,
name, deduplicate, or authorize media.

Two sibling patterns are worth preserving. Wacrawl keeps media metadata even
when bytes are unavailable, can copy bytes next to the database, and counts
missing files without failing the whole import
([README, lines 191–203](https://github.com/openclaw/wacrawl/blob/9f60800dd0f89b65150cfbd1cddefaaf149f8dec/README.md#L191-L203)).
Telecrawl downloads into a temporary stage, validates containment and content
hashes, promotes into a content-addressed `media/<prefix>/<sha256>` tree, reuses
identical existing files, then stores rows
([import staging, lines 183–230](https://github.com/openclaw/telecrawl/blob/57f85e896baa56a2bbdb363520f00fc672b09e24/internal/cli/cli.go#L183-L230);
[promotion and validation, lines 304–408](https://github.com/openclaw/telecrawl/blob/57f85e896baa56a2bbdb363520f00fc672b09e24/internal/cli/cli.go#L304-L408);
[lines 436–462](https://github.com/openclaw/telecrawl/blob/57f85e896baa56a2bbdb363520f00fc672b09e24/internal/cli/cli.go#L436-L462)).

Vkcrawl should therefore store a media record independently from its bytes:
stable owning entity, source URL/locator, media kind, source metadata, download
status and reason, observed expiry, byte length, MIME/sniffed type, SHA-256, and
local relative path. Download into a private staging area, hash while streaming,
validate size/type and containment, then atomically promote to content-addressed
storage. A missing/expired/forbidden object is a durable observable state and
does not roll back unrelated records. Retry it without duplicating bytes.

## Errors, resume, and observability

The useful sibling contract is explicit, durable incompleteness. Gitcrawl
records failed enrichment operations with error class, first/last seen times,
retry count, and later resolution
([failure ledger, lines 63–104](https://github.com/openclaw/gitcrawl/blob/dcdf9470354060ee486d2e53acfc97b0abf4fb14/internal/store/sync_failures.go#L63-L104)).
It creates revisions only from complete evidence and still permits shallower
current-state updates
([sync docs, lines 24–41](https://github.com/openclaw/gitcrawl/blob/dcdf9470354060ee486d2e53acfc97b0abf4fb14/docs/sync.md#L24-L41)).
Machine-readable progress has a versioned schema and excludes credentials,
content, URLs, and raw diagnostics
([lines 95–125](https://github.com/openclaw/gitcrawl/blob/dcdf9470354060ee486d2e53acfc97b0abf4fb14/docs/sync.md#L95-L125)).

For vkcrawl:

- retry provider throttling and transient transport failures with provider-aware
  backoff, but keep this policy outside CrawlKit;
- store bounded, sanitized failure records keyed by community/entity/source and
  operation; later success resolves rather than deletes them;
- distinguish run success, partial completion, and failure;
- never advance a cursor, observation membership, or completeness claim for a
  failed batch;
- expose counters for fetched, unchanged, inserted, revised, tombstoned, media
  downloaded/missing/failed, and retries;
- allow interruption at page/entity boundaries and resume by idempotent replay;
- keep `doctor`, `status`, and progress output free of tokens and signed URLs.

## Configuration and credentials

CrawlKit supplies TOML loading/writing, platform-native directories, config-path
environment overrides, legacy fallback, and token-presence diagnostics; it
writes config mode 0600
([config, lines 10–36](https://github.com/openclaw/crawlkit/blob/aaf590fc6e9b900f9901ecc882a029ed9666f61c/config/config.go#L10-L36);
[lines 277–315](https://github.com/openclaw/crawlkit/blob/aaf590fc6e9b900f9901ecc882a029ed9666f61c/config/config.go#L277-L315)).
Gitcrawl stores the *name* of the token environment variable in config and
resolves the value at runtime
([config, lines 13–46 and 242–265](https://github.com/openclaw/gitcrawl/blob/dcdf9470354060ee486d2e53acfc97b0abf4fb14/internal/config/config.go#L13-L265)).

Vkcrawl should follow that shape:

- TOML stores non-secret source policy, paths, community selection, API version,
  rate/concurrency limits, and credential references;
- official managed-community token, public-mode token, and browser-session
  fallback are distinct named credential slots with explicit precedence;
- tokens and cookies are resolved only at request time from environment or a
  system credential store and never enter SQLite, source payloads, views,
  snapshots, logs, progress, or metadata;
- `doctor --json` reports credential source/presence and usable modes/scopes,
  never values.

CrawlKit does not enforce this secret policy; it is a vkcrawl responsibility.

## Verification contract

The minimum test matrix should include:

- package tests with temporary homes, configs, SQLite files, media roots, and
  fake clocks; never touch live stores, matching CrawlKit's explicit safety
  rule
  ([boundary, lines 139–146](https://github.com/openclaw/crawlkit/blob/aaf590fc6e9b900f9901ecc882a029ed9666f61c/docs/boundary.md#L139-L146));
- fake VK transports for pagination, cursor replay, rate limits, transient and
  permanent failures, auth modes, and source fallback;
- repeated identical sync, crash-before-cursor, out-of-order concurrent sync,
  changed payload, partial observation, explicit deletion, and authoritative
  absence tests;
- media duplicate, interrupted download, content-length/hash mismatch, expired
  URL, path traversal, symlink escape, and promotion rollback tests;
- golden `metadata --json`, `status --json`, progress, export schema, and
  stdout/stderr behavior;
- migration tests using copied old databases, the same compatibility pattern
  gitcrawl uses
  ([legacy compatibility test, lines 13–49](https://github.com/openclaw/gitcrawl/blob/dcdf9470354060ee486d2e53acfc97b0abf4fb14/internal/compat/legacy_db_test.go#L13-L49));
- snapshot round trips, merge versus restore semantics, privacy filters,
  manifest/hash corruption, and rebuild equivalence for FTS/Markdown views.

## Consequences for the vkcrawl specification

The implementation-ready specification can now treat the following as settled:

1. CrawlKit is a dependency toolbox, not a superclass or universal ingestion
   protocol.
2. SQLite is canonical; raw records, normalized current state, revisions,
   tombstones, failures, cursors, and media inventory are durable data.
3. Markdown/FTS/TUI/export/share artifacts are versioned derived views.
4. Stable VK IDs and authoritative observations govern idempotency and
   deletion; names, URLs, pagination position, and local row IDs do not.
5. Full backfill and incremental refresh use the same idempotent persistence
   path with per-source/entity checkpoints.
6. Media bytes use staged, validated, content-addressed storage; missing bytes
   remain explicit metadata rather than aborting the crawl.
7. JSON automation, control metadata, status/coverage, sanitized progress, and
   durable failure reporting are part of the product contract.
8. VK-specific source capability, auth, fallback, privacy, and completeness
   decisions remain open for the VK research/specification tickets; CrawlKit
   cannot answer them.
