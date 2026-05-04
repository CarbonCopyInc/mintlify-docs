# Runtime Resume And Order Pipeline Implementation Plan

> **For Claude:** REQUIRED SUB-SKILL: Use superpowers:executing-plans to implement this plan task-by-task.

**Goal:** Restore running blueprints automatically on API startup and wire order intents into a working execution pipeline with approval support.

**Architecture:** Add a runtime bootstrap path that reloads persisted `running` blueprints from Postgres, re-registers them with the orchestrator, and reconciles feed subscriptions before the server accepts traffic. Introduce a runtime-owned order intent processor that executes newly created intents, resumes unfinished intents after restart, and exposes approval-driven execution through the orders routes.

**Tech Stack:** Node.js, TypeScript, Hono, Drizzle ORM, Postgres, Vitest, Polymarket CLOB client, Privy signer.

### Task 1: Runtime startup recovery

**Files:**
- Modify: `apps/api/src/engine/runtime.ts`
- Modify: `apps/api/src/index.ts`
- Test: `apps/api/tests/unit/runtime.test.ts`

**Step 1: Write the failing tests**

Add tests that verify:
- startup recovery reloads persisted running blueprints and calls orchestrator/feed bridge registration
- runtime shutdown destroys long-lived components cleanly

**Step 2: Run test to verify it fails**

Run: `pnpm --filter @blueprints/api test -- runtime.test.ts`
Expected: FAIL because runtime has no recovery/bootstrap behavior.

**Step 3: Write minimal implementation**

Add a runtime bootstrap/recovery method that:
- queries `blueprints` where `status = 'running'`
- validates/loads definitions
- registers each blueprint with the orchestrator
- reconciles feed subscriptions
- exposes this as a startup call from `apps/api/src/index.ts`

Also update shutdown handling to include runtime destruction and `SIGTERM` support.

**Step 4: Run test to verify it passes**

Run: `pnpm --filter @blueprints/api test -- runtime.test.ts`
Expected: PASS.

### Task 2: Order intent processor and runtime wiring

**Files:**
- Create: `apps/api/src/executor/polymarket-order-client.ts`
- Create: `apps/api/src/executor/order-intent-processor.ts`
- Modify: `apps/api/src/executor/order-executor.ts`
- Modify: `apps/api/src/engine/postgres-effect-handler.ts`
- Modify: `apps/api/src/engine/runtime.ts`
- Test: `apps/api/tests/unit/order-executor.test.ts`
- Test: `apps/api/tests/unit/postgres-effect-handler.test.ts`

**Step 1: Write the failing tests**

Add tests that verify:
- new order intents are enqueued for execution when created
- approved intents can be executed without re-running the whole creation flow
- runtime resumes unfinished intents on startup

**Step 2: Run test to verify it fails**

Run: `pnpm --filter @blueprints/api test -- order-executor.test.ts postgres-effect-handler.test.ts runtime.test.ts`
Expected: FAIL because intents are only persisted, not processed.

**Step 3: Write minimal implementation**

Add a runtime-owned processor that:
- serializes/deduplicates intent execution by intent id
- processes `pending` intents automatically
- resumes `pending`, `risk_check`, and `executing` intents after restart
- allows explicit execution of `approved` intents

Update `PostgresEffectHandler.onOrderIntent()` to return the created intent id and notify the processor. Add a real Polymarket-backed order client for the executor using stored user credentials and Privy signing.

**Step 4: Run test to verify it passes**

Run: `pnpm --filter @blueprints/api test -- order-executor.test.ts postgres-effect-handler.test.ts runtime.test.ts`
Expected: PASS.

### Task 3: Orders routes for list, detail, approval

**Files:**
- Modify: `apps/api/src/routes/orders.ts`
- Test: `apps/api/tests/unit/orders-routes.test.ts`

**Step 1: Write the failing tests**

Add tests that verify:
- authenticated users can list their order intents
- users can fetch a single order intent they own
- `POST /:id/approve` only works for owned intents in `approved` state and triggers execution

**Step 2: Run test to verify it fails**

Run: `pnpm --filter @blueprints/api test -- orders-routes.test.ts`
Expected: FAIL because the router is currently stubbed.

**Step 3: Write minimal implementation**

Implement route handlers backed by Drizzle queries and runtime processor execution.

**Step 4: Run test to verify it passes**

Run: `pnpm --filter @blueprints/api test -- orders-routes.test.ts`
Expected: PASS.

### Task 4: Verify the full API surface

**Files:**
- Modify as needed from prior tasks
- Test: `apps/api/tests/unit/*.test.ts`

**Step 1: Run focused unit coverage**

Run: `pnpm --filter @blueprints/api test -- runtime.test.ts order-executor.test.ts postgres-effect-handler.test.ts orders-routes.test.ts orchestrator.test.ts`
Expected: PASS.

**Step 2: Run full API unit suite**

Run: `pnpm --filter @blueprints/api test`
Expected: PASS.

**Step 3: Run integration suite if Postgres is available**

Run: `pnpm --filter @blueprints/api test:integration`
Expected: PASS or actionable infra failure if external DB is unavailable.
