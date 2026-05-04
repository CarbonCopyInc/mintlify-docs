# Execution Safety Hardening Implementation Plan

> **For Claude:** REQUIRED SUB-SKILL: Use superpowers:executing-plans to implement this plan task-by-task.

**Goal:** Make order execution safe enough for a single-instance production deployment by adding atomic execution claims, approval hardening, better health/readiness checks, end-to-end execution coverage, and immediate-execution order semantics.

**Architecture:** Introduce DB-backed state transitions so order intents can only be claimed once per lifecycle stage, even if multiple code paths race. Keep restart behavior conservative: incomplete `executing` intents are reconciled into a terminal/manual-review state instead of being blindly retried, while health/readiness surfaces whether runtime bootstrap and DB connectivity are actually usable.

**Tech Stack:** TypeScript, Hono, Drizzle ORM, PostgreSQL, Vitest, Privy signer, Polymarket CLOB client.

### Task 1: Atomic intent claims in executor

**Files:**
- Modify: `apps/api/src/executor/order-executor.ts`
- Modify: `apps/api/src/executor/order-intent-processor.ts`
- Test: `apps/api/tests/unit/order-executor.test.ts`

**Step 1: Write the failing test**

Add tests that verify:
- processing only proceeds when a `pending` intent is atomically claimed into `risk_check`
- execution only proceeds when an intent is atomically claimed into `executing`
- duplicate claims fail cleanly without placing a second order

**Step 2: Run test to verify it fails**

Run: `pnpm --filter @blueprints/api test -- order-executor.test.ts`
Expected: FAIL because status transitions currently use unconditional updates.

**Step 3: Write minimal implementation**

Add claim helpers that perform conditional updates such as:
- `pending -> risk_check`
- `approved -> executing`
- `risk_check -> executing`

Use `returning()`/affected-row checks so the executor exits early if another worker/request already claimed the intent.

**Step 4: Run test to verify it passes**

Run: `pnpm --filter @blueprints/api test -- order-executor.test.ts`
Expected: PASS.

### Task 2: Approval route hardening

**Files:**
- Modify: `apps/api/src/routes/orders.ts`
- Test: `apps/api/tests/unit/orders-routes.test.ts`

**Step 1: Write the failing test**

Add tests that verify:
- approving a non-owned intent returns 404
- approving a non-`approved` intent returns 400
- approving the same intent twice does not invoke execution twice

**Step 2: Run test to verify it fails**

Run: `pnpm --filter @blueprints/api test -- orders-routes.test.ts`
Expected: FAIL because the route currently does a read-then-act flow without stronger race protection tests.

**Step 3: Write minimal implementation**

Make the route delegate to executor/processor logic that is safe under retries and double-submits. Keep user ownership enforcement in the route.

**Step 4: Run test to verify it passes**

Run: `pnpm --filter @blueprints/api test -- orders-routes.test.ts`
Expected: PASS.

### Task 3: Health and readiness checks

**Files:**
- Modify: `apps/api/src/app.ts`
- Modify: `apps/api/src/index.ts`
- Modify: `apps/api/src/engine/runtime.ts`
- Test: `apps/api/tests/unit/health.test.ts`
- Test: `apps/api/tests/unit/runtime.test.ts`

**Step 1: Write the failing test**

Add tests that verify:
- `/health` remains a lightweight liveness endpoint
- `/ready` returns non-200 until DB check + runtime bootstrap complete
- `/ready` returns 200 after successful startup initialization

**Step 2: Run test to verify it fails**

Run: `pnpm --filter @blueprints/api test -- health.test.ts runtime.test.ts`
Expected: FAIL because readiness is not currently implemented.

**Step 3: Write minimal implementation**

Track runtime bootstrap state in memory and expose a readiness endpoint that confirms:
- DB is reachable
- runtime recovery completed
- server initialization did not fail

**Step 4: Run test to verify it passes**

Run: `pnpm --filter @blueprints/api test -- health.test.ts runtime.test.ts`
Expected: PASS.

### Task 4: Immediate execution semantics

**Files:**
- Modify: `apps/api/src/executor/polymarket-order-client.ts`
- Test: `apps/api/tests/unit/order-executor.test.ts`

**Step 1: Write the failing test**

Add tests that verify the order client/executor requests immediate execution semantics rather than a resting GTC order.

**Step 2: Run test to verify it fails**

Run: `pnpm --filter @blueprints/api test -- order-executor.test.ts`
Expected: FAIL because the client currently uses a resting GTC order path.

**Step 3: Write minimal implementation**

Switch the Polymarket client to the safest supported immediate execution behavior available in the SDK/docs. If the SDK lacks true IOC/FOK order typing, document and encode the closest safe immediate behavior explicitly in code.

**Step 4: Run test to verify it passes**

Run: `pnpm --filter @blueprints/api test -- order-executor.test.ts`
Expected: PASS.

### Task 5: End-to-end execution integration coverage

**Files:**
- Modify: `apps/api/tests/integration/blueprint-lifecycle.test.ts`
- Modify: `apps/api/tests/integration/setup.ts`
- Modify: `apps/api/src/executor/order-executor.ts` (only if the test exposes missing seams)

**Step 1: Write the failing test**

Add an integration test that verifies:
- blueprint exists for a user
- order intent can be created
- approval-required intent transitions through approval to terminal state
- audit/order rows reflect the transition

Prefer testing the DB-backed lifecycle directly if external Polymarket calls must stay mocked.

**Step 2: Run test to verify it fails**

Run: `pnpm --filter @blueprints/api test:integration`
Expected: FAIL because this lifecycle is not yet covered end to end.

**Step 3: Write minimal implementation**

Add the smallest seam necessary to drive the execution lifecycle in integration tests without requiring live exchange connectivity.

**Step 4: Run test to verify it passes**

Run: `pnpm --filter @blueprints/api test:integration`
Expected: PASS.

### Task 6: Final verification

**Files:**
- Modify as needed from prior tasks

**Step 1: Run focused unit coverage**

Run: `pnpm --filter @blueprints/api test -- order-executor.test.ts orders-routes.test.ts health.test.ts runtime.test.ts`
Expected: PASS.

**Step 2: Run full API unit suite**

Run: `pnpm --filter @blueprints/api test`
Expected: PASS.

**Step 3: Run typecheck**

Run: `pnpm --filter @blueprints/api check-types`
Expected: PASS.

**Step 4: Run integration suite**

Run: `pnpm --filter @blueprints/api test:integration`
Expected: PASS.
