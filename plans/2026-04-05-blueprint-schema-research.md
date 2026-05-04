# Blueprint Schema Research

Date: 2026-04-05

## Purpose

This document consolidates the research, repo audit findings, and schema evaluation work done around Blueprint Studio, AI chat editing, runtime execution, and Polymarket market selection.

The core question was: **is the current schema a good way of representing this system, and how do mature workflow / graph / visual-programming systems usually model similar problems?**

Short answer: **no, not as a long-term canonical schema**.

The current model is usable as an evolutionary step, but it is too collapsed across editor state, canonical config, derived metadata, and runtime state. That collapse is the root cause behind many of the inconsistencies between Studio, AI chat, backtest, runtime, and market discovery.

## Executive Summary

The research and code audit point to four major conclusions:

1. Mature systems separate **canonical definition**, **derived metadata**, **editor/UI state**, and **runtime/execution state**.
2. Mature node/graph systems treat **ports/handles/pins as first-class identity**, not as loose labels or array positions.
3. Systems that support both control flow and data flow model them explicitly as different semantics.
4. Our current Blueprint model still mixes too many layers into `node.data`, uses fragile positional market identity, and does not give runtime, preview, and AI the same canonical graph view.

The biggest design problem is not one bad field. It is the absence of a **canonical domain model** shared by:

- Studio preview
- AI chat mutation application
- shared validation
- persistence
- backtest
- deployed runtime
- market search / market picker

## Research Scope

This research included official docs and architecture references from:

- n8n
- Node-RED
- React Flow
- Unreal Blueprints
- Godot GraphEdit / GraphNode
- Prefect
- Airflow
- Temporal
- LangGraph
- Dagster
- AWS Step Functions

The focus areas were:

- graph definition and serialization
- node config vs runtime state separation
- handle / pin / port modeling
- execution vs data edges
- migration/versioning patterns
- anti-patterns that are relevant to Blueprints

## What Mature Systems Tend To Do

### 1. Separate definition from execution

This is the strongest common pattern.

- Airflow separates `Dag` from `DagRun` and `TaskInstance`.
- Prefect separates flow/deployment from flow run/task run.
- Temporal separates workflow definition from workflow execution and event history.
- LangGraph separates graph definition from threads/checkpoints.
- n8n and Node-RED separate workflow/flow JSON from execution/runtime data.

The common rule is:

> The reusable design artifact is not the same thing as the mutable execution artifact.

### 2. Make ports / handles first-class

Visual/node systems consistently use explicit port identity.

- React Flow uses `sourceHandle` and `targetHandle`.
- Unreal Blueprints uses explicit pins with separate execution pins and data pins.
- Godot GraphEdit connects by port indices.
- Systems with multiple outputs or inputs do not rely on visual order alone.

The implication is that a graph edge should really be modeled as:

- source node id
- source port id
- target node id
- target port id
- edge semantic kind

### 3. Separate execution/control flow from value/data flow

Unreal Blueprints is the clearest reference here:

- execution pins define causality/order
- data pins define typed value dependencies
- pure nodes can be value-driven
- impure nodes are execution-driven

React Flow does not provide this distinction for you, but its docs explicitly note that many real flow systems separate triggering from data.

This maps directly to our `trigger` vs `value` edge problem.

### 4. Keep canonical config minimal and stable

The systems surveyed persist the smallest stable information required to reproduce behavior.

They do **not** generally use derived metadata as source-of-truth.

Examples of things that are usually treated as derived or replaceable rather than canonical:

- measured dimensions
- scheduler/serialized execution forms
- rankings and cache outputs
- display metadata
- compatibility expansions
- runtime-enriched values

### 5. Versioning and migrations are explicit

Mature systems do not hand-wave schema evolution.

- Step Functions has immutable versions and revision ids.
- Node-RED includes flow revision semantics.
- Airflow has a formal DAG serialization contract.
- Temporal uses patch markers for long-running compatibility.
- LangGraph uses checkpoints and state snapshots.

The common rule is:

> schema changes, runtime changes, and in-flight execution compatibility are explicit concerns, not incidental ones.

## External References

### Workflow / orchestration systems

- n8n workflow JSON and API: https://docs.n8n.io/embed/managing-workflows/
- n8n executions: https://docs.n8n.io/workflows/executions/
- Node-RED admin types: https://nodered.org/docs/api/admin/types
- Node-RED import/export: https://nodered.org/docs/user-guide/editor/workspace/import-export
- Node-RED flows API: https://nodered.org/docs/api/admin/methods/get/flows/
- Prefect flows: https://docs.prefect.io/v3/concepts/flows
- Prefect states: https://docs.prefect.io/v3/concepts/states
- Prefect deployments: https://docs.prefect.io/v3/concepts/deployments
- Airflow DAGs: https://airflow.apache.org/docs/apache-airflow/stable/core-concepts/dags.html
- Airflow Dag Runs: https://airflow.apache.org/docs/apache-airflow/stable/core-concepts/dag-run.html
- Airflow DAG serialization: https://airflow.apache.org/docs/apache-airflow/stable/administration-and-deployment/dag-serialization.html
- Temporal workflow definition: https://docs.temporal.io/workflow-definition
- Temporal workflow execution: https://docs.temporal.io/workflow-execution
- Temporal event history: https://docs.temporal.io/encyclopedia/event-history
- LangGraph graph API: https://docs.langchain.com/oss/python/langgraph/graph-api
- LangGraph persistence: https://docs.langchain.com/oss/python/langgraph/persistence
- Dagster graphs: https://docs.dagster.io/guides/build/ops/graphs
- Dagster asset versioning and caching: https://docs.dagster.io/guides/build/assets/asset-versioning-and-caching
- AWS Step Functions state machines: https://docs.aws.amazon.com/step-functions/latest/dg/concepts-statemachines.html
- AWS Step Functions versions: https://docs.aws.amazon.com/step-functions/latest/dg/concepts-state-machine-version.html

### Visual / node-editor systems

- React Flow handles: https://reactflow.dev/learn/customization/handles
- React Flow validation example: https://reactflow.dev/examples/interaction/validation
- React Flow computing flows: https://reactflow.dev/learn/advanced-use/computing-flows
- React Flow state management: https://reactflow.dev/learn/advanced-use/state-management
- React Flow save/restore: https://reactflow.dev/examples/interaction/save-and-restore
- Unreal Blueprints nodes: https://dev.epicgames.com/documentation/en-us/unreal-engine/nodes-in-unreal-engine
- Unreal Blueprints connecting nodes: https://dev.epicgames.com/documentation/en-us/unreal-engine/connecting-nodes-in-unreal-engine
- Unreal flow control: https://dev.epicgames.com/documentation/en-us/unreal-engine/flow-control-in-unreal-engine
- Unreal functions: https://dev.epicgames.com/documentation/en-us/unreal-engine/functions-in-unreal-engine
- Godot GraphEdit: https://docs.godotengine.org/en/stable/classes/class_graphedit.html
- Godot GraphNode: https://docs.godotengine.org/en/stable/classes/class_graphnode.html

## Evaluation Of Our Current State

### The current model is too collapsed

Right now the system effectively asks `node.data` to be all of the following at once:

- editor view model
- user-editable config
- AI patch target
- cached resolved metadata
- runtime identity
- sometimes transient toolbar/UI support state

That is the opposite of the pattern the mature systems above converge on.

### The current graph model is not canonical enough

We still have different graph interpretations in different layers:

- Studio preview
- shared validation
- prompt serialization
- persistence
- backtest
- deployed runtime

Recent work on this branch has improved that substantially, but it has not fully unified them.

### The market-selection model is especially fragile

The repo audit found multiple incompatible market models still in use.

Examples:

- manual market picker is still first-market-per-event and returns no `marketIndex`
- AI search is market-level and returns `marketIndex`, token ids, and config hints
- market node and output node interpret `marketIndex` differently in some paths
- signal node still uses a different model again
- shared `market` config schema still does not fully describe the real contract the app depends on

### Positional identity is still overused

Using `marketIndex` as durable identity is a weak design.

Compared systems overwhelmingly prefer stable ids/names/keys over positional identity.

This is one of the clearest mismatches between our current approach and mature-system patterns.

## Current-State Findings From Repo Audit

### What has improved on this branch

The branch has already addressed some earlier major issues:

- edge `kind` is now represented in more places
- prompt blueprint state now includes extracted node config and edge kinds
- shared blueprint validation now checks invalid handles, duplicate edges, and handle type compatibility
- chat-side handling of tool error states is better than it was
- Blueprint `search_markets` has been moved toward a thin adapter over `polymarket-mcp`

These are real improvements and reduce some of the earlier AI-vs-Studio drift.

### What still remains unresolved

The following areas still appear structurally unresolved:

#### 1. No canonical market identity contract

The strongest remaining issue.

Symptoms:

- market selection still depends on mixed sources of truth
- `marketIndex` is still positional and inconsistently interpreted
- token ids are still treated partly as derived and partly as canonical
- manual and AI market selection still do not use the same canonical search/result shape

#### 2. Runtime/backtest are not fully handle-aware

The editor can represent multi-handle semantics more richly than runtime/backtest actually consume.

That means the graph model is still stronger in the editor than in execution.

#### 3. Preview/runtime parity still breaks on stateful logic nodes

The Studio preview still does not model stateful evaluator nodes the same way runtime does.

So even when the graph structure is valid, the live UX can still misrepresent what execution will do.

#### 4. Graph mutation safety still relies too much on validate-later

Even with better shared validation, AI graph edits can still produce bad edges or malformed config that are only caught after application.

This is a weaker contract than mature systems typically use.

#### 5. There is still no fully canonical graph serializer

We still derive graph truth slightly differently in:

- prompt serialization
- save/persist logic
- runtime definition conversion
- preview simulation
- backtest input conversion

They are closer than before, but not yet one canonical representation.

## Specific Anti-Patterns Relevant To Blueprints

The research makes these anti-patterns especially relevant here:

### 1. Positional identity

Bad example in our domain:

- using array position (`marketIndex`) as the true market identity

Why it is dangerous:

- ordering can change
- filtered arrays can shift indices
- multiple code paths may derive the array differently

### 2. Derived/cache values treated as source-of-truth

Bad examples in our domain:

- cached token ids on node data
- display title/image/questions as canonical config

Why it is dangerous:

- external data changes
- component effects may recompute them differently
- AI/manual paths can write different field names or values

### 3. Shallow patching nested config

Bad example in our domain:

- raw shallow merge into `node.data`

Why it is dangerous:

- nested config coherence is not enforced
- derived fields can go stale
- partial patches can create impossible intermediate states

### 4. One mutable object representing multiple layers

Bad example in our domain:

- `node.data` being simultaneously config, cache, editor state, and AI mutation target

Why it is dangerous:

- hard to validate
- hard to migrate
- hard to reason about runtime correctness

## Research-Backed Schema Direction

The strongest direction suggested by the research is:

### 1. `BlueprintSpec`

This should be the canonical, durable, versioned blueprint definition.

It should contain:

- stable blueprint id
- schema version
- stable node ids
- stable edge ids
- canonical node config only
- explicit port/handle references on edges
- edge semantic kind

It should **not** contain:

- runtime state
- cached display metadata as source-of-truth
- ephemeral editor-only state

### 2. `BlueprintResolution`

This should contain resolved/derived metadata.

Examples:

- resolved market title/question/image
- yes/no token ids
- search ranking explanations
- source snapshot fingerprints
- compatibility expansions

This layer should be:

- reproducible
- replaceable
- keyed by canonical config or input fingerprint

### 3. `BlueprintEditorState`

This should contain optional UI/editor-specific state.

Examples:

- viewport
- selection
- expanded panels
- temporary toolbar drafts

This should never be required for execution.

### 4. `BlueprintRun`

This should be append-only runtime/execution state.

Examples:

- run id
- node run records
- event log
- checkpoints
- output snapshots
- runtime errors
- order intents / external action artifacts

## Research-Backed Market Model Direction

The strongest recommendation from both the external research and the repo audit is:

### Canonical market selection should be stable identity + outcome

Target shape:

```ts
type MarketSelection = {
  eventSlug: string
  marketId: string
  outcome: 'yes' | 'no'
}
```

Where `marketId` should be a stable sub-market identity if Polymarket exposes one (for example a condition-like id), rather than raw array position.

### Resolved metadata should be derived separately

```ts
type ResolvedMarketMetadata = {
  selection: MarketSelection
  title: string
  question: string
  image?: string
  yesTokenId: string
  noTokenId: string
}
```

### Node config should reference canonical selection, not cached token ids

Example direction:

```ts
type MarketNodeConfig = {
  selection: MarketSelection
}

type OutputNodeConfig = {
  selection: MarketSelection
  action: {
    verb: 'buy' | 'sell'
    amount: number
  }
}
```

Then `action.token_id` becomes a derived runtime/resolution concern unless there is a strong advanced-use-case for explicit override.

## Recommended Principles For Blueprints

1. Persist **identity and intent**, not lookup artifacts.
2. Treat ports/handles as first-class identity.
3. Treat `trigger` vs `value` as first-class semantics.
4. Do not use positional identity where stable identity is available.
5. Do not make `node.data` carry every layer of the system.
6. Keep preview, validation, runtime, backtest, and AI prompt state derived from the same canonical graph contract.
7. Add explicit schema/version migration semantics instead of incidental field drift.

## Recommended Next Steps

### Immediate architecture decisions

1. Choose the canonical graph contract.
2. Choose the canonical market-selection contract.
3. Decide which layer owns derived market metadata.
4. Decide whether output `token_id` is fully derived or user-overridable.

### Implementation priorities

1. Introduce a formal canonical schema for graph + market selection.
2. Add a compatibility layer that reads old blueprints into the new model.
3. Make manual picker and AI search return the same canonical market-selection shape.
4. Make runtime/backtest/preview consume the same handle-aware graph model.
5. Move derived token/title/image/question data into a resolution layer.

## Final Evaluation

The current schema was a reasonable prototype shape, but it is no longer a good fit for the product the branch is trying to become.

The research-backed assessment is:

- **Current schema quality as a canonical model:** weak
- **Current schema quality as an intermediate compatibility layer:** acceptable
- **Main risk if kept as-is:** ongoing drift between Studio, AI chat, runtime, and discovery paths
- **Main recommendation (initial):** formalize a canonical spec/resolution/run split and stop treating UI-enriched node data as the source of truth

## Independent Review Round

Three independent architecture reviews were run against this document and the current `ai-chat-agent` worktree. Their job was to challenge the recommendation, propose alternatives, and identify blind spots.

### Shared conclusions from the reviews

All three reviews agreed on the following:

1. The current system still has real drift across authoring, preview, runtime, backtest, and market discovery.
2. Market identity is the highest-risk unresolved domain problem.
3. Handle/port identity matters and cannot remain half-modeled.
4. The branch has already improved a lot, but the remaining problem is no longer just isolated bugs. It is architectural.

### Where the reviews challenged the original recommendation

The strongest pushback was against jumping directly to a persisted `BlueprintSpec` / `BlueprintResolution` / `BlueprintEditorState` / `BlueprintRun` split.

Why:

1. The repo already has an effective compile boundary today: `visualToRuntime(...)`.
2. `visual` is already the practical authored source of truth in most flows.
3. Introducing a new durable `BlueprintSpec` too early risks creating a third truth:
   - authored `visual`
   - new `spec`
   - old/compiled/runtime form

The reviews argued that the biggest immediate gap is not “we need a new perfect canonical artifact tomorrow,” but rather:

> we need one typed, versioned compilation pipeline that every surface actually uses.

### Blind spots identified by the independent reviews

#### 1. The original recommendation slightly overstated “no canonical graph serializer”

The current codebase already compiles `visual` into runtime for deploy, validation, and backtest via `visualToRuntime(...)`.

The bigger issue is that:

- chat prompt state
- preview simulation
- manual UI mutation flows
- some market flows

still bypass or diverge from that boundary.

#### 2. The product behaves closer to a reactive/event-driven graph than a pure scheduler

Some external comparisons were useful, but workflow schedulers like Airflow and Step Functions are not a perfect fit.

The reviews highlighted that Blueprints behaves more like a:

- stateful rules engine
- reactive graph
- streaming/event-driven automation system

That means:

- port semantics
- trigger/value semantics
- stateful node behavior
- preview/runtime parity

matter even more than in classic DAG schedulers.

#### 3. Deploy-time reproducibility needs to be first-class

The original document did not emphasize enough that a deployed blueprint should be bound to an immutable compiled revision or execution plan.

Without that, schema cleanup alone does not answer:

- what exact graph did this run execute?
- what exact market resolution did it use?
- how do we replay/audit old runs after schema changes?

#### 4. `BlueprintResolution` can become too broad too quickly

One review specifically called out that bundling rankings, token ids, display metadata, compatibility expansions, cache artifacts, and source fingerprints into one big “resolution” concept may become another semi-canonical blob.

The better approach is to keep this scope narrow at first.

#### 5. Handle identity/versioning is itself a migration problem

The original writeup did not sufficiently call out that if handles become canonical, handle renames become schema migrations.

That means any stronger handle/port model also needs:

- handle compatibility rules
- handle deprecation/migration strategy
- version-aware validation

### Alternative architecture options proposed by the reviews

The independent reviews converged on four realistic options.

#### Option A: Authored Graph + Compiled Plan

Keep one canonical authored graph, close to today’s `visual`, but cleaned up and normalized.

Then compile it into:

- executable runtime plan
- prompt/chat snapshot
- market resolution snapshot
- preview/backtest input model

Pros:

- lowest migration cost from current branch
- aligns with the fact that `visual` is already the effective authored source
- minimizes “third truth” risk

Cons:

- keeps the visual graph close to the domain model
- still needs disciplined stripping of cached/derived fields from node data

This was the most broadly recommended practical next step.

#### Option B: Strict Spec / Overlay Split

This is closest to the original document.

Persist:

- `BlueprintSpec` as execution-only canonical graph
- `BlueprintEditorState` separately
- `BlueprintResolution` separately
- `BlueprintRun` separately

Pros:

- cleanest long-term conceptual model
- strongest if Blueprints becomes a cross-product/API-first platform artifact

Cons:

- highest rewrite cost
- highest risk of transition drift if `visual` remains active too long
- likely to produce triple-truth during migration unless executed very aggressively

#### Option C: MarketRef-First Incremental Schema

Keep most of the graph model intact for now and solve the highest-risk domain split first.

Introduce a canonical market selection object immediately, while deferring a broader graph/schema refactor.

Pros:

- fastest path to fixing the biggest real domain inconsistency
- less disruptive

Cons:

- can become a half-finished architecture if broader graph cleanup never follows

#### Option D: Immutable Revisioned Blueprints

Make immutable revisioning first-class:

- mutable logical blueprint
- immutable blueprint revisions
- deploys and runs pin to a specific revision

Pros:

- strongest auditability and replay/reproducibility
- most direct answer to deployment/runtime compatibility problems

Cons:

- does not by itself solve market identity or config-vs-derived-state collapse

### Updated recommendation after the independent review round

The original recommendation should be refined.

The strongest next-step recommendation is now:

### Recommended path: Authored Graph + Compiled Plan, with market identity cleanup first

This means:

1. Treat the cleaned-up authored graph as the only mutable canonical artifact in the near term.
2. Introduce one formal compilation pipeline that produces:
   - runtime/execution plan
   - prompt/chat snapshot
   - preview/backtest-consumable graph view
   - narrow market resolution snapshot
3. Normalize market identity immediately so market selection is no longer split across slug/index/token/cache fields.
4. Add immutable revision pinning for deploy/runtime as early as possible.

Why this is the best current fit:

- it matches the branch’s actual center of gravity today
- it leverages existing `visualToRuntime(...)` rather than replacing it prematurely
- it reduces transition risk
- it still moves toward the same end-state principles: clearer layering, stronger identity, less drift

### What this changes from the original recommendation

Instead of immediately saying:

> canonical answer = persisted `BlueprintSpec` / `BlueprintResolution` / `BlueprintEditorState` / `BlueprintRun`

the revised answer is:

> canonical near-term answer = one normalized authored graph plus one typed compiled-plan pipeline, with market identity and revisioning cleaned up first

The longer-term four-way split may still be the right destination, but it should not be introduced as a new durable source of truth until the current `visual`-centric system has been collapsed down to one clear authoring contract.

## Related Docs In This Repo

- `docs/plans/2026-04-04-chat-vs-studio-safeguard-map.md`
- `docs/plans/2026-03-31-polymarket-reconciliation-architecture.md`
- `docs/plans/2026-03-31-execution-safety-hardening.md`
