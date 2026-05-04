# Blueprint Greenfield Architecture

Date: 2026-04-05

## Goal

This document answers a different question from the schema research memo:

> If Blueprints were being designed from scratch today, with no need to preserve the current codebase, what architecture should we choose?

This is intentionally a **greenfield** proposal.

It does **not** optimize for:

- compatibility with the current React Flow data shape
- reusing current `node.data` conventions
- preserving legacy `definition` / `visual` concepts
- minimizing migration effort

It optimizes for:

- correctness
- clear canonical modeling
- AI/manual parity
- strong runtime reproducibility
- stable market identity
- explicit execution semantics
- long-term maintainability

## How To Read This Document

This document now serves **two purposes**:

1. it records the greenfield architecture thinking process and independent review rounds
2. it captures the **current best recommendation** after all review rounds so far

Because of that, some earlier sections describe architectures that were later refined or partially superseded.

The most important reading rules are:

1. Earlier sections show the evolution of the design and are intentionally preserved.
2. Later review rounds refine or replace parts of earlier recommendations.
3. When there is any tension between early and late sections, **the later sections win**.
4. The authoritative current recommendation is the combination of:
   - `Updated greenfield conclusion after all review rounds`
   - `Final greenfield answer after all review rounds`
   - `Revised persistence model`
   - `Revised risk/control model`
   - `Revised observability and audit model`
   - `Final greenfield answer at this stage`

## Terminology And Taxonomy

The names in this document are **domain concepts**, not automatically literal database tables.

When this document says things like:

- `OrderIntent`
- `RiskDecision`
- `BrokerOrder`
- `LedgerEntry`
- `Rollout`

that means:

> these should exist as first-class concepts in the architecture

It does **not** necessarily mean:

> there must be a table with exactly that name

The terms in this document fall into five categories.

### 1. Domain entities

Durable business objects with identity.

Examples:

- `BlueprintDraftDocument`
- `StrategyRelease`
- `TradingTarget`
- `Rollout`
- `OrderIntent`
- `BrokerOrder`
- `ReconciliationBreak`

These are often persisted as records and often map cleanly to tables, but that is an implementation decision.

### 2. Value objects

Typed payloads that usually live inside other records rather than being their own top-level storage units.

Examples:

- `MarketSelector`
- `BoundInstrumentId`
- `AuditEnvelope`
- some policy snapshots / config payloads

These may become standalone records in some implementations, but they are primarily modeling constructs.

### 3. Immutable facts / events

Append-only records that capture something that happened.

Examples:

- `DecisionRecord`
- `RiskDecision`
- `ExecutionAttempt`
- `Fill`
- `LedgerEntry`
- `ReconciliationEvent`

These are strong candidates for append-only storage.

### 4. Mutable control objects

Current stateful operator/workflow records.

Examples:

- `BlueprintDraftDocument`
- `TradingTarget`
- `Rollout`
- `ReconciliationBreak`

These are the records operators and applications need to update over time.

### 5. Derived projections / views

Current-state or reporting models derived from facts and control objects.

Examples:

- `current_order_state`
- `account_positions`
- `account_balances`
- `buying_power_reservations`
- `strategy_health`
- `pnl_views`

These may be tables, materialized views, caches, or query-time projections.

## Current Best Recommendation

If we stopped iterating right now and had to choose the strongest greenfield architecture so far, the current recommendation is:

### Canonical authored model

- one mutable `BlueprintDraftDocument`
- one append-only `BlueprintChangeSet` model for human/AI semantic changes
- strongly consider a constrained `StrategySpec` DSL/AST as canonical, with graph/editor as a projection

### Release and control plane

- one immutable signed `StrategyRelease`
- one `TradingTarget` that defines the operational boundary
- one first-class `Rollout` object for paper/canary/live control

### Runtime and financial truth

- one `StrategyInstance` runtime model
- evaluator emits `OrderIntent`s, not direct side effects
- distinct domains for:
  - `RiskDecision`
  - `ExecutionAttempt`
  - `BrokerOrder`
  - `Fill`
  - `LedgerEntry`
  - `ReconciliationEvent`
  - `ReconciliationBreak`

### Market and instrument identity

- strategy config stores `MarketSelector`
- release/rollout references durable `ReferenceSnapshot`
- activation/rollout produces `InstrumentBinding`
- runtime/orders/fills/ledger use `BoundInstrumentId`

### Hard architectural rules

1. AI proposes change sets; it does not directly mutate the canonical draft.
2. Runtime executes immutable released artifacts only.
3. Rollout is a first-class governed operator object.
4. Risk, execution, accounting, and reconciliation are distinct domains.
5. Financial truth is account/portfolio-owned, not strategy-owned.
6. Tradable identity is bound at rollout/activation time from durable reference data.
7. Auditability requires causal linkage across change, release, rollout, decision, risk, execution, fill, ledger, and reconciliation.

## Executive Decision

If rebuilding from scratch, I would not center the system around a visual graph blob.

I would build Blueprints around **four explicit artifacts**:

1. `BlueprintSpec`
2. `BlueprintLayout`
3. `CompiledExecutionPlan`
4. `BlueprintRun`

And I would make these rules non-negotiable:

1. The **spec** is the only mutable source of truth.
2. The **layout** is editor-only and never affects execution.
3. The **compiled plan** is the only thing runtime/backtest/deploy execute.
4. Every deploy/run is pinned to an **immutable compiled revision**.
5. Market identity is represented by a **stable market reference**, never by array position.
6. Ports and edges are first-class, typed, and semantically explicit.

## Core Model

## 1. BlueprintSpec

This is the canonical authored artifact.

It defines:

- what nodes exist
- what their canonical config is
- what ports they expose
- how they are connected
- what version of each node schema they use

It does **not** contain:

- viewport / x/y / selection / expanded panels
- cached market titles/images/questions
- token ids as source-of-truth
- runtime outputs
- run state
- UI-only convenience fields

Suggested shape:

```ts
type BlueprintSpec = {
  blueprintId: string
  revisionId: string
  schemaVersion: number
  name: string
  nodes: BlueprintNode[]
  edges: BlueprintEdge[]
  createdAt: string
  updatedAt: string
}

type BlueprintNode = {
  nodeId: string
  nodeType: string
  nodeSchemaVersion: number
  config: NodeConfig
}

type BlueprintEdge = {
  edgeId: string
  source: {
    nodeId: string
    portId: string
  }
  target: {
    nodeId: string
    portId: string
  }
  kind: 'trigger' | 'value'
}
```

## 2. BlueprintLayout

This is editor-only projection data.

It defines:

- x/y positions
- viewport
- groups
- collapsed/expanded sections
- editor preferences

It should be stored separately so execution never depends on it.

Suggested shape:

```ts
type BlueprintLayout = {
  blueprintId: string
  revisionId: string
  viewport: {
    x: number
    y: number
    zoom: number
  }
  nodes: Record<string, { x: number; y: number; width?: number; height?: number }>
  editorState?: {
    selectedNodeId?: string
    collapsedNodeIds?: string[]
  }
}
```

## 3. CompiledExecutionPlan

This is the deployable, immutable artifact produced from a specific `BlueprintSpec` revision.

It resolves:

- node schemas into normalized runtime config
- port typing and compatibility
- derived market resolution needed for execution
- runtime subscriptions / execution wiring
- validation output

This is the thing backtest, runtime, and deployment should all consume.

Suggested shape:

```ts
type CompiledExecutionPlan = {
  planId: string
  blueprintId: string
  blueprintRevisionId: string
  compilerVersion: string
  createdAt: string
  validation: {
    valid: boolean
    errors: PlanError[]
    warnings: PlanWarning[]
  }
  nodes: CompiledNode[]
  edges: CompiledEdge[]
  marketResolution: Record<string, ResolvedMarketRef>
}

type CompiledNode = {
  nodeId: string
  nodeType: string
  runtimeConfig: unknown
  inputPorts: CompiledPort[]
  outputPorts: CompiledPort[]
}

type CompiledEdge = {
  edgeId: string
  kind: 'trigger' | 'value'
  sourceNodeId: string
  sourcePortId: string
  targetNodeId: string
  targetPortId: string
}

type CompiledPort = {
  portId: string
  direction: 'input' | 'output'
  valueType: 'boolean' | 'number' | 'string' | 'json' | 'signal' | 'event' | 'unknown'
  cardinality: 'one' | 'many'
}
```

## 4. BlueprintRun

This is the immutable execution instance.

Every run points to exactly one compiled plan.

Suggested shape:

```ts
type BlueprintRun = {
  runId: string
  blueprintId: string
  blueprintRevisionId: string
  compiledPlanId: string
  trigger: {
    type: 'manual' | 'scheduled' | 'event' | 'backtest'
    at: string
  }
  status: 'pending' | 'running' | 'completed' | 'failed' | 'cancelled'
  startedAt?: string
  finishedAt?: string
}
```

And then separate execution artifacts:

```ts
type NodeRun = {
  runId: string
  nodeId: string
  status: 'waiting' | 'running' | 'completed' | 'failed' | 'skipped'
  attempts: number
  lastStartedAt?: string
  lastFinishedAt?: string
  stateSnapshot?: unknown
}

type RunEvent = {
  runId: string
  seq: number
  at: string
  nodeId?: string
  type: string
  payload: unknown
}
```

## Ports And Edges

If rebuilding from scratch, I would make ports a first-class concept in the type system, not just a UI convention.

Suggested model:

```ts
type PortSpec = {
  portId: string
  direction: 'input' | 'output'
  semanticKind: 'trigger' | 'value'
  valueType: string
  cardinality: 'one' | 'many'
  required?: boolean
}
```

This gives us:

- stable port identity
- explicit trigger vs value semantics
- handle-level compatibility validation
- future-safe migration surface if node definitions evolve

### Hard rule

The editor should never be allowed to create an edge that the compiled plan would reject.

That means connection validation must happen before graph mutation, not just later during validation.

## Node Model

Nodes should be described by a declarative schema and compiled into runtime behavior.

Suggested node contract:

```ts
type NodeDefinition = {
  nodeType: string
  schemaVersion: number
  ports: PortSpec[]
  configSchema: unknown
  compile(config: unknown): CompiledNodeConfig
}
```

If a node is stateful, its runtime state should be a separate, typed thing:

```ts
type NodeRuntimeDefinition = {
  initializeState(config: unknown): unknown
  step(args: {
    config: unknown
    state: unknown
    triggerInputs: Record<string, unknown>
    valueInputs: Record<string, unknown>
    now: string
  }): {
    nextState: unknown
    outputs: Record<string, unknown>
    triggered: boolean
  }
}
```

This is much cleaner than mixing execution semantics into UI node components.

## Market Domain Model

This is the most important domain-specific decision.

If starting over, I would make market identity explicit and stable.

### Canonical market selection

```ts
type MarketRef = {
  venue: 'polymarket'
  eventSlug: string
  marketId: string
  outcome: 'yes' | 'no'
}
```

If Polymarket does not expose a stable sub-market id everywhere, I would still introduce one in our own domain, but define it as a **canonical composite key** that is normalized once during compilation and then treated as stable for that revision.

For example:

```ts
type MarketRef = {
  venue: 'polymarket'
  eventSlug: string
  marketKey: string
  outcome: 'yes' | 'no'
}
```

Where `marketKey` is not a raw array index, but a normalized identity derived from the best stable upstream fields available.

### Resolved market metadata

```ts
type ResolvedMarketRef = {
  ref: MarketRef
  title: string
  question: string
  image?: string
  yesTokenId: string
  noTokenId: string
  sourceSnapshotId: string
}
```

### Important design rule

User-authored config stores `MarketRef`, not token ids, display titles, or picker caches.

Runtime consumes `ResolvedMarketRef` from the compiled plan.

This immediately removes the current split between:

- manual picker fields
- AI search fields
- market node derived fields
- output node cached token fields
- signal node first-market assumptions

## AI Editing Model

If starting over, I would not let AI directly mutate raw node blobs.

I would define a typed graph-operations API:

```ts
type GraphOperation =
  | { type: 'addNode'; nodeType: string; nodeId?: string; config?: unknown; position?: { x: number; y: number } }
  | { type: 'removeNode'; nodeId: string }
  | { type: 'updateNodeConfig'; nodeId: string; patch: unknown }
  | { type: 'connect'; edge: Omit<BlueprintEdge, 'edgeId'> }
  | { type: 'disconnect'; edgeId: string }
```

These operations should run through:

1. schema validation
2. connection validation
3. semantic validation
4. compilation preview

before they mutate the canonical spec.

That means AI and manual editing use the same mutation pipeline.

## Editor Model

If starting over, I would make the editor a projection over canonical graph state, not the canonical graph itself.

This means:

- React Flow node/edge objects are derived from `BlueprintSpec + BlueprintLayout`
- editor-local UI state is separate
- node components are dumb renderers + local inputs
- no node component is allowed to be the source of canonical derived identity

This prevents the current pattern where component effects “heal” data after mount.

## Validation Model

Validation should happen in explicit layers.

### Layer 1: Structural

- node ids exist
- edge ids unique
- ports exist
- source/output and target/input directions are valid

### Layer 2: Type compatibility

- trigger edges only connect trigger ports
- value edges only connect value ports
- value types compatible

### Layer 3: Cardinality

- single-input ports cannot have multiple incoming edges
- dynamic ports obey node-specific constraints

### Layer 4: Semantic

- required market selection present
- order/action config valid
- runtime-safe combinations only
- no unsupported value-only chains if runtime does not allow them

### Layer 5: Compile-time resolution

- market resolution succeeds
- required token ids are available
- subscriptions can be built

Only a graph that passes all relevant layers should produce a deployable compiled plan.

## Runtime Model

If starting over, I would not make runtime infer semantics from UI-oriented graph state.

It should execute a compiled plan with:

- explicit node order / dependency representation
- explicit trigger and value inputs
- explicit port-level outputs
- explicit per-node state
- explicit market resolution snapshot

Runtime should never look at:

- viewport/layout
- editor caches
- raw picker metadata
- UI-specific node fields

## Backtest Model

Backtest should execute the exact same compiled plan contract as runtime.

The only difference should be:

- time source
- market data source
- side effect sink

That means the system should support a runtime abstraction like:

```ts
type ExecutionEnvironment = {
  now(): string
  resolveMarket(ref: MarketRef): ResolvedMarketRef
  readSignal(signal: string): unknown
  emitAction(action: unknown): void
}
```

Runtime and backtest should use different environments, not different graph semantics.

## Preview / Simulator Model

Preview should not be a second independently invented execution model.

It should either:

1. run the same compiled evaluator in-browser, or
2. call a local preview execution service that uses the same evaluator

But it should not have a custom ad hoc propagation engine with different state semantics.

## Persistence Model

If starting over, I would use these persistence units:

### Mutable

- `blueprints`
- `blueprint_revisions`
- `blueprint_layouts`

### Immutable / append-only

- `compiled_execution_plans`
- `blueprint_runs`
- `node_runs`
- `run_events`
- `execution_artifacts`

### Optional / cache-like

- `market_resolution_snapshots`
- `search_indexes`
- `embedding_indexes`

## Versioning And Migration

If building from scratch, I would formalize versioning on day one.

### Required version fields

- blueprint schema version
- node schema version
- compiler version
- plan version

### Migration rules

1. authored spec revisions are migrated forward explicitly
2. compiled plans are immutable and never mutated in place
3. old runs remain pinned to old compiled plans
4. handle/port renames are explicit migrations, not incidental breakage

## What I Would Not Do

If rebuilding from scratch, I would explicitly avoid:

1. using `marketIndex` as the canonical sub-market identity
2. storing cached token ids as the source of truth in node config
3. allowing node components to own canonical derivation logic
4. letting AI mutate raw editor data directly
5. having separate graph semantics for preview vs backtest vs runtime
6. using one `node.data` object for config, cache, editor state, and runtime identity

## Recommended Greenfield Option

If forced to choose one architecture today, I would choose:

### Canonical Spec + Separate Layout + Immutable Compiled Plan + Immutable Run Model

With these priorities:

1. Stable `MarketRef` design first
2. First-class port/edge semantics second
3. One compiler pipeline third
4. One evaluator shared by preview/backtest/runtime fourth
5. AI/manual mutation unification fifth

This is not the lowest-effort path.

But if the question is genuinely:

> What should we build if we were rewriting this tomorrow from scratch?

then this is the architecture I would choose.

## Comparison With The Current Branch Direction

Compared to the current branch, this greenfield architecture is:

- more explicit
- more typed
- less dependent on UI components for correctness
- more versioned
- more compiler-driven
- more runtime-safe
- less tolerant of sloppy intermediate state

It is also:

- more work
- more up-front design
- less forgiving of ad hoc iteration

That is the tradeoff.

## Bottom Line

If we are serious about treating this as a fundamental architecture decision and not a local cleanup, the best greenfield answer is:

1. Build around a versioned canonical `BlueprintSpec`
2. Keep `BlueprintLayout` separate
3. Execute only immutable `CompiledExecutionPlan`s
4. Model market identity with stable `MarketRef`
5. Make ports/edges first-class and semantically typed
6. Use one evaluator for preview, backtest, and runtime
7. Make AI and manual edits go through the same graph-operation pipeline

That is the architecture I would choose if we were not constrained by the existing codebase at all.

## Independent Review Round

This greenfield proposal was independently reviewed with three different lenses:

1. financial-control / high-value trading safety
2. simplicity / avoid over-design
3. runtime and deployment architecture

Those reviews agreed with the broad direction, but they materially refined the recommendation.

### Shared conclusions from the review round

All three reviews agreed on these points:

1. separating authored spec, editor state, executable artifact, and runtime is directionally correct
2. stable market identity is non-negotiable
3. first-class ports/edges are correct
4. immutable executable revisions are correct
5. the original greenfield proposal was still too workflow-generic and not yet strong enough for a serious financial system

### Main criticisms of the first greenfield proposal

#### 1. It was still too heavy in the wrong places

The first draft introduced too many top-level artifacts and version axes too early:

- `BlueprintSpec`
- `BlueprintLayout`
- `CompiledExecutionPlan`
- `BlueprintRun`
- `NodeRun`
- `RunEvent`
- multiple cache/index artifacts
- blueprint schema version
- node schema version
- compiler version
- plan version

That is robust, but not simple.

The simplicity review argued that this creates a lot of lifecycle rules before the system has earned that complexity.

#### 2. It was not yet a true financial-system architecture

The financial review made the strongest criticism:

The first draft was a good **strategy-definition** architecture, but not yet a sufficiently safe **trading-system** architecture.

It was missing first-class treatment of:

- authoritative order lifecycle
- append-only cash/position ledger
- reconciliation against broker / venue truth
- risk-policy enforcement outside strategy logic
- kill switches and circuit breakers
- privilege boundaries
- outbox/idempotency semantics for side effects
- deployment approval and release governance

#### 3. Market binding was happening too early and too opaquely

The runtime review argued that putting all market resolution directly into the compiled plan risks stale bindings and over-couples strategy compilation to live tradable-instrument identity.

The better model is:

- strategy compilation resolves static semantics
- activation/deployment binds a compiled strategy to a resolved instrument snapshot
- runs are pinned to both the compiled strategy revision and the activation-time market/instrument snapshot

#### 4. The original `BlueprintRun` model was too batch-workflow oriented

For a product that may handle millions in daily assets, the durable runtime unit cannot just be a generic workflow run with optional node snapshots.

The reviews emphasized that the real operational entities should include things like:

- strategy deployment / activation
- strategy instance
- evaluation tick / decision record
- action intent
- broker order
- fill
- position/cash ledger entry
- reconciliation event

### Revised greenfield recommendation

The best clean-slate architecture is still based on canonical authored spec plus immutable executable revisions, but it should be **simplified at the artifact level** and **strengthened at the financial-control level**.

### Revised artifact model

If doing this from scratch, I would now recommend these primary durable concepts:

1. `BlueprintDraft`
2. `BlueprintVersion`
3. `StrategyDeployment`
4. `StrategyInstance`
5. `RunEventLog`
6. `OrderIntent / BrokerOrder / Fill / Ledger` domain records

This is simpler than the first draft in one sense, because it collapses several conceptual artifacts. But it is stricter where it matters for finance.

## Revised Core Model

### 1. BlueprintDraft

Mutable authored source of truth.

Contains:

- canonical graph spec
- editor layout
- document schema version

Important: `spec` is canonical, `layout` is non-semantic, but they do not need to be elevated into two heavyweight architecture pillars.

Suggested shape:

```ts
type BlueprintDraft = {
  blueprintId: string
  name: string
  documentSchemaVersion: number
  spec: BlueprintSpec
  layout: BlueprintLayout
  updatedAt: string
}
```

### 2. BlueprintVersion

Immutable published artifact.

This is created when a draft is published / approved / prepared for deployment.

It contains:

- immutable snapshot of authored spec
- normalized executable snapshot
- compiler version
- static validation summary
- market-selection snapshot inputs needed to re-bind later

Suggested shape:

```ts
type BlueprintVersion = {
  versionId: string
  blueprintId: string
  createdAt: string
  compilerVersion: string
  engineVersion: string
  specSnapshot: BlueprintSpec
  executableSnapshot: ExecutableBlueprint
  validationSummary: ValidationSummary
}
```

This is simpler than having a separate top-level `CompiledExecutionPlan` entity for every concern while still preserving immutability.

### 3. StrategyDeployment

This is where a published blueprint version becomes active in a specific environment/account/risk context.

It binds:

- blueprint version
- target venue/account
- risk policy version
- instrument / market resolution snapshot
- operator approvals
- activation state

Suggested shape:

```ts
type StrategyDeployment = {
  deploymentId: string
  blueprintId: string
  versionId: string
  environment: 'dev' | 'staging' | 'prod'
  accountId: string
  venue: string
  riskPolicyVersion: string
  marketBindingSnapshotId: string
  status: 'inactive' | 'pending_approval' | 'approved' | 'active' | 'paused' | 'revoked'
  approvedBy?: string[]
  createdAt: string
  activatedAt?: string
}
```

This was a major addition from the review round and is important.

Compilation and deployment should not be the same thing.

### 4. StrategyInstance

This replaces the overly generic `BlueprintRun` model.

It represents a concrete live or simulated execution instance of a deployed strategy.

Suggested shape:

```ts
type StrategyInstance = {
  instanceId: string
  deploymentId: string
  mode: 'live' | 'paper' | 'backtest' | 'preview'
  status: 'starting' | 'running' | 'paused' | 'failed' | 'completed' | 'cancelled'
  startedAt: string
  finishedAt?: string
}
```

### 5. RunEventLog

This remains append-only, but it is no longer the whole runtime model by itself.

It should capture:

- evaluation decisions
- state transitions
- policy rejections
- deployment actions
- market-binding changes
- operator interventions

Suggested shape:

```ts
type RunEvent = {
  instanceId: string
  seq: number
  at: string
  actorType: 'system' | 'user' | 'operator' | 'adapter'
  actorId?: string
  nodeId?: string
  type: string
  payload: unknown
}
```

### 6. Financial execution records

This is the most important addition from the review round.

The strategy system must not stop at “emit action.”

At minimum, I would introduce:

```ts
type OrderIntent = {
  intentId: string
  instanceId: string
  createdAt: string
  action: unknown
  idempotencyKey: string
  status: 'pending' | 'approved' | 'rejected' | 'dispatched' | 'cancelled' | 'terminal'
}

type BrokerOrder = {
  brokerOrderId: string
  intentId: string
  venue: string
  externalOrderId?: string
  status: string
}

type Fill = {
  fillId: string
  brokerOrderId: string
  at: string
  price: number
  quantity: number
  fee?: number
}

type LedgerEntry = {
  ledgerEntryId: string
  instanceId: string
  at: string
  type: 'cash' | 'position' | 'fee' | 'transfer' | 'pnl_adjustment'
  payload: unknown
}
```

This is the part that turns the architecture into something suitable for a serious financial product.

## Revised execution model

### Decision engine vs execution engine

One of the strongest review outcomes was that the system should explicitly separate:

1. deterministic decisioning
2. external side-effect execution

That means:

- the strategy evaluator should decide over snapshotted inputs
- it should produce `OrderIntent`s or equivalent durable action intents
- a separate execution adapter/outbox layer should own real broker submission
- reconciliation should own truth recovery from broker/venue systems

### Replace `emitAction(action): void`

The original greenfield proposal used:

```ts
emitAction(action): void
```

That is too weak and too dangerous.

Greenfield recommendation now:

- no direct side effects from the evaluator
- evaluator emits durable action intents only
- execution service consumes intents with idempotency keys
- execution service records dispatch attempts, acknowledgements, and reconciled outcomes

## Revised market model

### Keep stable authored identity

Authored config should still use a stable market selection object:

```ts
type MarketRef = {
  venue: 'polymarket'
  eventSlug: string
  marketKey: string
  outcome: 'yes' | 'no'
}
```

### But bind tradable instruments at deployment/activation time

This is a key refinement.

Compilation should not fully freeze live tradable identity if that identity can drift.

Instead:

- authored spec stores `MarketRef`
- blueprint version stores normalized market-selection semantics
- deployment binds those selections to a concrete instrument snapshot
- instance execution is pinned to that binding snapshot

This gives both:

- reproducibility
- safer handling of market/token mapping drift

## Revised simplicity principles

The simplicity review was useful because it prevented the architecture from turning into a compiler platform too early.

### Simplicity rules

1. Use as few top-level durable entities as possible.
2. Version only what must truly be versioned.
3. Separate concerns cleanly, but do not create an architecture artifact for every concern.
4. Prefer immutable `BlueprintVersion` over a zoo of intermediate persisted compiler outputs.
5. Keep runtime debugging artifacts optional; make financial truth artifacts mandatory.

## Revised validation pipeline

The original draft leaned toward validating almost everything before every mutation.

That is too heavy for normal editing.

### Better split

#### Edit-time validation

- structural graph validity
- port/edge compatibility
- cardinality rules

#### Publish/deploy-time validation

- semantic node validation
- market resolution checks
- risk-policy compatibility
- compilation
- deployability checks

This is a better simplicity/correctness balance.

## Revised preview / backtest / runtime parity rule

The absolute statement “one evaluator for preview, backtest, and runtime” needs refinement.

The better rule is:

> one decision engine semantics, different environment adapters

Meaning:

- preview: lightweight, probably server-authoritative, sanitized data
- backtest: replay engine with fee/slippage/fill models
- live runtime: real market data, broker adapters, reconciliation

The same decision logic should be shared.
The same execution side-effect model should not be assumed.

## Revised final recommendation

If rebuilding Blueprints from scratch **and** holding it to the standards of a serious financial application while keeping it relatively simple, the best architecture is:

1. `BlueprintDraft`
   - mutable authored graph + layout
2. `BlueprintVersion`
   - immutable published snapshot with executable form
3. `StrategyDeployment`
   - binds a version to environment/account/risk/instrument snapshot
4. `StrategyInstance`
   - concrete live/paper/backtest execution instance
5. `RunEventLog`
   - append-only evaluation and control-plane events
6. Financial truth records
   - `OrderIntent`
   - `BrokerOrder`
   - `Fill`
   - `LedgerEntry`

And the hard rules should be:

1. authored config uses stable market refs, not token ids or array positions
2. layout is never semantic
3. runtime only executes immutable published versions through deployments
4. decision engine produces durable action intents, not direct side effects
5. risk controls and kill switches live outside strategy logic
6. reconciliation is first-class, not an add-on

## Final greenfield stance

The first greenfield proposal was a good architecture for a general workflow product.

The revised proposal in this section is the one I would actually choose for a:

- relatively simple
- but financially serious
- AI-editable
- high-value automation platform

It is intentionally stricter where money movement, auditability, and operational safety matter, and simpler where the earlier draft introduced too many architecture artifacts too early.

## Second Independent Review Round

The revised greenfield architecture was then reviewed again from three additional angles:

1. trading-system domain boundaries
2. release governance and promotion safety
3. human + AI authoring workflow

This second review round refined the proposal further.

### Shared conclusions from the second review round

All three reviews agreed on the following:

1. the revised architecture is stronger than the first draft
2. it is closer to the right shape for a serious financial system
3. it still needed sharper domain boundaries around money movement and reconciliation
4. the authoring workflow still needed a safer abstraction for AI than "mutate the draft through the same pipe"
5. release/deployment governance needed to be more explicit and more auditable

### New issues surfaced by the second review round

#### 1. Ledger and account truth must not be strategy-owned

One of the strongest findings was that financial truth cannot hang off a strategy instance.

`LedgerEntry`, balances, positions, and cash state must be account- or portfolio-owned domains, with strategy attribution as metadata, not ownership.

Why this matters:

- multiple strategies may trade the same account
- restarts/redeploys must not fragment accounting truth
- risk checks need one authoritative capital/exposure view

#### 2. Reconciliation must be its own first-class domain

It is not enough to say "reconciliation should exist".

For a financial system, reconciliation needs explicit durable records and authority over:

- broker/venue truth snapshots
- breaks between internal and external state
- corrections
- resolution workflow

This means reconciliation is not just an execution concern. It is a separate operational domain.

#### 3. Release artifacts need stronger provenance and governance

The previous revision still under-specified what it means for a published artifact to be trusted.

The review recommended that the release model include:

- content-addressed artifact hashes
- compiler/engine/container provenance
- signer identity and signature verification
- approval policy and independence requirements
- explicit rollout/promotion history
- freeze and emergency stop controls

#### 4. AI should not directly mutate canonical drafts

This was the strongest authoring-model criticism.

Even with typed graph operations, allowing AI to directly apply them into the mutable canonical draft is still too much authority.

The safer model is:

- canonical draft exists
- human edits can be applied directly through validated commands
- AI produces **proposed change sets** against a draft revision
- proposed change sets are then reviewed/applied transactionally

This keeps AI/manual parity at the semantic layer without giving the model raw authorship power.

#### 5. Release / deployment / runtime need cleaner separation

The first revision improved this, but the review sharpened it further:

- publishing a blueprint version is not deployment
- deployment is not activation
- activation is not runtime execution
- runtime execution is not execution truth for orders/fills/cash

Those need distinct objects and distinct audit trails.

## Revised Greenfield Boundary Model

If rebuilding from scratch under serious financial constraints, the cleanest domain boundaries are:

### 1. Authoring domain

Owns:

- blueprint drafts
- semantic graph spec
- editor layout
- draft diagnostics
- change review/apply workflow

Does not own:

- market data truth
- account state truth
- order execution
- reconciliation

### 2. Release and governance domain

Owns:

- immutable published versions / releases
- provenance
- signatures
- approval records
- freeze controls
- rollback metadata
- promotion history

### 3. Deployment domain

Owns:

- target environment/account/venue binding
- activation state
- risk-policy attachment
- instrument-binding snapshot attachment
- kill-switch scope

### 4. Decision engine domain

Owns:

- strategy evaluation
- stateful decision logic
- decision records
- action intent generation

Consumes read-only inputs from:

- deployment config
- market data
- account/portfolio state snapshots
- instrument binding snapshots

Does not own:

- broker submission
- ledger truth
- reconciliation truth

### 5. Execution domain

Owns:

- dispatching intents
- broker/venue adapter orchestration
- retries / idempotency
- broker order records
- fill ingestion

### 6. Portfolio / accounting domain

Owns:

- balances
- positions
- reserved buying power
- append-only ledger
- realized/unrealized pnl records

### 7. Reconciliation domain

Owns:

- external truth snapshots
- break detection
- correction records
- resolution workflow

### 8. Risk domain

Owns:

- pre-trade policy evaluation
- kill switches
- circuit breakers
- allow/reject/resize decisions

This boundary should sit between `OrderIntent` and broker submission.

## Revised Authoring Model

The second review round improved the authoring model substantially.

The cleanest greenfield authoring workflow is:

### 1. BlueprintDraftDocument

One mutable draft record.

Contains:

- `spec`
- `layout`
- `documentSchemaVersion`
- `draftRevision`

### 2. BlueprintChangeSet

A proposed semantic change against a specific draft revision.

This becomes the central authoring abstraction for AI-assisted editing.

Suggested shape:

```ts
type BlueprintChangeSet = {
  changeSetId: string
  blueprintId: string
  baseDraftRevision: string
  authorType: 'human' | 'ai' | 'system'
  operations: GraphOperation[]
  createdAt: string
}
```

Rules:

- AI proposes change sets
- change sets are validated against the base draft revision
- stale change sets are rejected or rebased
- semantic changes and layout changes should be separable

This is simpler and safer than giving AI direct draft mutation rights.

### 3. BlueprintVersion / StrategyRelease

The release review suggested that a published artifact should be stronger than a casual immutable snapshot.

So the published object should be treated as a release artifact with:

- spec snapshot hash
- executable snapshot hash
- compiler/engine version
- signer identity
- approval record
- provenance/attestation metadata

Whether we call this `BlueprintVersion` or `StrategyRelease`, the point is the same: it must be immutable, trusted, and promotable.

## Revised Release Model

The release review proposed a stronger control-plane chain:

1. `BlueprintDraft`
2. `StrategyRelease`
3. `DeploymentTarget`
4. `Activation`
5. `StrategyInstance`

This is worth adopting conceptually even if naming changes.

### Suggested release chain

#### Draft

- mutable
- non-deployable

#### Release

- immutable
- signed/provenanced
- approved artifact

#### DeploymentTarget

- stable target definition
- environment/account/venue/policy boundary

#### Activation

- binds one release to one deployment target
- binds one instrument/market snapshot
- records who activated it and under what approvals

#### StrategyInstance

- runtime execution instance pinned to release + activation + snapshots

This is cleaner and more governable than using one `StrategyDeployment` object to carry every concern.

## Revised Simplicity Standard

The simplicity review produced a good constraint:

> use as few top-level durable entities as possible, but do not simplify away financial truth or deployment control

That means:

### Keep simple

- one mutable draft
- one change-set abstraction
- one immutable release/version artifact
- one activation/deployment layer
- one strategy instance model

### Do not oversimplify

- order intent vs broker order vs fill vs ledger
- risk decisions
- reconciliation records
- approval and release governance

## Updated final recommendation

If rebuilding from scratch for a relatively simple but financially serious system, the best architecture is now:

### Authoring

1. `BlueprintDraftDocument`
2. `BlueprintChangeSet`

### Release / governance

3. `StrategyRelease` (or hardened `BlueprintVersion`)
4. `DeploymentTarget`
5. `Activation`

### Runtime

6. `StrategyInstance`
7. `DecisionRecord` / `RunEventLog`

### Financial truth

8. `OrderIntent`
9. `RiskDecision`
10. `BrokerOrder`
11. `Fill`
12. `LedgerEntry`
13. `ReconciliationEvent`
14. `ReconciliationBreak`

And the hard rules are now:

1. stable market refs in authored config
2. instrument binding at activation time, not as an editor cache
3. AI proposes change sets; it does not directly own the draft
4. releases are immutable and provenance-backed
5. activations are explicit and auditable
6. evaluator emits intents, not side effects
7. risk gates, execution, accounting, and reconciliation are separate domains
8. ledger truth is account/portfolio-owned, not strategy-owned

## Final greenfield answer after all review rounds

If we truly rebuilt this from scratch tomorrow, with no concern for current code inertia, the architecture I would now choose is:

- **one mutable draft + change-set based authoring**
- **one immutable signed release artifact**
- **explicit deployment target and activation objects**
- **one strategy instance runtime model**
- **separate financial truth domains for intents, orders, fills, ledger, and reconciliation**
- **stable market refs plus activation-time instrument binding**

This is simpler than the first greenfield draft in the right places, and stricter where a financial application actually needs rigor.

## Third Independent Review Round

The architecture was then reviewed again with three narrower lenses:

1. market identity and instrument binding
2. strategy DSL / node model / execution semantics
3. production rollout and operator control plane

This third round did not overturn the architecture, but it sharpened several core abstractions.

### Shared conclusions from the third review round

1. the overall direction is now much stronger than the early drafts
2. market identity still needed a more explicit multi-stage model
3. the generic node/graph model may still be too open-ended as the primary strategy language
4. rollout/activation needed a more operator-centric control model

### New issues surfaced by the third review round

#### 1. `MarketRef` is still too overloaded

The review argued that `MarketRef` was trying to serve too many phases at once:

- human-authored market intent
- venue/native market identity
- tradable outcome instrument identity

That is too much responsibility for one type.

The cleaner model is:

1. `MarketSelector` in authored config
2. `InstrumentBinding` at activation time
3. `BoundInstrumentId` in runtime/orders/fills/ledger attribution

This is more explicit and safer.

#### 2. `eventSlug` should not be part of canonical tradable identity

The review correctly pushed back on using slugs as part of the true market identity.

Slugs are useful for:

- search
- UI
- operator review

But not as the durable identity primitive for a financial system.

Where possible, canonical binding should anchor on venue-native stable ids such as:

- condition-like ids
- outcome indices
- token/instrument ids at binding time

#### 3. Reference data snapshots are not just caches

The review pointed out that reference data snapshots are part of the audit trail and reproducibility model.

That means market/reference snapshots should be treated as first-class durable records, not just optional caches.

#### 4. The generic node registry is still too powerful for the primary strategy language

One reviewer challenged the idea that a financially serious strategy platform should use a fully generic graph-native language as its primary authoring model.

The concern is valid:

- arbitrary node behavior weakens static analysis
- approvals become harder to reason about
- AI can generate semantically valid but strategically unclear graphs
- stateful nodes become mini-plugins with hard-to-review semantics

The review suggested a stricter domain DSL or AST as the true strategy language, with the graph/editor as a projection.

#### 5. Production rollout still needed a stronger operator control model

The prior revision added deployment and activation, but the rollout review argued that what operators really need is a first-class `Rollout` control-plane object.

That object should own:

- stage (`paper`, `canary`, `full live`, etc.)
- guardrails
- stop state
- rollback lineage
- approvals
- activation metadata

This is more useful operationally than scattering control semantics across several generic lifecycle fields.

## Revised market and instrument model

This is now the recommended greenfield model.

### 1. MarketSelector

This is the authored strategy-level selection intent.

It should capture *how the user or AI means to select a market*, not the final tradable instrument binding.

Suggested shape:

```ts
type MarketSelector = {
  venue: 'polymarket'
  selectorType: 'explicit' | 'search'
  conditionId?: string
  outcomeIndex?: number
  searchQuery?: string
}
```

### 2. ReferenceSnapshot

This is a first-class durable record, not a cache.

Suggested shape:

```ts
type ReferenceSnapshot = {
  referenceSnapshotId: string
  venue: 'polymarket'
  capturedAt: string
  sourceVersion: string
  contentHash: string
}
```

### 3. InstrumentBinding

This is created at activation time and represents the approved, immutable mapping from strategy selection intent to concrete tradable instrument identity.

Suggested shape:

```ts
type InstrumentBinding = {
  bindingId: string
  releaseId: string
  activationId: string
  referenceSnapshotId: string
  venue: 'polymarket'
  conditionId: string
  outcomeIndex: number
  outcomeLabel: string
  outcomeTokenId: string
  complementTokenId?: string
  collateralAsset: string
  chainId: number
  boundAt: string
  boundBy: string
}
```

### 4. BoundInstrumentId

Runtime, orders, fills, and ledger attribution should use bound instrument identity, not authored selector identity.

This is the final clean separation:

- authored intent: `MarketSelector`
- approved binding: `InstrumentBinding`
- executable identity: `BoundInstrumentId`

## Revised strategy-definition stance

The third review round raised a strong challenge: the architecture may still be too graph-native.

I think this is the most debatable part of the current design.

### Stronger recommendation

If truly rebuilding from scratch, the safest long-term choice may be:

1. canonical authored form is a constrained strategy DSL / AST
2. graph editor is a projection over that DSL
3. node registry remains an implementation detail of the editor/runtime, not the fundamental user-facing language

Example conceptual shape:

```ts
type StrategySpec = {
  marketSelection: MarketSelector[]
  signals: DerivedSignal[]
  rules: Rule[]
  sizing: SizingPolicy
  intentPolicy: IntentPolicy
}

type Rule = {
  when: BooleanExpr
  then: IntentExpr
}
```

Why this is compelling:

- easier to diff and review
- easier to statically validate
- easier to approve in a financial context
- easier to constrain for AI generation

### Current greenfield recommendation on this point

I would now frame the choice like this:

- if optimizing for editor-native flexibility: canonical graph spec is acceptable
- if optimizing for financial reviewability and AI safety: canonical DSL/AST is better

Given the seriousness of the product, I would lean toward **DSL/AST as canonical, graph as projection** if we were truly starting from zero.

## Revised rollout/control-plane model

The rollout review suggested a simpler and stronger operator model:

1. `StrategyRelease`
2. `TradingTarget`
3. `Rollout`
4. ephemeral `RuntimeSession`

This is a good refinement.

### TradingTarget

Stable operational boundary.

Suggested shape:

```ts
type TradingTarget = {
  targetId: string
  environment: 'dev' | 'staging' | 'prod'
  authority: 'paper' | 'live'
  venue: string
  accountId: string
  marketDataSource: string
  executionAdapter: string
  allowedRiskPolicies: string[]
  allowedMarketUniverse?: string[]
}
```

### Rollout

Single authoritative control-plane object for production progression.

Suggested shape:

```ts
type Rollout = {
  rolloutId: string
  targetId: string
  releaseId: string
  authority: 'paper' | 'live'
  stage: 'paper_observation' | 'live_canary' | 'live_full' | 'paused' | 'stopped' | 'rolled_back' | 'retired'
  instrumentBindingSnapshotId: string
  riskPolicyVersion: string
  predecessorRolloutId?: string
  rollbackToRolloutId?: string
  approvals: ApprovalGrant[]
  status: 'draft' | 'awaiting_approval' | 'approved' | 'warming' | 'active' | 'failed'
  stopState: {
    state: 'running' | 'paused' | 'emergency_stop'
    scope: 'strategy' | 'target' | 'account' | 'global'
    cancelOpenOrdersOnStop: boolean
    setBy?: string
    setAt?: string
    reason?: string
  }
}
```

This is better than treating deployment/activation as a few generic status fields.

## Updated greenfield conclusion after all review rounds

After all review rounds, the strongest greenfield answer is now:

### Authoring

- `BlueprintDraftDocument`
- `BlueprintChangeSet`
- strongly consider `StrategySpec` DSL/AST as canonical, with graph as projection

### Release / control plane

- `StrategyRelease`
- `TradingTarget`
- `Rollout`

### Runtime

- `StrategyInstance` or equivalent execution instance
- `DecisionRecord` / `RunEventLog`

### Financial truth

- `OrderIntent`
- `RiskDecision`
- `BrokerOrder`
- `Fill`
- `LedgerEntry`
- `ReconciliationEvent`
- `ReconciliationBreak`

### Market/instrument identity

- `MarketSelector`
- `ReferenceSnapshot`
- `InstrumentBinding`
- `BoundInstrumentId`

And the strongest hard rules are now:

1. strategy config stores selectors, not tradable token ids
2. tradable instrument binding happens at activation/rollout time against a durable reference snapshot
3. runtime and financial records use bound instrument identity only
4. AI proposes change sets, not direct draft mutation
5. releases are signed and provenance-backed
6. rollout is a first-class governed object
7. risk, execution, ledger, and reconciliation are all distinct domains
8. if possible, prefer a constrained strategy DSL/AST over a fully generic graph-native language

## Fourth Independent Review Round

The architecture was then reviewed again from three more specialized angles:

1. persistence and database model
2. risk/control engine design
3. observability, auditability, and reconciliation detail

This review round added an important missing layer: **operational truth and operational projections**.

### Shared conclusions from the fourth review round

1. the direction is now strong enough to be taken seriously as a financial-system architecture
2. the biggest remaining weakness was under-specification of operational state and auditability
3. the architecture needed a clearer distinction between immutable facts, mutable control objects, and rebuildable projections
4. risk needed to become a real control system, not just a named boundary
5. observability/debugging data is not optional in a system handling significant daily assets

### New issues surfaced by the fourth review round

#### 1. Event/fact records alone are not enough

The architecture now has many good append-only facts:

- `OrderIntent`
- `RiskDecision`
- `BrokerOrder`
- `Fill`
- `LedgerEntry`
- `ReconciliationEvent`

But the review correctly pointed out that serious operations also require **authoritative current-state projections** such as:

- current order state
- account balances
- account positions
- buying power reservations
- current rollout state
- strategy health

These are not optional convenience tables. They are required operational surfaces.

#### 2. Risk was still too thin

The prior document identified risk as its own domain, but did not fully model:

- immutable risk policy artifacts
- exposure snapshots
- reservations
- hierarchical limits
- kill-switch semantics
- override grants

That is now required.

#### 3. Auditability still lacked a full causal chain model

The review highlighted that typed domain records are not enough without mandatory cross-cutting identifiers and linkage.

To investigate incidents, the system must be able to correlate:

- authoring change
- release
- rollout
- instrument binding
- decision
- risk check
- execution attempt
- broker state
- fill
- ledger postings
- reconciliation breaks/corrections

That means we need an explicit causal/audit envelope model.

#### 4. Reconciliation needed more structure

The review reinforced that reconciliation is not just a set of events. It needs its own typed subsystem:

- external snapshots
- reconciliation runs
- breaks
- resolutions
- corrections

#### 5. The architecture needed a clearer persistence taxonomy

The review proposed a useful three-layer persistence model:

1. immutable facts
2. authoritative mutable control objects
3. rebuildable mutable projections

This is the right way to keep the system simple without losing operational safety.

## Revised persistence model

This is now the recommended persistence taxonomy.

### 1. Immutable facts

These are append-only.

Examples:

- `blueprint_change_sets`
- `strategy_releases`
- `release_approvals`
- `reference_snapshots`
- `instrument_bindings`
- `rollout_events`
- `runtime_sessions`
- `decision_records`
- `order_intents`
- `risk_decisions`
- `execution_attempts`
- `broker_order_events`
- `fills`
- `ledger_entries`
- `reconciliation_events`

### 2. Authoritative mutable records

These are the current control/workflow objects.

Examples:

- `blueprint_drafts`
- `trading_targets`
- `rollouts`
- `reconciliation_breaks`

These are mutable because operators need a current stateful control surface.

### 3. Derived mutable projections

These are rebuildable from facts and control objects.

Examples:

- `current_order_state`
- `account_balances`
- `account_positions`
- `buying_power_reservations`
- `current_rollout_state`
- `strategy_health`
- `pnl_views`
- search/embedding indexes

This gives a much clearer answer to “what is truth?”

## Revised risk/control model

The risk domain now needs six first-class durable concepts.

### 1. RiskPolicyVersion

Immutable, signed, approval-backed policy artifact.

Suggested responsibilities:

- rule set snapshot
- hierarchy of limits
- kill-switch rules
- override rules
- effective timestamps
- content hash

### 2. ExposureSnapshot

Authoritative computed view of:

- balances
- positions
- reserved buying power
- open-order notional
- gross/net exposure
- concentration
- realized/unrealized pnl
- reconciliation health

Should support scopes such as:

- global
- account
- portfolio
- strategy
- instrument

### 3. RiskReservation

Created when a pre-trade decision passes, to avoid concurrent oversubscription before broker acknowledgement/fill.

### 4. RiskDecision

This is now explicitly required as a first-class durable record.

It should include at least:

- `policyVersionId`
- `exposureSnapshotId`
- `decision` (`allow` / `reject` / `resize`)
- `checks[]`
- `breaches[]`
- `reservedAmounts`
- `reasonCodes`
- `actorType`

### 5. KillSwitch

Separate from rollout status.

Should support scopes such as:

- strategy
- target
- account
- portfolio
- global

Should support actions such as:

- `block_new`
- `cancel_open`
- `flatten_discretionary`
- `flatten_all`

### 6. OverrideGrant

Time-boxed, narrow, reason-coded operator exception.

This is required for serious operator governance.

## Revised observability and audit model

One of the strongest outcomes from the fourth review round was that every important durable record should carry an audit/causal envelope.

### AuditEnvelope

Suggested mandatory fields:

```ts
type AuditEnvelope = {
  eventId: string
  traceId: string
  correlationId: string
  causationId?: string
  recordedAt: string
  occurredAt: string
  sourceSystem: string
  schemaVersion: number
  releaseId?: string
  rolloutId?: string
  instanceId?: string
  accountId?: string
  boundInstrumentId?: string
  intentId?: string
  brokerOrderId?: string
  externalRequestId?: string
}
```

This should be attached conceptually to:

- `DecisionRecord`
- `RiskDecision`
- `OrderIntent`
- `ExecutionAttempt`
- `BrokerOrder`
- `Fill`
- `LedgerEntry`
- `ReconciliationEvent`
- `ReconciliationBreak`
- `CorrectionRecord`

### ExecutionAttempt

The gap between intent and broker truth now needs to be explicit.

Suggested shape:

```ts
type ExecutionAttempt = {
  executionAttemptId: string
  intentId: string
  idempotencyKey: string
  attemptNo: number
  requestPayloadHash: string
  sentAt: string
  transportResult: string
  brokerAckState?: string
  externalRequestId?: string
  externalOrderId?: string
  errorClass?: string
}
```

### Reconciliation subsystem

The architecture should now explicitly include:

- `ExternalSnapshot`
- `ReconciliationRun`
- `ReconciliationBreak`
- `ReconciliationResolution`
- `CorrectionRecord`

And reconciliation should cover scopes such as:

- orders
- fills
- positions
- cash
- fees

### Invariants

The review also recommended explicit invariant tracking.

Examples:

- every fill maps to exactly one ledger posting set
- no duplicate broker submission for the same idempotency key
- portfolio state equals ledger projection
- external balances/orders/positions reconcile within tolerance
- every active rollout has fresh reference snapshots

These invariants should be persisted as first-class results, not just logs.

## Revised final greenfield architecture after the fourth review round

At this point, the strongest clean-slate architecture is:

### Authoring and release

- `BlueprintDraftDocument`
- `BlueprintChangeSet`
- `StrategyRelease`

### Control plane

- `TradingTarget`
- `Rollout`
- `KillSwitch`
- `OverrideGrant`

### Runtime and decisioning

- `StrategyInstance`
- `DecisionRecord`
- `RiskDecision`
- `ExecutionAttempt`

### Financial truth

- `OrderIntent`
- `BrokerOrder`
- `Fill`
- `LedgerEntry`

### Reconciliation

- `ExternalSnapshot`
- `ReconciliationRun`
- `ReconciliationEvent`
- `ReconciliationBreak`
- `ReconciliationResolution`
- `CorrectionRecord`

### Derived projections

- `current_order_state`
- `account_balances`
- `account_positions`
- `buying_power_reservations`
- `strategy_health`
- `pnl_views`

### Identity and reference data

- `MarketSelector`
- `ReferenceSnapshot`
- `InstrumentBinding`
- `BoundInstrumentId`

## Final greenfield answer at this stage

If we stopped iterating today, the strongest answer would now be:

1. canonical authored strategy should likely be a constrained DSL/AST, with graph as a projection
2. AI should propose immutable change sets against drafts, not directly edit canonical state
3. release artifacts should be immutable, signed, and provenance-backed
4. rollout should be a first-class governed operator object
5. tradable identity should be modeled as selector -> reference snapshot -> instrument binding -> bound instrument id
6. evaluator should emit intents, not direct side effects
7. risk should be a first-class control system with policies, snapshots, reservations, decisions, kill switches, and overrides
8. financial truth should live in intents/orders/fills/ledger, not in strategy state
9. reconciliation should be a fully modeled subsystem
10. immutable facts, mutable control objects, and rebuildable projections should be kept distinct

## Fifth Independent Review Round

The architecture was then reviewed again from three more angles:

1. compliance / governance / evidence preservation
2. market-data architecture and freshness guarantees
3. failure recovery, resumability, and disaster recovery

This round pushed the architecture beyond structure into **operational defensibility**.

### Shared conclusions from the fifth review round

1. the architecture is now structurally strong, but still needed stronger operational guarantees
2. append-only facts are necessary but not sufficient for defensible governance
3. market/reference data needed to be modeled as operational truth, not just identity support
4. recovery semantics needed to be explicit, not implied

### New issues surfaced by the fifth review round

#### 1. Governance needed explicit evidence and approval policy enforcement

The architecture had approvals and signatures, but the review correctly noted that this is not enough without:

- formal approval policies
- segregation-of-duties rules
- approval quorum rules
- self-approval prevention
- expiration/revocation semantics
- evidence bundles and retention classes

#### 2. Market data was still one layer too abstract

The architecture had:

- `MarketSelector`
- `ReferenceSnapshot`
- `InstrumentBinding`

But it still did not define:

- normalized live market-data events
- latest-state projections with freshness semantics
- decision input snapshots
- data quality flags

That is now required for a financially serious live/backtest system.

#### 3. Recovery was still not operationally explicit enough

The architecture had:

- intents
- execution attempts
- broker orders
- reconciliation

But it did not yet fully define:

- crash-safe execution states
- outbox truth boundaries
- lease/fencing semantics
- broker-ack ambiguity handling
- resumable reconciliation cursors/watermarks
- disaster recovery behavior

## Revised governance and evidence model

The architecture should now explicitly include the following governance/evidence concepts.

### 1. ApprovalPolicy

This should be a first-class durable object.

It should define:

- scope
- required approver roles
- independence rules
- quorum
- self-approval prohibition
- expiration rules
- revocation rules
- break-glass path rules
- required evidence classes

### 2. GovernanceEvidence

This should be a first-class durable evidence bundle linked from:

- releases
- rollouts
- overrides
- corrections
- reconciliation resolutions

It should be able to hold or reference:

- rendered diffs
- payload hashes
- approval decisions
- ticket/runbook linkage
- attachments
- human rationale
- signer identity/certificates
- evidence retention metadata

### 3. AIProposalEvidence

This should be explicit for AI-originated changes.

It should capture at least:

- model identity/version
- tool usage / data sources
- base draft revision
- prompt/request summary
- produced diff / change set
- validator results
- reviewer disposition
- final applied change-set linkage

### 4. Extended AuditEnvelope

The earlier `AuditEnvelope` should now be understood as part of a broader evidence model.

Additional useful fields include:

- `actorAuthContextId`
- `approvalPolicyId`
- `policyVersionId`
- `evidenceBundleId`
- `requestPayloadHash`
- `previousStateHash`
- `resultStateHash`
- `retentionClass`
- `legalHoldStatus`

## Revised market-data architecture

The market/instrument identity model now needs a corresponding market-data model.

### 1. MarketDataEvent

Append-only normalized feed event.

Suggested shape:

```ts
type MarketDataEvent = {
  eventId: string
  boundInstrumentId: string
  eventType: 'quote' | 'trade' | 'book' | 'bar' | 'status'
  eventTime: string
  ingestedAt: string
  sourceSeq?: string
  payload: unknown
  qualityFlags: string[]
}
```

This should be the common live/backtest feed truth.

### 2. MarketState

Latest-state projection used by live decisioning.

Suggested shape:

```ts
type MarketState = {
  boundInstrumentId: string
  asOf: string
  lastEventTime: string
  sourceLagMs: number
  freshUntil: string
  stalenessClass: 'fresh' | 'degraded' | 'stale' | 'dead'
  qualityFlags: string[]
  payload: unknown
}
```

### 3. DecisionInputSnapshot

Durable snapshot of exactly what the evaluator saw for one decision.

Suggested shape:

```ts
type DecisionInputSnapshot = {
  decisionInputSnapshotId: string
  instanceId: string
  occurredAt: string
  bindingIds: string[]
  referenceSnapshotId: string
  marketStateRefs: string[]
  signalValues: Record<string, unknown>
  qualityFlags: string[]
  freshnessSummary: string
}
```

This is the missing bridge between live decisioning and replayable backtests.

### 4. Binding freshness and validity

`InstrumentBinding` should be treated as immutable, but its validity over time must be checked.

Useful fields/concepts include:

- `bindingStatus`
- `verifiedAt`
- `verificationReferenceSnapshotId`
- `validUntil`
- `reasonCodes[]`

This avoids the trap of a technically immutable but operationally stale binding.

### 5. Quality and freshness rules

The architecture should define shared quality flags such as:

- `stale`
- `partial`
- `gap_detected`
- `out_of_order`
- `duplicate`
- `crossed_market`
- `halted`
- `suspended`
- `resolved_market`
- `binding_unverified`
- `reference_incomplete`
- `late_arrival`
- `manual_override`

And the control rule should be:

> strategy logic should not interpret these directly; risk/control should.

## Revised recovery and resumability model

The architecture now needs an explicit crash/recovery stance.

### 1. Database is the source of truth

All authoritative facts, control-object transitions, and outbox records should be committed to the primary relational database first.

Queues are transport, not truth.

### 2. Crash-safe execution state machine

`OrderIntent` / execution flow should include explicit states such as:

- `created`
- `ready_for_risk`
- `risk_approved`
- `ready_for_dispatch`
- `dispatching`
- `acknowledged`
- `ack_unknown`
- `working`
- `partially_filled`
- `filled`
- `cancel_pending`
- `cancelled`
- `rejected`
- `reconciliation_required`
- `closed`

The key recovery rule:

> after timeout or crash, do not blindly resend from `ack_unknown`; reconcile broker truth first using idempotency keys / client order ids.

### 3. Transactional outbox

Authoritative writes should create durable outbox records in the same transaction.

This gives:

- crash-safe dispatch
- replayable queues
- no queue-as-truth anti-pattern

### 4. Lease + heartbeat + fencing

Active workers should use:

- lease expiry
- heartbeat
- monotonically increasing fence token

This helps prevent zombie workers and split-brain behavior after crash/partition/failover.

### 5. Reconciliation as recovery mechanism

Reconciliation should not just detect problems. It should be able to recover from them.

This implies:

- persisted cursors/watermarks
- replay windows
- incremental ingestion
- periodic full snapshots
- synthesis of missing internal facts from external truth when necessary

### 6. Disaster recovery stance

The architecture should at least assume:

- single-writer primary database
- PITR / WAL-style recovery
- object-store persistence for releases/reference snapshots/evidence
- no active-active live trading initially

And after failover, recovery should include:

1. replay outbox
2. reconcile orders/fills/cash/positions
3. validate kill-switch state
4. validate binding/reference freshness
5. only then re-enable live dispatch

## Revised final greenfield architecture after the fifth review round

At this stage, the strongest architecture includes all of the prior recommendations plus:

### Governance and evidence

- `ApprovalPolicy`
- `GovernanceEvidence`
- `AIProposalEvidence`
- richer `AuditEnvelope`

### Market data and replayability

- `MarketDataEvent`
- `MarketState`
- `DecisionInputSnapshot`
- explicit binding freshness model

### Recovery and crash consistency

- crash-safe execution state machine
- transactional outbox
- lease/heartbeat/fencing
- reconciliation cursors and snapshot-based recovery
- explicit disaster-recovery stance

## Final greenfield answer right now

If we stopped the iteration cycle now, the best answer is:

1. canonical strategy should likely be a constrained DSL/AST, with graph as projection
2. AI should propose immutable change sets against mutable drafts
3. releases should be signed, provenance-backed, and approval-policy governed
4. rollout should be a first-class operator control object
5. market selection should flow through selector -> reference snapshot -> instrument binding -> bound instrument id
6. live and backtest should share normalized market-data events and durable decision-input snapshots
7. evaluator emits intents only; execution uses crash-safe outbox/idempotent dispatch
8. risk should use policy artifacts, exposure snapshots, reservations, kill switches, and overrides
9. financial truth should live in intents/orders/fills/ledger, not strategy state
10. reconciliation should be both a correctness domain and a recovery mechanism
11. immutable facts, mutable control objects, and rebuildable projections should remain distinct
12. governance evidence and causal traceability should be explicit, not incidental

## Sixth Independent Review Round

The architecture was then reviewed again from three more angles:

1. performance / scaling / storage growth
2. collaboration / review workflow / AI-human authoring UX
3. scope simplification and smallest viable serious architecture

This round exposed the main remaining tension in the design:

> how do we keep the financial-grade control plane without turning the whole product into a giant architecture project?

### Shared conclusions from the sixth review round

1. the architecture is now strong enough to be credible, but it is at risk of becoming too heavy
2. the biggest remaining danger is now overbuilding, not under-thinking
3. the data plane must stay lighter than the governance plane
4. the collaboration workflow needs to stay understandable to humans, not just formally correct

### New issues surfaced by the sixth review round

#### 1. The hot path is still too heavy if implemented literally

The review correctly pointed out that the architecture should not treat high-rate market data and low-rate business truth as the same storage problem.

What should stay synchronous and durable on the hot path:

- `OrderIntent`
- `RiskDecision`
- `RiskReservation`
- outbox dispatch records
- `ExecutionAttempt` transitions
- `BrokerOrder` transitions
- `Fill`
- `LedgerEntry`
- account risk/exposure deltas
- kill-switch / rollout state transitions

What should generally move off the hot path:

- raw high-rate market-data archives
- verbose run-event chatter
- rich evidence rendering
- broad analytics / pnl materialization
- deep historical replay indexes

#### 2. Collaboration/review flow can become too fragmented

The review found that the chain of:

- draft
- proposal/change set
- release
- rollout
- evidence bundles
- approvals

is defensible, but can become hard to explain and operate if every object feels like a separate approval workflow.

The best simplification is:

- **proposal review** changes the draft
- **release approval** makes an artifact deployable
- **rollout approval** makes it live

That is the clearest operational model.

#### 3. The DSL/AST recommendation may still be overbuild for v1

The review challenged the idea that financial seriousness automatically requires a custom DSL from day one.

That is a fair pushback.

The narrower and more practical recommendation is now:

- keep the option of DSL/AST as a long-term direction
- but for v1, a **typed constrained graph spec** may be enough if:
  - node catalog is narrow
  - semantics are stable
  - validation is strong
  - release/runtime boundaries are strict

#### 4. Some governance/evidence concepts can be deferred as separate domains

The review argued that we probably do not need a fully separate governance meta-platform on day one.

For v1, a simpler approach is acceptable if it still preserves:

- immutable approval records
- evidence bundle references
- causal IDs
- approver independence
- release/rollout auditability

In other words:

- keep the **functionality**
- reduce the number of standalone architecture nouns where possible

## Revised scaling and hot-path stance

This is now the recommended principle.

### Hot path

Hot-path writes should be limited to business/control truth only.

That means synchronously durable writes should mostly be:

- `OrderIntent`
- `RiskDecision`
- `RiskReservation`
- durable outbox record
- `ExecutionAttempt` transition
- `BrokerOrder` transition
- `Fill`
- `LedgerEntry`
- `current_order_state`
- account-scoped exposure / reservation deltas
- rollout / kill-switch state changes

### Async / cold path

These can be asynchronous, sampled, tiered, or archived elsewhere:

- raw market-data event archives
- verbose evaluation traces
- large evidence payload materialization
- strategy-health rollups
- pnl analytics
- replay indexes
- search/embedding indexes

### Practical storage tiers

The architecture should now explicitly assume:

1. OLTP database for business/control truth
2. latest-state/projection store for hot operational reads
3. object/cold storage for heavy replay/evidence archives
4. optional analytics store for historical reporting

## Revised collaboration and review model

The architecture should now be understood as having **two review gates** and **one live-control gate**.

### 1. Proposal review

Purpose:

- decide whether a human or AI proposal should modify the mutable draft

Should show:

- semantic diff
- optional layout diff
- validator output
- affected markets/rules/risk summary

### 2. Release approval

Purpose:

- decide whether current draft state becomes an immutable deployable artifact

Should show:

- release diff vs currently active release
- validation summary
- evidence summary
- approval status

### 3. Rollout approval

Purpose:

- decide whether a release becomes live on a given trading target / rollout stage

Should show:

- target/account/risk policy
- binding freshness
- current incidents / reconciliation health
- canary or stage plan
- rollback target

This is much simpler than letting every object become its own ad hoc review workflow.

## Smallest viable serious architecture

This is now the best "if we had to cut this down without losing seriousness" profile.

### Keep as first-class

1. `BlueprintDraft`
2. `BlueprintChangeSet`
3. `StrategyRelease`
4. `TradingTarget`
5. `Rollout`
6. `RuntimeSession` or thin `StrategyInstance`
7. `DecisionRecord`
8. `OrderIntent`
9. `RiskDecision`
10. `ExecutionAttempt`
11. `BrokerOrder`
12. `Fill`
13. `LedgerEntry`
14. `ExternalSnapshot`
15. `ReconciliationBreak`
16. `CorrectionRecord`
17. `MarketSelector`
18. `ReferenceSnapshot`
19. `InstrumentBinding`
20. derived projections for orders, balances, positions, reservations, rollout health

### Strong candidates to defer or collapse in v1

- canonical DSL/AST as a separate authored form
- standalone governance/evidence subdomains beyond what is needed for approval records + evidence bundles
- full raw market-data archive as part of the primary transactional architecture
- richer reconciliation taxonomy if a simpler break/correction workflow is enough initially
- overly broad run-event persistence for every no-op evaluation tick

## Updated practical recommendation

If the goal is now:

- financially serious
- operationally auditable
- but still buildable by a small team

then the strongest recommendation is:

1. keep the strict control-plane and financial-truth boundaries
2. keep the authored model and rollout model reviewable and simple
3. keep the runtime hot path narrow
4. defer full platformization where the value is not yet proven

That means the architecture should aim for:

- **strong truth boundaries**
- **narrow hot path**
- **simple review workflow**
- **strict rollout and risk controls**
- **incremental sophistication in evidence, replay, and DSL design**
