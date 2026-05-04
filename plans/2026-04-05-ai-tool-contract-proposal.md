# AI Tool Contract Proposal

Date: 2026-04-05

## Design Stance

The AI is the primary builder. The canvas is a visualization of what the AI produces. Design the tool contract so the AI can do its job in the fewest round-trips with the lowest hallucination surface, then let the frontend adapt.

---

## 1. Declarative vs Imperative: Use Both, But Default Declarative

### The core problem with imperative (current state)

The current contract asks the AI to execute a sequence of `add_node`, `connect_nodes`, `configure_node` calls. For a 5-node blueprint this is 10-15 tool calls. Each call depends on the `node_id` returned by the previous call. The AI must mentally track accumulating state across steps. `prepareStep` helps by refreshing the system prompt, but the AI still has to plan the sequence correctly and the round-trip latency compounds.

LLMs are good at producing complete JSON structures. They are bad at maintaining mutable state across 15 sequential mutations. The current contract fights the grain of the model.

### The proposed split

**`build_blueprint`** -- declarative, complete graph. Used for new blueprints and major rewrites. This is the default tool for "build me X."

**`patch_blueprint`** -- declarative patch. Used for targeted modifications to an existing graph. Not a diff -- a complete specification of what changed (nodes added/removed/modified, edges added/removed).

**No more `add_node`, `connect_nodes`, `configure_node` as separate tools.** These are implementation artifacts of the imperative model. They force the AI into a sequential workflow that does not match how LLMs think.

### Why not keep imperative for small changes?

Because the AI does not know in advance whether a change is "small." A user says "add a delay before the output node" -- that requires removing an edge, adding a node, adding two edges, and configuring the node. That is 5 tool calls in the imperative model. In the declarative model it is one `patch_blueprint` call with the full intent expressed at once.

The only case where imperative is genuinely easier is "change this one config value." But `patch_blueprint` handles that trivially with a single node modification and zero edge changes.

---

## 2. Tool Contract

### `search_markets`

Unchanged in purpose. Refined in output shape.

```typescript
// Input
{
  query: string        // Natural language search
  limit?: number       // 1-25, default 10
}

// Output
{
  results: Array<{
    market_ref: {
      event_slug: string
      market_id: string       // Polymarket's condition_id or equivalent stable ID
      outcome: "yes" | "no"   // Pre-resolved for the dominant outcome
    }
    question: string
    yes_price: number | null
    no_price: number | null
    volume: number
    // NO token IDs in search results. Token IDs are a resolution concern.
  }>
}
```

**Key change:** The AI never sees or handles token IDs. `market_ref` is the canonical reference. Token ID resolution happens at deploy/runtime, not at build time. This eliminates an entire class of hallucination (wrong token ID, stale token ID, token ID for wrong outcome).

**Key change:** `market_id` replaces `marketIndex`. Positional identity is gone. If Polymarket does not expose a stable sub-market ID, we derive one (hash of event_slug + question, or condition_id from the CLOB API). The AI never uses an array index to identify a market.

### `build_blueprint`

The AI's primary tool. Produces a complete `BlueprintSpec`.

```typescript
// Input
{
  name: string
  nodes: Array<{
    id: string              // AI assigns. Short, readable: "market-btc", "cmp-price", "out-buy"
    type: string            // Spec type: "market", "comparison", "output" (NOT flow types)
    config: Record<string, unknown>
  }>
  edges: Array<{
    source: string          // node id
    source_handle: string   // explicit, always required
    target: string          // node id
    target_handle: string   // explicit, always required
    kind: "trigger" | "value"
  }>
}

// Output
{
  status: "ok" | "invalid"
  blueprint_id: string
  validation?: {
    errors: Array<{ code: string, message: string, node_id?: string }>
  }
  // If status is "invalid", the AI gets errors inline and can fix + resubmit.
}
```

**Key decisions:**

1. **The AI assigns node IDs.** Not `marketNode-1712345678-a3x2`. The AI picks `"market-btc"` or `"m1"`. These are human-readable, which helps the AI reason about them in subsequent turns. The system assigns a UUID for persistence but the AI never needs to know it.

2. **Spec types, not flow types.** The AI says `"comparison"`, not `"comparisonNode"`. The `FLOW_TO_SPEC` / `SPEC_TO_FLOW` mapping is an internal frontend concern. The AI should not be burdened with it. One name per concept.

3. **Handles are always explicit.** No optional handles. The AI must specify `source_handle` and `target_handle` on every edge. This eliminates the ambiguity of "default handle" which varies by node type. The system prompt tells the AI what handles each node has. The AI uses them.

4. **Market config uses `market_ref`, not slugs + index + token IDs.** A market node's config is `{ market_ref: { event_slug: "...", market_id: "...", outcome: "yes" } }`. An output node's config is `{ market_ref: { ... }, action: { verb: "buy", amount: 10 } }`. No `token_id` field. No `marketIndex` field.

5. **Validation is inline in the response.** The AI does not need a separate `validate_blueprint` tool. Every `build_blueprint` and `patch_blueprint` call runs validation and returns errors. The AI fixes and resubmits if needed. This eliminates the "forgot to validate" failure mode and removes one tool from the prompt.

### `patch_blueprint`

For modifications to an existing blueprint.

```typescript
// Input
{
  add_nodes?: Array<{
    id: string
    type: string
    config: Record<string, unknown>
  }>
  remove_nodes?: string[]     // node IDs to remove (edges auto-removed)
  update_nodes?: Array<{
    id: string
    config: Record<string, unknown>  // full config replacement, not merge
  }>
  add_edges?: Array<{
    source: string
    source_handle: string
    target: string
    target_handle: string
    kind: "trigger" | "value"
  }>
  remove_edges?: Array<{
    source: string
    target: string
    source_handle?: string
    target_handle?: string
  }>
}

// Output: same shape as build_blueprint
{
  status: "ok" | "invalid"
  blueprint_id: string
  validation?: { errors: Array<{ code: string, message: string, node_id?: string }> }
}
```

**Key decision: `update_nodes` uses full config replacement, not merge.** Shallow merging nested config is an anti-pattern identified in the research doc. The AI sends the complete config for a node when modifying it. This is more tokens but eliminates partial-update bugs. The AI already has the current config in its context (from the blueprint state section of the system prompt), so producing the full replacement is trivial.

### `search_markets`

Kept as its own tool. Market discovery is a fundamentally different operation from graph construction.

### `auto_layout`

Kept. The AI should call this after `build_blueprint` or `patch_blueprint`. Takes no arguments -- it operates on the current blueprint. Returns nothing the AI needs to reason about.

### Tools removed

| Current tool | Disposition |
|---|---|
| `add_node` | Absorbed into `build_blueprint` / `patch_blueprint` |
| `connect_nodes` | Absorbed into `build_blueprint` / `patch_blueprint` |
| `configure_node` | Absorbed into `build_blueprint` / `patch_blueprint` |
| `delete_node` | Absorbed into `patch_blueprint.remove_nodes` |
| `validate_blueprint` | Absorbed into response of `build_blueprint` / `patch_blueprint` |
| `get_blueprint_state` | Replaced by system prompt injection (already mostly the case) |
| `rename_blueprint` | Fold into `patch_blueprint` as optional `name` field, or keep as trivial standalone |

**Net result: 9 tools down to 4** (`search_markets`, `build_blueprint`, `patch_blueprint`, `auto_layout`). Fewer tools means less prompt budget, less tool-choice confusion, and fewer round-trips.

---

## 3. System Prompt Structure

### Token budget problem

The current prompt describes 19 node types inline with their handles, config schemas, and usage patterns. This is roughly 2500-3000 tokens of static content that is sent on every request. As node types grow, this does not scale.

### Proposed structure

**Tier 1: Always in prompt (~800 tokens)**
- What Predicate is (1 sentence)
- How blueprints work (graph of nodes + edges, data flows left to right)
- The 3 tools and when to use each
- Edge kinds: trigger vs value (2 sentences)
- Market reference model (use `search_markets`, never fabricate, use `market_ref` from results)
- The 5 most common node types with handles and config: `market`, `comparison`, `output`, `constant`, `math`

**Tier 2: On-demand node catalog (~1500 tokens, injected only when needed)**
- Full handle/config docs for all 19 node types
- Injected into the system prompt only when: (a) the user asks about a node type not in tier 1, (b) the AI is building a blueprint that uses non-tier-1 nodes, (c) the conversation is in its first turn (cold start)
- Mechanism: the `prepareStep` hook already modifies the system prompt between steps. It can inject tier 2 when the AI's plan mentions advanced node types.

**Tier 3: Current blueprint state (dynamic, variable size)**
- Injected as today, but using the canonical `BlueprintSpec` format:
```
## Current blueprint
Nodes:
  market-btc: market { market_ref: { event_slug: "will-btc-hit-100k", market_id: "abc123", outcome: "yes" } }
  cmp-1: comparison { operator: ">", handle_defaults: { "input-b": 0.65 } }
  out-buy: output { market_ref: { ... }, action: { verb: "buy", amount: 10 } }
Edges:
  market-btc.price -> cmp-1.input-a (trigger)
  cmp-1.output -> out-buy.signal (trigger)
```
- This is the same `BlueprintSpec` the tools consume. One format everywhere.

**What is NOT in the prompt:**
- Canvas coordinates (x, y positions)
- Measured dimensions
- React Flow internal IDs
- Token IDs
- Cached display metadata (titles, images, questions)
- Editor state (viewport, selection, panel states)
- Flow type names (`marketNode` vs `market`)

### Prompt token estimate

| Section | Tokens |
|---|---|
| Tier 1 (always) | ~800 |
| Tier 2 (on-demand) | ~1500 |
| Tier 3 (blueprint state, 10 nodes) | ~400 |
| **Typical request** | **~1200-2700** |

vs. current: ~3000+ static every time. The tiered approach saves 30-50% on simple requests and stays flat as node types grow.

---

## 4. How the AI References Markets

### The hallucination problem

The current contract asks the AI to juggle: `marketSlug` (event-level), `marketIndex` (positional), `marketOutcome` ("yes"/"no"), `yesTokenId`, `noTokenId`. That is 5 fields the AI must keep coherent. Token IDs are 66-character hex strings that the AI must copy perfectly from search results. This is a hallucination magnet.

### The proposed model

The AI works with exactly one opaque reference object:

```typescript
type MarketRef = {
  event_slug: string       // from search_markets
  market_id: string        // from search_markets (stable, not positional)
  outcome: "yes" | "no"    // chosen by AI based on user intent
}
```

**`search_markets` returns `market_ref` objects.** The AI copies them verbatim into node configs. It never constructs a `market_ref` from scratch -- it always starts from a search result.

**Token IDs do not exist in the AI's world.** They are resolved at deploy time by the backend, which looks up `market_id` -> token IDs via the Polymarket API. If the lookup fails, that is a deploy-time error, not a build-time error.

**`market_id` is not `marketIndex`.** It is a stable identifier. If Polymarket exposes `condition_id` per sub-market, use that. If not, derive a stable hash. The mapping from `market_id` -> positional index is a resolution concern handled by `BlueprintResolution`.

### What this eliminates

- AI copying 66-char token IDs (hallucination risk)
- AI using wrong token ID for outcome (yes token on no outcome)
- Stale token IDs from cached search results
- Positional index drift between search and runtime
- Different market identity models between manual picker and AI

---

## 5. Validation and Error Feedback

### Current problem

Validation is a separate tool the AI must remember to call. If it forgets, the user gets a broken blueprint. If it calls it, that is an extra round-trip. The AI gets errors but then must figure out which of its 15 prior tool calls caused the problem.

### Proposed model

**Every mutating tool call validates and returns errors inline.**

```typescript
// build_blueprint response when invalid
{
  status: "invalid",
  blueprint_id: "draft-123",
  validation: {
    errors: [
      {
        code: "DISCONNECTED_NODE",
        message: "Node 'cmp-1' has no incoming edges on handle 'input-a'",
        node_id: "cmp-1"
      },
      {
        code: "MISSING_CONFIG",
        message: "Node 'out-buy' requires market_ref",
        node_id: "out-buy"
      }
    ]
  }
}
```

**The AI's expected behavior on validation errors:**
1. Read the errors.
2. Fix the spec.
3. Re-call `build_blueprint` or `patch_blueprint` with corrections.

This is a tight loop: submit -> validate -> fix -> resubmit. No separate validation step. No "forgot to validate." The blueprint is always validated.

**Validation categories:**

| Category | Example | When checked |
|---|---|---|
| Structural | Disconnected nodes, cycles, invalid handles | Every build/patch |
| Config | Missing required fields, invalid operator | Every build/patch |
| Market | `market_ref` not resolvable | At deploy time only (not build) |
| Runtime | Stateful node parity, execution semantics | At deploy time only |

Build-time validation catches structural and config errors. It does NOT validate that markets actually exist or that token IDs resolve -- those are deploy-time concerns. This separation means the AI can build blueprints referencing markets that temporarily resolve slowly without blocking the build flow.

---

## 6. What the AI NEVER Needs to Know About

These are explicitly excluded from the tool contract, system prompt, and `BlueprintSpec`:

| Concern | Why excluded |
|---|---|
| Canvas x/y coordinates | Layout is computed by `auto_layout`. The AI should not place nodes manually. |
| Measured dimensions | Pure UI concern. |
| React Flow internal edge/node IDs | The AI assigns its own readable IDs. React Flow UUIDs are an internal mapping. |
| Handle positions (top/bottom/left/right) | Visual rendering concern. |
| Token IDs | Resolved at deploy time from `market_ref`. |
| Cached market metadata (title, image, question) | Resolved separately in `BlueprintResolution`. |
| Editor state (viewport, selection, toolbar) | `BlueprintEditorState` layer. |
| Flow type names (`marketNode`) | AI uses spec types (`market`). Mapping is internal. |
| Node `data` blob structure | The AI works with `config`, not the frontend's `node.data` which mixes config + cache + UI state. |
| Runtime execution state | `BlueprintRun` layer. |
| Schema version numbers | Handled by persistence layer migration. |

---

## 7. Mapping to the 4-Layer Model

The research doc proposes `BlueprintSpec` / `BlueprintResolution` / `BlueprintEditorState` / `BlueprintRun`. Here is how the tool contract maps:

### `BlueprintSpec` (canonical, persisted)

This is exactly what `build_blueprint` produces and `patch_blueprint` modifies:

```typescript
type BlueprintSpec = {
  id: string
  name: string
  schema_version: number
  nodes: Array<{
    id: string            // AI-assigned, human-readable
    type: NodeType        // Spec type enum
    config: NodeConfig    // Type-specific, validated
  }>
  edges: Array<{
    source: string
    source_handle: string
    target: string
    target_handle: string
    kind: "trigger" | "value"
  }>
}
```

The AI reads and writes this format. The system prompt shows the current blueprint in this format. The tools accept and return this format. **One canonical shape, everywhere.**

### `BlueprintResolution` (derived, replaceable)

Created by the backend from `BlueprintSpec`:
- Resolves `market_ref` -> token IDs, titles, images, prices
- Resolves handle compatibility
- Computes execution order (topological sort)
- Produces the runtime definition

The AI never sees this layer. It is computed on demand.

### `BlueprintEditorState` (UI-only, optional)

- Node positions (after auto_layout computes them)
- Viewport
- Selection
- Panel states

Persisted separately. Never in the AI's context.

### `BlueprintRun` (execution, append-only)

- Run records
- Event logs
- Order intents

The AI never writes to this. Could read from it in future for "why did my blueprint do X?" queries.

---

## 8. Migration Path

### Phase 1: New tool contract behind feature flag

- Implement `build_blueprint` and `patch_blueprint` tools in the MCP server
- Keep old tools working
- New tools produce `BlueprintSpec` which is converted to the current format for the frontend
- System prompt switches based on flag

### Phase 2: Frontend consumes `BlueprintSpec`

- Frontend receives `BlueprintSpec` from the AI tools
- Frontend maps to React Flow nodes/edges internally
- `BlueprintResolution` is computed client-side or via API for display metadata

### Phase 3: Remove old tools

- Remove `add_node`, `connect_nodes`, `configure_node`, `delete_node`, `validate_blueprint`, `get_blueprint_state`
- Remove `FLOW_TO_SPEC` / `SPEC_TO_FLOW` from the AI surface (keep internally for frontend)
- Remove token IDs from the AI-visible search results

### Phase 4: Canonical persistence

- Persist `BlueprintSpec` as the source of truth in the database
- Derive everything else from it
- Add schema version and migration

---

## 9. Open Questions

1. **Should `patch_blueprint` config updates be full replacement or merge?** This doc argues full replacement. The counter-argument is token cost when the AI must echo back a large config unchanged. In practice, node configs are small (3-8 fields), so full replacement is cheap and eliminates partial-update bugs. If a node config grows large (unlikely given current types), reconsider.

2. **Should the AI assign node IDs or should the server?** This doc argues the AI assigns them for readability and self-reference. Risk: ID collisions across turns. Mitigation: the server validates uniqueness and returns errors on collision. The AI can use a simple scheme like `type-N` (e.g., `market-1`, `cmp-1`).

3. **Should `auto_layout` be implicit?** Could `build_blueprint` always auto-layout. Argument for: one less tool call. Argument against: the user might want to manually adjust layout before auto-layout runs, and `patch_blueprint` might not need re-layout. Recommendation: keep explicit but consider making it implicit for `build_blueprint` only.

4. **How does the AI handle multi-market blueprints?** User says "compare BTC and ETH prices." The AI needs two `search_markets` calls (or one broad search), then a `build_blueprint` with two market nodes. The declarative model handles this naturally -- the AI just includes both in the spec. The imperative model required careful sequencing.

5. **What is the stable `market_id`?** Polymarket's CLOB API exposes `condition_id` per market. Need to verify this is stable and unique per sub-market. If not, derive from `event_slug + question_hash`. This is a backend concern but the AI contract depends on it being stable.
