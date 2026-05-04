# AI Chat vs Studio Safeguard Map

This maps where Blueprint Studio safeguards exist today, where AI chat diverges, and what was fixed in this pass.

## 1) Validation and config awareness

- **Studio safeguard**: UI validation uses shared runtime validator via `visualToRuntime` + `validateBlueprint`.
  - `apps/web/src/components/blueprint-studio/studio-validation.ts`
- **Chat divergence (before)**: system prompt state only contained node id/type/label + edges, without extracted node config or edge kind.
  - `apps/web/src/components/chat/blueprint-chat.tsx`
- **Impact**: assistant could not reliably reason about whether nodes were truly configured; prompt and validator context drifted.
- **Fix in this pass**:
  - Added extracted per-node config to serialized blueprint state.
  - Added edge `kind` (`trigger`/`value`) to serialized blueprint state.
  - File: `apps/web/src/components/chat/blueprint-chat.tsx`

## 2) Discovery ownership split

- **Studio intent**: Predicate MCP should own canvas edits; discovery should come from Polymarket MCP.
  - `apps/api/src/handlers/chat-mcp.ts`
- **Chat divergence (before)**: local search logic and envelope parsing differences led to inconsistent outcomes.
- **Impact**: assistant could report "no results" while underlying provider had candidates.
- **Fix in this pass**:
  - `search_markets` is now a Blueprint adapter over Polymarket MCP `search`.
  - Adapter now parses multiple MCP envelope shapes (`events`, `data.events`, `structuredContent`, `content[].text`).
  - File: `apps/api/src/handlers/chat-mcp.ts`

## 3) Tool error handling consistency

- **Studio safeguard**: server-side tool validation returns structured failure envelopes.
  - Predicate tools return `{ status: 'error' }`; MCP wrappers may return `{ ok: false }`.
- **Chat divergence (before)**: client mutation applier only skipped `status === 'error'`.
  - `apps/web/src/hooks/use-chat-tools.ts`
- **Impact**: failed calls in `ok:false` envelope form could still be applied client-side.
- **Fix in this pass**:
  - Mutation applier now skips both `status === 'error'` and `ok === false`.
  - File: `apps/web/src/hooks/use-chat-tools.ts`

## 4) Validation semantics mismatch (edge kind)

- **Studio safeguard**: edges can be `trigger` or `value`.
  - `apps/web/src/components/blueprint-studio/studio.tsx`
- **Chat divergence (before)**: `validate_blueprint` MCP tool hard-coded all incoming edges to `trigger`.
  - `packages/mcp/src/tools/validate-blueprint.ts`
- **Impact**: AI-side validation could disagree with real canvas semantics for value edges.
- **Fix in this pass**:
  - `validate_blueprint` now accepts optional `kind` and preserves it.
  - File: `packages/mcp/src/tools/validate-blueprint.ts`

## 5) Prompt/tool contract drift

- **Studio safeguard**: blueprint state in prompt is the practical source of truth for the assistant.
- **Chat divergence (before)**: prompt text still encouraged `get_blueprint_state` as if it fetched state directly.
  - `packages/mcp/src/tools/get-blueprint-state.ts`
  - `apps/api/src/handlers/chat-system-prompt.ts`
- **Impact**: creates false confidence that tool fetches richer state than prompt context.
- **Fix in this pass**:
  - Prompt now explicitly says current prompt state includes configs and edge kinds and should be used.
  - `get_blueprint_state` description updated to match reality.

## Remaining open gaps (not yet fixed)

1. **No hard server-side "ready" gate**
   - The assistant is instructed to validate before claiming readiness, but it is not programmatically enforced.
2. **`validate_blueprint` still depends on assistant-provided graph payload**
   - If the assistant sends stale/incomplete nodes/edges, result can still drift from canvas reality.
3. **`connect_nodes` lacks handle-level semantic validation**
   - Structural checks happen later, but edge-level guardrails are still permissive at mutation time.

## Suggested next hardening steps

1. Enforce post-tool-call validation gate server-side before final assistant summary.
2. Add a server-owned canonical graph snapshot endpoint and have `validate_blueprint` default to it.
3. Add handle compatibility validation to `connect_nodes` / `add_node.connect_from`.
