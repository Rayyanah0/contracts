# Event Reference

This document specifies the on-chain events emitted by both contracts.
Events follow the Soroban two-topic convention: `(category, action)`.

> **Status:** each entry below carries its own status line. Most events are now
> implemented; the remaining `🔲 planned` entries define the topic and data
> shapes that implementors MUST follow when the corresponding function is wired
> up to emit. The per-entry status line is authoritative — this table is
> audited against the contract source (see issue #110 for the automated check).

### Event schema versioning (#400)

Event payloads have changed shape between releases with no version marker
(see #367, #250), which leaves a long-lived indexer unable to tell whether a
historical event and a current event with the same topics decode with the
same code.

Going forward, any event whose data shape may need to grow or change carries
`version: u32` as the first element of its data tuple (not an extra topic,
so existing subscriptions filtering on `(category, action)` topics keep
working unchanged). `EVENT_SCHEMA_VERSION` in
`contracts/alert-registry/src/lib.rs` is the current version written by this
contract; it is bumped whenever a versioned event's data shape changes, and
the affected event's entry below is updated with the new shape per version.

An indexer should read the leading `u32` of a versioned event's data before
decoding the rest, and keep a decoder per version it has ever seen on chain
rather than assuming the current shape. Events not yet marked `(versioned)`
below predate this policy and do not carry the marker; they may be migrated
to it as their shapes change.

`admin.limit`, `admin.timelock` and `admin.watchreg` were migrated to the
versioned scheme in #604, which also added the previous value (`old`) to each
payload alongside the new one. Their v1 shapes (unversioned, new value only)
remain documented so indexers can decode historical events.

---

## AlertRegistry

### `alert.register` (versioned)

Emitted when a new alert is successfully registered.

| Field | Value |
|---|---|
| Topic 0 | `Symbol("alert")` |
| Topic 1 | `Symbol("register")` |
| Data (v1) | `(version: u32, id: u64, owner: Address, target_contract: Address)` |
| Data (v2) | `(version: u32, id: u64, owner: Address, target_contract: Address, label: String, webhook_hash: BytesN<32>, rules: Vec<String>)` |

`version` is `2` (`EVENT_SCHEMA_VERSION`) for every alert registered by the
current contract code. v2 adds `label`, `webhook_hash` and `rules` (#402) so
an indexer can populate its view of a newly-registered alert from this event
alone, instead of making a follow-up `get_alert` simulation that also fails
in gated mode unless the indexer is itself a registered watcher. There is no
v0 — this event has carried the version marker since it was introduced.

**Status:** ✅ implemented (`register_alert`)

---

### `alert.update`

Emitted when an alert's rules are changed via `update_alert`. Note that
`set_alert_active` emits `alert.active` instead — indexers can subscribe to
`alert.update` to detect rule changes only, and to `alert.active` to detect
activation toggles without needing to re-fetch the alert.
Emitted when an alert's rules or active flag are changed via `update_alert`.

| Field | Value |
|---|---|
| Topic 0 | `Symbol("alert")` |
| Topic 1 | `Symbol("update")` |
| Data | `(id: u64, owner: Address, active: bool)` |

**Status:** ✅ implemented (`update_alert`)

> A pure activation toggle through `set_alert_active` does **not** emit this
> topic — it emits [`alert.act_set`](#alertact_set) instead, so an indexer can
> tell a rules rewrite from a toggle without re-fetching the alert.

---

### `alert.act_set`

Emitted when only an alert's `active` flag is flipped via `set_alert_active`;
the rules are unchanged.

| Field | Value |
|---|---|
| Topic 0 | `Symbol("alert")` |
| Topic 1 | `Symbol("act_set")` |
| Data | `(id: u64, owner: Address, active: bool)` |

**Status:** ✅ implemented (`set_alert_active`)

---

### `alert.active`

Emitted when an alert's active flag is toggled via `set_alert_active`. The
rules are unchanged — only the `active` flag flips.

| Field | Value |
|---|---|
| Topic 0 | `Symbol("alert")` |
| Topic 1 | `Symbol("active")` |
| Data | `(id: u64, owner: Address, active: bool)` |

**Status:** ✅ implemented (`set_alert_active`)

---

### `alert.webhook`

Emitted when an alert's webhook hash is rotated.

| Field | Value |
|---|---|
| Topic 0 | `Symbol("alert")` |
| Topic 1 | `Symbol("webhook")` |
| Data | `(id: u64, caller: Address)` |

> The new hash is intentionally omitted from the event data — it is already
> stored on-chain and can be read via `get_alert`.  Omitting it keeps the
> event payload small and avoids redundancy.

**Status:** ✅ implemented (`update_webhook`)

---

### `alert.wh_prop`

Emitted when a webhook rotation is staged via `propose_webhook`. The live
`webhook_hash` is unchanged at this point.

| Field | Value |
|---|---|
| Topic 0 | `Symbol("alert")` |
| Topic 1 | `Symbol("wh_prop")` |
| Data | `(id: u64, caller: Address)` |

**Status:** ✅ implemented (`propose_webhook`)

---

### `alert.wh_conf`

Emitted when a staged webhook hash is promoted to the live one via
`confirm_webhook`.

| Field | Value |
|---|---|
| Topic 0 | `Symbol("alert")` |
| Topic 1 | `Symbol("wh_conf")` |
| Data | `(id: u64, caller: Address)` |

**Status:** ✅ implemented (`confirm_webhook`)

---

### `alert.wh_cancel`

Emitted when a staged webhook rotation is withdrawn via
`cancel_webhook_proposal`, without being confirmed. The live `webhook_hash` is
unchanged.

| Field | Value |
|---|---|
| Topic 0 | `Symbol("alert")` |
| Topic 1 | `Symbol("wh_cancel")` |
| Data | `(id: u64, caller: Address)` |

**Status:** ✅ implemented (`cancel_webhook_proposal`)

---

### `alert.remove`

Emitted when an alert is removed by its owner or by an admin.

| Field | Value |
|---|---|
| Topic 0 | `Symbol("alert")` |
| Topic 1 | `Symbol("remove")` |
| Data | `(id: u64, caller: Address)` |

**Status:** ✅ implemented (`remove_alert`, `remove_alert_by_admin`)

---

### `alert.rm_all`

Emitted by `remove_all_alerts` when at least one index entry is processed in
the pass. Each call removes up to a bounded number of the caller's alerts, so
a caller with more alerts needs repeated calls. The event is emitted once per
call, not once per removed alert.

| Field | Value |
|---|---|
| Topic 0 | `Symbol("alert")` |
| Topic 1 | `Symbol("rm_all")` |
| Data | `(caller: Address, count: u32)` |

> `count` is the number of entries processed in this pass, including dangling
> IDs whose records had already expired. It is not necessarily the number of
> alerts that were removed.

**Status:** ✅ implemented (`remove_all_alerts`)

---

### `alert.bump`

Emitted when an alert's TTL is extended via `bump_alert`.

| Field | Value |
|---|---|
| Topic 0 | `Symbol("alert")` |
| Topic 1 | `Symbol("bump")` |
| Data | `(id: u64, ttl: u32)` |

> `ttl` is the **effective** TTL after clamping to `MAX_TTL` (535 680 ledgers
> ≈ 31 days).  Off-chain indexers can use this event to track renewal activity
> and predict when alerts will next expire.

**Status:** ✅ implemented (`bump_alert`)

---

### `alert.label`

Emitted when an alert's label is renamed via `update_label`.

| Field | Value |
|---|---|
| Topic 0 | `Symbol("alert")` |
| Topic 1 | `Symbol("label")` |
| Data | `(id: u64, caller: Address)` |

**Status:** ✅ implemented (`update_label`)

---

### `alert.retarget`

Emitted when an alert's watched contract is changed via `update_target_contract`.

| Field | Value |
|---|---|
| Topic 0 | `Symbol("alert")` |
| Topic 1 | `Symbol("retarget")` |
| Data | `(id: u64, old_target: Address, new_target: Address)` |

**Status:** ✅ implemented (`update_target_contract`)

---

### `alert.admin_on`

Emitted when an admin lifts a suspension with `unlock_alert_by_admin`, allowing the owner to reactivate the alert.

| Field | Value |
|---|---|
| Topic 0 | `Symbol("alert")` |
| Topic 1 | `Symbol("admin_on")` |
| Data | `(id: u64, admin: Address)` |

**Status:** ✅ implemented (`unlock_alert_by_admin`)

---

### `alert.admin_off`

Emitted when an admin suspends an alert with `deactivate_alert_by_admin`. The
alert is deactivated and marked as admin-suspended, so the owner cannot
reactivate it until an admin lifts the suspension.

| Field | Value |
|---|---|
| Topic 0 | `Symbol("alert")` |
| Topic 1 | `Symbol("admin_off")` |
| Data | `(id: u64, admin: Address)` |

**Status:** ✅ implemented (`deactivate_alert_by_admin`)

---

### `alert.pruned`

Emitted when dangling IDs of expired alerts are removed from an owner's index, by `prune_expired_alerts` or by `register_alert` when the owner is at the per-owner limit.

| Field | Value |
|---|---|
| Topic 0 | `Symbol("alert")` |
| Topic 1 | `Symbol("pruned")` |
| Data | `(owner: Address, count: u32, ids: Vec<u64>)` |

`ids` lists the pruned alert IDs, at most `MAX_PRUNE_PER_CALL` (50) per pass.

**Expiry vs. removal.** `alert.remove` means an owner or admin removed the alert, and a `RemovedAlert` tombstone is written for sync clients. `alert.pruned` means the alert's record already expired from storage on its own; no tombstone exists, so indexers and sync clients must treat every ID in `ids` as gone and purge it locally.

**Status:** ✅ implemented (`prune_expired_alerts`)

---

### `alert.xfer_prop`

Emitted when an owner proposes transferring an alert. Ownership is unchanged until the recipient accepts.

| Field | Value |
|---|---|
| Topic 0 | `Symbol("alert")` |
| Topic 1 | `Symbol("xfer_prop")` |
| Data | `(id: u64, owner: Address, new_owner: Address, expires_at_ledger: u32)` |

**Status:** ✅ implemented (`propose_alert_transfer`)

---

### `alert.transfer`

Emitted when the recipient accepts a transfer and becomes the alert's owner.

| Field | Value |
|---|---|
| Topic 0 | `Symbol("alert")` |
| Topic 1 | `Symbol("transfer")` |
| Data | `(version: u32, id: u64, old_owner: Address, new_owner: Address, tags_cleared: u32, snooze_cleared: bool, expiry_cleared: bool, pending_webhook_cleared: bool)` |

**Status:** ✅ implemented (`accept_alert_transfer`; previously the single-step `transfer_alert_ownership`)

---

### `alert.xfer_rej`

Emitted when a pending transfer is rejected by the recipient. Ownership is unchanged.

| Field | Value |
|---|---|
| Topic 0 | `Symbol("alert")` |
| Topic 1 | `Symbol("xfer_rej")` |
| Data | `(id: u64, new_owner: Address)` |

**Status:** ✅ implemented (`reject_alert_transfer`)

---

### `alert.xfer_can`

Emitted when the owner cancels a pending transfer. Ownership is unchanged.

| Field | Value |
|---|---|
| Topic 0 | `Symbol("alert")` |
| Topic 1 | `Symbol("xfer_can")` |
| Data | `(id: u64, owner: Address)` |

**Status:** ✅ implemented (`cancel_alert_transfer`)

---

### `alert.bulk_off`

Emitted once per call to `deactivate_all_alerts` when at least one of the
caller's alerts was deactivated. Carries the total affected count rather than
one event per alert, keeping the bulk operation's footprint constant.

| Field | Value |
|---|---|
| Topic 0 | `Symbol("alert")` |
| Topic 1 | `Symbol("bulk_off")` |
| Data | `(caller: Address, count: u32)` |

> No event is emitted if `count` is `0` (e.g. the caller has no active alerts,
> or the contract is paused).

**Status:** ✅ implemented (`deactivate_all_alerts`)

---

### `alert.renew`

Emitted when an alert's TTL is renewed via `renew_alert_ttl`.

| Field | Value |
|---|---|
| Topic 0 | `Symbol("alert")` |
| Topic 1 | `Symbol("renew")` |
| Data | `(id: u64, caller: Address, ttl: u32)` |

> `caller` is the address that paid for the renewal (the owner or an
> authorised renewer), and `ttl` is the effective TTL after clamping to
> `MAX_TTL`.

**Status:** ✅ implemented (`renew_alert_ttl`)

---

### `alert.snooze`

Emitted when an alert is snoozed via `snooze_alert`, suppressing notifications
until the snooze period elapses.

| Field | Value |
|---|---|
| Topic 0 | `Symbol("alert")` |
| Topic 1 | `Symbol("snooze")` |
| Data | `(id: u64, caller: Address, until_ledger: u32)` |

> `caller` is the address that requested the snooze, and `until_ledger` is the
> ledger sequence at which the alert resumes notifying. Indexers can use this
> to suppress notifications locally without re-fetching the alert.

**Status:** ✅ implemented (`snooze_alert`)

---

### `alert.tags`

Emitted when an alert's tags are replaced via `set_alert_tags`.

| Field | Value |
|---|---|
| Topic 0 | `Symbol("alert")` |
| Topic 1 | `Symbol("tags")` |
| Data | `(id: u64, caller: Address, tags: Vec<String>)` |

> `caller` is the address that changed the tags. The full new tag list is
> carried so an indexer can update its view without a follow-up `get_alert`.

**Status:** ✅ implemented (`set_alert_tags`)

---

### `alert.rm_all`

Emitted once per call to `remove_all_alerts` when at least one of the caller's
alerts was removed. Carries the total affected count rather than one event per
alert, keeping the bulk operation's footprint constant.

| Field | Value |
|---|---|
| Topic 0 | `Symbol("alert")` |
| Topic 1 | `Symbol("rm_all")` |
| Data | `(caller: Address, count: u32)` |

> No event is emitted if `count` is `0` (e.g. the caller has no alerts).

**Status:** ✅ implemented (`remove_all_alerts`)

---

### `alert.expiry`

Emitted when an alert's expiry ledger is set or changed via `set_alert_expiry`.

| Field | Value |
|---|---|
| Topic 0 | `Symbol("alert")` |
| Topic 1 | `Symbol("expiry")` |
| Data | `(id: u64, caller: Address, expires_at_ledger: u32)` |

> `expires_at_ledger` is the ledger sequence at or after which the alert is
> considered expired. Indexers can use this event to schedule local purges
> instead of polling `get_alert`.

**Status:** ✅ implemented (`set_alert_expiry`)

---

### `schema.migrate`

Emitted when the contract's storage schema is migrated to a new version via
`schema_migrate`.

| Field | Value |
|---|---|
| Topic 0 | `Symbol("schema")` |
| Topic 1 | `Symbol("migrate")` |
| Data | `(caller: Address, from_version: u32, to_version: u32)` |

> `caller` is the admin that triggered the migration. Indexers should treat a
> change in `to_version` as a signal that stored records may have been
> rewritten and re-read any cached state.

**Status:** ✅ implemented (`schema_migrate`)

---

### `admin.init`

Emitted when the admin role is first initialised.

| Field | Value |
|---|---|
| Topic 0 | `Symbol("admin")` |
| Topic 1 | `Symbol("init")` |
| Data | `(admin: Address,)` |

**Status:** ✅ implemented (`initialize`)

---

### `admin.transfer`

Emitted when the admin role is transferred to a new address, including after
the proposed admin accepts the transfer.
Emitted when the admin role is transferred to a new address, by either
`transfer_admin` or `accept_admin_transfer`. Both paths use the same payload
shape.

| Field | Value |
|---|---|
| Topic 0 | `Symbol("admin")` |
| Topic 1 | `Symbol("transfer")` |
| Data | `(old_admin: Address, new_admin: Address)` |

**Status:** ✅ implemented (`transfer_admin`, `accept_admin_transfer`)

---

### `admin.limit` (versioned)

Emitted when an alert limit is changed.

| Field | Value |
|---|---|
| Topic 0 | `Symbol("admin")` |
| Topic 1 | `Symbol("limit")` |
| Data (v1) | `(admin: Address, kind: Symbol("owner") \| Symbol("contract") \| Symbol("global"), limit: u32)` |
| Data (v2) | `(version: u32, admin: Address, kind: Symbol("owner") \| Symbol("contract") \| Symbol("global"), old: u32, new: u32)` |

The `kind` value identifies whether the per-owner, per-contract, or global
limit was changed. v2 (#604) adds the version marker and carries both the
previous (`old`) and the new (`new`) limit, so an auditor can reconstruct the
change without replaying every earlier event. `version` is `2`
(`EVENT_SCHEMA_VERSION`) for every limit change emitted by the current
contract code.

**Status:** ✅ implemented (`set_per_owner_alert_limit`,
`set_per_contract_alert_limit`, `set_global_alert_limit`)

---

### `admin.watchreg` (versioned)

Emitted when watcher-gating is enabled or disabled. A `None` registry means
gating was disabled.

| Field | Value |
|---|---|
| Topic 0 | `Symbol("admin")` |
| Topic 1 | `Symbol("watchreg")` |
| Data (v1) | `(admin: Address, watcher_registry: Option<Address>)` |
| Data (v2) | `(version: u32, admin: Address, old: Option<Address>, new: Option<Address>)` |

v2 (#604) adds the version marker and carries both the previous (`old`) and
the new (`new`) watcher registry, so an auditor can reconstruct the change
without replaying every earlier event. `version` is `2`
(`EVENT_SCHEMA_VERSION`) for every watcher-registry change emitted by the
current contract code.

**Status:** ✅ implemented (`set_watcher_registry`, `clear_watcher_registry`)

---

### `admin.upgrade`

Emitted after the registry WASM is replaced.

| Field | Value |
|---|---|
| Topic 0 | `Symbol("admin")` |
| Topic 1 | `Symbol("upgrade")` |
| Data | `(admin: Address, new_wasm_hash: BytesN<32>)` |

**Status:** ✅ implemented (`upgrade`)

---

### `admin.propose`

Emitted when an admin proposes transferring the admin role via
`propose_admin_transfer`. The transfer takes effect only once the proposed
address calls `accept_admin_transfer`.

| Field | Value |
|---|---|
| Topic 0 | `Symbol("admin")` |
| Topic 1 | `Symbol("propose")` |
| Data | `(admin: Address, new_admin: Address)` |

**Status:** ✅ implemented (`propose_admin_transfer`)

---

### `admin.cancel`

Emitted when a pending admin transfer is withdrawn via `cancel_admin_transfer`.
The current admin is unchanged.

| Field | Value |
|---|---|
| Topic 0 | `Symbol("admin")` |
| Topic 1 | `Symbol("cancel")` |
| Data | `(admin: Address,)` |
| Data | `(admin: Address,)` (a one-element tuple) |

**Status:** ✅ implemented (`cancel_admin_transfer`)

---

### `admin.guardian`

Emitted when the guardian role is set or cleared via `set_guardian`. A `None`
guardian means the role is unassigned.

| Field | Value |
|---|---|
| Topic 0 | `Symbol("admin")` |
| Topic 1 | `Symbol("guardian")` |
| Data | `(admin: Address, guardian: Option<Address>)` |

> The guardian is a pause-only role: it may call `pause` but never `unpause`,
> and cannot upgrade the contract or change limits. Assign it to on-call
> operators or monitoring bots that need to trip the circuit-breaker without
> holding full admin authority.

**Status:** ✅ implemented (`set_guardian`)

---

### `admin.pause`

Emitted when an admin — or the guardian — pauses the registry with `pause`.
Mutating calls are rejected until `admin.unpause` is emitted.

| Field | Value |
|---|---|
| Topic 0 | `Symbol("admin")` |
| Topic 1 | `Symbol("pause")` |
| Data | `(admin: Address,)` |

> The `admin` field carries the caller, which may be either the admin or the
> guardian (see [`admin.guardian`](#adminguardian)). Only the admin can
> `unpause`.

**Status:** ✅ implemented (`pause`)

---

### `admin.unpause`

Emitted when an admin resumes normal operation with `unpause`.

| Field | Value |
|---|---|
| Topic 0 | `Symbol("admin")` |
| Topic 1 | `Symbol("unpause")` |
| Data | `(admin: Address,)` |

**Status:** ✅ implemented (`unpause`)

---

## WatcherRegistry

### `watcher.register`

Emitted when a new watcher address is authorised.

| Field | Value |
|---|---|
| Topic 0 | `Symbol("watcher")` |
| Topic 1 | `Symbol("register")` |
| Data | `(watcher: Address,)` |

**Status:** ✅ implemented (`register_watcher`)

---

### `watcher.remove`

Emitted when a watcher address is de-authorised.

| Field | Value |
|---|---|
| Topic 0 | `Symbol("watcher")` |
| Topic 1 | `Symbol("remove")` |
| Data | `(watcher: Address,)` |

**Status:** ✅ implemented (`remove_watcher`, `clear_all_watchers`)

> Dependent systems (e.g. `AlertRegistry` watcher-gating, off-chain trust
> stores) **must** subscribe to this event to revoke trust immediately when a
> watcher is deauthorized.  The event is only emitted when the watcher was
> actually present in the registry — removing an unregistered address is a
> silent no-op.

> **Bulk clearing.** `clear_all_watchers` (and the timelocked
> `AdminAction::ClearAllWatchers`) deauthorizes every watcher *except* a
> caller-supplied kept set, emitting one `watcher.remove` per revoked address.
> The kept set is never revoked, so the operation can succeed even while
> `MIN_WATCHERS` watchers remain registered. Passing an empty kept set is
> rejected with `BelowMinWatchers` when it would leave fewer than
> `MIN_WATCHERS` watchers registered.

> **Emitted alongside `watcher.replace`.** `replace_watcher` emits *both* a
> `watcher.remove` for `old_watcher` and a `watcher.replace` carrying the same
> `old_watcher`. A listener that reacts to both event types will see the old
> watcher's revocation twice — see
> [`watcher.replace`](#watcherreplace) for how to de-duplicate.

---

### `watcher.info`

Emitted when a watcher's metadata (e.g. its endpoint or description) is
updated via `set_watcher_info`.

| Field | Value |
|---|---|
| Topic 0 | `Symbol("watcher")` |
| Topic 1 | `Symbol("info")` |
| Data | `(watcher: Address, caller: Address)` |

> The new metadata is intentionally omitted from the event data — it is
> already stored on-chain and can be read via `get_watcher_info`. Omitting it
> keeps the payload small.

**Status:** ✅ implemented (`set_watcher_info`)

---

### `watcher.scope`

Emitted when a watcher's authorised scope is changed via `set_watcher_scope`.

| Field | Value |
|---|---|
| Topic 0 | `Symbol("watcher")` |
| Topic 1 | `Symbol("scope")` |
| Data | `(watcher: Address, caller: Address, scope: Vec<Address>)` |

> `scope` is the full new set of contracts the watcher is authorised to
> monitor. An empty vector means the watcher is unscoped (authorised for all
> contracts). Indexers gating on watcher trust should re-evaluate the watcher
> against this list.

**Status:** ✅ implemented (`set_watcher_scope`)

---

### `watcher.replace`

Emitted when an existing watcher address is atomically replaced with a new watcher address.

| Field | Value |
|---|---|
| Topic 0 | `Symbol("watcher")` |
| Topic 1 | `Symbol("replace")` |
| Data | `(old_watcher: Address, new_watcher: Address, scope: WatcherScope)` |

> A self-replace (`old_watcher == new_watcher`) is a no-op: the address stays
> authorized throughout, so neither `watcher.replace` nor `watcher.remove` is
> emitted.

> **Metadata and scope are carried over.** `replace_watcher` is the key-rotation
> path: the new address inherits the old watcher's `WatcherInfo` (metadata) and
> `WatcherScope` (authorization scope) unchanged. The new address is **not**
> unscoped — it is authorized for exactly the same targets as the old one. The
> carried-over `scope` is included in the event data so indexers can update
> their view of the replacement without a follow-up `get_watcher` call.

**Status:** ✅ implemented (`replace_watcher`)

#### Dual-event behaviour

A single `replace_watcher` call emits **two** events, in this order:

1. `watcher.remove` with data `old_watcher`
2. `watcher.replace` with data `(old_watcher, new_watcher)`

Both events revoke trust for the **same** `old_watcher`. An indexer that
tracks revocations from the `watcher.remove` topic *and* separately reacts to
`watcher.replace` will therefore process the old watcher's revocation twice
for one on-chain action. De-duplicate on `(ledger sequence, contract id,
revoked address)` — every event from the same transaction shares a ledger
sequence, so the two signals collapse to one.

```ts
// Pseudocode: fold both event types into a single revocation set.
const revoked = new Set<string>();

function key(ledgerSeq: number, contractId: string, addr: string): string {
  return `${ledgerSeq}:${contractId}:${addr}`;
}

for (const ev of events) {
  const [topic0, topic1] = ev.topics;
  if (topic0 !== "watcher") continue;

  if (topic1 === "remove") {
    const [addr] = ev.data as [string]; // old/removed watcher
    revoked.add(key(ev.ledgerSeq, ev.contractId, addr));
  } else if (topic1 === "replace") {
    const [oldWatcher, newWatcher] = ev.data as [string, string];
    // `oldWatcher` may already be in `revoked` from the paired
    // `watcher.remove` above — Set membership makes this idempotent.
    revoked.add(key(ev.ledgerSeq, ev.contractId, oldWatcher));
    authorize(newWatcher); // grant trust to the replacement
  }
}
// `revoked` now holds one entry per revoked watcher, not two.
```

If you only need revocations, subscribing to `watcher.remove` alone is
sufficient — `replace_watcher` always emits it. Subscribe to
`watcher.replace` as well only when you also need the `new_watcher` half of
the rotation.

---

### `watcher.info`

Emitted when a watcher's metadata (`WatcherInfo`) is set or cleared via
`set_watcher_info`.

| Field | Value |
|---|---|
| Topic 0 | `Symbol("watcher")` |
| Topic 1 | `Symbol("info")` |
| Data (set) | `(watcher: Address, info: Option<WatcherInfo>)` where `info` is `Some(...)` |
| Data (clear) | `(watcher: Address, info: Option<WatcherInfo>)` where `info` is `None` |

Both shapes use the same topics and the same tuple layout; the only difference
is whether the `Option` is `Some` or `None`. Clearing metadata emits the event
with a `None` payload so indexers can drop stale metadata instead of continuing
to display the previously-set values.

**Status:** ✅ implemented (`set_watcher_info`)

---

### `admin.init`

Emitted when the watcher registry admin is first initialised.

| Field | Value |
|---|---|
| Topic 0 | `Symbol("admin")` |
| Topic 1 | `Symbol("init")` |
| Data | `(admin: Address,)` |

**Status:** ✅ implemented (`initialize`)

---

### `admin.add`

Emitted when a new admin is added to the admin set.

| Field | Value |
|---|---|
| Topic 0 | `Symbol("admin")` |
| Topic 1 | `Symbol("add")` |
| Data | `(caller: Address, new_admin: Address)` |

**Status:** ✅ implemented (`add_admin`)

---

### `admin.remove`

Emitted when an admin is removed from the admin set.

| Field | Value |
|---|---|
| Topic 0 | `Symbol("admin")` |
| Topic 1 | `Symbol("remove")` |
| Data | `(caller: Address, target_admin: Address)` |

**Status:** ✅ implemented (`remove_admin`)

---

### `admin.transfer`

Emitted when the watcher registry admin set is replaced by a new admin.

| Field | Value |
|---|---|
| Topic 0 | `Symbol("admin")` |
| Topic 1 | `Symbol("transfer")` |
| Data | `(old_admins: Vec<Address>, new_admin: Address)` |

The full set of admins being replaced is recorded, including when the transfer
is accepted by the proposed admin.

**Status:** ✅ implemented (`transfer_admin`, `accept_admin_transfer`)

---

### `admin.timelock` (versioned)

Emitted when the timelock delay applied to sensitive admin actions is changed.

| Field | Value |
|---|---|
| Topic 0 | `Symbol("admin")` |
| Topic 1 | `Symbol("timelock")` |
| Data (v1) | `(caller: Address, delay_ledgers: u32)` |
| Data (v2) | `(version: u32, caller: Address, old_delay_ledgers: u32, new_delay_ledgers: u32)` |

v2 (#604) adds the version marker and carries both the previous
(`old_delay_ledgers`) and the new (`new_delay_ledgers`) delay, so an auditor
can reconstruct the change without replaying every earlier event. `version`
is `2` (`EVENT_SCHEMA_VERSION`) for every timelock change emitted by the
current contract code.

**Status:** ✅ implemented (`set_timelock_delay`, `execute_admin_action`)

---

### `admin.upgrade`

Emitted after the watcher registry WASM is replaced, whether the upgrade was
called directly or executed through the timelock.

| Field | Value |
|---|---|
| Topic 0 | `Symbol("admin")` |
| Topic 1 | `Symbol("upgrade")` |
| Data | `(admin: Address, new_wasm_hash: BytesN<32>)` |

**Status:** ✅ implemented (`upgrade`, `execute_admin_action`)

---

### `admin.queue`

Emitted when a sensitive admin action is queued behind the timelock via
`propose_admin_action`. A distinct `queue` action (rather than `propose`) is
used so it does not clash with admin-transfer proposals.

| Field | Value |
|---|---|
| Topic 0 | `Symbol("admin")` |
| Topic 1 | `Symbol("queue")` |
| Data | `(proposer: Address, ready_at: u32, action: AdminAction)` |

`AdminAction` is the queued action enum, e.g. `Upgrade(wasm_hash)` or
`TransferAdmin(addr)`, so co-admins can tell from the event alone what was
queued without calling `get_pending_action`.

**Status:** ✅ implemented (`propose_admin_action`)

> `ready_at` is the ledger sequence at or after which the action may be
> executed. Co-admins should watch this event and cancel anything they did not
> expect before that ledger is reached.

---

### `admin.cancel`

Emitted when a queued admin action is cancelled before execution.

| Field | Value |
|---|---|
| Topic 0 | `Symbol("admin")` |
| Topic 1 | `Symbol("cancel")` |
| Data | `(caller: Address,)` |

**Status:** ✅ implemented (`cancel_admin_action`)

---

### `admin.execute`

Emitted when a queued admin action is executed after its delay has elapsed.
The action's own event (`admin.add`, `admin.transfer`, `watcher.remove`, …) is
emitted alongside it.

| Field | Value |
|---|---|
| Topic 0 | `Symbol("admin")` |
| Topic 1 | `Symbol("execute")` |
| Data | `(caller: Address,)` |

**Status:** ✅ implemented (`execute_admin_action`)

---

### `admin.guardian`

Emitted when the guardian role is set or cleared via `set_guardian`. A `None`
guardian means the role is unassigned.

| Field | Value |
|---|---|
| Topic 0 | `Symbol("admin")` |
| Topic 1 | `Symbol("guardian")` |
| Data | `(admin: Address, guardian: Option<Address>)` |

> The guardian is a pause-only role: it may call `pause` but never `unpause`,
> and cannot upgrade the contract, change limits, or manage watchers. Assign it
> to on-call responders or monitoring bots that need to trip the
> circuit-breaker without holding full admin authority. Mirrors
> [`AlertRegistry`'s `admin.guardian`](#adminguardian).

**Status:** ✅ implemented (`set_guardian`)

---

### `admin.pause`

Emitted when an admin — or the guardian — pauses the registry with `pause`.
Mutating calls are rejected until `admin.unpause` is emitted.

| Field | Value |
|---|---|
| Topic 0 | `Symbol("admin")` |
| Topic 1 | `Symbol("pause")` |
| Data | `(caller: Address,)` |

> The `caller` field carries the address that paused the registry, which may be
> either an admin or the guardian (see
> [`admin.guardian`](#adminguardian-1)). Only an admin can `unpause`.

**Status:** ✅ implemented (`pause`)

---

### `admin.unpause`

Emitted when an admin resumes normal operation with `unpause`.

| Field | Value |
|---|---|
| Topic 0 | `Symbol("admin")` |
| Topic 1 | `Symbol("unpause")` |
| Data | `(caller: Address,)` |

**Status:** ✅ implemented (`unpause`)

---

## Implementation Notes

- All topics use `symbol_short!` macros, which accept strings up to 9 characters.
- Data tuples are XDR-encoded by the Soroban host; keep them small (≤ 3 fields).
- Off-chain indexers should filter by `(topic0, topic1)` pairs, not by contract
  address alone, to support multi-contract deployments.
- When implementing a planned event, add a test that calls
  `env.events().all()` and asserts the emitted topic/data shape matches this
  spec exactly.
