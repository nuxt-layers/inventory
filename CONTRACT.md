# Inventory public contract — Booking-facing target facet

| Status | Value |
|---|---|
| Version | 1.0.0-target (proposed) |
| Scope | Only the approved Inventory interfaces consumed by Booking |
| Implementation / release / verification | Not established; this is a target proposal, not an accepted operational dependency |

The approved [conceptual record](https://github.com/nuxt-layers/architecture/blob/de36c73ea30f89d5e925d991cdfc10e8079408be/docs/capabilities/inventory/capability-record.md) governs all other owner functionality. This is a bounded owner-side reconciliation, not the complete contract of unrelated owner operations. Proposed TypeScript signatures specify the directly composed server facet; no new browser routes or private imports. The owner provides the compatible service from its composition; the host selects the provider and verified scoped authority. No caller may substitute a body assertion for trusted request context. Target package: `@nuxt-layers/inventory`.

## Common boundary

```ts
type ID = string
type Instant = string // canonical UTC
type Scope = { installationId: ID; tenantId: ID; ownerGroupId: ID }
type Ref = { owner: string; type: string; id: ID; scope: Scope; revision?: string }
type Context = { scope: Scope; actor: Ref; purpose: string; correlationId?: ID; deadline: Instant }
type Interval = { start: Instant; end: Instant }
type QueryResult<T> = { status: 'verified'; value: T; observedAt: Instant; validUntil: Instant; revision: string }
  | { status: 'refused'|'unknown'|'unavailable'; code: string }
type CommandResult<T> = { status: 'committed'; value: T; receipt: Ref; revision: string }
  | { status: 'rejected'; code: string }
  | { status: 'pending'|'unknown'; operation: Ref; code?: string }
type Command = { operationKey: string; expectedRevision?: string; evidence: readonly Ref[] }
```

These are local public projection shapes, not new shared runtime dependencies. Adapters map the provider's source-owned result and vocabulary losslessly; no positive projection from a partial, unauthorised, stale, contradictory or pending result. Request context is established from server authority, verified for exact installation, tenant, group, target, purpose and operation; no cross-scope disclosure by identifier. Caller deadline is a bounded upper limit, never evidence of cancellation. Source revisions are opaque. Reads are side-effect-free except required accountable observation; verify currentness on each consequential invocation. Commands bind operation key (1–128 ASCII characters), scope, actor, immutable content and target revision; where existing target is mutated, expectedRevision mandatory. Same key/content reconciles under current authority, changed content conflicts; unknown effect is reconciled by exact stable operation identity, never blind new mutation. Existing commitments survive provider failure and remain recoverable. No owner-specific rules are implemented in the host or Booking. Independent substitutes must enforce these conditions and refusal/unknown/expiry paths in test-only composition; production activation requires accepted compatibility and real-provider evidence.

## Stock reservation facet

```ts
type Line = { profile: Ref; quantity: string; unit: string; use: string; selection?: Ref }
type StockReservation = { ref: Ref; obligation: Ref; lines: readonly Line[]; expiresAt: Instant; status: string; allocated: readonly Line[]; remaining: readonly Line[] }
interface BookingInventoryFacet {
  reserve(c: Context, input: { obligation: Ref; lines: readonly Line[]; expiresAt: Instant; partial: boolean; command: Command }): Promise<CommandResult<StockReservation>>
  getReservation(c: Context, input: { id: ID }): Promise<QueryResult<StockReservation>>
  amendReservation(c: Context, input: { id: ID; lines: readonly Line[]; command: Command }): Promise<CommandResult<StockReservation>>
  releaseReservation(c: Context, input: { id: ID; lines: readonly Line[]; command: Command }): Promise<CommandResult<StockReservation>>
  consumeReservation(c: Context, input: { id: ID; lines: readonly Line[]; command: Command }): Promise<CommandResult<StockReservation>>
}
```

reserve/reserve-read/issue as applicable; exact positive decimal quantity and compatible owner unit, no float conversion. Inventory owns stock positions, allocation, remaining, expiry, restrictions and movement; Booking requests complete reservation (partial false unless explicitly approved configured behavior) and requires receipt for actual lines/quantity/expiry. Confirming Booking does not imply stock consumption; consume only where actual source fulfilment and owner evidence require it. Amend/release against expected revision, no invented movement, compensate through source. On timeout read existing operation and reservation; no duplicate stock allocation, expired/blocked or partial insufficient claim cannot confirm. Verify concurrent reservation, expiry, duplicate request, partial and compensation.
