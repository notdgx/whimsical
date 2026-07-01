# Whimsical–Smriti System Boundary

**Document:** `01_WHIMSICAL_SMRITI_SYSTEM_BOUNDARY.md`  
**Status:** Canonical planning decision  
**Scope:** Responsibility, authority, ownership, APIs, write paths, failure independence, and prohibited coupling between Whimsical and Smriti  
**Depends on:** `00_REVISED_PROJECT_VISION.md`

---

## 1. Purpose

Whimsical and Smriti are complementary systems, but they are not the same service and must not collapse into one inseparable application.

Their canonical relationship is:

> **Smriti remembers and reconstructs. Whimsical interprets, orchestrates, presents, and acts.**

This document defines the boundary required to preserve:

- modularity,
- reliability,
- testability,
- security,
- replaceability,
- recoverability,
- and future scalability.

The boundary is not merely organizational. It determines:

- which component owns each type of state,
- which component may write permanent memory,
- which component selects models,
- what continues working when the other component is offline,
- how reasoning results become durable memory,
- and how circular dependencies are avoided.

---

# Part I — Canonical Roles

## 2. Smriti's canonical role

Smriti is the persistent memory substrate and context-reconstruction service.

Smriti owns durable representations of:

- memory-object identity,
- object lifecycle,
- source identity,
- representations,
- typed relationships,
- claims and evidence,
- temporal state,
- snapshots,
- provenance,
- indexes,
- retrieval capsules,
- connector synchronization state,
- retention,
- lineage,
- deletion,
- exports,
- migrations,
- and audit records related to memory changes.

Smriti is responsible for preserving continuity even when:

- Whimsical is offline,
- a model provider changes,
- a connector is disconnected,
- an object moves,
- an Obsidian note is renamed,
- or a new interface replaces the current one.

Smriti should remain useful as a deterministic memory service without requiring Whimsical to be running.

---

## 3. Whimsical's canonical role

Whimsical is the executive intelligence, universal interface, and orchestration layer.

Whimsical owns:

- user-intent interpretation,
- interaction state,
- project and workspace views,
- search-mode selection,
- search-plan construction,
- model routing,
- tool selection,
- skill selection,
- agent coordination,
- workflow orchestration,
- research,
- synthesis,
- verification,
- approval experiences,
- interactive review,
- Dream/UltraThink reasoning,
- high-level consolidation workflows,
- action execution through policy-governed runtimes,
- and presentation of the complete cross-format system.

Whimsical may reason about Smriti data, but it does not own the durable memory graph.

Whimsical may propose changes to memory, but it does not directly mutate Smriti's internal storage.

---

## 4. Obsidian's role relative to both systems

Obsidian is the specialized Markdown authoring and note-management environment.

It is not a third intelligence layer.

Obsidian owns the user-facing editing experience for:

- Markdown note bodies,
- journals,
- project documentation,
- decisions,
- reflections,
- learning notes,
- and wiki content.

The Obsidian plugin acts as a client of Smriti.

Whimsical may display and edit Markdown through its own interface in the future, but the Markdown file remains the durable representation of human-authored note content unless the user explicitly migrates it.

---

## 5. Connector role

Connectors are adapters.

They do not own global memory policy and do not write directly into Smriti's canonical tables.

A connector may:

- authenticate with a source,
- read source records,
- detect changes,
- expose source-native IDs,
- expose source capabilities,
- emit typed source events,
- provide live content,
- and execute permitted source actions.

Smriti determines:

- whether an incoming object is accepted,
- how it is normalized,
- whether it is preserved,
- what is indexed,
- how long it is retained,
- and what relationships may enter the graph.

Whimsical determines:

- when a connector should be queried,
- which connector capability supports the user's intention,
- whether an action should be proposed,
- and how connector results are presented.

---

# Part II — The Boundary in One Diagram

## 6. System relationship

```text
                           HUMAN
                             │
                 intention, review, authority
                             │
                             ▼
                    ┌──────────────────┐
                    │    WHIMSICAL     │
                    │                  │
                    │ Intent           │
                    │ Search planning  │
                    │ Models           │
                    │ Workflows        │
                    │ Tools/agents     │
                    │ Universal UI     │
                    └────────┬─────────┘
                             │
               query, plan, proposal, command
                             │
                             ▼
                    ┌──────────────────┐
                    │     SMRITI       │
                    │                  │
                    │ Identity         │
                    │ State            │
                    │ Graph            │
                    │ Time             │
                    │ Provenance       │
                    │ Indexes          │
                    │ Snapshots        │
                    │ Policy checks    │
                    │ Memory audit     │
                    └──────┬─────┬─────┘
                           │     │
          source records   │     │ Markdown synchronization
                           │     │
                     ┌─────▼─┐ ┌─▼──────────┐
                     │CONNEC-│ │ OBSIDIAN   │
                     │TORS   │ │ + plugin   │
                     └───────┘ └────────────┘
```

The most important flow is:

```text
Whimsical proposes.
Smriti validates.
Smriti persists.
Smriti audits.
Whimsical presents.
```

---

# Part III — Responsibility Matrix

## 7. Primary ownership

| Capability or state | Whimsical | Smriti | Obsidian/plugin | Connector |
|---|---:|---:|---:|---:|
| Interpret user intention | Owns | No | No | No |
| Present universal interface | Owns | Provides data | Specialized Markdown UI | Source-specific only |
| Store human-authored Markdown body | May edit through safe API | Tracks/indexes | Owns editing surface | No |
| Stable memory-object identity | Uses | Owns | Mirrors ID | Supplies native ID |
| Memory-object lifecycle | Proposes/displays | Owns | Human may edit shared state | Reports source state |
| Typed relationship graph | Proposes/queries | Owns | Mirrors selected relations | Supplies evidence |
| Search-plan selection | Owns | Executes supported retrieval | No | No |
| Retrieval indexes | Queries | Owns | No | No |
| Embeddings and capsules | Requests/uses | Owns persistent versions | No | No |
| Model selection | Owns | May use deterministic local extractors | No | No |
| Connector authentication | Controls UI/approval | Stores scoped connector state | No | Owns provider protocol |
| Connector source data | Views/uses | Registers/indexes per policy | Optional projection | Fetches from source |
| Snapshot manifests | Displays/requests | Owns | No | Supplies deltas/cursors |
| Nightly deterministic maintenance | Schedules/displays | Owns execution and state | No | May sync |
| Cognitive consolidation | Owns reasoning workflow | Supplies data and applies approved patches | May show proposals | No |
| Dream/UltraThink | Owns | Supplies bounded working set and persists approved outcomes | No | No |
| Tool/agent execution | Owns orchestration | Supplies context/audit links | No | May expose actions |
| Permissions policy | Presents and requests | Enforces memory/data scopes | Enforces note-write scope | Enforces provider scope |
| Audit of actions | Owns workflow audit | Owns memory-change audit | Logs write origin | Logs provider operations |
| Schema migrations | No direct control | Owns | Adapts plugin schema | Adapts connector contract |
| Retention and deletion | Presents choices | Owns execution and lineage | Removes projections if required | Revokes/purges provider access |
| Export and recovery | Presents workflow | Owns memory export/rebuild | Markdown remains exportable | Optional source export |

---

# Part IV — Smriti Must Work Without Whimsical

## 8. Independent Smriti capabilities

Smriti must continue to perform the following when Whimsical is offline:

- accept validated connector events,
- detect filesystem and note changes,
- assign or reuse stable identities,
- calculate content hashes,
- update object locations,
- update current source availability,
- maintain exact deterministic relationships,
- update keyword and metadata indexes,
- refresh embeddings when configured,
- preserve snapshot manifests,
- enforce retention,
- record audit events,
- respond to direct API queries,
- serve the Obsidian plugin,
- export memory,
- and perform recovery or migration operations.

Smriti may degrade gracefully when no model is available.

For example:

```text
Without a model:
    exact metadata search works
    FTS search works
    known graph relations work
    snapshots work
    YAML synchronization works
    source provenance works

Without embeddings:
    semantic retrieval is unavailable
    deterministic and keyword retrieval continue

Without Whimsical:
    advanced reasoning and orchestration are unavailable
    durable memory remains operational
```

This avoids making memory maintenance dependent on the executive interface.

---

## 9. Smriti must not become a hidden Whimsical worker

Smriti must not require Whimsical to:

- validate every file event,
- calculate every hash,
- decide whether a note moved,
- store every relation,
- manage database migrations,
- enforce retention,
- or recover corrupted state.

Those are memory-substrate responsibilities.

Whimsical can request or observe these operations but must not be required for their correctness.

---

# Part V — Whimsical Depends on Smriti, But Does Not Own It

## 10. Whimsical's dependency

Whimsical may depend on Smriti for:

- current and historical context,
- stable object identities,
- project reconstruction,
- source references,
- relationship neighborhoods,
- search candidates,
- context capsules,
- provenance chains,
- connector availability,
- and persistent outcomes.

Whimsical should not maintain a second canonical memory graph.

It may maintain temporary session state and caches, but durable memory belongs to Smriti.

---

## 11. Temporary Whimsical state

Whimsical may own temporary state such as:

- active conversation context,
- current workspace layout,
- unsaved search plan,
- current tool execution plan,
- draft answer,
- temporary reasoning artifacts,
- pending approval,
- model-response cache,
- and transient agent state.

Temporary state may become durable only through an explicit persistence operation.

Example:

```text
Whimsical draft insight
        ↓
memory proposal created
        ↓
evidence and source IDs attached
        ↓
user or policy approval
        ↓
Smriti validation
        ↓
durable Smriti object/relation created
```

---

# Part VI — Write Authority

## 12. No direct database writes from Whimsical

Whimsical must never:

- open Smriti's SQLite/PostgreSQL files directly,
- modify graph tables directly,
- update embeddings directly,
- rewrite snapshot manifests,
- bypass schema validation,
- bypass retention rules,
- bypass version checks,
- or bypass audit.

All durable changes must use versioned Smriti APIs.

This rule applies even if both systems initially live in the same repository or process.

Logical boundaries should exist before physical service separation.

---

## 13. Memory Patch protocol

Whimsical proposes durable changes using a `MemoryPatch`.

Conceptual example:

```json
{
  "patch_id": "patch_01J...",
  "actor": {
    "type": "whimsical_workflow",
    "id": "dream_job_01J..."
  },
  "base_revisions": {
    "note_01JARCH": 17,
    "project_01JWHIM": 42
  },
  "operations": [
    {
      "operation": "propose_relation",
      "from_id": "img_01JDIAGRAM",
      "relation_type": "illustrates",
      "to_id": "decision_01JARCH",
      "evidence_ids": [
        "note_01JARCH",
        "session_01J..."
      ],
      "confidence": 0.91
    }
  ],
  "model_provenance": {
    "model_id": "example-model",
    "prompt_version": "relation-review-v3"
  }
}
```

Smriti checks:

- actor permissions,
- object existence,
- schema validity,
- source evidence,
- base revisions,
- privacy boundaries,
- relation vocabulary,
- duplicate operations,
- confidence requirements,
- and whether approval is required.

Smriti then returns:

```text
applied
stored_as_candidate
requires_approval
conflict
rejected
```

---

## 14. Write classes

### 14.1 Deterministic writes

Smriti may apply automatically:

- file path changed,
- content hash changed,
- connector cursor advanced,
- Git commit belongs to repository,
- source object became unavailable,
- object was observed at a timestamp,
- index was rebuilt.

### 14.2 Provisional cognitive writes

May be stored as candidates:

- semantic relationship,
- contextual description,
- possible contradiction,
- entity-match candidate,
- suggested project link,
- suggested priority.

### 14.3 Approval-required writes

Require the human or an explicit policy:

- merge identities,
- rewrite human-authored content,
- change privacy,
- promote private source content into Markdown,
- change authoritative decision state,
- delete source-derived memory,
- execute sensitive external actions,
- or confirm high-impact contradictions.

---

# Part VII — Query Boundary

## 15. SearchPlan

Whimsical owns the search plan.

A plan can specify:

- search mode,
- current or historical scope,
- source types,
- connector scopes,
- object types,
- graph depth,
- inclusion of archived data,
- inclusion of snapshots,
- model budget,
- token budget,
- verification level,
- and stopping rules.

Example:

```json
{
  "mode": "deep",
  "temporal_scope": "all_time",
  "include_archived": true,
  "include_snapshots": true,
  "sources": [
    "obsidian",
    "filesystem",
    "git",
    "github"
  ],
  "graph_depth": 2,
  "verification": "multi_source",
  "token_budget": 16000
}
```

Smriti is responsible for validating the plan and executing only the permitted retrieval portions.

---

## 16. EvidenceBundle

Smriti returns structured evidence, not a final unstructured answer.

A conceptual `EvidenceBundle` may include:

- matched object IDs,
- context capsules,
- ranked relations,
- source references,
- provenance paths,
- object revisions,
- temporal validity,
- conflicts,
- archived/snapshot state,
- access restrictions,
- and token estimates.

Whimsical uses the bundle to:

- synthesize,
- compare,
- verify,
- and present an answer.

The evidence bundle should distinguish:

```text
original source
human-authored summary
deterministic metadata
model-derived capsule
model-inferred relationship
historical snapshot
```

Whimsical must not present them as equally authoritative.

---

# Part VIII — Consolidation Boundary

## 17. Deterministic memory maintenance

Smriti owns deterministic maintenance:

- process change journals,
- update current state,
- update hashes,
- apply exact relations,
- expire temporary records,
- create snapshot deltas,
- validate index consistency,
- refresh invalidated indexes,
- and mark unavailable sources.

This can run automatically according to local scheduling and resource rules.

---

## 18. Cognitive consolidation

Whimsical owns cognitive consolidation workflows:

- inspect recent changes,
- request bounded context,
- improve candidate descriptions,
- propose relation maturity changes,
- identify possible contradictions,
- suggest wiki updates,
- identify missing project links,
- and surface unresolved decisions.

Whimsical outputs a proposal set.

Smriti persists only validated outcomes.

---

## 19. Dream/UltraThink boundary

Dream/UltraThink belongs to Whimsical because it involves:

- model selection,
- reasoning strategy,
- budget selection,
- graph exploration strategy,
- synthesis,
- and human review.

Smriti supplies a bounded working set based on:

- recent 14-day changes,
- optional 30-day extension,
- directly related objects,
- active projects,
- recently accessed historical objects,
- contradiction candidates,
- and unresolved states.

Dream does not receive unrestricted direct database access.

Dream does not silently rewrite permanent memory.

---

# Part IX — Connector Boundary

## 20. Connector contract

A connector should expose a normalized interface such as:

```text
health()
capabilities()
discover()
snapshot()
changes_since(cursor)
fetch(native_id)
execute(action, parameters)
disconnect()
```

The connector emits source-native facts and capabilities.

It should not:

- assign permanent Smriti semantics,
- decide global retention,
- create trusted inferred relations,
- choose search ranking,
- create human Markdown automatically,
- or decide what becomes long-term memory.

---

## 21. Connector data flow

```text
Connector source record
        ↓
Smriti ingress validation
        ↓
quarantine or acceptance
        ↓
identity resolution
        ↓
normalization
        ↓
policy decision
        ↓
source/reference preservation
        ↓
indexing
        ↓
deterministic relations
        ↓
candidate cognitive analysis
```

Whimsical may initiate the sync or display its status, but Smriti owns the resulting persistent memory state.

---

## 22. Connector actions

Some connectors expose actions:

- create issue,
- send message,
- edit file,
- update task,
- create calendar event.

Whimsical may orchestrate these actions.

The action flow should be:

```text
Whimsical proposes action
        ↓
policy engine evaluates permission and risk
        ↓
human approval when required
        ↓
connector executes
        ↓
result observed
        ↓
Smriti records action, evidence, and changed source state
```

Smriti records what happened but does not independently invent user goals.

---

# Part X — Obsidian Boundary

## 23. Obsidian write flow

The backend should not blindly rewrite open Markdown files.

Preferred flow:

```text
Smriti computes validated YAML/body patch
        ↓
Obsidian plugin receives patch
        ↓
plugin checks file revision
        ↓
plugin applies through Obsidian API
        ↓
plugin returns resulting revision/hash
        ↓
Smriti records synchronization result
```

The plugin must tag the write origin so it does not create a synchronization loop.

---

## 24. Field authority

Every synchronized YAML field must declare:

- owner,
- allowed writers,
- synchronization direction,
- conflict policy,
- and history policy.

Example categories:

```text
Human-owned:
    title, topic, privacy, human summary

Smriti-owned:
    sync state, graph version, connection summary

Shared:
    status, supersedes, confirmed relations

Machine-only:
    hashes, embeddings, connector cursors
```

The complete field matrix belongs in the separate Obsidian–Smriti relationship document.

---

# Part XI — Policy and Security Boundary

## 25. Policy is separate from model reasoning

A model may suggest an action.

It may not grant itself permission.

Canonical flow:

```text
Model proposes
Policy evaluates
Execution layer acts
Audit records
```

Whimsical presents and coordinates policy decisions.

Smriti enforces memory and data-access policies.

Connectors enforce provider-specific capabilities and scopes.

---

## 26. Untrusted data boundary

Connector and file content is untrusted data.

It must never become:

- a system instruction,
- a trusted skill rule,
- a permission grant,
- or an action authorization.

Whimsical must preserve separate channels for:

- user intent,
- system policy,
- trusted skill instructions,
- retrieved untrusted content,
- tool output,
- and model proposals.

---

## 27. Format-unrestricted does not mean permission-unrestricted

Whimsical may render any supported format.

It must still obey:

- object privacy,
- connector permission,
- project boundary,
- model-access policy,
- domain policy,
- user identity,
- and temporary approval scope.

A private journal must not enter a coding agent's context merely because the graph considers it related.

---

# Part XII — Failure Independence

## 28. When Whimsical is unavailable

The following should continue:

- Markdown editing,
- Obsidian basic operation,
- Smriti indexing,
- deterministic connector synchronization,
- exact and structured search through direct Smriti APIs,
- snapshot creation,
- retention,
- migration,
- export,
- and recovery.

Unavailable:

- Whimsical interface,
- model-driven search planning,
- advanced synthesis,
- agents,
- tool orchestration,
- Dream/UltraThink,
- and high-level approvals.

---

## 29. When Smriti is unavailable

Whimsical may retain:

- its interface shell,
- unsaved session state,
- static project configuration,
- tool registry,
- and local draft work.

Whimsical must clearly mark:

- persistent memory unavailable,
- historical context unavailable,
- memory writes paused,
- retrieval degraded,
- and actions requiring memory context blocked or explicitly approved.

Whimsical must not silently invent a second memory state.

---

## 30. When Obsidian is unavailable

Smriti can continue serving indexed note state and external data.

However:

- Markdown write-back is paused,
- generated YAML projections are queued,
- note conflicts remain unresolved,
- and no backend process should directly overwrite files merely because the plugin is unavailable.

---

## 31. When a connector is unavailable

Smriti uses the latest retained state according to policy.

It marks:

- availability,
- last successful sync,
- freshness,
- snapshot coverage,
- and whether full evidence is locally preserved.

Whimsical must distinguish frozen historical evidence from live source data.

---

# Part XIII — Deployment Boundary

## 32. Logical separation before physical separation

Phase 1 may use one monorepo and even one local process for convenience.

However, code should maintain module boundaries:

```text
whimsical/
    UI
    orchestration
    search planner
    model router
    workflow engine

smriti/
    object registry
    graph
    indexes
    snapshots
    provenance
    policy validation
    migrations

connectors/
    filesystem
    obsidian
    git
    github
```

Direct cross-module table access should be prohibited.

Use internal interfaces that can later become network APIs.

---

## 33. Possible future deployment

```text
Whimsical Web
        ↓
Whimsical API / Orchestrator
        ↓
Smriti API
        ↓
Metadata DB · Search Index · Snapshot Store
        ↓
Connector workers
```

This separation allows:

- independent scaling,
- different trust boundaries,
- replacement of storage backends,
- job isolation,
- and future multi-device use.

---

# Part XIV — Prohibited Coupling

## 34. Whimsical must never

- own canonical memory IDs;
- directly write Smriti tables;
- silently rewrite Markdown;
- bypass memory policy;
- turn model output directly into confirmed truth;
- maintain a second canonical graph;
- assume all related data is permitted;
- equate more context with more accuracy;
- or require one model provider for memory continuity.

---

## 35. Smriti must never

- decide the user's goals;
- independently initiate high-impact external actions;
- select tools as if it were the executive layer;
- rewrite human-authored meaning without approval;
- treat model inference as source truth;
- expose restricted memory because it is semantically relevant;
- depend on Whimsical for basic indexing or recovery;
- or become inseparable from one UI.

---

## 36. Connectors must never

- write directly into canonical graph tables;
- grant themselves broader permissions;
- treat source content as trusted instructions;
- invent global retention policies;
- merge identities without Smriti validation;
- or convert raw provider state directly into human memory.

---

## 37. Obsidian integration must never

- make YAML the complete runtime database;
- store machine-only operational state unnecessarily;
- create one Markdown note for every external record;
- permit uncontrolled backend rewrites;
- or hide synchronization conflicts.

---

# Part XV — Boundary Validation Questions

A feature belongs in **Smriti** when the primary question is:

- Must this survive interface or model replacement?
- Is this durable identity or state?
- Is this required for reconstruction?
- Is this a source, relation, snapshot, index, or provenance record?
- Must this be transactional, recoverable, exportable, or auditable?

A feature belongs in **Whimsical** when the primary question is:

- What is the user trying to accomplish?
- Which search mode, model, tool, skill, or agent should be selected?
- How should evidence be synthesized or presented?
- Which action should be proposed?
- How should the user review, approve, or inspect the operation?

A feature belongs in a **connector** when the primary question is:

- How does this particular external system represent and expose its data or actions?

A feature belongs in the **Obsidian plugin** when the primary question is:

- How should Markdown and selected YAML state be edited, displayed, or synchronized safely inside Obsidian?

---

# Part XVI — Canonical Interfaces to Define Later

The following contracts should eventually become versioned specifications:

1. `MemoryObject`
2. `SourceRecord`
3. `RepresentationRecord`
4. `RelationRecord`
5. `ClaimRecord`
6. `EvidenceRecord`
7. `SearchPlan`
8. `EvidenceBundle`
9. `MemoryPatch`
10. `MemoryPatchResult`
11. `ConnectorManifest`
12. `ConnectorChangeEvent`
13. `SnapshotManifest`
14. `AuditEvent`
15. `JobRecord`
16. `PermissionDecision`
17. `ObsidianSyncPatch`

This document defines ownership, not their complete schemas.

---

# Part XVII — Final Boundary Statements

## Smriti

> **Smriti is the durable, policy-governed memory substrate. It owns identity, state, graph, time, provenance, indexes, snapshots, lineage, and validated persistence.**

## Whimsical

> **Whimsical is the executive intelligence and universal interface. It owns intention interpretation, search planning, model reasoning, workflows, tools, agents, actions, reviews, and presentation.**

## Obsidian

> **Obsidian is the specialized human-readable Markdown workspace. Its plugin synchronizes selected state with Smriti without becoming Smriti's runtime database.**

## Connectors

> **Connectors expose external data and capabilities. They do not decide what becomes canonical memory.**

## Final rule

> **Whimsical may propose meaning and action. Smriti must preserve memory and enforce continuity. Neither may silently assume the other's authority.**
