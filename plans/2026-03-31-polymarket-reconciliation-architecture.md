# Polymarket Reconciliation Architecture Implementation Plan

> **For Claude:** REQUIRED SUB-SKILL: Use superpowers:executing-plans to implement this plan task-by-task.

**Goal:** Replace eager order finalization with a durable execution-attempt and reconciliation architecture that can automatically confirm Polymarket market orders without any manual review path.

**Architecture:** Keep `order_intents` as the business-level record, but add a durable `order_execution_attempts` layer that tracks submission, remote correlation, reconciliation progress, and terminal execution outcome. The executor will submit orders into a nonterminal state, and a runtime-owned reconciler will poll authoritative Polymarket order/trade state until each attempt reaches `filled` or `failed`, resuming automatically after restart.

**Tech Stack:** TypeScript, Hono, Drizzle ORM, PostgreSQL, Vitest, `@polymarket/clob-client`, Privy signer.

### Task 1: Add durable execution-attempt schema

**Files:**
- Modify: `apps/api/src/db/schema.ts`
- Modify: `apps/api/tests/integration/setup.ts`
- Modify: `apps/api/tests/integration/blueprint-lifecycle.test.ts`

**Step 1: Write the failing test**

Add integration coverage that verifies:
- a new `order_execution_attempts` table exists
- attempts reference `order_intents`
- attempt statuses are constrained to the intended lifecycle values
- a single intent can have multiple attempts, but only one active attempt is expected to be leased at a time

**Step 2: Run test to verify it fails**

Run: `pnpm --filter @blueprints/api test:integration -- blueprint-lifecycle.test.ts`
Expected: FAIL because the table/schema does not exist.

**Step 3: Write minimal implementation**

Add `order_execution_attempts` with fields for:
- `id`
- `intentId`
- `attemptNumber`
- `status`
- `polymarketOrderId`
- `remoteOrderStatus`
- `fillPrice`
- `failureReason`
- `lastCheckedAt`
- `nextCheckAt`
- `leaseOwner`
- `leaseExpiresAt`
- `submittedAt`
- `completedAt`
- `createdAt`

Keep the status set minimal and useful, e.g. `submitting`, `reconciling`, `filled`, `failed`.

**Step 4: Run test to verify it passes**

Run: `pnpm --filter @blueprints/api test:integration -- blueprint-lifecycle.test.ts`
Expected: PASS.

### Task 2: Write repository helpers and claim/lease logic

**Files:**
- Create: `apps/api/src/executor/order-execution-attempts.ts`
- Test: `apps/api/tests/unit/order-execution-attempts.test.ts`

**Step 1: Write the failing test**

Add unit tests for helpers that:
- create a new attempt for an intent
- atomically lease a reconciling attempt
- mark attempts as `filled` or `failed`
- refuse duplicate active leases

**Step 2: Run test to verify it fails**

Run: `pnpm --filter @blueprints/api test -- order-execution-attempts.test.ts`
Expected: FAIL because the helper module does not exist.

**Step 3: Write minimal implementation**

Implement the repository helpers using conditional updates and `returning()` semantics. This module should become the only place that mutates `order_execution_attempts` state.

**Step 4: Run test to verify it passes**

Run: `pnpm --filter @blueprints/api test -- order-execution-attempts.test.ts`
Expected: PASS.

### Task 3: Refactor executor to submit and hand off to reconciliation

**Files:**
- Modify: `apps/api/src/executor/order-executor.ts`
- Modify: `apps/api/src/executor/order-intent-processor.ts`
- Modify: `apps/api/tests/unit/order-executor.test.ts`

**Step 1: Write the failing test**

Add tests that verify:
- successful placement creates/updates an execution attempt and leaves the intent nonterminal (`executing` or `reconciling`)
- the executor no longer marks the intent `filled` immediately after submission
- submission rejection still marks the attempt and intent `failed`

**Step 2: Run test to verify it fails**

Run: `pnpm --filter @blueprints/api test -- order-executor.test.ts`
Expected: FAIL because the executor currently finalizes immediately.

**Step 3: Write minimal implementation**

Change the executor so it:
- creates an execution attempt before or during submission
- persists `polymarketOrderId` and transition to `reconciling`
- emits a nonterminal SSE event such as `order_submitted`
- only marks the intent `failed` on authoritative submission failure

**Step 4: Run test to verify it passes**

Run: `pnpm --filter @blueprints/api test -- order-executor.test.ts`
Expected: PASS.

### Task 4: Add Polymarket reconciliation client methods

**Files:**
- Modify: `apps/api/src/executor/polymarket-order-client.ts`
- Modify: `apps/api/tests/unit/polymarket-order-client.test.ts`

**Step 1: Write the failing test**

Add tests that verify:
- submission returns only submission metadata, not local terminal fill decisions
- reconciliation reads remote order state via `getOrder` and/or related trade data
- definitive remote failure states fail immediately
- transient read errors are retried rather than instantly failing the business intent

**Step 2: Run test to verify it fails**

Run: `pnpm --filter @blueprints/api test -- polymarket-order-client.test.ts`
Expected: FAIL because the client currently mixes submission and confirmation logic.

**Step 3: Write minimal implementation**

Split the client into:
- `submitMarketOrder(...)`
- `reconcileOrder(...)`

`reconcileOrder(...)` should return a coarse terminal/nonterminal model suitable for the repository helpers.

**Step 4: Run test to verify it passes**

Run: `pnpm --filter @blueprints/api test -- polymarket-order-client.test.ts`
Expected: PASS.

### Task 5: Add runtime-owned reconciliation worker

**Files:**
- Create: `apps/api/src/executor/order-execution-reconciler.ts`
- Modify: `apps/api/src/engine/runtime.ts`
- Modify: `apps/api/tests/unit/runtime.test.ts`
- Test: `apps/api/tests/unit/order-execution-reconciler.test.ts`

**Step 1: Write the failing test**

Add tests that verify:
- runtime resumes all active/reconciling attempts on startup
- reconciler leases one attempt at a time
- terminal remote states update the attempt and parent intent
- reconciler shutdown stops polling cleanly

**Step 2: Run test to verify it fails**

Run: `pnpm --filter @blueprints/api test -- order-execution-reconciler.test.ts runtime.test.ts`
Expected: FAIL because there is no reconciler.

**Step 3: Write minimal implementation**

Add a runtime-owned reconciler that:
- scans due attempts
- leases them atomically
- calls Polymarket reconciliation methods
- updates attempt + intent state
- emits SSE for `order_submitted`, `order_filled`, and `order_failed`
- resumes after restart

**Step 4: Run test to verify it passes**

Run: `pnpm --filter @blueprints/api test -- order-execution-reconciler.test.ts runtime.test.ts`
Expected: PASS.

### Task 6: Expose reconciled order state to the frontend

**Files:**
- Modify: `packages/shared/src/blueprints/types.ts`
- Modify: `apps/web/src/components/deploy/running-panel.tsx`
- Modify: `apps/web/src/components/deploy/summary-panel.tsx`
- Test: `apps/web/src/components/deploy/__tests__/running-panel.test.tsx` (create if test setup exists; otherwise defer to type-level verification)

**Step 1: Write the failing test**

Add coverage or type assertions that verify:
- nonterminal `order_submitted` is represented in the SSE contract
- terminal `order_filled` / `order_failed` still work
- UI can distinguish “submitted/confirming” from terminal failure

**Step 2: Run test to verify it fails**

Run: `pnpm --filter @blueprints/web check-types`
Expected: FAIL for the new event shape until code is updated.

**Step 3: Write minimal implementation**

Update shared event types and deploy UI to show the lifecycle accurately.

**Step 4: Run test to verify it passes**

Run: `pnpm --filter @blueprints/web check-types`
Expected: PASS, or unrelated pre-existing web errors only.

### Task 7: End-to-end integration coverage

**Files:**
- Modify: `apps/api/tests/integration/blueprint-lifecycle.test.ts`
- Modify any prior files only if tests expose missing seams

**Step 1: Write the failing test**

Add integration coverage for:
- intent creation
- attempt creation
- transition to `reconciling`
- reconciliation to `filled` or `failed`
- audit/event persistence in DB

Use a fake Polymarket client seam rather than live exchange calls.

**Step 2: Run test to verify it fails**

Run: `pnpm --filter @blueprints/api test:integration`
Expected: FAIL because the end-to-end lifecycle is not yet wired.

**Step 3: Write minimal implementation**

Add only the seams necessary to run the reconciled lifecycle in integration tests.

**Step 4: Run test to verify it passes**

Run: `pnpm --filter @blueprints/api test:integration`
Expected: PASS.

### Task 8: Final verification

**Files:**
- Modify as needed from prior tasks

**Step 1: Run focused unit coverage**

Run: `pnpm --filter @blueprints/api test -- order-execution-attempts.test.ts order-execution-reconciler.test.ts order-executor.test.ts polymarket-order-client.test.ts runtime.test.ts`
Expected: PASS.

**Step 2: Run full API unit suite**

Run: `pnpm --filter @blueprints/api test`
Expected: PASS.

**Step 3: Run API typecheck**

Run: `pnpm --filter @blueprints/api check-types`
Expected: PASS.

**Step 4: Run integration suite**

Run: `pnpm --filter @blueprints/api test:integration`
Expected: PASS.

**Step 5: Run web typecheck**

Run: `pnpm --filter @blueprints/web check-types`
Expected: PASS, or report unrelated pre-existing errors separately if they still exist.
