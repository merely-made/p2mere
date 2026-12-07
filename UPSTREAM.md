# p2mere provenance and patch ledger

p2mere is the merely-made fork of [p2panda](https://github.com/p2panda/p2panda),
published as `p2mere-*` crates under the upstream licence (MIT OR Apache-2.0,
upstream authors kept). Library names are unchanged (`p2panda_core`, ...), so
consumer source code does not change; only manifests do.

## Recorded bases

- Fork base tag: `mere-p2panda-net-0.7.5-upstream-20261013` =
  `1f69c9bcb9f2a9d798b1c25b2ec2f47c0416bd65` (the family's pinned supplier).
- Upstream merge-base: `c99f5014836cb26ba96688baafad0d4cdb6e61d7`
  (2026-10-07, "node: Implement debouncer for repair task"). The fork contains
  upstream through this commit.
- Upstream release it descends from: `v0.7.1` (the last upstream tag; the
  merge-base is 0.7.1 plus later upstream main commits).
- `p2panda/p2panda` main at the previous ledger (2026-11-05):
  `d01898bfbce6af61abcb474c7b07f75eac5fbd69`, 59 commits past the merge-base.
  Taken in the 2026-11-05 intake.
- `p2panda/p2panda` `v0.8.0` (2026-11-09):
  `c7cac9afb45d52bdc94e6e2765a1dcf8c79b3734`, 10 commits past `d01898bf`.
  Taken in the 2026-11-09 intake.
- Code differences from the merge-base to the base tag: 32 files, +1380 -125.
- Upstream merge-base since the 2026-12-02 intake (0.13.0):
  `5c49a742e348af76040cb8ba7e7568a7d3f0d919`.

## Family patches over upstream (merge-base to base tag)

Non-merge commits, oldest first. All touch `p2panda-net` unless noted.

| Commit | Date | Purpose |
|---|---|---|
| 44e067d8 | 2026-07-29 | Unify on dalek 3 across the workspace. |
| c880761e | 2026-07-31 | Per-instance sync protocol id on the `LogSync` builder, so several sync instances can share a node. |
| 1a808d9d | 2026-08-16 | Make the address book store-agnostic. |
| 157b3998 | 2026-08-20 | Await `LogSync` store release on shutdown. |
| b837d53a | 2026-08-20 | Test for the shutdown store release. |
| 9f2c2a01 | 2026-08-23 | Admit exact external ALPN handlers (non-p2panda protocols on the endpoint). |
| e140e53b | 2026-09-09 | Release mere-p2panda-net 0.7.3. |
| 85f88345 | 2026-09-11 | Restore sync after rejoining existing peer overlays. |
| 3bb36461 | 2026-09-14 | Let an idle sync poller finish so shutdown drains promptly. |
| 0a54ab82 | 2026-09-14 | Release mere-p2panda-net 0.7.4. |
| d532713f | 2026-10-02 | Refresh topic watchers when a node's record is written. |
| 293dcafa | 2026-10-02 | rustfmt for the record-arrival gossip test. |
| 1bec457e | 2026-10-02 | Release mere-p2panda-net 0.7.5. |
| 64b4bcc8 | 2026-10-11 | Release 0.7.6 with current upstream and scoped network tests. |
| d8acabc9 | 2026-10-11 | Retain 0.7.5 package identity for pinned consumers. |

Merge commits (upstream intakes) in the same range: 4e80f5f9, 42ed21a0
(upstream v0.7.1), 9459fd41, b9cb6cc7, 94947fd1, 8efae5ff (upstream e11d590d),
91bafa2b, 3b1d8c0f, and the tag commit 1f69c9bc (upstream through 2026-10-13).

## Renames (2026-11-05, branch `p2mere`)

All packages move to version 0.8.0 (above every earlier 0.7.x of the fork and
upstream, so no confusion with `mere-p2panda-net` 0.7.x or upstream 0.7.1;
the new names start a new line). `repository` points at
`https://github.com/merely-made/p2mere`; descriptions end "(merely-made fork of
p2panda)". Workspace dependency keys keep the `p2panda-*` names with
`package = "p2mere-*"`, and each package sets `[lib] name` to its old name.

| Old package | New package | Library |
|---|---|---|
| p2panda | p2mere | p2panda |
| p2panda-auth | p2mere-auth | p2panda_auth |
| p2panda-blobs | p2mere-blobs | p2panda_blobs |
| p2panda-core | p2mere-core | p2panda_core |
| p2panda-discovery | p2mere-discovery | p2panda_discovery |
| p2panda-encryption | p2mere-encryption | p2panda_encryption |
| mere-p2panda-net | p2mere-net | p2panda_net |
| p2panda-spaces | p2mere-spaces | p2panda_spaces |
| p2panda-store | p2mere-store | p2panda_store |
| p2panda-stream | p2mere-stream | p2panda_stream |
| p2panda-sync | p2mere-sync | p2panda_sync |

`p2panda-fuzz` stays unpublished.

## Packaging fixes (2026-11-05, branch `p2mere`)

- `p2panda-sync` and `p2panda-net` enable `futures-channel`'s `sink` feature.
  Both use `mpsc::Sender` as a `Sink` but relied on `p2panda-discovery`
  enabling the feature through workspace unification, so each failed to
  compile when packaged alone. The same gap exists upstream; this one is worth
  offering back.

## SQLite decoupling (2026-11-05, 0.9.0)

- `p2mere-store`'s `encryption`, `groups`, `spaces` and `processor` features no
  longer enable `sqlite`; the SQLite implementations were already gated
  module by module. `p2mere-spaces` gains a default `sqlite` feature, so
  `default-features = false` builds spaces with no sqlx (the six store traits
  `Manager` needs are backend-neutral). Upstream couples them; this follows D8.

## Intake rule

Upstream work comes in by selective merge, by cherry-pick, or by a whole
`upstream/main` merge once every commit in the range has been read and the
intake's ledger entry says what each part of it does here: taken, reworked, or
removed in the same intake. A merge nobody has read commit by commit is never
taken. Per release-log D7 and D8: wire compatibility with
upstream peers is kept where it costs nothing; a change that breaks
carrier-neutral use (the same sync, ordering and group machinery over
Reticulum, I2P, Tor and Noise/TCP as over iroh) is not taken as is. Family
changes are additive where possible so iroh peers still speak upstream's
protocols. Each intake appends its upstream revision and the commits taken or
skipped (with the reason) to this ledger. Changes worth offering back stay
licence-compatible and are sent upstream.

## Intake 2026-11-05 (branch `intake-20261105`, version 0.9.0)

Upstream revision taken: `d01898bfbce6af61abcb474c7b07f75eac5fbd69`
(2026-11-04, "node: Make members association a Processor impl"), merged whole
into the `p2mere-0.8.0` line: 59 upstream commits, 110 files. New merge-base is
that commit. Versions move to 0.9.0 in every package, because the
`p2mere-store` traits changed incompatibly (below) and `p2mere-spaces` was
reworked; consumers implementing store traits must change.

Taken:

- p2panda-spaces: read-modify-write state refactor, `StateChanges`, awaitable
  `PendingSpace` / `PendingGroup` events (`created()`, `joined()`), removed
  space members, filtering of application messages after removal, stricter
  key-bundle API, compact `AuthenticatedMember` encoding (a spaces wire change),
  `AuthMessage` moved into the message module.
- p2panda-store: every write is now an explicit `_tx` method (`insert_node_info_tx`,
  `set_topics_tx`, `prune_entries_tx`, `associate_tx`, `remove_tx`, ...), reads
  gain non-transactional forms, `KeySecretsStore` is `PreKeyBundlesStore`,
  event metadata is namespaced. This is the incompatible change.
- p2panda (high-level node): spaces and groups integrated into `Node`, a global
  `RepairTask` / `RepairHook`, member association as a `Processor`, example
  renames. The family does not link this crate; it is carried, not used.
- p2panda-net: iroh 1.4.1 and iroh-gossip 0.102.0, a flaky `e2e_log_sync` fix.
- p2panda-encryption: hpke-rs 0.8 (RUSTSEC-2026-0387).

Reconciled with family patches:

- Address book (`1a808d9d`, store-agnostic): kept. Upstream's actor uses
  `tx!` on `SqliteStore`; the actor keeps calling the store through
  `AddressBookStoreHandle`, whose `AddressBookStore` impl now carries the
  `_tx` method names and whose backends take a permit per write (`Transacted`)
  or none (`Direct`). Upstream's `tx!` use in the actor is declined: it binds
  SQLite, which the carrier-neutral path (D8) must not require.
- `LogSync` tests: upstream's rewritten `e2e_log_sync` taken; the family
  `ReleaseTrackedStore` (shutdown release test) renamed to the `_tx` store
  methods and its removed `get_latest_entry` dropped.
- `p2mere-*` package names with `p2panda_*` library names, the
  `futures-channel` `sink` fix, and per-package versions kept.

Declined: nothing else. No upstream change touched sync protocol ids, ALPN
handling or the encoding of non-spaces wire messages, so iroh peers still
speak upstream's protocols.

Tests: `test --workspace --exclude p2mere` passes (361 tests). The umbrella
`p2mere` (`tests/api.rs`) is excluded, as before.

## Intake 2026-11-09 (branch `p2mere`, version 0.10.0)

Upstream revision taken: tag `v0.8.0` = `c7cac9af` (2026-11-09), merged whole:
10 commits past `d01898bf`. Versions move to 0.10.0 in every package, because
`p2mere-spaces` events changed shape and the umbrella node API changed.
Upstream's own 0.8.0 numbering is unrelated to ours.

Taken:

- p2panda-spaces: an added member receives messages sent before it joined
  (the missing-history fix, with a messaging test); group events carry
  `ancestor_members` and `ancestor_actors` in place of `ancestors` and the
  `effected_group_*` maps, with `actors(group_id)` replacing `effected_group`.
- p2panda (high-level node): handling of operations with several application
  bodies fixed and op ids asserted unique; `Node::create_space` no longer takes
  a space id; method-specific error types; `StreamEvent::Group` gains
  `members` and `actors`; docs and examples. The family does not link this
  crate.
- Small changes in auth validation, net and sync re-exports, and the store's
  key-secrets module.

Reconciled with family patches: manifest conflicts only (package names and
versions); `p2mere-*` names, the `sink` fix, the SQLite decoupling and
`p2mere-net`'s 0.9.1 topic-close fix (`436da84f`) kept.

Declined: nothing. No protocol ids, ALPN handling or non-spaces wire encodings
changed.

Tests: `test --workspace --exclude p2mere` passes (363 tests);
`check -p p2mere --all-targets --all-features` is clean. The umbrella's
`tests/api.rs` stays excluded.


## Release 0.11.0: one-version bump (2026-11-13, engine-split D144 / one-version P1)

Family change, not from upstream. Versions move to 0.11.0 in every package
(Mark, 2026-11-13: "Publish 0.11.0 first"), because the change is breaking: `p2mere-encryption` moves to
chacha20poly1305 0.11 (aead 0.6: `AeadInPlace` becomes `AeadInOut`, keys and
nonces are `hybrid-array` borrows; the `zeroize` feature keeps the cipher's
zeroize-on-drop, which 0.10 had unconditionally), hkdf 0.13, sha2 0.11 and the
workspace rand_chacha 0.10 (`from_os_rng` becomes `try_from_rng(&mut SysRng)`).
`p2mere-core` moves to the workspace rand 0.10: `OsRng` becomes `SysRng`, and
`Topic::from_rng` now takes a rand 0.10 `Rng` (no family caller uses it).
Bytes are unchanged: `crypto::known_answers` holds the RFC 5869 and FIPS 180
vectors and ChaCha20-Poly1305, XChaCha20-Poly1305 and ChaCha20Rng outputs
recorded with the previous releases, and all pass on both, so peers and
stored data on 0.10 agree with 0.11. Consumers move their registry bound from
"0.10" to "0.11" once it is published.

## Release 0.11.1 (2026-11-17)

Family change `9bc09242` makes `p2mere-store`'s `async-stream` dependency optional
and enables it with `sqlite`, the only backend that uses `try_stream!`. The
default SQLite configuration retains the dependency. Consumers that disable
SQLite avoid `async-stream` and `async-stream-impl`. All eleven published
packages advance together. Existing `0.11` consumer requirements accept the
patch release.

Release qualification also corrected the device-group membership integration
test to wait for `SpaceEvent::Demoted` before checking read access. An earlier
queued space event could still report write access after promotion.
The network test node helper also requests ephemeral ports and records the
bound ports for discovery, avoiding seeded values in Windows port exclusions.
Other seeded endpoint fixtures check available UDP ports before choosing one.

## Intake 2026-11-19 (version 0.12.0)

Based on p2mere 0.11.1 (`1ef69afa`). The merge takes the 32 upstream
commits in `c7cac9af..6d2379a4e8845732077aa2588b4e972fe4d048f5`,
including v0.8.1 (`fbe23631`) and subsequent mainline changes. All eleven
p2mere packages move together to 0.12.0.

- Node and spaces. Buffered application messages carry the original operation
  ID. The node exposes group and space error types and adds event-delivery
  traits. The `SpacesArgs::SpaceMembership` variant is now `KeyAgreement`.
  The high-level node writes ciphertext and member key bundles in operation
  bodies and reads them back from those bodies. Its previous space headers
  carried those values inline. Deployments using the high-level spaces API
  need to qualify replay of existing data and coordinate peer upgrades before
  adopting this format. This intake includes no legacy space-log migration.
- Network and sync. The sync manager now drops the session whose sender is
  missing. The iroh requirement moves to 1.5 and iroh-gossip to 0.103.
  The public gossip configuration types are now `MembershipConfig` and
  `BroadcastConfig` (formerly `HyParViewConfig` and `PlumTreeConfig`).
- Storage. SQLx moves to 0.9.1 and in-memory SQLite uses the builder's
  connection-count defaults. The intake changes no SQL migration files.
  The fork retains its optional SQLite backend and SQLite-only async-stream
  dependency, store-agnostic address book, per-instance sync protocol IDs,
  external ALPN support and RustCrypto updates.
- Intake exceptions. The fork removed its GitHub workflows in `6241bd61`,
  so their edits in `e16287eb` and `2e65f3ee` are skipped. The upstream
  package-version edits in `fbe23631` use the fork's names and version.
  The remaining upstream changes, including dependency cleanup and advisory
  configuration, are included.
- Release qualification exposed a fork shutdown race. Both topic close and
  manager shutdown now join the topic actor task so the store has been dropped
  when shutdown returns, including for concurrent callers.

## Patch 2026-11-20 (version 0.12.1)

Fork-local lifecycle fix on the 0.12.0 upstream base. Close and join the live
session actors before finishing the topic event poller. This preserves final
session events and the store-release guarantee for concurrent shutdown callers.

## Patch 2026-11-29 (version 0.12.2)

Fork-local addition on the 0.12.0 upstream base: `IrohConfig::portmapper`, passed to iroh's
`portmapper_config`, so a loopback-bound endpoint opens no wildcard socket for UPnP's gateway
search. Default unchanged (on). All p2mere packages move together to 0.12.2;
only p2mere-net carries a change.

## Intake 2026-12-02 (branch `intake-0.8.2`, version 0.13.0)

Based on p2mere 0.12.2 (`f83bb990`). The merge takes the 27 upstream commits (two of them merges) in
`6d2379a4..5c49a742`: upstream v0.8.2 (`41bab40e`) and the verifying-key ordering fix after it.
It is a reviewed whole merge of `upstream/main` under the rule above (murm_under_p2mere D24):
all 25 non-merge commits in the range were read before the merge, and the entries below say
what each part does here. All p2mere packages move together to 0.13.0
(D25); publishing waits for a separate go-ahead.

- Net and the umbrella leave the fork (D24, applying D12). `p2panda-net` and `p2panda` are
  removed with their workspace entries; the workspace dependency keys only they used
  (`p2panda-discovery`, `p2panda-sync`, `static_assertions`, `tokio-util`) go too. No remaining
  crate depends on either: `p2panda-blobs` keeps upstream's uncompiled sources that name
  `p2panda_net`, behind an empty `lib.rs`, as upstream does. `p2mere-net` 0.12.2 and `p2mere`
  0.12.2 stay on crates.io for consumers that still name them.
- Where net went. Murm's `murm-overlay` crate (`crates/overlay`) carries `address_book`,
  `addrs`, `codec`, `discovery`, `gossip`, `iroh_endpoint` (reworked into the
  `Carrier`/`CarrierHandle` seam on an endpoint Murm owns), `iroh_mdns`, `supervisor`, `sync`,
  `test_utils`, `utils` and `watchers`.
- Fork patches that left with net, and now live in `murm-overlay`: per-instance sync protocol
  id (`c880761e`), store-agnostic address book (`1a808d9d`), store release on `LogSync`
  shutdown and its test (`157b3998`, `b837d53a`), exact external ALPN handlers (`9f2c2a01`),
  sync restore after rejoining overlays (`85f88345`), idle poller finish (`3bb36461`), topic
  watcher refresh on record write (`d532713f`, `293dcafa`), topic-close wait (`436da84f`), the
  net half of the `sink` fix (`b6899c09`), ephemeral test-node ports (0.11.1), topic actor
  join on shutdown (`3800c259`), live-session drain (`987f7e2a`) and `IrohConfig::portmapper`
  (`f83bb990`). Which sync patches survive upstream's rewrite is decided in the port (D26).
- Murm deleted `murm-overlay`'s `sync` module on 2026-12-07 (murm_under_p2mere B4, D45):
  `murm-sync`'s `JoinedSpace` runs `TopicLogSync` on any carrier instead. Upstream fixes to
  the net sync manager no longer have anywhere to go; fixes to `p2panda-sync` still do.
- Upstream's net changes in the range (the sync session rewrite `6f94e9ad` with `289a77ed`,
  `501b20b5`, `065a51f5` and `c1a7282d`; the gossip fix `ba97a823`) are not carried here. The
  gossip fix is ported into `murm-overlay` (D20); the rewrite is ported there once (D21).
- Taken in the remaining crates: `p2panda-sync` loses its `manager` module and `Manager`
  trait, and the topic handshake drops its event type parameter for tokio mpsc channels (D21);
  SQLite transactions drop and roll back synchronously (`acbf33a9`); `VerifyingKey` orders by
  bytes (`5c49a742`); hpke-rs 0.8.1 (`601525a2`). Upstream's node (umbrella) changes arrive
  with the merge and are removed with the crate.
- Reconciled: manifests keep the fork's package names, versions, `[lib]` names, `sink` fix,
  SQLite decoupling and RustCrypto versions (hkdf 0.13 beside upstream's hpke-rs 0.8.1).
  `deny.toml` takes upstream's removal of the chrono advisory, which iroh brought, but keeps
  RUSTSEC-2026-0173: proc-macro-error2 is still reached through hpke-rs on some targets and
  `cargo deny check` fails without the entry. `RELEASE.md` takes upstream's rewrite.
- Declined: nothing outside net and the umbrella. No sync message format changed.
- Merged from p2mere main after the branch was cut: `2f106873`, which keeps an ack cursor
  behind buffered and undecodable space messages. Its `p2panda-spaces` half is taken: spaces
  reports a message queued until the local member is welcomed as `Event::ApplicationDeferred`.
  Its other half held the umbrella's `Acked` cursor (`streams/acked.rs`, `post_pipeline.rs`),
  which leaves the fork with the umbrella; nothing else in 0.13.0 advances an ack cursor, and
  no family repo names the umbrella.

Tests: `test --workspace` passes with and without `--all-features` (287 unit tests and
13 doc-tests; 3 doc-tests ignored); `check --workspace --all-targets --all-features`
is clean; `cargo deny check` passes.
