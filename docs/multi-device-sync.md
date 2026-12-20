---
title: Multi-device sync
layout: default
nav_order: 8
---

# Offline-first multi-device sync

**TL;DR:** Add optional, end-to-end encrypted sync across devices. Sossoldi stays free to use offline, and anyone can self-host sync for free. Users who prefer managed hosting could pay the maintainers to run it and help sustain the project.

## Why sync, and why offer paid hosting?

People often record expenses on their phone and review their finances on a laptop. Today, moving a database export between devices risks overwriting changes made on the other one. With sync, you could record a $1 coffee offline, correct it to $2, and later see one $2 expense on both devices. The hosting provider would never need to read the expense.

**The financial goal is to make Sossoldi self-sustaining.** An optional subscription could cover servers, storage and support, then fund ongoing maintenance and development for everyone. Success means the community can keep Sossoldi running for the long term without pressure to maximize profit. Users would pay for the convenience of managed hosting while retaining control of their data and free access to the app's core features.

## Proposal and scope

**Status:** Design proposal for discussion. No feature, pricing or licensing change has been approved.

**Recommendation:** Keep SQLite as the working database. Commit each financial change with an outgoing event, then exchange end-to-end encrypted events through NATS JetStream. Start a new device from an encrypted snapshot and replay the changes after it. Make sync optional and support both self-hosting and a maintainer-operated service.

Version 1 serves **one owner with several fully trusted devices**. The unit of replication is a *space*: a set of records with its own keys, stream and membership. Start with one private space. Later, a partner might see shared expenses and a housemate only rent, without either receiving the private ledger.

**Repository decision:** If the project pursues monetization, the sync server code will live in a separate repository under a different license. The Flutter app and its sync client will remain MIT-licensed in this repository.

## Where the original idea breaks

| Assumption | Failure in practice | Design decision |
|---|---|---|
| Every device consumes from a queue. | The phone acknowledges a purchase and the laptop never receives it. | Give each device its own position in a replayable log. |
| The newest device timestamp is correct. | A fast phone clock beats a correction made on a laptop **after** seeing the phone's edit. | Track which versions each edit saw. Use time only to choose between concurrent versions. |
| Idempotent events solve duplicates. | Two phones independently generate the same rent payment with different event IDs. Both payments count. | Give the occurrence itself a stable identity. |
| A delete removes the row. | A delayed create finds no row and brings it back. | Keep a versioned deletion marker, including in snapshots. |
| A database export at midnight is a baseline. | An offline expense from yesterday is uploaded tomorrow. Filtering by date loses it. | Identify the exact stream position covered by the snapshot. |
| A 10-event buffer is enough for light use. | A single category reorganization or a weekend offline can exhaust it. | Size the service for catch-up and explain what happens after a gap. |
| The server can periodically roll events into a snapshot. | With end-to-end encryption the server cannot interpret the changes. | A trusted client builds and verifies each snapshot. The service protects the required tail. |
| Encrypted payloads mean the operator sees nothing. | Arrival times, sizes, connections and billing still reveal activity. | Minimize cleartext and describe the remaining exposure accurately. |

The most important distinction: **sync propagates mistakes, including deletions. A backup lets the owner undo them.** Keep independent, editable exports and a restore workflow even on the highest tier.

## User experience

1. **Enable.** Choose the official service or a self-hosted endpoint. The first device initializes a space from existing data, saves an encrypted baseline and asks the owner to store a recovery kit separately. Local-only users need no account or network access.
2. **Pair.** Authorize the laptop from the phone. On the free tier, transfer a sync snapshot directly as an encrypted file. On paid tiers, download it automatically. If the laptop already has an unrelated ledger, offer an export and require an explicit choice of starting ledger. Never infer matches by amount and date.
3. **Use offline.** A save completes locally. Show, for example, “Saved on this device · 3 changes pending.” Retry on launch, resume, connectivity recovery and manual refresh, with backoff and jitter. Background work is opportunistic; mobile operating systems may suspend the app.
4. **Review.** Show the last successful exchange, unsent count, missing history and conflicts separately. “Caught up” means this device has applied the observed server head and has no pending uploads. It cannot speak for another offline device.
5. **Leave.** Allow pausing, exporting, moving to another host and deleting hosted data. A move starts a new stream from a verified snapshot after reconciling devices. Explain outstanding edits and the host's deletion schedule. Cancelling a subscription must never lock the local ledger.

These flows follow the [core values](core-values.html). Before launch, update the [privacy policy](privacy-policy.html), which currently says the app does not connect to the internet, and the in-app equivalent.

## Architecture

```text
 Phone / laptop                                     Sync host
 ┌────────────────────────────────────┐             ┌───────────────────────────┐
 │ Flutter → Riverpod → repositories  │             │ Device access and quotas  │
 │                  ↓                 │             │                           │
 │ SQLite: ledger + versions + outbox │             │ NATS JetStream: event log │
 │                  ↕                 │   TLS       │                           │
 │ Sync worker: merge, encrypt, replay│ ←─────────→ │ Encrypted snapshot store  │
 └────────────────────────────────────┘             └───────────────────────────┘
       Keys and financial data in cleartext                Opaque content
       only on authorized devices                          + routing metadata
```

This is **state replication**, not a rewrite into an event-sourced accounting system. Each mutation describes the full new state of a record or a deletion. The app can keep querying SQLite without replaying history on startup. The PostgreSQL base backup + WAL analogy applies to recovery, but these are portable application changes, not SQLite pages or SQL commands.

### Local writes and identity

Keep existing integer primary keys for joins. Assign a stable random record ID to each replicated entity; translate every reference, including both sides of a transfer, to stable IDs on the wire. Two devices can both insert local row `42`. They must never overwrite one another because of that number. Backfill IDs **once on the founding device** and distribute them in the baseline.

Scope sync tables by space. Keep a mapping between record IDs and local rows, the accepted record versions through the local replay cursor, pending local changes, and device state (stream generation, cursor, clock and counters). The visible ledger is the merge of accepted and pending versions. Keeping accepted versions separately costs disk space but makes exact snapshots possible even while the owner is editing.

```text
Local SQLite transaction:
  validate the command and the versions the editor opened
  allocate durable IDs and versions; build immutable changes
  update the visible ledger and append the changes to the outbox
  commit both, or neither

Network worker, outside that transaction:
  pull missing events, then publish pending changes in local order
  retry the same sealed event ID and bytes if the reply is lost
  keep pending state until replay confirms it in the accepted prefix

Receiving SQLite transaction:
  verify and decode the next contiguous event
  merge its versions, reconcile matching pending work, refresh visible rows
  advance the cursor and commit together; then acknowledge delivery
```

A local save does not wait for keys to be unlocked for upload. Protect pending content like the local ledger; seal it before network transmission and persist the sealed bytes before the first attempt. Replaying a remote event never creates another outgoing event. A publish acknowledgment confirms storage, **not** receipt of earlier events or delivery to another device.

### Event contract

| Location | Fields |
|---|---|
| Clear, authenticated envelope | Protocol version, opaque space and stream generation, key epoch, random event ID, sender key reference, nonce and ciphertext length. |
| Encrypted body | Record type, stable ID, `put` or `delete`, full allowed fields and references, record version vector, hybrid logical timestamp and optional original device time. One bounded event can contain several related mutations. |
| Assigned by the host | JetStream stream sequence and receipt time. Used for replay and retention only. |

Keep device creation time **inside** the payload by default. The host already knows arrival time; publishing offline creation times reveals more about the owner's routine without helping replay. Never route by account, category, merchant or transaction type. The host assigns the sequence after encryption, so it is not covered by the sender's signature.

For example, these are decoded mutations for one record, with envelope details omitted:

```json
[
  {"id":"coffee-7","op":"put","version":{"phone":1},"value":{"type":"OUT","amount":"1.00","account":"cash","date":"2026-12-20"}},
  {"id":"coffee-7","op":"put","version":{"phone":2},"value":{"type":"OUT","amount":"2.00","account":"cash","date":"2026-12-20"}},
  {"id":"coffee-7","op":"delete","version":{"phone":3}}
]
```

Use a versioned, canonical encoding with decimal strings for money, calendar dates for posting days and UTC instants for audit times. Preserve existing numeric values through tested round trips; a wire format alone does not fix SQLite `REAL` rounding. Never replicate a command such as “add $1 to balance.” Recompute totals from the winning transactions.

## Conflict and deletion rules

**Latest wins, with review for independent edits.** Each record maintains the versions that have not been superseded, called its *heads*. A version vector records the latest edit count from each device seen for that record. Missing entries mean zero. For a new edit, take the component-wise maximum of the versions being edited and increment the writer's entry. Persist counters across restarts; a restored installation gets a fresh device identity.

1. A version supersedes another if every counter is at least as high and one is higher. Ignore superseded versions and exact duplicates. Equal versions with different content are an integrity error.
2. Keep all incomparable heads. For display, choose the greatest `(hybrid time, logical counter, device ID, event ID)` in a fixed byte order. A hybrid clock advances on local writes and incorporates received clocks, even when wall time moves backwards. A bad clock can still bias **concurrent** edits; no offline clock proves which was intended last.
3. If heads disagree, show both values locally, including a deleted alternative. Preserve the alternatives in encrypted snapshots. “Keep this”, “Restore” or a merged edit writes a new version covering all reviewed heads. A stale edit form must prompt for review rather than silently claiming it saw a newer version.
4. A delete is a head with no live value, even if the row has never arrived. A later intentional restore can supersede it. Retain deletion markers for the lifetime of the space in v1. Expiring broker history is never permission to forget a delete.

For the coffee, receiving `2, 1, 2` yields one $2 expense. Receiving `3, 1, 2` yields none. If the laptop instead edits the original $1 to $3 with `{phone:1, laptop:1}`, that version and `{phone:2}` are concurrent. Both devices display the same winner and offer review. A phone resolution at `{phone:3, laptop:1}` supersedes both. This also covers concurrent edit versus delete: the winner is automatic; the other action remains visible for review.

### Financial invariants beyond one row

| Case | Required behavior |
|---|---|
| Transfer | Keep the existing single transaction linking two accounts. Materialize both references together; never count half a transfer. |
| Missing parent | Persist the version as unresolved and retry when the referenced row arrives. Flag incomplete totals. Keep archived account/category identities for historical references. Never cascade a remote delete into unrelated local edits. |
| Main account or currency | Replicate one selection per space, not competing boolean flags on multiple rows. Apply a deterministic fallback if the selection is no longer eligible. |
| Recurring payment | Derive one occurrence ID from the stable rule ID and nominal schedule slot in the rule's calendar/time zone. Identical automatic generations coalesce. Treat generation as a common baseline below explicit edits/deletes, so another device generating rent cannot undo a correction. Flag disagreements about the scheduled value. `lastInsertion` alone is not a cross-device lock. |
| Bulk operations | Send coupled changes as one bounded atomic event. Stage oversized operations explicitly or require a new baseline. Never expose half an import as a completed ledger. |

## JetStream and recovery

Use [JetStream Limits retention](https://docs.nats.io/learn/jetstream/retention-policies), file storage and an independent [pull reader](https://docs.nats.io/learn/jetstream/pull-consumers) per device. No shared work queue. Start with **one unfiltered stream per space generation** so missing stream sequences are meaningful. Benchmark stream count, replicas, idle cost and recovery before committing to hosted scale. A shared filtered stream would need its own per-space continuity protocol.

Expose a small authenticated sync API for device enrollment, stream bounds, append, read-after-cursor and snapshot publication. It can proxy JetStream for mobile clients and enforce space permissions and quotas. The same protocol works on a self-hosted deployment. Set `Nats-Msg-Id` to the event ID; [broker deduplication has a finite window](https://docs.nats.io/learn/jetstream/your-first-stream). Correctness comes from the record merge even after that window.

Store `(generation, last contiguous stream sequence)` locally. A reader at 40 expects 41. Buffer or retry out-of-order deliveries; never skip to 43 because it arrived first. A changed generation, regressed head, missing range, unsupported schema or failed authentication stops advancement and shows a recovery or upgrade action. Local use continues. Distinguish a temporary fetch timeout from a confirmed gap.

### Snapshot protocol

The initial snapshot at sequence zero contains the founding ledger. Later snapshots come from a consistent SQLite read of the **accepted** state and cursor `S`, excluding the pending overlay. Include stable references, all unresolved heads, tombstones, recurring identities, schema version and clock information. Omit local integer mappings, device credentials, outboxes and cursors belonging to other devices.

1. A caught-up client creates an immutable encrypted snapshot. Its signed manifest binds the space, generation, key epoch, schema, `S`, size and digest of the encrypted bytes. Use chunked authenticated storage for large files.
2. Upload to a temporary location, read back and verify the snapshot on the client. Publish the manifest only after verification. Replace the active pointer conditionally, so racing uploads cannot move it backwards. Keep the previous valid recovery path until the replacement is durable.
3. A device verifies the manifest and bytes, restores into staging, then replays **every sequence from `S + 1`** through an observed head. For example, a snapshot through 120 requires 121–145 to reach 145, even if 132 was written last week. Recheck continuity during restore.
4. Preserve the original ledger and pending work until validation succeeds. Merge pending changes with their **original** identities and versions, including edits made during download. Atomically switch the local view and cursor, then resume publishing. Already accepted retries are harmless. Do not re-date old work to force it to win.

**Paid recovery invariant:** the service must retain at least one verified snapshot plus its complete tail. Request a new client checkpoint before the tail reaches its quota. Use `DiscardNew` and no independent age eviction on the protected tail; purge only a prefix covered by a committed checkpoint. Reserve space for a replacement snapshot. If no client can checkpoint, pause uploads and keep saving locally. A server that cannot decrypt cannot repair a broken chain.

**Free recovery:** a rolling buffer may discard old events. If the first retained sequence is 126 and a device needs 121, require a fresh encrypted file from a device known to cover the gap. Pull before publishing; condition free appends on the expected stream head so a stale writer cannot evict unseen changes. If no device or saved baseline covers the missing history, report incomplete recovery. Never present the surviving suffix as a complete ledger. A recovery key cannot recreate missing bytes.

Ordinary CSV and database backups remain separate. Restoring an old export into a synced space must not silently rewind the cursor or broadcast deletions. In v1, restore into an isolated local ledger and offer an explicit new space after export and confirmation. A sync snapshot is the only resumable baseline.

## Encryption, enrollment and removal

Assume the operator can see, retain, replay or withhold traffic. Trust authorized devices with the entire private space. The service can enforce access and storage quotas without receiving plaintext financial records or decryption keys.

- **Content:** use a reviewed library for authenticated symmetric encryption, for example libsodium XChaCha20-Poly1305 with a fresh random nonce per encryption. Authenticate the clear envelope as associated data. Use separate event and snapshot keys per epoch. Sign envelopes and manifests with device signing keys so clients can verify authors against an owner-authorized device list. A shared symmetric key alone cannot identify a writer.
- **Pairing:** the new device generates its own keys. An existing device verifies it through a short-lived QR invitation and user-confirmed pairing using an established authenticated exchange. Transfer wrapped space keys over that channel. Pin the space identity; the host cannot silently add a reader. Store device secrets in platform secure storage, never in normal exports or logs.
- **Recovery:** generate a high-entropy offline recovery key. The kit identifies the space and anchors its ownership identity. Keep the recovery-encrypted key bundle with the snapshot or in a separately saved file. Test recovery on a fresh install. Service login alone cannot decrypt the ledger; losing all trusted devices and the kit loses access to encrypted copies.
- **Removal:** revoke service access, authorize a new membership epoch, rotate content keys and publish a new encrypted baseline for remaining devices. Establish a cutover point and reject old-epoch uploads after it. Remaining trusted devices must rejoin and reconcile offline work before republishing under new keys. Removing a device cannot erase data it already saw. Replace recovery material if exposed.
- **Limits:** the host still sees pseudonymous space/device references, message sizes, timing, IP addresses and any billing identity. Use TLS, minimize logs and publish retention rules. Signatures detect tampering, not suppression or a host showing different histories to different clients. Persist known checkpoints to detect regressions; full protection against a malicious host forking history is outside v1.

Specify pairing, signed membership changes, recovery and key rotation in a separate reviewed protocol before handling real financial data. Sync encryption does not encrypt the existing local SQLite file or ordinary exports.

## Service tiers and economics

Assume **20 changes/day at 2 KiB per sealed event** for illustration, not measured usage. Three to ten events cover roughly 4–12 hours at that average; 100–1,000 cover 5–50 days. At 2 KiB each, 2 GiB holds about a million events before overhead. At 200 changes/day and 8 KiB each, the same space lasts about 3.6 years. Imports are bursty. Neither estimate includes snapshots, replication, indexes or network costs.

| Offering | Proposed user promise | Initial sizing hypothesis |
|---|---|---|
| Free relay | Recent changes between active devices; manual encrypted snapshot for pairing and gaps. | Rolling 7 days or 4 MiB, whichever fills first. No hosted baseline. |
| Standard | Automatic setup and catch-up from the latest encrypted snapshot plus tail. | One current recovery chain; target a checkpoint weekly or at 8 MiB of changes, with a protected tail cap of 32 MiB and a separate snapshot allowance. |
| Extended | Standard recovery plus retained historical restore points. | Trial 2–3 GiB per space for protected current data and older restore points. Show actual usage and expiry. Never advertise “forever”. |
| Self-hosted | Same protocol, operator-selected storage and availability. | Provide a minimal deployment, storage limits and a tested restore procedure. |

Historical restore points need their own complete recovery chains or standalone snapshots, plus access to the corresponding keys. A downgrade must offer export and disclose expiry before removing history. Measure encrypted event and snapshot sizes, offline intervals, burst imports, storage per idle stream, bandwidth and support cost with synthetic workloads and opt-in trials before setting prices. Do not collect transaction contents for sizing.

### Server ownership and commercial hosting

If the maintainers pursue paid hosting, the repository boundary will be:

- **This repository (MIT):** Flutter app, client-side encryption, conflict resolution, snapshot creation and the public sync protocol. Users can choose a compatible host.
- **Separate server repository (different license):** Sossoldi's sync gateway, device registry, JetStream provisioning, snapshot storage API, quota enforcement and billing integration. The license will permit free self-hosting and reserve the right to sell hosting using this server code to the project maintainers.

Choose the server license and define the rights holder, contribution terms and scope of commercial hosting **before publishing server code or accepting contributions**. A commercial hosting restriction makes the server source-available rather than open source. It applies to the official server implementation only. It cannot restrict code already released under MIT, change NATS's license or prevent a third party from independently implementing the public protocol and charging for hosting.

## Future household and selective sharing

Keep the destination separate from the financial record. A later sharing rule can project a private expense into several spaces. For example, a $900 payment from a private account could appear in full in a partner space and as a $450 rent obligation in a housemate space. The latter receives no private balance, bank identifier, note or unrelated history.

Each destination gets independent keys, membership, permissions, record aliases, snapshots, outbox delivery status and cursor. Filter **before encryption on the owner's device**. Never give a housemate the private key and rely on a subject filter. Keep a private source-to-destination map so corrections and withdrawals reach the right copies without double-counting or forwarding them in loops. Revoking future access cannot retract a downloaded copy.

Start with owner-published, read-only projections. Shared editing needs explicit ownership, write authorization, transfer redaction and conflict rules; do not infer permission to change a private transaction from permission to edit a shared copy.

## Repository changes and rollout

| Existing code | Required change |
|---|---|
| `lib/services/database/migrations/` and `lib/model/base_entity.dart` | Add versioned sync tables and stable identity mapping. Existing integer IDs and nullable timestamps are not replication versions. Migration 0007 only adds `deletedAt` to accounts and categories. |
| `lib/services/database/repositories/` | Share a transactional write path across inserts, edits, hard deletes, cascades and reordering. Accept a SQLite transaction executor so nested calls do not independently commit. Audit writes outside repositories too. |
| `lib/main.dart` and `recurring_transactions_repository.dart` | Startup runs `dailyCheck` on each device. Make occurrence creation and local bookkeeping atomic and test independent offline generation. |
| `lib/services/database/sossoldi_database.dart` and `lib/services/backup/backup_service.dart` | Both enumerate tables. Explicitly exclude sync internals from normal export **and** import/replace paths before adding the tables. Test old backups. Use a separate allowlisted sync codec. |
| `lib/services/banking/lifecycle/banking_backup_policy.dart` | Use a stricter sync allowlist. Replicate ordinary ledger fields, not bank connections, consent, provider IDs, IBANs, identification hashes, credentials or device-local sync markers. |
| `lib/providers/`, `lib/pages/settings/`, `lib/l10n/` | Add localized pairing, status, conflict review, recovery and disable controls. Refresh affected providers only after committed changes. Keep preferences, authentication, notifications and cached charts local. |

### Delivery gates

1. **Prove convergence locally.** Run two isolated SQLite databases with a simulated transport. Shuffle and duplicate coffee events, exercise clock rollback and concurrent deletion, and compare stable records, conflict heads, balances and budget totals. Crash before/after commit and after publish but before acknowledgment. Verify no echo events.
2. **Prove financial behavior.** Generate the same rent on both devices, edit one occurrence and replay the other. Test missing parents, transfers, account deletion, competing main accounts, and legacy export/restore. Require one correct balance on both devices.
3. **Prove recovery with real JetStream.** Pair from sequence zero, lose a reply beyond the deduplication window, expire the free buffer, interrupt snapshot upload, race two checkpoints and fill the paid quota. Restore with pending offline edits. Compare against uninterrupted replay. Reject gaps, wrong keys, altered manifests and unsupported schemas without modifying the live ledger.
4. **Pilot self-hosting, then managed hosting.** Validate the reviewed key lifecycle, removal of a lost device, recovery with only the kit and retained data, isolation between spaces, mobile resume and desktop operation. Measure resource costs and test cancellation/export before committing to paid tiers.

**First milestone:** two devices, one coffee, one recurring payment and one forced history gap. If those converge and recover without silent loss, the team has evidence for investing in the hosted service.
