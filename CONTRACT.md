# Inventory public contract

| Item | Definition |
|---|---|
| Artefact | Inventory — Domain capability, service subtype; stateful framework-independent TypeScript core with optional Nuxt HTTP and presentation contribution |
| Package | `@nuxt-layers/inventory` |
| Contract | **1.0.0-target** (compatibility identifier `1`) |
| Status | Target contract only. No implementation, package release, runtime export or verification exists. It is not an accepted operational dependency. |

Inventory keeps the authoritative account of physical stock: identity, quantity, location, custody, commitments and history. Its users are operators, stock controllers, approvers, tenant administrators, auditors and consuming applications.

**Inventory owns** stock accounts, tracking profiles, lots and serials, positions, reservations, movements, transfers, stock transformations and genealogy, holds, tags and handling units, scan observations, counts, reconciliation cases, and title, custody and cost *evidence*.

**Inventory does not own** product definitions, units or design bills of material (Product); production execution (Manufacturing); picking, packing and bin work (Warehouse); shipment and proof of delivery (Logistics); inspection results and quality decisions (Quality); managed equipment (Asset); orders, bookings, baskets, checkout and prices (their owners); valuation and postings (Accounting); legal title or obligations (their parties and authorities); identity, access, policy, procedures and provider credentials (IAM artefacts, Policy, Workflow, Integrations); or infrastructure.

A scan, order, quality decision, transport confirmation or accounting posting is never a stock movement. Terms: **must**, **refuses** and **returns** are mandatory. *Selected* means the host enabled the mode that needs a provider; a selected provider is mandatory for that mode.

## Install

After implementation acceptance, declare `"@nuxt-layers/inventory": "github:nuxt-layers/inventory#master"` and record the resolved commit in the host lockfile. Target output is compiled ESM with TypeScript declarations, without install scripts.

| Export | Holds | Runs in |
|---|---|---|
| `@nuxt-layers/inventory` | `composeInventory`, `InventoryRuntime`, `InventoryService`, `BookingInventoryFacet`, every type below | Server |
| `@nuxt-layers/inventory/contracts` | Types, JSON Schemas, permission, setting, error and event declarations, decimal helpers | Server and browser; no Node, Nuxt or Vue imports |
| `@nuxt-layers/inventory/adapters` | Adapters from published provider contracts to Inventory's ports, and Inventory's source contributions | Server |
| `@nuxt-layers/inventory/migrations` | `migrateInventory` | Server, migration credential |
| `@nuxt-layers/inventory/testing` | `createInventorySubstitute` and the conformance suite | Test only |
| `@nuxt-layers/inventory/nuxt` | Optional Nuxt layer: HTTP routes, pages, components, `useInventory` | Nuxt |
| `@nuxt-layers/inventory/presentation` | Optional Vue components and their prop and event types | Browser |
| `@nuxt-layers/inventory/capability` | `capability.json` | Any |

No other path is public. Never import private files or read the `inventory` database schema. Nuxt, Vue, UI and Theme Manager are optional peers used only by presentation.

### Compose once

```ts
import { composeInventory, type InventoryBindings } from '@nuxt-layers/inventory'

export async function startInventory(bindings: InventoryBindings) {
  const inventory = await composeInventory(bindings, { http: false, presentation: false })
  const ready = await inventory.initialise()
  if (ready.state === 'unavailable') throw new Error(ready.reasons.join(','))
  return inventory
}
```

```ts
function composeInventory(bindings: InventoryBindings, options?: InventoryOptions): Promise<InventoryRuntime>

interface InventoryOptions {
  http?: boolean            // default false
  presentation?: boolean    // default false; requires http and UI and Theme Manager composed in the host
  schema?: string           // default 'inventory'
}
interface InventoryRuntime {
  service: InventoryService                        // also satisfies BookingInventoryFacet
  contextFor(caller: Caller, input?: ContextInput): Promise<Context>
  initialise(): Promise<Readiness>                 // checks migrations, role, providers, settings and time; recovers leases
  tasks: readonly { name: string; every: string; run(): Promise<void> }[]   // `every` is five-field cron
  relay(options?: { limit?: number }): Promise<{ delivered: number; failed: number }>   // drains events and audit evidence
  contributions: InventoryContributions
  shutdown(deadlineMs?: number): Promise<void>     // stops admission, finishes bounded commits, releases leases; default 10000
}
interface ContextInput { ownerGroupId?: ID; purpose?: string; correlationId?: ID; deadline?: Instant }
interface Readiness { state: 'ready'|'degraded'|'unavailable'; reasons: string[]; features: Record<string, 'ready'|'disabled'|'unavailable'> }
```

Call `composeInventory` once per installation. It rejects with `InventoryCompositionError { port: string; reason: 'missing'|'invalid-shape'|'incompatible' }` when a required binding is absent or malformed. There is no fallback store or provider.

With Nuxt, add `extends: ['@nuxt-layers/inventory/nuxt']`, compose with `{ http: true }`, then call `provideInventoryRuntime(runtime)` once. The import, composition, bindings and registration together must stay within 50 lines of capability-specific host code.

Before start-up an operator runs `migrateInventory({ pool: migrationPool, schema: 'inventory', runtimeRole })`. It applies owner migrations, grants and row-level security transactionally and is safe to repeat. The runtime pool must not use the migration role.

## Settings

Declared to Configuration with owner `inventory`, definition version 1, visibility `server` and sensitivity `organisational`; export `inventorySettingDeclarations`. Configuration owns storage, resolution and change history; Inventory owns validation and meaning. *Account* and *profile* below are Configuration resource contexts `{ owner: 'inventory', type: 'stock-account' | 'stock-profile', id }` falling back to the owning group. They are not Configuration's user-account scope.

| Key | Type and default | Bounds; level | Effect |
|---|---|---|---|
| `inventory.reservation-default-seconds` | integer, 900 | ≥ 1, not above maximum; installation, tenant, account | Expiry offered when a screen omits one; existing expiry unchanged |
| `inventory.reservation-max-seconds` | integer, 86400 | ≥ 1, no fixed upper bound; installation, tenant, account | Longest accepted reservation or renewal, measured from commit |
| `inventory.reservation-ceiling-seconds` | integer, none | ≥ 1; installation only | Operator's optional cap on every maximum; absent means no cap |
| `inventory.safety-stock` | decimal, `"0"` | ≥ 0; profile | Withheld from availability; an increase can block reservations |
| `inventory.reorder-point` | decimal, `"0"` | ≥ safety stock; profile | Replenishment threshold |
| `inventory.reorder-target` | decimal, `"0"` | ≥ reorder point; profile | Suggested quantity is target less eligible |
| `inventory.allocation` | `'fefo'\|'fifo'`, `fefo` | account | Order for new allocations |
| `inventory.expiry-warning-days` | integer, 30 | 0–365; account | Advisory warning window |
| `inventory.count-tolerance` | decimal, `"0"` | ≥ 0; profile | Variance reported as within tolerance; never adjusts stock |
| `inventory.time-zone` | IANA zone, `UTC` | account | Local reminder times only |
| `inventory.public-availability` | boolean, `false` | account | Permits coarse anonymous availability |
| `inventory.policy-ref` | verified reference, none | account; **required** | Applicable Policy definition |
| `inventory.retention-profile` | verified reference, none | account; **required** | Retention rules per record class |
| `inventory.offline-queue-hours` | integer, 24 | 1–72; installation, account may narrow | Life of queued offline intent |
| `inventory.export-hours` | integer, 24 | 1–72; installation, account may narrow | Life of export output |
| `inventory.provider-freshness-seconds` | integer, 60 | 1–300; account | External projection older than this is never a promise |
| `inventory.max-lines-per-command` | integer, 100 | 1–100; platform | Command size |
| `inventory.max-page-size` | integer, 200 | 1–200; platform | Page size |
| `inventory.max-import-rows` | integer, 10000 | 1–10000; platform | Rows per import |
| `inventory.max-jobs-per-account` | integer, 10 | ≥ 1; platform | Queued and running jobs |
| `inventory.max-active-jobs-per-account` | integer, 2 | ≥ 1; platform | Running jobs |
| `inventory.max-workers` | integer, 20 | ≥ 1; platform | Installation workers |
| `inventory.max-pool-connections` | integer, 10 | ≥ 1; platform | Connections per instance |
| `inventory.commands-per-minute` | integer, 60 | ≥ 1; platform | Per principal; approved service quotas may differ |
| `inventory.max-pending-outbox` | integer, 100000 | ≥ 1; platform | Per account; at the limit new event-bearing commands refuse |
| `inventory.outbox-batch` | integer, 100 | 1–100; platform | Delivery batch |

**Reservation duration.** The operator and users set how long stock may be held. The nearest set maximum applies: account, then owning group, tenant, installation, default. The effective maximum is the lower of that value and the operator's ceiling, and the effective default is never above it. A higher value has no effect beyond the ceiling; a ceiling set or lowered later does not change existing expiry. An expiry that is not a valid instant rejects `inventory.invalid-input`.

Precedence is platform ceiling, then tenant, group and account or profile; a lower level never weakens a mandatory control. A missing required setting, an invalid value or an unreadable revision refuses the affected command; historical reads continue. Each decision records the setting revision. Changes apply prospectively. Settings hold no secrets. Authority mode and provider binding are account state, changed only by `setAuthority`; the default is native.

## Host passes

`InventoryBindings` is one object. Inventory owns these port shapes: they state what Inventory consumes, not what another artefact exports. `@nuxt-layers/inventory/adapters` maps each published provider as set out under *Provider and consumer reconciliation*, so the host writes no domain adapter, store or relay.

| Binding | Required | Provider | Without it |
|---|---|---|---|
| `installationId` | Yes | Host | Composition refused |
| `database` | Yes | Application PostgreSQL 18 | Every operation refuses `inventory.storage-unavailable` |
| `resolveCaller` | For HTTP and screens | IAM Integration | HTTP refuses |
| `decide` | Yes | IAM Integration | Refuses `inventory.denied` or `inventory.source-unavailable` |
| `clock` | Yes | Clock, with Infrastructure's time-quality evidence | Time-sensitive commands refuse `inventory.time-untrusted` |
| `uuid` | Yes | UUID Generator | New records refuse |
| `configuration` | Yes | Configuration | Commands refuse `inventory.configuration-unavailable` |
| `audit` | Yes | Audit | Commands needing prior evidence and sensitive disclosures refuse `inventory.audit-unavailable` |
| `diagnostics` | Yes | Logging | Bounded local buffer; readiness degraded; stock unaffected |
| `events` | Yes | Message Queue | Events stay in the outbox until the pending limit |
| `products` | For classified stock | Product | New profiles and verification-dependent commands refuse; history readable |
| `policy` | For governed actions | Policy | Governed actions refuse |
| `workflow` | When policy requires a procedure | Workflow | Those actions refuse `inventory.procedure-required` |
| `integrations` | External-authority accounts | Integrations | External accounts cannot activate or commit; never switch to native |
| `constraints` | When rules apply | Privacy, Legal Compliance | Affected processing or disposal refuses |
| `files` | No | Storage | Exports stream from the database |
| `cache` | No | Caching | Reads go to the database |
| `notices` | No | Notifications | Exception queues still show the condition |

Inventory also depends directly on the framework-independent `@nuxt-layers/error-normalisation` library. It never calls Manufacturing, Warehouse, Logistics, Quality, Asset, Order, Booking, Checkout, Shopping Basket, Pricing or Accounting.

```ts
interface CallContext { correlationId: ID; deadline: Instant; signal?: AbortSignal }
type PortResult<T> = { state: 'ok'; value: T } | { state: 'denied'|'unavailable'|'unknown'; reference?: string }
type Call<T> = Promise<PortResult<T>>

interface Caller {                 // the fields of IAM Integration's caller that Inventory uses
  installationId: ID; tenantId: ID; subjectId: ID | null
  kind: 'anonymous'|'person'|'guest'|'service'
  actingGroupId?: ID; delegation?: Ref; service?: Ref; purpose: string
  assurance: { level: string; phishingResistant: boolean; authenticatedAt?: Instant; phishingResistantAt?: Instant; expiresAt?: Instant }
  correlationId?: ID
}
interface AccessResource { tenantId: ID; ownerGroupId: ID; type: string; id: ID; purpose: string }
interface AccessDecision { allowed: boolean; reason?: string; decisionRef?: string; validUntil?: Instant }

interface InventoryBindings {
  installationId: ID
  database: { pool: PgPool; runtimeRole: string }        // `pg`-compatible pool
  resolveCaller?: (event: unknown) => Promise<Caller | null>
  decide: (caller: Caller, action: InventoryPermission, resource: AccessResource) => Promise<AccessDecision>
  clock: {
    now(): Instant
    assurance(c: CallContext): Call<{ instant: Instant; quality: 'qualified'|'degraded'|'unknown'; validUntil: Instant }>
  }
  uuid: { generateUuid(version?: 4 | 7): UuidResult }    // UUID Generator's published operation and result
  configuration: ConfigurationPort
  audit: AuditPort
  diagnostics: { submit(input: InventoryDiagnostic): unknown }   // never awaited by stock work
  events: EventTransportPort
  products?: { describe(c: CallContext, product: Ref): Call<ProductFacts> }
  policy?: { evaluate(c: CallContext, facts: PolicyFacts): Call<PolicyDecision> }
  workflow?: ProcedurePort
  integrations?: ExternalStockPort
  constraints?: { check(c: CallContext, input: { scope: Scope; action: 'retain'|'dispose'|'disclose'|'move'; subject: Ref }): Call<{ outcome: 'allow'|'refuse'|'unknown'; rules: readonly Ref[] }> }
  files?: StorageService                                 // storageFor('inventory'), Storage's published type
  cache?: CacheHandle                                    // Caching's published type, for the `inventory.advisory` namespace
  notices?: { request(c: CallContext, notice: { eventId: ID; type: InventoryEventType; scope: Scope; subject: Ref }): Call<{ accepted: boolean }> }
}

interface ConfigurationPort {
  effective(c: CallContext, input: { scope: Scope; resource?: { type: 'stock-account'|'stock-profile'; id: ID }; keys: readonly string[] }): Call<{ values: Record<string, unknown>; revision: string; validUntil: Instant }>
  change(c: CallContext, input: { caller: Caller; scope: Scope; resource?: { type: 'stock-account'|'stock-profile'; id: ID }; set: Record<string, unknown>; expectedRevision: string; operationKey: string }): Call<{ state: 'applied'|'pending'|'rejected'; revision?: string }>
}
interface AuditPort {
  submit(c: CallContext, fact: InventoryAuditFact): Call<{ status: 'accepted'|'pending'|'rejected'|'uncertain'|'unavailable'; sourceEventId: ID; evidenceId?: string; fingerprint?: string }>
  reconcile(c: CallContext, fact: InventoryAuditFact, fingerprint?: string): Call<{ status: 'accepted'|'pending'|'rejected'|'uncertain'|'unavailable'; evidenceId?: string }>
}
interface EventTransportPort {   // Inventory supplies Message Queue's source-claim callbacks through the adapter
  handoff(c: CallContext, event: InventoryEvent): Call<{ outcome: 'accepted'|'duplicate'|'refused'|'unknown'; custodyId?: string }>
  reconcile(c: CallContext, eventId: ID): Call<{ outcome: 'accepted'|'duplicate'|'refused'|'unknown'; custodyId?: string }>
}
interface ProductFacts {
  product: Ref                   // pinned revision
  baseUnit: string; conversions: readonly UnitConversion[]
  tracking: 'bulk'|'lot'|'serial'|'lot-and-serial'; classification: 'physical'|'virtual'
  expiryRequired: boolean; components?: readonly { product: Ref; quantity: Decimal; unit: string }[]
  holds: readonly string[]; validUntil: Instant
}
interface PolicyFacts {
  scope: Scope; operation: InventoryOperation; operationRef: Ref; operationKey: string; digest: string; product?: Ref; use?: string
  quantity?: Decimal; unit?: string; reason?: string; restrictions: readonly string[]
  effectiveAt: Instant; sourceRevisions: readonly Ref[]
}
interface PolicyDecision {
  outcome: 'allow'|'refuse'|'not-applicable'|'unknown'; rules: readonly Ref[]
  procedures: readonly { requirement: Ref; independentApprover: boolean }[]; validUntil: Instant
}
interface ProcedureBinding {
  operationRef: Ref; operationKey: string; revision: string
  digest: string                 // SHA-256 of the canonical consequential input, lower-case hexadecimal
  requirement: Ref               // the route Policy names
  rules: readonly Ref[]          // the policy revisions relied on
  participants: readonly Ref[]   // initiator and performer, for the route's separation of duties
}
interface ProcedurePort {
  request(c: CallContext, input: { binding: ProcedureBinding; evaluatedAt: Instant; validUntil: Instant }): Call<{ case: Ref }>
  outcome(c: CallContext, input: { case: Ref; binding: ProcedureBinding }): Call<{ state: 'pending'|'refused'|'completed'|'unknown'; evidence?: Ref; validUntil?: Instant }>
}
interface ExternalStockPort {
  capabilities(c: CallContext, binding: Ref): Call<{ functions: readonly InventoryOperation[]; guarantees: readonly ('exclusive-quantity'|'idempotency'|'read-back'|'stable-identity'|'hold-expiry')[] }>
  submit(c: CallContext, input: { binding: Ref; operation: InventoryOperation; operationKey: string; input: unknown }): Call<ExternalOutcome>
  readBack(c: CallContext, input: { binding: Ref; operationKey: string }): Call<ExternalOutcome>
}
interface ExternalOutcome { disposition: 'verified'|'refused'|'pending'|'unknown'; reference?: string; providerRevision?: string; observedAt: Instant }
```

`InventoryAuditFact` and `InventoryDiagnostic` are defined under *Accountable evidence* and *Diagnostics*. `PgPool` is the `pg` pool type; `UuidResult`, `StorageService` and `CacheHandle` are imported as types from their owners' published contracts.

### UUID Generator dependency binding

Provider: `UUIDGenerator` contract version 1 (`1.0.0-target`), root package `@nuxt-layers/uuid-generator`; consult its root `CONTRACT.md`. This is a required dependency for owned record identity. The published target is sufficient for implementation and isolated contract substitutes, not proof of installed or operational compatibility.

Use the synchronous `generate-uuid` operation, `generateUuid(version)` with the owner's selected supported version (4 or 7); where no limiting version is specified, the provider default is 7. Accept only `result.ok === true` with the selected or default supported version, RFC variant 2, canonical lowercase `result.value.text` and matching 16-octet bytes; project the text to any existing owner-local ID-only binding. Do not change existing owner-local signatures or pass business context into the UUID library. No new host business service or provider API is implied.

Refuse the affected new allocation or admission using the owner's existing failure result; do not fabricate an identifier or silently fall back. Map `ok: false` or invalid provider output safely at the owner boundary without disclosing raw identifiers or provider exceptions. The record owner enforces scope and atomic uniqueness; retry a confirmed collision only within its bounded policy, never overwrite, and preserve an already allocated identifier on command replay or import. UUID validity does not grant access, prove existence, or establish trusted time. Test-only substitutes reproduce both successful and failed typed results; operational use requires independently accepted compatible revisions.

## Client and server functions

### Common boundary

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

type Decimal = string          // exact, see Quantities
type LocalDate = string        // YYYY-MM-DD
```

These are local public projection shapes, not a shared runtime dependency.

**Trusted context.** Obtain every `Context` from `contextFor(caller, input)` with a caller resolved on the server. The service keeps the association and refuses any other object with `inventory.context-invalid`, including a copy. `ownerGroupId` defaults to the caller's acting group, `purpose` to the caller's, and `deadline` to now plus 5 seconds, which is also the interactive maximum. Request content never supplies scope, actor or authority.

**Results.** `rejected` and query `refused` mean no effect and no verified value. `pending` means durably accepted; `unknown` means an effect may exist. For both, call `getAction` with `operation.id` or repeat the same operation key. Never issue a new key to retry. A deadline or cancellation does not prove that nothing happened. A positive result is never produced from stale, partial, contradictory or pending evidence.

**Commands.** `operationKey` is 1–128 ASCII characters and binds scope, actor, operation, canonical input and target revision. The same key and input returns the original result after a current access check; changed input rejects `inventory.key-conflict`. `expectedRevision` is mandatory when the command mutates an existing account, profile, location, reservation, transfer, hold, tag, handling unit, count, case, job or setting. Commands that append movements against existing positions instead carry `positionRevision` on each such line. A stale revision rejects `inventory.stale-revision`.

### Quantities

A quantity is a canonical decimal string: `^(0|[1-9][0-9]*)(\.[0-9]{0,5}[1-9])?$`, at most 18 significant digits and 6 fractional places in the base unit. Commands require values above zero; observed counts may be zero; serial quantities are whole and a serialised unit is exactly 1. No binary floating-point arithmetic, silent rounding or negative position or availability. A conversion that is not exact rejects `inventory.precision` unless a transformation records approved measured rounding or loss.

### Booking-facing facet

This facet is the compatible subset published for Booking. `InventoryService` extends it.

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

- `Line.profile` refers to an Inventory `stock-profile`; `selection`, when given, to a position, lot or serial. Explicit selection overrides allocation order, never eligibility.
- `status` is `active`, `partially-consumed`, `consumed`, `released`, `expired` or `blocked`. Treat an unrecognised value as not usable.
- `reserve` allocates every line or none. Pass `partial: false` unless partial allocation is wanted; `allocated` then states what was granted.
- `amendReservation` replaces the allocations atomically with `lines`. `releaseReservation` releases the given quantities; `consumeReservation` issues them and keeps the remainder.
- Expiry takes effect at `expiresAt`, whether or not cleanup has run.
- A later hold or safety-stock increase marks a reservation `blocked`; it cannot be consumed until resolved.
- Confirming a booking or order does not consume stock. Consume only on actual fulfilment.
- A reservation belongs to its obligation. Cancelling before issue releases stock; after issue use a return or compensating movement.

### Records

All owned records carry `id`, `scope`, `recordedAt` and, where mutable, `revision`. Names and reasons are at most 256 characters, notes 2,000; no secrets.

```ts
type Tracking = ProductFacts['tracking']
type Category = 'on-site'|'in-transit'|'externally-held'|'removed'
type Disposition = 'usable'|'quarantined'|'damaged'|'blocked'|'expired'|'recall-held'
interface Stored { id: ID; scope: Scope; recordedAt: Instant; revision: string }

interface Account extends Stored { name: string; status: 'active'|'closing'|'archived'; region: string; accountingEntity?: Ref
  authorityMode: 'native'|'external'; authorityRevision: string; providerBinding?: Ref }
interface UnitConversion { unit: string; factor: Decimal; source: Ref }
interface StockProfile extends Stored { accountId: ID; product: Ref; baseUnit: string; conversions: readonly UnitConversion[]
  tracking: Tracking; classification: 'physical'|'virtual'; precision: number; expiryRequired: boolean }
interface LocationMapping extends Stored { accountId: ID; site: Ref; location: Ref; custodian: Ref; label?: string; active: boolean }
interface Lot extends Stored { profileId: ID; lotCode?: string; serialCode?: string; issuer: Ref; supplierLot?: string
  manufactureDate?: LocalDate; expiryAt?: Instant; origin: Ref; receivedAt: Instant; status: 'active'|'exhausted'|'retired' }
interface Position extends Stored { accountId: ID; profileId: ID; lotId?: ID; locationId?: ID; custodian?: Ref; titleClaim?: Ref
  permittedUses: readonly string[]; category: Category; disposition: Disposition; stage?: string; job?: Ref
  quantity: Decimal; allocated: Decimal; unit: string; restrictions: readonly Ref[]; lastConfirmedAt: Instant }
interface TitleCustodyEvidence extends Stored { subject: Ref; claimedParty?: Ref; custodian?: Ref; use?: string; source: Ref
  observedAt: Instant; effectiveAt: Instant; verification: 'verified'|'disputed'|'unknown'; supersedes?: Ref }
type MovementType = 'receipt'|'issue'|'consumption'|'return'|'move'|'dispatch'|'arrival'|'adjustment'
  |'reclassification'|'conversion-input'|'conversion-output'|'write-off'|'reversal'
interface Movement { id: ID; scope: Scope; recordedAt: Instant; accountId: ID; accountRevision: string; type: MovementType
  actionId: ID; direction: 'debit'|'credit'; positionId: ID; profileId: ID; lotId?: ID; quantity: Decimal; unit: string
  baseQuantity: Decimal; effectiveAt: Instant; evidence: readonly Ref[]; reason?: string; obligation?: Ref; job?: Ref
  station?: Ref; costEvidenceIds: readonly ID[]; reverses?: ID }
type ReservationStatus = 'active'|'partially-consumed'|'consumed'|'released'|'expired'|'blocked'
interface ReservationView extends StockReservation { blockedReasons: readonly string[]; policyRevision?: string }
interface Transfer extends Stored { kind: 'internal'|'cross-account'|'cross-tenant'|'asset-conversion'
  status: 'pending'|'dispatched'|'partially-received'|'received'|'accepted'|'disputed'|'compensating'|'completed'|'cancelled'|'reversed'
  source: Ref; destination: Ref; dueAt?: Instant
  lines: readonly { profile: Ref; lot?: Ref; unit: string; requested: Decimal; dispatched: Decimal; received: Decimal; remaining: Decimal }[]
  acknowledgements: readonly { leg: TransferLeg; evidence: Ref; at: Instant }[] }
type TransferLeg = 'dispatch'|'receipt'|'acceptance'|'release'
interface Transformation extends Stored { accountId: ID; kind: 'convert'|'split'|'merge'; definition?: Ref; operation?: Ref
  inputs: readonly ConversionLine[]; outputs: readonly ConversionLine[]; movementIds: readonly ID[] }
interface ConversionLine { profile: Ref; lot?: Ref; quantity: Decimal; unit: string; role: 'input'|'output'|'co-product'|'scrap'|'loss' }
interface Tag extends Stored { code: string; format: 'gs1'|'sscc'|'internal'; issuer: Ref; target: Ref; status: 'active'|'retired'; supersedes?: Ref }
interface HandlingUnit extends Stored { tag: Ref; parent?: Ref; members: readonly Ref[] }
interface Observation { id: ID; scope: Scope; recordedAt: Instant; inputRef: string; intendedAction: InventoryOperation; observedAt: Instant
  device?: Ref; job?: Ref; quantity?: Decimal; location?: Ref; status: 'accepted'|'duplicate'|'disputed'; corrects?: ID }
interface Hold extends Stored { subjects: readonly Ref[]; type: 'quality'|'legal'|'operational'|'recall'; reason: string; authority: Ref
  effectiveAt: Instant; state: 'active'|'released'; release?: Ref; affectedReservations: readonly Ref[] }
interface CountSession extends Stored { accountId: ID; mode: 'full'|'cycle'|'blind'; snapshotRevision: string; snapshotAt: Instant
  status: 'open'|'counted'|'disputed'|'approved'|'corrected'|'closed'|'cancelled'; lines: readonly CountLine[] }
interface CountLine { id: ID; locationId: ID; profileId: ID; lotCode?: string; serialCode?: string; observed?: Decimal; unit: string
  observedAt?: Instant; counter?: Ref; recountOf?: ID; expected?: Decimal; variance?: string; interveningMovementIds?: readonly ID[] }
interface Case extends Stored { subjects: readonly Ref[]; type: string; status: 'open'|'awaiting-approval'|'resolved'
  expected?: unknown; observed?: unknown; assignedGroupId?: ID; dueAt?: Instant; resolution?: Ref }
interface CostEvidence extends Stored { movementId: ID; source: Ref; quantity: Decimal; unit: string
  amount?: { value: Decimal; currency: string }; kind: 'purchase'|'freight'|'duty'|'credit'|'production'|'scrap'; observedAt: Instant }
type JobState = 'queued'|'running'|'succeeded'|'partial'|'failed'|'cancellation-requested'|'cancelled'|'uncertain'
interface Action extends Stored { operation: InventoryOperation; state: 'committed'|'rejected'|'pending'|'unknown'|JobState
  code?: string; receipts: readonly Ref[]; progress?: { total: number; committed: number; refused: number; unknown: number }
  rows?: Page<{ row: number; state: 'committed'|'refused'|'unknown'; code?: string; receipt?: Ref }>; expiresAt?: Instant }
```

`variance` is a signed decimal. In a blind count, `expected`, `variance` and `interveningMovementIds` are absent from everything the counter can read. Positions are derived from committed movements and cannot be edited. Title, custody and cost records are attributed evidence, not adjudication or valuation.

### Operations

`InventoryService` methods take `(c: Context, input)`. A query returns `Promise<QueryResult<T>>`; a command returns `Promise<CommandResult<T>>`. Every command input also has `command: Command`. Paths are relative to `/api/inventory/v1`.

```ts
interface Page<T> { items: readonly T[]; nextCursor?: string; authority: 'native'|'external'; asOfRevision: string; completeness: 'complete'|'partial' }
interface Query<F = {}> { filter?: F; cursor?: string; limit?: number }
interface Filter { accountId?: ID; product?: ID; lotCode?: string; serialCode?: string; locationId?: ID; custodian?: ID
  state?: string; source?: ID; tag?: string; during?: Interval }   // for reservations, `source` is the obligation's ID
interface PositionRef { positionId: ID; positionRevision: string }
interface NewStock { profileId: ID; locationId: ID; quantity: Decimal; unit: string; lotCode?: string; serialCode?: string; issuer?: Ref
  supplierLot?: string; manufactureDate?: LocalDate; expiryAt?: Instant; disposition?: Disposition; permittedUses?: readonly string[]
  cost?: readonly Omit<CostEvidence, keyof Stored | 'movementId'>[] }
```

| Method | HTTP | Permission | Input → value |
|---|---|---|---|
| `listAccounts` | `GET /accounts` | `inventory:read` | `Query<Filter>` → `Page<Account>` |
| `getAccount` | `GET /accounts/:id` | `inventory:read` | `{ id }` → `Account` |
| `createAccount` | `POST /accounts` | `inventory:manage` | `{ name, region, accountingEntity? }` → `Account` |
| `changeAccount` | `PATCH /accounts/:id` | `inventory:manage` | `{ id, name?, status?, accountingEntity? }` → `Account` |
| `setAuthority` | `POST /accounts/:id/authority` | `inventory.authority:manage` | `{ id, mode, binding?, preview? }` → `Action` |
| `setStockProfile` | `PUT /accounts/:id/profiles/:profileId` | `inventory:manage` | `{ accountId, id, product, baseUnit, precision, expiryRequired }` → `StockProfile` |
| `setLocation` | `PUT /accounts/:id/locations/:locationId` | `inventory:manage` | `{ accountId, id, site, location, custodian, label?, active }` → `LocationMapping` |
| `getPositions` | `GET /positions` | `inventory:read` | `Query<Filter>` → `Page<Position>` |
| `getAvailability` | `GET /availability` | `inventory.availability:read` | `{ lines: { profile, use, quantity?, unit }[] }` → `Availability[]` |
| `getHistory` | `GET /movements` | `inventory.history:read` | `Query<Filter>` → `Page<Movement>` |
| `getMovement` | `GET /movements/:id` | `inventory.history:read` | `{ id }` → `Movement` |
| `getReservation` | `GET /reservations/:id` | `inventory.reservation:read` | `{ id }` → `ReservationView` |
| `listReservations` | `GET /reservations` | `inventory.reservation:read` | `Query<Filter>` → `Page<ReservationView>` |
| `reserve` | `POST /reservations` | `inventory.reservation:manage` | facet input → `StockReservation` |
| `amendReservation` | `POST /reservations/:id/amend` | `inventory.reservation:manage` | facet input → `StockReservation` |
| `renewReservation` | `POST /reservations/:id/renew` | `inventory.reservation:manage` | `{ id, expiresAt }` → `StockReservation` |
| `releaseReservation` | `POST /reservations/:id/release` | `inventory.reservation:manage` | facet input → `StockReservation` |
| `consumeReservation` | `POST /reservations/:id/consume` | `inventory:issue` | facet input → `StockReservation` |
| `receive` | `POST /receipts` | `inventory:receive` | `{ accountId, source, lines: NewStock[] }` → `Movement[]` |
| `issue` | `POST /issues` | `inventory:issue` | `{ accountId, lines: (PositionRef & { quantity, unit })[], destination?, obligation?, reason }` → `Movement[]` |
| `returnStock` | `POST /returns` | `inventory:receive` | `{ accountId, original?, source, lines: NewStock[] }` → `Movement[]` |
| `startTransfer` | `POST /transfers` | `inventory:transfer` | `{ kind, destination, lines: (PositionRef & { quantity, unit })[], jointlyConfirmed?, dueAt? }` → `Transfer` |
| `acknowledgeTransfer` | `POST /transfers/:id/acknowledge` | `inventory:transfer` | `{ id, leg: TransferLeg, lines?: { profile, lot?, quantity, unit, locationId? }[] }` → `Transfer` |
| `resolveTransfer` | `POST /transfers/:id/resolve` | `inventory:reconcile` | `{ id, resolution: 'cancel'\|'accept-shortage'\|'return-to-source'\|'compensate', reason }` → `Transfer` |
| `listTransfers` | `GET /transfers` | `inventory:read` | `Query<Filter>` → `Page<Transfer>` |
| `convertStock` | `POST /conversions` | `inventory:convert` | `{ accountId, inputs: (PositionRef & ConversionLine)[], outputs: (ConversionLine & { locationId?, disposition? })[], definition?, evidence?: ProductionEvidence, reason }` → `Transformation` |
| `splitMerge` | `POST /lots/reshape` | `inventory:convert` | `{ accountId, kind: 'split'\|'merge', inputs, outputs, reason }` → `Transformation` |
| `identifyTag` | `POST /tags/identify` | `inventory:scan` | `{ code, format? }` → `{ target?: Ref; actions: InventoryOperation[]; restrictions: string[] }` |
| `recordScan` | `POST /observations` | `inventory:scan` | `{ inputRef, intendedAction, observedAt, device?, job?, quantity?, location?, corrects? }` → `Observation` |
| `manageTag` | `POST /tags` | `inventory.tag:manage` | `{ action: 'assign'\|'reprint'\|'replace'\|'retire', tagId?, code?, format?, target? }` → `Tag` |
| `manageCarrier` | `POST /handling-units` | `inventory.tag:manage` | `{ action: 'pack'\|'unpack', carrier, members }` → `HandlingUnit` |
| `getGenealogy` | `GET /genealogy` | `inventory.genealogy:read` | `{ subject, direction: 'up'\|'down'\|'both', depth?, cursor? }` → `Genealogy` |
| `placeHold` | `POST /holds` | `inventory.hold:manage` | `{ subjects, type, reason, authority, includeDescendants? }` → `Hold` |
| `releaseHold` | `POST /holds/:id/release` | `inventory.hold:manage` | `{ id, authority }` → `Hold` |
| `listHolds` | `GET /holds` | `inventory:read` | `Query<Filter>` → `Page<Hold>` |
| `startCount` | `POST /counts` | `inventory:count` | `{ accountId, mode, filter? }` → `CountSession` |
| `recordCount` | `POST /counts/:id/lines` | `inventory:count` | `{ id, lines: Omit<CountLine, 'id'\|'counter'\|'expected'\|'variance'\|'interveningMovementIds'>[] }` → `CountSession` |
| `submitCount` | `POST /counts/:id/submit` | `inventory:count` | `{ id, action: 'submit'\|'cancel' }` → `CountSession` |
| `getCount` | `GET /counts/:id` | `inventory:count` | `{ id }` → `CountSession` |
| `listCounts` | `GET /counts` | `inventory:count` | `Query<Filter>` → `Page<CountSession>` |
| `listCases` | `GET /cases` | `inventory.case:read` | `Query<Filter>` → `Page<Case>` |
| `resolveCase` | `POST /cases/:id/resolve` | `inventory:reconcile` | `{ id, decision: 'approve-adjustment'\|'recount'\|'reject-observation'\|'close', reason }` → `Case` |
| `adjust` | `POST /adjustments` | `inventory:adjust` | `{ accountId, lines: (PositionRef & AdjustmentChange)[], reason }` → `Movement[]` |
| `reverseMovement` | `POST /movements/:id/reverse` | `inventory:adjust` | `{ id, reason }` → `Movement[]` |
| `getCostEvidence` | `GET /cost-evidence` | `inventory.cost:read` | `Query<Filter>` → `Page<CostEvidence>` |
| `getReplenishment` | `GET /replenishment` | `inventory:read` | `Query<Filter>` → `Page<Replenishment>` |
| `getReport` | `GET /reports` | `inventory.report:read` | `ReportQuery` → `Report` |
| `stageImport` | `POST /imports` | `inventory:import` | `{ accountId, kind: 'opening'\|'receipt'\|'count', format: 'json'\|'csv', content, countId? }` → `Action` with preview |
| `commitImport` | `POST /imports/:id/commit` | `inventory:import` | `{ id, previewRevision, mode: 'all-or-none'\|'per-row' }` → `Action` |
| `requestExport` | `POST /exports` | `inventory:export` | `{ dataset: 'positions'\|'movements'\|'reservations'\|'counts'\|'cases'\|'cost', filter?, format: 'csv'\|'json' }` → `Action` |
| `downloadExport` | `GET /exports/:id/content` | `inventory:export` and current dataset and field access | `{ id }` → `{ stream: ReadableStream<Uint8Array>; format; asOfRevision; expiresAt }` |
| `getAction` | `GET /actions/:id` | permission of the original operation | `{ id }` → `Action` |
| `cancelJob` | `POST /actions/:id/cancel` | permission of the original operation | `{ id }` → `Action` |
| `getSettings` | `GET /settings` | `inventory:manage` | `{ accountId?, profileId? }` → `{ values, revision }` |
| `updateSettings` | `PATCH /settings` | `inventory:manage` | `{ accountId?, profileId?, set, preview? }` → `{ values, revision }` |
| `acceptSourceEvidence` | none | `inventory.source:intake` | `SourceEvidence` → `{ disposition: 'accepted'\|'duplicate'\|'quarantined' }` |
| `processDue` | none | `inventory.worker:run` | `{ limit?, checkpoint? }` → `Action` |
| `relayEvents` | none | `inventory.worker:run` | `{ limit? }` → `{ delivered, failed }` |
| `getHealth` | `GET /health` | `inventory:operate` | `{}` → `Readiness` plus redacted queue, lag and job measures |
| `reconcileProvider` | `POST /provider-reconciliation` | `inventory:operate` | `{ accountId, checkpoint? }` → `Action` |

```ts
type InventoryOperation = keyof InventoryService
interface Availability { profile: Ref; use: string; unit: string; onHand: Decimal; availableToPromise: Decimal; allocated: Decimal
  safetyStock: Decimal; exclusions: readonly { reason: Disposition | Category | 'allocated' | 'safety-stock' | 'not-permitted'; quantity: Decimal }[]
  authority: 'native'|'external'; asOfRevision: string }
type AdjustmentChange =
  | { change: 'quantity'; direction: 'increase'|'decrease'; quantity: Decimal; unit: string }
  | { change: 'disposition'; disposition: Disposition; quantity: Decimal; unit: string }
  | { change: 'stage'; stage: string; job?: Ref; quantity: Decimal; unit: string }
interface Genealogy { nodes: readonly { ref: Ref; label: string; quantity?: Decimal; unit?: string; state: string }[]
  edges: readonly { from: Ref; to: Ref; transformation: Ref }[]; unresolved: readonly Ref[]; continuation?: string }
interface Replenishment { profile: Ref; eligible: Decimal; safetyStock: Decimal; reorderPoint: Decimal; reorderTarget: Decimal
  suggested: Decimal; asOfRevision: string }
interface ReportQuery { measure: 'on-hand'|'available'|'reservations'|'movements'|'turnover'|'count-variance'|'ageing'|'expiry'
  |'shortages'|'lineage'|'open-transfers'|'open-cases'|'consumption'|'cost-evidence'
  accountId?: ID; groupBy?: readonly ('product'|'lot'|'serial'|'site'|'custodian'|'category'|'disposition'|'source'|'job')[]
  during?: Interval; timeBasis?: 'effective'|'recorded' }
interface Report { columns: readonly string[]; rows: readonly (readonly (string|null)[])[]; asOfRevision: string; completeness: 'complete'|'partial' }
interface ProductionEvidence { evidenceId: ID; operation: Ref; definition: Ref; inputs: readonly ConversionLine[]; outputs: readonly ConversionLine[]
  tolerance?: Decimal; effectiveAt: Instant; actor: Ref; gates: readonly Ref[]; correlationId: ID; digest: string }
interface SourceEvidence { eventId: ID; source: Ref; type: string; schemaVersion: number; occurredAt: Instant; recordedAt: Instant
  subjects: readonly Ref[]; quantities: readonly { quantity: Decimal; unit: string }[]; provenance: readonly Ref[]; digest: string }
type InventoryPermission = 'inventory:read'|'inventory.availability:read'|'inventory.history:read'|'inventory.genealogy:read'
  |'inventory.reservation:read'|'inventory.reservation:manage'|'inventory:receive'|'inventory:issue'|'inventory:transfer'|'inventory:convert'
  |'inventory:scan'|'inventory.tag:manage'|'inventory.hold:manage'|'inventory:count'|'inventory.case:read'|'inventory:reconcile'
  |'inventory:adjust'|'inventory.cost:read'|'inventory.report:read'|'inventory:import'|'inventory:export'|'inventory:manage'
  |'inventory.authority:manage'|'inventory:operate'|'inventory.source:intake'|'inventory.worker:run'
```

### Operation rules

- **Accounts and profiles.** A profile's tracking, classification, conversions and holds are verified from `products`; used revisions are immutable. An account archives only with zero stock, no live reservation and no unresolved work; while `closing` new activity is refused. No duplicate active serial, tag or import identity.
- **Receipt and return.** Require a verified source, location, units and the tracking identifiers the profile demands. Returned or unknown-quality stock is `quarantined` until a `disposition` adjustment accepts it.
- **Issue.** Unreserved issue cannot take stock committed to a reservation. A pick or scan does not issue.
- **Allocation.** Eligible means usable, unexpired, unheld and permitted for the use. `fefo` takes earliest expiry, then oldest receipt, then position ID; `fifo` takes oldest receipt, then position ID.
- **Availability.** On-hand is physical on-site stock, including work in progress and held goods, counted once. Available-to-promise is eligible stock less allocations and safety stock, never below zero; it excludes in-transit, inaccessible, disputed, recalled and non-saleable work in progress. It is never a promise; only a reservation is.
- **Transfers.** `jointlyConfirmed` within one account moves atomically. Otherwise dispatch moves stock to `in-transit` and receipt is separate; a partial receipt leaves the remainder in transit and a discrepancy opens a case. Cross-owner transfer fences the source quantity before dispatch; the receiver stages evidence and activates only after the verified source debit and its own `acceptance`. Both never count the same stock as usable. Reversal needs the recipient's `release` first. Cancel only before dispatch. An uncertain dispatch is never released automatically.
- **Asset conversion.** The unit is reserved and fenced, then removed only on confirmed activation evidence. The reverse starts with Asset disabling its record; Inventory then confirms receipt. Asset acknowledges its own activation.
- **Transformation.** Inputs debit and outputs credit atomically, with scrap, loss and co-products explicit. No genealogy cycle, unsupported output or double count. Outputs inherit restrictions and earliest expiry unless verified classification permits otherwise. Same-unit splits and transfers conserve quantity; cross-unit transformations use verified measured evidence. A virtual bundle reserves or issues components only.
- **Production evidence.** Manufacturing supplies `ProductionEvidence` as data. Inventory validates provenance, freshness, action scope and replay, then commits its own conversion; it needs no call to Manufacturing and no final Manufacturing completion state. Conflicting or withdrawn evidence blocks new affected actions.
- **Holds and recall.** Holds are independent and overlapping; stock is usable only when every hold is released by its authority. A recall traces forwards and backwards, reports unresolved locations and makes no external notice decision.
- **Counts.** Variance allows for movements after the snapshot. Missing or unexpected items open cases. A count never changes stock; only an approved adjustment does. Cancelling keeps observations.
- **Corrections.** `adjust` and `reverseMovement` append compensating entries. An impossible reversal or stale evidence refuses. History is never rewritten; effective time is evidence and account revision fixes commit order. Backdating needs `inventory:adjust`.
- **Scans.** An observation records what was seen, with a stable operation key and observed time. Offline capture is an observation or queued intent only: no availability, reservation or movement until committed. Replay revalidates scope, access and revision; contradictory or revoked intent is refused or quarantined. A duplicate scan never repeats an issue.
- **Import and export.** Import stages and validates, shows errors and duplicates, then commits through ordinary commands with a receipt per row; it never overwrites balances. An opening import needs an empty account. Format `inventory-import/1`: opening and receipt rows are `NewStock` plus `sourceRef`; count rows are `locationId, profileId, lotCode?, serialCode?, quantity, unit, observedAt`; CSV columns use the same names. Export is UTF-8 CSV or versioned JSON with exact quantities, ISO timestamps, source and as-of revision, and formula-safe cells. It has no public URL and re-checks access on download.
- **External authority.** Selectable per account only when the provider proves every guarantee needed by the enabled functions; evidence-only connectors never become authority. Local positions are labelled projections with provider revision and verification time. Persist action and key before the call, verify before exposing a commitment, read back unknowns and never let an older revision replace a newer one. Cutover freezes writes, maps identities and live commitments, verifies the sole writer and activates a new authority revision; failure stays frozen until one authority is verified.
- **Anonymous availability.** Only with `inventory.public-availability`: `getAvailability` for an anonymous caller returns `{ profile, state: 'available'|'unavailable'|'unknown' }` with no quantity, location or account. There is no anonymous browse or reservation.

### Atomicity, idempotency and concurrency

Command, movements, reservation change, receipt, account revision, required evidence intent and outbox entry commit together or not at all, in one database transaction with locks on the affected positions and allocations. Concurrent claims on the same stock cannot both succeed. Independent accounts do not block each other; transient contention is retried a bounded number of times, then `inventory.busy`. Cross-account or external work is separate legs, each with its own operation identity, evidence, deadline, state and compensation; one leg's receipt never implies the others. Idempotency receipts are kept at least 30 days and longer while the action or retention requires; after disposal an old key still cannot repeat a movement.

### Jobs, retry and timeouts

Imports, exports, large recall traces, provider reconciliation and authority cutover are jobs with the `JobState` values above. Each committed unit is checkpointed. Cancellation stops only uncommitted work and reports prior effects. Transient failures retry with the same key, backing off from 1 second to 5 minutes, at most 10 automatic attempts before a visible case. Unknown outcomes stay fenced until resolved. One job runs per account and purpose under a revision-fenced lease; an expired lease is recovered and its effects verified. An interactive call that cannot finish within 5 seconds returns `pending` or `unknown`.

### Scheduled work

| Task | `every` | Does |
|---|---|---|
| `inventory.expire-reservations` | `* * * * *` | Records expiry and frees allocation; expiry is already enforced on every read and command |
| `inventory.alerts` | `* * * * *` | Expiry warnings, replenishment thresholds, count reminders; obsolete reminders are skipped |
| `inventory.recover` | `* * * * *` | Retries jobs and provider reconciliation, recovers leases |
| `inventory.relay` | `* * * * *` | Delivers outbox events and audit evidence |

Run `tasks` with the host's one scheduler. Missed maintenance is coalesced; expiry processing is never skipped.

### Errors

Codes are `inventory.<suffix>`; message keys are `inventory.error.<suffix>`; `inventoryErrorCatalogue` follows Error Normalisation schema 1. A pre-commit refusal has no effect; if commit or dispatch is possible the status is `unknown`. Errors never carry secrets, raw dependency messages, hidden identifiers or policy detail.

| Suffix | Category; retry | HTTP | Meaning |
|---|---|---|---|
| `invalid-input`, `invalid-unit`, `precision`, `invalid-tracking`, `invalid-tag` | invalid; after correction | 400 | Malformed or incompatible value; names the field |
| `unauthenticated` | unauthenticated; after sign-in | 401 | No caller |
| `denied`, `assurance-required`, `procedure-required` | forbidden; after grant, step-up or procedure | 403 | Authority or prerequisite missing |
| `not-found`, `context-invalid` | not_found; no | 404 | Absent or not visible; existence is not disclosed |
| `stale-revision`, `key-conflict`, `duplicate-serial`, `invalid-transition` | conflict; refresh, then a new action | 409 | Same key only for identical input |
| `insufficient-stock`, `reservation-expired`, `reservation-blocked`, `stock-held` | conflict; after refresh or release | 409 | Permitted quantity or restriction only |
| `invalid-evidence`, `source-stale`, `genealogy-conflict`, `variance-unresolved`, `transfer-disputed` | conflict; after correcting evidence | 409 | Evidence or integrity conflict |
| `authority-conflict` | conflict; no | 409 | Writer is not the account's authority |
| `provider-unsupported` | invalid; no | 400 | Provider cannot meet the function |
| `provider-unavailable`, `configuration-unavailable`, `time-untrusted`, `storage-unavailable`, `audit-unavailable`, `source-unavailable` | unavailable; same key later | 503 | Required dependency |
| `limit-exceeded`, `busy` | throttled; bounded, same key | 429 | Capacity |
| `outcome-unknown` | unclassified; read back | 202 | Read the action or replay the same key |
| `unexpected` | internal; read back | 503 | Correlation reference only |

### HTTP

JSON under `/api/inventory/v1`, present only with `http: true`. The server derives the context from `resolveCaller`; browsers never send scope, actor or policy. Bodies are the method input, including `command`; an `Idempotency-Key` header, if sent, must equal `command.operationKey`. Responses are the `QueryResult` or `CommandResult` envelope, `Cache-Control: no-store`; refusals are RFC 9457 problem details with the code. Success is 200, or 201 for a new record; `pending` and `unknown` are 202 with `Location: /api/inventory/v1/actions/{id}`; otherwise the table above. Never infer a stock outcome from the status alone. Unknown fields, wrong content types and invalid versions refuse. JSON bodies are at most 256 KiB and 100 lines, except import content, at most 10 MiB. Pages default to 50 and hold at most 200 items; cursors bind scope, filters, sort and snapshot; no unrestricted totals or cross-tenant joins. Genealogy is at most 10 levels and 1,000 nodes per request. The Nuxt client `useInventory()` exposes exactly the HTTP methods with the same shapes.

### Events

```ts
interface InventoryEvent {
  eventId: ID; type: InventoryEventType; version: 1; scope: Scope; accountId: ID
  aggregate: Ref; aggregateRevision: string; effectiveAt: Instant; recordedAt: Instant
  correlationId?: ID; causationId?: ID
  data: { source?: Ref; obligation?: Ref; movementIds?: readonly ID[]; reservationId?: ID; status?: string
    quantities?: readonly { profileId: ID; quantity: Decimal; unit: string; disposition?: Disposition; category?: Category }[] }
}
```

`InventoryEventType` is `inventory.` followed by: `account-changed`, `authority-changed`, `stock-received`, `stock-issued`, `stock-returned`, `stock-moved`, `transfer-dispatched`, `transfer-received`, `transfer-disputed`, `stock-adjusted`, `stock-reclassified`, `reservation-created`, `reservation-amended`, `reservation-released`, `reservation-expired`, `reservation-consumed`, `reservation-blocked`, `hold-placed`, `hold-released`, `conversion-committed`, `genealogy-changed`, `tag-changed`, `count-submitted`, `stock-reconciled`, `discrepancy-opened` or `replenishment-needed`.

Each names a committed change. Delivery is at least once and ordered per aggregate; consumers deduplicate by `eventId` and `aggregateRevision`, never regress, and fill gaps by reading Inventory. Transport custody is not consumer completion. Events carry no cost, raw scan or personal data. `replenishment-needed` is a threshold crossing, not an order.

### Accountable evidence

```ts
interface InventoryAuditFact {
  sourceEventId: ID; type: string; version: 1; scope: Scope; actor: Ref; target: Ref; action: InventoryOperation
  outcome: 'attempted'|'denied'|'authorised'|'pending'|'committed'|'failed'|'unconfirmed'
  occurredAt: Instant; correlationId: ID; policy?: readonly Ref[]; procedure?: Ref; revisions?: readonly Ref[]
  facts?: Readonly<Record<string, string>>     // safe quantity and classification facts
}
```

`type` is `inventory.<name>`. Names: `access-denied`, `protected-read`, `export-disclosed`, `account-changed`, `settings-changed`, `authority-changed`, `stock-command`, `reservation-command`, `transfer-acknowledged`, `hold-changed`, `observation-corrected`, `count-adjudicated`, `adjustment-approved`, `adjustment-committed`, `reconciliation-resolved`, `import-committed`, `job-control`, `recovery`, `disposition`. All mutations, refused high-risk requests, cost and trace reads, exports and administration emit evidence. High-risk commands and sensitive disclosures require Audit's accepted receipt first; ordinary commands commit the evidence intent in the outbox atomically, or refuse. Audit owns custody; Inventory never fabricates a receipt.

### Diagnostics

Codes `inventory.<name>`: `startup`, `shutdown`, `recovery-completed` (info); `command-rejected`, `contention`, `outbox-retry`, `capacity-limited` (warn); `migration-refused`, `dependency-unavailable`, `commit-unknown`, `source-conflict`, `provider-timeout`, `job-failed`, `integrity-failure` (error). Repeated diagnostics are rate-limited, and none carries credentials, raw labels, cost or personal data.

```ts
interface InventoryDiagnostic { eventId: ID; code: string; severity: 'info'|'warn'|'error'; occurredAt: Instant; correlationId?: ID
  operation: InventoryOperation | 'lifecycle'; scopeRef?: Ref; durationMs?: number; result?: string; dependency?: string }
```

### Contributions

```ts
interface InventoryContributions {
  permissions: readonly { name: InventoryPermission; risk: 'low'|'medium'|'high'|'critical'; effect: 'view'|'change'; description: string }[]
  settings: readonly ConfigurationSettingDeclaration[]   // Configuration's published type
  errors: unknown                     // Error Normalisation catalogue, schema 1
  events: readonly InventoryEventType[]; audit: readonly string[]
  tasks: InventoryRuntime['tasks']; migrations: readonly { id: string }[]
  help: string; messages: string      // package resource directories
  policy: readonly Definition[]       // Policy's published definition type
  sources: { reporting?: ReportSource; search?: SearchSourceProvider; privacy?: SourceOwnerPort }   // Reporting, Search, Privacy
}
```

It declares the items above and these optional source contributions, each implementing the consumer's published source interface: reporting measures (Reporting), exact tag, lot, serial and product search within authorised scope (Search), and rights, hold and disposal execution (Privacy). Cost, restricted evidence and out-of-scope identifiers are never indexed. Cached values are advisory summaries for at most 30 seconds, invalidated on commit; reservations, serial eligibility, protected access and external stock are never cached.

### Limits and performance

The reference workload per installation is 100 concurrent operators, 1,000,000 movement rows, 100,000 active positions, and 20 stock writes and 100 scoped reads a second for 15 minutes. Targets: availability and position pages p95 at most 500 ms; native reservation and scan commits at most 1 s. Alert when the oldest undelivered event is 5 minutes old.

## Permissions

Declared to Authorisation as `resource:action`. Risk and effect below are Inventory's declaration; the resource type is the part before the colon and the owning group is the record's. No role is hard-coded, and custody, barcode, device, title claim, payment or platform operation grants nothing.

| Permission | Risk | Effect |
|---|---|---|
| `inventory:read` | low | view accounts, positions, holds, transfers, replenishment |
| `inventory.availability:read` | low | view availability |
| `inventory.history:read` | medium | view movements |
| `inventory.genealogy:read` | medium | view lineage |
| `inventory.reservation:read` | low | view commitments |
| `inventory.report:read` | medium | view reports |
| `inventory.case:read` | medium | view exceptions |
| `inventory.cost:read` | high | view cost evidence |
| `inventory.reservation:manage` | medium | change commitments of authorised obligations |
| `inventory:receive`, `inventory:issue`, `inventory:scan` | medium | change |
| `inventory:count`, `inventory.tag:manage` | medium | change |
| `inventory:transfer`, `inventory:convert`, `inventory:import` | high | change |
| `inventory.hold:manage`, `inventory:reconcile`, `inventory:adjust`, `inventory:manage` | high | change |
| `inventory:export`, `inventory.authority:manage` | critical | change |
| `inventory:operate` | high | change; redacted health and recovery, no stock data |
| `inventory.source:intake`, `inventory.worker:run` | high | change; workload identities only, never a person or browser |

Every command, query, download, job unit and offline replay checks current access; a stale grant is never reused. Cross-account work needs rights on each account, and cross-tenant work exchanges only the minimum authorised evidence.

### Assurance and procedures

Authority cutover, cross-tenant transfer, Asset conversion, material adjustment override, destructive disposition, sensitive bulk export and weakening of configuration require phishing-resistant authentication within the last 10 minutes, else `inventory.assurance-required`; service callers need equivalent verified workload authority and any required human procedure evidence. For corrections, write-offs, restricted goods, cross-tenant transfer and authority change, Inventory asks `policy`. When the decision requires a procedure, Inventory returns `pending` or `inventory.procedure-required`, obtains a `workflow` outcome bound to the same operation, revision and digest, names the initiator and performer as participants so that the route's separation of duties applies to them, accepts only a current approved outcome with its stage proofs, uses it once and re-checks access before committing. `unknown` or conflicting policy refuses; a confirmed absence of a condition adds none. No route bypasses these checks.

### Privacy and security

Rows are isolated by tenant and owning group with transaction-local context and a runtime role that cannot bypass row security. Data is encrypted in transit and at rest, including backups, and stays in the account's region. Barcodes, provider data and CSV are untrusted input; labels are never executable. Only identity references and minimum evidence are stored; operators are not location-tracked beyond their attributed observations. Retention follows the account's verified profile: six years after closure is the proposed default for movements and history, subject to applicability; scan-only observations 90 days after reconciliation. Legal holds override disposal; privacy redaction keeps permitted quantity history and correction links. Nothing is destroyed without verified authority. No legal compliance or certification is implied.

## Screens

Optional, enabled with `presentation: true`. Each screen uses only the methods above, so a host may replace any of them. Set a path to `false` in `inventory.presentation.paths` to omit it, or override wording by message key.

| Path | Purpose | Methods | Help and message family |
|---|---|---|---|
| `/inventory` | Totals by compatible unit, prioritised exceptions, freshness and authority | `getPositions`, `getAvailability`, `getReport`, `getReplenishment` | `overview` |
| `/inventory/stock` | Search and detail; receive, issue, return, hold, transfer, convert | stock commands, history, holds | `stock` |
| `/inventory/reservations` | Requested, allocated, remaining, expiry, blocked | reservation methods | `reservations` |
| `/inventory/operator` | Task-first scan and confirm, manual fallback, local work list | `identifyTag`, `recordScan`, commands | `operator` |
| `/inventory/trace` | Lineage, carriers, recall scope | `getGenealogy`, `manageTag`, `manageCarrier`, `placeHold` | `trace` |
| `/inventory/transfers` | Dispatched, received, outstanding, acknowledgements | transfer methods | `transfers` |
| `/inventory/counts` | Full, cycle and blind counts, recount, variance | count methods, `resolveCase`, `adjust` | `counts` |
| `/inventory/exceptions` | Unknown actions, conflicts, blocked stock, stale providers | `listCases`, `resolveCase`, `getAction`, `reconcileProvider` | `exceptions` |
| `/inventory/reports` | Measures, import preview, export | `getReport`, import and export methods, `getCostEvidence` | `reports` |
| `/inventory/settings` | Accounts, profiles, locations, settings, authority, health | account, settings and health methods | `admin` |

Help topics are `inventory.<family>`, plus `inventory.integration`, `inventory.security` and `inventory.recovery`, in `help/`. Messages are in `i18n/` with a complete en-GB catalogue: `inventory.<family>.*`, `inventory.error.*`, `inventory.status.*`, `inventory.event.*`, `inventory.permission.*` and `inventory.setting.*`. BCP 47 selection falls back to en-GB; product and evidence content is never translated as fact. Help and Localisation are optional; essential instructions stay on screen.

### Interaction and accessibility requirements

Screens use UI components and Theme Manager's theme, meet WCAG 2.2 AA, and work by keyboard, touch and screen reader from 320 to 1920 CSS pixels, with RTL, zoom, reduced motion and forced colours. Routine operator targets are at least 44 × 44 CSS pixels. Quantities always show units, with on-hand, available, reserved and unavailable labelled separately. Loading, empty, denied, unavailable, stale, conflict, pending, unknown and committed are distinct states; a recognised scan is never shown as a committed movement. Recoverable errors keep entered values; context change and sign-out clear protected data. Scanning supports camera 1D and 2D, keyboard wedge and manual entry; no gesture, camera, colour, sound or vibration is mandatory. The operator application is installable on Android, over cellular or managed Wi-Fi. Offline queuing is available only where the device supports an encrypted bounded store; queued work reads "Waiting to sync — not recorded".

## Headless surface

Any screen or client must:

- show units, authority, freshness and as-of revision with quantities;
- treat availability as advisory and hold stock only through a reservation;
- show `pending` and `unknown` as such, offer read-back with the same key and block repeat activation;
- supply `expectedRevision` or `positionRevision` from what the person actually saw, and handle `stale-revision`;
- never reveal expected quantities to a blind counter;
- distinguish observation, queued intent, acceptance and commitment;
- meet step-up and procedure requirements rather than hide them.

## You will hit this

- A `Context` you build yourself is refused; use `contextFor`.
- Quantities are strings. `"1.50"` and `1.5` are refused; send `"1.5"`.
- Identifiers Inventory issues are canonical lower-case UUIDs. Operation keys are 1–128 ASCII characters.
- Consuming a reservation needs `inventory:issue`, not just `inventory.reservation:manage`.
- Accounts refuse commands until `inventory.policy-ref` and `inventory.retention-profile` are set.
- Returned stock is quarantined until accepted.
- A reservation expires at its instant even if the expiry task has not run.
- Unreserved issue cannot take reserved stock, and a hold blocks an existing reservation.
- A count does not change stock.
- `unknown` is not failure. Retrying with a new key can duplicate real work.

## Inter-artefact relationships

Direction is who calls whom. "Data" means information exchange with no package or runtime dependency.

| Artefact | Relationship | Exchanged | When unavailable |
|---|---|---|---|
| IAM Integration, Clock, Configuration, UUID Generator, Error Normalisation, Audit, Logging, Message Queue, Product, Policy, Workflow, Integrations, Privacy, Legal Compliance, Storage, Caching, Notifications | Inventory consumes | As the ports above | As the Host passes table |
| Scheduler or host worker | Triggers Inventory | `tasks` | Expiry still enforced; alerts and delivery wait |
| Booking | Booking calls the facet | Obligation, lines, expiry, receipts | Booking cannot claim a stock hold |
| Order, Checkout, Shopping Basket, Pricing | Consumer calls Inventory | Availability, reservation, issue, return | Native stock continues |
| Warehouse | Warehouse calls Inventory as a registered service acting for the initiating person | Receipts, issues, moves, returns, counts, tags; one stable key per posting, read back before retry | Warehouse keeps its physical record and reports the discrepancy |
| Manufacturing | Calls Inventory; supplies `ProductionEvidence` (data) | Reservation, issue, transfer, conversion, scrap, holds, genealogy | Conversion needing evidence refuses |
| Logistics | Data: custody and transport facts as `SourceEvidence` or command evidence; consumes Inventory events | Scoped, versioned facts | Affected completion refuses; other stock work continues |
| Quality | Calls Inventory or supplies evidence | Holds, releases, disposition evidence | Held stock stays held |
| Asset | Calls Inventory; data: activation and deactivation evidence | Serialised-unit reservation, removal, receipt, compensation; Asset verifies with `getAction` and `getTransfer` | Conversion stays fenced |
| Accounting | Consumes events and cost evidence | Quantities, cost drivers, references; no valuation | Stock continues |
| Observability | Reads redacted health through `getHealth` | Readiness, integrity, queue age, conflicts, expiry lag, job and latency measures without private labels | Stock continues |
| Reporting, Search | Consume source contributions | Measures and search projections | Native queries unaffected |
| UI, Theme Manager, Help, Localisation | Presentation | Components, theme, resources | Headless use unaffected |

Order of composition: database and migrations; identity, access, time, identifiers, configuration, audit, diagnostics and transport; Product and Policy; Inventory; then optional contributions and consumers. There is no dependency cycle: no provider above calls Inventory through a port Inventory depends on.

## Provider and consumer reconciliation

Reconciled against the providers' and consumers' published `CONTRACT.md` files (see [RESOURCES.md](RESOURCES.md)). These are target contracts: an adapter is accepted only against the provider's implemented contract. Every mapping fails closed. A refusal stays a refusal, and a pending, partial, stale or unrecognised answer is never positive.

`/adapters` types every provider import. Where a provider's `Ref` names its origin `source`, the adapter maps it to `owner`. Where a provider omits `installationId`, the adapter takes it from the composition.

### Providers

| Port | Published operations | Mapping and rules |
|---|---|---|
| `resolveCaller`, `decide` | IAM Integration `SharedIAM` | Same names and arguments. `Caller` is the subset Inventory reads; `decisionRef` is carried as the reference's `id`. Until IAM Integration publishes the combined ports, the host binds Authentication and Authorisation to the same shapes and refuses when it cannot establish every field |
| Permission declarations | Authorisation `registerPermissions` | `owner: 'inventory'`; `name`, `risk`, `effect` and `description` as under *Permissions*; `scopes: ['tenant']`, and `['installation','tenant']` for `inventory:operate`; `publicEligible` only for `inventory.availability:read`; `guestEligible: false`; `delegable: true` except for `critical` and workload permissions; `ownerDelegable: false`; `facts: {}`. A `critical` permission is never granted to a service identity |
| `clock` | Clock `ClockPort.now()` | `now` is Clock's. Clock publishes no assurance operation: the host supplies `assurance` from Infrastructure's time evidence, and absent evidence is `unknown` |
| `uuid` | UUID Generator `generateUuid` | See *UUID Generator dependency binding* |
| `configuration` | Configuration `resolveScopeEffective` and `ResourceSettings` | `effective` uses `atomicRequired: true`, under Inventory's registered service identity; `resource` maps to `{ tenantId, ownerGroupId, owner: 'inventory', type, id }` through `resolveEffective`. `validUntil` is the observation time plus `inventory.provider-freshness-seconds`. `change` runs as the initiating person: `requestChange` with `requestId` = `operationKey`. `applied` maps to `applied`; `accepted` and `pending` to `pending`; `rejected`, `cancelled`, `expired` and `conflicted` to `rejected`; `unknown` is reconciled by the same `requestId` |
| Setting and resource registration | Configuration `ConfigurationSettingDeclaration`, `registerResourceContext` | Each declaration has `owner: 'inventory'`, `version: 1` and a validator. Inventory registers `stock-account` and `stock-profile` with `fallback: 'group'`, `contractVersion: '1'`, a read-only `qualify` and its own `validate` |
| `audit` | Audit `submit`, `reconcileReceipt` | `source: 'inventory'`, `type: 'inventory.<name>'`, `version: 1`; `target` is `{ owner: 'inventory', type, id, revision }`; `policy`, `procedure` and `revisions` become `references`. `reconcile` calls `reconcileReceipt` when a fingerprint was returned, and otherwise submits again under the same `sourceEventId` |
| `diagnostics` | Logging `submit` | `version: 1`, `eventId`, `code`, `severity` and `occurrenceTime` carry over; `operation` becomes `context.operation`; `category` is `operational`. The host gives the adapter its approved classification, purpose, retention, disclosure and preservation references |
| `events` | Message Queue `ProducerTransport` | `Claim` has `producer: 'inventory'`, tenant scope, `eventId`, `eventType`, `schemaVersion: 1`, `occurredAt`, `committedAt`, the event as `payload` and the outbox sequence as `checkpoint`. The adapter supplies `verifyCommitted` and `checkpoint` over the outbox. `not-found` on reconciliation is `unknown` |
| `policy` | Policy `registerDefinitions`, `evaluatePolicy` | Inventory contributes definition `inventory.stock-operation` with outcomes `allow` and `refuse`, `absence: 'permitted'`, and facts from `PolicyFacts`; the host supplies route references and the retention class. `resolved` maps to its outcome; `no_applicable_policy` to `not-applicable`; every other status to `unknown`. Each required procedure maps to its `route` and its `independent-approver` parameter; `revisions` to `rules` |
| `workflow` | Workflow `requestApproval`, `getOutcome` | `SourceBinding` is `{ source and subject: operationRef, operationKey, requestId: operationRef.id, digest, profile: 'sha256-v1', participants }`; `RequirementEvidence` carries the Policy rules as `policyRevisions`, the requirement as `requiredRoutes` and `applicability: 'required'`. Only disposition `approved` with qualification `current` is `completed`; `pending` is `pending`; `invalid` or a rejected disposition is `refused`; anything else is `unknown` |
| `integrations` | Integrations `getOperationCapabilities`, `submitProviderOperation`, `getAttempt`, `reconcileAttempt` | Operations are named `inventory.<operation>`. `idempotent` and `readBack` give the `idempotency` and `read-back` guarantees. Integrations states no other guarantee: `exclusive-quantity`, `stable-identity` and `hold-expiry` come from the reviewed operation schema registered for that connection, verified when authority is activated. An unproven guarantee is absent. `verified` is technical evidence; Inventory reads back before committing |
| `constraints` | Legal Compliance `holds`, `qualify` | `retain` and `dispose` call `holds`; any current hold refuses. `disclose` and `move` call `qualify`: `permitted` or `not-applicable` is `allow`, `restricted` is `refuse`, anything else is `unknown`. Privacy instructions arrive through the privacy source |
| `files` | Storage `storageFor('inventory')` | Used unchanged; disposal needs a current instruction |
| `cache` | Caching `CacheHandle` | Namespace `inventory.advisory`, at most 30 seconds, tagged by account and invalidated on commit |
| `notices` | Notifications `submitNotice` | `purpose` is the event type, `idempotencyKey` the `eventId`, `source` the subject and its revision. The host configures the audience and expiry per account. `accepted` or `held` is accepted custody, not delivery |
| `products` | Product `validateSelection` | Gives the pinned revision, unit, tracking (only the four values of `ProductFacts`) and holds. See *Not yet resolvable* |

Policy, Workflow, Integrations and IAM Integration publish these operations only within facets written for other consumers. Inventory uses the same operation names and shapes and needs no change to them; each provider must admit Inventory as a registered caller when its full contract is published.

### Audit definitions

`contributions.audit` names are registered as Audit event definitions. The host supplies policy, classification, purpose and retention values.

| Names | Family | Capture tier |
|---|---|---|
| `access-denied` | 2 | `standard` |
| `protected-read` | 7 | `critical` |
| `export-disclosed` | 7, 8 | `critical` |
| `authority-changed` | 4, 12 | `critical` |
| `adjustment-approved` | 5 | `critical` |
| `disposition` | 8 | `critical` |
| `account-changed`, `settings-changed` | 4 | `controlled` |
| `hold-changed`, `count-adjudicated`, `transfer-acknowledged` | 5 | `controlled` |
| `observation-corrected`, `import-committed` | 5, 8 | `controlled` |
| `reconciliation-resolved` | 5, 12 | `controlled` |
| `recovery` | 13 | `controlled` |
| `stock-command`, `reservation-command`, `adjustment-committed` | 5 | `standard` |
| `job-control` | 13 | `standard` |

A command that needs prior evidence waits for the accepted receipt whatever the tier of the names it emits.

### Consumers

**Booking.** `/adapters` exports `bookingCommitment(runtime)`, which satisfies Booking's `inventory.commitment` port. Booking's `resource` is a `stock-profile`; its quantity is a number, accepted only if its shortest decimal form is a valid quantity that converts back to the same number; the unit is the profile's base unit; the obligation is `obligationRef`, or else Booking's reservation.

| Booking operation | Inventory | Reply state |
|---|---|---|
| `check` | `getAvailability` | `eligible` or `refused` |
| `hold` | `reserve` with `partial: false` and `expiresAt` = Booking's `expiry` | `held` |
| `confirm` | `renewReservation` to the interval's end | `confirmed`; refused if beyond the effective reservation maximum or no longer eligible |
| `change` | `amendReservation` | unchanged state |
| `release`, `compensate` | `releaseReservation` of the whole remainder | `released` or `compensated`; refused after issue, which needs a return |
| `read-back` | `getReservation`, found by obligation | current state |

Each call obtains its `Context` from `contextFor` with the request's caller, and Inventory decides access again. Confirmation reserves and never consumes. A committed result is `verified`; rejected is `refused`; `pending` and `unknown` carry over.

**Asset.** `/adapters` exports `assetOwnerEvidence(runtime)`, which satisfies Asset's `ownerEvidence.verify`. `receipt` is an Inventory action ID; verification reads `getAction` and, for a transfer, `getTransfer`, and never calls back into Asset. It is `verified` only when the action is committed and its subject, scope and kind match: `reserve` with a reservation, `release` with an issue, `accept` with a receipt, `cancel` with a release, `compensate` with a return or compensating movement. `sourceRevision` is the action's revision.

**Accounting.** Inventory calls nothing. A host intake turns movement events into `handleSourceFact`: `ownerRef` names the movement, `factKind` is `quantity`, or `cost` for cost evidence read with `inventory.cost:read`, with the movement's revision, effective date, quantity and unit. Accounting owns recognition and digest rules.

**Reporting, Search, Privacy.** `contributions.sources` implements Reporting's `ReportSource` (quantities, movements, variance and ageing, never converted across units), Search's `SearchSourceProvider` (exact tag, lot, serial and product; no cost or restricted evidence) and Privacy's `SourceOwnerPort` (coverage, restriction, export and disposal, with holds honoured and history kept where required).

**Warehouse, Manufacturing, Logistics, Order, Checkout, Shopping Basket, Pricing.** None publishes a stock-facing interface, so there is nothing to map. They call `InventoryService` or consume its events as described under *Inter-artefact relationships*, and their contracts must conform to this one.

### Not yet resolvable

| Item | What is missing | Until then |
|---|---|---|
| Product facts | Product publishes no read of unit conversions, physical or virtual classification, or kit components (`ProductFacts`) | `products` cannot establish a new stock profile, so `setStockProfile` refuses `inventory.source-unavailable`. Product must publish these facts |

## Lifecycle, shutdown and recovery

`initialise` verifies schema version, runtime role, settings declarations, required providers and time, then recovers leases; the affected feature stays unavailable until it passes. `shutdown` stops admission, checkpoints jobs and closes resources; the host closes its pool. Recovery target for native operation: recovery point at most 15 minutes, recovery time at most 4 hours. Restore into an isolated target, reapply holds and erasures, reconcile ledger, reservations, serial uniqueness, outbox, provider and pending actions before promotion, and report the actual recovery point and unknowns. Inconsistency fences the affected accounts only.

## Compatibility, versioning and deprecation

Types, methods, HTTP routes, error codes and event schemas are versioned together. Compatible changes add optional fields, methods, events, codes or reasons; consumers must tolerate these and unrecognised status values as not usable. Removing, renaming, narrowing or changing meaning needs a new major contract version, a migration note and an overlap period, with prior events still replayable. Database migrations are forward, rehearsed and fence writes during incompatible transitions. The Booking-facing types and method signatures are unchanged from the earlier 1.0.0-target proposal; the obligation to obtain `Context` from `contextFor` and the canonical permission names are now stated.

## Contract-conformant substitutes

```ts
function createInventorySubstitute(seed: {
  accounts?: readonly Account[]; profiles?: readonly StockProfile[]; positions?: readonly Position[]
  now?: () => Instant; decide?: InventoryBindings['decide']; faults?: Partial<Record<InventoryOperation, 'rejected'|'pending'|'unknown'|'unavailable'>>
}): Pick<InventoryRuntime, 'service'|'contextFor'>
```

It refuses to start outside test configuration. A substitute, supplied or hand-written from this document, must show: exact decimal handling; all-or-none and partial reservation; concurrent claims never exceeding stock; expiry at the instant; blocked reservations; same-key replay and changed-input conflict; stale revision; scope and permission refusal without disclosure; blind-count suppression; `pending`, `unknown` and read-back; and no success while a required provider is absent. It is not evidence of real persistence or provider acceptance.

## Consumer obligations

Resolve callers on the server; use only public imports; keep one stable operation key per intent; reconcile before retrying; treat availability and projections as advisory; store references and receipts, not a second stock ledger; deduplicate events; supply truthful, attributed source evidence; and never treat another owner's success as a stock movement or a stock result as another owner's success.

## Acceptance and verification

Acceptance requires, with real PostgreSQL and conforming providers:

- every method, HTTP mapping, record, transition, setting, permission, error, event, task and contribution above;
- receive 12, race two reservations for the last 3 and commit no more than 3, with exact balances after release, partial consumption and return;
- blind and cycle counts with intervening movement; lot holds blocking descendants; bounded trace reporting unresolved locations;
- the material flow from billet receipt through machining, subcontracted coating, packing and finished receipt, preserving quantity and genealogy;
- interrupted and rejected transfers and Asset conversion without two usable copies;
- external timeout, duplicate, out-of-order and failed cutover without a second authority;
- foreign-tenant identifiers, revoked roles, direct API bypass, lost-device replay and stale approval refused without leakage;
- crash before and after commit, outbox retry, unavailable Audit, Clock and Configuration, capacity limits and isolated restore, with the workload, latency and recovery targets measured;
- a headless consumer and a Nuxt host using only this document within the 50-line ceiling;
- when presentation is selected, accessibility, responsive and Android operator journeys reviewed by the owner.
