# Predicate System Architecture Overview

Audience: technical co-founder onboarding
Date: 2026-04-04

## 1) Executive Overview

Predicate is a TypeScript monorepo for automated Polymarket trading workflows. Users define graph-based blueprints in the web app, deploy them via the API, and the runtime executes them by subscribing to live feeds, evaluating DAG nodes, producing order intents, running risk checks, and reconciling execution outcomes against Polymarket.

The architecture is intentionally split into:

- `apps/web`: TanStack Start + React UI for blueprint authoring, deployment, portfolio, and settings.
- `apps/api`: Effect/Hono-style typed HTTP API + runtime engine + execution pipeline.
- `apps/bot`: lightweight Telegram webhook service for account linking.
- `packages/shared`: shared API contract, blueprint types, node registry, and DAG execution logic.

```text
Diagram A: Monorepo topology

                 +-------------------------------+
                 |  pnpm/turbo monorepo         |
                 +-------------------------------+
                     |            |            |
                     v            v            v
              +-----------+  +-----------+  +----------------+
              | apps/web  |  | apps/api  |  | apps/bot       |
              | UI + SSR  |  | API+engine|  | Telegram webhook|
              +-----------+  +-----------+  +----------------+
                    \           /   ^              |
                     \         /    |              |
                      v       v     |              v
                    +-------------------------------+
                    | packages/shared               |
                    | API contract + DAG/node types |
                    +-------------------------------+
```

## 2) Runtime System Context

The API runtime is the control plane and execution plane. It owns orchestrator registration, feed subscriptions, order intent processing, and reconciliation workers. Persistent state lives in Postgres, while market data and exchange state are pulled from Polymarket and related infra.

```text
Diagram B: High-level system context

  +----------------+       HTTPS/SSE       +-----------------------+
  | Web Client     | <-------------------> | API (apps/api)        |
  | TanStack/React |                       | Effect handlers/runtime|
  +----------------+                       +-----------+-----------+
                                                        |
                                     SQL (Drizzle)      | ws/http/jsonrpc
                                                        |
                                       +----------------+----------------+
                                       |                                 |
                                       v                                 v
                            +--------------------+            +-----------------------+
                            | PostgreSQL         |            | External services     |
                            | users/blueprints/  |            | - Polymarket CLOB/WS  |
                            | orders/audit/etc.  |            | - RTDS crypto WS       |
                            +--------------------+            | - Alchemy RPC          |
                                                               +-----------------------+

  +----------------------+       webhook       +---------------------------+
  | Telegram             | <-----------------> | Bot service (apps/bot)    |
  +----------------------+                     | links chat IDs via token   |
                                               +---------------------------+
```

## 3) API + Runtime Internals

The server composes typed handlers from `packages/shared` API definitions. At startup, it restores running blueprints, resumes reconciliation, and starts periodic collectors.

```text
Diagram C: API process internals

 +---------------------------------------------------------------------+
 | Node process (apps/api/src/server.ts)                               |
 |                                                                     |
 |  HttpApiBuilder + handler layers                                    |
 |     |                                                               |
 |     v                                                               |
 |  +----------------------+      +--------------------------------+   |
 |  | Route handlers       | ---> | Runtime singleton             |   |
 |  | auth/blueprints/...  |      | - Orchestrator               |   |
 |  | health/ready/SSE     |      | - FeedBridge                 |   |
 |  +----------------------+      | - EventBus                   |   |
 |                                | - OrderIntentProcessor       |   |
 |                                | - OrderExecutionReconciler   |   |
 |                                +--------------------------------+   |
 |                                                                     |
 |  Background collectors:                                              |
 |   - snapshot collector (portfolio history)                           |
 |   - swap collector (USDC -> USDC.e)                                  |
 |   - deposit sync (Alchemy)                                           |
 +---------------------------------------------------------------------+
```

## 4) Blueprint Evaluation and Effect Emission

When a running blueprint receives a relevant tick, the orchestrator merges prior producer outputs, runs DAG evaluation (`runDAG`), persists node states, and emits effects. Consumer node outputs produce order intents.

```text
Diagram D: Tick-to-effect pipeline

 Market/Crypto Feed tick
         |
         v
 +---------------------+
 | FeedBridge          |
 | source/key routing  |
 +----------+----------+
            |
            v
 +---------------------+       loads/saves       +----------------------+
 | Orchestrator        | <---------------------> | StateStore (Postgres)|
 | processTick/runDAG  |                         +----------------------+
 +----------+----------+
            |
            v
 +---------------------------+
 | EffectHandler             |
 | - audit log entries       |
 | - event bus publish (SSE) |
 | - create order_intent     |
 +-------------+-------------+
               |
               v
        +--------------+
        | order_intents |
        +--------------+
```

## 5) Order Lifecycle and Reconciliation

Execution is deliberately two-stage: submission then reconciliation. The executor writes durable `order_execution_attempts`, and a runtime-owned reconciler polls remote status until terminal outcome.

```text
Diagram E: Order lifecycle state machine

 order_intents.status

   pending
     |
     v
  risk_check ----> rejected
     |
     +----> approved --(manual trigger)--> executing
     |                                       |
     +----------------(auto if allowed)------+ 
                                             v
                                   order submitted
                                             |
                                             v
                            order_execution_attempts.status
                              submitting -> reconciling
                                   |             |
                                   |             +------> failed
                                   |
                                   +--------------------> filled

 terminal intent statuses: filled | failed | rejected
```

```text
Diagram F: Submission + reconciliation sequence

Client/UI     API Handler     OrderProcessor     OrderExecutor      Reconciler      Polymarket
   |              |                |                 |                  |               |
   | deploy/rule  |                |                 |                  |               |
   |------------->|                |                 |                  |               |
   |              | intent created |                 |                  |               |
   |              |--------------->| enqueue         |                  |               |
   |              |                |---------------> | risk + submit     |               |
   |              |                |                 |------------------> | submit order  |
   |              |                |                 | <----------------- | orderId       |
   |              |                |                 | write attempt=     |               |
   |              |                |                 | reconciling        |               |
   |              |                |                 |                  poll------------->|
   |              |                |                 |                  <-----------------|
   |              |                |                 |                  filled/failed     |
   |              |                |                 |                  update DB + SSE    |
```

## 6) Data Model Overview

The core transactional model is user-centric and audit-heavy. Blueprints and order intents are linked tightly, with append-like attempts for reconciliation history and explicit audit rows for traceability.

```text
Diagram G: Core relational model (simplified ERD)

 users (id)
   |1
   |----< blueprints (id, user_id, definition, visual, status)
   |           |
   |           |1
   |           |----< order_intents (id, blueprint_id, user_id, status, token_id, amount)
   |                        |
   |                        |1
   |                        |----< order_execution_attempts (intent_id, attempt_number, status,
   |                        |                               polymarket_order_id, lease fields)
   |
   |----< audit_log (user_id, blueprint_id, event_type, payload)
   |----1 risk_rules (user_id unique)
   |----< portfolio_snapshots (time series)
   |----< cash_flows (deposits/withdrawals)
   |----< telegram_link_tokens (short-lived connect flow)
```

## 7) Realtime and Client Data Flow

The frontend uses React Query and Effect-based typed API wrappers. Live runtime events stream over SSE per blueprint, with snapshot bootstrapping followed by incremental events.

```text
Diagram H: Web client data flow

 +-------------------------+
 | React UI routes         |
 | (TanStack Router/Start) |
 +------------+------------+
              |
              v
 +-------------------------+
 | React Query hooks       |
 | + Effect query bridge   |
 +------------+------------+
              |
              v
 +-------------------------+          +-----------------------+
 | API client / typed API  |  HTTPS   | API handlers          |
 | token via Privy getter  | -------> | auth + domain routes  |
 +-------------------------+          +-----------------------+

 SSE channel per blueprint:
   GET /api/blueprints/:id/stream
      initial snapshot -> event stream (node_fired/order_* / blueprint_*)
```

## 8) Startup/Readiness/Operations

Startup order is explicit to avoid false readiness: bootstrap state transitions from pending -> starting -> ready/error, and `/ready` checks both runtime status and DB connectivity.

```text
Diagram I: Startup and readiness flow

Process start
   |
   v
markRuntimeBootstrapStarted
   |
   v
resumeRunningBlueprints()
   |- reload running blueprints from DB
   |- register orchestrator + feed subscriptions
   |- resume reconciliation attempts
   |- resume in-flight intents
   v
markRuntimeBootstrapSucceeded
   |
   +--> start HTTP server + collectors
   |
   +--> /health = liveness (cheap)
   |
   +--> /ready = runtime ready + DB query succeeds
```

## 9) Deployment Shape (Current)

```text
Diagram J: Single-instance deployment (today)

    [Web app process/CDN] -----> [API process]
                                     |
                                     +--> [PostgreSQL]
                                     +--> [Polymarket WS/CLOB]
                                     +--> [Alchemy]
                                     +--> [ClickHouse (optional)]

    [Telegram] <----webhook---- [Bot process] ----SQL----> [PostgreSQL]

Notes:
- Current runtime model is single API instance with in-memory EventBus.
- Reconciler uses DB-backed lease fields for safer recovery semantics.
- Architecture leaves room for future queue/worker split.
```

## 10) Key Engineering Characteristics

- Typed contract sharing across frontend/backend via `packages/shared` reduces drift.
- Runtime recovery exists for running blueprints and in-flight order processing.
- Execution pipeline favors durability and explicit reconciliation over optimistic fills.
- Audit-first behavior: most lifecycle transitions emit both DB audit rows and SSE events.
- Operationally simple today (single instance), but with clear seams for horizontalization later.
