# Agent Runtime Roadmap (Trigger Now, Temporal Later)

Date: 2026-04-04
Owner: AI Chat / Runtime

## Decision Summary

We are moving from request-scoped chat streaming to a durable, server-owned run model.

- Near-term orchestration choice: Trigger.dev
- Long-term option: Temporal (deferred)
- UI role: observer/controller (not execution owner)
- Persistence role: Postgres is product truth for run state and event projection

This is intended to support autonomous execution that continues after user disconnect/navigation.

## Problem Framing (Why This Exists)

The current chat architecture is request-scoped streaming: user request opens SSE, server executes model/tool loop, and state is partially persisted at request end.

That model breaks down for autonomous operation because execution lifetime is coupled to browser/request lifetime.

Observed and expected failure modes:

- Browser leaves/refreshes: stream may abort, finalization may not complete, and state can be partially saved.
- Session/blueprint switches during stream: stale events can apply to wrong UI context without strict run isolation.
- Silent failures (follow-up generation, transient tool issues): user sees missing behavior rather than explicit failure states.
- Limited operational control: no first-class cancel/resume/retry primitives tied to durable run IDs.

The goal is not just "background work". The goal is deterministic product behavior under disconnects, retries, and partial failures.

## Decision Criteria (How We Chose)

We evaluated options against these criteria:

1. Reliability under disconnects and deploy restarts
2. Explicit cancellation/retry semantics
3. Developer velocity for a small TS-heavy team
4. Cost and operational burden in first 90 days
5. Migration safety toward Temporal later

## Alternatives Considered

### Option A: Keep request-scoped SSE as execution owner

Why it looks attractive:

- Minimal immediate work
- Low conceptual overhead

Why we rejected it:

- SSE is transport, not durable orchestration
- Weak guarantees when client disconnects or network blips occur
- Hard to provide reliable cancel/rejoin semantics and clean audit trails

### Option B: DIY queue/workers now (BullMQ/Redis + custom orchestration)

Why it looks attractive:

- Low vendor lock-in
- Full control

Why we deferred it:

- Reimplements reliability primitives ourselves (idempotency, retries, run lifecycle, observability)
- Higher ops burden for current team size
- Slower path to stable autonomous behavior

### Option C: Temporal now

Why it looks attractive:

- Strongest long-term workflow guarantees
- Excellent for complex multi-service sagas and deterministic replay

Why we deferred it:

- Higher integration and mental-model cost right now
- Early product iteration pace favors faster runtime adoption
- We can preserve Temporal-compatible boundaries and migrate later

### Option D: Trigger now, Temporal later (chosen)

Why this wins today:

- Fast path to durable runs with retries/cancel/realtime
- TS-first developer ergonomics aligned with existing stack
- Lets us stabilize product semantics before committing to heavyweight workflow complexity
- Migration risk is manageable if boundaries stay vendor-neutral

## Tradeoff Matrix

| Option | Reliability | Dev Velocity | Ops Burden | Lock-in | 90-day Fit |
|---|---|---|---|---|---|
| Request-scoped SSE only | Low-Med | High initially | Low initially | Low | Poor |
| DIY queue/workers | Med-High | Med | High | Low | Fair |
| Temporal now | High | Med-Low | Med | Med | Good but slower |
| Trigger now -> Temporal later | High enough | High | Low-Med | Med | Best |

## Why This Is Not "Just a React Query Problem"

React Query helps cache and synchronize read models, but the core failure modes are cross-layer:

- runtime lifecycle (task execution ownership)
- transport lifecycle (SSE/WebSocket reconnect)
- persistence lifecycle (partial/final writes)
- side-effect lifecycle (idempotent tool calls)

So the fix is architectural: durable run ownership on server, with frontend observing durable state.

## Why Run IDs Matter More Than Connections

A connection is ephemeral. A run ID is durable.

Design principle:

- Execution and correctness are keyed by `runId`
- UI can disconnect/reconnect any number of times
- System behavior remains deterministic because state transitions are persisted and replayable

## Cost and Product Risk Rationale

If autonomous execution is product-critical, unreliability costs more than vendor spend:

- duplicated side effects (orders/notifications)
- missing final outputs
- support burden from "stuck" runs
- low trust in automation

Trigger reduces immediate reliability risk while preserving optionality for Temporal later.

## Migration Strategy Confidence (Why Temporal Later Is Viable)

Temporal migration pain is mostly about boundary coupling.

We reduce migration pain by:

- keeping orchestration behind app-owned interfaces
- storing app-owned run lifecycle/event models
- isolating side effects in explicit step adapters
- using app-owned idempotency/correlation IDs

If we follow those constraints, migration is execution-layer replacement, not product rewrite.

## Why Trigger Now

- Fastest path for a TypeScript/TanStack/Node team to get durable background runs
- Built-in retries, cancellation, idempotency primitives, queues/concurrency, and realtime run status
- Lower integration complexity than Temporal for current team size/scope

## Why Temporal Later

Temporal remains a strong future fit for strict deterministic replay, deeper workflow governance, and complex multi-service orchestration.

Deferral is acceptable if we keep runtime boundaries vendor-neutral now.

## Target Architecture

### Planes

- Control plane (API + web app)
  - Auth, validation, run creation, status reads, cancel requests
- Execution plane (Trigger tasks)
  - Long-running model/tool orchestration, retries, cancellation handling
- Data plane (Postgres)
  - Durable run lifecycle and event history projection

### Core entities

- `agent_runs`
  - `id`, `user_id`, `blueprint_id`, `status`, `idempotency_key`, `trigger_run_id`, `public_access_token`, `last_error`, timestamps
- `agent_run_events`
  - `id`, `agent_run_id`, `seq`, `type`, `payload_json`, `created_at`

### Run statuses

`queued | running | waiting_input | completed | failed | cancel_requested | cancelled`

## API Contract (v1)

- `POST /api/agent-runs`
  - Validates input/auth
  - Creates `agent_runs` row
  - Triggers orchestrator task
  - Stores trigger linkage (`trigger_run_id`) and idempotency key
  - Returns app `runId`

- `GET /api/agent-runs/:id`
  - Ownership-checked status/read endpoint
  - Returns normalized run state + progress/result projection

- `POST /api/agent-runs/:id/cancel`
  - Ownership-checked cancellation request
  - Calls Trigger run cancel and marks local state

## Trigger Task Boundaries

- `agent-orchestrator` (single source of run lifecycle/progress)
- child tasks for flaky/external operations (retriable units)
- finalize step for commit/summary

Required patterns:

- Use metadata updates for progress/status
- Use idempotency keys for side-effecting steps
- Use cancellation signal and cleanup logic

## Frontend Model

- Frontend stores `runId`, not transport connection state
- Reconnects by `runId` and renders status/progress from durable state
- Chat/session/blueprint switches must not mutate active durable run unless user explicitly cancels

## Rollout Plan

### PR 1: Durable backbone

- Add DB schema (`agent_runs`, `agent_run_events`)
- Add start/status/cancel API endpoints
- Persist run linkage and status transitions

### PR 2: Trigger scaffold

- Add Trigger config and orchestrator task
- Emit run progress metadata and persist milestones
- Add retry and idempotency strategy

### PR 3: Reconnectable UI

- Add run-driven UI state by `runId`
- Add reconnect/read behavior after refresh/navigation

### PR 4: Race hardening

- Eliminate stale cross-session/blueprint writes
- Guard against late stream/event application after context switch

### PR 5: Follow-up and UX integration

- Tie follow-up generation to durable run context
- Make failures explicit (no silent empty success)

## Guardrails For Future Temporal Migration

1. Keep an orchestration adapter boundary (`startRun/getRun/cancelRun`) in app code.
2. Keep DB lifecycle/event schema vendor-neutral.
3. Isolate external side effects into explicit step adapters with idempotency keys.
4. Use app-owned correlation IDs and request hashes.

If these are maintained, Temporal migration is primarily an execution-layer swap, not a product rewrite.

## Risks / Anti-patterns

- Request-scoped SSE as execution owner
- Missing idempotency at side-effect boundaries
- Silent failure masking (e.g., returning empty success on backend errors)
- Weak ownership checks on run/session mutations
- No payload limits and no per-user concurrency controls

## Test Checklist

- Ownership tests for start/get/cancel endpoints
- Idempotency dedupe tests
- Cancellation behavior tests
- Reconnect/resume UI tests by `runId`
- Session/blueprint switch race tests
- Oversized payload rejection tests
