# Blueprint Architecture Decision Memo

Date: 2026-04-05

## Purpose

This is the short, blunt version.

The other docs preserve research and review history. This memo is the distillation:

- what is wrong with the current code shape
- what parts of the larger greenfield architecture are probably overbuilt
- what the smallest financially serious v1 should be
- what to explicitly reject

This document is meant to be opinionated.

## Brutal Assessment

The current branch has real fixes, but the architecture conversation drifted into abstraction sprawl.

The core risks are now:

1. solving every future problem now
2. inventing too many nouns
3. confusing domain concepts with implementation/storage choices
4. making the control plane more elegant than the product is operable
5. over-designing authoring while under-defining runtime hot paths

The strongest criticism is:

> a lot of the architecture discussion was converging on "more objects" instead of a sharper truth model

That is the wrong optimization.

## The Actual Problem To Solve

If this product is going to move real money, the architecture only needs to do a few things extremely well:

1. define strategies in one canonical way
2. make edits reviewable and auditable
3. make releases immutable
4. make live rollout explicit and controllable
5. make order/risk/execution/ledger/reconciliation truth unambiguous
6. recover cleanly from crashes and ambiguity

Everything else is secondary.

## What To Reject

These are the ideas I would explicitly reject for v1.

### 1. Reject a giant architecture-object zoo

If an object does not clearly own durable truth or a required operational workflow, it should probably not be first-class in v1.

Examples to avoid over-formalizing too early:

- separate governance meta-platform objects for everything
- separate activation/deployment/runtime objects if one rollout object can carry the truth
- full raw market-data event architecture in the core OLTP design
- highly decomposed reconciliation taxonomy before the operator workflow exists

### 2. Reject full DSL/AST as a day-one requirement

Financial seriousness does **not** require inventing a custom language on day one.

For v1, a constrained typed graph spec is acceptable if:

- the node catalog is narrow
- ports are explicit
- graph semantics are stable
- release/runtime boundaries are strict
- AI cannot mutate the spec directly

Treat DSL/AST as a likely future direction, not a requirement for first launch.

### 3. Reject treating all events as equal

Do not store high-rate market-data firehoses in the same primary truth path as orders, risk, fills, and ledger.

Business truth and market-data archives are different storage problems.

### 4. Reject direct AI authorship of canonical state

AI should propose changes.
It should not directly own the mutable draft.

### 5. Reject strategy-owned accounting truth

Balances, positions, reservations, and ledger truth must be account/portfolio-owned.
Strategies can be attributed to state changes. They must not own them.

## What To Keep

These are the strongest conclusions that survived repeated review.

### 1. One mutable draft

There should be one current editable blueprint/strategy document.

Call it `BlueprintDraft`.

It should contain:

- canonical strategy spec
- layout/editor data
- current revision
- diagnostics

The strategy spec is canonical. Layout is not semantic.

### 2. One reviewable change-set model

Call it `BlueprintChangeSet`.

This is the right place for:

- AI proposals
- reviewable batch edits
- semantic diffs
- revision-based concurrency control

Humans may edit directly through validated operations.
AI should go through change sets.

### 3. One immutable release artifact

Call it `StrategyRelease`.

This is the only deployable artifact.

It should contain:

- spec snapshot
- compiled executable snapshot
- content hash
- compiler/runtime version
- approval metadata
- evidence reference

No mutable live system should execute draft state.

### 4. One operator rollout object

Call it `Rollout`.

This is the thing operators actually reason about.

It should answer:

- what release is active?
- on what target/account?
- under what risk policy?
- with what instrument binding snapshot?
- at what stage? (`paper`, `canary`, `live`)
- what is the stop state?
- what is the rollback target?

This is better than scattering operational truth across multiple thin lifecycle objects.

### 5. One clean market-identity flow

This survived every review round.

The correct flow is:

1. `MarketSelector` in authored config
2. `ReferenceSnapshot` as durable reference-data evidence
3. `InstrumentBinding` at rollout/activation time
4. `BoundInstrumentId` in runtime/orders/fills/ledger

This is the cleanest way to stop mixing:

- UI search identity
- market presentation data
- venue/native ids
- tradable instrument ids

### 6. One strict execution rule

The evaluator must emit `OrderIntent`s only.

It must not do side effects directly.

That gives you a hard boundary between:

- strategy decisioning
- risk approval
- execution dispatch
- broker truth
- ledger truth

### 7. Distinct financial truth domains

These are not optional if the system handles serious money:

- `OrderIntent`
- `RiskDecision`
- `ExecutionAttempt`
- `BrokerOrder`
- `Fill`
- `LedgerEntry`
- `ReconciliationBreak`
- `CorrectionRecord`

## Smallest Viable Serious Architecture

This is the architecture I would actually recommend building first.

### Canonical authoring

- `BlueprintDraft`
- `BlueprintChangeSet`

### Release and control plane

- `StrategyRelease`
- `TradingTarget`
- `Rollout`
- `KillSwitch`

### Runtime and execution truth

- `RuntimeSession`
- `DecisionRecord`
- `OrderIntent`
- `RiskDecision`
- `RiskReservation`
- `ExecutionAttempt`
- `BrokerOrder`
- `Fill`
- `LedgerEntry`

### Reconciliation and recovery

- `ExternalSnapshot`
- `ReconciliationBreak`
- `CorrectionRecord`

### Identity and reference data

- `MarketSelector`
- `ReferenceSnapshot`
- `InstrumentBinding`
- `BoundInstrumentId`

### Required projections

- `current_order_state`
- `account_balances`
- `account_positions`
- `buying_power_reservations`
- `current_rollout_state`
- `strategy_health`

## Hot Path Vs Cold Path

This is where a lot of architecture docs go bad.

### Hot path: synchronous, durable, minimal

Must be on the hot path:

- `OrderIntent`
- `RiskDecision`
- `RiskReservation`
- dispatch outbox record
- `ExecutionAttempt` transition
- `BrokerOrder` transition
- `Fill`
- `LedgerEntry`
- order state update
- account risk/exposure delta
- rollout / kill-switch state change

### Cold/async path

Do not bloat the hot path with:

- raw high-rate market-data archives
- verbose evaluation traces
- full evidence rendering
- analytics rollups
- heavy replay indexes
- search/embedding indexes

## Review Workflow

Keep it simple.

There are only three reviews that matter:

### 1. Proposal review

Approves a `BlueprintChangeSet` into the mutable draft.

### 2. Release approval

Approves a `StrategyRelease` as deployable.

### 3. Rollout approval

Approves a `Rollout` to become live on a target.

If the workflow needs more approval-bearing objects than that in v1, it is probably overbuilt.

## Non-Negotiable Safety Rules

1. No direct AI mutation of canonical drafts.
2. No draft execution in live runtime.
3. No direct side effects from the evaluator.
4. No strategy-owned accounting truth.
5. No rollout without immutable release + risk policy + binding snapshot.
6. No live trading on stale binding/reference state.
7. No blind resend after broker ambiguity; reconcile first.
8. No mutable repair of financial truth; corrections must be additive.

## What Can Wait

These are good ideas, but they do not need to be first-class v1 requirements:

- canonical DSL/AST instead of typed graph spec
- fully separate governance meta-domain
- full raw market-data event archive in core transactional stack
- highly decomposed reconciliation taxonomy
- exhaustive persistence of every decision-input snapshot
- platform-grade compiler architecture

## Final Recommendation

If forced to make the call now, I would build:

1. a **typed constrained graph spec** as the canonical authored model
2. **change-set based AI/human collaboration**
3. **immutable signed releases**
4. a **single first-class rollout object** for live control
5. **selector -> snapshot -> binding -> bound instrument** identity flow
6. **intent -> risk -> execution -> broker -> fill -> ledger -> reconciliation** financial truth flow
7. **narrow hot path, richer cold path**

That is the smallest architecture I’d trust with serious money without turning the whole thing into a theory project.

## Relationship To The Other Docs

- `2026-04-05-blueprint-schema-research.md`
  - why the current schema is weak
- `2026-04-05-blueprint-greenfield-architecture.md`
  - the full evolving greenfield architecture reference
- this document
  - the stripped-down decision memo
