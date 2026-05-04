# Architectural Issues Tracker

Living document of all architectural smells, vestigial code, and structural issues found across multiple independent review rounds. Updated as new issues are discovered and existing ones are addressed.

**Status legend:**
- `NEW` — found but not yet planned or fixed
- `IN_PLAN` — covered in `~/.claude/plans/cozy-mapping-yao.md`
- `FIXED` — resolved
- `WONTFIX` — intentional or out of scope

---

## Engine / Runtime

### E1 — Decision/completed lifecycle is vestigial
**Status:** `FIXED` (Phase 1) **L2**
**Files:** `apps/api/src/engine/orchestrator.ts:180-238`, `postgres-effect-handler.ts:141-180`, `db/schema.ts:43-58`
A blueprint should never be marked `completed`. The `onCompleted` effect handler, `decision` column, `'completed'` blueprint status, and `blueprint_completed` SSE event are leftover from a removed decision-node architecture. Causes audit data loss when nodes fire after `onCompleted` clears the gate mid-tick.

### E2 — `__nodeStateMap__` magic key in JSONB
**Status:** `FIXED` (Phase 3.1) **L4**
**Files:** `apps/api/src/engine/postgres-state-store.ts:28,44,62`, `handlers/blueprint-helpers.ts:12`
Per-node runtime state (SMA buffers, rate limiter timestamps, delay schedules) is jammed into `node_states` JSONB under a magic prefix. Required filter logic in multiple places. Should be its own column.

### E3 — Multiple sources of truth for "is blueprint running"
**Status:** `FIXED` (Phase 3.2) **L2**
**Files:** `engine/orchestrator.ts` (blueprints Map), `engine/feed-bridge.ts` (activeBlueprints Set), `executor/blueprint-execution-gate.ts` (gateEntries Map), `db/schema.ts` (status column)
4 places track the same state. Drift between them caused historical race condition bugs.

### E4 — Execution gate is a module-level singleton
**Status:** `FIXED` (Phase 3.3) **L4**
**File:** `apps/api/src/executor/blueprint-execution-gate.ts:6`
Global `Map<string, GateEntry>`. Tests need `resetBlueprintExecutionGate()` between cases. Should be a property on `Runtime`.

### E5 — `_runtime` and `runtimeBootstrapState` are module-level singletons
**Status:** `NEW` **L4**
**File:** `apps/api/src/engine/runtime.ts:58-94`
Module globals with mutable getters/setters. Couples all `getRuntime()` callers to a single instance. Hard to test.

### E6 — `nodeStateMap` mutated by reference, persisted at a distance
**Status:** `NEW` **L2**
**File:** `apps/api/src/engine/orchestrator.ts:169-176`
`evaluateBlueprint` passes `bp.nodeStateMap` by reference into `runDAG`, which mutates it during evaluation, then `saveStates` persists the mutation. Mutation-at-a-distance — no clear ownership of when state changes are durable.

### E7 — Composite "source:key" string parsing scattered
**Status:** `IN_PLAN` (Phase 4.2 — partial; only types `Tick.source`, doesn't fix the parsing) **L4**
**Files:** `apps/api/src/engine/orchestrator.ts:108-114`, `feed-bridge.ts:156-164`
Manual `indexOf(':')` parsing in multiple places. Should be a typed `{ source, key }` tuple throughout.

### E8 — `Tick.source` is a magic string
**Status:** `IN_PLAN` (Phase 4.2) **L4**
**File:** `apps/api/src/engine/interfaces.ts:8`
`source: string` with valid values listed in a comment. Should be a literal union.

### E9 — `resolveProducerKey` returns empty strings for unknown types
**Status:** `IN_PLAN` (Phase 4.7) **L2**
**File:** `apps/api/src/engine/orchestrator.ts:249`
Silently disables unknown node types via `{source: '', key: ''}`. Should throw.

### E10 — `node.config` cast at every use site without spec validation
**Status:** `IN_PLAN` (Phase 4 — generic) **L3**
**Files:** `apps/api/src/engine/orchestrator.ts:195,208,219`, `executor/order-executor.ts:61-70`, multiple node spec extractConfig functions
Every consumer site reimplements `node.config as { ... }`. Node specs have `configSchema` but it's only used at validation time, not runtime dispatch.

### E11 — `node.role` function form is dead code
**Status:** `NEW` **L4**
**Files:** `packages/shared/src/nodes/spec.ts:53`, `apps/api/src/engine/orchestrator.ts:280-285`
NodeSpec allows `role` to be a function `(config, hasOutgoing) => NodeRole`, but the orchestrator only checks the static role string. Dynamic role derivation is dead at runtime.

### E12 — Promise-queue serialization pattern duplicated 4 times
**Status:** `NEW` **L4**
**Files:** `engine/orchestrator.ts:13` (tickQueue), `engine/feed-bridge.ts:21` (reconcileQueue), `executor/blueprint-execution-gate.ts` (queueGateWork), `executor/order-execution-reconciler.ts:31`
Each component manually chains `ticket = queue.then(...)`. Should be a shared `SerialQueue` abstraction.

### E13 — `userIdCache` FIFO eviction grows unbounded
**Status:** `IN_PLAN` (Phase 4.3) **L3**
**File:** `apps/api/src/engine/postgres-effect-handler.ts:25,238`
Soft eviction of 1 item when size > 500. Hot blueprints get evicted first under load.

### E14 — `getUserId` is on the effect handler instead of the runtime
**Status:** `NEW` **L4**
**File:** `apps/api/src/engine/postgres-effect-handler.ts:223-243`
The `EffectHandler` interface defines side-effect methods, but `PostgresEffectHandler` also manages user ID caching. Cross-cutting concern hidden behind the wrong interface.

---

## Order Execution

### O1 — `OrderClient` has both `placeOrder` and `submitMarketOrder` with identical signatures
**Status:** `NEW` **L4**
**File:** `apps/api/src/executor/order-executor.ts:23-40`
`placeOrder` is dead — only `submitMarketOrder` is called in execution. Vestigial interface method.

### O2 — `riskResult` JSONB column stored but never read back
**Status:** `NEW` **L4**
**Files:** `apps/api/src/db/schema.ts:85`, `executor/order-executor.ts:108-143`
Risk decision is stored on the intent but recomputed when needed instead of replayed. Schema/behavior drift.

### O3 — `orderIntents.error` field has no typed relationship to status
**Status:** `NEW` **L4**
**Files:** `apps/api/src/db/schema.ts:44`, `executor/order-intent-processor.ts:111-143`
String `error` is set independently of `status='failed'`. The relationship is implicit.

### O4 — `withBlueprintExecution` returns `false` instead of throwing or Result
**Status:** `FIXED` **L2**
**File:** `apps/api/src/executor/blueprint-execution-gate.ts:27-35`
Gate silently returns `false` when blueprint is inactive. Callers must check the return — and most don't. Silent drops.

### O5 — Order reconciliation lease has no TTL renewal/health-check
**Status:** `NEW` **L2**
**File:** `apps/api/src/executor/order-execution-attempts.ts:86-110`
`leaseOwner` + `leaseExpiresAt` implies distributed locking, but there's no renewal pattern. A crashed worker leaves stale leases until age check kicks in.

### O6 — `OrderIntentProcessor.inFlight` map conflates dedup AND sequencing
**Status:** `NEW` **L4**
**File:** `apps/api/src/executor/order-intent-processor.ts:226-437`
The same `inFlight` Map both deduplicates concurrent enqueue calls AND serializes execution. Two orthogonal concerns mixed together.

### O7 — `riskResult` and `status` are two sources of truth for "passed risk"
**Status:** `NEW` **L2**
**File:** `apps/api/src/db/schema.ts:84-85`
`status` tracks lifecycle, `riskResult` JSONB describes the decision. Both encode "did this pass risk" implicitly.

### O8 — Historical intent suffix hack `#historical:{id}`
**Status:** `FIXED` **L2**
**Files:** `apps/api/src/db/schema.ts:99` (unique constraint), `handlers/blueprint-handlers.ts:253-267`
The unique constraint on `(blueprint_id, node_name)` prevents retrying failed orders on the same node. The workaround appends `#historical:{id}` to the node name. Should be a proper history table.

### O9 — `RiskCheckResult` mixes decision + reason code + threshold details
**Status:** `NEW` **L4**
**File:** `packages/shared/src/blueprints/types.ts:158-173`
One type encoding three concerns. Should split into `RiskDecision` and `RiskDetails`.

### O10 — `OPEN_INTENT_STATUSES` redefined locally in multiple places
**Status:** `NEW` **L4**
**File:** `apps/api/src/executor/order-intent-processor.ts:9-11` and inline at 199, 254
Same status array redefined in multiple query builders.

### O11 — Risk rule defaults hardcoded in two places
**Status:** `NEW` **L2**
**Files:** `apps/api/src/executor/risk-engine.ts:42-49`, `db/schema.ts:183-191`
DEFAULT_RULES in code mirrors schema defaults. Two sources can drift.

### O12 — Hardcoded retry/timing constants scattered across files
**Status:** `NEW` **L4**
**Files:** `risk-engine.ts:51-52` (FILLS_LOOKBACK_DAYS=180, FILLS_QUERY_LIMIT=5000), `order-execution-reconciler.ts:17,24-26` (MAX_RECONCILIATION_AGE_MS, requeue delays), `risk-engine.ts:188` (60_000ms window)
Magic numbers everywhere with no central config.

~~### O13 — `failOpenIntentsForBlueprint` is named confusingly [PRUNED-REMOVED]~~
~~**Status:** `IN_PLAN` (Phase 4.1)~~
~~**File:** `apps/api/src/executor/order-intent-processor.ts`~~
~~"Fail-open" is a security term meaning "permit when broken". The function actually fails intents that are still pending.~~

### O14 — `restoreRunningBlueprint` is only used by `onError` after Phase 1
**Status:** `FIXED` (Phase 4.6 — recommend moving into Phase 1) **L4**
**File:** `apps/api/src/engine/postgres-effect-handler.ts:267-287`
Once `onCompleted` is removed, `restoreRunningBlueprint` has only one caller. Should be inlined.

### O15 — Duplicate "has recoverable execution evidence" check inlined multiple times
**Status:** `NEW` **L4**
**File:** `apps/api/src/executor/order-intent-processor.ts:40-48` (function), inlined again at 184-187, 309-312, 370-375
The function exists but the same condition is also inlined elsewhere.

### O16 — `verb` vs `side` naming inconsistency
**Status:** `NEW` **L4**
**Files:** `orchestrator.ts:199-201` (action.verb), `db/schema.ts` (side column), SSE events (side)
Node config stores `verb`, DB and SSE use `side`. Grep-poor.

---

## Node Specs

### N1 — `input` node duplicates `manual_button`
**Status:** `IN_PLAN` (Phase 2.1) **L4**
**File:** `packages/shared/src/nodes/input.ts`
`inputType: 'manual_trigger'` is identical to `manual_button`. `crypto_price` and `market` overlap with dedicated nodes. Pure leftover.

### N2 — Notification node has dead config fields
**Status:** `FIXED` (Phase 2.2) **L4**
**File:** `packages/shared/src/nodes/notification.ts:7-9`
`webhookUrl`, `chatId`, `botToken` no longer used (Discord removed, Telegram reads chatId from user DB).

### N3 — Webhook node is two different node types stuffed into one
**Status:** `IN_PLAN` (Phase 2.3) **L3**
**File:** `packages/shared/src/nodes/webhook.ts`
`mode: 'incoming' | 'outgoing'` switches between producer and consumer with completely different validation, role, config, runtime behavior.

### N4 — Market node declares 5 output handles that runtime ignores
**Status:** `NEW` **L3**
**Files:** `packages/shared/src/nodes/market.ts:44-51` (visual handles), `run.ts:136-149`
Market node visual spec lists output handles for price/volume/etc. but `runDAG` only emits a single `{ output, value }` pair. Visual lies about runtime capability.

### N5 — Dual dependency tracking: `subscribesTo` vs `inputBindings`
**Status:** `NEW` **L2**
**Files:** `packages/shared/src/blueprints/types.ts:8-9`, `run.ts:144-149`
`NodeDefinition` has both fields. `getTriggerDeps()` checks `inputBindings` first then falls back. Should collapse to one representation.

### N6 — Config extraction pattern duplicated across node specs with no convention
**Status:** `NEW` **L4**
**Files:** Every node's `extractConfig` (e.g., `comparison.ts:115-124`, `output.ts:56-66`, `notification.ts:30`, `logic-gate.ts:57`)
Each node uses different field names: `action`, `logicGateConfig`, `notificationConfig`. Each defines bespoke extraction.

### N7 — `edge.kind` silently defaults to `'trigger'` when undefined [PRUNED-DOWNGRADED from L2]
**Status:** `NEW` **L4**
**File:** `packages/shared/src/blueprints/convert.ts:27`
No validation that edge kind matches node input expectations. Allows silent logic errors.

### N8 — Node type string branching scattered across orchestrator + backtest
**Status:** `NEW` **L4**
**Files:** `apps/api/src/engine/orchestrator.ts:254-293`, `apps/web/src/lib/backtest-engine.ts:31-50`
Multiple sites pattern-match on `node.type` directly instead of delegating to node spec registry.

---

## DB / Persistence

### D1 — `decision` column is vestigial
**Status:** `FIXED` (Phase 1.4) **L4**
**File:** `apps/api/src/db/schema.ts:43`
Only written by `onCompleted`. To be removed.

### D2 — `completedAt` should be repurposed as `stoppedAt`
**Status:** `IN_PLAN` (Phase 1.6) **L4**
**File:** `apps/api/src/db/schema.ts:46`
Repurposed as a "last activity" marker.

### D3 — `nodeStates` JSONB has no schema validation
**Status:** `NEW` **L2**
**File:** `apps/api/src/engine/postgres-state-store.ts:23`
Cast as `Record<string, NodeRunState>` without runtime validation. Corrupted state loads silently.

### D4 — `audit_log` is a catch-all with untyped `payload` JSONB
**Status:** `NEW` **L3**
**Files:** `apps/api/src/db/schema.ts`, `executor/order-executor.ts:342-357`
Should be a discriminated union of structured event types.

### D5 — `systemManaged` field is a JSONB string marker, not a column
**Status:** `FIXED` (Phase 1.5 — being deleted) **L4**
**File:** `packages/shared/src/blueprints/types.ts:27`, `handlers/blueprint-handlers.ts:25-31`
Brittle string-based feature flag. Asymmetric: stripped on create, preserved in DB and read later in recovery logic.

~~### D6 — `orderExecutionAttempts.completedAt` column is separate from blueprints column [PRUNED-REMOVED]~~
~~**Status:** `NEW` (note for Phase 1.6)~~
~~**File:** `apps/api/src/db/schema.ts:124`~~
~~Make sure Phase 1.6 only renames the blueprints column, not this one.~~

---

## Architecture / Cross-cutting

### A1 — Backtest engine duplicates runtime DAG evaluation logic
**Status:** `IN_PLAN` (Phase 3.4) **L2**
**File:** `apps/web/src/lib/backtest-engine.ts`
Should live in `packages/shared` and reuse `runDAG` directly.

### A2 — Backtest also duplicates risk-engine portfolio/PnL calculation
**Status:** `NEW` **L2**
**Files:** `apps/web/src/lib/backtest-engine.ts`, `apps/api/src/executor/risk-engine.ts:64-116`
Independent position tracking, cost averaging, PnL math.

### A3 — `Effect.orDie` everywhere converts DB errors to process-crashing defects
**Status:** `IN_PLAN` (Phase 4.4) **L3**
**Files:** All `apps/api/src/handlers/*.ts` files
A single transient connection blip becomes a 500 with no recovery.

### A4 — `schedulePostOnboardingSwaps` timers survive process shutdown
**Status:** `IN_PLAN` (Phase 4.5) **L3**
**File:** `apps/api/src/auth/onboarding.ts:325-337`
`setTimeout` callbacks not cleaned up on shutdown.

### A5 — No typed envelope for EventBus messages
**Status:** `NEW` **L4**
**Files:** `apps/api/src/engine/postgres-effect-handler.ts:48-54,100-106,118-125`
Event publish calls infer types from message shape. No schema registry or discriminated union for the full message set.

### A6 — `stripSystemManaged` is asymmetric (strip on create, preserve on read)
**Status:** `FIXED` **L4**
**File:** `apps/api/src/handlers/blueprint-handlers.ts:25-31`
Removed from user-submitted payloads on create, but preserved in DB and checked later in recovery. Inconsistent contract.

### A7 — Time injection inconsistent — `runDAG` accepts `now`, `risk-engine` calls `Date.now()`
**Status:** `NEW` **L3**
**Files:** `packages/shared/src/blueprints/run.ts:37`, `apps/api/src/executor/risk-engine.ts:66,139-140`
`runDAG` is testable by injecting `now`, but `checkRisk` reads `Date.now()` directly. Inconsistent testability.

### A8 — `writeAudit` reimplemented in 3 different classes
**Status:** `NEW` **L4**
**Files:** `apps/api/src/executor/order-executor.ts:342-357`, `executor/order-execution-reconciler.ts:72-87`, `engine/postgres-effect-handler.ts:40-46`
Three classes implement audit logging independently. Copy-pasted code, no shared interface, no payload schema validation.

### A9 — Effect handler reaches into runtime via `getRuntime()` (circular dep)
**Status:** `NEW` **L4**
**Files:** `apps/api/src/engine/postgres-effect-handler.ts:142-149,182-189`, imports `getRuntime` from `runtime.ts`
`onCompleted`/`onError` reach into the runtime to call `unregister`/`onStop`/`clearBlueprintExecution`. Effect handler is created BY the runtime but also depends on it. Should use cleanup callbacks or events.

### A10 — Order intent status array duplicated in schema check + TypeScript
**Status:** `NEW` **L2**
**Files:** `apps/api/src/db/schema.ts:96-98`, `executor/order-intent-processor.ts:9-11`
Same status enum defined as a SQL CHECK constraint AND a TypeScript const array. Must stay in sync manually.

### A11 — `amountType` passed through interfaces but never written to DB
**Status:** `FIXED` **L4**
**Files:** `apps/api/src/engine/interfaces.ts:52`, `engine/postgres-effect-handler.ts:61`, `engine/orchestrator.ts:194-202`
`action.amountType` flows from frontend → orchestrator → effect handler but is never persisted to `orderIntents`. The executor never reads it. Pure vestigial pipe.

### A12 — Risk rules loaded per-intent without caching
**Status:** `NEW` **L3**
**File:** `apps/api/src/executor/risk-engine.ts:119`
Every `checkRisk` call queries `riskRules` table and creates defaults on miss. Should cache per user or load once at blueprint activation.

### A13 — No idempotency token for order intent creation
**Status:** `NEW` **L2**
**File:** `apps/api/src/engine/postgres-effect-handler.ts:67-78`
Uses `(blueprintId, nodeName)` unique constraint with `onConflictDoNothing`. The constraint is also why `#historical:{id}` suffix hack exists. Should use a proper idempotency key.

### A14 — Producer/consumer role dispatch duplicated across layers
**Status:** `NEW` **L4**
**Files:** `apps/api/src/engine/orchestrator.ts:254-292`, `apps/web/src/lib/backtest-engine.ts:31-50`
Orchestrator switches on `node.type` to determine producer source/key. Backtest reimplements similar dispatch. Should delegate to NodeSpec methods.

### A15 — `NodeState` vs `NodeRunState` naming collision
**Status:** `NEW` **L4**
**Files:** `packages/shared/src/blueprints/run.ts:6` (`NodeRunState`), `types.ts:63-71` (`NodeState`)
Two different types with similar names representing different concepts (runtime vs persisted). Confusing across frontend and backend code.

### A16 — `RuntimeBootstrapState` is a parallel state machine
**Status:** `NEW` **L3**
**File:** `apps/api/src/engine/runtime.ts:40-95`
Tracks `status`, `started`, `completed`, `error` independently of whether `_runtime` is null. After errors, the bootstrap state must be manually reset; failure to do so prevents retries.

### A17 — `leaseOwner` based on `api-${process.pid}` — process-scoped, not unique across host
**Status:** `NEW` **L2**
**File:** `apps/api/src/executor/order-execution-reconciler.ts` (lease owner construction)
Same machine spawning multiple API processes can collide on lease ownership. Should be `${hostname}-${pid}-${random}` or a UUID.

### A18 — Risk rules silently auto-created on first lookup
**Status:** `NEW` **L2**
**File:** `apps/api/src/executor/risk-engine.ts:54-61`
When loading rules for a user, if no row exists, defaults are inserted and returned with no logging. Race between two processes can create duplicate rows. No audit trail.

### A19 — EventBus in-memory history cap (200) is hardcoded and silent
**Status:** `NEW` **L3**
**File:** `apps/api/src/engine/event-bus.ts:8`
Capped at 200 events per blueprint. Not configurable. Chatty blueprints silently lose oldest events. No eviction policy beyond FIFO.

### A20 — Polling collectors uncoordinated (deposit-sync, snapshot-collector, swap-collector)
**Status:** `NEW` **L3**
**Files:** `apps/api/src/engine/deposit-sync.ts`, `snapshot-collector.ts`, `swap-collector.ts`
Three periodic tasks run on independent timers. They can fetch the same user's balance simultaneously, competing for Alchemy/Polymarket RPC capacity. No shared rate budget.

### A21 — Backtest doesn't validate producer outputs against node specs
**Status:** `NEW` **L2**
**File:** `apps/web/src/lib/backtest-engine.ts:22-150`
Backtest constructs `producerOutputs[nodeName] = { output: true, value: price }` without checking node spec expectations. A spec that rejects this shape passes backtest but fails live.

### A22 — `ValidationErrorCode` string literals not enforced at spec level
**Status:** `NEW` **L4**
**File:** `packages/shared/src/blueprints/types.ts:107-118`
Codes like `'Comparison missing operator'` are a string literal union, but there's no compile-time check that a given node spec's `validate()` function uses a code that's in scope for that node type. Typos surface only at runtime.

### A23 — `failOpenIntentsForBlueprint` loop has no transaction boundary
**Status:** `NEW` **L2**
**File:** `apps/api/src/executor/order-intent-processor.ts` (the failOpen function)
Loops through open intents and updates each. If one update fails partway, remaining intents silently skip. No transactional all-or-nothing semantics.

### N9 — `validate.ts` and `run.ts` have duplicate `getDeps()` implementations
**Status:** `NEW` **L2**
**Files:** `packages/shared/src/blueprints/validate.ts:161`, `run.ts:136`
Two copies of the same dependency-resolution logic that must stay in sync. Should be a single shared helper.

---

## Frontend

~~### F1 — `deploy-sidebar.tsx` uses `status === 'completed'` [PRUNED-REMOVED]~~
~~**Status:** `IN_PLAN` (Phase 1.3 — needs explicit mention)~~
~~**File:** `apps/web/src/components/blueprint-studio/deploy-sidebar.tsx:45`~~

~~### F2 — `blueprints-context.tsx` has `completedAt: null` [PRUNED-REMOVED]~~
~~**Status:** `IN_PLAN` (Phase 1.6 — needs explicit mention)~~
~~**File:** `apps/web/src/contexts/blueprints-context.tsx:133`~~

~~### F3 — `getTerminalIntentError` has `case 'completed':` [PRUNED-REMOVED]~~
~~**Status:** `IN_PLAN` (Phase 1.5 — needs explicit mention)~~
~~**File:** `apps/api/src/executor/order-intent-processor.ts:61-72`~~

### F4 — Two competing API client abstractions in frontend
**Status:** `NEW` **L4**
**Files:** `apps/web/src/lib/api-client.ts` (Promise-based), `apps/web/src/lib/effect-api.ts` (Effect-based)
Both exist in the web package. Some hooks use one, some use the other. Inconsistency invites client mistakes. Should pick one.

---

## Handlers / API Boundary

### H1 — `query()` helper duplicated verbatim across 11+ handlers
**Status:** `NEW` **L4**
**Files:** `apps/api/src/handlers/*.ts` (clickhouse, wallet, auth, orders, telegram, backtest, portfolio, risk-rules, audit-log, blueprint, blueprint-stream, portfolio-analytics)
`const query = <A>(f: () => Promise<A>) => Effect.tryPromise(f).pipe(Effect.orDie)` is copy-pasted in every handler. Should live in `apps/api/src/utils/`.

### H2 — `_db` is yet another module-level singleton
**Status:** `NEW` **L4**
**File:** `apps/api/src/db/client.ts:5`
`let _db: NodePgDatabase | null = null` with lazy init. Same pattern as `_runtime`, `gateEntries`, `userIdCache`. Should be Layer-managed.

### H3 — `_privyClient` is yet another module-level singleton
**Status:** `FIXED` **L4**
**File:** `apps/api/src/handlers/auth-layer.ts:17`
`let _privyClient | null = null` with lazy init. Synchronous getter called inside async handlers — Privy client init happens in the hot path on first request.

### H4 — Auth handler responses use `as unknown` casts
**Status:** `NEW` **L2**
**File:** `apps/api/src/handlers/auth-handlers.ts:49,57`
Two `return status as unknown` casts. Auth API schemas use `S.Unknown` instead of typed shapes. Schema/handler boundary is broken.

### H5 — Multiple shared API endpoints use `S.Unknown` for response types
**Status:** `NEW` **L2**
**Files:** `packages/shared/src/api/auth-api.ts:10,15`, `clickhouse-api.ts`, `crypto-api.ts`, `polymarket-api.ts`
Whole API endpoints have zero runtime validation. Clients receive `unknown` and have to cast.

### H6 — URL params bounds enforced in handler, not schema
**Status:** `NEW` **L2**
**Files:** `apps/api/src/handlers/wallet-handlers.ts:47-48`, similar in portfolio/audit-log handlers
`Math.min(Number(urlParams.limit) || 50, 500)` in handler. Schema declares `limit: S.optional(S.String)` — accepts garbage. Should be a bounded integer schema.

### H7 — Token ID resolution duplicated between backtest and polymarket handlers
**Status:** `NEW` **L4**
**Files:** `apps/api/src/handlers/backtest-handlers.ts:71-148`, `polymarket-handlers.ts:36-60`
Both implement outcome→tokenId mapping via Gamma API. If response shape changes, both need updates.

### H8 — ClickHouse `payload as QueryPayload` cast with no validation
**Status:** `NEW` **L2**
**File:** `apps/api/src/handlers/clickhouse-handlers.ts:146`
Switch dispatcher casts `payload as QueryPayload` then accesses `.type`. No guarantee required fields exist. Schema is `S.Record({key: S.String, value: S.Unknown})` — anything passes.

### H9 — Magic time constants scattered across handlers
**Status:** `NEW` **L4**
**Files:** `clickhouse-handlers.ts:49,68,91,108` (3600, 86400, 86_400_000), `backtest-handlers.ts:34` (86_400_000), `crypto-handlers.ts:9,64` (10_000), `polymarket-handlers.ts:64` (10_000), `telegram-handlers.ts:14` (LINK_EXPIRY_MS)
No central time constants file.

### H10 — ClickHouse "configured" check is shallow — endpoint still exposed
**Status:** `NEW` **L3**
**Files:** `apps/api/src/handlers/clickhouse-handlers.ts:142`, `packages/shared/src/api/clickhouse-api.ts`
Returns ad-hoc error object that doesn't match the success schema. Should be a Layer-conditional registration.

### H11 — External API calls unprotected (no aggregate timeout, no circuit breaker)
**Status:** `NEW` **L3**
**Files:** `telegram-handlers.ts:8,10`, `backtest-handlers.ts:41-66`
Per-call timeouts only. No aggregate request timeout, no circuit breaker. Should be wrapped in a shared `externalFetch()` with configurable resilience.

### H12 — `Redacted` secrets revealed via `reveal()` helper
**Status:** `NEW` **L1**
**Files:** `apps/api/src/auth/encryption.ts:58-60`, `apps/api/src/config/env.ts:72,76,77,83`
`reveal()` converts `Redacted.Redacted` back to plain string. Defeats Effect's Redacted (compile-time annotation). Plain strings then pass through handlers. Should remain Redacted throughout.

### H13 — `riskResult: S.NullOr(S.Unknown)` in OrderIntent schema
**Status:** `NEW` **L2**
**File:** `packages/shared/src/api/schemas.ts:161`
Schema doesn't validate the shape of risk results. Pairs with O7 (riskResult+status drift).

### H14 — `_cachedKey` encryption key is yet another module-level singleton
**Status:** `NEW` **L2**
**File:** `apps/api/src/auth/encryption.ts:14`
Yet another singleton. Sensitive material in process memory with no rotation support, no audit trail.

### H15 — Magic API base URLs duplicated across handler files
**Files:** `polymarket-handlers.ts:5-7` (GAMMA_API, CLOB_API), `backtest-handlers.ts:10-11` (same), `crypto-handlers.ts:5` (BINANCE_BASE)
**Status:** `NEW` **L4**
External API URLs defined in multiple files. Should be centralized in config.

### H16 — `BlueprintNotFound` error abused for multiple failure modes [PRUNED-DOWNGRADED from L2]
**Status:** `NEW` **L4**
**File:** `apps/api/src/handlers/blueprint-handlers.ts:208-209,217`
Same error type thrown with messages like "Validation: ...", "Blueprint is already running", "Blueprint not found". Type leak via the message field. Different failure modes need different error types.

### H17 — `Unauthorized` error abused for "not found" cases [PRUNED-DOWNGRADED from L2]
**Status:** `NEW` **L4**
**File:** `apps/api/src/handlers/orders-handlers.ts:59,74,80`
Throws `Unauthorized` for missing orders instead of a `NotFound` error. Wrong semantics. Clients get 401 when they should get 404.

### H18 — API endpoint declares limited error union but handlers throw extras
**Status:** `NEW` **L2**
**File:** `packages/shared/src/api/blueprint-api.ts:10-17` declares only `BlueprintNotFound`, but `blueprint-handlers.ts:216-218` throws validation errors not in the contract
Error contract drift. Clients can't exhaustively handle errors because some aren't in the schema.

### H19 — Polymarket and Crypto handlers have ZERO authentication
**Status:** `NEW` **L1**
**Files:** `apps/api/src/handlers/polymarket-handlers.ts` (query endpoint), `crypto-handlers.ts` (query endpoint)
Public endpoints proxying external APIs with no auth. Rate limited only by upstream APIs. DoS/abuse vector.

### H20 — Inconsistent pagination defaults across endpoints
**Status:** `NEW` **L4**
**Files:** `portfolio-handlers.ts:145-146` (200/25), `wallet-handlers.ts:47-48` (500/50), `audit-log-handlers.ts:17-18` (200/50), `polymarket-handlers.ts:86` (10 as string, not validated)
No central pagination policy. Each endpoint picks its own limits.

### H21 — `Number()` conversions scattered across response mappers
**Status:** `NEW` **L4**
**Files:** `risk-rules-handlers.ts:13-18`, `portfolio-handlers.ts:193-194`, `orders-handlers.ts:21,25`
DB stores as `numeric` (string), API converts to number on read, string on write. Conversion logic duplicated. Should be a serialization layer.

### H22 — `maybeSyncDeposits()` fire-and-forget in request handler
**Status:** `FIXED` **L2**
**File:** `apps/api/src/handlers/wallet-handlers.ts:46`
Fire-and-forget call in a sync request context. No error handling. Sync silently stales on failure.

### H23 — `MANUAL_PORTFOLIO_SYSTEM_MARKER` constant defined in two places
**Status:** `FIXED` **L4**
**Files:** `apps/api/src/handlers/portfolio-close-position.ts:8`, `apps/api/src/executor/order-intent-processor.ts:12`
Same constant redefined locally in both files. Should be a single source of truth.

### H24 — No central auth middleware — `resolveCurrentUser` imported by every handler
**Status:** `NEW` **L2**
**Files:** Every handler in `apps/api/src/handlers/*.ts`
No Layer-based auth abstraction. Auth becomes copy-paste boilerplate. Easy to forget on a new endpoint.

### H25 — No audit trail for credential reset
**Status:** `NEW` **L1**
**File:** `apps/api/src/handlers/auth-handlers.ts:28-46`
Onboard endpoint clears `proxyWalletAddress`, `encryptedCredentials`, `onboardingStatus` with no audit log entry. Sensitive operation without audit.

### H26 — SSE subscriptions have no TTL
**Status:** `NEW` **L3**
**File:** `apps/api/src/handlers/blueprint-stream.ts:62`
Subscription cleanup depends entirely on client disconnect detection. Hung clients leak subscriptions. Should have a max subscription duration.

### H27 — Backtest fidelity array `[1,5,15,60]` hardcoded inline
**Status:** `NEW` **L4**
**File:** `apps/api/src/handlers/backtest-handlers.ts:33-38`
Magic numbers inline in function logic. Should be config.

### H28 — Raw SQL embedded directly in business handlers
**Status:** `NEW` **L4**
**Files:** `apps/api/src/handlers/blueprint-handlers.ts:259-260`, `backtest-handlers.ts:240-244`
`.where(sql\`...\`)` and raw ClickHouse SQL mix business logic with persistence. No query abstraction layer.

### H29 — ClickHouse fallback strategy chosen silently in handler
**Status:** `NEW` **L3**
**File:** `apps/api/src/handlers/backtest-handlers.ts:237`
Backtest silently switches to slower algorithm if ClickHouse isn't configured. Decision buried in handler instead of being explicit Layer composition. Same pattern as H10.

### H30 — `webhook-receiver.ts` and `blueprint-stream.ts` use raw `HttpRouter` outside HttpApi
**Status:** `FIXED` **L3**
**Files:** `apps/api/src/handlers/webhook-receiver.ts:49-51`, `apps/api/src/handlers/blueprint-stream.ts:81-82`
SSE streaming and webhook reception bypass the HttpApi layer entirely, using raw `HttpRouter`. This breaks centralized middleware, auth, error handling, and observability. Two different routing mechanisms in the same codebase.

### H31 — Multiple `toResponse` row mappers in 4+ files
**Status:** `NEW` **L4**
**Files:** `apps/api/src/handlers/blueprint-helpers.ts:17`, `orders-handlers.ts:14`, `risk-rules-handlers.ts:11`
Each handler reimplements row-to-API-response serialization. No shared codec/mapper layer.

### H32 — Three sources of truth for risk rule numeric types
**Status:** `NEW` **L2**
**Files:** `packages/shared/src/api/risk-rules-api.ts` (declares `S.Number`), `apps/api/src/db/schema.ts:183-191` (varchar), `apps/api/src/handlers/risk-rules-handlers.ts:13-18,55-64` (manual `Number()`/`String()` conversion)
Schema declares Number, DB stores as varchar string, handler converts both ways, frontend converts again. Four conversion sites for one concept.

### H33 — `closePosition` validates amount only after loading positions
**Status:** `NEW` **L2**
**File:** `apps/api/src/handlers/portfolio-handlers.ts:238`
`if (payload.amount <= 0)` runs after the position lookup. Late validation — should fail fast at schema level.

### H34 — `await import()` in `auth-layer.ts:62` for circular dependency workaround
**Status:** `FIXED` **L4**
**File:** `apps/api/src/handlers/auth-layer.ts:62`
Dynamic import to avoid a circular dep. Code smell indicating bad module structure.

### H35 — Unauthenticated endpoints not explicitly marked
**Status:** `NEW` **L2**
**Files:** `apps/api/src/handlers/polymarket-handlers.ts`, `crypto-handlers.ts`, `clickhouse-handlers.ts`, `health-handlers.ts`
These endpoints have no `resolveCurrentUser` call but no comment explaining intentional public access. (`webhook-receiver.ts:6-11` is the one place that explicitly documents this.) Hidden attack surface.

### H36 — Auto-vivify pattern in risk-rules and auth onboarding
**Status:** `NEW` **L2**
**Files:** `apps/api/src/handlers/risk-rules-handlers.ts:30-36,47-51`, `auth-handlers.ts` onboarding
GET endpoints auto-create rows on miss with no contract. Implicit side effects on read operations.

### H37 — Portfolio API shared schema declares endpoints not implemented
**Status:** `FIXED` **L2**
**File:** `packages/shared/src/api/portfolio-api.ts:16-59`
Defines `pnlByBlueprint`, `tradeStats`, `pnlHistory` etc. — some may not have handlers. Contract-reality drift.

### H38 — DB connection has no graceful shutdown
**Status:** `NEW` **L3**
**File:** `apps/api/src/db/client.ts:5-12`, `apps/api/src/server.ts:100`
`runtime.destroy()` runs on shutdown but the DB connection is never explicitly closed. No connection pool config, no health checks.

### H39 — DB constraints in raw SQL strings instead of Drizzle enums
**Status:** `NEW` **L4**
**File:** `apps/api/src/db/schema.ts:51-61`
Uses raw `sql\`status IN (...)\`` check constraints for enum validation. Drizzle has typed enums. Enum values live in two places (schema + TypeScript).

### N10 — Manual portfolio blueprint with empty nodes/edges is a special-case throughout codebase
**Status:** `NEW` **L3**
**Files:** `apps/api/src/handlers/portfolio-close-position.ts:48-50` (creates with `nodes: []`, `edges: []`), checks scattered across `order-intent-processor.ts`, `portfolio-close-position.ts`, etc.
A blueprint without nodes is a special case rather than a first-class concept. Should be a separate "system order intent" type that doesn't masquerade as a blueprint.

### H40 — `cached-fetch.ts` is yet another module-level singleton
**Status:** `NEW` **L4**
**File:** `apps/web/src/lib/cached-fetch.ts:13`
`let _cache: ... | null = null`. Same pattern as `_db`, `_runtime`, `_privyClient`, `_cachedKey`. Singletons are everywhere.

### H41 — Two API client contracts in frontend
**Status:** `NEW` **L4**
**Files:** `apps/web/src/lib/api-client.ts:64-108` (string-based imperative routes), `apps/web/src/lib/effect-api.ts` (Effect HttpApiClient), `packages/shared/src/api/blueprint-api.ts` (the schema)
Same routes defined twice. The Effect-based client exists but most of the frontend uses the imperative `apiFetch()` wrapper with hand-typed responses. Two parallel API surfaces.

### H42 — Environment validation split across two systems
**Status:** `NEW` **L4**
**Files:** `apps/api/src/config/env.ts` (Effect Config), `apps/web/src/lib/env.ts` (t3-oss/env-core / Zod)
API uses Effect Config, frontend uses t3-oss/env-core. Different validation semantics, error formats, defaults patterns. Same env vars validated differently in different places.

### H43 — Optimistic update rollback duplicated 3× in `blueprints-context.tsx`
**Status:** `NEW` **L3**
**File:** `apps/web/src/contexts/blueprints-context.tsx:71-75,122-140,153-155`
Three `queryClient.setQueryData()` calls with optimistic updates and manual rollback. Same pattern repeated. Should use React Query's mutation `onError` rollback hooks.

### H44 — Manual portfolio blueprint uses SHA-256 hash as ID
**Status:** `FIXED` **L4**
**File:** `apps/api/src/handlers/portfolio-close-position.ts:10-19`
Deterministic ID generation via SHA-256(userId). Obscures intent — IDs look like blueprint IDs but encode hidden derivation. Should be a separate table or explicit factory.

### H45 — `loadCreds()` credential loading logic duplicated in 4 files
**Status:** `NEW` **L4**
**Files:** `apps/api/src/handlers/portfolio-handlers.ts:25-41`, `apps/api/src/executor/order-executor.ts`, `apps/api/src/executor/order-execution-reconciler.ts`, `apps/api/src/feeds/portfolio-feed.ts`
Same null-check + decrypt + ClobCreds wrap pattern in 4 places. Should be a single utility.

### H46 — Privy integration spread across 3 modules with no clean abstraction
**Status:** `FIXED` **L4**
**Files:** `apps/api/src/handlers/auth-layer.ts`, `apps/api/src/auth/onboarding.ts`, `apps/api/src/auth/privy-signer.ts`
Privy token validation, wallet signing, credential derivation mixed across three modules. `_privyClient` injected implicitly via singleton. No `PrivyService` class.

### H47 — `chat_sessions` table referenced in delete handler but not in schema
**Status:** `FIXED` **L2**
**File:** `apps/api/src/handlers/blueprint-handlers.ts:180` — raw SQL `DELETE FROM chat_sessions`
The table is deleted from but never declared in `db/schema.ts`. Orphaned reference suggests vestigial chat feature.

### H48 — Branded types (`BlueprintId`, etc.) provide no runtime protection
**Status:** `NEW` **L4**
**Files:** `packages/shared/src/api/schemas.ts:66,108`, `apps/api/src/handlers/blueprint-handlers.ts:65-66,212,217`
Cast `row.id as BlueprintId` after querying. Branded types are compile-time only; nothing prevents bad data.

### H49 — `Unauthorized` for not-found = IDOR enumeration vector
**Status:** `NEW` **L2**
**Files:** `apps/api/src/handlers/orders-handlers.ts:59,74,80`, `wallet-handlers.ts:30,37`
Returns 401 Unauthorized for missing rows. Attacker can enumerate IDs via response timing differences. Should be 404.

### H50 — No min/max bounds on `limit`/`offset` at schema layer
**Status:** `NEW` **L2**
**Files:** `audit-log-handlers.ts:17`, `wallet-handlers.ts:47-48`, `portfolio-handlers.ts:145-146`
Schema declares `limit: S.optional(S.String)` — accepts garbage. Bounds enforced ad-hoc in handlers via `Math.min`. DoS via huge values possible if a handler forgets the clamp.

### H51 — Hardcoded chain contract addresses in `auth/onboarding.ts:19,24-28`
**Status:** `NEW` **L4**
**File:** `apps/api/src/auth/onboarding.ts:19,24-28`
USDC_E, CTF_EXCHANGE, etc. defined inline. Should be a single chain config module.

### H52 — Hardcoded post-onboarding swap delays sequence `[30s, 2m, 5m, 10m]`
**Status:** `NEW` **L4**
**File:** `apps/api/src/auth/onboarding.ts:323` (POST_ONBOARDING_SWAP_DELAYS)
Magic sequence embedded in auth flow. Untestable without time mocking.

### H53 — `createExecutionAttempt` retries via brittle error-message string matching
**Status:** `NEW` **L2**
**File:** `apps/api/src/executor/order-execution-attempts.ts:10`
Catches unique constraint violations by checking for `'order_execution_attempts_intent_attempt'` in `error.message`. String matching on Postgres error messages is brittle.

### H54 — Backtest token resolution mixes 3 inconsistent priority paths
**Status:** `NEW` **L2**
**File:** `apps/api/src/handlers/backtest-handlers.ts:126-128`
Resolution priority: `config.token_id` → `visual` data → Gamma API. Middle path checks `node.name` against visual IDs inconsistently with the other two.

### H55 — Manual timestamp handling scattered across handlers
**Status:** `NEW` **L4**
**Files:** `portfolio-handlers.ts:88`, `order-intent-processor.ts:96-98`, multiple other handlers
`toISOString()`, `new Date()`, `?? null` ad-hoc per handler. No consistent date codec.

### H56 — No value object for currency/amount
**Status:** `NEW` **L2**
**Files:** `risk-engine.ts:36-40`, `handlers/risk-rules-handlers.ts:55-64`, scattered
Repetitive `.toString()` and `Number()` calls everywhere amounts are touched. No `Money` type or `Decimal` wrapper. Easy to introduce precision bugs.

### H57 — `telegramLinkTokens.expiresAt` has no TTL cascade
**Status:** `NEW` **L3**
**File:** `apps/api/src/db/schema.ts:230`
Expiry exists but enforcement is in application code. Expired tokens accumulate forever in the table.

### O17 — Lease ownership has no lease manager abstraction
**Status:** `NEW` **L3**
**File:** `apps/api/src/executor/order-execution-reconciler.ts`
`leaseOwner`, `leaseExpiresAt`, lock status scattered across queries and updates. No `LeaseManager` class.

### O18 — Order processing state machine spans 3 classes with overlapping responsibilities
**Status:** `NEW` **L2**
**Files:** `apps/api/src/executor/order-executor.ts`, `order-intent-processor.ts`, `order-execution-reconciler.ts`
Intent lifecycle (`pending → risk_check → approved → executing → filled`) spans three separate classes. Each handles a slice of state transitions. Should be a single orchestrator with explicit state machine.

### O19 — `circuits` Map in polymarket-data-client never cleaned up
**Status:** `NEW` **L3**
**File:** `apps/api/src/executor/polymarket-data-client.ts:21`
Per-user circuit breaker state persists in the Map indefinitely. Even after a user deletes their blueprint, their circuit state remains. Slow memory leak.

### O20 — `claimIntentStatus()` has no retry loop on transient DB errors
**Status:** `NEW` **L2**
**File:** `apps/api/src/executor/order-intent-processor.ts:74-87`
CAS update fails silently on a single transient error (connection blip). No retry, no recovery — claim is silently lost.

### O21 — `CLOB_HOST`/`CHAIN_ID`/`SIGNATURE_TYPE` defined in 3 different files
**Status:** `NEW` **L4**
**Files:** `apps/api/src/executor/polymarket-order-client.ts:5-7`, `polymarket-data-client.ts:5-7`, `apps/api/src/auth/onboarding.ts:21`
Same Polymarket constants redefined three times. Should be a single shared module.

### N11 — `row.side as 'buy' | 'sell'` cast without validation in 2+ analytics handlers
**Status:** `NEW` **L2**
**Files:** `apps/api/src/handlers/portfolio-analytics.ts:118-119`, `portfolio-handlers.ts:100`
DB row cast directly to literal union without validating actual value. If DB contains invalid string, silent type lie.

### N12 — `NodeType` union manually mirrors `ALL_SPECS` array
**Status:** `NEW` **L4**
**File:** `packages/shared/src/nodes/registry.ts:59`
The TypeScript union type doesn't derive from the array. Adding a new spec requires updating both. Drift possible.

### N13 — `BY_FLOW_TYPE` map uses "first match wins" instead of enforcing uniqueness
**Status:** `NEW` **L2**
**File:** `apps/web/src/components/nodes/node-registry.ts:61-67`
Frontend node-by-flow-type lookup silently picks the first match if duplicates exist. Should throw on duplicate.

### N14 — `NODE_REGISTRY` is fragile under tree-shaking
**Status:** `NEW` **L3**
**File:** `packages/shared/src/nodes/registry.ts:38`
Registry built via side-effect imports. If a build tool decides to tree-shake an unreferenced spec import, the node disappears from runtime registry. Should use explicit registration.

### A24 — `BlueprintDefinition`/`NodeDefinition` defined in TWO locations with different validation
**Status:** `NEW` **L2**
**Files:** `packages/shared/src/blueprints/types.ts` (TypeScript interfaces, Zod-validated at node level), `packages/shared/src/api/schemas.ts` (Effect Schema)
Same domain types declared in two places using two different validation systems. Drift inevitable.

### A25 — Hardcoded contract addresses in `deposit-sync.ts:16-30` (POLYMARKET, RELAY, USDC)
**Status:** `NEW` **L4**
**File:** `apps/api/src/engine/deposit-sync.ts:16-30`
Three lists of Polygon contract addresses hardcoded inline. Same pattern as H51 — chain config sprawl.

### A26 — Hardcoded WebSocket URLs in feed files
**Status:** `NEW` **L4**
**Files:** `apps/api/src/feeds/market-feed.ts:4`, `apps/api/src/feeds/portfolio-feed.ts:13`
WS endpoints hardcoded inline. Not env-configurable.

### A27 — `apps/api/src/executor/` mixes business logic and infrastructure
**Status:** `NEW` **L4**
**Directory:** `apps/api/src/executor/`
Risk engine + intent processing (business logic) alongside polymarket-order-client + polymarket-data-client + reconciliation timer (infrastructure). No layer separation.

### A28 — Three collectors auto-start on server boot with no config to disable
**Status:** `NEW` **L3**
**File:** `apps/api/src/server.ts:89-91`
`startSnapshotCollector()`, `startSwapCollector()`, `startDepositSyncCollector()` all unconditionally started. No env flag to disable for testing/staging.

### A29 — Server shutdown doesn't await cleanup
**Status:** `NEW` **L3**
**File:** `apps/api/src/server.ts:95-102`
Shutdown calls `stop*Collector()` synchronously and `setTimeout(process.exit, 500)`. The 500ms grace period may cut off graceful shutdown if anything takes longer. Should use a proper drain pattern.

### A30 — Draft-reset logic clears DB nodeStates but orchestrator may hold stale in-memory state
**Status:** `FIXED` **L2**
**File:** `apps/api/src/handlers/blueprint-handlers.ts:120-126`
Update handler resets `nodeStates: null` in DB on transition to draft, but if the blueprint was registered in the orchestrator, the in-memory `nodeStateMap` still holds the old state. Re-deploying the draft would resurrect stale state.

~~### F5 — Frontend env validation uses `t3-oss/env-core` while backend uses Effect Config [PRUNED-REMOVED]~~
~~**Status:** `NEW`~~
~~**Files:** `apps/web/src/lib/env.ts`, `apps/api/src/config/env.ts`~~
~~(Already noted in H42 — confirming.)~~

### F6 — `pendingPulseTimers` Map at module level in pulse-context.tsx
**Status:** `NEW` **L4**
**File:** `apps/web/src/contexts/pulse-context.tsx:72`
Yet another module-level singleton, this one for animation timer state. Coupled to module load instead of component lifecycle.

### F7 — `sweepInterval` and `sweepRefCount` module-level globals
**Status:** `NEW` **L4**
**File:** `apps/web/src/contexts/pulse-context.tsx:343-344`
Ref-counted interval cleanup at module scope. Should be inside the React context provider.

### F8 — `_allOptions` lazy-init singleton in context menu
**Status:** `NEW` **L4**
**File:** `apps/web/src/components/blueprint-studio/context-menu.tsx:70`
Caches node menu options at module load. Hidden state mutation on first access.

### F9 — Pulse animation timing constants scattered
**Status:** `NEW` **L4**
**File:** `apps/web/src/contexts/pulse-context.tsx:30-32`
`PULSE_DURATION_MS` (600), `COALESCE_DURATION_MS` (800), `SWEEP_INTERVAL_MS` (200), inline `depth * 500`. No centralized animation tuning.

### F10 — Two parallel WebSocket singleton classes in frontend
**Status:** `NEW` **L3**
**Files:** `apps/web/src/lib/polymarket-ws.ts`, `apps/web/src/lib/polymarket-rtds.ts`
Both export module-level instances (`polymarketWS`, `polymarketRTDS`). Subscriber callbacks are closures over instance state. No cleanup guarantee on unmount.

### F11 — Domain types exported from UI components
**Status:** `NEW` **L4**
**File:** `apps/web/src/components/blueprint-studio/deploy-sidebar.tsx:12,22`
`DeployNodeState` and `BlueprintRunState` are exported from a sidebar component. Used in `studio.tsx` with type coercion workarounds. Should be in a shared types module.

### F12 — Default `0.4` threshold magic number in starter blueprint
**Status:** `NEW` **L4**
**File:** `apps/web/src/components/blueprint-studio/studio-persistence.ts:59`
Hardcoded comparison threshold in starter template. Should be a named constant.

### F13 — No error boundaries beyond node level
**Status:** `NEW` **L3**
**File:** `apps/web/src/components/nodes/node-registry.ts:87-96`
Error boundary wraps individual nodes only. Toolbar, edges, and canvas-level failures crash the whole studio.

### F14 — Frontend `NodeDefinition` has `inputSubType`/`webhookMode` variants unknown to shared `NodeSpec`
**Status:** `NEW` **L2**
**File:** `apps/web/src/components/nodes/node-definition.ts:33-37`
Frontend node type system has extra variants that don't exist in shared package. Tooling must manually map between frontend `flowType` and shared `spec.type`.

### F15 — `setTokenGetter` mutates module-level `tokenGetter` global
**Status:** `NEW` **L4**
**File:** `apps/web/src/lib/api-client.ts:16-22`
Auth token getter is a module-scoped variable mutated via setter. Not passed as a dependency.

---

## Test Infrastructure / Build

### T1 — Vitest version divergence across packages
**Status:** `NEW` **L3**
**Files:** `apps/bot/package.json:28` (^3.1.1), `apps/api/package.json` and `apps/web/package.json` and `packages/shared/package.json` (^2.1.0)
Bot uses Vitest 3, others use Vitest 2. Cache conflicts, incompatible runner behavior.

### T2 — Drizzle ORM version mismatch between api and bot
**Status:** `NEW` **L2**
**Files:** `apps/api/package.json:31` (drizzle-orm ^0.38.0 + drizzle-kit ^0.31.10), `apps/bot/package.json:18` (drizzle-orm ^0.39.3, no kit)
Schema generation drift. Two packages targeting the same DB with different ORM versions.

### T3 — `stubRequiredEnvs()` duplicated across 45+ unit test files
**Status:** `NEW` **L4**
**File:** `apps/api/tests/unit/env.test.ts:4-12` and many others
Manual env stubbing in every test instead of centralized `setupFiles`.

### T4 — Asymmetric test setup files across apps
**Status:** `NEW` **L4**
**Files:** `apps/web/vitest.config.ts:8` (has `setupFiles`), `apps/api/vitest.config.ts` (no setup), `apps/bot/vitest.config.ts` (no setup)
Inconsistent test infrastructure across the monorepo. API tests reimplement what setup could provide.

### T5 — Integration tests reimplement schema with raw CREATE TABLE
**Status:** `NEW` **L2**
**File:** `apps/api/tests/integration/setup.ts:38-158`
Manual `CREATE TABLE` statements that mirror `db/schema.ts`. Schema changes require updates in two places. Should use drizzle-kit migrations.

### T6 — Mocked DB client chains hardcode Drizzle method list
**Status:** `NEW` **L3**
**File:** `apps/bot/tests/webhook.test.ts:27-51`
Mocks `['select', 'from', 'where', 'limit', ...]` as a hardcoded array. Drizzle API changes break tests silently.

### T7 — Bot package depends on `drizzle-orm` directly
**Status:** `NEW` **L3**
**File:** `apps/bot/package.json:18`
Bot has its own DB access path instead of going through a shared db package or service worker. Database becomes a multi-package coupling point.

### T8 — Inconsistent mock patterns across apps
**Status:** `NEW` **L4**
**Files:** `apps/api/tests/unit/db-client.test.ts:5-6` (mocks `drizzle-orm` directly), `apps/bot/tests/webhook.test.ts:53-54` (wraps `getDb` factory)
Two different mock isolation strategies for the same Drizzle dependency.

### T9 — `vi.stubEnv()` and `vi.mock()` are competing approaches
**Status:** `NEW` **L4**
**Files:** `apps/web/tests/setup.ts:6-8` (`stubEnv`), unit tests across packages (`mock` entire env modules)
Two different env mocking strategies coexist. Race conditions during module init possible.

### T10 — No shared test utilities package (`@blueprints/test-utils` doesn't exist)
**Status:** `NEW` **L4**
All three apps redefine `createMockPrivy`, mock chainable Drizzle, etc. Mock factory drift inevitable.

### T11 — API coverage exclusion list mixes unrelated concerns
**Status:** `NEW` **L4**
**File:** `apps/api/vitest.config.ts:10-17`
Excludes `hono.ts`, `interfaces.ts`, `feed.ts`, `privy-signer.ts`, `onboarding.ts` in one block. Mixing framework wrappers, external SDK wrappers, and interfaces in a single exclusion list.

### T12 — Turbo cache poisoning risk between test and build tasks
**Status:** `NEW` **L3**
**File:** `turbo.json:5-8`
Build task caches `dist/**`, `.output/**` with `DATABASE_URL` and `VITE_*` env vars as inputs. Integration tests running between `test` and `build` may poison the cache.

### T13 — Hardcoded test DIDs scattered through integration tests
**Status:** `NEW` **L4**
**File:** `apps/api/tests/integration/blueprint-lifecycle.test.ts:162`
`createTestUser('did:privy:test-user')` and similar hardcoded Privy DIDs. No test data factories.

### T14 — No `test:unit` task in `turbo.json`
**Status:** `NEW` **L3**
**File:** `turbo.json`
API has `test:integration` and `test:all` but unit tests aren't gated separately in CI config. Integration tests can balloon CI time.

### T15 — Shared package has no test-helpers export
**Status:** `NEW` **L4**
**File:** `packages/shared/package.json`
Shared exports the `.ts` index for source but no dedicated test utilities. Apps reimplement mock blueprint factories.

---

## Cross-cutting (additional)

### A31 — Two separate error hierarchies in the codebase
**Status:** `NEW` **L4**
**Files:** `apps/api/src/utils/errors.ts` (`AppError` class), `packages/shared/src/api/errors.ts` (Effect `TaggedError`)
Plain class-based AppError and Effect-based TaggedError coexist. Handlers must convert between them. Loss of context likely.

### A32 — `extractConfig` multi-fallback paths require grep-replace migration
**Status:** `NEW` **L2**
**Files:** `packages/shared/src/nodes/market.ts:30-43` (`marketYesTokenId → marketTokenId → token_id`), similar in other nodes
Each node spec's extractConfig has chains of `?? d.oldName ?? d.olderName` for backwards compat. Renaming a config field requires grep-replacing every spec. Should have a migration system.

### A33 — `deriveRole` in convert.ts duplicates spec-level role logic
**Status:** `NEW` **L2**
**Files:** `packages/shared/src/blueprints/convert.ts:38`, `packages/shared/src/nodes/webhook.ts:48` (role function form)
Convert.ts recomputes role via its own `deriveRole()` instead of calling the node spec's `role` function. Two separate role-derivation paths.

### A34 — Telegram module duplicated between api and bot packages
**Status:** `NEW` **L4**
**Files:** `apps/api/src/utils/telegram.ts`, `apps/bot/src/telegram.ts`
Both implement `getBotUsername()` and `sendMessage()` with divergent error handling (AppError vs Error). Should live in shared.

### A35 — Bot package has its own duplicate "lightweight" db schema subset
**Status:** `NEW` **L2**
**File:** `apps/bot/src/db/schema.ts`
Two sources of truth for `users` and `telegramLinkTokens` table definitions. Same DB, two different ORM-level descriptions.

### A36 — `cachedUsername` module-level cache in telegram.ts
**Status:** `NEW` **L4**
**File:** `apps/api/src/utils/telegram.ts:5`
Yet another module-level singleton — bot username cached globally with no invalidation.

### A37 — Per-file timeout constants in `alchemy-rpc.ts`, `clickhouse.ts`, `cached-fetch.ts`
**Status:** `NEW` **L4**
**Files:** `apps/api/src/utils/alchemy-rpc.ts:4-6`, `apps/api/src/utils/clickhouse.ts:39`, `apps/web/src/lib/cached-fetch.ts:65`
Each utility has its own timeout constants. Adds to the existing scatter (H9, H37, H52). No shared timeout config.

### A38 — `PolymarketWSManager` and `PolymarketRTDSManager` have asymmetric subscription handling
**Status:** `NEW` **L3**
**Files:** `apps/web/src/lib/polymarket-ws.ts:36-41` (tracks `pendingSubscriptions` and `connected`), `apps/web/src/lib/polymarket-rtds.ts` (doesn't)
Two parallel WebSocket classes with inconsistent reconnect/batching behavior. (Already noted F10 — this is an additional structural detail.)

### A39 — AppError codes defined but not exported for consumer matching
**Status:** `NEW` **L4**
**File:** `apps/api/src/utils/errors.ts`
Error codes (`TELEGRAM_NOT_CONFIGURED`, `TELEGRAM_API_ERROR`, etc.) defined inline but not exported as a const or enum. Callers can't pattern-match on stable identifiers.

---

## DB Schema / Migrations / Deployment

### D7 — Missing CASCADE deletes on user FKs
**Status:** `NEW` **L2**
**Files:** `apps/api/src/db/schema.ts:37` (blueprints.userId), 75 (orderIntents.userId), 156 (auditLog.userId), 182 (riskRules.userId), 206 (portfolioSnapshots.userId), 228 (telegramLinkTokens.userId), 251 (cashFlows.userId)
We added cascade for `blueprintId` chains earlier but never for `userId` FKs. Deleting a user orphans 6+ tables of data.

### D8 — `riskRules.userId` is unique but no auto-create trigger
**Status:** `NEW` **L3**
**File:** `apps/api/src/db/schema.ts:179-182`
1:1 constraint enforced at DB level, but no DB trigger or initialization path creates the row when a user is created. Currently works via lazy auto-vivify in the handler (which is its own smell, H36).

### D9 — No `apps/api/src/db/migrations/` directory
**Status:** `FIXED` **L2**
**File:** `apps/api/drizzle.config.ts` (out: './src/db/migrations')
Drizzle config points at a directory that doesn't exist. Schema changes can't generate version-controlled migrations. No rollback path.

### D10 — `fly.toml` kill_timeout vs server.ts shutdown timeout mismatch
**Status:** `NEW` **L3**
**Files:** `apps/api/fly.toml:25` (kill_timeout=10), `apps/api/src/server.ts:102` (`setTimeout(process.exit, 500)`)
Fly gives the process 10 seconds. Server exits after 500ms. 9.5s graceful shutdown window wasted.

### D11 — `TELEGRAM_WEBHOOK_SECRET` in `.env.example` but not declared in `config/env.ts`
**Status:** `NEW` **L4**
**Files:** `.env.example:34`, `apps/api/src/config/env.ts`
Env var documented but never validated. Setting it in deployment has no effect.

### D12 — `process.env.ALLOWED_ORIGINS` accessed directly in `telegram-notifications.ts:7`
**Status:** `NEW` **L3**
**File:** `apps/api/src/handlers/telegram-notifications.ts:7`
Bypasses Effect Config validation. The variable should come from `env.ALLOWED_ORIGINS`.

### D13 — DB connection pool not configured
**Status:** `NEW` **L2**
**File:** `apps/api/src/db/client.ts:9`
Drizzle client created without `max`, `idleTimeout`, etc. Unlimited connections under load — could exhaust Postgres `max_connections` and crash production.

### D14 — Missing indexes on `userId` foreign keys
**Status:** `NEW` **L3**
**File:** `apps/api/src/db/schema.ts` (multiple tables)
`blueprints.userId`, `auditLog.userId`, `orderIntents.userId` etc. don't have indexes on `userId` alone. JOIN/filter queries trigger full table scans.

### D15 — Turbo build task includes `DATABASE_URL` in env inputs
**Status:** `NEW` **L1**
**File:** `turbo.json:5-8`
Build task caches with `DATABASE_URL` as input — credential leaks into build logs and cache keys.

### D16 — Health check `/ready` only does `SELECT 1` — doesn't validate schema/migration state
**Status:** `NEW` **L3**
**File:** `apps/api/src/handlers/health-handlers.ts:32-34`
Could pass even if migrations haven't run or schema is inconsistent. Should validate critical tables exist.

### D17 — `CLICKHOUSE_*` partial config silently fails
**Status:** `NEW` **L3**
**File:** `apps/api/src/config/env.ts:43-45`
All three CLICKHOUSE vars are optional. Setting host without password (or vice versa) causes runtime connection failures with no startup validation.

---

## Frontend State Layer (additional)

### F16 — `usePortfolio()` deprecated but still exported with conflicting key
**Status:** `NEW` **L4**
**File:** `apps/web/src/hooks/queries/use-portfolio.ts:5-12`
Two hooks (`usePortfolio` and `usePortfolioOverview`) target identical data with different query keys. Cache duplication.

### F17 — `cachedFetch` bridge uses generic `['fetch', url]` query keys
**Status:** `NEW` **L3**
**File:** `apps/web/src/lib/cached-fetch.ts`
Stores all responses under `['fetch', url]`. Competes with typed query keys. Stale data when API changes.

### F18 — Hardcoded query keys bypass `queryKeys` object
**Status:** `NEW` **L3**
**Files:** `apps/web/src/components/funding/funding-panel.tsx:15`, `apps/web/src/lib/hooks/use-market-data.ts:45`
Components use `['wallet', 'balances']`, `['polymarket', 'event', slug]` directly. Orphaned cache entries that don't invalidate when keys change.

### F19 — Direct `localStorage.getItem()` bypasses `safeLocalStorageGet()` utility
**Status:** `NEW` **L3**
**Files:** `apps/web/src/routes/_app.tsx:29-35`, `apps/web/src/routes/_app/settings.tsx:142`
The safe wrapper exists in `lib/utils.ts` but components access localStorage directly. No quota-exceeded handling.

### F20 — `setTokenGetter()` called inside `useEffect` in `useAuth`
**Status:** `NEW` **L2**
**File:** `apps/web/src/hooks/use-auth.ts:29-31`
Module-level state mutation on every component mount. If multiple `useAuth` instances mount, the latest one wins. Should register once at boot.

### F21 — `DeployContext` exports default no-op values
**Status:** `FIXED` **L3**
**File:** `apps/web/src/contexts/deploy-context.tsx:8-11`
Context allows code to render without a provider with silent no-op fallbacks. Should throw on missing provider.

### F22 — `EffectQueryError.match().OrElse()` silently swallows untagged errors
**Status:** `NEW` **L2**
**File:** `apps/web/src/lib/effect-query.ts:26-42`
Untagged errors fall through to `OrElse` and are silently dropped. Components don't see them.

### F23 — `useOnboarding` race between refs and async polling
**Status:** `NEW` **L2**
**File:** `apps/web/src/hooks/use-onboarding.ts:45-50,96-126`
`walletsRef`/`walletsReadyRef` populated via useEffect but read inside `checkAndOnboard`. Polling loops can outlive component unmount.

### F24 — Inconsistent loading/error state shapes across hooks
**Status:** `NEW` **L4**
**Files:** `apps/web/src/lib/hooks/use-market-data.ts:35-71` (object literal), most other React Query hooks (spread)
Some hooks return `{ data, loading, error }` literals; others spread `useQuery` results. No standardization.

---

## Node Spec Inconsistency

### N15 — Manual Button and Portfolio nodes lack `extractConfig`
**Status:** `FIXED` **L4**
**Files:** `packages/shared/src/nodes/manual-button.ts:19`, `packages/shared/src/nodes/portfolio.ts:17`
Most nodes implement `extractConfig`. These two don't, but the frontend accesses `data.buttonLabel` and `portfolioConfig` directly. Inconsistent contract.

### N16 — Missing `validate` for Market, Schedule, Notification
**Status:** `NEW` **L2**
**Files:** `packages/shared/src/nodes/market.ts`, `schedule.ts`, `notification.ts`
Only Output, Webhook, Comparison have validators. Other nodes have config requirements that fail at runtime instead.

### N17 — Input and Schedule lack `evaluate` implementations
**Status:** `NEW` **L3**
**Files:** `packages/shared/src/nodes/input.ts`, `schedule.ts`
Frontend handles evaluation for these. Split responsibility — runtime spec is incomplete.

### N18 — Multiple vestigial token ID fields in `FlowNodeData`
**Status:** `FIXED` **L4**
**File:** `apps/web/src/components/nodes/types.ts:22-29`
`marketTokenId`, `marketTokenIdNo`, `marketYesTokenId`, `marketNoTokenId` all exist for backwards compat. Frontend reads any of them, runtime extracts only one.

### N19 — Notification `extractConfig` doesn't extract `webhookUrl`
**Status:** `NEW` **L2**
**File:** `packages/shared/src/nodes/notification.ts:29-33`
Frontend node component accesses `config.webhookUrl` directly. Bypasses extractConfig.

### N20 — Inconsistent help content across node specs
**Status:** `NEW` **L4**
**Files:** `packages/shared/src/nodes/manual-button.ts`, `portfolio.ts` have help; `input.ts`, `schedule.ts`, `notification.ts` have partial or no help
No baseline standard for `help.handles` or `help.tips`.

### N21 — Default values scattered between `defaults` and `extractConfig` fallbacks
**Status:** `NEW` **L2**
**Files:** `packages/shared/src/nodes/delay.ts:66-70`, `comparison.ts:113`, `math.ts:115-124`
Defaults appear in spec `defaults` AND in `extractConfig` `??` fallbacks. Two sources of truth, sync risk.

### N22 — Frontend bypasses `extractConfig` to access `data.action?.verb`, `data.amountType`
**Status:** `NEW` **L2**
**File:** `apps/web/src/components/nodes/output-node.tsx:126-128`
Frontend directly reads from `data` instead of using extractConfig. Means there's no canonical extraction path — frontend and runtime see different shapes.

### N23 — Market node duplicates handle definitions in spec and frontend
**Status:** `NEW` **L4**
**Files:** `packages/shared/src/nodes/market.ts:44-51` (visual spec), `apps/web/src/components/nodes/market-node.tsx:46-52` (component)
Output handles declared in two places.

### N24 — Toolbar schemas mix dot-path keys and direct field access
**Status:** `NEW` **L4**
**File:** `apps/web/src/components/nodes/notification-node.tsx:67-97`
Notification toolbar uses `notificationConfig.channel` (dot-path), other toolbar schemas use direct field names. No standard.

### N25 — Only Output and Webhook use the role function form; others hardcode
**Status:** `NEW` **L4**
**Files:** `packages/shared/src/nodes/output.ts:49`, `webhook.ts:48-53` use function role; all others use string
Role contract is inconsistent across spec implementations.

### N26 — Input's `cryptoMonitorConfig` shape differs between shared and frontend
**Status:** `NEW` **L2**
**Files:** `packages/shared/src/nodes/input.ts:7-16`, `apps/web/src/components/nodes/types.ts:13-18`
Different field structures. Frontend stores extra fields not in shared schema.

### N27 — `evaluate` function output contract is not enforced
**Status:** `NEW` **L3**
**Files:** `packages/shared/src/nodes/comparison.ts:49`, `math.ts:56`, `logic-gate.ts`
Math always returns `output: true`; comparison and logic-gate conditionally return false. No documented invariant about when `output` can be false.

### N28 — Two `ValidationError` interfaces in shared
**Status:** `NEW` **L4**
**Files:** `packages/shared/src/nodes/spec.ts:20`, `packages/shared/src/blueprints/types.ts:120-124`
Both define `ValidationError`. `validate.ts:73` casts between them. Should be unified.

### N29 — `NodeSpec` exported as public type allowing consumer construction
**Status:** `NEW` **L4**
**File:** `packages/shared/src/index.ts:33`
The complex internal interface (`validate`, `evaluate`, `visual`, `defaults`) is exported. Consumers shouldn't build node specs.

### N30 — `NODE_REGISTRY` exported as runtime-mutable `Map<string, NodeSpec<any>>`
**Status:** `NEW` **L2**
**File:** `packages/shared/src/index.ts:31`
Public consumers can mutate the registry, affecting all other consumers. No `Object.freeze` or wrapper.

### N31 — `NodeSpec<any>` loses type safety when querying registry
**Status:** `NEW` **L4**
**File:** `packages/shared/src/nodes/registry.ts:19,38,60`
`Map<string, NodeSpec<any>>` and `getNodeSpec(type: string): NodeSpec<any>` mean every consumer downcasts.

### N32 — `as unknown as z.ZodType<OutputConfig>` cast in output.ts:22
**Status:** `NEW` **L4**
**File:** `packages/shared/src/nodes/output.ts:22`
Schema and TypeScript type don't naturally match. Forced cast hides the structural mismatch.

### N33 — `export * from './blueprints/types'` bloats public surface
**Status:** `NEW` **L4**
**File:** `packages/shared/src/index.ts:9`
Exports 10+ internal runtime types (`NodeDefinition`, `EdgeKind`, `NodeInputBinding`, `BlueprintEdgeVisual`, etc.) that consumers shouldn't construct.

### N34 — Individual `*Api` classes exported alongside composite `Api`
**Status:** `NEW` **L4**
**File:** `packages/shared/src/api/index.ts:31-43`
`AuthApi`, `BlueprintApi` etc. are public alongside the composed `Api`. Consumers shouldn't wire individual API groups.

### N35 — `runDAG()` and `validateBlueprint()` lack JSDoc
**Status:** `NEW` **L4**
**Files:** `packages/shared/src/blueprints/run.ts:22`, `validate.ts:10`
Core public APIs with complex options have no documentation.

---

## Pipeline Architecture (additional)

### P1 — FeedBridge data loss: multi-field tick data reduced to `value: number`
**Status:** `NEW` **L2**
**File:** `apps/api/src/engine/feed-bridge.ts:76-86,94-104,113-122,130-145`
`MarketPriceData` (price, bid, ask) and `PortfolioTickData` (totalValue, pnl, positionCount) get squashed to a single number. Downstream nodes can never access bid/ask spreads, PnL, position count.

~~### P2 — `previousOutputs` merge mirrors StateStore semantics [PRUNED-REMOVED]~~
~~**Status:** `NEW`~~
~~**Files:** `apps/api/src/engine/orchestrator.ts:164-166`, `packages/shared/src/blueprints/run.ts:40-43`~~
~~Orchestrator and runDAG both implement merge-stale-with-fresh logic. Two layers of replay.~~

### P3 — Nodes in "waiting" status lose their last known value across ticks
**Status:** `NEW` **L2**
**File:** `apps/api/src/engine/postgres-state-store.ts:23-30`
`getNodeOutputs` filters fired-only. A node that fired in tick N but not N+1 loses its last value. Downstream nodes that need it must re-derive.

### P4 — `onIntentCreated` callback creates circular dep between EffectHandler and OrderIntentProcessor
**Status:** `NEW` **L4**
**File:** `apps/api/src/engine/postgres-effect-handler.ts:107-108`
EffectHandler constructor takes a callback that hooks back into OrderIntentProcessor. Circular path: Effect → callback → Processor → Effect. Hard to test.

### P5 — `getNodeOutputs()` loses node transition information
**Status:** `NEW` **L2**
**File:** `apps/api/src/engine/postgres-state-store.ts:23-30`
A node "firing then stopping" is indistinguishable from a node "never firing." Transition information lost on persistence.

### P6 — Synchronous DAG vs async effect commit ordering
**Status:** `NEW` **L2**
**Files:** `packages/shared/src/blueprints/run.ts:65-131`, `apps/api/src/engine/postgres-state-store.ts`
runDAG is pure/sync, but reads `nodeStateMap` that has been mutated by previous (async) ticks. If a tick reads stale state before async writes commit, it computes on stale data.

### P7 — `PortfolioFeed.poll()` initial call not awaited
**Status:** `FIXED` **L3**
**File:** `apps/api/src/feeds/portfolio-feed.ts:61-71,97-98`
`void poll()` runs the first poll asynchronously. If it fails, subscribers never get initial data, but the timer keeps firing on schedule.

### P8 — Synchronous feed callbacks → async processTick = unbounded queue growth
**Status:** `NEW` **L2**
**Files:** `apps/api/src/engine/feed-bridge.ts:72-87,90-107,110-124,127-146`, `orchestrator.ts:108-114`
Feed callbacks are sync, processTick is async. Ticks accumulate in `tickQueue` Promises if they arrive faster than they're consumed. No backpressure.

---

## Polymarket Integration (additional)

### O22 — Duplicate `ClobCreds` type definition
**Status:** `NEW` **L4**
**Files:** `apps/api/src/executor/polymarket-order-client.ts:9-16` (local type), `polymarket-data-client.ts:153-160` (exported)
Two definitions, files import from different sources. Drift inevitable.

### O23 — `ORDER_CONFIRMATION_ATTEMPTS = 20` and `DELAY_MS = 500` hardcoded with no jitter or backoff
**Status:** `NEW` **L3**
**File:** `apps/api/src/executor/polymarket-order-client.ts:31-32`
Polling loop has flat retry. While `polymarket-data-client.ts` implements proper exponential backoff with jitter. Inconsistent retry strategy across the same package.

### O24 — Different ping intervals across WebSocket clients (5s vs 15s)
**Status:** `NEW` **L4**
**Files:** `apps/api/src/feeds/market-feed.ts:83` (15_000ms), `crypto-feed.ts:61` (5_000ms), `apps/web/src/lib/polymarket-rtds.ts:51` (5_000ms)
Three WebSocket clients to similar Polymarket services use different keepalive intervals. No documented reason.

### O25 — Different ping message formats across WebSocket clients
**Status:** `NEW` **L4**
**Files:** `apps/api/src/feeds/market-feed.ts:83` (`{type: 'ping'}` JSON), `crypto-feed.ts:61` (raw `'PING'` string)
Same upstream service, two different ping wire formats. Suggests neither was tested for interop.

### O26 — Schema drift between `DataApiPosition` and `PositionData`
**Status:** `NEW` **L4**
**Files:** `apps/api/src/executor/polymarket-data-client.ts:217-228` (DataApiPosition: avgPrice, curValue), `162-173` (PositionData: avgEntryPrice, value)
Inline transformation in `getPositions()` rather than dedicated mapper. Field renames must be done in two places.

### O27 — CLOB client factory duplicated in 2 files + `RelayClient` factory in onboarding
**Status:** `NEW` **L4**
**Files:** `apps/api/src/executor/polymarket-order-client.ts:92-112`, `polymarket-data-client.ts:175-196`, `apps/api/src/auth/onboarding.ts:69-92`
Three places construct Polymarket clients with slightly different config. Should be a single factory.

### O28 — No 429 rate-limit handling in Polymarket clients
**Status:** `NEW` **L2**
**File:** `apps/api/src/executor/polymarket-data-client.ts:58-61`
Only checks for non-retriable 401/403. While `apps/api/src/utils/alchemy-rpc.ts:36-40` handles 429 + Retry-After header. Polymarket calls have no rate-limit awareness.

### O29 — Order execution can't distinguish "API slow" vs "order definitively failed"
**Status:** `NEW` **L2**
**File:** `apps/api/src/executor/polymarket-order-client.ts:58-90`
Retries until timeout, then throws. No distinct error type for "still pending" vs "rejected." Caller must guess.

### O30 — No caching layer for positions/balance/price history
**Status:** `NEW` **L3**
**Files:** `apps/api/src/executor/polymarket-data-client.ts`, `apps/api/src/handlers/polymarket-handlers.ts`, `backtest-handlers.ts`
Every handler call refetches. Backtest re-pulls full price history on each run. No HTTP-level cache, no in-memory cache.

---

## Visual Canvas / Studio (additional)

### F25 — Studio maintains `nodes`/`edges` in useState AND parallel refs (`nodesRef`, `edgesRef`)
**Status:** `NEW` **L2**
**File:** `apps/web/src/components/blueprint-studio/studio.tsx:173-203,485,502,530,554,573,718,878`
Manual ref sync at 8+ call sites. Single source of truth violated. Easy to introduce drift bugs.

### F26 — Inconsistent node memoization patterns
**Status:** `NEW` **L4**
**Files:** `apps/web/src/components/nodes/input-node.tsx:8`, `rate-limiter-node.tsx:10`, `comparison-node.tsx:5`
Some nodes wrap with `memo()`, some don't. Some inline, some not. Re-render behavior unpredictable.

### F27 — `useStore((s) => s.edges)` from inside a node component couples node to canvas
**Status:** `NEW` **L3**
**File:** `apps/web/src/components/nodes/rate-limiter-node.tsx:19`
Node component reaches into ReactFlow store directly. Should use props or context.

### F28 — Studio + validation duplicate config extraction logic
**Status:** `NEW` **L4**
**Files:** `apps/web/src/components/blueprint-studio/studio.tsx:379`, `studio-validation.ts:47`
Both call `getDefinition().extractConfig`. No centralized helper.

### F29 — Hardcoded handle ID conventions (`input-a`, `input-b`) duplicated across files
**Status:** `NEW` **L4**
**Files:** `studio-persistence.ts:56`, `node-toolbar.tsx:212`, `comparison-node.tsx`
Magic strings everywhere. No type-safe handle definition system.

### F30 — Studio's manual selection debounce conflicts with React Flow's own
**Status:** `NEW` **L3**
**File:** `apps/web/src/components/blueprint-studio/studio.tsx:233-262`
Custom 150ms debounce on edge highlighting via `highlightTimerRef`. React Flow already debounces selection. Two layers of delay.

### F31 — Phantom nodes injected as conditional useMemo with inline opacity styles
**Status:** `NEW` **L4**
**File:** `apps/web/src/components/blueprint-studio/studio.tsx:832-864`
Phantom nodes for connection preview added to the rendered nodes array. Inline `style: { opacity: 0 }`. Should use a separate render layer.

### F32 — Tailwind + inline `style` props + hex colors in className mixed
**Status:** `NEW` **L4**
**Files:** `studio.tsx:841,852,861`, `node-toolbar.tsx:129`, `deploy-sidebar.tsx` (`bg-[#202020]`, `text-[#666]`)
Three styling approaches in one codebase. Hex colors in arbitrary values bypass theme tokens.

### F33 — Auto-layout not composed with node insertion
**Status:** `NEW` **L3**
**File:** `apps/web/src/components/blueprint-studio/studio.tsx:699-703`
`addNodeByType()` positions new nodes relative to last node manually instead of calling `computeLayout()`. Auto-layout only runs on "Fix Layout" button.

### F34 — Z-indices scattered with no stacking context
**Status:** `NEW` **L4**
**Files:** `studio.tsx:894,1043,1063,1095`, `node-toolbar.tsx:129`, `base-node.tsx:6`
`z-10`, `z-[60]`, `z-[65]`, `z-50` scattered. No layer system.

### F35 — `document.querySelector('.react-flow')` direct DOM query
**Status:** `NEW` **L4**
**File:** `apps/web/src/components/blueprint-studio/studio.tsx:691`
`addNodeByType()` queries the canvas DOM element directly instead of using ReactFlow's container ref API.

### F36 — `nodeDataToConfig()` is a separate extraction path from toolbar rendering
**Status:** `NEW` **L2**
**File:** `apps/web/src/components/blueprint-studio/studio-validation.ts:45-54`
Validation has its own config extractor. Toolbar uses spec.extractConfig directly. Two paths to same data.

### F37 — `handleDefaults` stored in node `data` duplicating spec config
**Status:** `NEW` **L2**
**File:** `apps/web/src/components/nodes/types.ts:50`
Each node stores `handleDefaults` in its data object to cache static values for unconnected handles. The config is the source of truth, but the cache exists. Update patterns differ between nodes.

### F38 — Toolbar position computed via `useContainerOffset` + `flowToScreenPosition`
**Status:** `NEW` **L4**
**File:** `apps/web/src/components/blueprint-studio/node-toolbar.tsx:128-139`
Reimplements ReactFlow's positioning logic instead of using compound components or portals.

---

## Effect Runtime Patterns (additional)

### A40 — `getPrivyClient()`/`verifyPrivyToken()` are async outside Effect
**Status:** `NEW` **L2**
**File:** `apps/api/src/handlers/auth-layer.ts:19,33`
Async functions wrapped in `Effect.tryPromise` at call site. Privy caching happens outside Effect. Race condition risk on first load.

### A41 — `apps/api/src/utils/errors.ts` AppError classes are dead code
**Status:** `NEW` **L4**
**File:** `apps/api/src/utils/errors.ts`
Plain class hierarchy (`AppError`, `NotFoundError`, `ValidationError`) defined but never imported. Coexists with the Effect TaggedError hierarchy in shared. (Already partially in A31 — confirming dead-code status.)

### A42 — `Effect.sync(() => unsub())` / `Effect.sync(() => log(...))` trivial wrapping
**Status:** `NEW` **L4**
**Files:** `apps/api/src/handlers/blueprint-stream.ts:62`, `webhook-receiver.ts:41`
Wrapping plain function calls in `Effect.sync` for no benefit. Should be finalizer callbacks or `Effect.logError`.

### A43 — `Promise.all` inside `Effect.gen` instead of separate yields
**Status:** `NEW` **L4**
**File:** `apps/api/src/handlers/portfolio-handlers.ts:55-63`
`yield* query(async () => Promise.all([...]))`. Composition happens in callback, not Effect-native parallel via `Effect.all`. Error origin opaque.

### A44 — `auth-handlers.ts` accesses `payload.walletAddress` without decoding
**Status:** `NEW` **L2**
**File:** `apps/api/src/handlers/auth-handlers.ts`
Direct property access on the payload instead of validating against the endpoint's payload schema. Skips validation.

### A45 — `setTimeout(process.exit, 500)` is a wall-clock race
**Status:** `NEW` **L3**
**File:** `apps/api/src/server.ts:102`
Shutdown waits 500ms then forcibly exits. No `await` on collector cleanup. Same root issue as D10 (shutdown timeout mismatch) — confirming.

### A46 — `Effect.runSync(AppConfig)` at module load crashes process before server starts
**Status:** `NEW` **L3**
**File:** `apps/api/src/config/env.ts:55`
Eager resolution at import time. Missing env var → process death before server.ts even tries to launch. No graceful error path.

### A47 — `CurrentUser` Context.Tag never provided by a Layer
**Status:** `NEW` **L4**
**File:** `apps/api/src/handlers/auth-layer.ts:10-12`
Defined as Tag but every handler manually `yield* resolveCurrentUser`. Should be in a Layer so handlers can `yield* CurrentUser` directly.

### A48 — `Stream.asyncPush` in blueprint-stream has no client disconnect handling
**Status:** `NEW` **L2**
**File:** `apps/api/src/handlers/blueprint-stream.ts:44-65`
Stream body doesn't guarantee completion if client disconnects mid-send. No timeout/backpressure for slow clients. Subscription leak risk if finalizer doesn't fire atomically.

### A49 — `webhook-receiver.ts` swallows errors into log + returns 200 OK
**Status:** `FIXED` **L2**
**File:** `apps/api/src/handlers/webhook-receiver.ts:37-43`
`Effect.tryPromise(...).pipe(Effect.catchAll(err => log(...)))`. Client gets 200 even when processTick failed. No retry, no structured error to caller.

---

## Frontend Routes / Pages

### F39 — Auth guard via `useEffect` + `navigate()` instead of TanStack Router's `beforeLoad`
**Status:** `NEW` **L3**
**File:** `apps/web/src/routes/_app.tsx:320-324`
Imperative redirect after render instead of declarative `beforeLoad` hook. Component renders briefly before redirecting.

### F40 — `_app` layout does data fetching (blueprint list + localStorage colors)
**Status:** `NEW` **L4**
**File:** `apps/web/src/routes/_app.tsx:22-51`
Layout root mixes data fetching, color state, and layout concerns. Should delegate to a Provider or hook.

### F41 — Portfolio page manages 6 separate query states with inconsistent patterns
**Status:** `NEW` **L4**
**File:** `apps/web/src/routes/_app/portfolio.tsx:27-46`
Some checks use `isLoading`, others `!form`, others `isError && !data`. No standard loading-state pattern.

### F42 — Hex color values hardcoded in route classNames
**Status:** `NEW` **L4**
**Files:** `apps/web/src/routes/_app.tsx:239`, `_app/portfolio.tsx:60`, others
Arbitrary `bg-[#232323]`, `text-[#999]` etc. instead of theme tokens. Same as F32 but in routes.

### F43 — Inline `style={}` objects in `_app.tsx` for layout calculations
**Status:** `NEW` **L4**
**File:** `apps/web/src/routes/_app.tsx:123,136,184`
Defeats Tailwind static analysis and tree-shaking.

### F44 — No SEO/meta tags on child routes
**Status:** `FIXED` **L3**
**Files:** `apps/web/src/routes/_app/home.tsx`, etc.
Only `__root.tsx` has `title: 'Predicate'`. Child routes don't override.

### F45 — Vite plugin order: tailwindcss after viteReact/nitro
**Status:** `NEW` **L3**
**File:** `apps/web/vite.config.ts:18-25`
Tailwind plugin should run first to inject styles before JS. Order risk.

### F46 — Inline SVG icons duplicated across routes
**Status:** `FIXED` **L4**
**Files:** `apps/web/src/routes/_app/home.tsx:175-178`, `routes/index.tsx`
Bolt and arrow-up SVGs defined inline in multiple route files instead of reusable Icon component.

### F47 — Direct `localStorage` access in `_app.tsx` initial state setter
**Status:** `NEW` **L3**
**File:** `apps/web/src/routes/_app.tsx:29-36`
Reads localStorage during initial state without SSR guard. Hydration mismatch risk.

### F48 — Provider hierarchy nests QueryClient → ClientProviders → Privy backwards
**Status:** `NEW` **L3**
**Files:** `apps/web/src/routes/__root.tsx:59`, `apps/web/src/components/client-providers.tsx:7`
Privy should wrap Query so query mutations have access to fresh tokens via Privy context. Current order forces token-getter singleton.

### F49 — Settings page queries profile without auth-ready check
**Status:** `NEW` **L3**
**File:** `apps/web/src/routes/_app/settings.tsx:28`
No guard against auth context not being ready. If user navigates manually, queries fire before auth loads.

### F50 — Canvas elements use `style={{ width: '100%' }}` instead of `w-full`
**Status:** `NEW` **L4**
**File:** `apps/web/src/routes/_app/home.tsx:69`
Style approach mixing — confirms F32 pattern.

---

## Node Component Patterns

### N36 — Sparkline rendering duplicated in `market-node.tsx` and `output-node.tsx`
**Status:** `NEW` **L4**
**Files:** `apps/web/src/components/nodes/market-node.tsx:92`, `output-node.tsx:22`
Identical SVG sparkline rendering with different signatures. Should be shared `Sparkline` component.

### N37 — Hex colors hardcoded inline across node components
**Status:** `NEW` **L4**
**Files:** `market-node.tsx:136,182`, `output-node.tsx:63,71`, `comparison-node.tsx:208,209`, `rate-limiter-node.tsx:140`
`#2b948b`, `#4ade80`, `#ef4444` inline in JSX. Same as F32 but in node components.

### N38 — `formatCurrency`/`formatResult`/`formatValue` defined inline per node
**Status:** `NEW` **L4**
**Files:** `market-node.tsx:81`, `math-node.tsx:22`, `console-node.tsx:11`
Three different formatting helpers per node, each handling currency/percentage/large-number differently. Should be a shared formatter.

### N39 — Loading state patterns inconsistent across nodes
**Status:** `NEW` **L4**
**Files:** `market-node.tsx:488` (elaborate skeleton), `output-node.tsx:302` (minimal), `portfolio-node.tsx` (none)
No standard skeleton/placeholder pattern. Each node invents its own.

### N40 — Component-swap on `inputType === 'crypto_price'` instead of variant composition
**Status:** `NEW` **L4**
**File:** `apps/web/src/components/nodes/input-node.tsx:12`
`if (data.inputType === 'crypto_price')` swaps the entire component. Should be variant components in registry.

### N41 — Click handlers call `setNodes()` directly to mutate global state
**Status:** `NEW` **L3**
**Files:** `market-node.tsx:559,594`, `output-node.tsx`
Outcome toggles use `setNodes()` from inside click handlers. Tight coupling to ReactFlow internals.

### N42 — Unused `selected` prop across multiple nodes
**Status:** `NEW` **L4**
**Files:** `delay-node.tsx:20` (`_selected`), `comparison-node.tsx:86`, `logic-gate-node.tsx:24`, `rate-limiter-node.tsx:13`
Prop accepted but ignored except in `logic-gate-node.tsx:136` (NodeResizer). Inconsistent prop usage.

### N43 — Handle labels inconsistent across nodes
**Status:** `NEW` **L4**
**Files:** `market-node.tsx:686` (`<HandleLabel>` component), `output-node.tsx:386` (no labels), `comparison-node.tsx:186` (plain spans)
Three different ways to label handles. Accessibility varies.

### N44 — Static handle arrays defined per node
**Status:** `NEW` **L4**
**Files:** `market-node.tsx:46` (`MARKET_OUTPUT_HANDLES`), `portfolio-node.tsx:10`, `output-node.tsx`
Each node has local handle array constants. Should be in shared types or derived from spec.

### N45 — Progress bar styling: Tailwind `bg-teal/60` vs inline `backgroundColor`
**Status:** `NEW` **L4**
**Files:** `delay-node.tsx:126` (Tailwind), `rate-limiter-node.tsx:135` (inline calculation), `moving-average-node.tsx:135` (Tailwind)
Inconsistent styling approach for the same UI element.

### N46 — Missing ARIA attributes on `role="button"` divs
**Status:** `NEW` **L3**
**Files:** `market-node.tsx:554` and other div-based click targets
`role="button"` set but `aria-pressed`, `aria-label` etc. missing. Accessibility incomplete.

### N47 — `useMultiNodePulses` boilerplate duplicated across nodes
**Status:** `NEW` **L4**
**Files:** `delay-node.tsx:31`, `rate-limiter-node.tsx:22`, `moving-average-node.tsx:23`
Same `useMultiNodePulses(sourceIds)` + ref-based correlation tracking pattern in 3+ nodes. Should be a custom hook.

### N48 — Toolbar `visible` callbacks re-evaluated every render
**Status:** `NEW` **L3**
**File:** `apps/web/src/components/nodes/toolbar-schema.tsx:114,121`
Callback functions on field definitions re-evaluated on every parent render. No memoization.

---

## AI Chat / Landing Page

### AI1 — `blueprint-chat.tsx` is an unimplemented placeholder
**Status:** `FIXED` **L4**
**File:** `apps/web/src/components/chat/blueprint-chat.tsx:1-4`
Marketing copy on landing page promises "AI Assistance" but the component is a stub. Vestigial dead-code that consumers expect to work.

### AI2 — `blueprint-tools.ts` is a stub for AI tool schemas
**Status:** `NEW` **L4**
**File:** `apps/web/src/lib/blueprint-tools.ts:1-4`
Empty placeholder for AI function-calling tools. AI SDK packages are installed but no handler routes or streaming endpoints exist.

### AI3 — AI SDK packages installed but no backend implementation
**Status:** `FIXED` **L4**
**File:** `apps/web/package.json` (`@ai-sdk/anthropic`, `ai`, `@ai-sdk/react`)
Dependencies present, no API route handlers, no streaming endpoints, no token management for AI services. Half-built feature.

### AI4 — `section-ai.tsx` SCENARIOS array hardcoded fake AI demo
**Status:** `NEW` **L3**
**File:** `apps/web/src/components/landing/section-ai.tsx:5-27`
Marketing component presents fictional AI tool outputs as realistic product behavior. Demo content hardcoded as if it were real.

### AI5 — `architecture.tsx:59` uses raw `innerHTML` for Mermaid SVG injection
**Status:** `FIXED` **L2**
**File:** `apps/web/src/routes/architecture.tsx:59`
`hostRef.current.innerHTML = svg` without sanitization. Currently safe because diagrams are hardcoded, but XSS risk if any user input is ever piped through.

### AI6 — Demo node components duplicate real studio nodes
**Status:** `NEW` **L4**
**File:** `apps/web/src/components/landing/demo-nodes.tsx:1-5`
Static demo nodes with hardcoded data duplicate real studio node structure. Two implementations to maintain.

### AI7 — Mermaid diagram definitions embedded as raw JS strings
**Status:** `FIXED` **L4**
**File:** `apps/web/src/routes/architecture.tsx:6-75`
`diagrams.thesisLoop`, `diagrams.trustBoundaries` as inline string literals. No external diagram source.

### AI8 — Inline animation timings coupled to demo scenario text length
**Status:** `NEW` **L4**
**File:** `apps/web/src/components/landing/section-ai.tsx:44-47,119-121`
`d.typingSpeed`, `getScenarioDuration()` brittle to copy changes. No centralized animation config.

### AI9 — Anthropic branding hardcoded in landing without attribution config
**Status:** `NEW` **L4**
**File:** `apps/web/src/components/landing/section-ai.tsx:225-226`
"Claude by Anthropic" as static text. No versioning, no attribution layer.

### AI10 — Marketing copy hardcoded throughout `routes/index.tsx`
**Status:** `FIXED` **L4**
**File:** `apps/web/src/routes/index.tsx:9-127`
Footer, nav, hero copy hardcoded. No content management layer.

---

## CI/CD / Deployment

### CI1 — `packages/shared` has no build script — CI never validates it builds
**Status:** `NEW` **L3**
**Files:** `packages/shared/package.json`, `.github/workflows/ci.yml:17`
CI runs `pnpm test` but shared has no `build` script. Build issues only surface in downstream consumers.

### CI2 — `packages/shared` exports `./src/index.ts` directly (not compiled)
**Status:** `NEW` **L3**
**File:** `packages/shared/package.json:6-8`
Consumers receive raw TypeScript instead of `dist/`. Production builds break unless using ts-node or relying on bundler resolution.

### CI3 — Dockerfile install uses `--prod=false` for build stage
**Status:** `NEW` **L4**
**File:** `apps/api/Dockerfile:10`
Wastes layer size and build time. Build-only stage shouldn't include all dev dependencies.

### CI4 — Dockerfile production runner re-installs from lockfile
**Status:** `NEW` **L4**
**File:** `apps/api/Dockerfile:28-31`
Production stage copies lockfiles and runs full install instead of reusing builder artifacts. Cache-miss pattern.

### CI5 — Dockerfile build-shared stage missing tsconfig
**Status:** `NEW` **L3**
**File:** `apps/api/Dockerfile:1-22`
No `COPY packages/shared/tsconfig.json`. Build relies on tsconfig only existing if it happens to be in workspace root copy.

### CI6 — `apps/api/package.json` test script only runs unit tests
**Status:** `NEW` **L3**
**File:** `apps/api/package.json:11`
`test` runs `tests/unit`. Integration tests not in default test command. CI runs plain `test` so integration tests don't gate merges.

### CI7 — Husky pre-commit runs full `pnpm test` including integration
**Status:** `NEW` **L3**
**File:** `.husky/pre-commit:10`
Every commit runs all tests including slow integration tests. Diverges from CI's faster unit-only strategy.

### CI8 — TypeScript version mismatch between bot and root
**Status:** `NEW` **L4**
**Files:** `apps/bot/package.json:27` (^5.7.3), root and other apps (^5.7.0)
Non-deterministic builds across packages.

### CI9 — `fly.toml` app name `predicate-api` doesn't match package name `@blueprints/api`
**Status:** `FIXED` **L4**
**File:** `apps/api/fly.toml:2`
Old project name (Predicate) still in deployment config. Name drift.

### CI10 — `deploy-api.yml` runs from repo root but references `apps/api/fly.toml`
**Status:** `NEW` **L4**
**File:** `.github/workflows/deploy-api.yml:17`
Fly CLI requires config at root or explicit path handling.

### CI11 — Turbo task env includes overly broad `DATABASE_URL` and `VITE_*`
**Status:** `NEW` **L2**
**File:** `turbo.json:8`
DB credentials in cache key. Web-only env vars trigger api cache invalidation.

### CI12 — CI lints with `biome check .` (read-only) but pre-commit uses `--write`
**Status:** `NEW` **L3**
**Files:** `.github/workflows/ci.yml:16`, `.husky/pre-commit`
CI is strict, pre-commit auto-fixes. Drift between local and CI enforcement.

---

## Spec.md Documentation Drift

### SPEC1 — Tables in actual schema not described in spec
**Status:** `NEW` **L4**
**Files:** `apps/api/src/db/schema.ts` vs `spec.md` section 6
`orderExecutionAttempts` (line 104), `portfolioSnapshots` (198), `telegramLinkTokens` (220), `cashFlows` (243). All exist in production, none in spec.

### SPEC2 — User table has fields not in spec
**Status:** `NEW` **L4**
**File:** `apps/api/src/db/schema.ts` users table
`telegramChatId`, `swapInProgress`, `lastSwapAttemptAt`, `lastDepositSyncAt` are in production but spec section 6 doesn't mention them.

### SPEC3 — SSE event union includes events not in spec
**Status:** `NEW` **L4**
**File:** `packages/shared/src/blueprints/types.ts:81-103`
`order_manual_review`, `blueprint_stopped`, `notification` exist; spec lists 7, actual has 10.

### SPEC4 — Spec describes node types that don't exist in registry
**Status:** `NEW` **L4**
**File:** `spec.md` lines 1366-1367, 1371, 511-515, 170-174
Decision, signal, crypto_monitor described in spec; none exist in `packages/shared/src/nodes/registry.ts`.

### SPEC5 — Production node types not in spec
**Status:** `NEW` **L4**
**Files:** `packages/shared/src/nodes/` (portfolio, notification, console_inspector, manual_button)
Four production node types completely undocumented in spec section 12.3.

### SPEC6 — `apps/bot` Telegram bot service entirely undocumented
**Status:** `NEW` **L4**
**Files:** `apps/bot/`, `spec.md` section 4
Spec shows only `apps/web` and `apps/api`. Bot service unmentioned.

### SPEC7 — Background collectors (snapshot, swap, deposit-sync) not in spec
**Status:** `NEW` **L4**
**Files:** `apps/api/src/engine/snapshot-collector.ts`, `swap-collector.ts`, `deposit-sync.ts`, `spec.md` section 2.5
Spec describes a single tick-driven Node process. Actual has 3+ background polling collectors.

### SPEC8 — Spec section 13 (AI Chat Integration) is entirely unimplemented
**Status:** `NEW` **L4**
**File:** `spec.md` section 13 (lines 1421-1455)
System prompt, tool definitions, streaming all described. Zero corresponding implementation in `apps/api/src/handlers/` or `apps/web/src/components/chat/`.

### SPEC9 — `RiskCheckResult` has `reasonCode`/`details` fields not in spec
**Status:** `NEW` **L4**
**Files:** `packages/shared/src/blueprints/types.ts:158-173`, `spec.md` line 924
Production type is richer than documented.

### SPEC10 — Spec describes REST routes; actual uses Effect HttpApi builder
**Status:** `NEW` **L4**
**Files:** `apps/api/src/server.ts:34-52`, `spec.md` section 7
Architecture-level divergence: spec didn't capture the Effect-TS rewrite.

---

## Security Patterns

### S1 — No rate limiting on auth/onboarding endpoints
**Status:** `NEW` **L2**
**Files:** `apps/api/src/handlers/auth-handlers.ts`, `apps/api/src/auth/onboarding.ts`
No middleware or per-user throttling. Concurrent onboarding calls cause race conditions.

### S2 — Error messages leak external service status (Privy/CLOB)
**Status:** `NEW` **L3**
**Files:** `apps/api/src/auth/onboarding.ts:198`, `apps/api/src/auth/privy-signer.ts:111,151`
HTTP status codes and error messages from third parties returned in exception chains. Reveals upstream state to clients.

### S3 — `loadCreds()` has no in-memory zero-ing of plaintext credentials
**Status:** `NEW` **L3**
**File:** `apps/api/src/handlers/portfolio-handlers.ts:25-41`
Decrypts to plaintext in memory on every request. No `Buffer.fill(0)` after use. Secrets sit in heap until GC.

### S4 — No CSP headers
**Status:** `NEW` **L3**
**File:** `apps/api/src/server.ts`
No Content-Security-Policy middleware. Frontend vulnerable to inline script injection if any sink is misused.

### S5 — No HSTS / X-Frame-Options / X-Content-Type-Options headers
**Status:** `NEW` **L3**
**File:** `apps/api/src/server.ts`
Missing all security defense-in-depth headers.

### S6 — Privy private key parsed via string replacement without PEM validation
**Status:** `NEW` **L3**
**File:** `apps/api/src/auth/privy-signer.ts:61-63`
Env var → string `.replace(/\\n/g, '\n')` → `crypto.createPrivateKey()`. Malformed env causes crypto runtime errors instead of startup validation.

### S7 — No local enforcement of token expiration
**Status:** `NEW` **L2**
**File:** `apps/api/src/handlers/auth-layer.ts:33-37`
Only Privy's `verifyAccessToken()` validates expiry. If Privy is down, no fallback. No max-age cap, no cache headers.

### S8 — Onboarding 5-minute lock TTL is a race window
**Status:** `NEW` **L2**
**File:** `apps/api/src/auth/onboarding.ts:245-251`
(Already noted as A18-related; confirming the security angle.) Concurrent requests within 5min see stale status.

### S9 — `console.error()` in `telegram.ts` may log API responses with tokens
**Status:** `NEW` **L2**
**File:** `apps/api/src/utils/telegram.ts:50`
No sanitization. If Telegram API echoes the bot token in an error response, it lands in logs.

### S10 — `loadCreds()` decrypts user blob without re-verifying ownership
**Status:** `NEW` **L2**
**File:** `apps/api/src/handlers/portfolio-handlers.ts:34`
Currently safe because the user object comes from `resolveCurrentUser`. But the function takes a `user` param — if a caller ever passes a user constructed from request data, cross-user decryption is possible.

### S11 — JSONB path queries use `->>` with raw template literals
**Status:** `NEW` **L2**
**File:** `apps/api/src/handlers/portfolio-close-position.ts:32,48,49,50`
`sql\`${blueprints.definition} ->> 'systemManaged' = ${MANUAL_PORTFOLIO_SYSTEM_MARKER}\``. Currently safe — value is a constant — but the pattern is fragile if the constant is ever swapped for user input.

### S12 — No UUID format validation on `:id` URL params before DB lookup
**Status:** `NEW` **L3**
**File:** `apps/api/src/handlers/blueprint-stream.ts:13-14`
Blueprint ID from URL passed directly to query. Drizzle handles type coercion but malformed IDs hit the DB before validation.

### S13 — SSE subscription `bufferSize: 'unbounded'`
**Status:** `NEW` **L2**
**File:** `apps/api/src/handlers/blueprint-stream.ts:57-58`
No per-client backpressure. Slow client = unbounded memory growth.

### S14 — CORS `allowedOrigins` split by comma with no validation
**Status:** `NEW` **L2**
**File:** `apps/api/src/server.ts:62`
`env.ALLOWED_ORIGINS.split(',').map((s) => s.trim())`. Misconfiguration (extra space, wildcard, or trailing comma) could allow unintended cross-origin requests.

### S15 — Logs include `walletAddress` and `proxyAddress` PII
**Status:** `NEW` **L3**
**File:** `apps/api/src/auth/onboarding.ts:109,125,161,186,202`
Wallet addresses are pseudo-PII. Cross-system correlation possible if logs are aggregated.

### Round 21 — Secrets & Key Management

- [S16] **NEW** **L4** `apps/api/.env`, `.gitignore:5` — `apps/api/.env` exists on disk with real production-like secrets (PRIVY_APP_SECRET, POLYMARKET_BUILDER_API_KEY/SECRET/PASSPHRASE, DATABASE_URL, ANTHROPIC_API_KEY, TELEGRAM_BOT_TOKEN, ALCHEMY, CLICKHOUSE, LANGFUSE, EXA, RESEND). **Agent D flagged this as L1 "secrets committed to VCS" — VERIFIED WRONG: the file is gitignored at `.gitignore:5`, has never been tracked, and does not appear in `git log --all --full-history -- apps/api/.env`.** The real finding is local-disk hygiene: developers keep long-lived real secrets in plaintext files in their home directory instead of using 1Password / direnv / chamber / AWS Secrets Manager. Downgraded to L4 hardening only. Do not treat as a secret-rotation emergency.
- [S17] **NEW** **L2** `apps/api/src/auth/encryption.ts:16-26` — `getEncryptionKey()` loads `CREDENTIALS_ENCRYPTION_KEY` with no key versioning; every credential blob is encrypted with a single key, and there is no `{keyId, ciphertext}` envelope or key-rotation migration path. A compromise forces a full cold re-onboarding of every user. Add a key-ID column on `users.encryptedCredentials`, maintain overlapping active/previous keys, and provide a re-encrypt migration.
- [S18] **NEW** **L2** `apps/api/src/handlers/auth-handlers.ts:23-42` — On wallet identity change (new `walletAddress` or Privy wallet ID), the handler sets `encryptedCredentials = null` to force CLOB re-derivation. If an attacker hijacks a Privy session and calls `Auth.onboard` with a controlled wallet, the original user's credentials are cleared and fresh attacker-bound credentials are derived. Add out-of-band confirmation (email/Privy re-auth) and audit the wallet-change event as a security-critical transition.
- [S19] **NEW** **L3** `apps/api/src/auth/encryption.ts:51`, `apps/api/src/feeds/portfolio-feed.ts`, `apps/api/src/executor/order-executor.ts`, `apps/api/src/engine/snapshot-collector.ts`, `apps/api/src/executor/order-execution-reconciler.ts` — `decryptCredentials()` has zero audit logging; no record of when, for which user, or for what operation credentials were decrypted. In a security incident there is no way to determine what was accessed. Emit a dedicated audit event (separate stream from general logs) before every decrypt.
- [S20] **NEW** **L4** `apps/api/src/config/env.ts:51` — `ANTHROPIC_API_KEY` is `Config.option` but NOT wrapped in `Config.redacted()`; any `.toString()` / log / error message that carries the config object will reveal the key. Wrap with `Config.map(Redacted.make)` like the other secrets.
- [S21] **NEW** **L1** `apps/api/src/`, `apps/web/src/` — **Zero geo-restriction logic in entire codebase.** No OFAC screening, no country-based blocking, no IP filtering, no VPN detection, no geofencing. Polymarket blocks OFAC-sanctioned countries (Russia, Iran, North Korea, Cuba, Syria, Belarus, Venezuela, Myanmar) plus regulatory-restricted countries (France, Belgium, Switzerland, Poland, Portugal, Hungary, Italy, Ukraine, Singapore). Implement: IP check on every API request against blocked country list; reject orders from restricted regions; add OFAC country list as env-configurable allowlist/blocklist.
- [S22] **NEW** **L1** `apps/web/src/components/auth/login-form.tsx`, `apps/api/src/handlers/auth-layer.ts` — **No age verification.** Polymarket requires 18+, enforced via KYC document check. This platform has no age gate, no DOB collection, no self-declaration checkbox at signup. A minor can sign up with an email and trade real money. At minimum: add age self-declaration checkbox at signup (ToS acceptance with "I am 18 or older"), store DOB, block under-18.
- [S23] **NEW** **L1** `apps/api/src/handlers/auth-handlers.ts`, `apps/api/src/auth/onboarding.ts` — **No OFAC wallet screening.** Polymarket screens wallet addresses against the OFAC Specially Designated Nationals (SDN) list. This platform deploys proxy wallets and derives CLOB credentials without checking if the user's wallet address appears on any sanctions list. Implement: query OFAC SDN list (or use a provider like Chainalysis, Elliptic, or TRM Labs) during onboarding before deploying proxy wallet.
- [S24] **NEW** **L1** `apps/web/src/routes/index.tsx:111-112`, `apps/web/src/routes/` — **No Terms of Service, Privacy Policy, or Risk Disclosure.** Polymarket has full ToS (polymarket.com/tos) with age requirements, prohibited jurisdictions, risk disclosures, and trading terms. This platform's footer "Terms" and "Privacy" links are dead `<span>` elements pointing to nonexistent pages. For a trading platform custodying real money, this is a legal requirement. Implement: ToS page (jurisdiction restrictions, age requirement, risk warning, liability limits, AI trading disclosure), Privacy Policy (data collection, Privy/Anthropic/Polymarket data sharing), Risk Disclosure ("you may lose your entire investment").
- [S25] **NEW** **L1** `apps/api/src/engine/deposit-sync.ts`, `apps/api/src/executor/order-executor.ts` — **No AML transaction monitoring.** Polymarket monitors activity patterns and triggers enhanced KYC at high-volume thresholds or suspicious patterns. This platform has zero transaction monitoring — no velocity checks on deposits/withdrawals, no structuring detection, no suspicious activity flagging, no reporting threshold ($10k CTR equivalent). At minimum: flag accounts exceeding configurable volume thresholds (e.g., $10k cumulative deposits, rapid deposit-then-withdrawal patterns) for manual review; log flagged events to audit trail.

## Platform Resilience & Business Continuity (PLATFORM) — Manual audit

Scope: risks that exist in the gap between "the code works" and "the business is viable." Not code bugs — systemic/operational/business risks that no code-review agent would find.

- [PLATFORM1] **NEW** **L1** `apps/api/package.json:23-27` — **Polymarket CLOB v2 migration imminent.** All `@polymarket/*` packages are 0.0.x pre-release pinned to CLOB v1. Polymarket is introducing CLOB v2 next week. The entire order placement, credential derivation, market data, and reconciliation pipeline will need to be updated. No migration plan, no feature flag to switch between v1/v2, no compatibility layer, no canary testing against v2 endpoints. This is the single most time-sensitive issue in the tracker. Action: read CLOB v2 docs immediately, assess breaking changes, build adapter layer or feature flag for v1→v2 cutover.
- [PLATFORM2] **NEW** **L1** `apps/api/src/engine/orchestrator.ts`, `apps/api/src/executor/order-executor.ts` — **No detection of mass order failures.** If Polymarket ships a breaking API change (or CLOB v2 goes live and v1 is deprecated), every running blueprint's orders will start failing. There's no circuit breaker that detects "all orders failing with 400/401" and pauses all blueprints globally. Users' risk budgets get consumed by failed orders with no alert. Implement: global order-failure rate monitor; if >N% of orders fail in a time window, trigger PROD1 (global kill switch) automatically.
- [PLATFORM3] **NEW** **L1** `apps/api/src/auth/onboarding.ts`, `apps/api/src/auth/privy-signer.ts` — **Single point of failure on Privy.** If Privy goes down (outage, deprecation, pricing change, account suspension), zero users can log in AND zero proxy wallet signing operations work. The entire platform is unilaterally dependent on Privy with no fallback auth or signing mechanism. No health check monitors Privy availability. No cached session fallback for already-authenticated users.
- [PLATFORM4] **NEW** **L1** — **No user fund wind-down plan.** Proxy wallets hold real USDC. If the company stops operating (founder incapacitated, server bill lapses, legal action), funds are stuck. Proxy wallet signing keys are derived via Privy — if the Privy account is closed, signing capability is lost forever. No documented procedure for returning funds, no admin tool for bulk withdrawal, no dead-man's switch. Users' money becomes inaccessible.
- [PLATFORM5] **NEW** **L2** `apps/api/src/engine/orchestrator.ts` — **Market resolution while blueprint is running.** When a Polymarket market resolves, blueprints with open orders or pending intents on that market are not notified. Orders fail at Polymarket but the blueprint keeps ticking, risk engine counts failures against rate limit, user sees cryptic "order failed" with no "market resolved" explanation. Implement: subscribe to market resolution events; auto-stop or pause affected blueprints; surface resolution to user.
- [PLATFORM6] **NEW** **L2** `apps/api/src/auth/usdc-swap.ts:128` — **MEV / front-running on proxy wallet swaps.** USDC→USDC.e swaps go through Uniswap V3 on Polygon via public relayer. MEV bots can see the pending tx and sandwich it. The 1% slippage tolerance (FIN19) makes this worse — up to 1% of every swap is extractable. For large deposits this is real money. Consider: private mempool submission (Flashbots Protect on Polygon), tighter slippage, or splitting large swaps.
- [PLATFORM7] **NEW** **L2** — **No resource limits per user.** No cap on: number of blueprints, nodes per blueprint, concurrent running blueprints, SSE connections, webhook endpoints, or API request rate (beyond user-configured risk rules which users can set to max). One user could deploy thousands of blueprints and exhaust the single Fly.io instance for everyone. Implement: per-user quotas on blueprints, concurrent runs, and API calls.
- [PLATFORM8] **NEW** **L2** — **No status page or user communication channel.** If the system goes down, users with running blueprints and open positions have no way to know. No status page, no in-app maintenance banner, no email notifications for outages. Implement: statuspage.io or equivalent; in-app connection-status banner (partially exists via SSE "connected" indicator, but not for system-wide issues).
- [PLATFORM9] **NEW** **L2** — **No support channel.** Users can't contact anyone. No help@ email, no in-app chat, no feedback form, no Discord/Telegram support group. If a trade fails, balance is wrong, or funds are stuck, users have no recourse. Required for any platform handling real money.
- [PLATFORM10] **NEW** **L2** — **Blueprint definitions can't be exported or backed up.** Users can't export blueprints (JSON, file, shareable link). Accidental deletion removes the blueprint AND its entire audit log (CASCADE delete, cf. AUDIT1). No versioning, no undo, no recycle bin. Hours of strategy building can be lost in one click.
- [PLATFORM11] **NEW** **L2** `apps/api/src/handlers/blueprint-handlers.ts`, `apps/api/src/executor/order-executor.ts` — **No API request rate limiting on trading endpoints.** The AI chat has a rate limiter (10 req/60s). The core trading endpoints (deploy, stop, push, close position) have zero rate limiting. A malicious or buggy client can hammer these endpoints. Distinct from RISK (which limits orders/minute, not API requests/minute).
- [PLATFORM12] **NEW** **L3** `apps/web/src/components/chat/blueprint-chat.tsx` — **AI agent prompt injection can modify blueprints.** The AI chat agent has tools that add/configure/deploy nodes. No confirmation step between "AI suggests a change" and "change is applied." A crafted prompt could trick the agent into deploying a blueprint with unintended parameters. The AISDK block noted "no tool-confirmation handshake" but didn't frame it as a prompt injection vector.
- [PLATFORM13] **NEW** **L3** — **No cost metering or per-user usage tracking.** No visibility into: Polymarket API calls per user, DB query volume per user, SSE bandwidth per user, Anthropic token spend per user (beyond daily budget), or infrastructure cost per user. Can't identify which users drive load or cost.
- [PLATFORM14] **NEW** **L2** — **No user onboarding tutorial or product tour.** New users land in the studio with no guidance on how to create a blueprint, add nodes, connect edges, configure markets, or deploy. No tooltip tour, no getting-started wizard, no interactive walkthrough, no sample blueprints to fork. Combined with missing i18n (I18N1) and no help/FAQ section (PLATFORM9), first-time users are left to figure out a complex trading automation tool on their own. For a platform that custodies real money, this is a significant churn and support-ticket risk.
- [PLATFORM15] **NEW** **L2** — **No deploy confirmation.** User clicks "Deploy" and the blueprint immediately starts executing with real money. No "Are you sure?" dialog, no summary of what will happen (which markets, how much USDC, which conditions trigger orders), no dry-run or simulation mode. One misclick deploys a misconfigured blueprint.
- [PLATFORM16] **NEW** **L2** — **No admin panel.** No way to view all users, monitor running blueprints across the platform, suspend a user, force-stop a blueprint, or inspect system health beyond the basic `/health` endpoint. Operating a multi-user trading platform without admin tooling means every operational task requires direct DB access.
- [PLATFORM17] **NEW** **L2** — **No session timeout or idle logout.** If a user walks away from their laptop with the app open, the session stays active indefinitely. No idle timeout, no auto-logout, no re-authentication for sensitive operations (deploy, close position, withdraw). Combined with no MFA (S22), a physically accessible device = full account access.
- [PLATFORM18] **NEW** **L3** — **No 404 page.** Navigating to a nonexistent route shows a blank page or React error. No friendly "page not found" with navigation back to the app. Already noted in ERR4 but not framed as a product gap.
- [PLATFORM19] **NEW** **L3** — **No keyboard shortcut help.** Studio has keyboard shortcuts (Cmd+K for command palette, Delete for node removal, Escape for deselect) but no discoverable help modal or cheat sheet. Users don't know shortcuts exist.
- [PLATFORM20] **NEW** **L3** — **No account deletion UI.** GDPR1 flags the missing backend endpoint. This is the frontend side: no "Delete my account" button anywhere in settings/profile. Users can't even find where to request deletion.
- [PLATFORM21] **NEW** **L4** — **No favicon.** Browser tab shows default icon. Minor but signals "unfinished product" to every user on every visit.
- [PLATFORM22] **NEW** **L4** — **No robots.txt or sitemap.** Search engines can't properly index the landing page. SEO basics missing.

## Product UX Gaps (UX) — Manual audit

Scope: missing screens, broken flows, violated UX principles. Not code bugs — product design gaps visible to any user within 5 minutes of using the app.

### Missing Screens / Views

- [UX1] **NEW** **L2** — **No dashboard / home overview.** `/home` exists but appears to be a blueprint list with a decorative background. No at-a-glance view of: total portfolio value, running blueprints count, today's P&L, active positions, recent activity feed, system health. Users land in the app with no summary of what's happening. Every trading platform has this.
- [UX2] **NEW** **L2** — **No trade detail view.** Orders are listed in a table on the portfolio page but clicking an order doesn't show the full lifecycle (created → risk check → approved → filled → P&L impact). Users can't debug why an order failed or understand what happened. The audit log exists on the backend but isn't exposed as a per-trade timeline.
- [UX3] **NEW** **L2** — **No market browser / explorer.** Users must know the exact market slug to search in the market picker. No way to browse trending markets, filter by category, sort by volume/liquidity, or discover new markets. Polymarket's own UI has a full market explorer.
- [UX4] **NEW** **L3** — **No dedicated wallet / funding page.** Funding is buried in Settings as a subsection. No clear deposit flow, no withdrawal flow, no transaction history, no USDC→USDC.e swap status visibility. For a platform that custodies real money, the wallet experience should be a first-class screen.
- [UX5] **NEW** **L3** — **No blueprint version history.** Blueprint definitions change over time but there's no way to see what changed, when, or by whom. No diff view, no "revert to previous version," no changelog per blueprint. Combined with no undo (F51), users can't recover from accidental edits.
- [UX6] **NEW** **L3** — **No activity feed / notification center.** Events happen across blueprints (orders filled, risk limits hit, blueprints errored) but there's no unified activity feed or notification bell. Users must open each blueprint individually to see what happened. No unread badges, no notification history.

### Broken / Confusing Flows

- [UX7] **NEW** **L1** — **Onboarding wallet setup is opaque.** After login, the system deploys a proxy wallet, submits 7 approval txs, derives CLOB credentials, and swaps USDC. The user sees a loading state or nothing. No progress stepper, no explanation of what's happening, no "why do I need a proxy wallet?" No retry button if it fails — just a stuck error state (ONBOARD9). Users handling real money need to understand and trust the custody model.
- [UX8] **NEW** **L2** — **Deploy → running has no pre-flight summary.** User configures a blueprint with nodes, edges, conditions. Clicks deploy. No summary screen showing: "This blueprint will trade TOKEN_X when CONDITION_Y, using $Z of your balance, with max daily loss of $W." User doesn't know what they're about to automate. (Extends PLATFORM15 with the specific UX need.)
- [UX9] **NEW** **L2** — **Running blueprint feedback is cryptic.** The running panel shows raw SSE events ("node_fired: market_1", "order_intent_created") that mean nothing to a non-developer. No plain-English translation ("Checking BTC price... Price above $100k, placing buy order for $50..."). Users can't understand what their blueprint is doing in real-time.
- [UX10] **NEW** **L2** — **Error recovery is a dead end.** When a blueprint errors or an order fails, the user sees a red status. There's no guided recovery: no "here's what went wrong," no "try these fixes," no "contact support." The summary panel shows the error event but not the cause or resolution path. User is stuck.
- [UX11] **NEW** **L2** — **"Stop all" doesn't exist.** If a user has 5 running blueprints and something goes wrong (market crash, account compromise, fat finger), there's no way to stop everything at once. Must navigate to each blueprint individually and click stop. (User-facing angle of PROD1.)

### UX Principles Violated

- [UX12] **NEW** **L2** — **No progressive disclosure in the studio.** The blueprint editor shows all node types, all configuration options, all edge types from the start. New users face the full complexity immediately. No guided mode, no "simple vs advanced," no contextual help. A trading automation tool has inherent complexity that needs layered revelation.
- [UX13] **NEW** **L2** — **Destructive actions have no friction.** Delete blueprint (permanent + cascades audit log), stop running blueprint (kills in-flight orders), disconnect Telegram — all happen on single click with no confirmation dialog. Only deploy has no confirmation (PLATFORM15); deletion also has none.
- [UX14] **NEW** **L3** — **No visual feedback for save state.** The studio autosaves on a 1-second debounce but the user has no persistent indicator of save status ("Saved" / "Saving..." / "Unsaved changes" / "Error saving"). The error accordion shows validation errors but not persistence status. Users don't know if their changes are saved.
- [UX15] **NEW** **L3** — **No visual connection between money and actions.** Nowhere in the studio does the user see their current USDC balance alongside the blueprint configuration. The output node accepts an "amount" field but doesn't show "you have $X available" or "this would use Y% of your balance." The money context is completely separated from the configuration context.
- [UX16] **NEW** **L3** — **Inconsistent navigation model.** Sidebar shows blueprint list. Clicking a blueprint opens the studio. Portfolio and Settings are separate top-level routes. But there's no breadcrumb, no back button behavior, no navigation history. Going from portfolio → blueprint requires clicking in the sidebar. The information architecture is flat rather than hierarchical.
- [UX17] **NEW** **L3** — **No empty states with guidance.** New user with zero blueprints — what do they see on `/home`? Zero positions on portfolio — just a blank table or "no data"? The empty-canvas component exists in the studio but other screens likely show blank tables with no call-to-action.
- [UX18] **NEW** **L3** — **Color has no semantic meaning.** Blueprints get random colors (with a color picker). Node types have different visual styles. But color isn't used to communicate state: running vs stopped vs error blueprints aren't color-coded differently in the sidebar. The phase indicator in deploy-panel uses color but it's a small dot, not a prominent signal.

---

## Observability / Telemetry

### OBS1 — Logger has no correlation/request/trace ID propagation
**Status:** `NEW` **L3**
**File:** `apps/api/src/utils/logger.ts:1-13`
Logger accepts structured data but has no mechanism to automatically include request/correlation IDs or trace IDs that flow through async operations. Cross-service causal chains cannot be reconstructed from logs.

### OBS2 — Order execution catch blocks drop blueprintId context
**Status:** `NEW` **L3**
**File:** `apps/api/src/executor/order-executor.ts:145-151`
Error logs in order processing catch paths omit blueprintId, so failures across `risk_check → approved → executing` transitions can't be correlated to the originating blueprint.

### OBS3 — No HTTP request/response logging middleware
**Status:** `NEW` **L3**
**File:** `apps/api/src/server.ts:66-77`
Only `HttpMiddleware.logger` is wired. No structured request body/status/timing logs, no request-scoped context injection. Request-level observability is absent.

### OBS4 — Audit log conflated with observability log
**Status:** `NEW` **L2**
**Files:** `apps/api/src/executor/order-executor.ts:342-357`, `apps/api/src/handlers/audit-log-handlers.ts:11-66`
Compliance-grade audit entries and debug observability events share the same `audit_log` table with inconsistent payloads, preventing either use case from having a clean schema. Related to D4 but specifically the dual-purpose confusion.

### OBS5 — Health check ignores downstream service dependencies
**Status:** `NEW` **L3**
**File:** `apps/api/src/handlers/health-handlers.ts:8-50`
Readiness probe only checks runtime + DB. Polymarket API, Alchemy, Telegram, and feed data sources are not probed — a passing `/ready` does not guarantee blueprint execution viability. Distinct from D16 (which is about schema/migration state).

### OBS6 — snapshot-collector swallows per-user failures with only a counter
**Status:** `NEW` **L3**
**File:** `apps/api/src/engine/snapshot-collector.ts:268-282`
Per-user catch only increments a counter; no per-failure metric, no categorisation, no list of which users failed. Silent partial failures.

### OBS7 — No `unhandledRejection`/`uncaughtException` handlers
**Status:** `NEW` **L2**
**File:** `apps/api/src/server.ts:108-113`
Only the startup error is caught. Stray promise rejections from feed subscriptions, event bus listeners, or background timers crash silently or take the process down with no structured log.

### OBS8 — No metrics emission or SLO definitions anywhere
**Status:** `NEW` **L3**
**Directory:** `apps/api/src/`
No counters, histograms, or gauges emitted. No latency tracking for order execution, reconciliation, or tick processing. No SLO budget to alert against.

### OBS9 — `failed-intent-events` module is effectively dead
**Status:** `NEW` **L4**
**Files:** `apps/api/src/executor/failed-intent-events.ts`, `apps/api/src/handlers/blueprint-handlers.ts`
Imported only in blueprint-handlers. Failure reasons still stored only in the overwritable `orderIntents.error` column. No structured failure event log or dead-letter queue.

### OBS10 — Order reconciler has no per-attempt observability
**Status:** `NEW` **L3**
**File:** `apps/api/src/executor/order-execution-reconciler.ts:40-64`
Polls intents without logging individual attempts, lease conflicts, or delay computations. Only a summary error log if the whole loop fails. Individual reconciliation behavior is opaque.

### OBS11 — Feed tick failures logged without failure counters
**Status:** `NEW` **L3**
**File:** `apps/api/src/engine/feed-bridge.ts:75-85`
Failures are logged but not counted per-feed or aggregated. Dropped ticks from crashed handlers have no alerting mechanism.

---

## Studio Interaction Architecture

### F51 — No undo/redo history layer in the studio
**Status:** `NEW` **L3**
**File:** `apps/web/src/components/blueprint-studio/studio.tsx`
`persistCurrent()` debounces changes straight to the API without maintaining a transaction log or local undo stack. Users cannot revert edits — only "saved / invalid" state is exposed.

### F52 — Copy/paste is entirely unimplemented
**Status:** `NEW` **L3**
**File:** `apps/web/src/components/blueprint-studio/context-menu.tsx:267-269`
Context menu exposes "Duplicate" via callback, but Cmd+C/Cmd+V are never bound, there is no clipboard serialization layer, and cross-instance pasting is impossible.

### F53 — Keyboard shortcut registry is scattered with collision risk
**Status:** `NEW` **L3**
**Files:** `apps/web/src/components/blueprint-studio/command-palette.tsx:106-113`, context-menu and empty-canvas escape handlers, ReactFlow's built-in Delete
Cmd+K is installed globally by the command palette; Escape/Delete are handled ad hoc elsewhere. No central registry means double-binding is an easy regression.

### F54 — Selection state is not cleared when the loaded blueprint changes
**Status:** `NEW` **L2**
**File:** `apps/web/src/components/blueprint-studio/studio.tsx:335`
Loading a new blueprint does not reset `selectedNodeId`/`selectedEdgeId`. Stale selections can point at deleted node IDs after a switch.

### F55 — Selection state lives in studio.tsx, not an exportable store
**Status:** `NEW` **L4**
**File:** `apps/web/src/components/blueprint-studio/studio.tsx:178-179`
Selection refs/setters are local useState, so toolbar visibility, highlights, and context menu dispatch all have to live in the same megacomponent.

### F56 — Validation reruns on every persisted edit
**Status:** `NEW` **L3**
**File:** `apps/web/src/components/blueprint-studio/studio.tsx` (`persistCurrent`)
`validateBlueprint()` is invoked on each debounced save. Rapid multi-node edits trigger N validation passes on the same graph state with no batching.

### F57 — Persistence triggered from four different handlers with no transaction
**Status:** `NEW` **L2**
**File:** `apps/web/src/components/blueprint-studio/studio.tsx:488,534,577` and deletion handlers
`persistCurrent()` is called from `onNodesChange`, `onEdgesChange`, `onConnect`, and deletions. There is no transaction boundary, which is also why undo would need to coalesce at the persistence layer.

### F58 — Context menu is a three-variant union in one useState slot
**Status:** `NEW` **L4**
**File:** `apps/web/src/components/blueprint-studio/studio.tsx:180`
Pane/connection/node variants share one state slot; phantom node generation only observes the connection variant, diverging from the full state machine.

### F59 — Node toolbar animation state couples to data state manually
**Status:** `NEW` **L4**
**File:** `apps/web/src/components/blueprint-studio/node-toolbar.tsx:40-56`
`AnimatedNodeToolbar` keeps an `exiting` flag and `displayNode` in sync via manual RAF + timeout. Animation timing is decoupled from data persistence, risking orphaned animations.

### F60 — "Deselect all" is open-coded across three code paths
**Status:** `NEW` **L4**
**File:** `apps/web/src/components/blueprint-studio/studio.tsx:951,1090,1130,1138`
Closing the context menu and pane-click handling both clear selection, but via separate ad hoc `setSelectedNodeId(null)` + `setContextMenu(null)` calls. No single "deselect all" action.

### F61 — No explicit touch gesture layer on the canvas
**Status:** `NEW` **L3**
**File:** `apps/web/src/components/blueprint-studio/studio.tsx:612-614`
`onConnectEnd` branches on `changedTouches`, but non-connection touch gestures (pan/zoom) rely entirely on ReactFlow internals with no documented touch handling of our own.

---

## Drizzle / Query Patterns

### D18 — Repeated `.select().from(users).where(eq(users.id, ...))` lookups
**Status:** `NEW` **L4**
**Files:** `apps/api/src/engine/postgres-effect-handler.ts:228`, `auth/onboarding.ts:228`, `executor/order-execution-reconciler.ts:142`, `executor/order-executor.ts:258`, `auth/usdc-swap.ts:69`
Same unselected `SELECT * FROM users WHERE id = ?` query reimplemented in five places. Should be a single helper; also pulls all 13 user columns when only a subset is ever used (see D19).

### D19 — `select()` without explicit fields pulls entire rows
**Status:** `NEW` **L4**
**Files:** `apps/api/src/handlers/blueprint-handlers.ts:43-48`, `executor/order-executor.ts:258`, `executor/order-execution-reconciler.ts:142`, `auth/onboarding.ts:228`
Callers use `.select().from(...)` with no field list. Consumers are implicitly coupled to the full row shape, and schema additions bloat query payloads silently.

### D20 — Raw `db.execute(sql\`... RETURNING ...\`)` mixed with typed builders
**Status:** `NEW` **L4**
**File:** `apps/api/src/executor/order-execution-attempts.ts:88`
Raw SQL with snake_case column mapping sits alongside typed query-builder calls in the same package. Two abstraction levels for the same table.

### D21 — Onboarding performs multi-step writes without a transaction
**Status:** `NEW` **L2**
**File:** `apps/api/src/auth/onboarding.ts:271-287`
Three separate UPDATEs (proxy wallet, credentials, completion flag) with no `db.transaction`. Partial failure leaves the user in a half-onboarded state.

### D22 — `close-position` pattern: `onConflictDoNothing().returning()` then fallback re-query
**Status:** `NEW` **L4**
**File:** `apps/api/src/handlers/portfolio-close-position.ts:58-74`
On conflict, `returning()` yields null and the handler issues a second SELECT to resolve the row. Two queries where a single `INSERT ... ON CONFLICT DO UPDATE RETURNING` would suffice.

### D23 — Manual JOINs with `eq(a.fk, b.id)` instead of Drizzle relations
**Status:** `NEW` **L4**
**Files:** `apps/api/src/handlers/portfolio-handlers.ts:86`, `handlers/audit-log-handlers.ts:44`
LEFT JOINs written by hand against foreign key columns. Drizzle relation helpers would centralise the join shape and survive schema renames.

### D24 — Unsafe casts bypass Drizzle type narrowing in risk-engine
**Status:** `NEW` **L2**
**File:** `apps/api/src/executor/risk-engine.ts:57,164`
`created as unknown as RulesRow` and `fills as FilledOrderRow[]` discard inferred row types. Any schema change now silently passes through these casts.

### D25 — `.returning({ ... })` picks a subset, leaking partial contract to callers
**Status:** `NEW` **L4**
**File:** `apps/api/src/handlers/portfolio-close-position.ts:112`
`createClosePositionIntent` returns `{ id, status }` only. Consumers must know which fields are available; if a third field is later needed the entire signature must change.

### D26 — Inconsistent null-handling on `.returning()`
**Status:** `NEW` **L2**
**Files:** `apps/api/src/executor/order-intent-processor.ts:80-86`, `handlers/blueprint-handlers.ts:87`
One site null-checks `[intent]` and returns false; the other assumes rows always come back. No unified "row may be missing" contract.

### D27 — `swap-collector` iterates users sequentially with per-row DB writes
**Status:** `NEW` **L3**
**File:** `apps/api/src/engine/swap-collector.ts:32-55`
Loops users and calls `swapUsdcToUsdcE(user.id)` one at a time with no batching or parallelism. Scales linearly with user count even though writes are independent.

### D28 — Inline `sql\`(select coalesce(max(...), 0) + 1)\`` for attempt numbering
**Status:** `NEW` **L4**
**File:** `apps/api/src/executor/order-execution-attempts.ts:16-19`
Sequence counter implemented via raw subquery embedded in an INSERT. No ORM abstraction, and the counter silently competes with the retry loop's own logic.

---

## Error Recovery & Resilience (REC)

- [REC1] **NEW** **L2** `apps/api/src/server.ts:84` — `resumeRunningBlueprints()` silently catches DB failures and continues startup, leaving in-memory state diverged from persisted state indefinitely.
- [REC2] **NEW** **L2** `apps/api/src/engine/runtime.ts:146-158` — Failed blueprint resume marks DB as "error" but leaves blueprint registered in-memory, creating stale execution-gate state on restart.
- [REC3] **NEW** **L2** `apps/api/src/executor/order-intent-processor.ts:238-395` — `resumeInFlightIntents()` uses `Promise.allSettled()` but only surfaces rejections after subsequent mutations have already committed, allowing partial state corruption on boot.
- [REC4] **NEW** **L2** `apps/api/src/engine/runtime.ts:181-198` — `orderReconciler.resumeActiveAttempts()` and `orderProcessor.resumeInFlightIntents()` run in sequence; if the second fails the reconciler loop is already running against stale DB state.
- [REC5] **NEW** **L2** `apps/api/src/executor/blueprint-execution-gate.ts:61-67` — `clearBlueprintExecution()` nukes the gate entry while in-flight executions still hold references, silently voiding pending promises.
- [REC6] **NEW** **L1** `apps/api/src/executor/order-executor.ts:245-340` — `executeClaimedIntent()` can submit an order to Polymarket and then fail to persist the orderId, and the recovery path itself never verifies its own DB write succeeded.
- [REC7] **NEW** **L1** `apps/api/src/executor/order-executor.ts:307-339` — Post-submit error routes intent to "manual_review" via audit log only; the reconciler has no awareness of this state and may re-attempt the same order.
- [REC8] **NEW** **L2** `apps/api/src/executor/order-intent-processor.ts:277-389` — Blueprints transitioned to "error" leave their pending intents stuck in "pending" forever with no sweeper to fail them.
- [REC9] **NEW** **L2** `apps/api/src/executor/order-execution-reconciler.ts:220-234` — Catch-block `requeueAttempt()` doesn't verify the requeue itself succeeded; a DB outage permanently drops the attempt from the queue.
- [REC10] **NEW** **L3** `apps/api/src/executor/order-execution-reconciler.ts:16-27` — `computeRequeueDelayMs()` backoff has no jitter, causing thundering-herd requeue storms when many attempts age out simultaneously.
- [REC11] **NEW** **L2** `apps/api/src/executor/polymarket-data-client.ts:32-56` — Circuit breaker half-open state resets failures to 4 and never re-opens on a follow-up failure, letting repeated failures leak through without penalty.
- [REC12] **NEW** **L2** `apps/api/src/executor/polymarket-data-client.ts:63-96` — `withRetry()` returns fallback values indistinguishable from successful calls, so callers can make trading decisions on silent stale data.
- [REC13] **NEW** **L4** `apps/api/src/executor/polymarket-data-client.ts:102-110` — `raceWithTimeout()` clears the timer in both branches but can still log spurious timeout errors when reject and timer fire near-simultaneously.
- [REC14] **NEW** **L3** `apps/api/src/feeds/market-feed.ts:73-116` — WebSocket reconnect has exponential backoff but no overall connect timeout; a hung DNS or TCP handshake blocks the feed indefinitely.
- [REC15] **NEW** **L3** `apps/api/src/feeds/market-feed.ts:81-85` — Ping interval fires every 15s but there's no pong validation; a dead connection looks alive to the manager until the next reconnect.
- [REC16] **NEW** **L3** `apps/api/src/feeds/market-feed.ts:166-176` — `sendSubscription()` throwing during JSON serialization leaks the subscriber callback; no cleanup path invokes the unsubscriber.
- [REC17] **FIXED** **L3** `apps/api/src/engine/webhook-dispatcher.ts:51` — Outgoing webhook POST has a 10s AbortSignal timeout but failures are logged and swallowed with no retry or dead-letter path.
- [REC18] **FIXED** **L3** `apps/api/src/feeds/schedule-feed.ts:45-68` — Cron parse failures surface no error back to the orchestrator; the node silently never fires for the life of the blueprint.
- [REC19] **NEW** **L2** `apps/api/src/engine/postgres-effect-handler.ts:145-180` — `onCompleted` runs `feedBridge.onStop` then DB update sequentially; a swallowed feedBridge failure still marks the blueprint completed while feeds keep running.
- [REC20] **NEW** **L2** `apps/api/src/engine/orchestrator.ts:142-239` — Per-node try/catch in effect dispatch lets a notification failure silently succeed past an order-intent creation in the same tick, with no all-or-nothing semantics.
- [REC21] **NEW** **L2** `apps/api/src/handlers/blueprint-handlers.ts:160-187` — Delete handler performs FK-ordered deletes without a DB transaction; a mid-sequence failure leaves the blueprint row alive with orphaned children or vice versa.
- [REC22] **NEW** **L2** `apps/api/src/engine/postgres-state-store.ts:36-50` — `saveStates()` issues an UPDATE with no explicit isolation level, permitting dirty reads under concurrent READ UNCOMMITTED sessions.
- [REC23] **NEW** **L2** `apps/api/src/executor/order-execution-attempts.ts:9-33` — Unique-constraint retry loop blindly retries 3× without checking whether the collision came from the same process recomputing the same max(), masking idempotency bugs.
- [REC24] **NEW** **L2** `apps/api/src/engine/snapshot-collector.ts:199-230` — On shutdown, initial/interval timers are cleared but an in-flight poll is not awaited; writes can race with DB pool teardown.
- [REC25] **NEW** **L2** `apps/api/src/engine/orchestrator.ts:135-140` — Blueprint tick-queue catches errors to keep the queue alive, but queued work continues to execute after unregister, writing to cleared state.
- [REC26] **NEW** **L2** `apps/api/src/engine/feed-bridge.ts:54-58` — `destroy()` sets a flag but doesn't prevent a mid-flight `reconcileSubscriptions()` from installing new subscribers in parallel, leaking unsubscribers.
- [REC27] **NEW** **L2** `apps/api/src/executor/order-intent-processor.ts:397-398` — `destroy()` clears the in-flight promise map without cancelling the promises, allowing post-destroy DB writes.

---

## Concurrency & Races (RACE)

- [RACE1] **NEW** **L2** `apps/api/src/engine/event-bus.ts:11-19` — `history` Map append + `channels` Set iteration run concurrent with publish()/subscribe()/unsubscribe() with no synchronization; listener mutation during iteration and lost events are possible.
- [RACE2] **NEW** **L2** `apps/api/src/engine/event-bus.ts:22-32` — New subscriber receives buffered history at subscribe time but can observe live events published mid-replay, delivering events out of causal order.
- [RACE3] **NEW** **L2** `apps/api/src/feeds/market-feed.ts:34` — `subscribers` Map<tokenId, Set<callback>> is mutated in subscribe/unsubscribe without locks; concurrent subscribe/unsubscribe on the same token corrupts the Set. Same race shape in `crypto-feed.ts:14`, `schedule-feed.ts:12-13`, `portfolio-feed.ts:28-29`.
- [RACE4] **NEW** **L2** `apps/api/src/engine/feed-bridge.ts:18` — `unsubscribers` Map read+written without atomicity; concurrent `onDeploy()` + `onStop()` calls interleave and either leak subscriptions or double-unsubscribe.
- [RACE5] **NEW** **L2** `apps/api/src/engine/feed-bridge.ts:64-166` — `reconcileSubscriptions()` is queued but not atomic; deploy-immediately-then-stop can reorder to stop→deploy, leaving the feed subscribed when it shouldn't be.
- [RACE6] **NEW** **L2** `apps/api/src/feeds/market-feed.ts:40-62` — Subscription added to Set before `connect()` completes; a tick can fire the callback before the caller has captured the unsubscribe handle.
- [RACE7] **FIXED** **L2** `apps/api/src/feeds/schedule-feed.ts:55-67` — Cron subscription stores the timeout ID, then overwrites it with an interval ID; `unsubscribe()` called in the narrow window clears the wrong timer, leaving the interval running forever.
- [RACE8] **NEW** **L3** `apps/api/src/feeds/market-feed.ts:73-88` — WebSocket subscribe message is sent without waiting for upstream ack; messages can arrive before the server confirms the subscription, surfacing data for tokens the blueprint never asked for.
- [RACE9] **NEW** **L2** `apps/api/src/feeds/crypto-feed.ts:50-109` — `this.connected` flag is checked concurrent with a message callback still executing after a 'close' event, broadcasting stale data.
- [RACE10] **NEW** **L2** `apps/api/src/executor/order-execution-reconciler.ts:44-49` — `start()` has no double-start guard; invoking twice installs two intervals both calling `runOnce()` and racing on lease acquisition.
- [RACE11] **NEW** **L2** `apps/api/src/executor/order-execution-reconciler.ts:86-130` — FOR UPDATE SKIP LOCKED leases use wall-clock expiry (30s) with no renewal; expired-then-released leases can be picked up by a second worker while the first is still mid-reconcile.
- [RACE12] **NEW** **L2** `apps/api/src/handlers/blueprint-handlers.ts:108-126` — Blueprint update handler reads `current.status` then conditionally updates; a concurrent deploy/stop transitions the status between check and update.
- [RACE13] **NEW** **L2** `apps/api/src/handlers/blueprint-handlers.ts:191-304` — Deploy handler holds no lock; two concurrent deploys can both register the orchestrator before the DB conditional update, producing double-tick processing.
- [RACE14] **NEW** **L2** `apps/api/src/handlers/blueprint-handlers.ts:140-188` — Delete handler does not check blueprint status; deleting a running blueprint races with stop-handler state restoration, causing cascade deletes to land mid-restore.
- [RACE15] **NEW** **L2** `apps/api/src/handlers/blueprint-stream.ts:44-62` — SSE stream sends a snapshot then subscribes; events emitted in the gap between snapshot and subscription are silently dropped.
- [RACE16] **NEW** **L2** `apps/api/src/executor/order-executor.ts:81-144` — `loadIntent()` then status check then execute; intent state can transition between load and check, violating invariants the executor assumes.
- [RACE17] **NEW** **L2** `apps/api/src/executor/order-executor.ts:141-144` — `promoteRiskCheckToExecution()` null return is not checked; code continues as if promotion succeeded, creating status/execution mismatches.
- [RACE18] **NEW** **L2** `apps/api/src/executor/order-intent-processor.ts:89-95` — `claimPendingIntentForRiskCheck()` null return is not checked at call site; caller dereferences an undefined intent and crashes.
- [RACE19] **NEW** **L2** `apps/api/src/executor/order-intent-processor.ts:226,412-425` — `inFlight` dedup map has a check-then-act race between two concurrent enqueues for the same intent; both can end up queued, losing dedup semantics.
- [RACE20] **NEW** **L2** `apps/api/src/executor/order-intent-processor.ts:318-323` — Intent DB status update + `inFlight` map tracking are not atomic; a mid-update process interruption leaves the promise registered for a stale status.
- [RACE21] **NEW** **L2** `apps/api/src/executor/order-execution-reconciler.ts:195-210` — Attempt is marked filled before the intent is finalized; a failure between the two writes leaves a dangling filled attempt with no corresponding intent completion event.
- [RACE22] **NEW** **L3** `apps/api/src/engine/orchestrator.ts:124-139` — Ticks for different blueprints run in `Promise.all`; cross-blueprint causal ordering (webhook → downstream blueprint) is not preserved.
- [RACE23] **NEW** **L2** `apps/api/src/handlers/blueprint-handlers.ts:312-320` — Historical intent restore uses `Promise.all` with no rollback; a partial failure leaves half-restored state.
- [RACE24] **FIXED** **L2** `apps/api/src/feeds/portfolio-feed.ts:73-76` — Positions and balance fetched via `Promise.all`; a balance failure is swallowed while positions proceed, producing an undercounted portfolio.
- [RACE25] **NEW** **L2** `apps/api/src/engine/postgres-effect-handler.ts:223-243` — `userIdCache` has no invalidation when a blueprint is deleted and recreated with the same ID under a different user; stale userId leaks into subsequent effect dispatches.

---

## Deployment & Tooling (DEP)

- [DEP1] **NEW** **L4** `packages/typescript-config/base.json:4` — `strictNullChecks: true` is redundant when `strict: true` is already set, signalling unclear compiler-config hygiene.
- [DEP2] **NEW** **L4** `tsconfig.json:6` — Root `include: []` silently skips type-checking at the root; `pnpm check-types` at root reports success over zero files.
- [DEP3] **NEW** **L4** `apps/web/tsconfig.json:6-8` vs `apps/api/tsconfig.json` — `~/*` path alias asymmetry across apps is undocumented; API vitest would misresolve if an API author copied the pattern.
- [DEP4] **NEW** **L4** `apps/web/vitest.config.ts:11-12` — Path alias redefined locally in vitest config instead of driven from tsconfig; tsconfig edits silently diverge from test resolution.
- [DEP5] **NEW** **L4** `biome.json:16` — `"noExplicitAny": "off"` disables the lint that would otherwise backstop the strict TypeScript config; `any` creep is invisible in CI.
- [DEP6] **NEW** **L4** `biome.json:19` — `"noNonNullAssertion": "warn"` combined with pre-commit not failing on warnings lets `x!` assertions slip through silently.
- [DEP7] **NEW** **L4** `apps/bot/src/config/env.ts:2-16` — `@t3-oss/env-core` version drift (^0.12.0 vs api's ^0.13.11) with no documented reason; validation semantics can diverge per app.
- [DEP8] **NEW** **L3** `apps/api/drizzle.config.ts:9` — `DATABASE_URL` fallback to empty string masks misconfiguration until drizzle-kit blows up mid-command.
- [DEP9] **NEW** **L2** `apps/api/Dockerfile` — No migration runner stage; schema changes require an out-of-band `drizzle-kit push` before the app boots or it crashes on schema mismatch.
- [DEP10] **NEW** **L3** `apps/api/src/db/client.ts:5-11` — DB client is lazy-initialized on first `getDb()` call, so connection errors surface deep in a request handler instead of at startup.
- [DEP11] **NEW** **L4** `apps/api/Dockerfile:7-10` — Inefficient COPY of only `api + shared` still invalidates cache when unrelated packages change; no `.dockerignore`-driven scoping.
- [DEP12] **NEW** **L3** `apps/api/Dockerfile:38` — `CMD node dist/server.js` shell form can swallow SIGTERM forwarding; should be exec form array.
- [DEP13] **NEW** **L3** `apps/api/fly.toml:16-17` — No explicit `[[services.http_checks]]` endpoint defined; Fly falls back to HTTP GET `/` which is not an API route and suspended machines may fail to wake.
- [DEP14] **NEW** **L3** `apps/api/fly.toml:22-24` — `soft_limit=200 / hard_limit=250` are counted against connection count, but long-lived Effect fibers for SSE/collectors may starve real requests.
- [DEP15] **NEW** **L4** `.github/workflows/ci.yml:1-2` — `on: [push, pull_request]` with no branch filter runs CI on every branch push and a second time on the PR, doubling cost.
- [DEP16] **NEW** **L2** `.github/workflows/deploy-api.yml:4-6` — Deploy is triggered via `workflow_run` on CI completion, a brittle indirect dependency that also runs even when CI reported failure.
- [DEP17] **NEW** **L4** `.husky/pre-commit:4-5` — Inconsistent scope: formatter runs only on `--staged`, but type-check and tests run on the whole repo, blocking partial fixes with unrelated failures.
- [DEP18] **NEW** **L3** `.husky/pre-commit` — No `set -e`; a transient Biome failure doesn't halt the script, so subsequent checks mask the root cause.
- [DEP19] **NEW** **L4** `/README.md` (missing) — No README, CONTRIBUTING, or DEVELOPMENT guide at root; first-time setup is pure inference from scattered package scripts.
- [DEP20] **NEW** **L3** `.github/workflows/ci.yml:9` — `pnpm/action-setup@v4` pinned without a pnpm version; CI can drift from the `packageManager: pnpm@9.15.0` declared in root package.json.
- [DEP21] **NEW** **L3** `apps/api/package.json:18-26` — `@polymarket/builder-*` and `@polymarket/clob-client` pinned exact with no renovate/dependabot config; security patches go uninstalled unless manually bumped.
- [DEP22] **NEW** **L2** `turbo.json:17` — Test task has no `dependsOn: ["^build"]`; tests can race a not-yet-built `@blueprints/shared`, causing module-not-found flakes.

---

## Coverage Audit Supplement (Round 19+)

User-driven coverage audit: 3 genuinely new gaps plus 8 higher-level framings that each unify multiple existing lower-level smells.

- [A50] **NEW** **L2** `apps/api/src/handlers/blueprint-stream.ts` — No single canonical run projection (e.g. `run_view`) that orchestrator state, DB row, SSE stream, and frontend can all read from; each consumer rebuilds run state from raw events + node states + intent rows + blueprint columns. Unifies E3, A16, F11, F41.
- [T16] **NEW** **L3** `apps/web/src/lib/onboarding.ts`, `apps/api/tests/integration/` — No browser-level integration test exercises the full Privy re-onboarding flow including timing races between session refresh, embedded wallet ready, and proxy wallet creation.
- [T17] **NEW** **L3** `apps/api/src/handlers/orders-handlers.ts`, `apps/api/tests/integration/` — No API integration test validates `orders.status` query-parameter filtering through the real HTTP boundary; current tests cover orders-handlers.ts at the unit level only.
- [F62] **NEW** **L3** `apps/web/src/components/deploy/use-blueprint-stream.ts`, `apps/web/src/components/deploy/deploy-panel.tsx` — Frontend assembles "is the run alive / done / errored" by combining SSE events, pendingIntent counts, terminal-event detection, and DB status fetches across 4+ refs and 3+ components instead of reading one canonical run shape. Unifies F11, F41, F25, F30.
- [A51] **NEW** **L2** `apps/api/src/db/schema.ts` — Operational mutation tables (`orderIntents`, `blueprints.nodeStates`, `audit_log`) also serve UI list/detail/projection queries; no separation between command write paths and read-model projections. Unifies O2, O7, D4, OBS4.
- [A52] **NEW** **L2** `packages/shared/src/blueprints/types.ts`, `packages/shared/src/nodes/registry.ts` — `BlueprintDefinition` has no `schemaVersion` field; saved blueprints are read with `extractConfig` fallback chains and silent shape-coercion instead of versioned migrations. Unifies A32, D9, N18.
- [E15] **NEW** **L2** `packages/shared/src/blueprints/run.ts`, `apps/api/src/engine/orchestrator.ts` — DAG runner has no explicit guarantees for cycle handling, dangling-edge semantics, deterministic node evaluation order, or invariant tests covering them; current behavior is emergent from `runDAG` traversal. Unifies N7, E9, N5, N27.
- [A53] **NEW** **L2** `apps/api/src/handlers/blueprint-handlers.ts` — Deploy has no client-supplied idempotency key at the HTTP boundary; retries / double-clicks / network replays can produce duplicate side effects (orchestrator register, intent renames, audit entries) even with the existing CAS row update. Unifies A13, RACE13, O8.
- [A54] **NEW** **L2** `apps/api/src/handlers/blueprint-handlers.ts`, `apps/api/src/db/schema.ts` — A running blueprint reads its definition from the same `blueprints.definition` JSONB that the editor mutates; no immutable per-run snapshot exists, so a deployed run and the latest editor state are mutually entangled. Unifies A30, E6, P2, P3.
- [N49] **NEW** **L2** `packages/shared/src/nodes/risk.ts`, `apps/api/src/executor/risk-engine.ts` — Configuration values (risk thresholds, scheduling, fees) are sourced from spec `defaults`, `extractConfig` fallback chains, env vars, and per-blueprint overrides with no unified inheritance model or audit trail. Unifies O11, N21, A32, H32.
- [T18] **NEW** **L3** `apps/api/tests/integration/` — No integration test boots the runtime with pre-existing open `orderIntents` rows in every status (`pending`, `risk_check`, `approved`, `executing`) and asserts correct resume behavior including late reconciliation outcomes. Unifies REC1-REC4 as a verification gap.

---

## Effect-TS Idiom (EFF) — Round 20

Fix-named enrichments: these entries pair a tracked smell with the specific Effect 3.21.0 API that would replace the hand-rolled code.

- [EFF1] **NEW (fix)** **L4** `apps/api/src/executor/blueprint-execution-gate.ts:6-68` — Hand-rolled per-blueprint serialization via `Map<string, GateEntry>` + manual Promise tail chain; replace with `SynchronizedRef<boolean>` + `Queue.bounded(1)` per key behind a `Context.Tag`. cf. E4, O4, REC5, RACE4.
- [EFF2] **NEW (fix)** **L4** `apps/api/src/executor/order-intent-processor.ts:226-437` — `Map<string, { kind, promise }>` in-flight dedup + sequencing; replace with `Effect.cachedFunction` (dedup) or keyed `Queue` (sequencing). cf. O6, E12, RACE19, RACE20.
- [EFF3] **NEW (fix)** **L4** `apps/api/src/engine/orchestrator.ts:13` — `tickQueue: Promise<void>` per-blueprint serialization; replace with `Queue.bounded(1)` or `Effect.forEach` with `concurrency: 1`. cf. E12, RACE25, P8.
- [EFF4] **NEW (fix)** **L4** `apps/api/src/engine/postgres-effect-handler.ts:25,238-241` — Hand-rolled FIFO userId cache with manual eviction; replace with `Cache.make({ capacity, timeToLive })` from `effect/Cache`. cf. E13, E14, RACE25.
- [EFF5] **NEW (fix)** **L4** `apps/api/src/executor/order-execution-reconciler.ts:30-31,44-49` — `setInterval` + `inProgress: Promise<void>` polling; replace with `Effect.repeat(Schedule.fixed(Duration.seconds(n)))` forked as a scoped fiber. cf. E12, RACE10, REC24.
- [EFF6] **NEW (fix)** **L4** `apps/api/src/engine/event-bus.ts:6-46` — `Set<Listener>` + history buffer pub/sub; replace with `PubSub.bounded({ capacity, replay })` or `Hub` for typed topic fan-out. cf. A5, A19, RACE1, RACE2.
- [EFF7] **NEW (fix)** **L4** `apps/api/src/feeds/market-feed.ts:34,36-37,73-116` — Manual subscriber Set + `setTimeout`/`setInterval` reconnect; replace with `PubSub` for subscribers and `Effect.retry(Schedule.exponential(...).pipe(Schedule.jittered))` for reconnect backoff. cf. REC14, REC15, RACE3, RACE6.
- [EFF8] **NEW (fix)** **L4** `apps/api/src/engine/feed-bridge.ts:21,64-166` — `reconcileQueue: Promise<void>` deploy/stop serialization; replace with `Queue.bounded(1)` + `Effect.forEach` concurrency:1 to guarantee ordered reconcile. cf. E12, RACE4, RACE5, REC26.
- [EFF9] **NEW (fix)** **L4** `apps/api/src/executor/polymarket-data-client.ts:63-96` — `setTimeout(RETRY_BASE_MS * 2 ** attempt)` backoff loop; replace with `Effect.retry(Schedule.exponential(Duration.millis(500)).pipe(Schedule.jittered, Schedule.compose(Schedule.recurs(n))))`. cf. REC10, REC12, O28.
- [EFF10] **NEW (fix)** **L4** `apps/api/src/executor/polymarket-data-client.ts:102-110` — `Promise.race` + `setTimeout` timeout pattern; replace with `Effect.timeout(Duration.millis(n))` or `Effect.timeoutFail({ onTimeout, duration })`. cf. REC13.
- [EFF11] **NEW (fix)** **L4** `apps/api/src/executor/polymarket-data-client.ts:19-56` — Hand-rolled circuit breaker state machine with `Map<string, CircuitState>`; replace with `Ref`-backed breaker state + `Effect.retry` using `Schedule.recurWhile`/`recurUntil`, or scope state in a `Layer`-owned service. cf. REC11, O19.
- [EFF12] **NEW (fix)** **L4** `apps/api/src/executor/order-execution-reconciler.ts:16-27` — `computeRequeueDelayMs()` manual age→delay computation with no jitter; replace with `Schedule.exponential` or `Schedule.linear` parameterized by attempt count, composed with `Schedule.jittered`. cf. REC10, O12.
- [EFF13] **NEW (fix)** **L3** `apps/api/src/handlers/blueprint-handlers.ts:34` — `const query = <A>(f: () => Promise<A>) => Effect.tryPromise(f).pipe(Effect.orDie)` duplicated across 11 handlers; replace with `Effect.tryPromise({ try, catch: (e) => new DbError({ cause: e }) })` so DB errors become recoverable tagged errors instead of fiber defects. cf. A3, H1.
- [EFF14] **NEW (fix)** **L3** `apps/api/src/handlers/blueprint-stream.ts:19-25,32-42` — Same `.orDie` pattern on SSE queries; same fix — typed `catch:` mapping in `Effect.tryPromise`. cf. A3, H1.
- [EFF15] **NEW (fix)** **L3** `apps/api/src/engine/postgres-effect-handler.ts:186-233` — Untyped `try/catch` inside `Effect.gen`; replace with `Effect.either` + `Match` from `effect/Match` or `Effect.catchTag`/`Effect.catchTags` for tag-driven recovery. cf. A3, REC19.
- [EFF16] **NEW (fix)** **L4** `apps/api/src/engine/runtime.ts:58-214` — Module-level `_runtime` singleton with manual `.destroy()`; replace with `Layer.scoped` exposing a `Runtime` service via `Context.Tag`, with `Effect.acquireRelease` for feed/order-processor lifecycle. cf. E5, A16, A29.
- [EFF17] **NEW (fix)** **L4** `apps/api/src/db/client.ts:5-12` — `let _db: NodePgDatabase | null = null` lazy singleton; replace with `Layer.effect(Database, Effect.acquireRelease(pool.connect, pool.end))` so connection lifecycle is scope-managed. cf. H2, H38, DEP10.
- [EFF18] **NEW (fix)** **L4** `apps/api/src/feeds/market-feed.ts:68-115` — Manual `connect()`/`disconnect()` with stored refs; replace with `Effect.acquireRelease` or `Layer.scoped` so WS handle is released on scope exit. cf. REC14, REC16.
- [EFF19] **NEW (fix)** **L4** `apps/api/src/engine/feed-bridge.ts:35-58` — `unsubscribers` Map + `destroy()`; replace each subscription with `Effect.acquireRelease` so finalizer calls the unsubscribe and `Scope` cleanup guarantees no leaks under concurrent deploy/stop. cf. RACE4, REC26.
- [EFF20] **NEW (fix)** **L3** `apps/api/src/handlers/blueprint-stream.ts:10-78` — SSE events emitted without schema validation; wrap event shapes with `effect/Schema` encoders so wire format is validated at the boundary. cf. D4, H30.
- [EFF21] **NEW (fix)** **L2** `apps/api/src/executor/polymarket-data-client.ts:217-228` — `as DataApiPosition[]` cast on HTTP response; replace with `Schema.decodeUnknown(DataApiPositionArray)` to fail fast on upstream drift. cf. N11, H48, O26.
- [EFF22] **NEW (fix)** **L3** `apps/api/src/server.ts:35-77,102` — Bootstrap composes layers but exits via `setTimeout(process.exit, 500)`; replace with `Layer.launch` + `Scope` finalizers so shutdown awaits in-flight fibers before exit. cf. A29, A45, D10, OBS7.
- [EFF23] **NEW (fix)** **L4** `apps/api/src/engine/event-bus.ts:10-46` — Manual capped history array with splice; `PubSub.bounded` with `replay` window or `Stream.scan` for state accumulation replaces both the buffer and the FIFO cap logic. cf. A19, RACE2.
- [EFF24] **NEW (fix)** **L3** `apps/api/src/handlers/blueprint-stream.ts:44-65` — `Stream.asyncPush` with `bufferSize: 'unbounded'`; switch to `Stream.asyncScoped` with a bounded buffer and explicit backpressure strategy to prevent unbounded memory growth on slow clients. cf. S13, P8, A48.
- [EFF25] **NEW (fix)** **L4** `apps/api/src/utils/logger.ts:1-13` — `console.log/error` JSON logger; replace with `Effect.log` + `Effect.annotateLogs` / `Effect.withLogSpan` so logs automatically carry fiber/span context and correlate across effect boundaries. cf. OBS1, OBS3.
- [EFF26] **NEW (fix)** **L4** `apps/api/src/handlers/auth-layer.ts:10-55` — `CurrentUser` defined as `Context.Tag` but every handler calls `resolveCurrentUser` manually; build an `Auth` `Layer.effect` that provides `CurrentUser` so handlers can `yield* CurrentUser` directly. cf. A47, H24, H34.
- [EFF27] **NEW (fix)** **L4** `apps/api/src/engine/orchestrator.ts:142-239` — Order intent state transitions expressed as nested `if/else` on `status`; replace with `Match.type<Intent>().pipe(Match.tag('pending', ...), Match.tag('risk_check', ...), Match.exhaustive)` from `effect/Match` for exhaustive state handling. cf. O18, REC20.
- [EFF28] **NEW (fix)** **L4** `apps/api/src/handlers/portfolio-handlers.ts:55-63` — `yield* query(async () => Promise.all([...]))` hides composition inside a callback; replace with `Effect.all([...], { concurrency: 'unbounded' })` so error origin and parallelism are first-class. cf. A43.

---

## TanStack / React Flow Idiom (LIB) — Round 20

Fix-named enrichments for TanStack Query v5.96.1, TanStack Router, and `@xyflow/react`. Each entry pairs a tracked symptom with the specific hook or option that replaces the hand-rolled pattern.

- [LIB1] **NEW (fix)** **L4** `apps/web/src/components/blueprint-studio/studio.tsx:408-426` — `typedApi.blueprints.update().then().catch()` imperative chain; replace with `useMutation` whose `onSuccess` patches the query cache via `setQueryData`. cf. F57, H43.
- [LIB2] **NEW (fix)** **L4** `apps/web/src/components/blueprint-studio/studio.tsx:786-807` — `await typedApi.blueprints.deploy/push/stop` in event handlers; replace with distinct `useMutation` hooks per action so loading state flows through React Query and integrates with cache. cf. F57.
- [LIB3] **NEW (fix)** **L4** `apps/web/src/contexts/blueprints-context.tsx:70-92` — Uses v4-style `onError`/`onSuccess`/`onSettled` mutation callbacks; in v5.96.1 prefer reading `data`/`error`/`status` from the mutation object (or `onMutate` for optimistic rollback) so cache updates don't depend on closure capture. cf. H43.
- [LIB4] **NEW (fix)** **L4** `apps/web/src/components/portfolio/positions-table.tsx:73-79` — `mutate(args, { onSuccess })` inline callback; migrate to mutation state observation via `useEffect(() => { if (m.isSuccess) ... }, [m.isSuccess])` to stay consistent with v5 patterns.
- [LIB5] **NEW (fix)** **L3** `apps/web/src/contexts/blueprints-context.tsx:75,92,108` — `queryClient.invalidateQueries(queryKeys.blueprints.all)` on every mutation; use `setQueryData` with `onMutate` for optimistic updates, reserving invalidation for true refetch cases. cf. H43.
- [LIB6] **NEW (fix)** **L3** `apps/web/src/components/blueprint-studio/studio.tsx:169` — Blanket `invalidateQueries(blueprints.all)` on deploy completion; use `setQueryData` to patch only the target blueprint's status. cf. H43.
- [LIB7] **NEW (fix)** **L3** `apps/web/src/components/funding/funding-panel.tsx:24` — Invalidates `['wallet','balances']` after swap; replace with `setQueryData` optimistic update + server reconciliation in `onSettled`.
- [LIB8] **NEW (fix)** **L3** `apps/web/src/hooks/queries/use-portfolio.ts:39-44` — `useOrderHistory(params)` reuses default 30s `staleTime` for paginated query; add explicit `staleTime` and `placeholderData: keepPreviousData` to avoid loading flicker on page-change.
- [LIB9] **NEW (fix)** **L3** `apps/web/src/components/nodes/output-node.tsx:151-156` — Event data query on market-slug change has no `placeholderData`; use `placeholderData: (prev) => prev` to keep the previous market visible during refetch. cf. F24.
- [LIB10] **NEW (fix)** **L3** `apps/web/src/components/nodes/market-node.tsx:255-266` — Same pattern on market node event fetch; same fix — `placeholderData` keepPreviousData. cf. F24.
- [LIB11] **NEW (fix)** **L4** `apps/web/src/components/nodes/crypto-monitor-node.tsx:127-138` — Inline `useQuery({ queryKey: ['crypto','price',binSym] })`; replace with `queryKeys.cryptoPrices(binSym)` factory entry so invalidation works uniformly. cf. F18.
- [LIB12] **NEW (fix)** **L4** `apps/web/src/components/funding/funding-panel.tsx:14-19` — Inline `queryKey: ['wallet','balances']`; move to `queryKeys.wallet.balances` factory. cf. F18.
- [LIB13] **NEW (fix)** **L3** `apps/web/src/components/blueprint-studio/studio.tsx:281-286` — `useQuery(all blueprints)` → `useMemo(() => toStored(data))`; fold the transform into `useQuery({ select: (data) => data.map(toStored) })` so the selector runs only on data change, not every render.
- [LIB14] **NEW (fix)** **L3** `apps/web/src/contexts/blueprints-context.tsx:48-55` — Maps query `data` to `BlueprintSummary[]` in component body; same fix — `select: (data) => data.map(toSummary)`.
- [LIB15] **NEW (fix)** **L3** `apps/web/src/components/nodes/output-node.tsx:151-162` — Initial market data fetch lacks an `enabled` guard on modal open state; add `enabled: isModalOpen && !!debouncedSlug` to prevent prefetch on mount.
- [LIB16] **NEW (fix)** **L3** `apps/web/src/routes/_app/blueprint/$id.tsx:26-43` — BlueprintPage fetches blueprint info via `useBlueprintList()` in-component; define a TanStack Router `loader` that prefetches via `queryClient.ensureQueryData` so data is ready before render. cf. F39, F40.
- [LIB17] **NEW (fix)** **L3** `apps/web/src/routes/_app.tsx:22` — `AppLayout` fetches blueprint list in component body; move to a route `loader` that prefetches both list + (optionally) the current blueprint to eliminate the layout→studio waterfall. cf. F40.
- [LIB18] **NEW (fix)** **L4** `apps/web/src/routes/_app.tsx:38` — `useParams({ strict: false })` then `as { id?: string }` cast; define a typed route with `validateSearch`/`params` schema so `useParams()` is strongly typed without casts. cf. F39.
- [LIB19] **NEW (fix)** **L2** `apps/web/src/routes/_app.tsx` — No `beforeLoad` gate for authenticated routes; add `beforeLoad: ({ context }) => { if (!context.auth.isReady) throw redirect({ to: '/' }) }` so unauthenticated users never mount the layout. cf. F39.
- [LIB20] **NEW (fix)** **L3** `apps/web/src/routes/_app/blueprint/$id.tsx:7-24` — No route-level `errorComponent`; define `errorComponent` so route boundary catches loader/render errors instead of relying on an ad-hoc `ErrorBoundary`. cf. F13.
- [LIB21] **NEW (fix)** **L4** `apps/web/src/routes/_app.tsx:73-74` — `navigate({ to: '/blueprint/$id', params: { id } })` as string path; use typed route refs so refactors catch broken paths at compile time.
- [LIB22] **NEW (fix)** **L4** `apps/web/src/routes/_app/blueprint/$id.tsx:16` — `navigate({ to: '/home' })` string path; same fix — typed route reference.
- [LIB23] **NEW (fix)** **L4** `apps/web/src/components/blueprint-studio/studio.tsx:173-174` — `const [nodes, setNodes] = useState<Node<...>[]>([])` and the same for edges; replace with `useNodesState(initialNodes)` / `useEdgesState(initialEdges)` from `@xyflow/react`, which integrates with the internal store. cf. F25.
- [LIB24] **NEW (fix)** **L4** `apps/web/src/components/blueprint-studio/studio.tsx:193-203` — `nodesRef`, `edgesRef`, `isReadOnlyRef`, `screenToFlowPositionRef` manually synced to state; read live state via `useStore((s) => s.nodes)` selectors or `useReactFlow().getNodes()` instead of maintaining parallel refs. cf. F25.
- [LIB25] **NEW (fix)** **L3** `apps/web/src/components/nodes/rate-limiter-node.tsx:19` — `useStore((s) => s.edges)` reads the full edge array then filters locally; move the filter into the selector (`useStore((s) => s.edges.filter(...))`) with a stable equality function so the node re-renders only on edges relevant to it. cf. F27.
- [LIB26] **NEW (fix)** **L3** `apps/web/src/components/nodes/logic-gate-node.tsx:29` — Same pattern: reads all edges then filters; same fix — selector-level filtering.
- [LIB27] **NEW (fix)** **L4** `apps/web/src/components/nodes/output-node.tsx:125` — `const { setNodes } = useReactFlow()` called inside a node component to mutate data; lift state mutation to parent via callback prop, or use the spec's dispatch pattern so node internals don't reach up into the instance. cf. N41.
- [LIB28] **NEW (fix)** **L4** `apps/web/src/components/nodes/market-node.tsx:212` — Same `setNodes` from inside node component pattern; same fix. cf. N41.
- [LIB29] **NEW (fix)** **L2** `apps/web/src/components/blueprint-studio/studio.tsx:572` — Auto-grow on logic-gate input adds to `data.inputs` but does NOT call `updateNodeInternals(targetNode.id)`; handle positions desync from handle structure. Add `updateNodeInternals(targetNode.id)` after mutating `data.inputs`.
- [LIB30] **NEW (fix)** **L4** `apps/web/src/components/blueprint-studio/studio.tsx:1086-1092` — `AnimatedNodeToolbar` rendered as floating div with manual position math; migrate to React Flow's `<NodeToolbar>` compound component, which handles auto-positioning, hide-on-deselect, and portal rendering. cf. F38, F59.
- [LIB31] **NEW (fix)** **L3** `apps/web/src/components/nodes/input-node.tsx:17-18` — `<Handle>` rendered with no `isValidConnection` prop; when wiring in type-safe handle compatibility, provide `isValidConnection` so invalid connections are rejected at drag time rather than in `onConnect`.
- [LIB32] **NEW (fix)** **L4** `apps/web/src/components/blueprint-studio/studio.tsx:1007` — `<Background>` is rendered but `<Controls>` and `<MiniMap>` are absent; optional but idiomatic UX additions that would replace hand-rolled zoom/fit logic if added.
- [LIB33] **NEW (fix)** **L3** `apps/web/src/components/blueprint-studio/studio.tsx:548` — Edge type (`pulse` vs `value`) defaults without a `ConnectionLineComponent`; define a custom `ConnectionLineComponent` so users see which edge kind they are drawing before release.

---

## Vercel AI SDK Idiom (AISDK) — Round 20

Scope: `feat/ai-chat-agent` worktree — Vercel AI SDK v6.0.141, `@ai-sdk/react` v3.0.143, `@ai-sdk/mcp` v1.0.32. **NOTE: the round-20 AI SDK reviewer found the implementation highly idiomatic — correct `streamText` + `toUIMessageStreamResponse`, `useChat` + `DefaultChatTransport`, `stopWhen: stepCountIs(15)`, `prepareStep`, `experimental_telemetry`, MCP `ToolSet`, `onFinish` persistence.** Only the L2-L3 gaps below are tracked; no L1 misuses were found. The AI chat path is in notably better shape than the rest of the codebase.

- [AISDK1] **NEW** **L3** `.worktrees/ai-chat-agent/apps/api/src/handlers/chat-stream.ts:145-164` — `prepareStep` callback manually parses MCP tool output from JSON-wrapped `{ content: [...] }` envelopes with nested `JSON.parse` inside `try/catch`. Fragile: a single upstream shape change breaks agent state tracking silently. Should normalize MCP results in a thin adapter around `getMCPTools()` that guarantees `{ toolName, input, output }` before reaching `prepareStep`.
- [AISDK2] **NEW** **L3** `.worktrees/ai-chat-agent/apps/api/src/handlers/chat-stream.ts:33-55` — In-memory `rateLimitMap` (10 req/60s per userId, cleared every 5 min) is process-local; multi-instance deployment sees per-process limits, not the intended global budget. Needs a distributed store (Redis, Durable Object) once the API runs on more than one machine.
- [AISDK3] **NEW** **L4** `.worktrees/ai-chat-agent/apps/api/src/handlers/chat-stream.ts:60`, `chat-sessions.ts:282`, `chat-followups.ts:38` — Model name `'claude-sonnet-4-6'` hardcoded in three sibling handlers; centralize in a single `ai-config.ts` so model upgrades and A/B experiments touch one file.
- [AISDK4] **NEW** **L2** `.worktrees/ai-chat-agent/apps/web/src/hooks/use-chat-session-manager.ts:28-48` — Client-side session ID stored in localStorage keyed by `blueprintId`; on first message the client sends the generated ID and the server creates the session row. Multiple tabs opening the same blueprint concurrently can race to create duplicate sessions; relies entirely on server-side dedup on `POST /api/chat/sessions` which is not documented.
- [AISDK5] **NEW** **L4** `.worktrees/ai-chat-agent/apps/web/src/components/chat/blueprint-chat.tsx:269-303` — `useEffect` interval manually polls a "still pending" warning every 2s past an 8s threshold; v6 `useChat` exposes `onResponse` / `status` transitions that already signal streaming start — prefer those over wall-clock polling.
- [AISDK6] **NEW** **L2** `.worktrees/ai-chat-agent/apps/api/src/handlers/chat-stream.ts` (agent-tool call path) — No per-tool execution audit log records `(userId, sessionId, toolName, input, output, latencyMs, error)`. Tools like `add_node`, `configure_node`, `build_blueprint` mutate real blueprint state with no structured trail beyond generic logging. Distinct from the general audit_log conflation (OBS4) — this is specifically the AI agent action trail.
- [AISDK7] **NEW** **L3** `.worktrees/ai-chat-agent/apps/api/src/handlers/chat-stream.ts` (cross-boundary correlation) — The chat request has no correlation ID flowing through to blueprint mutations it triggers; a user cannot ask "which chat caused this deploy?" and a debug session cannot trace an agent action end-to-end. Specific to the AI path but reinforces OBS1.
- [AISDK8] **NEW** **L1** `.worktrees/ai-chat-agent/apps/api/src/handlers/chat-stream.ts` (tool confirmation) — High-impact tools (`deploy_blueprint`, `add_node` into a running blueprint) execute without a user confirmation handshake; the agent can mutate trading state without a human-in-the-loop guardrail. Product safety concern, not SDK misuse.

---

## Shared Package Internals (SHARED) — Round 21

Scope: `packages/shared/src` contract layer. Severity tags introduced this round: `L1` = critical, `L2` = data integrity, `L3` = degraded, `L4` = hardening.

- [SHARED1] **NEW** **L3** `packages/shared/src/api/schemas.ts:19-21`, `packages/shared/src/nodes/spec.ts:3` — `NodeRole` defined twice: as `S.Literal('producer','consumer','hybrid')` in the Effect Schema layer and as a TypeScript string-literal `type` in the node spec layer. Changing one requires manually updating the other; no single source of truth. Distinct from A24 (which covers BlueprintDefinition dual contracts).
- [SHARED2] **NEW** **L3** `packages/shared/src/blueprints/types.ts:10,40`, `packages/shared/src/api/schemas.ts:49` — `NodeDefinition.config: Record<string, unknown>` is an untyped escape hatch at both the TS type layer and the Schema layer; per-node `configSchema` defined in `nodes/spec.ts` is never wired in at the contract boundary, so the whole per-node Zod story is defeated before it reaches consumers.
- [SHARED3] **NEW** **L2** `packages/shared/src/nodes/comparison.ts:76-95` — `switch (config.operator)` lacks a `default` case; adding a new operator to `ComparisonOperators` compiles silently and `output` stays uninitialized at runtime. Add `default: throw` or a `satisfies Record<ComparisonOperator, boolean>` exhaustiveness guard.
- [SHARED4] **NEW** **L2** `packages/shared/src/nodes/logic-gate.ts:23-36` — `switch (gateType)` is structurally complete but `result` can still be uninitialized if an unknown `gateType` slips through; no `default` branch to fail explicitly.
- [SHARED5] **NEW** **L3** `packages/shared/src/blueprints/types.ts:81-103` — `BlueprintSSEEvent` is a discriminated union, but no call site is required to handle it exhaustively; adding a new event type will compile against `default` fallthroughs. No shared `assertNever`/`Match.exhaustive` wrapper.
- [SHARED6] **NEW** **L3** `packages/shared/src/nodes/registry.ts:60-64` — `getNodeSpec(type)` throws synchronously on unknown type with no pre-validation phase; a blueprint loaded with a dropped node type crashes the entire DAG evaluation instead of producing a structured validation error.
- [SHARED7] **NEW** **L3** `packages/shared/src/nodes/spec.ts:61` — `defaults: { label, inputs, outputs, [key: string]: unknown }` has an open index-signature escape hatch; extra fields added by frontend toolbars are never validated against the per-node config schema, defeating `extractConfig` as a contract.
- [SHARED8] **NEW** **L4** `packages/shared/src/nodes/registry.ts:18-35` — `ALL_SPECS` constructs an eager array at module load, importing every node spec; unused nodes are bundled into consumers that only need a subset. No lazy registration or dynamic import. Distinct from N14 (tree-shaking via side-effect imports) — this is about eager module evaluation.
- [SHARED9] **NEW** **L4** `packages/shared/src/blueprints/validate.ts`, `run.ts`, `convert.ts` → `nodes/registry.ts` — Three blueprint modules statically import the `NODE_REGISTRY` singleton. Any future need for node specs to reference blueprint types creates a cycle. Registry should be injected into `runDAG`/`validateBlueprint` rather than globally imported.
- [SHARED10] **NEW** **L3** `packages/shared/src/nodes/comparison.ts:20` — Validation checks `!node.config.operator` but the field is already a required `z.enum`; redundant manual guard signals that node-spec validation is split-brain between Zod schema and hand-written `validate()`.
- [SHARED11] **NEW** **L3** `packages/shared/src/nodes/output.ts:33` — Validation checks `!config.action?.token_id || !config.action.amount || config.action.amount <= 0` because the optional-action schema doesn't enforce the conditional requirement; tighten with `refine()`/`superRefine()` instead of duplicating checks.
- [SHARED12] **NEW** **L2** `packages/shared/src/blueprints/run.ts:136-157` — `getAllDeps`/`getTriggerDeps`/`getValueDeps` use ad-hoc fallback: if `inputBindings` exists, use it; else fall back to `subscribesTo`. Nodes with neither produce silent behavior. No build-time validation that every node has exactly one dependency source.
- [SHARED13] **NEW** **L2** `packages/shared/src/blueprints/run.ts:67,85-86` — Producers marked `'fired'` via `producerOutputs` are skipped in topo walk, but `getTriggerDeps` still reads `subscribesTo` for them when `inputBindings` is absent, claiming upstream deps that don't exist. Also, `knownOutputs[dep] !== undefined` can't distinguish "never computed" from "boolean output with no numeric value" — data loss in mixed boolean/numeric pipelines.
- [SHARED14] **NEW** **L3** `packages/shared/src/blueprints/run.ts:79` — Delay-node re-evaluation is triggered by checking for `scheduledAt` in persistent `nodeState` — a special case that ties the DAG runner to the delay node's internal state shape. Not generalizable; adding any other node with "pending timer" semantics breaks the pattern.
- [SHARED15] **NEW** **L3** `packages/shared/src/blueprints/run.ts:118-119` — Nodes without an `evaluate` function silently pass through with `output = allTrue` (implicit AND). No warning distinguishes intentional pass-through from a forgotten `evaluate` implementation in a new node spec.
- [SHARED16] **NEW** **L2** `packages/shared/src/nodes/math.ts:40,50` — Division by zero returns `0`; infinite power results return `0`. Silent coercion hides bugs — downstream comparison/output nodes receive a valid-looking numeric value instead of an invalid-result signal. Should emit `{ output: false }` or `value: null` so consumers can branch.
- [SHARED17] **NEW** **L3** `packages/shared/src/nodes/comparison.ts:70-71` — If `values.length < 2` the function short-circuits to `{ output: false }`, but the very next line destructures `[a, b] = values` without re-checking. Type system can't prevent a future refactor from hitting the `undefined` path.
- [SHARED18] **NEW** **L3** `packages/shared/src/blueprints/types.ts:27` — `systemManaged?: string` is an untyped marker field on `BlueprintDefinition` with no documented semantics (timestamp? description? enum?). Should be removed or formalized with a dedicated type.
- [SHARED19] **NEW** **L2** `packages/shared/src/api/schemas.ts:153-167` — `OrderIntent.status` is `S.String` with no enum constraint; consumers hardcode expected values (`'pending'`, `'filled'`, `'risk_check'`, …). Define `OrderIntentStatus = S.Literal(...)` shared across schema, TS types, and DB enum. Distinct from A10 (duplication) — this is the enum being absent altogether at the contract boundary.
- [SHARED20] **NEW** **L3** `packages/shared/src/api/schemas.ts:119-123` — `CreateBlueprintRequest` marks `id`, `definition`, and `visual` all optional. A valid request can be `{ name: "foo" }` with no structure at all; the server has no declarative way to know what to create. At least one of definition/visual should be required at the schema level.

---

## Multi-Tenant Isolation (TENANT) — Round 21

Scope: cross-user data leakage, ownership verification, in-memory state keyed by non-unique IDs, public routing without tenant scoping. **4 L1 critical findings in this block.** Severity tags: `L1` = real-money/data-leak critical, `L2` = data integrity, `L3` = degraded.

- [TENANT1] **NEW** **L1** `apps/api/src/handlers/blueprint-stream.ts:32-41` — SSE stream's initial `orderIntents` query filters by `inArray(orderIntents.status, [pending, risk_check, approved, executing])` but has NO `eq(orderIntents.userId, ...)` clause. A user requesting `/api/blueprints/{blueprintId}/stream` with a blueprint they own still receives the complete set of active order intents across every user in the system in the snapshot. Cross-tenant order data leak via SSE. Distinct from S13/A48 (buffer/disconnect) and H30 (raw HttpRouter).
- [TENANT2] **NEW** **L1** `apps/api/src/handlers/auth-layer.ts:60-82` — User-creation flow uses `INSERT ... ON CONFLICT DO NOTHING` followed by a fallback `SELECT WHERE privyDid = $1`. Under concurrent requests with the same Privy token, the losing-race caller can get `null` back from the insert and then race against the select; timing windows exist where neither path returns a user row, causing the request to fail-open or the fallback to return a stale/wrong row. No advisory lock or upsert-returning. Also distinct from S7 (token expiry) and D21 (onboarding txn).
- [TENANT3] **NEW** **L1** `apps/api/src/engine/orchestrator.ts:26-27` — `blueprints: Map<string, RegisteredBlueprint>` keyed by `blueprintId` alone with zero userId scoping. A crafted webhook or internal call that reaches `processTick(blueprintId, ...)` will happily update another user's nodeStateMap. Combined with TENANT1 and the public webhook surface, this is an exploitable cross-tenant state mutation path. Also `tickQueue` serializes per blueprint but not per user, so a single noisy tenant's tick burst can starve all other tenants.
- [TENANT4] **NEW** **L1** `apps/api/src/executor/order-executor.ts:170,258` — `loadIntent(intentId)` fetches `orderIntents` by primary key only; `executeClaimedIntent` then calls `loadCreds(user)` where `user` is resolved from the intent's `userId` column. If an attacker can enqueue an intent ID they don't own (via TENANT3 path or a bug in intent creation), execution will decrypt another user's Polymarket credentials and submit an order using that user's account. Credentials must not be loaded by intent ID without an explicit `ownerUserId === currentUser` check. Distinct from S10 (loadCreds doc) — this is the caller-side ownership gap.
- [TENANT5] **NEW** **L2** `apps/api/src/executor/order-intent-processor.ts:145-162` — `failOpenIntentsForBlueprint(blueprintId)` queries `orderIntents` by blueprintId only, with no userId verification. Called from `blueprint-handlers.ts:390` with `path.id` from a user request; if paired with the TENANT3 blueprint-Map weakness, a user can force-fail intents on blueprints they don't own. Related to A23 (no txn) but distinct — this is the ownership scope.
- [TENANT6] **NEW** **L2** `apps/api/src/engine/postgres-effect-handler.ts:25` — `userIdCache: Map<blueprintId, userId>` is keyed by blueprintId alone with module-level scope. The cache design assumes blueprintId → userId is 1:1 for the process lifetime but has no tenant assertion. LRU eviction at 238-241 is also DoS-vulnerable: many distinct blueprint IDs can evict legitimate entries and cause repeated DB queries. Related to E13 and RACE25 but focuses on the tenancy design, not eviction or invalidation alone.
- [TENANT7] **NEW** **L2** `apps/api/src/engine/event-bus.ts:6-7` — `channels` and `history` Maps keyed by `blueprintId` only. No internal guard on subscriber identity; any code path that ends up holding a non-owner blueprintId can subscribe and receive its live events. The bus trusts callers to have done ownership checks upstream.
- [TENANT8] **NEW** **L2** `apps/api/src/handlers/auth-layer.ts:33-36` — `verifyPrivyToken` returns `{sub: claims.user_id}` derived from Privy SDK output without explicitly asserting `claims.aud`, `claims.exp`, or signature validity at the call site. Trust is entirely delegated to Privy's SDK; any SDK regression leaks into auth silently. Distinct from S7 (local enforcement) — this is about explicit claim assertions.
- [TENANT9] **NEW** **L2** `apps/api/src/engine/notification-dispatcher.ts:27-38` — Notification dispatcher fetches `telegramChatId` by `userId` derived from the blueprint's `userId` column, but never cross-checks that the blueprint's `userId` actually owns a Telegram link in the current request context. If TENANT3 is exploited to inject notifications into another user's blueprint, the Telegram message is delivered to that other user's chat — a confused-deputy leak.
- [TENANT10] **NEW** **L2** `apps/api/src/handlers/webhook-receiver.ts:37-38` — Public webhook at `/api/webhooks/:path` routes ticks to the orchestrator with zero tenant scoping; a POST with `source:key` fans out to every blueprint subscribed to that key across all users. This is by design for shared market feeds but means an attacker who can reach the public endpoint can target specific blueprints by name. Related to H30/H35/H19/A49 but the TENANT framing (cross-tenant fanout) is new.
- [TENANT11] **NEW** **L2** `apps/api/src/handlers/portfolio-handlers.ts:259-264` — `createClosePositionIntent` accepts `userId` inside the request payload and uses it for the close-position intent creation without comparing it to `resolveCurrentUser`. An attacker can close a victim's manual portfolio position by spoofing userId in the body.
- [TENANT12] **NEW** **L2** `apps/api/src/handlers/blueprint-handlers.ts:160-181` — Manual cascade delete builds `inArray(orderIntents.id, [...])` then deletes execution_attempts, order_intents, and audit_log by those IDs. The ID list is derived under a blueprintId filter, but without an explicit userId predicate and without a transaction (see REC21) — if any invariant slips, cross-tenant rows can be deleted.
- [TENANT13] **NEW** **L3** `apps/api/src/handlers/audit-log-handlers.ts:44` — Audit log `leftJoin` to `blueprints` table when filtering by `blueprintId` doesn't verify the blueprint row's ownership; a user supplying someone else's blueprintId gets a NULL join result, which is an enumeration oracle (valid blueprint ID → join returns null name; invalid → same) narrower than H49.
- [TENANT14] **NEW** **L2** `apps/api/src/handlers/telegram-handlers.ts:61-80` — Test notification endpoint sends a test message to the caller's linked Telegram chat, but the `payload.event` shape is user-attacker-controlled and echoed into the rendered message; paired with the HTML-parse-mode injection (BOT8) the test endpoint becomes an adversarial preview channel.
- [TENANT15] **NEW** **L2** `apps/api/src/executor/risk-engine.ts:54-61` — `loadRules` auto-creates default risk rules on miss but doesn't take `userId` as an explicit parameter — it relies on the caller to have already scoped the query. Safe today but one refactor away from cross-tenant default-rule injection. Related to A18.
- [TENANT16] **NEW** **L2** `apps/api/src/handlers/portfolio-close-position.ts:10-20` — `getManualPortfolioBlueprintId` deterministically hashes `userId` into a synthetic blueprint ID. Two users colliding on the hash (cryptographically unlikely but structurally possible if any weak hash variant is ever swapped in) would share the manual portfolio blueprint. Worse, the function returns the ID without verifying ownership of the resulting row. Related to H44 but H44 is the generic hash-as-ID concern; this one is the per-user lookup gap.
- [TENANT17] **NEW** **L3** `apps/api/src/executor/risk-engine.ts:188-200` — `maxOrdersPerMinute` is correctly scoped per-user, but there is no per-user circuit breaker on the shared Polymarket API client; a single user exhausting Polymarket's upstream rate budget degrades every other tenant's execution path.

---

## Bot & Telegram Delivery (BOT) — Round 21

Scope: `apps/bot/src` (Hono-based Telegram webhook consumer) plus cross-cutting `apps/api/src/utils/telegram.ts` and `apps/api/src/engine/notification-dispatcher.ts`. This subsystem had minimal prior coverage.

- [BOT1] **NEW** **L3** `apps/bot/src/webhook.ts:32-34` — Bot serves only `POST /webhook`; no `GET /health` or `/readiness` endpoint. Deployment platforms that require a liveness probe (k8s, Fly) can't monitor bot uptime.
- [BOT2] **NEW** **L3** `apps/bot/src/index.ts` — No `SIGTERM`/`SIGINT` handler, so Hono's `serve()` does not drain in-flight requests on shutdown. Concurrent `/start` or delivery updates can be lost on restart/deploy. Distinct from A29 (API shutdown).
- [BOT3] **NEW** **L1** `apps/bot/src/webhook.ts:51-62` — `/start <token>` handler does a 3-way WHERE (valid, not expired, not consumed) then later marks the token consumed, but there is NO atomic CAS (`UPDATE ... WHERE consumedAt IS NULL RETURNING`). Two concurrent `/start` requests with the same token can both pass the check, both mark consumed, and both link their Telegram chat to the same user row — silent cross-user account linking.
- [BOT4] **NEW** **L2** `apps/bot/src/webhook.ts:73-82` — The linking flow updates `users` (set `telegramChatId`) and `telegramLinkTokens` (set `consumedAt`) in two separate statements with no enclosing transaction. If the second update fails (DB blip, connection reset), the user is linked but the token stays reusable — effectively replayable.
- [BOT5] **NEW** **L3** `apps/bot/src/webhook.ts:42-46` — `/start` command parser is whitespace/case-sensitive (`text.startsWith('/start ')` and a fixed split). User input like `/start\n<token>`, `/Start <token>`, or double-space variants silently fails instead of surfacing a helpful error.
- [BOT6] **NEW** **L3** `apps/bot/src/telegram.ts:15-22` — `sendMessage()` throws a raw `Error` on any non-ok Telegram response with no distinction between retryable (429, 5xx) and permanent (invalid chat ID, bot kicked). Caller (webhook handler) propagates the exception upward, surfacing as a bot-side 500 — which causes Telegram to retry the webhook in an infinite loop against a dead sendMessage.
- [BOT7] **NEW** **L3** `apps/bot/src/webhook.ts:65-69,84-87` — `sendMessage()` is called without a try-catch from within the webhook handler path. Any Telegram outage cascades into unhandled exceptions and HTTP 500 responses from the bot.
- [BOT8] **NEW** **L2** `apps/api/src/utils/telegram.ts:25-52` — `sendMessage()` sets `parse_mode: 'HTML'` and passes the user-controllable `config.message` / notification body directly without HTML escaping. Strings containing `<`, `>`, `&`, `<script>`, or malformed tags will be interpreted by Telegram's HTML parser, producing broken messages, unintended formatting, or (in vulnerable Telegram clients) client-side injection into the recipient's chat UI. Must escape or switch to `MarkdownV2` with proper escaping.
- [BOT9] **NEW** **L3** `apps/api/src/utils/telegram.ts:43-52` — No retry on 429 rate-limit or 5xx, no exponential backoff, no queue, no dead-letter. Bursty blueprint notifications silently drop after the first rate-limit response from Telegram.
- [BOT10] **NEW** **L3** `apps/api/src/engine/notification-dispatcher.ts:50-56` — On delivery error, the dispatcher logs and returns. No retry, no user-facing failure signal, no surfacing of the failed notification in audit log. Users cannot tell their notification silently dropped.
- [BOT11] **NEW** **L4** `apps/bot/package.json`, `apps/bot/Dockerfile` (missing), `fly.toml` (missing) — No deployment manifest, Dockerfile, docker-compose entry, or fly config for the bot service. Unclear how/where it runs; no IaC audit trail.
- [BOT12] **NEW** **L3** `apps/bot/src/config/env.ts:7-17` — `TELEGRAM_BOT_TOKEN` and `TELEGRAM_WEBHOOK_SECRET` validated only by presence + min length. No startup `getMe()` call to verify the token actually belongs to a live bot; misconfigured tokens fail silently at first send.
- [BOT13] **NEW** **L3** `apps/api/src/config/env.ts:48` — `TELEGRAM_BOT_TOKEN` is `Config.option` on the API side; `getBotUsername()` throws at runtime if the env var is missing. API endpoints that depend on it 500 instead of being disabled cleanly at boot.
- [BOT14] **NEW** **L3** `apps/bot/src/webhook.ts:30` — Uses Hono's default `logger()` middleware which logs every request to stdout, including potentially the bot token if a user accidentally types it into a chat or it appears in an inbound webhook header. Redacting logger required.
- [BOT15] **NEW** **L3** `apps/bot/tests/webhook.test.ts` — Test suite covers happy path plus expired/consumed token, but has zero coverage for concurrent `/start` (BOT3), Telegram API error responses (BOT6), network failures, or HTML-injection payloads (BOT8).

---

## Performance & Resource Use (PERF) — Round 21

Scope: hot-path CPU/allocation, memory growth, DB round-trip cost, WebSocket backpressure, React re-render storms. Distinct from `EFF` (which is Effect-TS idiom) — these are runtime cost findings. Duplicates of existing entries are noted with `cf.`.

- [PERF1] **NEW** **L3** `apps/api/src/handlers/blueprint-stream.ts:48-59` — `JSON.stringify(event)` called on every SSE tick for every client. At 10 ticks/sec with 2-5 KB payloads per event, that is 100 KB/sec of serialization per active stream, allocating a fresh buffer per event. Consider schema-aware encoders or pre-serialized event templates for high-frequency channels. (cf. EFF24 which targets the buffer; this is the encode path.)
- [PERF2] **NEW** **L3** `apps/api/src/engine/orchestrator.ts:151-173` — `getNodeOutputs()` + `saveStates()` persists node state to Postgres on **every tick**. At 10 markets × 2 Hz that is ~200 writes/sec per instance with no batching. Batch-accumulate state changes and persist on a coalesced window (N ticks or T ms). (cf. A51 command/query coupling.)
- [PERF3] **NEW** **L3** `apps/api/src/feeds/market-feed.ts:90-94` — `JSON.parse()` called on every Polymarket WebSocket message. At ~500 parses/sec under realistic multi-token subscription load, this is the single biggest per-message CPU cost. Cache parsers per tokenId or use a streaming JSON parser.
- [PERF4] **NEW** **L3** `apps/web/src/components/deploy/use-blueprint-stream.ts:158-213` — `setEvents((prev) => [...prev.slice(-199), event])` allocates a new 200-element array on every SSE event, even for unchanged frames. Replace with a ring buffer or `useReducer` circular queue; drops allocation from KB/event to O(1).
- [PERF5] **NEW** **L3** `apps/api/src/engine/orchestrator.ts:153-154` — `new Set(bp.definition.nodes.filter(...).map(n => n.name))` rebuilds the producer-names Set on every tick from static blueprint definition. Cache once at register time.
- [PERF6] **NEW** **L3** `apps/api/src/handlers/portfolio-handlers.ts:92-107` — `.flatMap()` over `filledOrders` with no upper bound; every portfolio view re-scans full trade history. O(orders) per request. Add time-window filter or incremental cache.
- [PERF7] **NEW** **L3** `apps/web/src/contexts/pulse-context.tsx:72` — `pendingPulseTimers` Map accumulates timeout refs; when a node is deleted from the graph, its timers are never cleaned up. Cleanup required in `setGraph()` when node list shrinks. (cf. F6 — F6 flags the module-level placement; this is the leak-on-delete angle.)
- [PERF8] **NEW** **L3** `apps/api/src/engine/orchestrator.ts:26,28` — `blueprints` and `keyIndex` Maps never cleaned on failed register — if registration throws mid-way, partial entries leak. Wrap in try/finally that reverses insertions on failure.
- [PERF9] **NEW** **L3** `apps/web/src/components/deploy/use-blueprint-stream.ts:30-40` — `latestEventsRef` and `pendingIntentIdsRef` are never reset on stream reconnect. Each reconnect cycle allocates fresh refs but leaves stale data reachable until the component unmounts.
- [PERF10] **NEW** **L3** `apps/api/src/engine/orchestrator.ts:135-139` — Per-blueprint `tickQueue` uses `await Promise.all(evaluations)` with no queue-depth cap. If a tick is slow and ticks arrive faster than they drain, queue depth grows unbounded and memory spikes. (cf. P8.)
- [PERF11] **NEW** **L3** `apps/api/src/executor/order-intent-processor.ts:226` — `inFlight` Map grows unbounded if risk check hangs; 1000 queued intents = 1000 live promises. Add max queue size, reject excess with "queue full".
- [PERF12] **NEW** **L3** `apps/api/src/handlers/portfolio-handlers.ts:69-89,158-180` — Two-query pattern: separate `COUNT(*)` then `SELECT ... LIMIT ...`. Count scans the full (unbounded) order history on every portfolio load. Combine via window function / CTE or maintain a counter cache.
- [PERF13] **NEW** **L3** `apps/api/src/executor/order-intent-processor.ts:145-162` — N+1 on execution attempt lookup: fetches all open intents, then for each executing intent queries attempts separately. Batch-fetch all attempts with `WHERE intentId IN (...) GROUP BY intentId`.
- [PERF14] **NEW** **L2** `apps/api/src/handlers/blueprint-handlers.ts:160-177`, `apps/api/src/db/schema.ts` — Blueprint delete issues 4+ sequential DELETE statements (execution_attempts, intents, audit_log, blueprint) because the schema has no `ON DELETE CASCADE` foreign keys. 1000 orders = 1000+ statements per delete. Add FK cascades in schema. (cf. REC21 — that's about txn boundary; this is about schema-level cascade missing.)
- [PERF15] **NEW** **L3** `apps/api/src/feeds/market-feed.ts:73-115` — Exponential reconnect backoff has no jitter; if the feed drops and many blueprints attempt reconnect at the same time, they fire simultaneously after each backoff interval. Add `Schedule.jittered` or random 0-1s. (cf. REC10 reconnect backoff requeue; distinct feed-layer instance.)
- [PERF16] **NEW** **L3** `apps/api/src/feeds/market-feed.ts:167-175` — Subscribe message resends the full subscription list every time a new tokenId is added; subscribing to token #101 transmits 101 IDs. Send incremental subscribe deltas instead.
- [PERF17] **NEW** **L3** `apps/web/src/components/deploy/running-panel.tsx:77-170` — `EventRow` component is not wrapped in `memo()`; parent re-render flushes every row. 100+ component re-renders per tick. Add `memo(EventRow, (a, b) => a.event.id === b.event.id)`.
- [PERF18] **NEW** **L3** `apps/web/src/contexts/pulse-context.tsx:128-140` — `setGraph()` rebuilds `nodeConfigs` Map on every call even when the node list is unchanged (parent passes a new reference each render). Memoize rebuild on node-list identity.
- [PERF19] **NEW** **L3** `apps/web/src/contexts/pulse-context.tsx:224-260` — `inputs` Map is allocated fresh for every pure node per propagation cycle; at 50 nodes × 100 Hz = 5000 Map allocations/sec. Pool and reset, or store inputs as plain objects.
- [PERF20] **NEW** **L3** `apps/api/src/handlers/portfolio-analytics.ts:132-203` — `computePnlHistory()` re-scans all filled trades on every portfolio overview call with no incremental caching; at 10K trades that is ~50 ms/call purely for analytics. Cache daily snapshots and only recompute today's delta.
- [PERF21] **NEW** **L3** `apps/api/src/executor/risk-engine.ts:69-100` — Nested loop over open positions × orders per risk check. 100 positions × 10 orders = 1000 comparisons per check. Hash-index positions by tokenId for O(1) lookup.
- [PERF22] **NEW** **L4** `apps/api/src/handlers/health-handlers.ts` — Health endpoint queries DB and external APIs with no caching; 10 LBs polling 1×/sec = 10 health hits/sec to upstream services. Cache for 5 s.

Overlap notes: EFF24 already targets the SSE buffer size for [PERF1], EFF4 already targets the userIdCache eviction that Agent E flagged (skipped as duplicate), A19 already covers the event-bus 200-event history cap (skipped), O19 already covers the `circuits` Map leak in polymarket-data-client (skipped), F6 covers pendingPulseTimers placement (PERF7 adds the delete-node leak).

---

## Financial Correctness (FIN) — Round 22

Scope: decimal precision, fee accounting, P&L, cost basis, balance reconciliation, backtest parity, market-state edge cases. Severity tags: `L1` = real-money wrong, `L2` = data integrity / silent drift, `L3` = UX/perf, `L4` = hardening. Cross-deduped across two independent financial-correctness agents.

- [FIN1] **NEW** **L1** `apps/api/src/handlers/portfolio-analytics.ts:137-138` — `const amount = Number(row.amount) || 0; const fillPrice = Number(row.fillPrice) || 0;` silently substitutes `0` when a database `numeric` column comes back as null / NaN / unparseable. A corrupted or missing `fillPrice` produces phantom P&L: a 100-share sell at corrupted price computes `matched * (0 - lot.price) = -$entireCostBasis` realized loss. Same pattern compounds float-precision error across trades (numeric(10,6) → IEEE 754 loses digits past 15sig). Reject invalid prices; never coerce money strings through `Number()` — keep decimal.js or bigint throughout.
- [FIN2] **NEW** **L1** `apps/api/src/auth/usdc-swap.ts:187` — `Number(balances.native) + Number(balances.bridged)` then `.toFixed(6)` converts ethers `formatUnits` strings to IEEE 754 floats before adding; sums of values with >15 significant digits lose precision, then `toFixed(6)` masks the error. Every balance aggregation, swap decision, and deposit detection flows through this float sum. Use `BigNumber.from(nativeRaw).add(bridgedRaw)` and format once at display time.
- [FIN3] **NEW** **L1** `apps/web/src/lib/backtest-engine.ts` — Backtest engine never deducts Polymarket taker fees; live trading does (or will). A profitable backtest (+10%) can become unprofitable live (-2% after fees) for the same strategy. Users deploy capital based on backtest and lose trust when live under-performs. Distinct from A1/A2 (runtime duplication) — this is the financial-parity gap.
- [FIN4] **NEW** **L1** `apps/api/src/engine/snapshot-collector.ts:50-56` — `ZERO_DROP_CASH_RATIO = 0.5` accepts a snapshot when `usdcBalance >= last.portfolioValue * 0.5`. Cannot distinguish "user closed all positions to lock in gains" (legitimate) from "positions were silently liquidated and user deposited cash independently" (disaster). Strengthen to require `usdcBalance >= last.portfolioValue` OR require `position value before` in `LastSnapshot` and `(usdcBalance - last.portfolioValue) > 0` for zero-drop acceptance.
- [FIN5] **NEW** **L2** `apps/api/src/handlers/portfolio-analytics.ts:165` — `const pnl = matched * (fillPrice - lot.price)` is the realized-P&L formula. It does NOT subtract Polymarket taker/maker fees or USDC swap costs. Users with an active strategy see reported P&L 2-4% higher than reality (taker fee ~2%, executed on both sides). Query `auditLog` / order fee fields and subtract before returning. Same fee omission in `polymarket-data-client.ts:250` unrealized fallback.
- [FIN6] **NEW** **L2** `apps/api/src/executor/risk-engine.ts:75-76` vs `apps/api/src/handlers/portfolio-analytics.ts:137` — Risk engine **skips** orders with invalid `fillPrice`/`amount` via `!Number.isFinite(price) || !Number.isFinite(amount) || amount <= 0 → continue`, but portfolio analytics **substitutes zero** via `|| 0`. A corrupted loss-making trade is absent from the risk window but present in the P&L line, so daily-loss limit and reported P&L diverge on the same data. User approves a trade believing their daily loss budget has headroom; analytics shows they exceeded it hours ago. Centralize price validation; both modules must reject the same rows.
- [FIN7] **NEW** **L2** `apps/api/src/executor/risk-engine.ts:85-86,92,103` — `position.totalCost -= avgCost * closable;` accumulates float error across partial closes. After repeated tiny sells (25/25/25/…), `position.totalCost` drifts from truth; final close P&L is off by cents per position and the closure epsilon `if (position.quantity <= 0.000001)` may misclassify "closed" vs "open" for positions originally bought with sub-epsilon fractional shares. Use decimal.js for cost-basis arithmetic; switch epsilon to relative.
- [FIN8] **NEW** **L2** `apps/api/src/executor/polymarket-data-client.ts:242-250` — `unrealizedPnl = Number.isFinite(parsedPnl) ? parsedPnl : size * (currentPrice - avgEntryPrice)`. Fallback silently uses API-side `avgEntryPrice` which may be stale or computed differently from the risk engine's `totalCost/quantity`. When the API returns null pnl, the fallback can diverge from the risk engine by cents-to-dollars, and does not subtract fees. Mark fallback positions as "uncertain P&L" or refuse to compute.
- [FIN9] **NEW** **L2** `apps/api/src/executor/polymarket-data-client.ts:211` — `return Number.parseFloat(result.balance) || 0` returns `0` when `result.balance` is null / empty / unparseable, then the handler displays "Balance: $0.00". Users believing they have no collateral may make wrong decisions; if followed by an order attempt, risk check sees $0 collateral and rejects a valid order. Distinguish "API failed" from "balance is zero"; propagate an explicit error.
- [FIN10] **NEW** **L2** `apps/api/src/executor/order-executor.ts:99,280` — `amount: Number(claimedForRiskCheck.amount)` and `amount: Number(intent.amount)` convert a decimal string from `numeric(12,4)` to IEEE 754 before submitting to Polymarket. A stored value of `"10.0001"` becomes `10.0000999...` on the wire; reported "amount" and actual filled amount diverge. Pass the decimal string unchanged to the SDK (or use BigNumber).
- [FIN11] **NEW** **L2** `apps/api/src/executor/risk-engine.ts:36-39` — `estimateIntentLossUsd` returns `0` for sell intents (`intent.side === 'buy' ? intent.amount : 0`). Sell intents therefore consume zero risk budget, but there is no pre-flight check that the user actually owns enough shares to sell. A sell against a non-existent/too-small position silently passes risk, fails at Polymarket, and consumes a rate-limit slot. Add explicit position-has-enough check in risk summary.
- [FIN12] **NEW** **L2** `apps/api/src/executor/polymarket-order-client.ts:38-43` — `normalizePrice` coerces to string but does NOT clamp to Polymarket's valid `[0.01, 0.99]` range. A node spec that emits a price outside this range (rounding, logic bug, data feed glitch) passes through and Polymarket rejects the order with an opaque error. Clamp-or-reject at the boundary with a clear error code for the UI.
- [FIN13] **NEW** **L2** `apps/api/src/handlers/wallet-handlers.ts:77` — `totalDeposits - totalWithdrawals` is computed on values that return from a SQL aggregation (CAST of `numeric` via drizzle) that JavaScript coerces to `number`. High-frequency small cashflows accumulate rounding error; "net deposits" displays off by cents. Keep numeric type, convert to decimal.js for the final subtraction.
- [FIN14] **NEW** **L2** `apps/api/src/executor/order-execution-reconciler.ts:193,196,200` — Attempt `fillPrice` is loaded from DB as `string`, cast to `Number` on line 196, then back to `String` on line 200 for storage. Round-trip loses precision for any value with more than ~15 significant digits. Keep the string through the reconcile path; never convert to `number`.
- [FIN15] **NEW** **L2** `apps/api/src/executor/polymarket-order-client.ts:45-48` — `extractFillPrice` returns `null` silently when `result.price` is missing / non-positive, marking the attempt as filled without a price. Downstream P&L treats missing price as `|| 0` (FIN1). Reject filled orders with missing price; surface as a manual-review event.
- [FIN16] **NEW** **L2** `apps/api/src/engine/deposit-sync.ts:164` — `if (Math.abs(inAmount - outAmount) <= outAmount * 0.05) continue;` classifies any ±5% input/output delta as a USDC ↔ USDC.e swap (and excludes it from deposit totals). On low-liquidity days a legitimate large swap can exceed 5% slippage and be misclassified as a deposit; a subtle genuine-deposit pattern under 5% is misclassified as a swap. Detect swaps by router address + event log sequencing, not by price tolerance.
- [FIN17] **NEW** **L2** `apps/api/src/executor/order-executor.ts:312-324` — If `submitMarketOrder` succeeds but `recordIntentPolymarketOrder` persistence fails, the intent stays in `executing` forever with a live order on Polymarket the system can't track. `submittedOrderId` is recorded in an audit event but never reconciled. Reconciler has no path to recover. Transition to `manual_review` explicitly and include the submittedOrderId so the reconciler can requeue.
- [FIN18] **NEW** **L2** `apps/api/src/handlers/portfolio-handlers.ts:248-256` — `closePosition` validates `payload.amount <= position.size` against a Polymarket API snapshot that can be seconds-to-minutes stale. Concurrent fills on the same position invalidate the check between request and execution; close attempt fails silently or partially, leaving micro/orphan positions. Lock the position via a transaction + re-fetch before execute, or accept partial close and reconcile.
- [FIN19] **NEW** **L2** `apps/api/src/auth/usdc-swap.ts:128` — `minAmountOut = balances.nativeRaw.mul(99).div(100)` hardcodes 1% slippage tolerance on USDC→USDC.e via Uniswap V3 0.05% pool. Extremely loose — typical slippage on this pair is 0.1-0.3%. Opens users to sandwich / MEV attacks and silent value loss. Use 0.5% or query pool reserves.
- [FIN20] **NEW** **L3** `apps/api/src/handlers/portfolio-handlers.ts:66-67` — `positionsValue = positions.reduce((sum, p) => sum + p.value, 0)` sums Polymarket API position values directly into the balance card with no post-fee adjustment. Closing all positions will incur taker fees that the displayed "total value" does not reflect, so the user can plan allocations against a collateral number that's ~2% higher than actual.
- [FIN21] **NEW** **L3** `apps/api/src/handlers/portfolio-analytics.ts:105` — `profitFactor: totalLosses > 0 ? totalWins / totalLosses : totalWins > 0 ? null : 0` produces ambiguous values across empty/winning/losing states. Consumers can't reliably render "—" vs "0" vs a real ratio without replicating the same logic. Return a discriminated-union result or always-null sentinel with an explicit reason.
- [FIN22] **NEW** **L3** `apps/api/src/executor/polymarket-data-client.ts:242` — `positions.filter(p => Number.parseFloat(p.size) > 0)` silently drops dust/micro-positions. Under rounding in the API, a $0.0001 position can be reported as `size = 0` and disappear from the UI even though it exists. Use an explicit dust threshold + classification (`dust: true`) rather than silent filter.
- [FIN23] **NEW** **L3** `apps/api/src/executor/order-intent-processor.ts:290-293` — When a blueprint stops, `executing` intents without a persisted `polymarketOrderId` are marked failed by `hasRecoverableExecutionEvidence` heuristic, but a Polymarket-side partial fill that occurred before the persistence attempt is never reconciled — user has a live partial position the system thinks doesn't exist. Query Polymarket directly before marking such intents failed.

---

## Polymarket SDK Usage (POLY) — Round 22

Scope: `@polymarket/clob-client` v5.8.1, `@polymarket/order-utils` v3.0.1, `@polymarket/builder-*` v0.0.8. Distinct from the existing `O` block (which is order-execution state machines and reconciliation) — this block is SDK-call-level correctness and protocol idiom. Cross-deduped across two independent Polymarket-SDK agents.

- [POLY1] **NEW** **L2** `apps/api/src/executor/polymarket-order-client.ts:94-112`, `apps/api/src/executor/polymarket-data-client.ts:175-195` — `new ClobClient(host, chainId, signer, creds, sigType, ...)` is called with 11 positional args where 6 trailing args are `undefined`. The 11-arg form relies on positional SDK defaults whose meaning changes between minor versions; passing `undefined` for optional params is fragile. Use the shortest form documented in `@polymarket/clob-client@5.8.1` and omit trailing undefineds. Duplicated across both client files (see also O27 factory triplication).
- [POLY2] **NEW** **L2** `apps/api/src/executor/polymarket-order-client.ts:31-32` — `ORDER_CONFIRMATION_ATTEMPTS=20` × `ORDER_CONFIRMATION_DELAY_MS=500` = flat 10-second polling window with no exponential backoff and no jitter. Network jitter / CLOB congestion can exceed 10s legitimately, and synchronized retries across multiple callers cause thundering herd against the relayer. Use `Schedule.exponential(Duration.millis(500)).pipe(Schedule.jittered)` or move to a WebSocket order-update subscription. Partial overlap with O23 but includes the jitter + WS alternative framing.
- [POLY3] **NEW** **L2** `apps/api/src/executor/polymarket-order-client.ts:124-134` — `createAndPostMarketOrder` is called with `OrderType.FOK` passed twice (once as the positional order type and once as an explicit named param). The v5.8.1 method signature does not document a dual-FOK form; double-specification is ambiguous about intended semantics. Reduce to a single authoritative specification.
- [POLY4] **NEW** **L2** `apps/api/src/executor/polymarket-order-client.ts:18-21,136` — `MarketOrderResponse` type accepts both `orderID` and `orderId`, read via nullish-coalesce. This defensive shim reveals SDK version drift uncertainty. Pin against the installed version's actual response shape and verify once; drop the fallback.
- [POLY5] **NEW** **L2** `apps/api/src/feeds/market-feed.ts:170-175` — Subscription payload sends `{ assets_ids: [...], type: 'market', ... }`. Field name is suspicious: Polymarket CLOB v5.8.1 WebSocket spec uses `asset_ids` (singular plural) and a typo would produce silent subscription failures — the socket connects, no error, but zero market updates arrive. Verify the exact field name against the CLOB WebSocket schema; add a warn-if-no-updates watchdog.
- [POLY6] **NEW** **L2** `apps/api/src/feeds/market-feed.ts:81-88` — WebSocket keepalive sends `{type:'ping'}` every 15s but never waits for a pong response. If the upstream stops processing but keeps the socket open, the client has no way to detect the dead connection before the next reconnect, so blueprints run on stale market data silently. Distinct from REC15 (duplicate) — this round adds the format-specific suspicion (the ping-message format may not match what Polymarket expects).
- [POLY7] **NEW** **L2** `apps/api/src/feeds/market-feed.ts:90-98` — `handleMessage` parses incoming events without schema validation. Upstream payload changes propagate unchecked into subscribers; malformed deltas can corrupt cached market state. Wrap in `Schema.decodeUnknown(MarketEventSchema)` (cf. EFF20/EFF21).
- [POLY8] **NEW** **L2** `apps/api/src/auth/privy-signer.ts:195-219` — `_signTypedData` filters out `EIP712Domain` from the `types` object by assigning `cleanTypes['EIP712Domain'] = undefined` then passing to Privy's `signTypedData_v4`. Assigning `undefined` is not the same as deletion; if the Privy SDK enumerates keys, the stale undefined entry can confuse the signer, and if `@polymarket/order-utils` expects `EIP712Domain` in the types array, signatures silently diverge from the canonical encoding. Use `delete cleanTypes.EIP712Domain` and verify against `order-utils` expectations.
- [POLY9] **NEW** **L2** `apps/api/src/auth/onboarding.ts:138-203` — `deriveClobCredentials` signs a `ClobAuth` EIP-712 message via `signTypedDataWithPrivy` without validating that the returned signature is the expected length/shape (65 bytes for ECDSA `{r,s,v}`). Invalid signatures get persisted as `encryptedCredentials` and fail silently at first CLOB call. Validate shape before store.
- [POLY10] **NEW** **L2** `apps/api/src/auth/onboarding.ts:143` — `randomInt(1_000_000)` as the ClobAuth nonce yields only 20 bits of entropy. Concurrent onboardings can collide on the same nonce + address + timestamp, causing Polymarket to reject one side non-deterministically. Use `crypto.randomBytes(32).toString('hex')` or similar.
- [POLY11] **NEW** **L2** `apps/api/src/auth/onboarding.ts:178-203` — Onboarding tries CREATE then falls back to DERIVE for CLOB API credentials. Under concurrent `Auth.onboard` calls for the same user (double-click / tab-refresh race), both paths can succeed and produce two distinct credential sets; only the last-written set is stored, leaving an orphan. Add an explicit idempotency token or a SELECT-FOR-UPDATE advisory lock keyed on `userId`.
- [POLY12] **NEW** **L2** `apps/api/src/engine/feed-bridge.ts:66-87` — Feed subscriptions are not reference-counted at the bridge level. 10 blueprints subscribing to the same `tokenId` register 10 callbacks; the underlying `MarketFeed.subscribe()` dedupes via its internal Map but the bridge still holds 10 unsubscribers. Concurrent deploy/stop can unsubscribe too early or leave callbacks dangling. Add refcount + atomic subscribe/unsubscribe per key. Distinct from RACE4 (raw Map races) — this is the refcount-semantics gap.
- [POLY13] **NEW** **L2** `apps/api/src/executor/polymarket-data-client.ts:200-215` — `getUsdcBalance` calls `getBalanceAllowance({asset_type: AssetType.COLLATERAL})` and returns the CLOB collateral-token balance, which is USDC.e on Polygon. The handler then labels this as "USDC" to the user. USDC vs USDC.e is a real distinction during funding / withdrawal flows. Rename `getUsdcEBalance` and surface the token symbol explicitly in the API response.
- [POLY14] **NEW** **L2** `apps/api/src/handlers/portfolio-handlers.ts:54-64` — `getPositionsStrict` failure is swallowed into an empty `[]` by the handler's error path. Users see "0 positions" when in reality the Polymarket API failed; UI P&L computes as 0, masking losses. Return an explicit error code so the client can surface "positions unavailable".
- [POLY15] **NEW** **L2** `apps/api/src/executor/polymarket-order-client.ts:144-187` — `isLikelyTerminalLookupError` matches `/404|not found|no such order|invalid order|unknown order/i` against the raw error message. A transient "Order not found yet (pending)" string is classified as terminal and fails the intent. Check HTTP status (404 only) rather than message string; log full message for analysis.
- [POLY16] **NEW** **L2** `apps/api/src/executor/polymarket-data-client.ts:234-265` — `getPositions` maps `DataApiPosition.asset → tokenId` with no format check. `tokenId` should match `/^0x[a-f0-9]{64}$/i`. Missing validation lets an upstream contract change propagate wrong tokenIds into subsequent orders / position math.
- [POLY17] **NEW** **L3** `apps/api/src/handlers/polymarket-handlers.ts:5-108` — Gamma API calls have no caching layer; every request from a handler refetches. Backtest + high-traffic polymarket endpoints hammer the upstream. Add a short TTL in-memory cache (5-30s) or use the existing `cached-fetch` utility — cf. O30 caching gap.
- [POLY18] **NEW** **L3** `apps/api/src/auth/usdc-swap.ts:123-126` — Approve + swap are batched via the relayer; if the swap leg reverts, the approval stays granted to `UNISWAP_ROUTER` indefinitely. Use non-infinite approval or reset to zero after swap. (Approval-footgun pattern.)
- [POLY19] **NEW** **L3** `apps/api/src/executor/polymarket-order-client.ts:45-52,115-122` — `extractFillPrice` collapses multiple failure modes ("missing", "non-finite", "zero", "parse error") into a single `null` return. Callers cannot distinguish "order unfilled" from "fill data corrupted" — see FIN15. Return a tagged discriminated union for the failure reason.

---

## Datetime / Timezone / Cron (TIME) — Round 22

Scope: clock semantics, cron parsing, DST, day boundaries, timer drift, market-expiration windows, backtest time semantics. Cross-deduped across two independent datetime/timezone agents.

- [TIME1] **NEW** **L2** `apps/api/src/feeds/cron-matcher.ts:8-24`, `apps/api/src/feeds/schedule-feed.ts:38,56-65` — Cron matcher uses `date.getMinutes() / getHours() / getDate() / getMonth() / getDay()` which all read server local time. Call sites pass `new Date()`. A user scheduling `"0 9 * * *"` gets "9 AM in the server's local timezone" regardless of their intended timezone. Replace with `getUTCxxx()` or accept an explicit IANA timezone parameter.
- [TIME2] **NEW** **L2** `apps/api/src/engine/orchestrator.ts:270` — Cron keys are stored as `cron:${expr.replace(/ /g, '_')}` at blueprint registration with no timezone metadata. A blueprint created against a dev server in EST and deployed to a prod server in UTC silently fires at different wall-clock times. Add a `timezone` field to the cron node spec and thread it through to the scheduler.
- [TIME3] **NEW** **L2** `apps/api/src/feeds/schedule-feed.ts:40-65` — `msUntilNextMinute = 60_000 - (Date.now() % 60_000)` has two edge cases: (a) on exact minute boundary (`Date.now() % 60_000 === 0`) `msUntilNextMinute` is `60_000` so first cron check fires 60s late instead of immediately, (b) DST spring-forward or NTP backward adjustment can push the next minute past the computed boundary. Use `Math.max(1, msUntilNextMinute)` and validate monotonic clock for drift.
- [TIME4] **NEW** **L2** `apps/api/src/feeds/schedule-feed.ts:40-65` — DST transitions silently skip/duplicate cron firings. On spring-forward a "0 2 * * *" cron never fires (02:00 doesn't exist); on fall-back a "0 1 * * *" cron fires twice. A daily trade blueprint can miss one day or double-execute with no warning. Use a DST-aware cron library (cron-parser, croner) or evaluate against UTC only.
- [TIME5] **NEW** **L2** `apps/api/src/executor/risk-engine.ts:66` — Function signature `dayStart = new Date(new Date().setUTCHours(0,0,0,0))` computes the default parameter **at function definition / module load**, not at invocation. A server started at 23:55 UTC calls `checkRisk()` hours later at 02:30 UTC and still uses yesterday's midnight as `dayStart`; the "daily loss" window spans 28 hours. Move the default into the function body (`dayStart ??= new Date(...)`). Same pattern is a latent trap anywhere `= new Date(...)` appears as a default.
- [TIME6] **NEW** **L2** `apps/api/src/handlers/portfolio-analytics.ts:259-260` — `since.setDate(since.getDate() - days)` uses **local-time** date arithmetic, then `setUTCHours(0,0,0,0)` tries to "fix" to UTC midnight. On EST at 2026-04-01 05:00 EST, subtracting 30 days gives 2026-03-02 EST, and setUTCHours pins to 2026-03-02 04:00 UTC — off by 4 hours from intended UTC boundary. Use `new Date(Date.UTC(year, month, date - days))` or operate on epoch milliseconds from the start.
- [TIME7] **NEW** **L2** `apps/api/src/handlers/portfolio-analytics.ts:110-114` and `apps/api/src/handlers/portfolio-handlers.ts:110-112` — "Today" is always UTC midnight. A user in PST sees "today's P&L" shift at 17:00 local time (UTC midnight) instead of their local midnight. For trading UX this is a real reporting bug. Accept timezone on the request (header or query param) and bucket to local day there.
- [TIME8] **NEW** **L2** `apps/api/src/engine/snapshot-collector.ts:298-302` — Snapshot collector uses `setInterval(..., SNAPSHOT_INTERVAL_MS)` with SNAPSHOT_INTERVAL_MS = 30min. `setInterval` does not compensate for callback execution time; if `collectAllSnapshots()` takes ~500ms per cycle, drift is ~500ms/cycle → ~24s/day → ~12min/month. Over quarters, snapshots become noticeably sparse and lose their intended cadence. Use `setTimeout`-recurrence-aligned-to-wall-clock or `Schedule.fixed` via Effect. Partial overlap with EFF5 (reconciler interval) but this is the snapshot collector.
- [TIME9] **NEW** **L2** `apps/api/src/executor/order-execution-attempts.ts:141,214` — `nextCheckAt: new Date(Date.now() + delayMs)` is vulnerable to backward NTP adjustment: if the system clock jumps backward after `Date.now()` is read, the scheduled timestamp can become "in the past" and the reconciler fires immediately in a tight loop. Use a monotonic clock for delay arithmetic (`process.hrtime.bigint()`) or use Postgres `now() + interval` in the UPDATE and let the DB keep time.
- [TIME10] **NEW** **L2** `apps/web/src/lib/backtest-engine.ts:107` — `now: ts * 1000` assumes `ts` is seconds-since-epoch and converts to ms for the DAG evaluator. If any upstream datasource ever emits millisecond timestamps, this silently multiplies to 10^15 (year 33000+) and the entire backtest becomes non-deterministic: delay/rate-limiter nodes never fire because the scheduled time is thousands of years in the future. Add an explicit unit check (`if (ts > 2e9) throw`) and document the contract.
- [TIME11] **NEW** **L1** `apps/api/src/executor/` (no module) + `apps/api/src/handlers/blueprint-handlers.ts` deploy path — Order placement never checks Polymarket market expiration / resolution state. A blueprint can submit an order 30 seconds after a market closes; Polymarket rejects but the rate-limit / risk budget is consumed, and repeat attempts can DoS a user's own trading throughput. Fetch `end_date_iso` (or equivalent) from Polymarket market metadata and reject in the risk-check stage with a clear reason code. Distinct from all existing coverage — market-state pre-order is a genuinely new gap.
- [TIME12] **NEW** **L2** `apps/api/src/executor/order-execution-reconciler.ts:19-21` — `ageSince({submittedAt, createdAt})` takes `Date.now() - submittedAt`. Under NTP adjustment or cross-server clock skew the result can be **negative**; reconciliation logic treats "age" as monotonic and breaks (age-based requeue delay math, timeout comparison). Use DB-provided `now() - submitted_at` or clamp to zero.
- [TIME13] **NEW** **L3** `apps/api/src/feeds/schedule-feed.ts:60-62` — Cron expression is evaluated **twice** at alignment: once inside the `setTimeout` callback and once on the first `setInterval` tick. If the cron matches at exactly that moment (e.g. server restart at 09:00:00.100), `this.notify(key)` fires twice within a sub-second window. Evaluate only inside the interval.
- [TIME14] **NEW** **L3** `apps/api/src/auth/onboarding.ts:142` — ClobAuth `timestamp = Math.floor(Date.now()/1000)` uses server clock; if the server is skewed relative to Polymarket's validation window (typically 5min), authentication fails silently at credential derivation. Add startup NTP sanity check or detect+retry on "timestamp out of range" responses.
- [TIME15] **NEW** **L4** `apps/api/src/db/schema.ts` — No retention / TTL policy for `orderIntents`, `portfolioSnapshots`, `orderExecutionAttempts`, `auditLog`, or `telegramLinkTokens`. Tables grow unbounded; 180-day lookback queries eventually scan millions of rows. Implement cron-based archival and/or partitioning by month. Partial overlap with H57 (telegram TTL only) — this is the system-wide gap.
- [TIME16] **NEW** **L4** `apps/api/src/feeds/cron-matcher.ts:20-24` — Day-of-week check uses `getDay()` (0-6, Sunday=0). POSIX cron spec allows `0` or `7` for Sunday; the current matcher accepts only `0`. An operator entering `"0 9 * * 7"` (technically valid POSIX cron) sees the job never fire. Normalize `7 → 0` at parse time or document the restriction.
- [TIME17] **NEW** **L4** `apps/web/src/lib/backtest-engine.ts:200` — Daily bucketing via `new Date(pt.t).toISOString().slice(0,10)` is always UTC; user-visible backtest "daily returns" chart therefore uses UTC days regardless of user location, subtly mismatching TIME7. Accept a timezone and bucket accordingly.

---

## Authorization / IDOR (AUTHZ) — Round 22

Scope: handler-level authorization beyond authentication — ownership verification, mass-assignment, client-provided IDs, rate limiting, CORS, session scoping. Distinct from `TENANT` block (which covers in-memory state keyed by non-unique IDs) and `S` block (which is auth-layer primitives and secrets). Cross-deduped against existing entries; several agent-claimed L1s were **verified against source before downgrading**.

- [AUTHZ1] **NEW** **L1** `apps/api/src/handlers/webhook-receiver.ts:1-51` — **VERIFIED**: explicit comment `// No auth — the path itself acts as a shared secret`. POST `/api/webhooks/:path` accepts any unauthenticated request and dispatches `runtime.orchestrator.processTick({source:'webhook', key:path, value})`. An unauthenticated attacker who guesses / enumerates a valid `path` can inject ticks into live blueprints, triggering real orders. Path-as-secret is insufficient because blueprint names and common webhook paths are guessable / exfiltrated via screenshot / leaked in error logs. Add HMAC-signed payloads, per-user path tokens generated server-side, or JWT. Reinforces TENANT10 and H35 — this is the IDOR-framing specific L1.
- [AUTHZ2] **NEW** **L1** `apps/api/src/handlers/blueprint-handlers.ts:71-91` — **VERIFIED**: `.values({ ...(payload.id ? { id: payload.id } : {}), userId, ... })`. The `Blueprints.create` handler passes client-provided `id` straight through to the `INSERT`. Effects: (a) attacker probes for pre-existing IDs via 409 Conflict timing and enumerates the blueprint UUID space; (b) an attacker who guesses / steals a victim's blueprint UUID via logs can insert their own row under that ID *only if* the victim's row does not exist yet — enabling pre-emption in edge cases like cold-start or post-delete. Always server-generate the ID via `crypto.randomUUID()`; never accept `payload.id`.
- [AUTHZ3] **NEW** **L4** `apps/api/src/handlers/audit-log-handlers.ts:47-66` — **VERIFIED WRONG (agent claimed L1, downgraded to L4 documentation smell):** the handler already builds `conditions = [eq(auditLog.userId, userId)]` and `if (urlParams.blueprintId) conditions.push(eq(auditLog.blueprintId, urlParams.blueprintId))`. Because `audit_log` rows are tenant-scoped by `auditLog.userId`, a user passing another user's `blueprintId` gets an empty result, not a cross-tenant leak. The surface issue is only an enumeration oracle (already tracked as TENANT13). The agent's L1 IDOR claim was incorrect — downgraded to L4 "no explicit blueprint-ownership verify step" for defense in depth.
- [AUTHZ4] **NEW** **L4** `apps/api/src/handlers/blueprint-handlers.ts:448-474` — **VERIFIED / DOWNGRADED**: Agent claimed `path.name` is unvalidated and enables orchestrator manipulation via crafted blueprint names. Verified that `path.name` is the URL path parameter `/:id/nodes/:name/push` (route defined at `packages/shared/src/api/blueprint-api.ts:57`), ownership is enforced via `and(eq(blueprints.id, path.id), eq(blueprints.userId, userId))`, status must be `running`, and `processTick` with `source:'manual'` only fans out to subscribers on that key within the orchestrator. The agent's L1 "system manipulation" framing was overblown — downgraded to L4 for "no validation that `path.name` exists in the blueprint's node set before dispatch". Harmless today but cheap to tighten.
- [AUTHZ5] **NEW** **L2** `apps/api/src/handlers/portfolio-close-position.ts:228-274` — No per-user rate limit on `/portfolio/closePosition`. Authenticated flood fills the manual-portfolio system blueprint's order-processing queue and starves legitimate blueprints. Add token-bucket rate limiting per `userId` at the handler layer (e.g. 10/min for close-position). Distinct from S1 (auth endpoints).
- [AUTHZ6] **NEW** **L2** `apps/api/src/handlers/blueprint-handlers.ts:93-137` — `Blueprints.update` accepts `payload.definition` and passes it through `stripSystemManaged` but does not validate node `role` / `type` against a whitelist of user-creatable roles at handler time. Validation happens later during `validateBlueprint`, but a crafted definition with system-only roles can slip through if downstream code trusts the definition. Add role-whitelist refinement to the `UpdateBlueprintRequest` schema.
- [AUTHZ7] **NEW** **L2** `apps/api/src/handlers/orders-handlers.ts:60-86` — `Orders.approve` verifies ownership but no idempotency. Rapid-fire duplicate approvals (double-click, retry on network blip) can each advance the state machine independently; if the processor is not strictly CAS-protected, the same intent can be executed more than once. Add an `X-Idempotency-Key` header or a `(userId, intentId, action)` unique guard on approval. Related to A13 (no idempotency token).
- [AUTHZ8] **NEW** **L2** `apps/api/src/server.ts:60-64` — CORS middleware has `credentials: true` and uses `env.ALLOWED_ORIGINS.split(',')` (see S14). Misconfiguration risk: if the env list ever contains a wildcard subdomain or a dev `http://localhost:*` entry in production, cross-origin credential theft becomes possible. Validate the list at startup (reject wildcards, require `https://` in production) and document the allowlist policy.
- [AUTHZ9] **NEW** **L2** `apps/api/src/handlers/auth-layer.ts:51-58` — `verifyPrivyToken(token)` is called inside `Effect.tryPromise` but there is no explicit local `claims.exp > now()` assertion. The whole expiry check is delegated to the Privy SDK. If the SDK ever regresses (or the validation window is larger than intended), expired tokens silently pass. Add explicit `exp` + `aud` assertions after the SDK call. Distinct from S7 (local enforcement gap) and TENANT8 (claim assertions) — this entry is specifically the `exp` null-check.
- [AUTHZ10] **NEW** **L2** `apps/api/src/handlers/portfolio-handlers.ts:24-41` — `loadCreds(user)` has no credential-age check; a compromised Polymarket API credential stays valid indefinitely, since there is no forced re-derivation schedule. Add `credentialsValidatedAt` on `users` and require re-derivation on a 30-90 day rolling schedule (also surfaced in S17 key-versioning).
- [AUTHZ11] **NEW** **L2** `apps/api/src/handlers/blueprint-stream.ts` (SSE endpoint) — No per-user concurrent-connection cap. An authenticated user (or single compromised token) can open thousands of SSE streams and exhaust file descriptors / memory. Add per-user limit (e.g. 10 concurrent streams) + idle-disconnect timeout. Reinforces H26, S13, A48 — framing as IDOR-adjacent DoS.
- [AUTHZ12] **NEW** **L2** `.worktrees/ai-chat-agent/apps/api/src/handlers/chat-stream.ts` (chat stream endpoint) — No request-payload size cap on chat POST. Authenticated attacker can POST 50MB messages, buffered and forwarded to the AI model, stalling the fiber pool. Enforce `MAX_REQUEST_SIZE` (~10KB for user chat) at the handler layer.

---

## DB Schema / Migrations (continued) — Round 22

Supplement to existing `D` / `D7-D17` blocks with findings from the round-22 DB agent that are genuinely new (the D9 / D7 / D13 / D18 / H39 duplicates were cross-deduped and skipped).

- [D29] **NEW** **L3** `apps/api/src/db/schema.ts:99` — `orderIntents` lacks a composite index on `(status, createdAt DESC)`. The portfolio orders listing (`portfolio-handlers.ts:177`) filters by status then orders by createdAt; Postgres can only use the existing `idx_order_intents_pending` for `status='pending'`, so other statuses force a seq scan + sort. Add `index('idx_order_intents_status_created').on(status, desc(createdAt))`.
- [D30] **NEW** **L3** `apps/api/src/db/schema.ts:99` — `orderIntents` lacks a composite index on `(blueprintId, status)` used by `blueprint-handlers.ts:245-249` during blueprint execution flows. Query has to use the user/status indexes separately.
- [D31] **NEW** **L3** `apps/api/src/db/schema.ts:105` — `orderExecutionAttempts` lacks a composite index on `(intentId, createdAt DESC)` used by the reconciler's "latest attempt per intent" lookups.
- [D32] **NEW** **L3** `apps/api/src/db/schema.ts:199` — `idx_portfolio_snapshots_user_time` doesn't declare `desc(snapshotAt)`. The `snapshot-collector.ts:151-160` "last snapshot per user" query has to do a backward index scan. Add DESC.
- [D33] **NEW** **L2** `apps/api/src/db/schema.ts:83-87,117,207-211,253` — Money columns have **inconsistent** NUMERIC precision: `orderIntents.amount numeric(12,4)`, `portfolioSnapshots.portfolioValue numeric(14,4)`, `cashFlows.amount numeric(14,4)`. Same conceptual quantity stored at different precisions. Standardize on a single USD precision (e.g. `numeric(16,6)`) and document the rationale. Related to H56 (no Money value object) — that's the code side, this is the schema side.
- [D34] **NEW** **L2** `apps/api/src/db/schema.ts:86-87,114-115,161` — No CHECK constraint enforces `status='failed' → error IS NOT NULL`, `status='executing' → polymarketOrderId IS NOT NULL`, or valid state transitions. The application layer can leave inconsistent rows without the DB surfacing it. Add `CHECK` constraints or a state-machine table.
- [D35] **NEW** **L3** `apps/api/src/db/schema.ts:212` — `portfolioSnapshots.snapshotAt` defaults to `now()` but `snapshot-collector.ts:239` does not pass the column explicitly; the snapshot is therefore timestamped at DB-insert time, not at data-collection time. On a slow/congested write, the snapshot's `snapshotAt` can drift seconds-to-minutes from the actual market snapshot moment. Pass `snapshotAt` explicitly from the collector.
- [D36] **NEW** **L3** `apps/api/src/handlers/blueprint-handlers.ts:312-320` — Historical-intent restore uses `Promise.all(arr.map(intent => db.update(...)))` — one UPDATE round trip per historical intent. For a blueprint with 500 historical orders the rollback path issues 500 statements. Batch via `UPDATE ... WHERE id IN (...) CASE ... END` or a single `jsonb` bulk update.
- [D37] **NEW** **L2** `apps/api/src/db/client.ts:9` — No `statement_timeout` configured on the Postgres pool. A slow query (e.g. 5000-row risk lookup, `O12`) locks a connection indefinitely. Set `statement_timeout=30000` in the pg.Pool config at init.
- [D38] **NEW** **L2** `apps/api/src/db/client.ts:9` — No explicit SSL config; production must supply `?ssl=require` in `DATABASE_URL` and hope the driver defaults are safe. Explicitly configure `ssl: { rejectUnauthorized: true }` and validate CA.
- [D39] **NEW** **L3** `apps/api/src/handlers/blueprint-handlers.ts:43-48,58-62,99-105,454-458` — Many handler lookups use bare `.select()` (no explicit field list) then discard `definition`/`visual`/`nodeStates` JSONB blobs. For a list endpoint this transfers multi-KB-per-row payloads that are immediately thrown away. Use `.select({ id, userId, name, status, ... })`. Partial overlap with D19 — the specific blueprint-handlers sites are the new locus.
- [D40] **NEW** **L4** `apps/api/src/db/client.ts`, `apps/api/src/db/schema.ts` — No `relations()` / prepared-statement usage anywhere in the Drizzle config. Manual JOINs (D23) and lack of `db.prepare()` for hot paths (order execution, risk checks) leave query-plan reuse on the table.

---

## I18N — Internationalization & Locale (Round 25)

Scope: hardcoded English strings, locale-dependent formatting, missing i18n infrastructure. New category.

- [I18N1] **NEW** **L3** `apps/web/package.json` — No i18n library installed (no react-intl, next-intl, i18next). Zero translation infrastructure exists. All user-facing strings are hardcoded English. Non-English users completely blocked.
- [I18N2] **NEW** **L3** `apps/web/src/components/portfolio/balance-cards.tsx:151` — `toLocaleString('en-US', ...)` hardcodes US locale for currency display. Non-US regions see wrong separators and currency symbols.
- [I18N3] **NEW** **L3** `apps/web/src/components/nodes/market-node.tsx:89,710-716` — `toLocaleDateString('en-US', ...)` hardcodes US date format (MM/DD). Euro/Asian users expect DD/MM/YYYY.
- [I18N4] **NEW** **L3** `apps/web/src/components/deploy/running-panel.tsx:24-29` — Time formatting hardcoded to 24-hour `en-US` format. No 12-hour support for US/UK users.
- [I18N5] **NEW** **L3** `apps/web/src/components/deploy/running-panel.tsx:50-72` — All risk rule violation messages hardcoded ("Order size limit reached", "Daily loss guard triggered", etc.). Critical for trading users who don't read English.
- [I18N6] **NEW** **L4** `apps/web/src/components/auth/login-form.tsx:50-123` — All auth flow strings hardcoded: "Sign in with your email", "Sending code...", "Something went wrong. Please try again.", "Resend code", etc. ~15 strings.
- [I18N7] **NEW** **L4** `apps/web/src/routes/_app/portfolio.tsx:53-153` — Portfolio page: "Your account balance...", "Refreshing...", "Failed to load portfolio data", "Failed to load positions", "Failed to load orders", "Failed to load P&L data" — all hardcoded.
- [I18N8] **NEW** **L4** `apps/web/src/components/market-picker.tsx:113-123` — "Select market...", "Search markets...", "Searching...", "No markets found" all hardcoded.
- [I18N9] **NEW** **L4** `apps/web/src/components/deploy/running-panel.tsx:226-276` — Status text "Connected"/"Connecting...", "Node States", "Event Feed", "Waiting for events...", "Stop Blueprint" hardcoded.
- [I18N10] **NEW** **L4** `apps/web/src/components/deploy/summary-panel.tsx:14-16` — Status labels "Completed", "Error", "Stopped" hardcoded.
- [I18N11] **NEW** **L4** `apps/web/src/components/nodes/output-node.tsx` — Dollar sign ($) hardcoded for currency display. USDC should use consistent symbol but format varies by locale.
- [I18N12] **NEW** **L4** No RTL (right-to-left) layout support anywhere. Arabic/Hebrew users see broken layout.

---

## E2E — End-to-End Happy Path Test Gaps (Round 25)

Scope: critical user journeys with zero automated coverage. New category.

- [E2E1] **NEW** **L1** `apps/api/tests/`, `apps/web/tests/`, `apps/bot/tests/` — **CRITICAL: Zero integration tests and zero E2E tests exist in the entire codebase.** Test directories contain only unit tests. All 9 critical user journeys (signup→trade, blueprint lifecycle, order lifecycle, portfolio view, telegram linking, AI chat, USDC swap, webhook flow, backtest) have zero automated coverage beyond isolated unit tests. Any cross-boundary regression breaks silently. This is the single highest-severity testing gap.
- [E2E2] **NEW** **L1** Signup→first trade journey: Privy login→embedded wallet→proxy deploy→USDC approval→CLOB credentials→deploy→order fill. Zero tests cover this 7-step chain. A regression in any step silently blocks new users from trading.
- [E2E3] **NEW** **L1** Order lifecycle: intent created→risk check→approved→executing→filled→P&L updated. Zero tests validate the full state machine across `order-intent-processor.ts`, `risk-engine.ts`, `order-executor.ts`, `order-execution-reconciler.ts`. Silent regressions in state transitions can lose money.
- [E2E4] **NEW** **L2** Blueprint lifecycle: create→edit→validate→deploy→running→stop→redeploy. Zero tests cover deploy-stop-redeploy cycle including node state restoration, intent cleanup, and orchestrator re-registration.
- [E2E5] **NEW** **L2** Telegram linking: token generation→bot /start→link verified→test notification→disconnect. Zero tests. Reinforces BOT3/BOT4 (token race and txn gap) — no test exercises the happy path either.
- [E2E6] **NEW** **L2** USDC swap: deposit detected→swap executed→balance updated. Zero tests validate the deposit-sync→swap-collector→balance chain. Silent failures go undetected.
- [E2E7] **NEW** **L2** Webhook flow: external POST→tick→DAG evaluation→order intent. Zero tests validate the public webhook→orchestrator→effect-handler chain. Reinforces AUTHZ1.
- [E2E8] **NEW** **L2** Backtest: select market→set dates→run→view results. Zero tests validate backtest accuracy or parity with live engine. Reinforces A1/A2/FIN3.

---

## STATE — React State Management (Round 25)

Scope: React state patterns, global singletons, memoization effectiveness, stale closures. Extends existing `F` block.

- [STATE1] **NEW** **L2** `apps/web/src/components/landing/section-ai.tsx:70-79` — `typedResponse` state updated in `setInterval` without proper cleanup. If component unmounts during typing, state updates continue on stale closure causing wrong text.
- [STATE2] **NEW** **L2** `apps/web/src/components/landing/section-ai.tsx:61-95` — Effect has dependency on object properties (`d.promptDelay`, `d.toolDelay`, etc.) derived from constant `d` object. Object recreated every render, triggering effect unnecessarily.
- [STATE3] **NEW** **L2** `apps/web/src/components/landing/section-ai.tsx:63-90` — `goToScenario` updates `manualOverride.current` but effect cleanup doesn't wait for async setState to flush. Race condition where manual override flag resets before state updates complete.
- [STATE4] **NEW** **L2** `apps/web/src/lib/api-client.ts:28-36` — Inflight promise deduplication catches all errors but clears `inflight = null`. Second caller gets the error instead of retry, breaking deduplication semantics. Reinforces F15 — adds the dedup race detail.
- [STATE5] **NEW** **L3** `apps/web/src/components/landing/blueprint-showcase.tsx:110-139` — `nodes` and `edges` computed in useMemo but `d.nodes` and `d.edgeAnimSpeed` object properties change every render since `d` is object literal. Memoization is ineffective.
- [STATE6] **NEW** **L3** `apps/web/src/components/landing/demo-nodes.tsx:30-62` — `DemoSparkline` memoized but receives `data` array as inline prop. Parent doesn't memoize arrays, so sparkline re-renders on every parent render.
- [STATE7] **NEW** **L3** `apps/web/src/routes/architecture.tsx:107-273` — `useMemo` on diagrams with empty dep array. Could use const outside component, avoiding per-render computation.
- [STATE8] **NEW** **L3** `apps/web/src/components/landing/blueprint-showcase.tsx:74-85` — `FitViewUpdater` effect with timeout. Parent unmount while timeout pending can warn on state update to unmounted component.

---

## ERRPROP — Error Propagation Chains (Round 25)

Scope: error type confusion, swallowed errors, wrong HTTP status codes. Extends `A3`/`H1`/`H16`/`H17`.

- [ERRPROP1] **NEW** **L2** `apps/api/src/handlers/portfolio-handlers.ts:22` — Silent fallback hides DB failures. Portfolio overview queries with `.pipe(Effect.orDie)` swallow DB timeouts. User sees stale portfolio value if query fails mid-request.
- [ERRPROP2] **NEW** **L2** `apps/api/src/handlers/wallet-handlers.ts:11,30-38` — `getProxyWalletBalances()` and `swapUsdcToUsdcE()` errors become defects via orDie. User never learns if swap failed due to network vs. insufficient balance. Reinforces A3 — wallet-specific locus.
- [ERRPROP3] **NEW** **L2** `apps/api/src/executor/polymarket-data-client.ts:63-96,231-266` — Circuit breaker open returns `[]` fallback. User sees zero positions when API is down. Reinforces REC12/CACHE15 — adds the user-confusion angle.
- [ERRPROP4] **NEW** **L2** `apps/api/src/auth/onboarding.ts:225-242` — Onboarding error swallowed without user notification. Handler at auth-handlers.ts ignores the status and returns. Frontend can't distinguish "still in progress" from "failed" without polling.
- [ERRPROP5] **NEW** **L2** `apps/api/src/auth/usdc-swap.ts:147-148` — Swap tx failure hides money loss risk. Returns `{ success: false, error: msg }`. User might retry thinking they didn't initiate swap. No tx hash on failure.
- [ERRPROP6] **NEW** **L2** `apps/api/src/handlers/blueprint-handlers.ts:271-340` — Deploy error rollback can fail. If `catch (error)` path itself fails (DB update), error not caught. Runtime state left inconsistent. Reinforces RACE13 — adds the error-in-error-path angle.
- [ERRPROP7] **NEW** **L2** `apps/api/src/executor/order-execution-attempts.ts:10-32` — Retry loop doesn't backoff. Unique constraint violation retried 3x with no delay. Reinforces H53 — adds the backoff gap.
- [ERRPROP8] **NEW** **L3** `apps/api/src/handlers/auth-layer.ts:50-55` — Token verification error messages too vague. All failure modes become "Invalid or expired token". Reinforces PRIVY14 — error-prop framing.
- [ERRPROP9] **NEW** **L3** `apps/api/src/handlers/backtest-handlers.ts:41-49` — Price history fetch returns `[]` on any error. No distinction between "no data" and "API error". User runs backtest on empty dataset.
- [ERRPROP10] **NEW** **L3** `apps/api/src/engine/snapshot-collector.ts:79-127` — Zero-drop detection only warns, doesn't alert user. Portfolio value snapshot failure silent. Audit trail gaps grow over time.

---

## LANDING — Landing Page & Marketing (Round 25)

Scope: landing page UX, SEO, accessibility, legal gaps. Extends `AI` block. New category.

- [LANDING1] **NEW** **L2** `apps/web/src/routes/index.tsx:111-112` — Footer "Terms" and "Privacy" links are static spans, not actual links. No routes exist at /terms or /privacy. **Legal/compliance risk for a trading platform.** Missing required legal documentation.
- [LANDING2] **NEW** **L2** `apps/web/src/routes/index.tsx:24-53` — Navigation links hardcoded to internal routes (#builder, #nodes, #compare, /architecture). No validation routes exist. If routes change, links silently fail.
- [LANDING3] **NEW** **L2** `apps/web/src/routes/index.tsx:49-53` — Sign In button hardcoded to /login route. No check if auth route exists or is configured.
- [LANDING4] **NEW** **L3** `apps/web/src/routes/__root.tsx:8-12` — Missing SEO meta tags. Title is generic "Predicate" without description. No og:image, og:title, og:description, canonical URL. Reinforces F44 — landing-specific locus.
- [LANDING5] **NEW** **L3** `apps/web/src/routes/__root.tsx:6-30` — Missing structured data (JSON-LD). No schema.org markup for SoftwareApplication/Organization.
- [LANDING6] **NEW** **L3** `apps/web/src/components/landing/section-comparison.tsx:21` — "Non-Custodial" claim without supporting documentation or definition. Misleading.
- [LANDING7] **NEW** **L3** `apps/web/src/components/landing/section-nodes.tsx:428` — Claims "30+ Nodes" but demo only shows 11 unique types. Misleading feature count.
- [LANDING8] **NEW** **L3** `apps/web/src/components/landing/section-ai.tsx:200-226` — Claims "AI Assistant" powered by Claude with no terms of service or data handling statement. For a trading platform, users need transparency on AI limitations.
- [LANDING9] **NEW** **L4** `apps/web/src/components/landing/hero-section.tsx:56` — Canvas demo only displays on xl screens. No fallback content for mobile/tablet. Users on mobile miss key feature demonstration.
- [LANDING10] **NEW** **L4** `apps/web/src/routes/__root.tsx:34` — Dark mode hardcoded on `<html>`. No light mode option. Accessibility issue for users with OS light mode preference.

---

## FEED — WebSocket Feed Resilience (Round 25)

Scope: WebSocket connection lifecycle, data integrity, resource management. Distinct from `REC`/`RACE`/`PERF` — focuses on feed-specific resilience patterns.

- [FEED1] **NEW** **L2** `apps/api/src/feeds/market-feed.ts:158-162`, `crypto-feed.ts:83-86` — Notify loops through all callbacks but doesn't handle callback exceptions. If one callback throws, subsequent callbacks don't fire. Wrap in try-catch per callback.
- [FEED2] **NEW** **L2** `apps/api/src/feeds/market-feed.ts:14-26`, `crypto-feed.ts:73-76` — No sequence number or timestamp in WsMessage schema. No ordering guarantee or stale data detection after reconnect. Messages can arrive out of order.
- [FEED3] **NEW** **L2** `apps/api/src/feeds/market-feed.ts:118-155`, `crypto-feed.ts:68-91` — No snapshot/delta model. If connection drops during a price update, client misses half the data. Trade logic uses stale mid-price. Implement snapshot on subscribe, then deltas only.
- [FEED4] **NEW** **L3** `apps/api/src/feeds/market-feed.ts:113-115`, `crypto-feed.ts:106-108` — Error handler closes socket but does NOT trigger reconnect. On WebSocket error, connection dies without retry.
- [FEED5] **NEW** **L3** `apps/api/src/feeds/market-feed.ts:48-52`, `crypto-feed.ts:28-33` — Subscribe called while connection is OPENING (not yet connected). Race condition: subscription may be sent before server is ready.
- [FEED6] **NEW** **L3** `apps/api/src/feeds/market-feed.ts:100-111`, `crypto-feed.ts:93-104` — Close event handler reconnects only if `subscribers.size > 0`. If last subscriber unsubscribes during reconnect delay, socket won't close. Zombie reconnect timers accumulate.
- [FEED7] **NEW** **L4** `apps/api/src/feeds/market-feed.ts:34,37` — Subscribers Map and pingInterval never cleared if `destroy()` called while message callback executing. Memory leak.
- [FEED8] **NEW** **L4** `apps/api/src/engine/feed-bridge.ts:54-58` — `destroy()` clears unsubscribers and blueprints but does NOT call `feed.destroy()`. All 4 feeds continue running timers/connections after bridge destroyed. Reinforces REC26 — adds resource cleanup angle.

---

## DAG — DAG Evaluation Correctness (Round 25)

Scope: topological evaluation, edge semantics, node evaluation, backtest parity. More specific than existing `E` block.

- [DAG1] **NEW** **L2** `apps/web/src/lib/backtest-engine.ts:73-74` — **VERIFIED.** Backtest only processes output nodes (`definition.nodes.filter((n) => n.type === 'output')`), ignoring notification and webhook hybrid nodes. Backtests show no notifications, but live run sends them. Backtest results incomplete for blueprints with notification-triggered side effects. Distinct from A1 (runtime duplication) — this is the output-node-only filter.
- [DAG2] **NEW** **L2** `apps/web/src/lib/backtest-engine.ts:98-101` — Manual button and input nodes always treated as active in backtest (`output: true` unconditionally). In live mode, they only fire when explicitly triggered. Backtest trades more frequently, overstating returns. Reinforces FIN3 — adds the manual-node angle.
- [DAG3] **NEW** **L2** `packages/shared/src/blueprints/run.ts:114-120` — Spec `evaluate()` can throw uncaught exceptions. No try-catch. If a node's evaluate function throws (e.g., malformed `nodeState.timestamps`), entire DAG evaluation crashes and blueprint stops processing. Corrupted state persists. Reinforces SHARED6 — adds the evaluate-path angle.
- [DAG4] **NEW** **L2** `packages/shared/src/nodes/comparison.ts:49-98` — Comparison uses insertion order for input collection. Map iteration order is non-deterministic when inputs come from multiple sources, causing inconsistent comparisons (A>B vs B>A).
- [DAG5] **NEW** **L2** `packages/shared/src/nodes/math.ts:22-57` — Math node silently defaults to 0 for missing inputs. `(price - 0) / 0 * 100` returns 0 instead of error. Silently triggers price-change logic on first tick. Reinforces SHARED16 — adds the division-by-missing-input angle.
- [DAG6] **NEW** **L2** `apps/api/src/engine/orchestrator.ts:194-195` — Consumer-only effects trigger on hybrid nodes acting as producers. A utility node wired to multiple outputs might trigger multiple orders. Reinforces E11 — adds the hybrid-node-effect angle.
- [DAG7] **NEW** **L2** `apps/api/src/engine/orchestrator.ts:93-100` — `restoreNodeStateMap()` overwrites all state without merge. If a node fires between crash and recovery, in-memory state is newer but restored data overwrites it. Rate-limiter timestamps reset. Reinforces CACHE7 — adds the recovery overwrite angle.
- [DAG8] **NEW** **L3** `packages/shared/src/blueprints/run.ts:69-76` — Implicit OR semantics for trigger edges with no configuration. No way to configure AND semantics (require all trigger deps active simultaneously). "market AND schedule" fires on either. Already noted in SHARED5 — DAG-specific framing.
- [DAG9] **NEW** **L3** `packages/shared/src/nodes/moving-average.ts:21-43` — EMA initialization sensitive to first value. Outlier on first tick biases EMA for 3+ subsequent ticks. Trading logic may fire on skewed average.
- [DAG10] **NEW** **L3** `apps/web/src/lib/backtest-engine.ts:105-110` — Backtest uses different triggering logic than live DAG. Live engine fires downstream on every tick with OR semantics; backtest skips if market stays at same price. Results diverge.

---

## AUDIT — Audit Log Integrity (Round 25)

Scope: audit trail completeness, immutability, schema, missing events. Extends `D4`/`A8`.

- [AUDIT1] **NEW** **L2** `apps/api/src/db/schema.ts:160` — **VERIFIED.** Audit log has `onDelete: 'cascade'` on `blueprintId` FK. When a blueprint is deleted, ALL audit logs for that blueprint are CASCADE-deleted. **Compliance violation:** complete loss of regulatory trail on blueprint removal. Immutability violated. Change to `onDelete: 'restrict'` or move audit logs to separate retention policy.
- [AUDIT2] **NEW** **L2** `apps/api/src/executor/order-executor.ts:342-357` — Audit write outside state transaction. `writeAudit()` called AFTER state changes complete. If audit write fails, order state already changed but no audit trail. Orders can execute without corresponding audit record. Reinforces A8 — adds the transaction-boundary angle.
- [AUDIT3] **NEW** **L2** `apps/api/src/handlers/blueprint-handlers.ts:397-419` — Audit write swallows failures without blocking. Failures logged but don't block blueprint stop. Multiple independent failures can occur with no clear ordering.
- [AUDIT4] **NEW** **L2** `apps/api/src/handlers/blueprint-handlers.ts:72-90` — **Blueprint creation not logged.** No audit entry for who created blueprint or when decision strategy defined.
- [AUDIT5] **NEW** **L2** `apps/api/src/handlers/blueprint-handlers.ts:94-136` — **Blueprint update not logged.** Definition/visual/name updates without audit trail. No tracking of what changed in decision strategy.
- [AUDIT6] **NEW** **L2** `apps/api/src/handlers/blueprint-handlers.ts:191-307` — **Blueprint deploy not logged.** Blueprint transitions to 'running' status without audit entry.
- [AUDIT7] **NEW** **L2** `apps/api/src/handlers/auth-layer.ts:65-90` — **User login/creation not logged to audit_log.** Only logged via logger. No audit log entry for access events.
- [AUDIT8] **NEW** **L2** `apps/api/src/executor/risk-engine.ts:54-62` — **Risk rule creation/updates not logged.** No tracking when/how risk limits changed. Reinforces A18 — adds the audit-trail angle.
- [AUDIT9] **NEW** **L2** `apps/api/src/handlers/portfolio-close-position.ts` — **Manual close position not logged.** User-initiated sell order has no entry distinguishing manual vs. algorithmic. Reinforces AUTHZ5 — audit angle.
- [AUDIT10] **NEW** **L3** `apps/api/src/db/schema.ts:162-163` — Audit schema missing required fields: no `intentId`, `previousValue`/`newValue`, `source` (user vs system), `duration`. Cannot trace data lineage or attribute responsibility. Distinct from D4 (untyped payload) — this is missing columns.
- [AUDIT11] **NEW** **L3** `apps/api/src/db/schema.ts:161` — `eventType` is plain `text()` with no enum constraint. Typos introduce new event types silently. Reinforces D34 — audit-specific locus.
- [AUDIT12] **NEW** **L3** `apps/api/src/handlers/audit-log-handlers.ts:30-50` — Audit log query lacks date-range filtering. No `from`/`to` timestamp parameters. Full-table scan on large audit logs. No pagination performance consideration.

---

## NOTIF — Notification Delivery (Round 25)

Scope: notification reliability, delivery guarantees, user preferences, observability. Extends `BOT` block.

- [NOTIF1] **NEW** **L2** `apps/api/src/engine/notification-dispatcher.ts:33-39` — Silent notification skip when no Telegram chat ID. Warning logged but blueprint continues unaware. User never learns their alert is disabled.
- [NOTIF2] **NEW** **L2** `apps/api/src/engine/notification-dispatcher.ts:50-56` — No failed notification log persisted. Error logged to console but no DB persistence. No way to query "which users had notification failures today." Distinct from BOT10 (which is the no-retry angle) — this is the observability gap.
- [NOTIF3] **NEW** **L2** `apps/api/src/engine/notification-dispatcher.ts:38` — No idempotency key for notifications. If notification tick fires twice (replay, network retry), same message sent twice. No deduplication.
- [NOTIF4] **NEW** **L2** `apps/api/src/engine/webhook-dispatcher.ts:40-60` — Fire-and-forget webhook with no retry. Fetch with 10s timeout; on failure, exception logged. No retry queue. External system (Slack, Discord, PagerDuty) misses alert. Reinforces REC17 — notification-framing.
- [NOTIF5] **NEW** **L3** `apps/api/src/db/schema.ts:8-24` — No notification preference model. Only `telegramChatId`, no `telegramNotificationsEnabled` boolean or `muteUntil` timestamp. User cannot opt out of notifications; only disconnect entirely.
- [NOTIF6] **NEW** **L3** `apps/api/src/engine/notification-dispatcher.ts:27-35` — Only check: is user linked to Telegram? No second check for user notification preference. Even if user sets notifications off in frontend, backend doesn't enforce.
- [NOTIF7] **NEW** **L3** `apps/api/src/engine/webhook-dispatcher.ts:35-38` — Private URL blocking effective but error silent. If user misconfigures webhook URL as `http://localhost:3000`, silently skipped. No user feedback.
- [NOTIF8] **NEW** **L3** `apps/api/src/engine/postgres-effect-handler.ts:115-127` — Notification dispatch swallows execution gate failures. `withBlueprintExecution()` can return `false`; code doesn't check result. Notification may not dispatch if blueprint stopped mid-tick. Reinforces O4 — notification-specific locus.

---

## TYPES — TypeScript Strictness (Round 25)

Scope: type safety escape hatches, unsafe casts, `S.Unknown` return types, `any` in registry. Extends `H5`/`N31`/`SHARED2`.

- [TYPES1] **NEW** **L2** `packages/shared/src/nodes/rate-limiter.ts:30` — Unsafe array cast: `(nodeState.timestamps as number[])` assumes shape without check. If persistent state corrupted, rate limiter fails silently. Money impact: rate limiting bypassed on corrupt state.
- [TYPES2] **NEW** **L2** `packages/shared/src/nodes/moving-average.ts:22,33` — Multiple unsafe casts on nodeState: `ctx.nodeState.buffer as number[]`, `ctx.nodeState.ema as number | undefined`. No validation that buffer is actually number[]. EMA calculation fails silently if type wrong.
- [TYPES3] **NEW** **L2** `packages/shared/src/nodes/output.ts:59` — Complex type assertion on nested action object: `(d.action as NonNullable<OutputConfig['action']>)`. No runtime validation of action structure from frontend data. Invalid action config fails at order execution time.
- [TYPES4] **NEW** **L2** `packages/shared/src/nodes/comparison.ts:116-123` — Multiple type assertions in extractConfig. `comparisonConfig as | { operator?: string; ... }` and `handleDefaults as Record<string, number>` without validation. Operator could be undefined.
- [TYPES5] **NEW** **L2** `packages/shared/src/nodes/delay.ts:66-70`, `schedule.ts:27-30`, `webhook.ts:62`, `logic-gate.ts:56-58` — All node extractConfig functions use unsafe `as` casts without validation. Each node spec independently casts frontend data to assumed shape. Reinforces N6 — adds the per-node specifics.
- [TYPES6] **NEW** **L2** `apps/web/src/lib/api-client.ts:48` — Unsafe headers cast: `...(options?.headers as Record<string, string>)`. Could be FormData, URLSearchParams, or Headers. Bug risk at runtime.
- [TYPES7] **NEW** **L2** `packages/shared/src/blueprints/validate.ts:73` — Type assertion to ValidationError: `errors.push(err as ValidationError)`. Assumes all error codes match ValidationErrorCode union. Spec adding unknown error code hides it. Reinforces N28 — cast-specific angle.
- [TYPES8] **NEW** **L3** `packages/shared/src/api/schemas.ts:49,66` — Node config and visual data typed as `S.Record({ key: S.String, value: S.Unknown })`. No schema enforcement for config shape per node type. Frontend can send any data structure. Reinforces SHARED2 — schema-boundary angle.
- [TYPES9] **NEW** **L3** `packages/shared/src/api/schemas.ts:293` — AuditLogEntry payload catch-all `S.NullOr(S.Unknown)`. Audit log events carry unknown payload structure. Difficult to analyze. Reinforces D4 — TypeScript-strictness framing.
- [TYPES10] **NEW** **L3** `biome.json:16,19` — `noExplicitAny: "off"` and `noNonNullAssertion: "warn"` (not error) in linter config. TypeScript `strict: true` is defeated at the lint layer. `any` creep invisible in CI. Reinforces DEP5/DEP6 — compile-time-vs-lint gap.

---

## Mobile Responsiveness (MOBILE) — Round 26

Scope: breakpoints, touch targets, overflow, viewport, mobile-only interactions. New category.

- [MOBILE1] **NEW** **L3** `apps/web/src/routes/index.tsx:22` — Navigation `hidden md:flex` with no mobile hamburger menu or alternative. Entire nav (Architecture, How It Works, Nodes, Compare) disappears on mobile.
- [MOBILE2] **NEW** **L2** `apps/web/src/components/landing/hero-section.tsx:55` — Blueprint canvas `hidden xl:block`. On tablet/mobile, entire right column with demo blueprint vanishes. Users miss visual product intro. Reinforces LANDING9.
- [MOBILE3] **NEW** **L2** `apps/web/src/components/landing/section-nodes.tsx:440-442` — Marquee rows with nodes fixed at `w-[260px]` and `shrink-0`. On mobile, horizontal scroll is unavoidable with no visible scroll indicator.
- [MOBILE4] **NEW** **L3** `apps/web/src/components/landing/section-nodes.tsx:66-123` — Demo node cards hardcoded widths (260px, 230px, 280px, 340px). On iPhone 12 (390px), 340px node exceeds available width after padding.
- [MOBILE5] **NEW** **L2** `apps/web/src/components/landing/section-comparison.tsx:59` — Table `min-w-[600px]` forces horizontal scroll on mobile with no visible scrollbar indicator.
- [MOBILE6] **NEW** **L3** `apps/web/src/components/landing/section-comparison.tsx:63-75` — Table header `p-6` (24px padding) and `text-lg`/`text-xl` eats real estate. Feature column 90px on iPhone 12.
- [MOBILE7] **NEW** **L3** `apps/web/src/components/auth/login-form.tsx:40-43` — Login card `max-w-sm` (384px) with `p-8` (32px padding). On iPhone SE (375px), available width = 311px.
- [MOBILE8] **NEW** **L3** `apps/web/src/components/auth/login-form.tsx:43` — OTP input slots `h-10 w-10` (40x40px) below 44x44px touch target minimum. **This is the 1,000th tracked issue.**
- [MOBILE9] **NEW** **L3** `apps/web/src/components/ui/button.tsx:22-27` — Button sizes `lg: h-10`, `icon-lg: size-10` = 40px height, below 44px accessibility minimum. No touch-friendly `:active` state.
- [MOBILE10] **NEW** **L2** `apps/web/src/routes/architecture.tsx:74` — Mermaid diagrams render at fixed scale. On mobile, horizontal scroll required with no zoom controls.
- [MOBILE11] **NEW** **L2** `apps/web/src/routes/architecture.tsx:87` — Figure containers `p-4` on mobile. Nested Mermaid text labels in SVG are fixed font-size, unreadable below 768px.
- [MOBILE12] **NEW** **L3** `apps/web/src/routes/architecture.tsx:297` — `max-w-6xl px-5`. On mobile, heading `text-4xl` (36px) and line length ~280 chars hard to read.
- [MOBILE13] **NEW** **L3** `apps/web/src/components/landing/section-builder.tsx:36` — Grid `gap-12` (48px) between mobile sections feels excessive for small viewport.
- [MOBILE14] **NEW** **L3** `apps/web/src/components/landing/section-nodes.tsx:423` — Heading `text-[clamp(2.5rem,5vw,4rem)]` clamped to 40px on mobile. Word-wraps aggressively with `max-w-2xl`.
- [MOBILE15] **NEW** **L3** `apps/web/src/components/landing/blueprint-showcase.tsx:170-182` — Demo ReactFlow canvas `zoomOnPinch={false}`. On iPad/tablet, pinch-to-zoom disabled. Users cannot zoom into blueprint details.
- [MOBILE16] **NEW** **L3** `apps/web/src/components/landing/demo-nodes.tsx:83,139,175,202` — Demo nodes hardcoded widths (`w-[340px]`, `min-w-[200px]`, `w-[280px]`). `shrink-0` prevents responsive scaling.
- [MOBILE17] **NEW** **L2** `apps/web/src/routes/index.tsx:13` — Sticky header `h-14` (56px) consumes 8.4% of mobile viewport. No responsive height reduction.
- [MOBILE18] **NEW** **L3** `apps/web/src/components/auth/login-form.tsx:72-80` — Email input `py-2` = 16px height, below 44px touch target minimum.
- [MOBILE19] **NEW** **L2** `apps/web/src/components/landing/section-nodes.tsx:99-106` — Node header text `truncate` but no `max-w-[...px]`. On 260px node at mobile, long labels truncate mid-word without ellipsis clarity.
- [MOBILE20] **NEW** **L2** `apps/web/src/components/landing/hero-section.tsx:36-49` — Button flex layout on mobile `flex-col items-start`. Long button text could overflow boundaries.

---

## Cross-Package Imports (IMPORTS) — Round 26

Scope: import graph hygiene, circular deps, type-only import misuse, Node.js leakage into browser. New category extending A31/A35/H34.

- [IMPORTS1] **NEW** **L2** `apps/api/src/handlers/blueprint-handlers.ts:1`, `orders-handlers.ts:1-2` — Type-only imports mixed with runtime imports in same statement. Should use `import type` for schemas. Distinct from H5 (S.Unknown response) — this is the import statement hygiene.
- [IMPORTS2] **NEW** **L3** `packages/shared/src/nodes/types.ts:5,39,64` — Uses inline `import()` for `NodeRole`. Lazy import workaround for circular dependency risk. Should be top-level typed import. Reinforces SHARED9.
- [IMPORTS3] **NEW** **L3** `packages/shared/src/blueprints/types.ts:3-11` — `NodeRole` redefined as string literal instead of proper enum. Type fragmentation vs spec.ts definition. Reinforces SHARED1.
- [IMPORTS4] **NEW** **L3** `apps/api/src/feeds/market-feed.ts:34`, `crypto-feed.ts:33` — WebSocket used directly in Node.js context (works via polyfill). Not portable to pure Node.js environments without polyfill dependency.
- [IMPORTS5] **NEW** **L2** `packages/shared/src/blueprints/validate.ts:1` — Shared validation depends on `NODE_REGISTRY` import, creating tight coupling. Should only validate structure, not type existence. Reinforces SHARED9.
- [IMPORTS6] **NEW** **L2** `packages/shared/src/nodes/registry.ts:1-37` — Monolithic registry requires importing all 14 node types at module load. Reinforces SHARED8/N14.
- [IMPORTS7] **NEW** **L2** `apps/api/src/handlers/portfolio-handlers.ts:25` — Handler reaches into `db/schema` to infer user type (`typeof users`). Should use explicit types from shared API schemas layer.
- [IMPORTS8] **NEW** **L2** `packages/shared/src/nodes/registry.ts:60` — `getNodeSpec` throws on unknown type. Should return Option/Result type. Reinforces SHARED6.
- [IMPORTS9] **NEW** **L2** `apps/api/src/handlers/backtest-handlers.ts:1` — Mixing `import type` with runtime import on same line. Separate type imports from runtime.
- [IMPORTS10] **NEW** **L4** `apps/api/src/config/env.ts:55` — `Effect.runSync` at module load. Synchronous initialization anti-pattern. Could break during hot module reload or testing. Reinforces A46.

---

## Deployment Smoke Tests (DEPLOY) — Round 26

Scope: production readiness of deploy pipeline, health checks, migration gates, rollback. Distinct from DEP (build config) and PROD (operational readiness).

- [DEPLOY1] **NEW** **L2** `apps/api/src/server.ts:57,84` — Server listens immediately but feeds aren't subscribed and orchestrator isn't ready. First requests timeout. Reinforces PROD9 with the specific boot-order angle.
- [DEPLOY2] **NEW** **L2** `apps/api/fly.toml` — No `concurrency` limit or deployment lock. If CI triggers twice, two deploys race; blueprints registered twice. Distinct from PROD9 (which is about min_machines).
- [DEPLOY3] **NEW** **L2** `apps/api/src/handlers/health-handlers.ts` — `/ready` doesn't verify blueprint recovery completion count or failure threshold. "Ready" returns true even if 80% of blueprints are in error. Reinforces PROD15 with the recovery-completeness angle.
- [DEPLOY4] **NEW** **L2** `apps/api/Dockerfile` — No build-time verification that `dist/server.js` exists or is valid after `pnpm build`. Reinforces CI5 with the artifact-verification angle.
- [DEPLOY5] **NEW** **L3** `apps/api/Dockerfile` — Migrations not run before server start. Schema mismatch causes crashes. Reinforces DEP9.
- [DEPLOY6] **NEW** **L2** `apps/api/src/server.ts:95-103` — Graceful shutdown incomplete: no timeout on ongoing requests, feed unsubscribers not awaited, blueprint state not flushed. Reinforces A29/PROD7 with the specific missing steps.
- [DEPLOY7] **NEW** **L2** `.github/workflows/ci.yml` — No deployment rollback procedure documented or automated. Reinforces PROD8.
- [DEPLOY8] **NEW** **L3** `apps/api/fly.toml` — No resource autoscaling or monitoring alerts. Hard limits `shared-cpu-1x`, `512mb`. No alert on memory pressure or OOM.
- [DEPLOY9] **NEW** **L2** `apps/api/src/handlers/health-handlers.ts` — Health response doesn't include version/build info (git hash, build timestamp, deployment ID). Can't correlate health checks to deployments.
- [DEPLOY10] **NEW** **L3** No staging environment. Production is the canary.
- [DEPLOY11] **NEW** **L3** No HEALTHCHECK directive in Dockerfile. Fly.io won't auto-detect crashed containers.
- [DEPLOY12] **NEW** **L3** No pre-drain wait in rolling deploy. Requests lost during blue-green transition.

---

## React Flow Edges (EDGE) — Round 26

Scope: edge creation, deletion, type handling, canvas interactions. New category.

- [EDGE1] **NEW** **L2** `apps/web/src/components/blueprint-studio/studio.tsx:539-541` — Self-loop prevention only checks `source === target`, doesn't prevent circular chains via phantom nodes.
- [EDGE2] **NEW** **L2** `apps/web/src/components/blueprint-studio/studio.tsx:542-552` — All new edges default to `type: 'pulse'` with `kind: 'trigger'`. Edge type determined at creation, not user choice. Must double-click to switch.
- [EDGE3] **NEW** **L2** `apps/web/src/components/blueprint-studio/studio.tsx:539-578` — `onConnect` has no validation of handle type or node compatibility beyond self-loop check. Users can connect incompatible nodes. Reinforces LIB31 with the specific `onConnect` gap.
- [EDGE4] **NEW** **L2** `apps/web/src/components/blueprint-studio/studio.tsx:595-602` — Edge kind derivation has unclear fallback chain: `data.kind` -> `edge.type === 'value'` -> hardcoded `'trigger'`. If `data.kind` is undefined, mode appears inconsistent.
- [EDGE5] **NEW** **L2** `apps/web/src/components/blueprint-studio/studio.tsx:645-653` — No multi-edge prevention between same source/target nodes. Unlimited parallel edges cause visual clutter.
- [EDGE6] **NEW** **L2** `apps/web/src/components/blueprint-studio/studio.tsx:680-763` — `addNodeByType` doesn't validate position bounds. Nodes placed far outside visible canvas are hard to find. Reinforces LIB32 with the position-bounds angle.
- [EDGE7] **NEW** **L2** `apps/web/src/components/blueprint-studio/studio.tsx:946-954` — `onPaneClick` doesn't prevent clearing selection during context menu close. `skipNextPaneClickRef` not set in context menu open/close.
- [EDGE8] **NEW** **L3** `apps/web/src/components/blueprint-studio/studio.tsx:494-535` — Edge deletion with no confirmation on critical edges. Accidentally pressing Delete breaks blueprint without warning.
- [EDGE9] **NEW** **L3** `apps/web/src/components/edges/pulse-edge.tsx:149-161` — LUT rebuild debounce doesn't prevent multiple rebuilds during rapid drag. Animation stutter during edge path updates.
- [EDGE10] **NEW** **L3** `apps/web/src/components/edges/pulse-edge.tsx:173-209` — Pulse animation starts at `opacity: 0`. Brief flicker at edge creation before animation starts.

---

## Onboarding Flow Deep (ONBOARD) — Round 26

Scope: full onboarding flow race conditions, lock handling, credential lifecycle. Extends existing S/A/PRIVY blocks with onboarding-specific deep findings. Cross-deduped against S18, D21, PRIVY4/7/8, CHAIN4, A4.

- [ONBOARD1] **NEW** **L2** `apps/api/src/auth/onboarding.ts:268-274` — Duplicate proxy wallet deployment not prevented. If `deployProxyWallet()` succeeds but DB update fails, next call skips deployment. User has 2+ proxy wallets on-chain, only one tracked.
- [ONBOARD2] **NEW** **L2** `apps/api/src/auth/onboarding.ts:52-62` — No check that approvals actually succeeded. Batch tx submitted to relayer but success not verified. If only 5 of 7 approvals execute (contract paused), user silently partially approved. Reinforces CHAIN2 with the verification angle.
- [ONBOARD3] **NEW** **L1** `apps/api/src/auth/onboarding.ts:138-204` — No timeout on CREATE before falling back to DERIVE. If `POST /auth/api-key` hangs for >15s, AbortSignal kicks in, then immediately tries DERIVE which may also timeout. No backoff or retry count. **VERIFIED**: agent claimed L1 but this is already partially tracked as POLY10/POLY11 (nonce + concurrent create race). The timeout-without-backoff is new but downgraded to **L2** since the credentials will eventually be derived on retry.
- [ONBOARD4] **NEW** **L2** `apps/api/src/auth/onboarding.ts:184-203` — No validation of returned credentials. Response parsing assumes `{ apiKey, secret, passphrase }` but doesn't validate fields are present or non-empty.
- [ONBOARD5] **NEW** **L2** `apps/api/src/auth/onboarding.ts:268-281` — Proxy wallet and credentials set in separate transactions. If DB connection drops after setting proxy wallet but before credentials, user has address but no API credentials. Reinforces D21.
- [ONBOARD6] **NEW** **L2** `apps/api/src/auth/usdc-swap.ts:108-112` — Zero balance treated as success. `balances.nativeRaw.isZero()` returns `{ success: true, amountSwapped: '0' }`. Race condition with deposit detection.
- [ONBOARD7] **NEW** **L2** `apps/api/src/auth/usdc-swap.ts:146-148` — Relayer response unpacking optimistic. `response.wait()` returns `result` but structure not validated. If relayer returns `{ transactionHash: null }` but claims success, accepted as valid.
- [ONBOARD8] **NEW** **L2** `apps/api/src/auth/usdc-swap.ts:43` — `Promise.all()` for parallel balance fetches rejects if either fails. If native USDC fetch fails but bridged succeeds, user gets "failed" and must retry. No partial state.
- [ONBOARD9] **NEW** **L3** `apps/api/src/auth/onboarding.ts:303-318` — Onboarding error messages leak internal details. Error stored as-is from exceptions (e.g., "CLOB API key derivation failed: 429 - Rate limited"). User sees raw Polymarket response. Reinforces S2.
- [ONBOARD10] **NEW** **L2** `apps/api/src/engine/swap-collector.ts:14-58` — Swap collector does NOT retry failed swaps. If `swapUsdcToUsdcE()` throws, error logged but not retried. Next run (15 min later) tries again, but if it fails twice, USDC sits unswapped.
- [ONBOARD11] **NEW** **L2** `apps/api/src/engine/snapshot-collector.ts:77-84` — Skips snapshot if EITHER fetch fails but doesn't distinguish causes. RPC error vs invalid API credentials treated same. Reinforces ERRPROP10.
- [ONBOARD12] **NEW** **L2** `apps/api/src/engine/deposit-sync.ts:235-268` — Deposit sync errors swallowed. If Alchemy API down for an hour, no deposits synced and user doesn't know.
- [ONBOARD13] **NEW** **L2** `apps/api/src/config/env.ts:24-26` — Privy credentials required but no validation they're correct. Wrong `PRIVY_APP_ID` discovered at first `signTypedDataWithPrivy()` call, not at startup. Reinforces PRIVY1.
- [ONBOARD14] **NEW** **L3** `apps/api/src/config/env.ts:34` — `CREDENTIALS_ENCRYPTION_KEY` format (64 hex chars) not validated at startup. Reinforces CONFIG7.

---

## Spec.md Compliance Drift (SPECDRIFT) — Round 26

Extending existing SPEC block with round-26 compliance findings.

- [SPECDRIFT1] **NEW** **L2** `apps/api/src/server.ts:1-77` vs `spec.md` section 4 — Architecture uses Effect-TS `@effect/platform` with `HttpApiBuilder`, not plain Express/Hono. Spec says "Express 5 (or Hono)." Significant departure. Reinforces SPEC10 with the specific framework framing.
- [SPECDRIFT2] **NEW** **L2** `apps/api/src/engine/runtime.ts:115,120` vs `spec.md` section 7 — Signal engine refactored into Orchestrator/FeedBridge/PostgresStateStore pattern. Spec describes `SignalEngine` class with `start`, `stop`, `pushEvent`, `getNodeStates`. Different abstraction, functionally equivalent but API differs.
- [SPECDRIFT3] **NEW** **L3** `apps/web/src/components/blueprint-studio/studio.tsx` vs `spec.md` section 4 — Spec: "No file over 300 lines." Studio.tsx needs review for size compliance.
- [SPECDRIFT4] **NEW** **L3** `apps/api/src/auth/privy-signer.ts:1-500+` vs `spec.md` section 4 — Privy-signer likely exceeds 300-line limit. Spec violation.

---

## Financial Correctness (FIN extended) — Round 26

Extending existing FIN block with portfolio analytics deep dive findings. Cross-deduped against FIN1-23.

- [FIN24] **NEW** **L2** `apps/api/src/handlers/portfolio-analytics.ts:348` — `computeTradeStats` queries with `.orderBy(desc(orderIntents.executedAt))` but `normalizeFilledExecutions` re-sorts ASC at line 124. **VERIFIED**: data correctness preserved by re-sort, but wasted DB sort + fragile pattern if normalizer is ever bypassed. Agent claimed L1; downgraded to L2.
- [FIN25] **NEW** **L3** [PRUNED-DOWNGRADED from L2] `apps/web/src/lib/backtest-engine.ts:197-216` — Sharpe ratio formula omits risk-free rate. `sharpeRatio = (mean / std) * sqrt(252)`. Standard formula is `(mean - rf) / std`. Inflates Sharpe by rf (currently ~4%).
- [FIN26] **NEW** **L4** [PRUNED-DOWNGRADED from L2] `apps/web/src/lib/backtest-engine.ts:205-208` — Daily return calculation vulnerable to zero/negative equity. `(dailyValues[i] - prev) / prev` when prev near zero inflates returns. Should skip/warn when `prev <= 0`.
- [FIN27] **NEW** **L4** [PRUNED-DOWNGRADED from L2] `apps/web/src/lib/backtest-engine.ts:210-216` — Sharpe uses sample variance `(n-1)` but gaps in price data mean `dailyReturns` is sparse. Sharpe penalized for missing data.
- [FIN28] **NEW** **L4** [PRUNED-DOWNGRADED from L2] `apps/web/src/lib/backtest-engine.ts:185-195` — Max drawdown assumes only positive equity. If equity turns negative, `peak - current` overstates drawdown beyond 100%. Should cap at 100% or handle liquidation.
- [FIN29] **NEW** **L2** `apps/api/src/executor/polymarket-data-client.ts:248` — Position value fallback uses `currentPrice` not mark price. `value = size * currentPrice`. If stale, both value and unrealizedPnl drift independently. Reinforces FIN8.
- [FIN30] **NEW** **L2** `apps/api/src/handlers/portfolio-analytics.ts:136-142` — No cross-position netting. FIFO implemented per-token. Long 100 YES and short 50 YES tracked separately. P&L doesn't reflect true hedged positions.
- [FIN31] **NEW** **L3** `apps/api/src/handlers/portfolio-analytics.ts:97` — Trade count = # of pnl entries, conflates orders and fills. Partial fills stored as 2 rows = 2 trades. Semantics unclear.

---

## Frontend State Layer (STATE extended) — Round 26

Extending existing STATE block with Zustand/React state findings. Cross-deduped against STATE1-8, F4, F15, F20, F23, CACHE10/13.

- [STATE9] **NEW** **L3** `apps/web/src/routes/__root.tsx:48-51` — QueryClient globally instantiated with 30s staleTime and 1 retry. No per-feature cache configuration. All queries share same defaults.
- [STATE10] **NEW** **L3** `apps/web/src/lib/cached-fetch.ts:1-72` — Global QueryClient ref `let _qc`. If never set before first use, throws. No nullish guards. Will break in SSR. Reinforces H40.
- [STATE11] **NEW** **L3** `apps/web/src/contexts/blueprints-context.tsx:45-179` — `renameTimersRef` timers never cleared on unmount. Memory leak if component unmounts mid-rename.
- [STATE12] **NEW** **L2** `apps/web/src/contexts/blueprints-context.tsx:70-76` — `onError` removes blueprint from cache on error but doesn't restore on retry. If mutation retries and succeeds, optimistic removal was wasted work.
- [STATE13] **NEW** **L2** `apps/web/src/contexts/blueprints-context.tsx:115-146` — `create()` optimistically adds blueprint with client-generated UUID. If backend rejects ID format or dupes, cache out of sync. Reinforces CACHE23.
- [STATE14] **NEW** **L2** `apps/web/src/lib/effect-query.ts:46-69` — `run()` calls `runtime.runPromiseExit()` with abort signal. If signal aborts mid-flight, no cleanup of Effect resources (timers, refs). May leak.
- [STATE15] **NEW** **L3** `apps/web/src/lib/api-client.ts:16-38` — Token getter stored as module-level ref. If `getToken()` called before setter runs, returns null silently. Could send unauthorized requests. Reinforces F15.
- [STATE16] **NEW** **L2** `apps/web/src/hooks/use-onboarding.ts:42-50` — `ranRef` prevents re-running onboarding but never reset on logout. New user after re-login skips onboarding check.
- [STATE17] **NEW** **L2** `apps/web/src/components/deploy/use-blueprint-stream.ts:77-100` — `scheduleTerminal()` recursive timeout re-schedules itself. If `MAX_TERMINAL_WAIT_MS` (10s) expires, `onTerminal` fires even if orders still pending.
- [STATE18] **NEW** **L2** `apps/web/src/components/deploy/deploy-panel.tsx:86-95` — Stop request timeout hardcoded to 10s. If backend slow, user sees "timed out" but blueprint continues. Fallback 1.5s retry may not converge.
- [STATE19] **NEW** **L2** `apps/web/src/components/deploy/deploy-panel.tsx:149-174` — `handleFinished()` depends on `onStatusChange` in deps array (prop from parent). New callback reference on parent re-render creates stale closure risk.
- [STATE20] **NEW** **L2** `apps/web/src/routes/_app.tsx:29-49` — `colorOverrides` state stored in useState but source-of-truth is localStorage. No storage event listener for external mutations.
- [STATE21] **NEW** **L2** `apps/web/src/routes/_app.tsx:65-69` — `editingName`/`nameValue` synced with query cache via `setQueryData`. Background refetch doesn't update local state. Stale.

---

## Debug Artifacts / Cleanup (CLEANUP) — Round 26

Scope: type casts, empty catch blocks, console usage outside logger. New category.

- [CLEANUP1] **NEW** **L4** `apps/api/src/handlers/auth-handlers.ts:49` — `return status as unknown` unsafe type cast. Should type properly instead of casting to unknown. Reinforces H4.
- [CLEANUP2] **NEW** **L3** `apps/api/src/executor/risk-engine.ts:57` — `(created as unknown as RulesRow)` double type assertion. Masks type errors. Reinforces D24.
- [CLEANUP3] **NEW** **L3** `apps/api/src/executor/risk-engine.ts:164` — `(fills as FilledOrderRow[])` type assertion without validation. Could mask data shape issues. Reinforces D24.
- [CLEANUP4] **NEW** **L4** `apps/api/src/feeds/market-feed.ts:95`, `crypto-feed.ts:88` — Empty `catch { }` for malformed WebSocket messages. Intentional error suppression but should log at debug level.
- [CLEANUP5] **NEW** **L4** `apps/api/src/executor/order-execution-attempts.ts:26-29` — Retry loop with 3 attempts for unique constraint. May be over-engineered but intentional for race condition handling. Reinforces H53.

---

## Dependency / Email (DEPS extended) — Round 26

Extending existing DEPS block with Resend/email integration findings.

- [DEPS8] **NEW** **L2** `apps/api/src/db/schema.ts:11` — Email field in users table is nullable and never validated. Email stored but not required, no validation rules, no usage beyond Privy auth storage. Reinforces GDPR11.
- [DEPS9] **NEW** **L2** `apps/api/src/handlers/auth-handlers.ts:34` — Email from Privy stored without format validation or verification flow. Invalid/fake emails could be stored. Distinct from GDPR11 (which is minimization).
- [DEPS10] **NEW** **L2** `apps/api/src/auth/onboarding.ts:225-319` — Onboarding flow does NOT send welcome/confirmation email. No email notification of account setup success. No email sending capability exists in codebase despite email being collected.

---

## Dependency Versions & Cleanup (DEPVER) — Manual audit

Scope: outdated dependencies, dead dependencies, version drift across workspace packages. Based on manual `package.json` audit + npm latest version check (2026-04-13).

### Dead dependencies — remove immediately

- [DEPVER1] **NEW** **L3** `apps/web/package.json` — `dialkit@^1.1.0` declared but zero imports anywhere in codebase. Dead dependency.
- [DEPVER2] **NEW** **L3** `apps/web/package.json` — `nitro@3.0.260311-beta` declared but zero imports. Beta framework never wired up.
- [DEPVER3] **NEW** **L3** `apps/web/package.json` — `buffer@^6.0.3` declared but zero imports. Likely remnant of removed polyfill usage.
- [DEPVER4] **NEW** **L3** `apps/api/package.json` — `@effect/platform-browser@^0.76.0` declared but zero imports. API is Node-only; browser platform package has no business here.
- [DEPVER5] **NEW** **L3** `apps/api/package.json` — `postgres@^3.4.0` declared but zero imports. API uses `pg` (node-postgres) via Drizzle. Duplicate driver never used.
- [DEPVER6] **NEW** **L3** `apps/api/package.json` — `dotenv@^17.3.1` declared but zero imports in `src/`. Likely superseded by `@t3-oss/env-core`.

### Root workspace deps that should be workspace-only

- [DEPVER7] **NEW** **L4** `package.json` (root) — `zustand@^5.0.12` in root dependencies but only used in `apps/web`. Remove from root.
- [DEPVER8] **NEW** **L4** `package.json` (root) — `effect@^3.21.0` and `@effect/platform@^0.96.0` in root dependencies but already declared in `apps/api` and `packages/shared`. Remove from root.

### Significantly outdated — needs upgrade session

- [DEPVER9] **NEW** **L3** [PRUNED-DOWNGRADED from L2] `apps/web/package.json` — `vite@^7.0.0` installed, latest is **8.0.8** (1 major behind). Breaking config changes likely. Needs dedicated upgrade session.
- [DEPVER10] **NEW** **L3** [PRUNED-DOWNGRADED from L2] `apps/web/package.json` — `@tanstack/react-router@^1.100.0` installed, latest is **1.168.13** (68 minor versions behind). Loader API, route types, search param validation may have changed significantly. `@tanstack/react-start` must match.
- [DEPVER11] **NEW** **L3** [PRUNED-DOWNGRADED from L2] `apps/api/package.json` — `drizzle-orm@^0.38.0` installed, latest is **0.45.2** (7 minor on pre-1.0). New query builders, relation API improvements, migration tooling. Bot has `^0.39.3` — also behind and drifted from API.
- [DEPVER12] **NEW** **L3** [PRUNED-DOWNGRADED from L2] `apps/api/package.json` — `@privy-io/node@^0.11.0` installed, latest is **0.14.0** (3 minor on pre-1.0). May include the `authorizationKey` SDK helpers that would replace the hand-rolled signing in `privy-signer.ts` (cf. PRIVY2).
- [DEPVER13] **NEW** **L3** `apps/web/package.json` — `@xyflow/react@^12.4.0` installed, latest is **12.10.2** (6 minor behind). May include `useNodesState`/`useEdgesState` improvements and `NodeToolbar` features recommended in LIB block.
- [DEPVER14] **NEW** **L4** `apps/api/package.json` — `ethers@^5` installed, latest stable is **v6.x** (1 major behind, 2+ years). Locked to v5 because `@polymarket/clob-client` depends on it. Not actionable without Polymarket SDK upgrade.

### Cross-workspace version drift

- [DEPVER15] **NEW** **L2** `apps/api` vs `apps/bot` — `drizzle-orm` ^0.38.0 vs ^0.39.3. Same DB, different ORM versions. Consolidate to latest.
- [DEPVER16] **NEW** **L2** `apps/api` vs `apps/bot` — `pg` ^8.20.0 vs ^8.14.1. Same DB driver, 6 minor versions apart. Consolidate.
- [DEPVER17] **NEW** **L2** `apps/api` vs `apps/bot` — `vitest` ^2.1.0 vs ^3.1.1. **Major version drift** on test runner. Bot on v3, everyone else on v2.
- [DEPVER18] **NEW** **L3** `apps/api` vs `apps/bot` — `@t3-oss/env-core` ^0.13.11 vs ^0.12.0. Different validation behavior possible.
- [DEPVER19] **NEW** **L3** `apps/api` vs `apps/bot` — `zod` ^3.23.0 vs ^3.24.2. Minor drift.
- [DEPVER20] **NEW** **L3** `apps/api` vs `apps/bot` — `dotenv` ^17.3.1 vs ^16.4.7. Major version drift (both unused — see DEPVER6).

### Hono misconception correction

- ~~[DEPVER21] **NEW** **L4** Tracker `HONO` block (9 entries) — Review agents assumed `apps/api` uses Hono. **Verified wrong**: `apps/api` uses pure `@effect/platform` with `HttpApiBuilder` + `NodeHttpServer`. No Hono dependency exists in `apps/api/package.json`. Hono is only in `apps/bot`. The HONO block findings are real but should be reframed as Effect `HttpMiddleware` issues, not Hono-specific. The entries remain valid as middleware/security-header concerns. [PRUNED-REMOVED]~~

---

## Telegram Mini App (TG) — Round 27

Scope: `apps/web/src/routes/tg/`, `apps/web/src/components/tg/`, `apps/web/src/hooks/use-telegram.ts`. Product surface never previously reviewed. Distinct from existing F/ERR (general frontend) — this is the TG-embedded surface.

- [TG1] **NEW** **L2** `apps/web/src/components/tg/tg-login.tsx:1,11` — `useLoginWithTelegram` from Privy but no server-side validation of Telegram's `initData`. Per Telegram docs, initData MUST be validated server-side to prevent spoofing. If Privy doesn't validate it, auth can be forged.
- [TG2] **NEW** **L2** `apps/web/src/routes/tg/blueprints.tsx:30-40` — `toggleMutation` (deploy/stop) has no error handling. If deploy/stop fails, user sees no error message. Mutation silently fails and `onSettled` invalidates queries, masking the failure.
- [TG3] **NEW** **L2** `apps/web/src/routes/tg/blueprint.$id.tsx:25-40` — `toggleMutation` checks `if (!bp)` but no error boundary or callback. If blueprint deleted while viewing, mutation silently fails.
- [TG4] **NEW** **L2** `apps/web/src/routes/tg/settings.tsx:36-47` — `saveRules` mutation error handling only sets message to 'Error' without details. No retry button. If save fails due to validation, user can't see why.
- [TG5] **NEW** **L2** `apps/web/src/routes/tg/settings.tsx:162-180` — Risk rules editable in TG with no validation on min/max values. User can set `maxOrderSize` to negative or zero. No frontend constraints.
- [TG6] **NEW** **L2** `apps/web/src/hooks/queries/use-risk-rules.ts:20` — `useUpdateRiskRules` mutation has no error handler. If update fails, `onSettled` still invalidates cache, causing stale data UI.
- [TG7] **NEW** **L2** `apps/web/src/routes/tg/blueprint.$id.tsx:89` — ReactFlow configured `nodesDraggable={false}` and `nodesConnectable={false}` (view-only) but no indication this is read-only. Confuses users expecting to edit.
- [TG8] **NEW** **L3** `apps/web/src/routes/tg.tsx:15-20` — Token getter set from Privy without validating Privy authentication actually happened. If Privy session expires in TG mini app, JWT could become stale. No re-auth flow.
- [TG9] **NEW** **L3** `apps/web/src/routes/tg.tsx:24-30` — Back button navigation hardcodes `/tg/dashboard` without checking if user is on a child page. Loses context on navigation.
- [TG10] **NEW** **L3** `apps/web/src/routes/tg/dashboard.tsx:13` — `usePortfolio()` marked `@deprecated` but still used in TG mini app. Pulls same data as web app with no indication if intentional.
- [TG11] **NEW** **L3** `apps/web/src/routes/tg/blueprints.tsx:50-105` — Empty state says "No blueprints yet" even if query failed. Doesn't distinguish loading/error/empty. Reinforces UX17.
- [TG12] **NEW** **L3** `apps/web/src/routes/tg/settings.tsx:21-26` — `useProfile()` and `useRiskRules()` queries have no error handling. No error message, just empty state.
- [TG13] **NEW** **L3** `apps/web/src/hooks/use-telegram.ts:7-15` — `tryInit()` silently catches errors in `init()`. If Telegram SDK fails to initialize, app continues but `isTelegram` is set incorrectly.
- [TG14] **NEW** **L3** `apps/web/src/routes/tg/settings.tsx:32-34` — Local form state syncs by checking `if (rules && !localRules)` every render. If rules are `null`, re-syncs infinitely.
- [TG15] **NEW** **L3** `apps/web/src/routes/tg/settings.tsx:55-67` — Profile shows `profile?.email ?? user?.email?.address ?? '—'` but these could be different users if Privy session was swapped.
- [TG16] **NEW** **L3** `apps/web/src/routes/tg/dashboard.tsx:13` — Portfolio data shows `runningBlueprints ?? '—'` but if API fails shows dash instead of "Error loading".
- [TG17] **NEW** **L4** `apps/web/src/routes/tg.tsx:44-46` — Safe area insets applied only to top padding, not bottom. Content scrolls behind BottomTabs.
- [TG18] **NEW** **L4** `apps/web/src/routes/tg/blueprint.$id.tsx:51` — Blueprint visual cast as `{ nodes?, edges? }` without validation. Malformed visual crashes ReactFlow silently.
- [TG19] **NEW** **L4** `apps/web/src/hooks/use-telegram.ts:39-46` — Back button callback catches errors silently with empty catch block. Could lead to orphaned event listeners.
- [TG20] **NEW** **L4** `apps/web/src/components/tg/tg-login.tsx:104` — OTP input `autoFocus` doesn't guarantee virtual keyboard opens on mobile. User must manually tap input.

---

## Backtest UX Surface (BACKTEST) — Round 27

Scope: backtest configuration, results presentation, error UX, deploy flow. Distinct from `FIN` (calculation correctness) and `A1`/`A2` (runtime duplication) — this is the user-facing product surface.

- [BACKTEST1] **NEW** **L2** `apps/web/src/components/backtest/backtest-panel.tsx:110-147` — Capital input uses `inputMode="decimal"` and `type="text"`, doesn't prevent non-numeric input. User entering "1000.50.50" or "1e5" silently coerced.
- [BACKTEST2] **NEW** **L2** `apps/web/src/components/backtest/backtest-panel.tsx:86-100` — Date bounds UI is informational-only. Selecting dates outside available data produces empty backtest results with no warning. User sees "Trades: 0" with no root cause.
- [BACKTEST3] **NEW** **L2** `apps/web/src/components/backtest/backtest-panel.tsx:168-202` — Results show only 6 metrics with no visualization of trade frequency, P&L distribution, or volatility breakdown. Users can't assess consistency or tail risk.
- [BACKTEST4] **NEW** **L2** `apps/web/src/components/backtest/backtest-panel.tsx:233-300` — Equity curve SVG uses min-max normalization that visually exaggerates small gains/losses. A 5% gain looks dramatic. Reinforces UX9 (cryptic feedback).
- [BACKTEST5] **NEW** **L2** `apps/web/src/components/backtest/backtest-panel.tsx:60-76` — Generic error message for all failures ("Backtest failed"). If issue is "no output nodes" or "invalid date range," user doesn't know. Reinforces ERR (error UX).
- [BACKTEST6] **NEW** **L2** `apps/api/src/handlers/backtest-handlers.ts:184-194` — Fetching price history for many tokens with `Promise.all()` without concurrency control. 20 markets = 20 simultaneous CLOB API calls. Rate limiting risk.
- [BACKTEST7] **NEW** **L3** `apps/web/src/components/backtest/backtest-panel.tsx:150` — Backtest button disabled when dates missing but not when capital is invalid. User can run with blank/malformed capital.
- [BACKTEST8] **NEW** **L3** `apps/web/src/components/backtest/backtest-panel.tsx:107-130` — Date picker min/max constraints don't prevent start > end. User can set invalid range until manually corrected.
- [BACKTEST9] **NEW** **L3** `apps/web/src/components/backtest/backtest-panel.tsx:174-198` — Win Rate displayed without distinguishing buy vs. sell success rates. Misinterpretation of strategy edge.
- [BACKTEST10] **NEW** **L3** `apps/web/src/components/backtest/backtest-panel.tsx` — No direct "Deploy this configuration" button after backtest runs. Users must manually navigate to deploy. Reinforces PLATFORM15.
- [BACKTEST11] **NEW** **L3** `apps/api/src/handlers/backtest-handlers.ts:212-219` — Deploy validation does not reference backtest results. User can deploy a blueprint that backtested with -100% returns. No guard rail.
- [BACKTEST12] **NEW** **L3** `apps/web/src/components/backtest/backtest-panel.tsx:60-76` — No progress indicator for long backtests. Button shows "Running..." but nothing else. User doesn't know if hung.
- [BACKTEST13] **NEW** **L3** `apps/api/src/handlers/backtest-handlers.ts:186-197` — If CLOB API returns 404 or timeout for price history, returns empty array. Backtest runs with no data and silently produces zero trades.
- [BACKTEST14] **NEW** **L3** `apps/web/src/components/backtest/backtest-panel.tsx:42-49` — Date bounds fetch swallows errors silently with `.catch(() => {})`. Users see "Loading..." indefinitely.
- [BACKTEST15] **NEW** **L3** `apps/web/src/components/backtest/backtest-panel.tsx:199-200` — Empty trades or equity curve not handled gracefully. If `equityCurve.length === 1`, no visible chart. No explanation.
- [BACKTEST16] **NEW** **L4** `apps/web/src/components/backtest/backtest-panel.tsx:80-84` — No disclaimer about fees or slippage. UI says "Simulate against historical data" but never mentions Polymarket fees (~2%). Reinforces FIN3.
- [BACKTEST17] **NEW** **L4** `apps/web/src/components/backtest/backtest-panel.tsx` — No ability to save or compare backtest results. Previous results lost on re-run. No side-by-side comparison.
- [BACKTEST18] **NEW** **L4** `apps/web/src/components/backtest/backtest-panel.tsx:81-84` — No "past performance != future results" disclaimer. Legal/regulatory risk.

---

## AI Chat Agent Tools (AGENT) — Round 27

Scope: AI agent tool safety, confirmation gates, cost control, error UX. Distinct from `AISDK` (SDK idiom adherence) — this is the product-safety surface.

- [AGENT1] **NEW** **L2** `.worktrees/ai-chat-agent/apps/api/src/handlers/chat-mcp.ts:401-484` — No confirmation dialogs or approval gates for blueprint mutations. Agent can call `add_node`, `configure_node`, `delete_node`, `build_blueprint`, `connect_nodes` without user intervention. Reinforces AISDK8 with the specific tool-list detail.
- [AGENT2] **NEW** **L2** `.worktrees/ai-chat-agent/apps/api/src/handlers/chat-stream.ts:20` — Daily token budget is 500k per user, no per-session limit. User can burn entire budget in one request. No warning threshold.
- [AGENT3] **NEW** **L2** `.worktrees/ai-chat-agent/apps/api/src/handlers/chat-stream.ts:91-108` — Token budget enforced on response finish, NOT on request start. Agent runs full inference then budget checked post-hoc. Tokens already spent.
- [AGENT4] **NEW** **L2** `.worktrees/ai-chat-agent/apps/api/src/handlers/chat-stream.ts:95-109` — Budget check queries database but race condition: two concurrent requests can both pass the check and exceed budget. No atomic conditional.
- [AGENT5] **NEW** **L2** `.worktrees/ai-chat-agent/apps/api/src/handlers/chat-sessions.ts:19` — `MAX_MESSAGES_SIZE = 512_000` bytes but no per-message size limit. User can craft a single 512KB message.
- [AGENT6] **NEW** **L2** `.worktrees/ai-chat-agent/apps/api/src/handlers/chat-system-prompt.ts:102-209` — System prompt forbids apologies and encourages directness but no explicit safety disclaimers about irreversible blueprint modifications.
- [AGENT7] **NEW** **L2** `.worktrees/ai-chat-agent/apps/api/src/handlers/chat-mcp.ts:271-309` — MCP client timeouts at 10s. If timeout occurs, agent continues without tools and no user-facing message says "tools unavailable".
- [AGENT8] **NEW** **L2** `.worktrees/ai-chat-agent/apps/api/src/handlers/chat-stream.ts:128-131` — Message conversion from UI to model format can fail silently if payload malformed. No validation schema on input.
- [AGENT9] **NEW** **L2** `.worktrees/ai-chat-agent/apps/api/src/handlers/chat-followups.ts:92-104` — Follow-up suggestions fall back to hardcoded defaults if LLM fails. No indication to user that suggestions are placeholders.
- [AGENT10] **NEW** **L2** `.worktrees/ai-chat-agent/apps/api/src/handlers/chat-sessions.ts:117-132` — Malformed messages silently dropped on session load without user notice. Message loss invisible.
- [AGENT11] **NEW** **L3** `.worktrees/ai-chat-agent/apps/api/src/handlers/chat-stream.ts:137-186` — 15-step loop limit could allow 15 complex MCP tool invocations. No per-step cost checkpoint or warning at step 10+.
- [AGENT12] **NEW** **L3** `.worktrees/ai-chat-agent/apps/api/src/handlers/chat-sessions.ts:34-90` — `listSessions` has no offset. Pagination not supported.
- [AGENT13] **NEW** **L3** `.worktrees/ai-chat-agent/apps/api/src/handlers/chat-stream.ts:238-242` — Catch-all error handler returns generic 500 error. No structured error codes for timeout vs token budget vs connection.
- [AGENT14] **NEW** **L3** `.worktrees/ai-chat-agent/apps/api/src/handlers/chat-state-tracker.ts:31-153` — Blueprint state tracker reconstructs mutations from tool outputs without validating referential integrity. Orphaned node IDs or broken edges accepted silently.

---

## Funding/Wallet UX (WALLET) — Round 27

Scope: deposit/withdrawal UX, balance display, swap visibility, transaction history. Distinct from `FUND` (deposit/withdrawal code correctness) — this is the user-facing money experience.

- [WALLET1] **NEW** **L2** `apps/web/src/routes/_app/settings.tsx:100-111` — FundingSection has NO withdrawal UI. Only deposit address shown. Users cannot withdraw funds. Critical product gap. Reinforces PLATFORM4 (fund wind-down).
- [WALLET2] **NEW** **L2** `apps/api/src/engine/deposit-sync.ts:87-118` — Deposit sync can lag up to 1.5 hours due to 1-hour stale threshold + 8min block estimation. Deposited funds may not appear. No "Pending deposits" indicator. Reinforces FUND4.
- [WALLET3] **NEW** **L2** `apps/web/src/components/portfolio/balance-cards.tsx:61-69` — No indication of "refreshing" vs "loading for first time". Confusing if balance changes while loading.
- [WALLET4] **NEW** **L2** `apps/web/src/components/portfolio/balance-cards.tsx` — Balance cards don't show "available to trade" separately from "in positions". User doesn't know how much capital is free. Reinforces UX15.
- [WALLET5] **NEW** **L2** `apps/api/src/engine/deposit-sync.ts:235-268` — Deposit sync runs every 1 hour. User has no visibility into sync failures. If sync fails, deposited USDC never appears with no error message. Reinforces FUND4.
- [WALLET6] **NEW** **L2** `apps/web/src/components/funding/funding-panel.tsx:98-100` — Swap success message uses green text only (no icon). Easily missed or dismissed.
- [WALLET7] **NEW** **L2** `apps/web/src/components/funding/funding-panel.tsx:10` — No visual indicator that wallet is ready. New users may deposit before onboarding completes.
- [WALLET8] **NEW** **L2** `apps/web/src/components/funding/funding-panel.tsx:55` — No mention of custody model or safety. New users may not trust proxy wallet concept. Reinforces UX7.
- [WALLET9] **NEW** **L2** `apps/web/src/components/portfolio/balance-cards.tsx:64-68` — Format uses `$num.toFixed(2)` for small amounts. Dust balances (<$0.01) display as $0.00. User assumes empty.
- [WALLET10] **NEW** **L3** `apps/web/src/components/funding/funding-panel.tsx` — No QR code for deposit address. Mobile users can't easily share address with exchange.
- [WALLET11] **NEW** **L3** `apps/web/src/routes/_app/settings.tsx:381-447` — Activity log exists but NO deposit/withdrawal history tab. Data exists via `cashFlows` endpoint but Settings page doesn't consume it.
- [WALLET12] **NEW** **L3** `apps/web/src/components/funding/funding-panel.tsx:69-72` — USDC/USDC.e explanation uses technical language "Native USDC is automatically swapped to USDC.e". Non-technical users confused.
- [WALLET13] **NEW** **L3** `apps/api/src/auth/usdc-swap.ts:128` — Swap uses 1% slippage tolerance. User cannot see or configure this. Reinforces FIN19.
- [WALLET14] **NEW** **L3** `apps/api/src/auth/usdc-swap.ts:80-95` — Swap lock prevents concurrent swaps (5min timeout) but user sees "Swap already in progress" only if they spam button. No proactive "Processing..." state.

---

## Paper Trading & Lifecycle Controls (LIFECYCLE) — Round 27

Scope: missing lifecycle features — paper trading, auto-stop, templates, clone, scheduling, expiration. All L3 product gaps unless directly causing money loss.

- [LIFECYCLE1] **NEW** **L3** `packages/shared/src/blueprints/types.ts`, `apps/api/src/db/schema.ts:30-62` — No `isSandbox` or `paperTradingEnabled` field in BlueprintDefinition or DB. Cannot flag blueprints for non-production execution. Risk of real orders from experimental blueprints.
- [LIFECYCLE2] **NEW** **L3** `packages/shared/src/blueprints/types.ts`, `apps/api/src/db/schema.ts:30-62` — No `scheduledFor` field. No scheduled deployment capability; all deploys are immediate.
- [LIFECYCLE3] **NEW** **L3** `packages/shared/src/blueprints/types.ts`, `apps/api/src/db/schema.ts:30-62` — No `expiresAt` or `maxDurationMs` field. No automatic blueprint expiration; blueprints run indefinitely until manual stop.
- [LIFECYCLE4] **NEW** **L3** `packages/shared/src/blueprints/types.ts`, `apps/api/src/db/schema.ts:30-62` — No `takeProfit` or `stopLoss` fields at blueprint level. Users must rely on node-level logic or manual intervention.
- [LIFECYCLE5] **NEW** **L3** `apps/api/src/engine/orchestrator.ts:124-140` — `processTick` has no TTL enforcement or max-duration check. Long-running blueprints consume resources indefinitely.
- [LIFECYCLE6] **NEW** **L3** `apps/api/src/engine/postgres-effect-handler.ts` — No P&L tracking or take-profit/stop-loss evaluation in effect handler. `onCompleted` and `onError` don't monitor blueprint-level P&L.
- [LIFECYCLE7] **NEW** **L3** `packages/shared/src/api/blueprint-api.ts` — No `/clone` endpoint for blueprint duplication. Users must recreate manually.
- [LIFECYCLE8] **NEW** **L3** `packages/shared/src/api/blueprint-api.ts` — No `/templates` or `/from-template` endpoint. No template library; users start from scratch each time. Reinforces PLATFORM14.
- [LIFECYCLE9] **NEW** **L3** `packages/shared/src/api/blueprint-api.ts` — No `/pause` or `/resume` endpoints. Only stop (terminal) or let it run. Reinforces PROD10.
- [LIFECYCLE10] **NEW** **L3** `apps/web/src/components/deploy/deploy-panel.tsx` — No lifecycle settings review or modification UI in running or finished phases. Reinforces UX8.
- [LIFECYCLE11] **NEW** **L3** `apps/web/src/components/deploy/pre-deploy-panel.tsx` — No UI section for scheduling deployment or enabling paper trading. No "Advanced Options" section.
- [LIFECYCLE12] **NEW** **L3** `apps/api/src/db/schema.ts:176-193` — `riskRules` table lacks blueprint-scoped rules; only global per-user limits exist. Reinforces RISK10.
- [LIFECYCLE13] **NEW** **L3** `apps/api/src/engine/interfaces.ts` — EffectHandler interface lacks lifecycle event hooks (`onMaxDurationReached`, `onTakeProfitHit`, `onStopLossHit`).
- [LIFECYCLE14] **NEW** **L3** `packages/shared/src/api/schemas.ts` — `CreateBlueprintRequest` and `UpdateBlueprintRequest` lack lifecycle configuration fields (scheduledFor, expiresAt, isSandbox, takeProfit, stopLoss).

---

## Multi-Blueprint Orchestration (MULTI) — Round 27

Scope: portfolio-level blueprint management, cross-blueprint risk, bulk operations. Most findings overlap with existing entries (E3, RISK10, PLATFORM7, UX11). Only genuinely new product-surface framings retained.

- [MULTI1] **NEW** **L2** `apps/api/src/executor/risk-engine.ts:118-175` — Daily loss limit is per-user, NOT per-blueprint. One blueprint can exhaust entire daily loss budget. Users cannot allocate risk per-strategy. Reinforces RISK10 with the product-surface framing.
- [MULTI2] **NEW** **L2** `apps/api/src/feeds/portfolio-feed.ts:61-109` — Portfolio feed polls every 60s per key. If 100 blueprints monitor portfolio, 100 async polls queued. N x DB load. Reinforces PERF6.
- [MULTI3] **NEW** **L2** `apps/api/src/handlers/blueprint-handlers.ts:215-254` — No bulk operations for portfolio. Must stop/deploy blueprints individually. No "stop all" endpoint. Reinforces UX11.
- [MULTI4] **NEW** **L3** `apps/api/src/engine/orchestrator.ts:129-140` — Two blueprints firing on same tick evaluate concurrently with non-deterministic order. No priority queue. Reinforces RACE22.
- [MULTI5] **NEW** **L3** `apps/api/src/engine/orchestrator.ts:62-67` — No max blueprint limit enforced. Can register unlimited blueprints. Reinforces PLATFORM7.
- [MULTI6] **NEW** **L3** `apps/web/src/contexts/blueprints-context.tsx:45-179` — No portfolio-wide view. No "deploy all" or "stop all" UI. Sidebar shows each blueprint independently. Reinforces UX11.

---

## Webhook Product Surface (WHOOK) — Round 27

Scope: webhook as a product feature — discovery, testing, documentation, delivery tracking. Distinct from `AUTHZ1` (security) and `H30` (raw HttpRouter) — this is the user-facing product gap.

- [WHOOK1] **NEW** **L2** `apps/api/src/handlers/webhook-receiver.ts:1-20` — Incoming webhook URLs NOT displayed to users anywhere. No UI to view, copy, or regenerate webhook URL. Users cannot discover how to use their webhook.
- [WHOOK2] **NEW** **L2** `apps/api/src/engine/webhook-dispatcher.ts:41-52` — Outgoing webhook delivery status invisible. No database table to track delivery attempts, success/failure, response codes. Users cannot see delivery history.
- [WHOOK3] **NEW** **L2** `apps/api/src/engine/webhook-dispatcher.ts:44-50` — Outgoing payload format hardcoded (`blueprintId, nodeName, output, value, timestamp`). No customization. Not documented in node spec.
- [WHOOK4] **NEW** **L2** `apps/api/src/engine/webhook-dispatcher.ts:41-52` — Outgoing requests NOT signed. Receiver cannot verify request originated from platform. No HMAC-SHA256 or signature header.
- [WHOOK5] **NEW** **L2** `apps/api/src/handlers/webhook-receiver.ts:23-34` — Incoming payload validation missing. Only extracts optional `value` field. No schema validation, no type checking. Malformed JSON silently ignored.
- [WHOOK6] **NEW** **L3** `packages/shared/src/nodes/webhook.ts:70-77` — Node help text mentions "receive HTTP signals" but provides NO example payload format, no cURL example, no integration guide.
- [WHOOK7] **NEW** **L3** `apps/api/src/handlers/webhook-receiver.ts:1-51` — No test endpoint to send sample payload. Users cannot validate webhook works without making real HTTP requests.
- [WHOOK8] **NEW** **L3** `apps/api/src/engine/orchestrator.ts:276-277` — Path collision detection missing. Multiple blueprints can share the same webhook path. Both fire on POST. No warning.
- [WHOOK9] **NEW** **L3** `apps/api/src/engine/postgres-effect-handler.ts:130-139` — Outgoing webhook fire NOT persisted to audit log. No event recorded in DB. Only in-memory EventBus (max 200, cleared on restart).
- [WHOOK10] **NEW** **L3** `apps/api/src/engine/webhook-dispatcher.ts:53-60` — Error logging limited. No distinction between network error, timeout, non-2xx response, TLS error, or malformed URL. Users cannot diagnose failures.

---

## Per-Blueprint Analytics Gaps (BPANALYTICS) — Round 27

Scope: per-blueprint performance attribution, trade stats, comparison, export. Distinct from `FIN` (calculation correctness) — this is missing analytics product surface.

- [BPANALYTICS1] **NEW** **L3** `apps/api/src/handlers/portfolio-analytics.ts:37-42` — `BlueprintRealized` only tracks `realizedPnl` and `orderCount`. Missing: `winRate`, `profitFactor`, `avgWin`, `avgLoss`, `bestTrade`, `worstTrade`.
- [BPANALYTICS2] **NEW** **L3** `apps/api/src/handlers/portfolio-analytics.ts:319` — Deleted blueprint orderIntents CASCADE-deleted (schema line 79). Historical performance data lost. Can't review past blueprint performance. Reinforces AUDIT1.
- [BPANALYTICS3] **NEW** **L3** `apps/api/src/handlers/portfolio-handlers.ts:110-114` — `todayPnl` aggregates all trades without per-blueprint breakdown. No "Blueprint A: +$50, Blueprint B: -$20" attribution.
- [BPANALYTICS4] **NEW** **L3** `apps/api/src/handlers/portfolio-analytics.ts` — No per-blueprint time-series P&L. `buildRealizedPnlHistory()` returns portfolio-wide daily P&L only. Can't see which blueprint contributed which P&L on specific days.
- [BPANALYTICS5] **NEW** **L3** missing — No blueprint comparison endpoint. Only `pnlByBlueprint` returns flat list. No comparison/delta calculation.
- [BPANALYTICS6] **NEW** **L3** `apps/api/src/handlers/portfolio-analytics.ts:56-61` — No unrealized position breakdown by blueprint. Can't see "Blueprint A has $200 unrealized, Blueprint B has -$50".
- [BPANALYTICS7] **NEW** **L3** `apps/api/src/handlers/audit-log-handlers.ts:20-26` — Audit log supports `blueprintId` filter but UI doesn't expose it. No dedicated "Blueprint Activity" view showing node fires -> orders -> filled sequence.
- [BPANALYTICS8] **NEW** **L4** missing — No export endpoint for per-blueprint P&L, trade history, or performance metrics (CSV/JSON). Reinforces PLATFORM10.
- [BPANALYTICS9] **NEW** **L4** missing — No per-blueprint drawdown or Sharpe ratio calculation. Only P&L and trade count.
- [BPANALYTICS10] **NEW** **L4** missing — No correlation/overlap analysis. No detection of "Blueprint A and B both bought same token on same day." No risk overlap metrics.

---

## Missing Node Types & System Gaps (NODES) — Round 27

Scope: missing node types users would expect from a trading automation platform. Distinct from existing `N` block (which is spec/implementation correctness of existing nodes). All L3 product gaps unless noted.

- [NODES1] **NEW** **L3** missing — No if/then/else branch node. Users must use AND/OR gates for conditional path selection, which is clunky. High usability win.
- [NODES2] **NEW** **L3** missing — No threshold crossing detector. Triggers when price crosses level in either direction, not just one-off. Requires state tracking.
- [NODES3] **NEW** **L3** missing — No percentage change over window node. "Price up 5% in 1 hour" requires two Market nodes + Math. Common user need.
- [NODES4] **NEW** **L3** missing — No limit order support. Output node only does market orders. Limit orders essential for execution quality.
- [NODES5] **NEW** **L3** missing — No stop loss node. Conditional sell if price drops X%. Users currently layer Comparisons + Output. UX pain point.
- [NODES6] **NEW** **L3** missing — No DCA (Dollar Cost Averaging) node. Recurring buy at fixed interval. Schedule + Output works but dedicated node with auto-resume state cleaner.
- [NODES7] **NEW** **L3** missing — No partial close node. Output node doesn't track positions, can't close partial. Need position awareness.
- [NODES8] **NEW** **L3** missing — No Discord notification channel. Spec references it, toolbar only implements Telegram + Browser. Incomplete. Reinforces N2.
- [NODES9] **NEW** **L3** missing — No email notification channel. SMTP integration needed.
- [NODES10] **NEW** **L3** missing — No unrealized P&L check node. Portfolio node outputs only total value. Need per-position P&L gating.
- [NODES11] **NEW** **L3** missing — No balance check node. "Only trade if balance > $5k" gating. Portfolio node would need cash balance output.
- [NODES12] **NEW** **L3** missing — No time window gate node. "Only execute between 9am-5pm EST." Requires time zone config.
- [NODES13] **NEW** **L3** missing — No day-of-week filter node. Skip weekends, avoid Fridays. Config: day bitmask, time range.
- [NODES14] **NEW** **L3** missing — No counter node. Count triggers. "Fire action after condition true 3 times." Trend confirmation use case.
- [NODES15] **NEW** **L3** `packages/shared/src/nodes/portfolio.ts` — Portfolio node outputs only total value. No individual positions, P&L, allocation. Frontend hardcodes zero. Oversimplified. Reinforces N15.
- [NODES16] **NEW** **L3** `packages/shared/src/nodes/notification.ts` — Schedule node evaluation happens server-side, not in shared spec. Testability gap. Reinforces N17.

---

## Multi-Device & State Sync (SYNC) — Round 27

Scope: cross-tab state sync, concurrent editing, SSE per-tab, auth session sync, web<->TG sync, stale data. Distinct from `RACE` (code-level races) — this is the user-facing multi-device experience.

- [SYNC1] **NEW** **L2** missing (BroadcastChannel) — No cross-tab auth token sync. Each tab maintains separate Privy session. Logout in one tab leaves others authenticated until next API call fails.
- [SYNC2] **NEW** **L2** `apps/web/src/lib/cached-fetch.ts:1-73` — React Query cache is in-memory only with 30s staleTime. On page reload or new tab, cache lost and all data refetched. No localStorage persistence.
- [SYNC3] **NEW** **L2** `apps/api/src/db/schema.ts` — blueprints table lacks optimistic locking (no version column). User A deploys in tab 1, User B edits in tab 2. Second edit silently overwrites deploy's nodeStates. Reinforces RACE12.
- [SYNC4] **NEW** **L2** `apps/api/src/handlers/blueprint-handlers.ts:108-112` — Update handler check-then-act not atomic. Between fetch and update, another request can deploy blueprint. User's edit rejected even though valid.
- [SYNC5] **NEW** **L2** `apps/api/src/engine/event-bus.ts:35-45` — Event history cleared on deploy. If SSE connection drops mid-deploy and reconnects, history empty, skipping important state transitions. Reinforces CACHE9/CACHE10.
- [SYNC6] **NEW** **L2** `apps/api/src/handlers/blueprint-stream.ts` — SSE stream has no heartbeat/keepalive. Reverse proxies may close idle connections after 60-90s. Real-time updates stop without user knowing.
- [SYNC7] **NEW** **L2** `apps/api/src/handlers/blueprint-stream.ts` — No multicast for same-blueprint subscribers. 5 tabs with same blueprint open = 5 independent publish calls from eventBus. Reinforces PERF1.
- [SYNC8] **NEW** **L2** `apps/api/src/handlers/auth-handlers.ts:23-26` — Onboarding handler detects wallet identity change and resets credentials. If user changes wallet in one tab while second tab has pending onboarding, second tab disrupted.
- [SYNC9] **NEW** **L2** `apps/api/src/handlers/blueprint-handlers.ts:253-267` — Historical intent rename `#historical:` accumulates on re-deploy. 10 deploys = 10 renamed copies of all intents. Table bloat. Reinforces O8.
- [SYNC10] **NEW** **L3** `apps/web/src/hooks/use-onboarding.ts:42` — Onboarding `ranRef.current` flag per component. New tab re-runs onboarding in parallel, causing duplicate wallet creation race.
- [SYNC11] **NEW** **L3** `apps/web/src/components/client-providers.tsx:1-24` — No Privy session hydration from server. Brief flash of unauthenticated state on SSR hydrate.
- [SYNC12] **NEW** **L3** missing — No `navigator.onLine` detection or connection recovery UI. Network drops mid-deploy timeout at 10s with no indication network is offline.
- [SYNC13] **NEW** **L3** `apps/web/src/routes/__root.tsx` — No query cache invalidation on auth change. Cached queries from previous session persist after login.
- [SYNC14] **NEW** **L3** `apps/web/src/lib/api-client.ts:24-38` — Token getter inflight deduplication caches promise indefinitely if first request hangs. Subsequent requests wait forever.
- [SYNC15] **NEW** **L3** `apps/web/src/lib/cached-fetch.ts` — No HTTP caching headers (ETag, If-None-Match). Every request refetches full payload even if unchanged.

---

## Round Tracking

| Round | Date | New issues found | Notes |
|---|---|---|---|
| Independent review #1 | 2026-04-10 | 14 | First pass with 3 fresh agents |
| Independent review #2 | 2026-04-10 | 8 | Most findings overlapped with #1 |
| Independent review #3 | 2026-04-10 | 16 | Fresh batch found new ones |
| Independent review #4 | 2026-04-10 | 8 | New findings: time injection, audit duplication, idempotency, role dispatch |
| Independent review #5 | 2026-04-10 | 9 | New: NodeState naming, bootstrap state, lease pid, risk auto-create, EventBus cap, collector coordination, backtest validation, ValidationErrorCode, failOpen txn |
| Independent review #6 | 2026-04-10 | 0 | All findings duplicate existing tracker entries — convergence reached on engine/executor surface area. NOTE: tracker file was in project tree, agents had been reading it. Moved out of project for round 7. |
| Independent review #7 | 2026-04-10 | 29 | Broader scope (handlers, auth, build config, shared API). 3 agents. Tracker moved out of project tree mid-round. Major new findings in handler/API boundary layer (15 items A1-H14, then 14 more from B+C). |
| Independent review #8 | 2026-04-10 | 11 | Same broader scope, 3 fresh agents, tracker outside project. New: raw HttpRouter, manual portfolio special case, toResponse duplication, three sources of truth for risk numerics, late validation, await import circular dep, unmarked public endpoints, auto-vivify pattern, DB connection shutdown, raw SQL constraints. |
| Independent review #9 | 2026-04-10 | 7 | New: cached-fetch singleton, two API contracts in frontend, env validation split (Effect vs t3-oss), optimistic update rollback duplication, SHA-256 hash blueprint ID, loadCreds duplication, Privy spread across 3 modules. |
| Independent review #10 | 2026-04-10 | 13 | New: chat_sessions vestige, branded types runtime gap, IDOR vector, schema-layer bounds, contract addresses, hardcoded swap delays, brittle constraint string match, 3-path token resolution, timestamp scatter, no Money value object, telegram TTL, lease manager, order state machine sprawl. |
| Independent review #11 | 2026-04-10 | 14 | New: side cast unvalidated, NodeType union/array drift, BY_FLOW_TYPE first-match-wins, NODE_REGISTRY tree-shake fragility, BlueprintDefinition dual contracts, deposit contracts hardcoded, WebSocket URLs hardcoded, executor dir mixes layers, collectors auto-start, shutdown not awaited, draft reset stale state, claimIntentStatus no retry, circuits Map leak, CLOB constants 3× duplication. |
| Independent review #12 | 2026-04-10 | 27 | DIVERSIFIED scopes: A=frontend deep dive, B=test infra/build, C=full coverage. Largest haul since round 7 due to scope diversification. New categories: animation timer singletons, two parallel WS classes, frontend-shared type drift, vitest version divergence, drizzle version mismatch, integration test schema duplication, no test-utils package, two error hierarchies, deriveRole duplication. |
| Independent review #13 | 2026-04-10 | 25 | DIVERSIFIED: A=bot/utils/integrations, B=db/migrations/deployment, C=frontend hooks/state. Major new categories: telegram module duplication, bot db schema duplication, missing CASCADE on user FKs, missing migrations dir, fly.toml/server shutdown timeout mismatch, env vars referenced not declared, DB pool not configured, missing FK indexes, deprecated hook still exported, hardcoded query keys, localStorage utility bypass, EffectQueryError swallowing. |
| Independent review #14 | 2026-04-10 | 29 | DIVERSIFIED: A=node specs cross-comparison, B=tick pipeline trace, C=shared package surface. New categories: missing extractConfig/validate/evaluate per node, vestigial token ID fields, ValidationError duplicated interfaces, NodeSpec public surface bloat, NODE_REGISTRY mutable, FeedBridge data loss, getNodeOutputs transition loss, circular Effect callback, sync→async backpressure missing, JSDoc gaps. |
| Independent review #15 | 2026-04-10 | 31 | DIVERSIFIED: A=Polymarket integration, B=visual canvas, C=Effect runtime patterns. New categories: ClobCreds duplication, ping interval/format inconsistency, schema drift across DataApiPosition/PositionData, CLOB factory triplication, no 429 handling, studio refs duplication, ReactFlow store leakage, phantom node injection, z-index scatter, AppError dead code, Effect.sync trivial wrapping, Promise.all in Effect.gen, Effect.runSync at import, CurrentUser not Layer-provided, webhook silently swallows errors. |
| Independent review #16 | 2026-04-10 | 33 | DIVERSIFIED: A=routes/pages, B=node component patterns, C=AI chat + landing. New categories: route guards via useEffect, layout doing data fetching, hex colors in routes, no SEO meta, vite plugin order, provider hierarchy backwards, sparkline duplicated, formatters per node, loading states inconsistent, useMultiNodePulses boilerplate, AI chat is unimplemented stub despite landing promises, AI SDK packages installed with no backend, mermaid via innerHTML. |
| Independent review #17 | 2026-04-10 | 37 | DIVERSIFIED: A=CI/CD/deployment, B=spec.md drift, C=security patterns. NEW CATEGORIES: shared package not built, Dockerfile cache miss, fly.toml stale name, pre-commit/CI lint divergence, **massive spec drift** (4 tables, 4 user fields, 3 SSE events, 3 missing nodes, 4 ghost nodes, bot service, 3 collectors, AI chat, REST→Effect arch all undocumented), no rate limit on auth, no security headers (CSP/HSTS/etc), Privy key parsing, plaintext credential leakage in memory, SSE unbounded buffer, PII in logs. |
| Independent review #18 | 2026-04-11 | 33 | DIVERSIFIED: A=telemetry/observability, B=studio interactions (drag/drop, undo/redo, shortcuts, copy/paste), C=Drizzle ORM patterns. NEW CATEGORIES: dedicated OBS block (no correlation IDs, no metrics/SLOs, no unhandledRejection handler, audit/obs conflation, per-failure blind spots in collectors/reconciler/feeds, health check ignores downstream deps); studio gaps (no undo/redo, no copy/paste, keyboard registry scatter, stale selection on blueprint switch, multi-variant context menu); Drizzle patterns (SELECT * sprawl, repeated getUser lookup, no txn on onboarding multi-writes, manual JOIN vs relations, unsafe casts in risk-engine, sequential swap-collector loop, inline sequence subquery, inconsistent returning() null handling). Total issues: 368. |
| Independent review #19 | 2026-04-11 | 74 | DIVERSIFIED: A=error recovery & resilience, B=concurrency/races/ordering, C=build/dev experience/deploy config. NEW CATEGORIES: dedicated `REC` block (27 items: boot-time partial failure, reconciler/processor ordering on restart, manual_review vs reconciler blindness, orphaned pending intents on blueprint error, circuit breaker half-open never re-opens, withRetry fallback indistinguishable from success, WS reconnect lacks connect timeout, ping without pong, schedule cron parse silent-fail, onCompleted feedBridge-then-DB ordering, per-node try/catch defeats tick atomicity, delete handler no-txn FK sequence, saveStates no isolation level, snapshot-collector mid-poll not awaited on shutdown, orchestrator tick-queue keeps draining post-unregister); dedicated `RACE` block (25 items: event-bus history+channels unsynchronized, new-subscriber history/live race, feed subscribers Map TOCTOU shared across all 4 feeds, feed-bridge reconcile out-of-order, market-feed subscribe-then-connect callback capture race, schedule-feed timeout→interval ID clobber, WS subscribe ack missing, reconciler no double-start guard, lease expiry overlap, blueprint update/deploy/delete TOCTOUs, SSE snapshot→subscribe gap, executor/processor null-return checks missing, cross-blueprint Promise.all ordering, userIdCache invalidation gap); dedicated `DEP` block (22 items: tsconfig empty-include, biome any/non-null off, env-core version drift, DATABASE_URL empty fallback, no migration runner, Dockerfile COPY scoping + shell-form CMD, fly.toml no health check + fiber-starves-connections, CI no branch filter, deploy-api.yml workflow_run fragility, husky inconsistent scope + no set -e, no README, pnpm/action-setup unpinned, polymarket deps pinned with no renovate, turbo test missing dependsOn). Total issues after round 19: 442. Convergence NOT reached — round 19 produced the largest single haul since round 7 due to scope diversification into three previously under-inspected domains. |
| Round 19+supp | 2026-04-10 | 11 | User-driven coverage audit, not an independent review. 3 genuinely new gaps (A50 canonical run projection, T16 Privy re-onboarding integration test, T17 orders.status HTTP integration test) plus 8 higher-level framings that each unify multiple existing lower-level smells: F62 (frontend run-state reconstruction), A51 (command/query coupling on write tables), A52 (blueprint schemaVersion / migration contract), E15 (execution-graph determinism invariants), A53 (deploy idempotency key), A54 (immutable per-run snapshot), N49 (config inheritance model), T18 (restart integration test with open intents). Total issues after supplement: 453. |
| Independent review #20 | 2026-04-11 | 69 | LIBRARY IDIOM scopes: A=Effect-TS 3.21.0 idiom adherence, B=TanStack Query v5.96.1 / Router / React Flow idiom, C=Vercel AI SDK v6.0.141 on `feat/ai-chat-agent` worktree. NEW CATEGORIES: **`EFF` block (28 fix-named enrichments)** — each pairs a tracked smell with the specific Effect API that would replace it: `SynchronizedRef`+`Queue.bounded(1)` for the gate, `Effect.cachedFunction` for order-intent dedup, `Cache.make` for userIdCache, `PubSub.bounded` for event-bus and feeds, `Schedule.exponential.pipe(Schedule.jittered)` for polymarket retry, `Effect.timeout` replacing Promise.race, `Layer.scoped`+`Effect.acquireRelease` for runtime/DB/WS lifecycle, `effect/Schema` for SSE and data-client casts, `Match` from `effect/Match` for order intent state, `Effect.log`/`withLogSpan` replacing the console logger, `Layer.launch` for bootstrap scope finalizers. **`LIB` block (33 fix-named enrichments)** — TanStack Query: `useMutation` with `setQueryData`/optimistic rollback replacing manual `.then/.catch` + blanket invalidation, `select` option for derived data, `placeholderData: keepPreviousData` on slug-change queries, query factory replacing inline keys. TanStack Router: route `loader` + `beforeLoad` replacing component-level fetches and `useEffect` auth guards, `validateSearch`/typed params replacing `as unknown` casts, route `errorComponent`. React Flow: `useNodesState`/`useEdgesState` replacing studio's manual `useState`+parallel refs, selector-level filtering instead of reading all edges, missing `updateNodeInternals` on logic-gate input growth, `<NodeToolbar>` compound component replacing floating div. **`AISDK` block (8 entries only, small)** — reviewer explicitly called the AI chat implementation "highly idiomatic" with correct `streamText`+`toUIMessageStreamResponse`, `useChat`+`DefaultChatTransport`, `stopWhen: stepCountIs`, `prepareStep`, `experimental_telemetry`, MCP ToolSet, `onFinish` persistence. Only L2-L3 findings tracked: fragile MCP tool output parsing in prepareStep, in-memory rate limiter doesn't scale past one instance, hardcoded model name in 3 files, client-generated session ID race between tabs, manual wall-clock polling instead of `useChat.onResponse`, no per-tool audit log, no cross-boundary correlation IDs, no tool-confirmation handshake for high-risk mutations. The AI chat agent path is in notably better shape than the rest of the codebase. Total issues after round 20: 522. |
| Independent review #22 | 2026-04-11 | 83 | DIVERSIFIED (5 scopes, 8 agents with 3 dup runs cross-deduped): financial correctness (2 runs → union), Polymarket SDK usage (2 runs → union), datetime/timezone/cron (2 runs → union), authorization (IDOR), DB schema/migrations. Breakdown: FIN 23, POLY 19, TIME 17, AUTHZ 12, DB (D29-D40) 12. **4 L1 critical findings this round (1 FIN + 1 TIME + 2 AUTHZ, plus 2 AUTHZ L1s VERIFIED WRONG and downgraded to L4 after reading source).** NEW CATEGORIES: `FIN` block (23 items — `Number() || 0` fallback on money columns creates phantom P&L; float arithmetic on USDC balance aggregation in usdc-swap:187; backtest engine never deducts Polymarket taker fees so backtest/live parity is broken; zero-drop heuristic in snapshot collector can't distinguish gain-from-close vs silent liquidation; risk-engine NaN-skip vs analytics zero-substitute divergence means "daily loss" limit and reported P&L disagree on the same corrupted rows; cost-basis float drift across partial closes; unrealized P&L fallback uses stale avgEntryPrice + omits fees; parseFloat null → $0 balance masks API failure; order amounts sent to Polymarket as floats instead of decimal strings; sells consume zero risk budget with no position-has-enough check; normalizePrice doesn't clamp to Polymarket [0.01, 0.99]; cashFlows float aggregation; fillPrice round-trip string→number→string loses precision; extractFillPrice silently returns null on failed orders; deposit-sync 5% relative tolerance misclassifies swaps vs deposits; submission-success + persistence-failure leaves orphaned executing intents; closePosition validates against stale API snapshot; USDC swap hardcoded 1% slippage; position value display pre-fee misleads; profitFactor N/A ambiguity; dust position silent filter; partial fill orphan on blueprint stop). `POLY` block (19 items — ClobClient fragile 11-positional-arg constructor with 6 undefined; flat 10s order polling with no backoff/jitter; OrderType.FOK double-specification; orderID/orderId field-name drift hint; assets_ids WS subscription field likely typo; WS ping without pong validation; WS no schema validation; EIP712Domain filter uses assignment-to-undefined instead of delete; ClobAuth nonce only 20 bits of entropy; concurrent API-key create race; feed-bridge no subscription refcount; USDC vs USDC.e labeling; portfolio silently shows "0 positions" on API error; lookup-error detection too broad; tokenId format not validated; Gamma API no caching; Uniswap approvals never reset; extractFillPrice collapses error modes; signed signature shape not validated). `TIME` block (17 items including **1 L1**: market expiration is not checked before order placement — market-closed orders consume rate-limit and risk budget silently). `AUTHZ` block (12 items including **2 L1s verified real, 2 L1s verified wrong**: AUTHZ1 webhook-receiver has no auth (verified real — explicit "No auth" comment at file head); AUTHZ2 blueprint.create accepts client `payload.id` (verified real — line 78 passes it through); AUTHZ3 agent claimed audit-log IDOR L1, verified wrong — `auditLog.userId` filter is already present, downgraded to L4; AUTHZ4 agent claimed blueprint.push `path.name` L1 system manipulation, verified wrong — ownership checked, path.name is just a node key from URL, downgraded to L4). Extend `D` block with 12 new findings (composite indexes on orderIntents/orderExecutionAttempts/portfolioSnapshots, NUMERIC precision inconsistency across money columns, missing CHECK constraints for `failed → error NOT NULL` / `executing → polymarketOrderId NOT NULL`, snapshotAt DB-insert vs collection-time drift, 500× UPDATE rollback on historical intent restore, no statement_timeout on pg.Pool, no explicit SSL config, bare SELECT * on JSONB-heavy blueprint tables, no relations/prepared statements). Verified-wrong note: two agent L1 claims (audit-log blueprint ownership filter and blueprint.push node-name validation) were checked against source before adding — both downgraded to L4 and retained as documentation items (same protocol as .env-committed false positive in round 21). Total issues after round 22: 684. |
---

## Blockchain / Reorg / Nonce / Gas (CHAIN) — Round 23

Scope: gas pricing, nonce management, tx lifecycle, allowance approvals, reorg handling, chain validation, decimal/math precision in chain interactions. Distinct from `POLY` (which is Polymarket SDK call-level) — this block is the on-chain semantics layer. Cross-deduped against existing H51 / D25 / POLY9-11 / FIN19 / O27 entries.

- [CHAIN1] **NEW** **L1** `apps/api/src/auth/onboarding.ts:21-28` — All Polygon mainnet contract addresses (`USDC_E`, `CTF_EXCHANGE`, `NEG_RISK_CTF_EXCHANGE`, `NEG_RISK_ADAPTER`, `CTF`) and `CHAIN_ID = 137` are hardcoded module-level constants with NO env-var override and NO startup chainId-vs-RPC validation. Deploying to Mumbai testnet, Polygon zkEVM, or any non-mainnet chain silently interacts with addresses that point at unrelated contracts (or non-existent ones). Verified by reading source — addresses are exported `const`s with no fallback. Reinforces H51 (which flags the duplication smell); this is the deployment-safety angle. Read all chain config from env at startup, and assert `(await provider.getNetwork()).chainId === env.CHAIN_ID` before any approval submission.
- [CHAIN2] **NEW** **L2** `apps/api/src/auth/onboarding.ts:41-62` — `getAllApprovalTransactions()` approves seven spenders (CTF_EXCHANGE, NEG_RISK_CTF_EXCHANGE, NEG_RISK_ADAPTER, CTF) for `MaxUint256` USDC.e and `setApprovalForAll(true)` on the CTF ERC1155, all in a single batch with zero existing-allowance check and zero per-trade caps. If any of those Polymarket contracts is ever exploited or upgraded to a malicious implementation, every user's proxy wallet is fully drainable. Distinct from POLY18 (which targets the Uniswap leg of usdc-swap). Add allowance checks before approve, prefer per-trade caps, and provide an `Auth.offboard` flow that revokes all approvals.
- [CHAIN3] **NEW** **L2** `apps/api/src/executor/order-execution-reconciler.ts:190-215` — Order is marked `filled` and `portfolioSnapshots` rows recorded as soon as the remote CLOB API returns `status='filled'`, with **no Polygon block-confirmation count**. Polygon can reorg up to ~128 blocks (~5min); a reorged fill becomes "unfilled" on chain while the app's DB still shows it filled, double-spending the next risk check against a vanished position. Wait for finality (or use `eth_getTransactionReceipt` confirmations) before recording snapshot.
- [CHAIN4] **NEW** **L2** `apps/api/src/auth/privy-signer.ts:169-232` — `PrivySigner.signTransaction()` explicitly throws "not implemented", so the system never signs raw txs locally and trusts the Polymarket relayer for all nonce management. There is no client-side `eth_getTransactionCount` query, no nonce tracking, and no replacement-tx (RBF) recovery path. If the relayer's nonce cache becomes stale (a submitted tx is dropped from mempool), every subsequent tx for that wallet fails with "nonce too low" with no recovery.
- [CHAIN5] **NEW** **L2** `apps/api/src/executor/polymarket-order-client.ts:124-143` — `createAndPostMarketOrder()` is called without any `AbortSignal.timeout(...)`. If the relayer hangs mid-submission, the executor fiber stalls indefinitely (interacts with O18 / EFF10). Wrap with `Effect.timeout` or pass an explicit AbortSignal.
- [CHAIN6] **NEW** **L2** `apps/api/src/config/env.ts:38-39` — `POLYGON_RPC_URL` defaults to public `https://polygon-rpc.com` (≈1000 req/min ratelimit) with no secondary RPC failover. Under load the deposit-sync collector hits 429 and silently degrades. Configure Alchemy + Infura rotation or fail loudly when the default is used in production.
- [CHAIN7] **NEW** **L3** `apps/api/src/executor/polymarket-order-client.ts:6-7,96` — Hardcoded `CHAIN_ID = 137` constant in the ClobClient factory with no chain-id agreement check against the signer's domain. Same constant lives in three places (`polymarket-order-client.ts`, `polymarket-data-client.ts`, `auth/onboarding.ts`); already noted as O21 for the duplication, but the safety angle (no runtime cross-check) is new.
- [CHAIN8] **NEW** **L3** `apps/api/src/auth/privy-signer.ts:145-151` — EIP-712 ClobAuth domain hardcodes `chainId: 137`. There is no runtime verification that the signature domain matches the chain the relayer will submit to. If Privy is reconfigured for a different chain, signed payloads remain syntactically valid but execute on the wrong network with no warning.
- [CHAIN9] **NEW** **L3** `apps/api/src/engine/deposit-sync.ts:82-176` — Alchemy block-range estimation is purely heuristic (`elapsedTime * 2 blocks/sec - 1000 safety margin`). Under network congestion or reorg the estimate can be off by hours; deposits in the gap are skipped permanently. Persist a `last_synced_block` cursor in the DB and never rely on time-based estimation for blockheight.
- [CHAIN10] **NEW** **L3** `apps/api/src/engine/deposit-sync.ts:102-116` — When `eth_blockNumber` fails, code silently degrades to scanning from `fromBlock=0`. On Polygon mainnet this is multi-day full-chain scan that times out, producing zero data while logging nothing about the degradation. Throw on RPC failure or use a cached "last good block".
- [CHAIN11] **NEW** **L2** `apps/api/src/executor/polymarket-data-client.ts:63-90` — Retry loop has no stale-data detection; if Polymarket's data API serves a 10-block-old read, the reconciler re-queues "pending" orders that were filled minutes ago, looping until the 5min reconciliation timeout. Add a `Date` header / block-timestamp check; treat data >30s old as a network error.
- [CHAIN12] **NEW** **L3** `apps/api/src/engine/snapshot-collector.ts:234-236` — `positionsValue` and `totalValue` are computed via `reduce((s, p) => s + p.value, 0)` on JavaScript floats. Cumulative IEEE 754 error compounds across many small positions over time; monthly snapshot drift is observable. Use BigNumber/decimal.js. (Reinforces FIN1/FIN2/FIN6 in the snapshot path.)

---

## ClickHouse Pipeline (CH) — Round 23

Scope: ClickHouse query construction, schema/ingestion, multi-tenant access control, retention, cost. Distinct from existing H8 (`as QueryPayload` cast) and H10 (configured-check shape). Cross-deduped.

- [CH1] **NEW** **L2** `apps/api/src/handlers/clickhouse-handlers.ts:140` — All ClickHouse queries call `resolveCurrentUser` to gate access but the `userId` is **never used in any WHERE clause** of the queries against `polymarket.orderbook_snapshots` or `polymarket.hourly_prices`. If those tables ever contain user-scoped or sensitive data, every authenticated user reads every other user's rows. Either explicitly document "ClickHouse contains only public market data" or add userId scoping. Distinct from TENANT1 (SSE) — this is the analytics surface.
- [CH2] **NEW** **L2** `apps/api/src/handlers/clickhouse-handlers.ts:53,125` — `bucket` (e.g. `'1 minute'`, `'5 minute'`, `'1 hour'`) is template-interpolated into `INTERVAL ${bucket}` SQL strings rather than parameterized. Currently safe because the values come from an internal enum, but if any caller is ever refactored to accept a user-supplied bucket, this becomes SQL injection. Whitelist allowed buckets at the function entry and reject anything else.
- [CH3] **NEW** **L2** `apps/api/src/handlers/clickhouse-handlers.ts:9,12` — `type QueryPayload = Record<string, unknown>` plus inline casts (`payload.tokenId as string`, `payload.slugs as string[]`) means a missing field becomes `undefined` and a wrong-type field passes silently to the SQL builder. No Effect Schema validation at the boundary. Define per-query payload schemas (`MarketLookupPayload`, `PriceHistoryPayload`, …) and decode at the handler entry. Reinforces H8.
- [CH4] **NEW** **L2** `apps/api/src/utils/clickhouse.ts:54` — `JSON.parse(line) as T` runs without try/catch. A single malformed row from ClickHouse JSONEachRow output throws and fails the whole query. Wrap per-row parses; log + skip bad rows or surface a structured error.
- [CH5] **NEW** **L2** `apps/api/src/handlers/clickhouse-handlers.ts:21-26` — Market-lookup uses `SELECT DISTINCT asset_id, market` against `orderbook_snapshots` with no time filter and no LIMIT. On a multi-million-row table this is a full table scan per request. Add a recent-time filter and/or maintain a materialized lookup view.
- [CH6] **NEW** **L2** `apps/api/src/handlers/backtest-handlers.ts:41-50` — Backtest fetches price history from the public CLOB `/prices-history` endpoint, NOT from ClickHouse; ClickHouse is only used for date-bound metadata. Live signal engine uses market feeds. Three independent price sources with no reconciliation job — backtest results can diverge from live behaviour silently. Document expected divergence or add a parity job.
- [CH7] **NEW** **L3** **No `CREATE TABLE` / schema definition found anywhere in the repo for `polymarket.orderbook_snapshots` or `polymarket.hourly_prices`.** Sort keys, partitioning, compression codecs, and TTL clauses are unknown to the codebase; tables are assumed to exist. Document or version-control the ClickHouse DDL alongside the Drizzle migrations.
- [CH8] **NEW** **L3** `apps/api/src/utils/clickhouse.ts:30` — Each query opens a fresh HTTP connection with Basic auth; no keep-alive, no pool. Per-query latency includes a TCP handshake. Reuse a single `fetch` with HTTP/1.1 keep-alive headers or upgrade to the official ClickHouse client.
- [CH9] **NEW** **L3** `apps/api/src/utils/clickhouse.ts:39` — 15s blanket timeout on all queries. The 30+day backtest query that scans the 80M-row hourly_prices table can legitimately exceed 15s during peak load and fails with no retry. Tier the timeout per query type or implement a single retry with jitter.
- [CH10] **NEW** **L3** **No retention/TTL clause documented for either ClickHouse table.** Storage and query cost grow linearly forever. Add `TTL hour + INTERVAL 2 YEAR` or equivalent; reinforces TIME15 for the system-wide retention gap.
- [CH11] **NEW** **L3** `apps/api/src/handlers/clickhouse-handlers.ts:7` — `query = <A>(f) => Effect.tryPromise(f).pipe(Effect.orDie)` makes every CH error a fiber defect. A single transient query failure crashes the request even when the caller could fall back. Same root smell as A3/EFF13 in the broader handler layer; calling out for the CH-specific handler.

---

## Privy SDK Idiom (PRIVY) — Round 23

Scope: server-side JWT verification, wallet authorization signing, client-side `PrivyProvider` setup, login state machine, embedded-wallet lifecycle. Distinct from existing `S` block (S6/S7/S8/S15 cover specific Privy security gaps) and `H46` (Privy spread across modules).

- [PRIVY1] **NEW** **L1** `apps/api/src/handlers/auth-layer.ts:26-37` — `PrivyClient` is constructed with only `appId` + `appSecret`; `jwtVerificationKey` is NOT passed, so every `verifyAccessToken()` call goes over the network to Privy. There is no offline verification, no `aud` (app ID) assertion, no `iss` ("privy.io") assertion. If Privy is unreachable, ALL authenticated routes go down — see also S7. Pass `jwtVerificationKey` from the dashboard for offline verification and explicitly assert `claims.aud === env.PRIVY_APP_ID && claims.iss === 'privy.io'` after the SDK call.
- [PRIVY2] **NEW** **L1** `apps/api/src/auth/privy-signer.ts:35-67,195-219` — `PrivySigner` hand-rolls RFC 8785 JSON canonicalization, SHA-256 signing, base64 encoding, and PEM key parsing for authorization signatures, instead of letting Privy's SDK do it via `PrivyClient({ authorizationKey })`. The hand-rolled path is the ONLY signing path used in production and is error-prone (PEM parsing fragility, no shape validation on the resulting signature — see also POLY9 / POLY10). Construct PrivyClient with `authorizationKey: env.PRIVY_AUTHORIZATION_KEY` and delegate signing entirely to the SDK.
- [PRIVY3] **NEW** **L2** `apps/api/src/config/env.ts:26`, `apps/api/src/handlers/auth-layer.ts:26-30` — `PRIVY_AUTHORIZATION_KEY` is declared in env config but never threaded into `getPrivyClient()`. Either remove the env entry or wire it (the latter unblocks PRIVY2's fix).
- [PRIVY4] **NEW** **L2** `apps/api/src/auth/privy-signer.ts:61-67` — `PRIVY_AUTHORIZATION_KEY` is parsed by manually stripping a `'wallet-auth:'` prefix and re-wrapping the remainder as PEM. There is no startup validation that the env value actually has that prefix or contains valid base64 PEM body. Misconfiguration surfaces as a cryptic crypto error at first signing call. Validate at startup.
- [PRIVY5] **NEW** **L2** `apps/web/src/components/client-providers.tsx:9-17` — `PrivyProvider config.embeddedWallets.ethereum.createOnLogin = 'users-without-wallets'`. A user who logs in via two methods (email then Telegram) reuses the first-login wallet. This is intentional but undocumented; downstream code that assumes "one wallet per login" silently breaks. Document the contract or change to `'all-users'`.
- [PRIVY6] **NEW** **L2** `apps/web/src/components/client-providers.tsx:12` — `loginMethods: ['email', 'telegram']` is configured, but `login-form.tsx` only implements the email path. Telegram is dead config — either remove it or implement the UI.
- [PRIVY7] **NEW** **L2** `apps/web/src/components/auth/login-form.tsx:35` — OTP auto-submits the moment `code.length === OTP_LENGTH`. A user pasting a code with leading/trailing whitespace, or accidentally typing a 7th digit, has no chance to review before submission. Add a confirm step or a 200ms debounce.
- [PRIVY8] **NEW** **L2** `apps/api/src/auth/onboarding.ts:230-231` — `user.privyWalletId` is trusted as a valid Privy wallet ID with no pre-check. If an attacker spoofs a wallet ID into the user record (via the wallet-change attack tracked in S18), the next signing call hits Privy with garbage. Add a `privy.wallets.get(walletId)` validation before persisting or using the ID.
- [PRIVY9] **NEW** **L3** `apps/web/src/components/client-providers.tsx:9-17` — `<PrivyProvider>` has no `onError` callback and no error boundary wrapper. A failed Privy init silently leaves the entire app in a blank state (interacts with the round-23 bundle finding on `<Suspense fallback={null}>`).
- [PRIVY10] **NEW** **L3** `apps/web/src/components/auth/login-form.tsx:38-39` — Component carries local `showOtpScreen` state in addition to Privy's `state.status`; OR-ing them across renders allows the two to drift out of sync. Trust only Privy's state machine.
- [PRIVY11] **NEW** **L3** `apps/web/src/components/client-providers.tsx` — No `useWalletSync` / event listener for embedded-wallet revocation server-side; client only finds out the wallet is gone on the next failing API call. Add a mount-time `usePrivy()` watcher that re-logs-in if the embedded wallet vanishes.
- [PRIVY12] **NEW** **L3** **No `/api/webhooks/privy` handler exists.** Privy can post `user.created` / `user.linked_account` / `user.deleted` events; the app has no consumer, so out-of-band wallet changes are invisible until the next request. (Compounds with GDPR1 below.)
- [PRIVY13] **NEW** **L3** `apps/web/src/lib/env.ts:8` — `VITE_PRIVY_KEY_QUORUM_ID` declared in env schema but never referenced. Dead config from a Privy Enterprise feature; remove or wire.
- [PRIVY14] **NEW** **L3** `apps/api/src/handlers/auth-layer.ts:50-55` — Token verification catches all errors and returns the same generic `Unauthorized("Invalid or expired token")`. Server-side log loses the distinction between expired / forged / network-error cases, hampering incident response. Log the underlying error class server-side; keep the response generic.

---

## Node Config Form UX (FORM) — Round 23

Scope: per-node toolbar/config form validation, error display, loading skeletons, accessibility, cross-field consistency in the studio. Distinct from existing `F` (general frontend), `N` (node spec contracts), and `LIB` (TanStack/RF idiom) — this block is the form-control + validation surface specifically.

- [FORM1] **NEW** **L1** `apps/web/src/components/nodes/output-node.tsx:478-495` — VERIFIED. The amount input has `type="text"`, no min/max, and the onChange writes `amount: val === '' ? 0 : Number(val) || 0`. A user can save and deploy a blueprint with `amount: 0`. The shared `output` spec's `extractConfig`/`validate` may catch this server-side, but there is no client-side guard. Real money risk: deploy fires on first tick and the order silently fails or executes at zero. Add `inputMode="decimal"`+min validation and reject `amount <= 0` on blur.
- [FORM2] **NEW** **L1** `apps/web/src/components/nodes/market-node.tsx:528-536` — When `eventError && slug` the node renders a "NO MARKET FOUND" banner inline but does NOT set `data.hasError = true` on the node, so studio-level validation doesn't flag the blueprint as invalid. User can deploy a broken blueprint that runs and silently produces no market data. Set `hasError` in the same `useEffect` that renders the banner, or compute hasError from the load state in `studio-validation.ts`.
- [FORM3] **NEW** **L1** `apps/web/src/components/nodes/notification-node.tsx:67-97` — Telegram channel toolbar accepts free-form `botToken` and `chatId` text fields with no format validation. A user can type "abc" as `chatId` and the blueprint validates as fine; the notification then fails silently at runtime. Add regex validation (`chatId: /^-?\d+$/`, `botToken: /^\d+:[A-Za-z0-9_-]+$/`) at the toolbar layer and at the shared `notification` spec's `validate()`.
- [FORM4] **NEW** **L4** `apps/web/src/components/nodes/comparison-node.tsx` — VERIFIED WRONG. Agent claimed "Comparison node lacks UI" L1, but the file exports `ComparisonToolbarFields` (line 257) and registers it via `toolbar: ComparisonToolbarFields` (line 283). The operator toggle group is fully implemented. Downgraded to L4 documentation note: the agent's perception likely came from the comparison node's "input count" error case having no inline help — that is FORM5 below.
- [FORM5] **NEW** **L3** `apps/web/src/components/nodes/comparison-node.tsx` — When edge wiring leaves a comparison node with 0/1 inputs, the validator emits `'Comparison wrong input count'` but the canvas surface has no inline indicator (e.g. "needs 2 inputs"). User reads the error in the accordion and has no visual hint pointing at the broken connection.
- [FORM6] **NEW** **L2** `apps/web/src/components/nodes/output-node.tsx:431-448` — Toggling outcome from "yes" to "no" updates `action.token_id` to the new outcome's token ID but **leaves the previously-entered amount unchanged**. A user who set up "Buy YES @ 30¢ for $100" and toggles to NO ends up with "$100 of NO" — at NO's price (~70¢), this is materially different exposure. Either zero the amount on outcome change or surface a confirmation modal.
- [FORM7] **NEW** **L2** `apps/web/src/components/nodes/crypto-monitor-node.tsx:96-100,229-236` — `toCryptoSymbol("btc") → "BTCUSDT"` silently appends `USDT` to anything that doesn't already match a known pair. A typo (`"BT"` → `"BTUSDT"`) flows through with no warning, fetch fails with "FETCH FAILED", user has no idea it was an autocorrection. Validate against a known-symbol list before autocorrection or warn when autocorrection lengthens the input.
- [FORM8] **NEW** **L2** `apps/web/src/components/nodes/moving-average-node.tsx:57-59` — `windowSize` change does NOT clear the `bufferRef`. Switching from window=20 to window=5 keeps the old 20-element buffer; the EMA/SMA reads stale data for the next several pulses. Add `windowSize` to the buffer-reset effect's dependency array.
- [FORM9] **NEW** **L2** `apps/web/src/components/nodes/delay-node.tsx:41-67` — Changing `delayMs` mid-countdown does NOT reset the existing `setTimeout`. A user lowering delay from 5s to 1s during an in-flight pulse still waits the original 5s. Reset on config change.
- [FORM10] **NEW** **L2** `apps/web/src/components/nodes/comparison-node.tsx:129-131` — `defaultA`/`defaultB` from `handleDefaults` are rendered alongside the live edge value. When an input is connected, both the static default and the dynamic value are visible, confusing which is "current." Hide the default when the corresponding input has an edge.
- [FORM11] **NEW** **L2** `apps/web/src/components/nodes/notification-node.tsx:79` — Message field has no `maxLength`. Telegram's API limit is 4096 chars; pasting 10KB silently truncates / rejects at runtime. Set `maxLength={4096}` and show a char counter.
- [FORM12] **NEW** **L2** `apps/web/src/components/nodes/schedule-node.tsx:55` — Cron field accepts any string with no validator and no "next fire" preview. User typing `0 0 0 0 0` sees no error until runtime (where it silently never fires — see REC18). Use `cronstrue` or `cron-parser` to render `Next fire: <date>` on blur.
- [FORM13] **NEW** **L2** `apps/web/src/components/market-picker.tsx:122-124` — Search-error and empty-result states both render the same `CommandEmpty` "No markets found". User has no way to distinguish "API failed" from "no matches"; no retry button. Branch on `searchQuery.isError` and show "Search failed — retry".
- [FORM14] **NEW** **L2** `apps/web/src/components/blueprint-studio/error-accordion.tsx` — Validation errors are shown only as a summary in the accordion. When the offending node's toolbar is open there is no per-field highlight (red border, inline message) pointing at the specific config field that's wrong. User has to reverse-engineer the error code into a field.
- [FORM15] **NEW** **L2** `apps/web/src/components/nodes/inline-editable-value.tsx:62-67` — Pressing `Escape` to cancel a default-value edit can be intercepted by ReactFlow canvas hotkeys (Delete-node) instead of the local input. Add `e.stopPropagation()` on keydown.
- [FORM16] **NEW** **L2** `apps/web/src/components/nodes/toolbar-schema.tsx` — `ToolbarField` has no `required` prop. There is no visual asterisk / required indicator on any required field across all nodes. Users routinely skip the Market field on output nodes and only discover the requirement at deploy time.
- [FORm17] **NEW** **L2** `apps/web/src/components/nodes/base-node.tsx:86-113` — `HandleLabel` triggers tooltips on `onMouseEnter`/`onMouseLeave` only; the span isn't focusable. Keyboard-only users never see handle labels.
- [FORM18] **NEW** **L2** `apps/web/src/components/nodes/toolbar-helpers.tsx:128-144` — `ToolbarToggleGroup` buttons have no `aria-pressed` attribute. Screen readers can't announce which option is selected.
- [FORM19] **NEW** **L2** `apps/web/src/components/blueprint-studio/error-accordion.tsx:28-36` — Accordion toggle button has `aria-expanded` but no `aria-label`. Screen readers announce only "button".
- [FORM20] **NEW** **L3** `apps/web/src/components/blueprint-studio/studio-validation.ts:13-40` — `describeError()` returns lowercase strings ("output missing market") that are then rendered with capital first context. Cosmetic but feels unfinished. Capitalize at the source.
- [FORM21] **NEW** **L3** `apps/web/src/components/nodes/crypto-monitor-node.tsx:241-249` — Empty state ("SELECT A SYMBOL") has no example or placeholder hint. New users don't know whether to type `BTC`, `BTCUSDT`, `bitcoin`, etc. Add `placeholder="BTC, ETH, SOL…"` and a help tip.
- [FORM22] **NEW** **L3** Portfolio node — referenced in `apps/web/src/components/nodes/types.ts` but no component file exists; cannot audit form UX (compounds with N15 / spec gaps).

---

## Risk Engine Business Logic (RISK) — Round 23

Scope: pre-trade risk checks, position-tracking semantics, daily-loss accounting, rate-limit windows, balance/liquidity awareness. Distinct from `O` (order state machine) and `FIN` (decimal precision in money). Two L1s verified against source.

- [RISK1] **NEW** **L1** `apps/api/src/executor/risk-engine.ts:118-232` — There is NO check that the user has sufficient USDC.e collateral before approving a buy intent. The risk engine evaluates `maxOrderSize`, `maxOrdersPerMinute`, `maxOpenPositions`, `maxDailyLoss` — but not balance. A user can have 100 USDC.e and approve 500 USDC.e of orders; the first 100 fill at Polymarket and the rest fail with opaque errors, consuming the rate-limit budget. Add a `balance >= sum(open buy intents)` precheck in `checkRisk`. Compounds with FIN9 (silent zero balance) — together they create a worst-case where the user thinks they have room but they don't.
- [RISK2] **NEW** **L1** `apps/api/src/executor/risk-engine.ts:165` — `projectedDailyLoss = realizedDailyLoss + estimateIntentLossUsd(intent)` only counts realized losses from closed positions. A user holding $200 of underwater open positions, never closing, has `realizedDailyLoss = 0` and can keep buying indefinitely past `maxDailyLoss`. The "max daily loss" risk rule is blind to mark-to-market drawdown. Either rename to `maxRealizedDailyLoss` or include unrealized loss from open positions.
- [RISK3] **NEW** **L2** `apps/api/src/executor/risk-engine.ts:39` — `estimateIntentLossUsd` returns `0` for any sell intent, on the assumption that sells close existing positions. A sell against a non-existent or insufficient position is treated as zero risk and passes through to Polymarket where it fails (consuming a rate-limit slot). Reinforces FIN11 — same root cause, different manifestation. The fix is the same: position-has-enough check before approval.
- [RISK4] **NEW** **L2** `apps/api/src/executor/risk-engine.ts:189` — `activeStatuses` for the per-minute counter includes `'filled'`, so successfully-filled orders continue to consume the rate-limit budget for 60s after they fill. Submitting and filling 3 orders quickly then hitting "submit" on a 4th within the next minute is rejected even though only 1 order is "active" in the user's mental model. Use a separate "submitted within window" predicate that excludes terminal states.
- [RISK5] **NEW** **L2** `apps/api/src/executor/risk-engine.ts:202-203` — Per-minute check uses `> maxOrdersPerMinute` with the comment "current intent is already counted." Two intents arriving simultaneously before either is transitioned to `risk_check` see the same count and both pass; both reach `risk_check` and the user ends up with N+1 orders for that window. The check is racy. Use a CAS update or DB-level CHECK constraint.
- [RISK6] **NEW** **L2** `apps/api/src/handlers/risk-rules-handlers.ts:66-71` — Risk rules can be lowered via the API at any time. There is no check whether intents in `pending`/`risk_check`/`approved` states should be re-evaluated against the new limits. A user with an in-flight 100-unit order can lower `maxDailyLoss` from 200 to 50, and the in-flight order still executes at 100. Re-run risk on all open intents when rules change, or block rule edits while intents are in flight.
- [RISK7] **NEW** **L3** `apps/api/src/executor/risk-engine.ts:161-162` — Fills query is `LIMIT 5000` ORDER BY `executedAt DESC`. For a high-volume user with >5000 fills in the 180-day window, the oldest fills are silently dropped; the FIFO position-netting then operates on a non-contiguous slice and produces incorrect cost basis. Then the code re-sorts ASC at line 73 — which makes the truncation worse, not better, because the in-memory ASC sort starts at the truncated boundary. Either paginate, raise the limit, or fail loudly.
- [RISK8] **NEW** **L3** `apps/api/src/executor/risk-engine.ts:230` — `requiresApproval = intent.amount > approvalThreshold` is computed but **the flag is advisory only**. Nothing in the executor pipeline gates execution on `requiresApproval === false`. A user expecting "orders >$100 require my approval" has no actual gate; the flag exists in the audit log only. Wire the flag to a real pause-state in the order processor.
- [RISK9] **NEW** **L3** `apps/api/src/executor/risk-engine.ts:103-104` — Position deletion uses `quantity <= 0.000001` epsilon while the schema column is `numeric(10, 4)` (4 decimal places, min 0.0001). A position at quantity `0.00001` is technically "below schema precision" but above the epsilon, and stays open as a phantom dust position. Align epsilon with the column scale. Reinforces FIN22 (dust filter).
- [RISK10] **NEW** **L3** `apps/api/src/executor/risk-engine.ts:8,10,144-162` — Risk rules and fills are per-user, not per-blueprint. A user running 5 blueprints shares one `maxOpenPositions` and one `maxDailyLoss` across all of them; one runaway blueprint blocks all the others. Document this as intentional or scope to per-blueprint.
- [RISK11] **NEW** **L3** `apps/api/src/executor/risk-engine.ts:66-98` — `dayStart` is computed as UTC midnight at function-call time, but `lastLossAt` cooldown is consulted without filtering to "today." A loss at 23:59 UTC sets a cooldown that persists into the next UTC day, while `realizedDailyLoss` resets at midnight. The two clocks are decoupled — confusing semantics for users. (Compounds with TIME5/TIME7.)

---

## GDPR / Retention / Deletion (GDPR) — Round 23

Scope: right-to-erasure, retention policies, third-party data sharing consent, foreign-key cascades, data export. Distinct from `S` (security primitives) and `D7` (one-line CASCADE entry). Two L1s verified against source.

- [GDPR1] **NEW** **L1** `packages/shared/src/api/auth-api.ts:6-19`, `apps/api/src/handlers/auth-handlers.ts` — VERIFIED. There is **no user-deletion endpoint** anywhere in the API. `AuthApi` exposes `me`, `onboard`, `connectTelegram`, `disconnectTelegram` — and nothing for account deletion. Users physically cannot exercise GDPR Article 17 right-to-erasure. Add `Auth.deleteAccount` with cascade cleanup of all user FKs (D7), Privy user revocation, encryptedCredentials zeroing, and audit-log purge with retention-window override.
- [GDPR2] **NEW** **L1** `apps/api/src/db/schema.ts:149-170,176-193,199-215,221-238,244-266` — Five tables (`auditLog`, `riskRules`, `portfolioSnapshots`, `telegramLinkTokens`, `cashFlows`) declare an FK to `users.id` but **none** have `ON DELETE CASCADE`. A user-deletion implementation would either orphan these rows or fail with FK violations. Reinforces D7 (which lists the fact); GDPR1 is the right-to-erasure framing.
- [GDPR3] **NEW** **L1** `apps/api/src/handlers/auth-layer.ts:65-89`, `apps/api/src/auth/encryption.ts` — On (hypothetical) user delete, there is no Privy user revocation step, no `encryptedCredentials` zeroing, and no notification flow for Polymarket-side cleanup. Even if GDPR1 is fixed, the deletion would leave a Privy account live and CLOB credentials decryptable from any DB backup.
- [GDPR4] **NEW** **L2** `apps/web/package.json:13-14`, `.worktrees/ai-chat-agent/apps/api/src/handlers/chat-stream.ts` — `@ai-sdk/anthropic` and `ai` are imported by the AI chat path, which sends user blueprint definitions and free-form chat messages to Anthropic. There is no consent opt-in flow, no DPA visible in the repo, no user-facing data flow disclosure. Blueprint definitions can contain market questions and arbitrary user logic. Add an explicit consent gate in the chat session creation flow and document the DPA.
- [GDPR5] **NEW** **L2** `apps/api/src/config/env.ts:42-45`, `apps/api/src/handlers/clickhouse-handlers.ts` — ClickHouse is optional; when configured, market data queries flow through it with the user's authentication context. There is no user-facing opt-in, no DPA, no documented data flow. Combined with CH1 (no userId scoping), this is both a privacy and a tenancy gap.
- [GDPR6] **NEW** **L2** `apps/api/src/utils/logger.ts:1-13`, `apps/api/src/auth/onboarding.ts:109,125,161,186,202` — Logger has no PII redaction filter. `walletAddress`, `proxyAddress`, `privyDid`, and order intent details flow through `log('info', ...)` to stdout and from there to whatever log aggregator is wired up (Datadog, CloudWatch, etc.). Reinforces S15 (which already lists the leak); GDPR framing is the third-party-processor angle.
- [GDPR7] **NEW** **L2** `apps/api/src/db/schema.ts:18`, `apps/api/src/handlers/telegram-handlers.ts:49-53` — `disconnectTelegram` sets `telegramChatId = NULL` on the user row but the historical link is preserved in the `telegramLinkTokens` table and `auditLog`. There is no flow to request deletion of the chat history from Telegram itself. Either document the limitation or add a "wipe Telegram history" flow.
- [GDPR8] **NEW** **L3** `apps/api/src/db/schema.ts:149-170` — `auditLog` has no retention policy. Compliance windows are typically 3-7 years; rows accumulate forever. (Reinforces TIME15.)
- [GDPR9] **NEW** **L3** `apps/api/src/db/schema.ts:199-215` — `portfolioSnapshots` accumulates indefinitely. After 5 years a daily-snapshot user has 1825+ rows with no minimization.
- [GDPR10] **NEW** **L3** `apps/api/src/db/schema.ts:221-238` — `telegramLinkTokens` has an index on `expiresAt` but no background job purges expired/consumed rows. Reinforces H57 (telegram TTL no enforcement).
- [GDPR11] **NEW** **L3** `apps/api/src/db/schema.ts:11` — Email column on `users` table duplicates Privy's source-of-truth email. Data minimization principle — only store what's needed.
- [GDPR12] **NEW** **L4** No `/privacy`, `/terms`, or `data-export` endpoint exists anywhere in the codebase. GDPR Article 13 (transparency) and Article 20 (portability) are not addressable.
- [GDPR13] **NEW** **L4** `apps/api/src/handlers/blueprint-handlers.ts:180` — Hard delete with `DELETE FROM chat_sessions WHERE blueprint_id = ${path.id}` — but `chat_sessions` table is not declared in `db/schema.ts` (already H47). The dangling reference compounds the deletion contract: it's unclear whether `chat_sessions` rows from the AI chat path are even reachable by the cleanup query.

---

## Production Readiness (PROD) — Round 23

Scope: alerts, kill switches, backups, on-call, runbooks, deployment strategy. Distinct from `OBS` (telemetry primitives), `CI` (build pipeline), `DEP` (build/dev tooling). One agent finding (no GitHub workflows) verified WRONG and dropped.

- [PROD1] **NEW** **L1** `apps/api/src/executor/blueprint-execution-gate.ts` — There is **no global kill switch** for all order execution. The only existing gate is per-blueprint (`gateEntries`). In an emergency (Polymarket exploit, bad market data, runaway risk failure), ops cannot stop all trading with a single env var, feature flag, or admin endpoint. Add a global `EXECUTION_ENABLED` config check at the top of `executeClaimedIntent` and `processTick`.
- [PROD2] **NEW** **L1** No backup / disaster recovery procedure documented. `apps/api/fly.toml` runs a single Postgres instance with no documented backup cadence, RTO, RPO, or restore drill. User funds and audit trail live on one machine.
- [PROD3] **NEW** **L1** No alert infrastructure wired up. No PagerDuty, Sentry, OpsGenie, or webhook-based alert path. Order execution failures, DB disconnects, and reconciliation timeouts surface only in stdout logs that nobody is reading. Reinforces OBS8 (no metrics) and OBS11 (no failure counters); PROD1 framing is the missing alert delivery.
- [PROD4] **NEW** **L1** No on-call documentation. No runbook for "order failed to execute," "blueprint stuck in error state," "Polymarket API returning 5xx," "encryption key compromised." A new on-call engineer has zero playbook.
- [PROD5] **NEW** **L1** No per-user lockout mechanism. Cannot disable one user's trading if their account is suspected compromised. Closest existing path is to manually update `blueprints.status` for each of their blueprints. Add a user-level `tradingDisabled` flag.
- [PROD6] **NEW** **L4** Agent claimed "no `.github/workflows/` directory exists" — VERIFIED WRONG. `ci.yml` and `deploy-api.yml` both exist (already CI1-CI12 + DEP15-DEP16). Downgraded to a documentation note: workflows DO exist. Same protocol as the round-21 .env false positive.
- [PROD7] **NEW** **L2** `apps/api/fly.toml:25` + `apps/api/src/server.ts:102` — Reinforces D10. Fly sends SIGTERM with a 10s `kill_timeout`; the app exits after 500ms of `setTimeout(process.exit)` regardless of in-flight work. Already tracked, but PROD framing is "deploy-time order loss".
- [PROD8] **NEW** **L2** No deployment rollback procedure documented. If a deploy ships a broken `risk-engine.ts` change and orders start mis-firing, ops has no documented `fly deploy --image <prev>` runbook.
- [PROD9] **NEW** **L2** `apps/api/fly.toml` — `min_machines_running = 1` means a single instance during deploy = downtime for the trading loop. There is no blue-green / canary strategy for a system that holds real-money state.
- [PROD10] **NEW** **L2** No read-only mode for the entire system. Cannot pause order placement while keeping monitoring + feeds alive (e.g. during a Polymarket-side incident).
- [PROD11] **NEW** **L2** `apps/api/src/db/client.ts:9` — Reinforces D13 / DEP10. No connection-pool sizing config means a load spike can exhaust Postgres `max_connections`. Production-readiness framing is "single noisy tenant takes the whole system down."
- [PROD12] **NEW** **L3** No documented `db:push` migration runner gate in CI/CD. Schema changes can be applied after the container starts, causing inconsistency. Reinforces DEP9.
- [PROD13] **NEW** **L3** No multi-region replication. Single Fly.io instance in `arn` region = single point of failure for every user's blueprints.
- [PROD14] **NEW** **L3** No structured admin-action audit trail. If an operator manually modifies a `riskRules` row, there's no record distinguishing operator action from user action.
- [PROD15] **NEW** **L3** `apps/api/src/handlers/health-handlers.ts` — Reinforces OBS5 / D16. Health probe doesn't check Polymarket API, Alchemy, Telegram, or message queue depth. A passing `/ready` does not mean trading works.
- [PROD16] **NEW** **L4** No README at the repo root (already DEP19). PROD framing: a new SRE has zero onboarding docs for "how do I bring this system back up."
- [PROD17] **NEW** **L4** No ADR / decision log. Why Effect-TS, why Drizzle, why per-tick Postgres saves? Answers live in tribal memory. Hampers post-incident learning.

---

## Cache Invalidation (CACHE) — Round 23

Scope: cross-layer cache consistency — backend in-memory caches, TanStack Query keys, SSE buffers, Polymarket data caches. Distinct from `EFF4` (Cache.make replacement) and `PERF` (allocation churn). One L1 claim verified WRONG (TanStack `invalidateQueries` IS prefix-matching) and downgraded.

- [CACHE1] **NEW** **L4** `apps/web/src/hooks/queries/use-portfolio.ts:89-91`, `apps/web/src/hooks/queries/keys.ts:11` — VERIFIED WRONG. Agent claimed `useClosePosition` invalidating `queryKeys.portfolio.all` is a no-op because the actual queries use `portfolio.overview`/`portfolio.positions`/etc. **In TanStack Query v5, `invalidateQueries({ queryKey })` matches by PREFIX**: `['portfolio']` matches `['portfolio', 'overview']`, `['portfolio', 'positions']`, `['portfolio', 'orders', params]`, etc. The invalidation is working correctly. Downgraded to L4 documentation note. The genuine smell here is that `queryKeys.portfolio.all = ['portfolio']` exists alongside `queryKeys.portfolio.overview = ['portfolio', 'overview']` (already F16 — deprecated `usePortfolio` with conflicting key) — the API surface is confusing even though the runtime behaviour is fine.
- [CACHE2] **NEW** **L1** `apps/api/src/handlers/blueprint-handlers.ts:206-289`, `apps/web/src/hooks/queries/use-blueprint.ts` — When a blueprint is deployed, the backend writes status='running' to the DB and registers in the orchestrator, but the frontend's `useBlueprint(id)` query is NOT invalidated by the deploy mutation. The detail page continues showing 'draft' for up to 30s (default `staleTime`). Worse: if the orchestrator registration fails after the DB update, the DB shows 'running' but no ticks ever fire — frontend has no signal. Return the updated blueprint from the deploy endpoint and `setQueryData` immediately; verify orchestrator registration before persisting status.
- [CACHE3] **NEW** **L1** `apps/api/src/engine/orchestrator.ts:142-176` — During `evaluateBlueprint`, the in-memory `nodeStateMap` is mutated, then `store.saveStates()` persists it to the DB. If the process is OOM-killed between mutation and save, the in-memory state is lost and the DB has the OLD state. On restart, `restoreNodeStateMap` reloads the old state and the SMA buffer / rate-limiter / delay timer is silently reset. Reinforces E6 / RACE25 / REC22 — the framing is "crash-loss of in-flight tick state."
- [CACHE4] **NEW** **L1** `apps/api/src/executor/order-intent-processor.ts:74-127` — `claimIntentStatus()` updates the DB (intent → `risk_check`) and the orchestrator then dispatches risk check via the execution gate. If the gate is deactivated between the DB claim and the dispatch (concurrent `Blueprints.stop`), the intent sits in `risk_check` forever with no handler. Already racy via O20 / RACE17 — CACHE framing is "stale gate state vs. fresh DB state."
- [CACHE5] **NEW** **L2** `apps/api/src/executor/polymarket-data-client.ts:21-56` — VERIFIED via cross-ref with REC11/EFF11/O19: circuit breaker half-open state resets `failures` to threshold-1 on success, but if the next call fails, the breaker re-opens with the OLD `openUntil` timestamp, creating an effective 60s+ blackout instead of the intended 30s. Already REC11; CACHE framing is "stale circuit-breaker timestamp on partial recovery."
- [CACHE6] **NEW** **L2** `apps/api/src/engine/orchestrator.ts:26,39-87` — In a multi-process deploy (which the architecture aspires to but doesn't yet support), the per-process `blueprints: Map<string, RegisteredBlueprint>` is a per-instance cache. A rolling deploy with two instances has no shared invalidation; instance A's tick can write nodeStateMap that instance B never sees. Compounds with TENANT3 (tick fanout across users) and AI agent's concurrency claims.
- [CACHE7] **NEW** **L2** `apps/api/src/engine/orchestrator.ts:93-100`, `apps/api/src/engine/postgres-state-store.ts:52-65`, `apps/api/src/handlers/blueprint-handlers.ts:116-135` — When a blueprint definition is edited (a node renamed or deleted), the saved `nodeStateMap` in `node_states` JSONB still contains the old node-name keys. On re-deploy, `restoreNodeStateMap` rehydrates orphaned keys; subsequent ticks write to stale entries. Either prune `nodeStateMap` against the new definition's node list at load, or clear it on definition change. Reinforces A30 / A54.
- [CACHE8] **NEW** **L2** `apps/api/src/handlers/blueprint-stream.ts:48-54`, `apps/api/src/engine/event-bus.ts:7-46` — SSE snapshot returns `sanitizeNodeStates(current.nodeStates)` from the DB, but if the blueprint was just registered and `restoreNodeStateMap` is still in flight, the in-memory map is empty while the snapshot reflects the DB. The first tick after the SSE connects then runs against fresh in-memory state and the client sees a state-jump. Await `restoreNodeStateMap` before announcing readiness.
- [CACHE9] **NEW** **L2** `apps/api/src/engine/event-bus.ts:7-46` — EventBus history is in-memory only. On server restart, the 200-event buffer is lost. A reconnecting SSE client gets only DB-derived snapshot + future events; the events that fired between blueprint deploy and the restart are gone. Persist a tail to DB or include the recent event window in the snapshot. (Reinforces A19 / A48.)
- [CACHE10] **NEW** **L2** `apps/web/src/components/deploy/use-blueprint-stream.ts:104-106` — On SSE reconnect, the frontend calls `setEvents([])` to clear local history, then receives the snapshot+replay. If the disconnect happened mid-snapshot processing, events emitted between the original snapshot send and the disconnect are LOST: not in EventBus (already replayed) and not in the client (cleared). Use cursor-based replay instead of buffer reset.
- [CACHE11] **NEW** **L2** `apps/web/src/components/market-picker.tsx:56-72` — Top-markets query has `staleTime: 30_000`; user sees a market that resolved to NO 25s ago and selects it for a new blueprint. Polymarket market state can change in seconds. Lower staleTime to 5s for market-picker queries or hash-based revalidate.
- [CACHE12] **NEW** **L2** `apps/web/src/contexts/blueprints-context.tsx:78-93` — `renameMutation` and `removeMutation` invalidate `queryKeys.blueprints.all` (= `['blueprints']`), which DOES match `['blueprints', id]` by prefix (correcting the agent claim). Genuine issue: list-page name updates immediately, but the *detail-page* `useBlueprint(id)` doesn't refetch until the user re-navigates because the `setQueryData` optimistic update path doesn't touch `blueprints.detail(id)`. Add explicit `setQueryData(queryKeys.blueprints.detail(id), ...)` in `onMutate`.
- [CACHE13] **NEW** **L2** `apps/web/src/components/deploy/use-blueprint-stream.ts:158-213` — Reinforces PERF4 / PERF9. CACHE-specific framing: `latestEventsRef` and `pendingIntentIdsRef` carry stale data across reconnects, biasing the "is run done?" computation.
- [CACHE14] **NEW** **L2** `apps/api/src/engine/postgres-effect-handler.ts:223-241` — Reinforces TENANT6 / RACE25 / E13. CACHE framing: `userIdCache` keyed only by blueprintId means a re-created blueprint with the same ID under a different user reads the wrong cached userId. FIFO eviction also drops recently-used entries.
- [CACHE15] **NEW** **L2** `apps/api/src/executor/polymarket-data-client.ts:63-96` — Reinforces REC12. `withRetry()` returns hardcoded fallbacks (empty array, 0) on circuit-open instead of throwing. The risk engine and snapshot collector cannot distinguish "API down" from "user has no positions / zero balance." Trading decisions proceed on silent fallback data.
- [CACHE16] **NEW** **L2** `apps/api/src/engine/snapshot-collector.ts:188-200` — Polymarket position/balance is fetched fresh on every snapshot interval with no short-TTL cache, so a 503 during a snapshot run produces `action: 'skip'` and creates a 30-min hole in portfolio history. Cache the most-recent successful response with a 5-min TTL and use it as a fallback (with explicit "stale" marker).
- [CACHE17] **NEW** **L2** `apps/api/src/handlers/blueprint-handlers.ts:120-126` — Reinforces A30. Setting `nodeStates: null` in DB on draft transition does NOT clear the orchestrator's in-memory `nodeStateMap`. Re-deploying the draft resurrects stale state. CACHE framing is "DB-cache and memory-cache desynced on contract-write."
- [CACHE18] **NEW** **L2** `apps/web/src/components/nodes/node-registry.ts` — Frontend `node-registry` is bundled into the SPA and loaded once. If the backend ships a new node type or schema, the frontend's registry is stale until the user reloads. Either fetch the registry from the backend at startup or version-gate at deploy time.
- [CACHE19] **NEW** **L3** `apps/api/src/engine/postgres-effect-handler.ts:238-241` — Reinforces E13. FIFO (vs LRU) eviction at 500 entries is suboptimal: a hot blueprint can be evicted because it was registered first. Use `Cache.make` with TTL+capacity (cf. EFF4).
- [CACHE20] **NEW** **L3** `apps/api/src/engine/event-bus.ts:7-20` — Reinforces A19. 200-event-per-blueprint cap × N blueprints = unbounded memory across blueprint count. Add age-based eviction in addition to count.
- [CACHE21] **NEW** **L3** `apps/api/src/executor/polymarket-data-client.ts:21-56` — Reinforces O19. `circuits` Map grows unbounded as new endpoint URLs are seen; entries never removed.
- [CACHE22] **NEW** **L3** `apps/web/src/hooks/queries/keys.ts:14`, `apps/web/src/hooks/queries/use-portfolio.ts:32-44` — `queryKeys.portfolio.orders(params)` includes the params object as part of the key. If a caller passes an inline literal `{ status: 'filled' }`, every render creates a new object reference, defeating cache dedup. Either normalize to a stable JSON string or document a `useMemo`-the-params requirement.
- [CACHE23] **NEW** **L3** `apps/web/src/contexts/blueprints-context.tsx:116-146` — Optimistic insert on `create()` uses a client-generated UUID; no idempotency token in the request. A double-click that generates the same UUID twice (vanishingly unlikely with `crypto.randomUUID()` but possible with `Math.random`-based generators) overwrites the first attempt's optimistic state. Use `crypto.randomUUID()` and add a server-side idempotency check on the UUID. Reinforces A53.

---

## Error Boundary / Error UX (ERR) — Round 24

Scope: React error boundaries, loading states, fallback UX, retry paths, auth error routing, network offline detection. Distinct from existing `F` (general frontend) — this block is the user-facing error recovery surface.

- [ERR1] **NEW** **L2** `apps/web/src/routes/__root.tsx:60-65` — `<Suspense fallback={null}>` wrapping `<ClientProviders>`. If the dynamic import fails or Privy init hangs, user sees blank white screen with no recovery. Reinforces PRIVY9.
- [ERR2] **NEW** **L2** `apps/web/src/routes/__root.tsx` — No global `<ErrorBoundary>` wrapping `<Outlet>`. Unhandled throws in any route cause a white screen of death. Reinforces F13 and LIB20.
- [ERR3] **NEW** **L2** `apps/web/src/lib/api-client.ts:44-62` — `apiFetch` throws generic errors with no retry logic. No distinction between 401/403/500. Expired auth won't redirect to login. Reinforces F15.
- [ERR4] **NEW** **L2** `apps/web/src/routes/__root.tsx` — No 404/not-found route handler. Reinforces LIB20.
- [ERR5] **NEW** **L2** `apps/web/src/lib/cached-fetch.ts:46-72` — 10-second timeout with no user indication when stalled.
- [ERR6] **NEW** **L2** `apps/web/src/lib/api-config.ts` — Polymarket WebSocket URLs hardcoded. WS connection failure provides no fallback display.
- [ERR7] **NEW** **L2** `apps/web/src/lib/cached-fetch.ts:56-71` — No `navigator.onLine` check. Offline browser gets "API error: 0" instead of "You're offline."
- [ERR8] **NEW** **L3** `apps/web/src/components/auth/login-form.tsx:60-64` — Login error message is generic with no detail on failure type.
- [ERR9] **NEW** **L3** `apps/web/src/components/auth/login-form.tsx:8-20` — No loading state while Privy `ready` is false.
- [ERR10] **NEW** **L3** `apps/web/src/components/auth/login-form.tsx:115-125` — "Resend code" button has no loading/success/failure feedback.
- [ERR11] **NEW** **L3** `apps/web/src/components/auth/login-form.tsx:22-28` — `sendCode()` has no visible error handling. Silent failure.
- [ERR12] **NEW** **L3** `apps/web/src/lib/cached-fetch.ts:67` — `res.json()` failure throws cryptic JSON parse error. No fallback.
- [ERR13] **NEW** **L3** `apps/web/src/lib/api-client.ts:16-38` — Token getter errors swallowed. No backoff on retry. Rapid failures hammer endpoint.
- [ERR14] **NEW** **L4** `apps/web/src/components/landing/blueprint-showcase.tsx:162-189` — ReactFlow showcase has no error boundary. Malformed data blanks it.
- [ERR15] **NEW** **L4** `apps/web/src/routes/architecture.tsx:62-75` — Mermaid error shown permanently. No dismiss or retry.

---

## API Contract Drift (CONTRACT) — Round 24

Scope: schema-implementation-client mismatches across the three-layer contract surface.

- [CONTRACT1] **NEW** **L2** `packages/shared/src/api/auth-api.ts:10,15` — Auth `onboard` and `onboardingStatus` endpoints return `S.Unknown`. Reinforces H5.
- [CONTRACT2] **NEW** **L2** `apps/api/src/handlers/auth-handlers.ts:49,57` — Handlers cast to `unknown` explicitly for these endpoints.
- [CONTRACT3] **NEW** **L2** `apps/api/src/handlers/portfolio-handlers.ts:132,210` — Portfolio `positions` returns `[]` and `balance` returns zeroed defaults when user not onboarded. Silent degradation.
- [CONTRACT4] **NEW** **L2** `apps/api/src/handlers/portfolio-handlers.ts:116` — `todayPnl` computed against UTC midnight with no timezone documentation. Reinforces TIME7.
- [CONTRACT5] **NEW** **L2** `apps/api/src/handlers/risk-rules-handlers.ts:11` — `toResponse` converts numeric strings to numbers. Reinforces H32.
- [CONTRACT6] **NEW** **L2** `apps/api/src/handlers/telegram-handlers.ts:69` — `payload.event` has no enum constraint in schema. Invalid events fall through silently.
- [CONTRACT7] **NEW** **L2** `apps/api/src/handlers/portfolio-handlers.ts:194` — `fillPrice: Number(r.fillPrice)` can return NaN but schema allows `S.NullOr(S.Number)`.
- [CONTRACT8] **NEW** **L3** `packages/shared/src/api/wallet-api.ts:12,23` — `cashFlows` and `netDeposits` missing from `walletEffects` in `effect-api.ts`.
- [CONTRACT9] **NEW** **L3** `packages/shared/src/api/schemas.ts:157` — `OrderIntent.side` is `S.String` instead of `S.Literal('buy', 'sell')`. Reinforces SHARED19.
- [CONTRACT10] **NEW** **L3** `apps/api/src/handlers/health-handlers.ts:26` — Health `ready` returns unspecified string values in `checks`.
- [CONTRACT11] **NEW** **L3** `packages/shared/src/api/backtest-api.ts:9` — Backtest `run` doesn't declare validation errors in schema.

---

## Dependency Audit (DEPS) — Round 24

Scope: version drift, unused deps, supply chain risks.

- [DEPS1] **NEW** **L3** `apps/api/package.json` — `ethers@^5` with no minor/patch pin. Reinforces FIN2.
- [DEPS2] **NEW** **L3** `apps/api/package.json` — `@polymarket/builder-*` packages are pre-1.0 with no semver guarantees. Reinforces POLY1/POLY4.
- [DEPS3] **NEW** **L3** `apps/web/package.json` — `nitro: 3.0.260311-beta` in production.
- [DEPS4] **NEW** **L4** Root `package.json` — `zustand@^5.0.12` in root but only used by web. Should be local.
- [DEPS5] **NEW** **L4** `apps/web/package.json` — `buffer@^6.0.3` polyfill may be unnecessary.
- [DEPS6] **NEW** **L4** Root `devDependencies` — caret ranges for critical build tools.
- [DEPS7] **NEW** **L4** `apps/api/package.json` — Both `pg` and `postgres` present. Dual DB drivers.

---

## State Machine Correctness (SM) — Round 24

- [SM1] **NEW** **L2** `apps/api/src/executor/order-intent-processor.ts:342-347` — On restart, `risk_check` intents reverted to `pending`. CAS-guarded but backward transition is non-monotonic. Downgraded from agent L1 (recovery concern, not money loss — partially tracked as REC3/REC8).
- [SM2] **NEW** **L4** `apps/api/src/executor/order-execution-attempts.ts:175` — `markAttemptFilled` WHERE accepts both `submitting`/`reconciling`. CAS-atomic. Downgraded from agent L1.
- [SM3] **NEW** **L2** `apps/api/src/db/schema.ts:16` — No CHECK on `onboarding_status`. Reinforces D34.
- [SM4] **NEW** **L2** `apps/api/src/engine/postgres-effect-handler.ts:152-155` — `onCompleted` no guard on current status. Reinforces RACE12/E1.
- [SM5] **NEW** **L2** `apps/api/src/engine/postgres-effect-handler.ts:146-149` — `onCompleted` deactivates gate before DB update. If update fails, blueprint stuck.
- [SM6] **NEW** **L3** `apps/api/src/handlers/blueprint-handlers.ts:359-362` — Can't stop blueprint in 'error' state.
- [SM7] **NEW** **L3** `apps/api/src/engine/postgres-effect-handler.ts:162-167` — `failOpenIntentsForBlueprint` shows wrong reason on error.

---

## SSE Contract Stability (SSE) — Round 24

- [SSE1] **NEW** **L2** `apps/api/src/engine/postgres-effect-handler.ts:48-54` — `node_fired` event sends `states: {}` always empty. Reinforces CACHE8.
- [SSE2] **NEW** **L2** `apps/web/src/components/deploy/use-blueprint-stream.ts:176-188` — `blueprint_completed` doesn't wait for pending orders.
- [SSE3] **NEW** **L2** `apps/web/src/components/deploy/use-blueprint-stream.ts:189-211` — Duplicate order outcome handling in pre/post terminal paths.
- [SSE4] **NEW** **L2** `apps/web/src/components/deploy/use-blueprint-stream.ts:6-20`, `deploy-panel.tsx:8-22` — `hasPendingOrderOutcomes` duplicated. Reinforces F62.
- [SSE5] **NEW** **L3** `apps/web/src/components/deploy/use-blueprint-stream.ts:212-214` — Unknown event types silently appended.
- [SSE6] **NEW** **L3** `apps/web/src/components/deploy/use-blueprint-stream.ts:215-217` — JSON parse errors silently dropped.
- [SSE7] **NEW** **L4** `apps/web/src/components/deploy/use-blueprint-stream.ts:35` — 100ms reconnect delay with no backoff.

---

## Effect HttpMiddleware Patterns (HONO→MIDDLEWARE) — Round 24

- [HONO1] **NEW** **L4** `apps/api/src/handlers/clickhouse-handlers.ts:49` — Agent claimed SQL injection. VERIFIED WRONG: `bucket` from server-side ternary, user input parameterized. Downgraded. Pattern fragile but safe.
- [HONO2] **NEW** **L2** `apps/api/src/server.ts:66-77` — No global `onError` handler. Effect.orDie defects leak stack traces. Reinforces A3/EFF13.
- [HONO3] **NEW** **L2** `apps/api/src/server.ts:61-64` — CORS with empty-string-after-split risk. Reinforces S14/AUTHZ8.
- [HONO4] **NEW** **L2** `apps/api/src/handlers/auth-layer.ts:50-55` — `header.slice(7)` assumes Bearer prefix. Edge-case auth bypass.
- [HONO5] **NEW** **L2** `apps/api/src/server.ts:95-106` — Graceful shutdown doesn't drain requests. Reinforces A29/D10/PROD7.
- [HONO6] **NEW** **L3** `apps/api/src/server.ts:61-64` — Missing security headers. Reinforces S4/S5.
- [HONO7] **NEW** **L3** `apps/api/src/server.ts:75` — No body size limits. DoS vector.
- [HONO8] **NEW** **L3** `apps/api/src/handlers/backtest-handlers.ts:33-39` — No date string validation. Invalid Date becomes NaN.
- [HONO9] **NEW** **L4** `apps/api/src/server.ts:61-76` — No request ID / correlation ID. Reinforces OBS1.

---

## Deposit / Withdrawal Fund Flows (FUND) — Round 24

- ~~[FUND1] **NEW** **L4** `apps/api/src/auth/usdc-swap.ts:80-95` — Agent claimed TOCTOU swap lock race. VERIFIED WRONG: `UPDATE...WHERE...RETURNING` is atomic. Downgraded. [PRUNED-REMOVED]~~
- [FUND2] **NEW** **L2** `apps/api/src/handlers/wallet-handlers.ts:13-22` — Withdrawal type never populated. `netDeposits` incomplete. Reinforces FIN13.
- [FUND3] **NEW** **L2** `apps/api/src/executor/order-executor.ts:277-282` — No balance validation before submission. Reinforces RISK1.
- [FUND4] **NEW** **L3** `apps/api/src/engine/deposit-sync.ts:232-233` — 1-hour deposit sync interval. Users wait up to 60 min.
- [FUND5] **NEW** **L4** `apps/api/src/engine/deposit-sync.ts:28-30` — Hardcoded USDC addresses. Reinforces A25/H51.
- [FUND6] **NEW** **L4** `apps/api/src/db/schema.ts:264` — Unique (userId, txHash) doesn't handle null txHash.

---

## Accessibility (A11Y) — Round 24

Scope: WCAG 2.1 AA compliance. New category.

- [A11Y1] **NEW** **L2** `apps/web/src/components/blueprint-studio/studio.tsx:896-1008` — ReactFlow canvas lacks `aria-label`. No keyboard navigation. WCAG 2.1.1.
- [A11Y2] **NEW** **L2** `apps/web/src/routes/__root.tsx:34` — Missing skip-to-main-content link. WCAG 2.4.1.
- [A11Y3] **NEW** **L2** `apps/web/src/components/blueprint-studio/context-menu.tsx:204-212` — Search input has no `aria-label`. WCAG 1.3.1.
- [A11Y4] **NEW** **L2** `apps/web/src/components/ui/input-otp.tsx:37-54` — OTP slots are divs with no aria-label. Screen readers can't announce slot position.
- [A11Y5] **NEW** **L2** `apps/web/src/components/nodes/base-node.tsx:42-80` — Selected node indicator visual-only. No `aria-selected`. WCAG 4.1.2.
- [A11Y6] **NEW** **L2** `apps/web/src/components/blueprint-studio/deploy-sidebar.tsx:37-114` — Status badge no accessible role. WCAG 4.1.2.
- [A11Y7] **NEW** **L2** `apps/web/src/components/blueprint-studio/empty-canvas.tsx:45-63` — Editable name input lacks `aria-label`.
- [A11Y8] **NEW** **L2** `apps/web/src/components/blueprint-studio/deploy-sidebar.tsx:91-97` — Push button icon-only, no `aria-label`.
- [A11Y9] **NEW** **L2** `apps/web/src/components/nodes/output-node.tsx:60-84` — Sparkline SVG no `role="img"` or `aria-label`. WCAG 1.1.1.
- [A11Y10] **NEW** **L3** `apps/web/src/styles.css:131-195` — No `prefers-reduced-motion`. All animations run regardless. WCAG 2.3.3.
- [A11Y11] **NEW** **L3** `apps/web/src/components/market-picker.tsx:81-154` — Popover trigger lacks `aria-expanded`.
- [A11Y12] **NEW** **L3** `apps/web/src/components/nodes/base-node.tsx:95-113` — HandleLabel tooltip mouseover-only. No keyboard equivalent. WCAG 1.4.13.
- [A11Y13] **NEW** **L3** `apps/web/src/styles.css:114-126` — Focus outline removed for `[data-slot]` elements. WCAG 2.4.7.
- [A11Y14] **NEW** **L3** `apps/web/src/components/blueprint-studio/studio.tsx:1042-1059` — Status banner no `role="alert"` or `aria-live`.
- [A11Y15] **NEW** **L3** `apps/web/src/components/blueprint-studio/studio.tsx:1098-1115` — Edge mode toggles lack `aria-pressed`.
- [A11Y16] **NEW** **L4** `apps/web/src/components/blueprint-studio/context-menu.tsx:129-149` — Results not in `<ul>`/`<li>`. WCAG 1.3.1.
- [A11Y17] **NEW** **L4** `apps/web/src/components/auth/login-form.tsx:38-90` — Error messages visual-only. No `aria-live`.
- [A11Y18] **NEW** **L4** `apps/web/src/components/ui/popover.tsx:41-54` — Popover no `aria-label`.

---

## Env Var / Config Validation (CONFIG) — Round 24

- [CONFIG1] **NEW** **L2** `apps/api/src/config/env.ts:40-41` — `ALCHEMY_API_KEY` optional but deposit-sync throws if missing.
- [CONFIG2] **NEW** **L2** `apps/api/fly.toml:11-12` — `NODE_ENV=production` in fly.toml but env.ts defaults to development.
- [CONFIG3] **NEW** **L2** `apps/bot/src/config/env.ts:12-13` — Telegram secrets required in bot, optional in API. Reinforces BOT13.
- [CONFIG4] **NEW** **L3** `apps/api/src/config/env.ts:37-39` — `POLYGON_RPC_URL` defaults to public RPC without validation. Reinforces CHAIN6.
- [CONFIG5] **NEW** **L3** `turbo.json:8` — Build env cache missing RPC/Alchemy/ClickHouse keys.
- [CONFIG6] **NEW** **L3** `apps/api/src/config/env.ts:51` — `ANTHROPIC_API_KEY` optional, never used. Dead config. Reinforces S20.
- [CONFIG7] **NEW** **L4** `.env.example:21` — `CREDENTIALS_ENCRYPTION_KEY` generation command should specify hex encoding.
- [CONFIG8] **NEW** **L4** `.env.example:33` — `TELEGRAM_WEBHOOK_SECRET` format/length undocumented.
- [CONFIG9] **NEW** **L2** `apps/bot/src/config/env.ts:9,13` vs `apps/api/src/config/env.ts:13` — PORT defaults conflict (4200 vs 4100).

---

## CHAT — AI Chat System (Round 28, branch audit)

Scope: `apps/api/src/handlers/chat-*.ts`, `apps/web/src/components/chat/`, MCP integration, system prompt, session persistence. Branch `feat/ai-chat-agent` — unreviewed until now.

- [CHAT1] **NEW** **L1** `apps/api/src/handlers/chat-mcp.ts:8` — Blueprints MCP server at hardcoded `http://localhost:4201/mcp` with no auth header and no user identity propagation. Single unauthenticated connection shared across all tenants.
- [CHAT2] **NEW** **L1** `apps/api/src/handlers/chat-mcp.ts:401-483` — MCP clients are process-wide singletons shared across all user requests. Any state/session/rate budget at the MCP server is cross-tenant.
- [CHAT3] **NEW** **L1** `apps/api/src/handlers/chat-stream.ts:137-186` — `streamText` started without AbortSignal. Client disconnect does NOT cancel generation or in-flight MCP tool calls (including paid/real-money ones).
- [CHAT4] **NEW** **L1** `apps/api/src/handlers/chat-stream.ts:64-71` — `chatBodySchema.messages` uses `.passthrough()`. Client can inject fabricated prior `tool-result` claiming a trade succeeded, confusing the model.
- [CHAT5] **NEW** **L1** `apps/api/src/handlers/chat-stream.ts:118` — Raw body bypasses zod parse and is fed directly to `convertToModelMessages`. Validation is for type safety only, not filtering.
- [CHAT6] **NEW** **L1** `apps/api/src/handlers/chat-stream.ts:139,173-176` — User-supplied `blueprintState` concatenated into system prompt verbatim with no escaping/length cap. Prompt injection via node labels.
- [CHAT7] **NEW** **L1** `apps/api/src/handlers/chat-mcp.ts:383` — `env: { ...process.env, EXA_API_KEY }` passes entire API-server process env into spawned `npx exa-mcp-server`. Full secrets exfiltration on package compromise.
- [CHAT8] **NEW** **L1** `apps/api/src/handlers/chat-mcp.ts:352-354,381-382` — `npx -y @carbon-copy/polymarket-mcp` and `npx -y exa-mcp-server` — unpinned package fetch at runtime. Supply chain attack vector.
- [CHAT9] **NEW** **L1** `apps/api/src/handlers/chat-system-prompt.ts:154-158` — System prompt documents real-money order placement via outputNode with no server-side confirmation gate before blueprint activation.
- [CHAT10] **NEW** **L2** `apps/api/src/handlers/chat-stream.ts:191-223` — `onFinish` DB write is fire-and-forget. DB failure → user sees "completed" stream but messages are lost.
- [CHAT11] **NEW** **L2** `apps/api/src/handlers/chat-stream.ts:192-197` — `onFinish` update doesn't check `returning()` for rows affected. Concurrent session delete silently matches zero rows; messages lost.
- [CHAT12] **NEW** **L2** `apps/api/src/handlers/chat-sessions.ts:182-184` — `createSession` returns inconsistent shape between created vs reused session (reused omits `userId`, `blueprintId`, `title`, timestamps).
- [CHAT13] **NEW** **L2** `apps/api/src/handlers/chat-stream.ts:117,192` — `sessionId` trusted from request body; not pre-validated to belong to `user.userId` before `streamText` starts.
- [CHAT14] **NEW** **L2** `apps/api/src/handlers/chat-stream.ts:143-178` — `prepareStep` re-computes `systemPrompt(updatedState)` per step but still prepends initial `blueprintState`. Duplicate/contradictory node state in prompt.
- [CHAT15] **NEW** **L2** `apps/api/src/handlers/chat-state-tracker.ts:36` — Error check only handles top-level `status: 'error'`; nested structured errors in MCP envelopes are missed.
- [CHAT16] **NEW** **L2** `apps/api/src/handlers/chat-sessions.ts:219-221` — `MAX_MESSAGES_SIZE` checked in save handler but `chat-stream.ts:onFinish` writes with NO size check. Can silently write >512KB.
- [CHAT17] **NEW** **L2** `apps/api/src/handlers/chat-mcp.ts:311-395` — Client getter functions are non-atomic. Concurrent requests can each create and leak an MCPClient (no `close()`).
- [CHAT18] **NEW** **L2** `apps/api/src/handlers/chat-mcp.ts:465` — Polymarket tool allowlist filter is name-collision fragile. New tool names not captured at first connect bypass the filter.
- [CHAT19] **NEW** **L2** `apps/api/src/handlers/chat-sessions.ts:117-132` — Malformed session messages silently dropped on load with only a warn log; no user-facing indication of history loss.
- [CHAT20] **NEW** **L3** `apps/api/src/handlers/chat-stream.ts:36,50-55` — In-memory `rateLimitMap` is process-local; real limit = `instances × 10/min`. Lost on restart.
- [CHAT21] **NEW** **L3** `apps/api/src/handlers/chat-stream.ts:20,106-108` — Daily budget checked before but incremented after `onFinish`. User at 499k can start unlimited parallel streams.
- [CHAT22] **NEW** **L3** `apps/api/src/handlers/chat-stream.ts:142` — `stopWhen: stepCountIs(15)` has no token-based stop. 15 tool-call steps can burn entire daily budget.
- [CHAT23] **NEW** **L3** `apps/api/src/handlers/chat-mcp.ts:401-483` — `getMCPTools` returns shared mutable `cachedTools` passed to `streamText`. Mid-stream mutation causes inconsistent tool set.
- [CHAT24] **NEW** **L3** `apps/api/src/handlers/chat-stream.ts:83` — No overall timeout on streamText. Stuck MCP tool hangs connection indefinitely.
- [CHAT25] **NEW** **L3** `apps/api/src/handlers/chat-followups.ts:77-90` — Follow-ups calls full Anthropic `generateObject` roundtrip with no rate limit, no budget check, no cache.
- [CHAT26] **NEW** **L3** `apps/api/src/handlers/chat-sessions.ts:326-336` — `generateSessionTitle` has no rate limit or budget check.
- [CHAT27] **NEW** **L3** `apps/web/src/components/chat/blueprint-chat.tsx:330-340` — `MutationObserver(childList, subtree, characterData)` fires on every streamed character; expensive.
- [CHAT28] **NEW** **L3** `apps/web/src/components/chat/blueprint-chat.tsx:238-256` — `useEffect` has `Set` in deps (unstable identity); re-fires on every Set rewrite.
- [CHAT29] **NEW** **L3** `apps/web/src/components/chat/blueprint-chat.tsx:401-409` — `_handleRetry` is dead code. UI has no retry for failed streams.
- [CHAT30] **NEW** **L3** `apps/web/src/components/chat/blueprint-chat.tsx:265` — `setTimeout(800ms)` with no cleanup; fires after unmount on stale closure.
- [CHAT31] **NEW** **L3** `apps/web/src/hooks/use-chat-session-manager.ts:126-146` — Save/title effect has eslint-disable hiding real deps; stale closure risk.
- [CHAT32] **NEW** **L3** `apps/api/src/handlers/chat-stream.ts:82-84` — Returns 503 "AI not configured" after resolving user; wasted DB hit and minor info leak.
- [CHAT33] **NEW** **L3** `apps/api/src/handlers/chat-followups.ts:50` — Returns 401 with body `{suggestions: []}`. Inconsistent status/body pattern.
- [CHAT34] **NEW** **L4** `apps/api/src/handlers/auth-layer.ts:56` — `(privyUser as any)?.linked_accounts` — unsafe cast bypasses Privy SDK types.
- [CHAT35] **NEW** **L4** `apps/api/src/handlers/chat-stream.ts:148,165` — Pervasive `as Record<string, unknown>` casts on tool input/output. Should use per-tool zod schemas.
- [CHAT36] **NEW** **L4** `apps/api/src/handlers/chat-state-tracker.ts:43-46` — Every tracker branch uses `as string`/`as Record<string, unknown>` without validation.
- [CHAT37] **NEW** **L4** `apps/api/src/handlers/chat-mcp.ts:15-17` — Module-level mutable state (cachedTools, toolsCachedAt, 3 clients). Untestable.
- [CHAT38] **NEW** **L4** `apps/api/src/handlers/chat-stream.ts:50-55` — `setInterval().unref()` at module load; Node-only side effect.
- [CHAT39] **NEW** **L4** `apps/api/src/handlers/chat-system-prompt.ts:88-99` — `cachedStaticPrompt` module singleton; hot-reload won't refresh.
- [CHAT40] **NEW** **L4** `apps/web/src/hooks/use-chat-tools.ts:9-40` — `KNOWN_CONFIG_KEYS` manual allowlist duplicated from shared node specs. Drift-prone.
- [CHAT41] **NEW** **L4** `apps/web/src/hooks/use-chat-tools.ts:313-528` — `applyToolCallsFromMessages` is dead export-code, 200+ lines.
- [CHAT42] **NEW** **L4** `apps/api/src/handlers/chat-mcp.ts:311-336` — Health check via `listTools({timeout:3000})` on every request adds up to 3s to critical path.
- [CHAT43] **NEW** **L4** `apps/web/src/components/chat/chat-tool-activity.tsx:8-15` — Four parallel maps (SEARCH_TOOLS/ACTIVE_VERBS/DONE_VERBS/NOUNS) keyed on tool name. Drift-prone.

---

## WAIT — Waitlist System (Round 28, branch audit)

Scope: `apps/api/src/handlers/waitlist-*.ts`, `apps/api/src/emails/waitlist-*.tsx`, `apps/web/src/routes/waitlist.tsx`, OTP/session/email delivery.

- [WAIT1] **NEW** **L1** `apps/api/src/handlers/auth-layer.ts:102-104` — Waitlist gate bypass: grandfathered for any user with `walletAddress`. Once onboarded, gate permanently allows even if waitlist approval is revoked.
- [WAIT2] **NEW** **L1** `apps/api/src/handlers/auth-layer.ts:86-105` — Waitlist gate keyed on user-writable email. A pending user can call `onboard` with an approved user's email and gain full access.
- [WAIT3] **NEW** **L2** `apps/api/src/handlers/waitlist-handlers.ts:117,192` — Rate-limit key uses `x-forwarded-for` unvalidated. Attacker sends random header per request → unlimited.
- [WAIT4] **NEW** **L2** `apps/api/src/handlers/waitlist-handlers.ts:118` — Rate limiter is in-memory `Map`; limits don't apply across multiple workers/instances.
- [WAIT5] **NEW** **L2** `apps/api/src/handlers/waitlist-handlers.ts:144,168` — OTP regenerated on every join attempt for unverified emails with no cap. Lets attacker burn legit OTP and spam inbox.
- [WAIT6] **NEW** **L2** `apps/api/src/handlers/waitlist-handlers.ts:209-218` — Per-entry OTP lockout at 5 attempts CLEARS the OTP. Attacker OTP-DoS: 5 invalid attempts locks victim out.
- [WAIT7] **NEW** **L2** `apps/api/src/handlers/waitlist-session.ts:14-31` — `sessionToken` is UUIDv4 in localStorage with no expiry, no rotation on verify, no revocation list.
- [WAIT8] **NEW** **L2** `apps/api/src/handlers/waitlist-handlers.ts:153,179` — `sessionToken` not rotated on re-verification. Compromised pre-verification tokens stay valid forever.
- [WAIT9] **NEW** **L2** `apps/api/src/handlers/waitlist-handlers.ts:249-271` — Referral credit check is non-transactional. Two concurrent referees verifying same referrer can both pass `refCount < MAX_REFERRALS`.
- [WAIT10] **NEW** **L2** `apps/api/src/handlers/waitlist-handlers.ts:253` — `MAX_REFERRALS = 10` check is racy; no DB-level enforcement.
- [WAIT11] **NEW** **L2** `apps/api/src/db/schema.ts:359` — `referredById` is `uuid` but has NO foreign key. Dangling references after delete.
- [WAIT12] **NEW** **L2** `apps/api/src/db/schema.ts:381-397` — `waitlistTaskCompletions.taskType` is freeform text. Client can send any taskType.
- [WAIT13] **NEW** **L2** `apps/web/src/components/waitlist/waitlist-dashboard.tsx:46-59`, `apps/api/src/handlers/waitlist-handlers.ts:286-317` — Task verification is client-asserted. Anyone can claim all task points by calling the endpoint. Trivially gameable.
- [WAIT14] **NEW** **L2** `apps/api/src/utils/waitlist-email.ts:21-35` — No retry, no Resend idempotency key. Transient failure silently drops approval email.
- [WAIT15] **NEW** **L2** `apps/api/src/utils/waitlist-email.ts:22-25` — When `RESEND_API_KEY` unset, OTP send silently returns success. User never gets code; stuck UX.
- [WAIT16] **NEW** **L2** `apps/api/src/emails/waitlist-approved.tsx` — No unsubscribe link, no physical address, no List-Unsubscribe header. Marketing-flavored. CAN-SPAM/GDPR risk.
- [WAIT17] **NEW** **L2** `apps/api/src/emails/waitlist-otp.tsx:12-14` — `Preview` text includes OTP code. iOS/Gmail surface preview on lockscreen → OTP leak.
- [WAIT18] **NEW** **L2** `apps/api/src/handlers/waitlist-handlers.ts:178` — `WaitlistConflict({ message: 'Already on the waitlist' })` enables email enumeration.
- [WAIT19] **NEW** **L3** `apps/api/src/db/schema.ts:367` — `approved` boolean has no `rejected` state. Admin can only delete (irreversible).
- [WAIT20] **NEW** **L3** `apps/api/src/handlers/waitlist-handlers.ts:38-50` — `computePosition` is O(n) `count(*)` on every status fetch (polled every 30s per client).
- [WAIT21] **NEW** **L3** `apps/api/src/utils/waitlist-email.ts:44` — Approval link puts email in URL query param. Leaks into browser history, referer, link previews.
- [WAIT22] **NEW** **L3** `apps/api/src/utils/waitlist-email.ts:21,38` — No bounce/suppression handling. No Resend webhook handler.
- [WAIT23] **NEW** **L3** `apps/web/src/routes/index.tsx:100-104` — On 409 conflict, frontend advances to OTP screen. User who mistyped another user's email gets stuck.
- [WAIT24] **NEW** **L3** `apps/api/src/handlers/waitlist-handlers.ts:225-227` — Expired OTP returns generic error. UI shows "Invalid code" with no hint to request new code.
- [WAIT25] **NEW** **L3** `apps/api/src/handlers/waitlist-handlers.ts:230-234` — Timing-safe OTP compare is partially undercut by early length/null short-circuit branches.
- [WAIT26] **NEW** **L3** `apps/api/src/utils/waitlist-email.ts:10-13` — OTP ~19.7 bits entropy with modulo bias. Combined with OTP-clear-on-lockout = DoS primitive.
- [WAIT27] **NEW** **L3** `apps/web/src/components/waitlist/waitlist-dashboard.tsx:46-59` — `visibilitychange` listener leaks on repeated clicks; fires on any tab change.
- [WAIT28] **NEW** **L3** `apps/api/src/handlers/waitlist-handlers.ts:86-107` — `buildResponse` runs 4 sequential queries per status call × 30s polling × N users.
- [WAIT29] **NEW** **L3** `apps/api/src/handlers/waitlist-handlers.ts:34-36` — `generateCode` slices UUID to 8 hex chars. Collisions likely ~65k codes; no retry on unique conflict.
- [WAIT30] **NEW** **L3** `apps/api/src/handlers/waitlist-handlers.ts:193-195` — IP-based OTP verify rate limit returns fake "invalid OTP" on 429. Client can't back off.
- [WAIT31] **NEW** **L4** `apps/api/src/handlers/waitlist-handlers.ts:127` — Returns `WaitlistRateLimited` for malformed email. Wrong error class.
- [WAIT32] **NEW** **L4** `apps/api/src/handlers/waitlist-handlers.ts` — 341 lines, exceeds project 300-line cap.
- [WAIT33] **NEW** **L4** `apps/api/src/emails/waitlist-approved.tsx:18-32` — Inline SVG as `data:` URI; Gmail/Outlook strip. Mascot won't render.
- [WAIT34] **NEW** **L4** `apps/api/src/emails/waitlist-otp.tsx` — No "didn't request this?" anti-phishing line, no IP/UA disclosure.
- [WAIT35] **NEW** **L4** `apps/api/src/handlers/waitlist-handlers.ts:18` — `Effect.orDie` swallows DB errors. Reinforces PREVENT5.
- [WAIT36] **NEW** **L4** `apps/api/src/handlers/waitlist-handlers.ts:20-26` — Magic numbers (`MAX_REFERRALS`, `TASK_POINTS`) in handler. Reinforces PREVENT9.
- [WAIT37] **NEW** **L4** `apps/api/src/handlers/waitlist-handlers.ts:138` — Unnecessary non-null assertion with biome-ignore.
- [WAIT38] **NEW** **L4** `apps/api/src/handlers/waitlist-handlers.ts:18`, `admin-handlers.ts:18`, `waitlist-session.ts:8`, `auth-handlers.ts:10` — `query` helper duplicated 4× verbatim. Reinforces PREVENT7.
- [WAIT39] **NEW** **L4** `apps/api/src/utils/rate-limiter.ts:11-17` — `setInterval` at module load leaks on HMR in dev.

---

## ADM — Admin Panel (Round 28, branch audit)

Scope: `apps/api/src/handlers/admin-handlers.ts`, `apps/web/src/routes/_app/admin.tsx`, `apps/web/src/components/admin/`, admin auth flow.

- [ADM1] **NEW** **L1** `apps/api/src/handlers/admin-handlers.ts` (entire file) — **NO admin action is written to `audit_log`.** createUser, bulkCreateUsers, deleteUser, approveEntry, bulkApproveEntries all mutate production with zero record of who/when/what.
- [ADM2] **NEW** **L1** `apps/api/src/handlers/admin-handlers.ts:247-262` — `deleteUser` actually deletes a **waitlist entry**. UI at `admin-users-table.tsx:258` passes `users.id`, not `waitlistEntries.id`. Clicking Delete in Users table silently fails OR deletes wrong row on UUID collision.
- [ADM3] **NEW** **L1** `apps/api/src/handlers/admin-handlers.ts:155-189` — `createUser` does not create a user; creates an approved waitlist entry. No check against existing users table.
- [ADM4] **NEW** **L2** `apps/api/src/handlers/admin-handlers.ts:20-26` — `requireAdmin` called per-handler via `yield*`; no group middleware. Future handler forgetting the call silently exposes admin-only route.
- [ADM5] **NEW** **L2** `apps/api/src/handlers/auth-layer.ts:85-106` — `resolveCurrentUser` short-circuits waitlist gate for `user.isAdmin`. No second factor, no IP allowlist, no step-up auth.
- [ADM6] **NEW** **L2** `apps/api/src/db/migrations/0001_swift_firelord.sql:1` — `is_admin` defaults false with no migration/seed/env-allowlist. Admin promotion requires raw `UPDATE users SET is_admin=true`. No audit record.
- [ADM7] **NEW** **L2** `apps/api/src/handlers/admin-handlers.ts:62-73` — `recentUsers` hardcapped at 20. No pagination/filtering/search. Acting on non-recent users requires raw DB access.
- [ADM8] **NEW** **L2** `apps/api/src/handlers/admin-handlers.ts:75-137` — `stats` returns top-50 waitlist + fires 2 sequential count(*) per row = 100 queries/dashboard load. Self-DoS vector.
- [ADM9] **NEW** **L2** `apps/api/src/handlers/admin-handlers.ts:75-82` — Fixed `limit(50)` with no cursor. Position computed as `i + 1` — not real global position past 50. Silently misleading.
- [ADM10] **NEW** **L2** `apps/api/src/handlers/admin-handlers.ts:191-245` — `bulkCreateUsers` iterates in loop inside single `Effect.tryPromise`/`orDie`. No transaction. Partial application persists on error.
- [ADM11] **NEW** **L2** `apps/api/src/handlers/admin-handlers.ts:201-238` — No bound on `payload.emails.length`. Admin can POST 100k emails → 200k DB queries + 100k Resend sends.
- [ADM12] **NEW** **L2** `apps/api/src/handlers/admin-handlers.ts:258` — `deleteUser` doesn't null referredById pointers on other entries. Dangling UUIDs break referrer lookup.
- [ADM13] **NEW** **L2** `apps/api/src/db/schema.ts:181-203` — `audit_log.userId` is NOT NULL with FK-cascade. Deleting actor vanishes their audit trail. Not tamper-evident.
- [ADM14] **NEW** **L2** `apps/api/src/handlers/admin-handlers.ts:291-323` — `bulkApproveEntries` reads then updates without locking. Concurrent admin actions can double-email.
- [ADM15] **NEW** **L2** `apps/api/src/handlers/admin-handlers.ts:264-289` — `approveEntry` email send failure silently caught, counted as `emailed: 0`. Entry approved but user never notified. No re-send endpoint.
- [ADM16] **NEW** **L3** `packages/shared/src/api/schemas.ts:406` — `AdminCreateUserRequest` has no email format validation; `createUser` at line 160 doesn't validate format.
- [ADM17] **NEW** **L3** `apps/web/src/routes/_app/admin.tsx:31-34` — Client-side admin gate calls `navigate()` during render. Race with Suspense.
- [ADM18] **NEW** **L3** `apps/web/src/routes/_app/admin.tsx:17-29` — While profile loads, non-admin users briefly see admin chrome skeleton.
- [ADM19] **NEW** **L3** `apps/api/src/handlers/admin-handlers.ts:255` — Returns `Forbidden` for missing resource. Should be 404.
- [ADM20] **NEW** **L3** `apps/web/src/components/admin/admin-users-table.tsx:247-264` — Delete confirmation has no typed confirmation (no "type DELETE to confirm").
- [ADM21] **NEW** **L3** `apps/web/src/components/admin/admin-waitlist-table.tsx:51-55` — `handleBulkApprove` has no confirmation step. Approves 50 users with 50 real emails with no modal.
- [ADM22] **NEW** **L3** `apps/api/src/handlers/admin-handlers.ts:187` — `sendApprovalEmail(email).catch(() => {})` silently swallows email errors.
- [ADM23] **NEW** **L4** `apps/api/src/handlers/admin-handlers.ts:230` — `entry?.id` pushed to `string`-typed array. Schema-type lie.
- [ADM24] **NEW** **L4** `apps/web/src/components/admin/admin-waitlist-table.tsx:30-31` — `_approveMutation` dead code unused at top level.

---

## REWR — Blueprint Architecture Rewrite (Round 28, branch audit)

Scope: recent schema-split/typed-nodes/per-port-output commit. `packages/shared/src/blueprints/`, `packages/shared/src/nodes/*.ts`, `apps/api/src/engine/`.

- [REWR1] **NEW** **L1** `apps/api/src/engine/orchestrator.ts:166` — Producer seeding only sets `ports: { price: tick.value }`. Market node has 6 output handles (price, volume, liquidity, spread, lastTrade, imbalance). Downstream consumers binding `sourceHandle: 'volume'` get undefined → silent fallback to `source.value` = price. Volume/liquidity edges return price.
- [REWR2] **NEW** **L1** `packages/shared/src/blueprints/run.ts:112-114` — When `binding.sourceHandle` is set but `source.ports` lacks that key, resolution falls back to `source.value`. Silently type-incorrect: `volume` request returning `price` is worse than undefined.
- [REWR3] **NEW** **L1** `packages/shared/src/nodes/market.ts:31-35` — `extractConfig` returns `{ marketSlug, marketOutcome, token_id }` but `configSchema` doesn't declare `token_id`. Zod's `.strip()` drops it. `backtest-engine.ts:32-38` depends on `config.token_id`. Silent divergence.
- [REWR4] **NEW** **L1** `packages/shared/src/nodes/spec.ts:84`, `packages/shared/src/blueprints/run.ts:140` — `spec.evaluate()` called with NO try/catch. Any node evaluate exception tears down the entire tick.
- [REWR5] **NEW** **L1** `apps/api/src/engine/postgres-state-store.ts:40`, `packages/shared/src/blueprints/types.ts:71-80` — Shape mismatch: `BlueprintResponse.nodeStates` contract declares `role`, `label`, `firedAt`, `lastPrice`, `lastValue`. `runDAG`'s `NodeRunState` (run.ts:6-12) never writes them. API contract advertises fields orchestrator erases.
- [REWR6] **NEW** **L1** `apps/api/src/handlers/blueprint-handlers.ts:241-270` — Deploy seeds `nodeStates` with `{ role, label, status, output, firedAt }`. `runDAG` overwrites with `{ status, output, value, ports }`. role/label/firedAt silently erased.
- [REWR7] **NEW** **L1** `apps/web/src/lib/backtest-engine.ts:89` — Backtest seeds market with `{ output, value }` (no ports). Orchestrator seeds with `ports.price`. Consumers on `sourceHandle: price` read different fields in live vs backtest. Divergent for multi-port producers.
- [REWR8] **NEW** **L1** `apps/web/src/lib/backtest-engine.ts:157-162` — Backtest writes `previousOutputs[name] = { output, value }` without ports. Cross-tick port-keyed flows silently fail in backtest.
- [REWR9] **NEW** **L1** `packages/shared/src/blueprints/validate.ts:131` — Output validator skipped for hybrid outputs (`role !== 'consumer'`). But `backtest-engine.ts:74` fires trades from ALL output-type nodes. Hybrid outputs with invalid action trade in backtest.
- [REWR10] **NEW** **L2** `apps/api/src/db/migrations/0000_awesome_madame_masque.sql:21-33` — `blueprint_deployments.definition` and `node_states` have no migration path from pre-rewrite shapes. Legacy data orphaned.
- [REWR11] **NEW** **L2** `apps/api/src/engine/runtime.ts:128-140` — `resumeRunningBlueprints()` blindly casts stored `definition` to `BlueprintDefinition`. No schema-version tag; old rows crash on first tick.
- [REWR12] **NEW** **L2** `apps/api/src/engine/orchestrator.ts:200` — `state.ports?.amount ?? config.action.amount` reads `amount` from node's own echoed output port. Fragile coupling.
- [REWR13] **NEW** **L2** `packages/shared/src/nodes/registry.ts:23` — `NodeSpec<any>` erased throughout. `evaluate({ config })` typed as `any`; no compile-time type safety.
- [REWR14] **NEW** **L2** `packages/shared/src/nodes/output.ts:14-17` — `action` optional in schema, amount allows 0. Validates then triggers runtime error `amount=0`. Should be `.positive()`.
- [REWR15] **NEW** **L2** `packages/shared/src/nodes/registry.ts:115-137` — `validateNodeConfig` uses extractConfig results that coerce undefined to "". Passes Zod but fails downstream business logic.
- [REWR16] **NEW** **L2** `packages/shared/src/blueprints/run.ts:84-91` — `activeTriggers` grows to include every fired node. Pure-value downstream nodes re-fire whenever any upstream hybrid fires. Feedback amplification.
- [REWR17] **NEW** **L2** `packages/shared/src/blueprints/run.ts:48` — `activeTriggers` from `triggeredNodes ?? Object.keys(producerOutputs)`. Schedule-only ticks with empty triggeredNodes unreachable.
- [REWR18] **NEW** **L2** `packages/shared/src/blueprints/validate.ts:185-225` — `topologicalSort` throws on cycles; `run.ts:67` doesn't catch. Blueprint that skipped validation crashes orchestrator every tick.
- [REWR19] **NEW** **L2** `packages/shared/src/blueprints/convert.ts:28` — `kind: edge.kind ?? 'trigger'`. `resolve-handles.ts:162` uses `defaultKind` from handle spec. Two different defaults for same concept.
- [REWR20] **NEW** **L2** `packages/shared/src/nodes/comparison.ts:32` — handleDefaults key mismatch: if frontend writes old key (e.g., `thresholdA`) validator passes but evaluate reads `input-a` default as undefined.
- [REWR21] **NEW** **L2** `packages/shared/src/nodes/logic-gate.ts` — No `validate` function. 0/1-input gate silently evaluates `[].every === true` or `[].some === false`.
- [REWR22] **NEW** **L2** `apps/api/src/engine/orchestrator.ts:124-131` — Catch after runDAG throw leaves `nodeStateMap` partially mutated in memory; `saveStates` never called. DB/memory state drift.
- [REWR23] **NEW** **L2** `packages/shared/src/blueprints/run.ts:153` — If `evaluate` returns `{ output: true }` without value/ports, `state.value = undefined`. Downstream breaks.
- [REWR24] **NEW** **L2** `apps/web/src/lib/backtest-engine.ts:96-101` — manual_button/input producers seeded every tick as fired. In live, only fire on click. Divergent.
- [REWR25] **NEW** **L2** `apps/web/src/lib/backtest-engine.ts:98` — Only `manual_trigger` input should auto-fire; backtest treats `crypto_price` and `bluesky_keyword` as auto-firing too.
- [REWR26] **NEW** **L2** `apps/web/src/lib/backtest-engine.ts:103` — `if (triggeredNodes.length === 0) continue`. Schedule/manual-only blueprints never run in backtest.
- [REWR27] **NEW** **L2** `apps/api/src/engine/orchestrator.ts:227` — `if (node.type === 'decision' && state.output)` — no 'decision' type in NODE_REGISTRY. Dead code. `blueprint_completed` SSE event advertised but never emitted.
- [REWR28] **NEW** **L2** `apps/api/src/engine/interfaces.ts:23-25` — `StateStore.getNodeOutputs` return type doesn't declare `ports` but implementation returns them. Consumers typed-to-contract miss ports.
- [REWR29] **NEW** **L2** `packages/shared/src/nodes/market.ts:26` vs `:37-44` — `defaults.outputs` lists 5 handles (no `imbalance`); `visual.outputHandles` lists 6. Inconsistent source of truth.
- [REWR30] **NEW** **L3** `packages/shared/src/blueprints/run.ts:44-47` — `knownOutputs` loses distinction between "never fired" and "fired but output=false".
- [REWR31] **NEW** **L3** `packages/shared/src/blueprints/run.ts:72` — Inconsistency: `knownOutputs` carries previous producer values but state map doesn't seed them.
- [REWR32] **NEW** **L3** `packages/shared/src/blueprints/validate.ts:148-182` — `detectCycles` doesn't distinguish trigger vs data edges. Self-referential EMA patterns flagged.
- [REWR33] **NEW** **L3** `apps/api/src/db/schema.ts:66` — `nodeStates` nullable; `saveStates` overwrites entire object. Two concurrent writes in brief unlock window: last-writer-wins silently.
- [REWR34] **NEW** **L3** `apps/api/src/db/migrations/0000_awesome_madame_masque.sql` — No CHECK constraint enforcing `definition` JSON shape. Corrupt row crashes topologicalSort.
- [REWR35] **NEW** **L3** `packages/shared/src/blueprints/run.ts:108` — `if (!source) continue` skips silently. No warning that a binding referenced a non-existent source.
- [REWR36] **NEW** **L3** `apps/web/src/lib/backtest-engine.ts:113-115` — Only `node.type === 'output'` produces trades. Asymmetric with orchestrator which inspects `node.role === 'consumer'`.
- [REWR37] **NEW** **L3** `packages/shared/src/nodes/moving-average.ts:11-43` — No runtime guard against `windowSize === 0`. Produces NaN if config bypasses Zod.
- [REWR38] **NEW** **L3** `packages/shared/src/blueprints/validate.ts:127-142` — `subscribesTo` deduplication causes comparison validator to undercount duplicate edges.
- [REWR39] **NEW** **L3** `apps/api/src/engine/orchestrator.ts:52` — Only strict producers receive ticks. Misconfigured hybrid nodes silently not subscribed.
- [REWR40] **NEW** **L4** `packages/shared/src/nodes/output.ts:59-66` — evaluate returns `value: priceValue` even when `hasSource: false`. Meaningless value leaks to previousOutputs.
- [REWR41] **NEW** **L4** `packages/shared/src/nodes/spec.ts:75` — `defaults: { ...; [key:string]: unknown }`. Nodes roundtrip whole starting config through defaults. Unsafe duplication has drifted.
- [REWR42] **NEW** **L4** `packages/shared/src/nodes/delay.ts:7` — No upper bound on `delayMs`. Can schedule `Number.MAX_SAFE_INTEGER`.
- [REWR43] **NEW** **L4** `packages/shared/src/nodes/rate-limiter.ts:63-68` — `extractConfig` fallback `{ maxEvents: 1 }` inconsistent with spec defaults `{ maxEvents: 5 }`.
- [REWR44] **NEW** **L4** `packages/shared/src/nodes/webhook.ts:40-45` — Incoming-mode role asymmetry vs output.ts hybrid detection. Unexplained.

---

## AUTH2 — Auth Layer & Privy Changes (Round 28, branch audit)

Scope: `apps/api/src/handlers/auth-layer.ts`, `auth-handlers.ts`, `apps/api/src/utils/privy.ts`, waitlist gate integration. Extends existing `AUTHZ`/`PRIVY`/`TENANT` blocks.

- [AUTH2-1] **NEW** **L1** `apps/api/src/handlers/auth-layer.ts:52-82` — First-login race: `users` insert pulls email from undocumented SDK-private `privy.users()._get(privyDid)`. Leading-underscore API can break on upgrade.
- [AUTH2-2] **NEW** **L1** `apps/api/src/handlers/auth-handlers.ts:22-28` — `onboard` handler overwrites `users.email` from CLIENT payload with no re-verification against Privy. Combined with waitlist gate keyed on email = approved-user impersonation vector.
- [AUTH2-3] **NEW** **L1** `apps/api/src/handlers/admin-handlers.ts:156-189` — Admin `createUser`/`bulkCreateUsers` pre-seeds approved waitlist entries but NO corresponding users row. Two different Privy accounts claiming same email both match the entry.
- [AUTH2-4] **NEW** **L1** `apps/api/src/utils/privy.ts:17-21` — `verifyPrivyToken` returns only `sub`, swallows all other claims. No session binding, no per-session revocation. `catch:` discards specific error (expired-vs-invalid-vs-down all look identical).
- [AUTH2-5] **NEW** **L2** `apps/api/src/handlers/chat-router.ts` + chat session handlers — All use `resolveCurrentUser.pipe(Effect.catchTag('Unauthorized', () => Effect.succeed(null)))`. Collapses token failure + waitlist failure into generic 401. New handler forgetting null-check becomes bypass.
- [AUTH2-6] **NEW** **L2** `apps/api/src/handlers/auth-layer.ts:61-64` — Insert ON CONFLICT only on `privy_did` uniqueness, not email. Two Privy DIDs sharing an email → two users rows match same waitlist entry.
- [AUTH2-7] **NEW** **L2** `apps/api/src/handlers/auth-layer.ts:45-48` — DB failure collapsed to `Unauthorized`. DB hiccups cause auth re-loops.
- [AUTH2-8] **NEW** **L2** `apps/api/src/utils/privy.ts:5` — Privy client cached in module var with no invalidation. App secret rotation or JWKS refresh requires restart.
- [AUTH2-9] **NEW** **L3** `apps/web/src/routes/_app.tsx:574-576` — Waitlist-pending detection uses substring match on error message. Error text change breaks detection.
- [AUTH2-10] **NEW** **L3** `apps/web/src/routes/_app.tsx:568-571` — `navigate({ to: '/login' })` called during render. Race with Suspense, double-navigation risk.
- [AUTH2-11] **NEW** **L3** `apps/web/src/routes/_app.tsx:569` — `useProfile` runs unconditionally before auth state settles. Brief 401 misreads as non-waitlist error.
- [AUTH2-12] **NEW** **L3** `apps/web/src/routes/index.tsx:28-30` — Authenticated pending user sees `/home` briefly before `_app` gate fires WaitlistPendingScreen. Double-flash.
- [AUTH2-13] **NEW** **L3** `apps/web/src/components/auth/waitlist-pending.tsx:27-32` — "Sign out" only calls Privy logout. No way to cancel account from pending state.
- [AUTH2-14] **NEW** **L3** `apps/web/src/components/auth/login-form.tsx:18-20,40-47` — Auto-send OTP on email prefill. Anyone sharing `/login?email=victim@x.com` links burns victim's OTP quota.
- [AUTH2-15] **NEW** **L3** `apps/api/src/handlers/auth-layer.ts:22-28` — `log('info', ...)` on every request but no correlation ID. Hard to trace per-user burst.
- [AUTH2-16] **NEW** **L3** `apps/api/src/handlers/auth-layer.ts:86` — If Privy email changes post-signup, local `users.email` never re-synced. Waitlist gate uses stale email.
- [AUTH2-17] **NEW** **L4** `apps/api/src/handlers/auth-layer.ts:85` — No CITEXT or unique-lowercase constraint on email. Future path forgetting lowercase breaks consistency.
- [AUTH2-18] **NEW** **L4** `apps/api/src/utils/privy.ts:10-14` — `appId`/`appSecret` validated at call site, not startup. Missing env → misleading "Invalid token" error.
- [AUTH2-19] **NEW** **L4** `apps/api/src/handlers/auth-handlers.ts:44-57` — `me` returns `user.isAdmin` to client. Relied on for frontend gating only; server enforces separately.

---

## Systematic Prevention (Root Cause Analysis)

Analysis of all 1,273 issues revealed 15 root causes — systematic AI code generation failure modes. The top 5 account for ~60% of all issues. The items below are guardrails and architectural changes that prevent entire classes of issues from recurring.

### PREVENT1 — CLAUDE.md: Add AI guardrail rules
**Status:** `NEW` **L1**
**File:** `.claude/CLAUDE.md`
Add comprehensive prompt rules covering: multi-tenancy (userId scoping on every query, composite keys in in-memory Maps), no module-level `let` for mutable state, no `as unknown`/`as any`/double-cast, no `Effect.orDie` in handlers, search before duplicating code, concurrency/transaction rules, financial precision (no `Number()` on money), boundary validation (no `S.Unknown`), central config (no inline constants), cleanup (delete replaced code), security (auth + headers on every endpoint). **These rules alone would have prevented ~150+ issues.** 5 minutes to write, highest ROI item in the entire tracker.

### PREVENT2 — TypeScript: Enable noUncheckedIndexedAccess and exactOptionalPropertyTypes
**Status:** `NEW` **L2**
**File:** `packages/typescript-config/base.json`
Enable `noUncheckedIndexedAccess: true` (array/record indexing returns `T | undefined`) and `exactOptionalPropertyTypes: true`. Fix resulting type errors. Would have prevented ~48 unsafe cast issues. ~1 hour effort.

### PREVENT3 — Biome: Set noExplicitAny to error, noNonNullAssertion to error
**Status:** `NEW` **L2**
**File:** `biome.json`
Change `noExplicitAny` from `"off"` to `"error"` and `noNonNullAssertion` from `"warn"` to `"error"`. Fix resulting lint errors. Prevents `any` from flowing freely and `!` assertions from masking null bugs. ~1 hour effort.

### PREVENT4 — CI: Add build step, security scanning, coverage enforcement
**Status:** `NEW` **L2**
**File:** `.github/workflows/ci.yml`
(1) Add `pnpm build` step to catch runtime import failures. (2) Add `pnpm audit --audit-level moderate` for CVE scanning. (3) Change test step to `pnpm test --coverage` to enforce vitest thresholds. (4) Add coverage thresholds to `apps/web`, `packages/shared`, and `apps/bot` vitest configs. Would have caught ~45 security issues. ~30 min effort.

### PREVENT5 — CI: Add grep-based ban on Effect.orDie in handlers
**Status:** `NEW` **L2**
**File:** `.github/workflows/ci.yml`
Add a CI step that greps for `Effect.orDie` and `Effect.die` in `apps/api/src/handlers/` and fails the build. These must use typed `Effect.fail` errors instead. Would have prevented ~27 crash-on-DB-error issues. ~15 min effort.

### PREVENT6 — Fix pre-commit hook: Remove || true after biome check
**Status:** `NEW` **L3**
**File:** `.husky/pre-commit`
The biome check line ends with `|| true` which silently swallows all Biome failures. Remove it so lint errors actually block commits. 1 minute effort.

### PREVENT7 — Extract shared handler utilities
**Status:** `NEW` **L3**
**Files:** `apps/api/src/handlers/*.ts`
Create `apps/api/src/handlers/_shared.ts` exporting: (1) the `query()` helper currently copy-pasted in 13+ handler files, (2) `writeAudit()` duplicated in `order-executor.ts` and `order-execution-reconciler.ts`, (3) `loadCreds()` duplicated in 4 files. Update all consumers. **Root cause: AI processes each file in isolation and copies patterns instead of importing.** Would eliminate ~118 duplication issues. ~1 day effort.

### PREVENT8 — Create tenant-scoped query builder
**Status:** `NEW` **L1**
**Files:** `apps/api/src/handlers/*.ts`, `apps/api/src/db/`
Create a `forUser(userId)` query builder that returns scoped query methods (e.g., `forUser(userId).blueprints()` auto-adds `WHERE userId = ...`). Provide from auth middleware. Ban raw `db` access in handlers. **Makes it structurally impossible to forget userId scoping.** Root cause: AI generates the simplest query for the happy path and doesn't add `WHERE userId = ?` because single-user dev context never surfaces the bug. Would prevent ~32 multi-tenant issues from ever recurring. ~2 day effort.

### PREVENT9 — Create central config module for constants
**Status:** `NEW` **L4**
**Files:** `apps/api/src/config/constants.ts` (new)
Consolidate: (1) Polymarket constants (CLOB_HOST, CHAIN_ID, contract addresses) in 3+ files, (2) timeout/retry values scattered across handlers, (3) API URLs (GAMMA_API, BINANCE_BASE) duplicated in handlers. Would eliminate ~28 magic constant issues. ~1 day effort.

### PREVENT10 — Create typed error hierarchy
**Status:** `NEW` **L2**
**Files:** `packages/shared/src/api/errors.ts`
Define tagged errors: `NotFound`, `ValidationError`, `DbError`, `ExternalServiceError`. Replace all uses of `Unauthorized` for not-found cases, `Effect.die` for validation errors, and generic error strings. Map to correct HTTP status codes (404, 400, 503). Prevents semantic confusion and crash-on-user-error. ~1 day effort.

### PREVENT11 — Use configSchema.parse() instead of extractConfig unsafe casts
**Status:** `NEW` **L2**
**Files:** `packages/shared/src/nodes/*.ts` (14 node specs)
Every node spec already has a Zod `configSchema` but `extractConfig` uses `as string` / `as number` casts on `Record<string, unknown>` from untrusted frontend data. Replace all 14 `extractConfig` functions with `configSchema.parse(d)` which both validates and narrows the type. The schemas already exist — they're just not used at the extraction boundary. ~1 day effort.

### PREVENT12 — Remove db:push --force from package.json
**Status:** `NEW` **L1**
**File:** `apps/api/package.json`
The `db:push` script uses `--force` which bypasses Drizzle's confirmation prompts and can destructively alter a live database without warning. Replace with migration-based workflow or at minimum remove the `--force` flag. 1 minute effort.

---

### Root Cause Summary

| Rank | AI Failure Mode | Issues | Prevention |
|------|----------------|--------|------------|
| 1 | Copies patterns instead of importing shared utilities | ~118 | PREVENT7 |
| 2 | Defaults to module-level singletons for state | ~52 | PREVENT1 (prompt rule) |
| 3 | Uses unsafe casts to silence type errors | ~48 | PREVENT2, PREVENT3, PREVENT11 |
| 4 | No concurrent access reasoning | ~47 | PREVENT1 (prompt rule) |
| 5 | No security defense-in-depth | ~45 | PREVENT1 (prompt rule), PREVENT4 |
| 6 | Product lifecycle blind spots | ~42 | Product backlog, not code guardrails |
| 7 | No multi-tenant query scoping | ~32 | PREVENT8 |
| 8 | Dead code not cleaned up | ~30 | PREVENT1 (prompt rule) |
| 9 | Magic constants scattered inline | ~28 | PREVENT9 |
| 10 | No error recovery reasoning | ~27 | PREVENT5, PREVENT10 |
| 11 | No boundary validation | ~25 | PREVENT1 (prompt rule), PREVENT11 |
| 12 | Spec/docs drift | ~25 | PREVENT1 (prompt rule) |
| 13 | Financial precision ignored | ~23 | PREVENT1 (prompt rule) |
| 14 | Frontend/backend logic duplication | ~22 | PREVENT1 (prompt rule) |
| 15 | No observability | ~15 | PREVENT1 (prompt rule) |

---

| Independent review #21 | 2026-04-11 | 79 | DIVERSIFIED (5 agents): A=`packages/shared` internals, B=multi-tenant isolation & data leakage, C=`apps/bot` + cross-cutting Telegram delivery, D=secrets & key management, E=performance & resource use. **5 L1 critical findings this round — 4 multi-tenant (TENANT1-4) + 1 bot account-linking race (BOT3).** **NEW CATEGORIES:** `SHARED` block (20 items — DAG runner edge semantics ambiguities, NaN/null silent coercion in math+comparison, exhaustiveness gaps in comparison/logic-gate/BlueprintSSEEvent, config `Record<string,unknown>` escape hatches, validation split-brain redundant zod+manual checks, OrderIntentStatus not enumerated, CreateBlueprintRequest all-optional, schemaVersion/systemManaged vague field, defaults escape hatch, extractConfig returns untyped Record, circular-import risk on NODE_REGISTRY injection, eager ALL_SPECS tree-shake blocker). `TENANT` block (17 items, **4 L1 critical**: L1 SSE stream `orderIntents` query has no userId WHERE filter → cross-tenant active-order leak; L1 `auth-layer` user-creation race with ON CONFLICT DO NOTHING fallback returning null; L1 orchestrator blueprints Map keyed by blueprintId alone with no per-user isolation on tick; L1 `order-executor.loadIntent` loads credentials by intent ID without verifying intent.userId matches context; plus L2 `failOpenIntentsForBlueprint` userId-less; L2 `userIdCache` keyed by blueprintId; L2 event-bus keyed by blueprintId; L2 notification-dispatcher doesn't verify blueprint owner == chat owner; L2 public webhook cross-tenant fanout; L2 closePosition userId in payload; L2 audit-log join enables IDOR enumeration; L2 manual portfolio blueprint hash collision; L2 risk-engine loadRules no userId; L3 no per-user Polymarket circuit breaker). `BOT` block (15 items — no graceful shutdown, no health endpoint, `/start` token CAS race, user+token update no txn, sendMessage throws raw with no 429/5xx distinction, webhook exception→500→Telegram retry loop, fragile `/start` command parsing, HTML `parse_mode` injection in notification text, no retry/backoff/dead-letter, notification errors silently swallowed, no bot deployment manifest, no TELEGRAM_BOT_TOKEN startup validation, API side optional token fails at runtime, Hono default logger may capture bot token, no concurrent/network-failure test coverage). Extend `S` block with 5 secrets findings (**S16 is L4**: `apps/api/.env` exists on disk with real secrets but is properly gitignored at `.gitignore:5` and NEVER in git history — agent D's L1 claim was verified incorrect and downgraded to local-disk hygiene only; real findings are no key versioning, wallet-change re-onboarding attack, no decryption audit logging, ANTHROPIC_API_KEY not Redacted). `PERF` block (22 items distinct from EFF idiom enrichments: JSON.stringify per SSE tick, saveStates per tick, JSON.parse per WS msg, setEvents spread allocation, rebuilt producerNames Set, flatMap realized analytics, blueprints/keyIndex leak on failed register, latestEventsRef not reset on reconnect, separate count+data queries, N+1 on execution attempt lookup, no ON DELETE CASCADE FK → manual multi-delete, WS reconnect storm no jitter, full subscription list resent, EventRow not memoized, pulse-context `inputs` Map/tick allocation churn, computePnlHistory O(trades) per request, logger Date allocation per call, risk-engine nested-loop position/order scan, no health check cache, inFlight no max queue, portfolio select-all columns; several mark `cf. EFFxx` where they overlap with existing idiom entries — EFF4 userIdCache, EFF24 SSE buffer, A19 event-bus history cap, O19 circuits map, F6 pendingPulseTimers). Severity tags (`L1`/`L2`/`L3`/`L4`) introduced for round-21 entries only. Total issues after round 21: 601. Convergence NOT reached — 5-agent diversification into previously under-covered scopes (shared internals, bot, secrets, multi-tenant, perf) produced the largest single-round L1 haul to date (5 L1 findings). |
| Independent review #24 | 2026-04-12 | 89 | DIVERSIFIED (9 agents, 1 failed on tooling): error boundary UX, API contract drift, dependency audit, state machine correctness, SSE contract stability, Hono middleware, deposit/withdrawal flows, accessibility, env var & config. **0 new L1 findings verified this round — all 4 L1 claims from agents were verified against source and downgraded.** Dedup rate ~68% (9 agents produced ~280 raw findings, 89 unique after cross-dedup against 807 existing entries). Convergence signal: very high overlap with prior rounds. New categories: `ERR` (error boundaries), `CONTRACT` (API contract drift), `DEPS` (dependency audit), `A11Y` (accessibility). Existing categories extended: `SM` (state machine), `SSE` (SSE contract), `HONO` (middleware), `FUND` (deposit/withdrawal), `CONFIG` (env var). **4 L1 claims verified WRONG**: (a) SM agent claimed `risk_check → pending` backward transition is L1 duplicate order risk — VERIFIED code at order-intent-processor.ts:342-347 confirms the transition exists but intent is guarded by `eq(orderIntents.status, 'risk_check')` CAS and re-enters the same pipeline with no bypass — downgraded to L2 (already tracked as recovery concern in REC3/REC8); (b) SM agent claimed `markAttemptFilled` accepting both `submitting` and `reconciling` is L1 — VERIFIED at order-execution-attempts.ts:175 but the WHERE clause is CAS-atomic in Postgres so concurrent fills are impossible — downgraded to L4; (c) Hono agent claimed SQL injection via `windowSeconds` in clickhouse-handlers.ts:49 — VERIFIED WRONG: `bucket` is computed from a server-side 3-value ternary (`'1 minute'`/`'5 minute'`/`'1 hour'`), user input only reaches parameterized `{window:UInt64}` binding — downgraded to L4; (d) Deposit agent claimed TOCTOU swap lock race at usdc-swap.ts:80-95 — VERIFIED WRONG: code acquires lock via atomic `UPDATE...WHERE...RETURNING` with `or(eq(swapInProgress, false), isNull(...), lt(lastSwapAttemptAt, staleThreshold))` which IS atomic in Postgres — downgraded to L4. Total issues after round 24: 896. |
| Independent review #25 | 2026-04-12 | 96 | DIVERSIFIED (10 agents, 10 scopes): i18n & locale, E2E happy path gaps, Zustand & React state, error propagation chains, landing page & marketing, WebSocket feed resilience, DAG evaluation correctness, audit log integrity, notification delivery, TypeScript strictness. **1 L1 finding verified this round: zero integration/E2E tests in entire codebase (E2E1).** **1 agent-claimed L1 VERIFIED WRONG: DAG agent claimed rate-limiter off-by-one at rate-limiter.ts:38-45 allows 6th event when max=5 — VERIFIED WRONG: line 35 checks `previous.length < config.maxEvents` BEFORE pushing (line 39), so max 5 events when maxEvents=5 is correct; downgraded and dropped.** 2 L1-adjacent findings verified real: audit log CASCADE-deleted with blueprint (AUDIT1, L2 — verified at schema.ts:160); backtest only processes output nodes ignoring notification/webhook hybrid nodes (DAG1, L2 — verified at backtest-engine.ts:73-74). Dedup rate ~63% (10 agents produced ~284 raw findings, 96 unique after cross-dedup against 896 existing entries). **NEW CATEGORIES:** `I18N` (12 items), `E2E` (8 items), `STATE` (8 items), `ERRPROP` (10 items), `LANDING` (10 items), `FEED` (8 items), `DAG` (10 items), `AUDIT` (12 items), `NOTIF` (8 items), `TYPES` (10 items). Convergence signal: very high overlap with prior rounds on engine/handler/executor surface area; new scope areas (i18n, E2E, accessibility-adjacent landing, form-adjacent TypeScript) still yield findings. Total issues after round 25: 992. |
| Independent review #26 | 2026-04-12 | 99 | DIVERSIFIED (10 agents, 10 scopes): mobile responsiveness, cross-package imports, deployment smoke tests, Resend email, React Flow edges, portfolio analytics deep, onboarding flow deep, spec.md compliance, debug artifacts, Zustand stores. **MILESTONE: 1,000th issue reached this round (MOBILE8 — OTP touch targets below 44px).** **1 L1 claim verified and DOWNGRADED**: portfolio analytics agent claimed FIFO sort order DESC at `portfolio-analytics.ts:348` is L1 — VERIFIED that `normalizeFilledExecutions()` at line 124 re-sorts to ASC before FIFO matching, so data correctness is preserved; downgraded to L2 (wasted DB sort + fragile code pattern). 0 new L1 findings this round. Dedup rate ~51% (10 agents produced ~201 raw findings, 99 unique after cross-dedup against 992 existing entries). **NEW CATEGORIES:** `MOBILE` (20 items), `IMPORTS` (10 items), `DEPLOY` (12 items), `EDGE` (10 items), `ONBOARD` (14 items). **EXTENDED CATEGORIES:** `FIN` (+8), `SPECDRIFT` (+4 extending SPEC), `STATE` (+13), `CLEANUP` (5 items, new), `DEPS` (+3 email/Resend). Convergence signal: engine/handler/executor surface fully saturated; new yield came exclusively from previously unexamined scopes (mobile UX, edge canvas interactions, onboarding deep dive, import graph). Total issues after round 26: 1,091. |
| Dependency version audit | 2026-04-13 | 21 | Manual audit of all package.json files + npm latest version check. NEW CATEGORY: `DEPVER` (21 items). 6 dead dependencies to remove (dialkit, nitro, buffer, @effect/platform-browser, postgres, dotenv). 3 root-level deps that should be workspace-only (zustand, effect, @effect/platform). 6 significantly outdated packages: vite 7→8 (major), @tanstack/react-router 1.100→1.168 (68 minor), drizzle-orm 0.38→0.45 (7 pre-1.0 minor), @privy-io/node 0.11→0.14 (3 pre-1.0 minor), @xyflow/react 12.4→12.10 (6 minor), ethers v5→v6 (major, blocked by Polymarket SDK). 6 cross-workspace version drifts (drizzle-orm, pg, vitest major, @t3-oss/env-core, zod, dotenv). Also corrected HONO block misconception: apps/api has no Hono dependency; the 9 HONO entries are about Effect HttpMiddleware. Total issues after audit: 1,112. |
| Independent review #23 | 2026-04-12 | 123 | DIVERSIFIED (10 agents, 10 scopes): Polymarket webhook ingress; blockchain/reorg/nonce; frontend bundle/loading; ClickHouse pipeline; Privy SDK idiom; node config form UX; risk engine business logic; GDPR/retention/deletion; production readiness; cache invalidation cross-layer. **9 L1 critical findings verified this round (2 RISK, 2 CACHE, 2 GDPR, 1 CHAIN, 1 PROD, 1 PRIVY, 2 FORM — counted as 11 in raw list but 2 are duplicates of webhook AUTHZ1 framing).** **3 agent-claimed L1s VERIFIED WRONG and downgraded to L4** (documentation notes retained per round-21/22 protocol): (a) CACHE1: agent claimed `useClosePosition` invalidating `queryKeys.portfolio.all` is a no-op because the actual query keys differ — verified wrong by reading `keys.ts:11` and TanStack Query v5 docs (invalidateQueries is prefix-matching; `['portfolio']` DOES match `['portfolio','overview']`). The invalidation works; downgraded to L4 with cross-ref to F16. (b) FORM4: agent claimed Comparison node lacks UI — verified wrong by reading `comparison-node.tsx:10,257,283` which exports `ComparisonToolbarFields` and registers it on the spec. Downgraded; real issue (inline help on input-count error) retained as FORM5. (c) PROD6: agent claimed "no `.github/workflows/` directory" — verified wrong, `ci.yml` and `deploy-api.yml` exist (already CI1-CI12 / DEP15-16). Downgraded. **NEW CATEGORIES:** `CHAIN` block (12 items — all Polygon mainnet contract addresses hardcoded with no chainId validation [L1 verified]; MaxUint256 allowances on 7 contracts with no recovery; no block-confirmation count before marking filled; PrivySigner never signs locally so nonce opaque; no AbortSignal on relayer call; default public RPC no fallback; hardcoded CHAIN_ID duplicated 3 places; deposit-sync block-range heuristic; eth_blockNumber failure silently degrades to fromBlock=0; retry has no stale-data detection; snapshot float reduce). `CH` block (11 items — no userId WHERE clause on any ClickHouse query [L2 TENANT leak]; template-interpolated SQL in bucket intervals; untyped QueryPayload record; JSON.parse per row with no try/catch; market lookup full table scan; backtest uses CLOB API not ClickHouse with no reconciliation; no CREATE TABLE / schema in repo; no HTTP keep-alive; 15s blanket timeout; no retention/TTL; orDie wraps every handler). `PRIVY` block (14 items — no `jwtVerificationKey` passed to PrivyClient [L1 offline-verification gap]; hand-rolled RFC 8785 + PEM parsing replaces SDK [L1]; `PRIVY_AUTHORIZATION_KEY` declared but unused; fragile PEM parsing; `createOnLogin: 'users-without-wallets'` undocumented; `loginMethods: ['email','telegram']` with dead Telegram UI; OTP auto-submit race; privyWalletId not validated; no `onError` on PrivyProvider; local OTP state drifts from Privy state; no wallet-sync watcher; no `/api/webhooks/privy` consumer; `VITE_PRIVY_KEY_QUORUM_ID` dead; generic token-verification error). `FORM` block (22 items — output allows amount=0 [L1 verified]; market node error doesn't set hasError [L1 verified]; notification node no credential format validation [L1]; comparison input-count no inline help; outcome toggle keeps stale amount [L2]; crypto autocorrection masks typos; moving-average buffer not cleared on windowSize; delay timer not reset on config change; comparison default vs edge value overlap; notification no maxLength; schedule no cron preview; market-picker error = empty state; error-accordion not per-field; inline editable Escape intercepted; no required-field indicator; HandleLabel no keyboard focus; ToolbarToggleGroup no aria-pressed; accordion no aria-label; describeError lowercase; crypto empty-state no placeholder hints; portfolio node missing entirely [compounds N15]; toolbar focus ring too dim). `RISK` block (11 items — no balance check before approving buys [L1 VERIFIED — reinforces FIN9]; unrealized loss not counted toward daily-loss limit [L1 VERIFIED]; sells return zero-risk estimate; filled orders consume per-minute budget for 60s tail; per-minute check racy between concurrent enqueues; risk rules can be lowered while orders in flight; 5000-row fills limit truncates FIFO for high-volume users; requiresApproval flag is advisory only; position-delete epsilon mismatches schema scale; per-user not per-blueprint scoping undocumented; daily-loss UTC boundary semantics decoupled from cooldown). `GDPR` block (13 items — no user deletion endpoint [L1 VERIFIED — no handler exists]; 5 tables missing ON DELETE CASCADE on user FKs [L1 — reinforces D7]; Privy user not revoked on app-user delete; AI SDK sends blueprint defs to Anthropic with no consent/DPA; ClickHouse ingestion no consent; no PII redaction in logger; Telegram link deletion leaves history; auditLog/portfolioSnapshots/telegramLinkTokens no TTL; email duplicates Privy; no privacy/terms/export endpoints; chat_sessions ghost reference compounds H47). `PROD` block (17 items — no global kill switch [L1]; no backup/DR procedure [L1]; no alert infra wired [L1]; no on-call runbooks [L1]; no per-user lockout [L1]; 500ms shutdown vs 10s Fly kill_timeout; no rollback procedure; min_machines=1 deploy downtime; no read-only mode; no connection pool config; no db:push gate; single-region; no admin audit trail; health check shallow; no README; no ADRs). `CACHE` block (23 items — blueprint status inconsistency across DB/orchestrator/frontend [L1]; nodeStateMap crash-loss before saveStates [L1]; claim-then-stop gate race leaves intent in risk_check forever [L1]; circuit breaker half-open stale timestamp; multi-process blueprints Map no shared invalidation; nodeStateMap orphaned keys after definition edit; SSE snapshot vs restoreNodeStateMap race; EventBus history not persisted across restart; SSE reconnect buffer reset loses events; market-picker 30s staleTime too aggressive; rename mutation doesn't setQueryData on detail; ref state stale across reconnects; userIdCache keyed by blueprintId with stale user; withRetry fallback indistinguishable from success; snapshot collector no short-TTL cache; draft-reset doesn't clear in-memory state; node registry bundled stale; FIFO vs LRU eviction; EventBus 200-cap unbounded across blueprints; circuits map grows forever; params-object key identity breaks dedup; create() uuid idempotency gap). Cross-dedup notes: CHAIN1 reinforces H51 (hardcoded addresses — but adds the chainId-validation angle); CHAIN2 distinct from POLY18 (Uniswap leg); CH8 is a new HTTP-level framing; PRIVY2 unifies POLY8-10 into the Privy SDK-adoption framing; FIN-adjacent RISK1+RISK2 are the two genuine balance/unrealized gaps; GDPR1/2/3 are the right-to-erasure framing of D7; PROD1-5 are the missing emergency-response primitives distinct from OBS (telemetry). Many CACHE entries reinforce existing REC/RACE/A entries but the CACHE framing (invalidation discipline across layers) is the unifying concern. Total issues after round 23: 807. Convergence signal: round 23 (10 diversified agents, 250+ raw findings) produced 123 unique after cross-dedup — a ~50% dedup rate, noticeably higher than round 20's ~35% but lower than round 7's 80%+. The tracker is approaching saturation on handler/engine/executor surface area but diversified library/SDK idiom (PRIVY), business-logic (RISK/GDPR), and ops/production (PROD) scopes continue to surface new findings. The FORM and CACHE blocks were the highest-yielding this round because form UX had minimal prior coverage and cache invalidation had been split across RACE/REC/PERF without a unifying framing. **Three verified-wrong L1 downgrades continue the round-21/22 protocol of validating agent claims against source before promoting.** |
| Pruning pass | 2026-04-13 | -9 removed, 11 downgraded | Skeptical verification: 5 independent agents cross-referenced. 9 entries removed (Phase 1 memos, verified-wrong claims, clear duplicates). 11 entries downgraded (display inaccuracies, maintenance concerns, backtester limitations). HONO block relabeled to MIDDLEWARE. PROD1-5, E2E1, GDPR1-3 deliberately kept at L1 after debate. Total after pruning: 1,103. |
| Compliance audit | 2026-04-13 | 5 | Manual compliance audit against Polymarket's actual processes. 5 L1 entries added as S21-S25. Total: 1,108. |
| Platform resilience audit | 2026-04-13 | 22 | Manual "out of the box" audit. NEW CATEGORY: `PLATFORM` (22 items). PLATFORM1 most time-sensitive: CLOB v2 next week. Total: 1,130. |
| Product UX audit | 2026-04-13 | 18 | Manual product/UX review — missing screens, broken flows, violated UX principles. NEW CATEGORY: `UX` (18 items). Missing: dashboard overview, trade detail view, market browser, wallet page, blueprint version history, activity feed. Broken flows: opaque wallet onboarding (L1), no deploy pre-flight summary, cryptic running-state feedback, dead-end error recovery, no stop-all. UX principles violated: no progressive disclosure, no destructive-action friction, no save indicator, money disconnected from config, flat navigation, empty states without guidance, color has no semantic meaning. Total: 1,148. |
| Independent review #27 | 2026-04-13 | 137 | PRODUCT-FOCUSED (10 agents, 10 scopes): Telegram Mini App, backtest UX, AI chat agent tools, funding/wallet UX, paper trading & lifecycle, multi-blueprint orchestration, webhook product surface, per-blueprint analytics, node system completeness, multi-device & state sync. **NEW CATEGORIES:** `TG` (20), `BACKTEST` (18), `AGENT` (14), `WALLET` (14), `LIFECYCLE` (14), `MULTI` (6), `WHOOK` (10), `BPANALYTICS` (10), `NODES` (16), `SYNC` (15). Overwhelmingly L2/L3 product gaps and missing features. Many findings overlap with existing tracker entries from infrastructure-focused rounds — aggressive cross-dedup retained only genuinely new product-surface framings. 0 new L1 findings (all L1-worthy items were already tracked from prior rounds). High-yield new areas: Telegram Mini App surface never previously reviewed; per-blueprint analytics gaps; missing node types as product gap vs. code smell; AI agent confirmation/guardrail UX. Total issues after round 27: 1,285. |
