# Thin-Proxy Backend Follow-Up

Date: 2026-04-22

## Context

This is a deferred cleanup item, not a blocker for the current live-data work.

We discussed adopting more of a "thin-proxy backend" shape in the API:

- keep raw handlers thin
- validate input at the edge
- separate local failures from upstream failures cleanly
- make timeout / retry / give-up policy explicit
- push stream / transport logic into focused services rather than route-local branches

The current codebase is already reasonably structured, so this should be treated as a
selective quality pass on future work, not a broad rewrite.

## Recommendation

Do this opportunistically when touching a subsystem anyway.

Do not open a large repo-wide refactor just to make every handler more "proxy-like".

Estimated quality gain:

- current backend quality on this dimension: about 7/10
- after a focused pass on the right surfaces: about 8/10 to 8.5/10

## Best Targets

1. Market / crypto streaming paths
2. Other raw SSE endpoints with reconnect / heartbeat / give-up semantics
3. Upstream-facing Polymarket handlers where timeout and failure mapping need to stay truthful

## Concrete Checklist

When touching a backend transport surface, prefer this shape:

1. Parse and validate request inputs immediately.
2. Keep auth / tenancy checks explicit and early.
3. Move broker / upstream coordination into a dedicated service or helper.
4. Keep the handler itself as `parse -> authorize -> call service -> map response`.
5. Distinguish:
   - invalid input / auth / tenancy failures
   - local app / DB failures
   - upstream provider failures
6. Add explicit timeout / backoff / give-up behavior where the route owns transport.
7. Test the service behavior and the handler contract separately where practical.

## Non-Goal

This is not a request to simplify away Blueprints' real complexity. The app still has:

- multi-tenant auth
- persisted blueprints
- runtime orchestration
- execution and reconciliation flows

The goal is cleaner boundaries, not a smaller backend at any cost.
