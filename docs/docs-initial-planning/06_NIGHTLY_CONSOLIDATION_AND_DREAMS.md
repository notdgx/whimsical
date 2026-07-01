# Nightly Consolidation and Dreams

**Document:** `06_NIGHTLY_CONSOLIDATION_AND_DREAMS.md`  
**Status:** Canonical planning decision  
**Scope:** Deterministic maintenance, cognitive consolidation, Dream/UltraThink, bounded working sets, proposals, scheduling, budgets, approvals, lineage, failure recovery, and safe memory improvement  
**Depends on:**  
- `00_REVISED_PROJECT_VISION.md`  
- `01_WHIMSICAL_SMRITI_SYSTEM_BOUNDARY.md`  
- `02_OBSIDIAN_SMRITI_RELATIONSHIP.md`  
- `03_METADATA_AND_MEMORY_OBJECT_MODEL.md`  
- `04_CONNECTOR_DATA_AND_SNAPSHOT_VISION.md`  
- `05_SEARCH_MODES_AND_CONTEXT_DEPTH.md`

---

## 1. Purpose

Smriti should become more useful over time, but it must not improve itself through uncontrolled rewriting.

The system needs two separate kinds of background work:

1. **deterministic consolidation**
2. **cognitive consolidation**

These are not the same process.

Deterministic consolidation maintains the correctness and efficiency of memory.

Cognitive consolidation uses models to inspect bounded recent context and propose better relationships, descriptions, summaries, contradictions, or wiki updates.

The canonical rule is:

> **Deterministic maintenance may update trusted machine state automatically. Cognitive reasoning produces proposals that remain attributable, reviewable, and reversible.**

Dream/UltraThink is a specialized form of bounded cognitive consolidation.

It is not:

- a complete graph scan,
- an unrestricted self-modification process,
- a nightly rewrite of the user’s memory,
- or a substitute for source evidence.

---

# Part I — Two Consolidation Layers

## 2. Deterministic consolidation

Deterministic consolidation belongs to Smriti.

It operates on:

- source events,
- object revisions,
- hashes,
- connector state,
- exact relationships,
- index state,
- snapshots,
- retention,
- and migration state.

It should remain functional without Whimsical or a reasoning model.

Typical deterministic tasks include:

- processing file-change journals,
- registering new objects,
- updating source paths,
- calculating hashes,
- detecting exact duplicates,
- updating connector cursors,
- applying source-native relations,
- refreshing invalidated indexes,
- expiring temporary records,
- creating snapshot deltas,
- updating availability,
- marking stale derived artifacts,
- enforcing retention,
- and checking consistency.

---

## 3. Cognitive consolidation

Cognitive consolidation belongs to Whimsical as a reasoning workflow.

It may inspect a bounded working set and propose:

- improved contextual descriptions,
- relation candidates,
- relation maturity changes,
- possible contradictions,
- project-link suggestions,
- unresolved-decision summaries,
- wiki refreshes,
- missing bridge objects,
- and important review items.

Cognitive consolidation does not directly write canonical memory.

Its output is a structured proposal bundle submitted to Smriti.

---

## 4. Dream / UltraThink

Dream/UltraThink is the deeper cognitive mode.

It is intended for:

- connecting recent work,
- identifying patterns,
- discovering missing relationships,
- comparing current and historical understanding,
- surfacing contradictions,
- and suggesting higher-level synthesis.

Dream should be:

- bounded,
- evidence-linked,
- budgeted,
- interruptible,
- checkpointed,
- and proposal-based.

It should not read the complete memory graph by default.

---

# Part II — Canonical System Boundary

## 5. Smriti responsibilities

Smriti owns:

- deterministic change processing,
- object and source revisions,
- exact relation updates,
- snapshot creation,
- retention,
- index maintenance,
- stale-state detection,
- job persistence,
- patch validation,
- transaction application,
- and memory-change audit.

Smriti may also run narrow deterministic extractors.

Examples:

- MIME detection,
- file parsing,
- Git parent relationships,
- OCR job dispatch,
- transcript segmentation,
- and schema validation.

---

## 6. Whimsical responsibilities

Whimsical owns:

- deciding whether cognitive consolidation should run,
- selecting the consolidation profile,
- choosing models,
- constructing the working set,
- setting budgets,
- generating hypotheses,
- comparing evidence,
- presenting proposals,
- requesting approval,
- and explaining why a change was suggested.

---

## 7. Update path

```text
Recent changes and unresolved states
        ↓
Smriti builds bounded candidate set
        ↓
Whimsical chooses cognitive workflow
        ↓
Model generates structured proposals
        ↓
Smriti validates proposal schema, evidence, permissions, and revisions
        ↓
Safe deterministic changes may be applied
        ↓
Cognitive changes become provisional or approval-required
        ↓
Every accepted change is audited
```

Whimsical must never bypass the `MemoryPatch` path.

---

# Part III — Deterministic Consolidation Pipeline

## 8. Change journal processing

Smriti should process changes incrementally.

Possible change events:

```text
object_created
object_updated
object_moved
object_deleted
source_connected
source_disconnected
connector_delta
relation_confirmed
relation_removed
privacy_changed
schema_migrated
```

Each event should include:

- event ID,
- affected object IDs,
- source revision,
- recorded time,
- origin,
- and processing state.

---

## 9. Identity and deduplication maintenance

Deterministic maintenance may:

- reuse an existing object ID after a move,
- preserve legacy IDs,
- match source-native records,
- detect exact content duplicates,
- and prevent duplicate source registration.

It must not automatically merge uncertain people, organizations, projects, or semantically similar objects.

Uncertain merges become proposals.

---

## 10. Index maintenance

Smriti should:

- update full-text indexes when text changes,
- update metadata indexes when structured fields change,
- invalidate embeddings when source content changes,
- regenerate only affected capsules,
- and remove stale search entries after deletion or policy changes.

The whole index should not be rebuilt for every change.

---

## 11. Exact relation maintenance

Deterministic relations may be applied automatically.

Examples:

```text
commit belongs_to repository
reply replies_to message
file located_in repository
note links_to note
snapshot version_of source object
```

Each relation still requires:

- source,
- timestamp,
- schema version,
- and evidence reference.

---

## 12. Snapshot maintenance

Deterministic consolidation may create:

- source metadata deltas,
- connector cursor checkpoints,
- path-history updates,
- content-addressed snapshots,
- relation deltas,
- and periodic checkpoints.

Unchanged content should reuse previous blobs.

---

## 13. Retention maintenance

Retention jobs may:

- expire raw log events,
- preserve incident summaries,
- compact message windows,
- remove obsolete caches,
- rotate snapshots,
- and mark dependent derived objects stale.

Deletion must follow lineage.

---

## 14. Consistency checks

Smriti should periodically check:

- objects without sources,
- broken source locators,
- missing representations,
- invalid relation endpoints,
- stale capsules,
- orphaned embeddings,
- incomplete deletions,
- snapshot-chain integrity,
- and schema-version mismatches.

These checks should produce explicit repair jobs or review items.

---

# Part IV — Cognitive Consolidation Pipeline

## 15. Candidate generation

The cognitive workflow should start from bounded candidates, not the whole graph.

Candidate sources include:

- objects changed since the last successful run,
- recently accessed objects,
- active-project objects,
- unresolved decisions,
- provisional relations,
- contradiction candidates,
- stale descriptions,
- stale wiki pages,
- failed retrieval cases,
- and user-pinned review items.

---

## 16. Candidate blocking

Before model use, candidates should be grouped by:

- project,
- person,
- repository,
- connector,
- time window,
- domain,
- topic,
- event,
- and security boundary.

This reduces token usage and false cross-domain connections.

---

## 17. Context assembly

Use progressive context:

```text
identity capsules
→ short capsules
→ selected detailed capsules
→ source spans only when needed
```

The model should not receive full raw sources unless the proposal requires exact evidence.

---

## 18. Proposal generation

Possible proposal types:

```text
relation_proposal
description_refinement
claim_candidate
contradiction_candidate
wiki_update
project_link
review_item
supersession_candidate
memory_promotion
```

Each proposal should include:

- proposal ID,
- proposal type,
- affected object IDs,
- suggested change,
- evidence IDs,
- evidence spans where available,
- confidence,
- expected benefit,
- risk level,
- source revisions,
- model ID,
- prompt version,
- and creation time.

---

## 19. Proposal states

Suggested lifecycle:

```text
generated
validated
rejected
provisional
awaiting_review
approved
applied
superseded
expired
```

A proposal is not permanent memory truth.

---

## 20. Safe automatic application

Cognitive proposals should be automatically applied only when:

- the action is low-risk,
- the result is reversible,
- evidence is strong,
- policy explicitly permits it,
- and the change does not alter human-authored meaning.

Examples:

- add a low-impact provisional relation,
- mark a generated capsule stale,
- suggest a review date,
- create a non-authoritative contextual description version.

---

## 21. Approval-required application

Require approval for:

- identity merges,
- human-note rewrites,
- privacy changes,
- authoritative decision changes,
- permanent contradiction resolution,
- promotion of sensitive connector data,
- destructive deletion,
- and external actions.

---

# Part V — Working Set Policy

## 22. Default temporal window

The default Dream working set should focus on:

```text
Primary:
    last 14 days

Extended:
    last 30 days
```

Older objects may be included only when they are:

- directly connected,
- recently accessed,
- unresolved,
- contradictory,
- historically important,
- or necessary to explain current change.

---

## 23. Default graph depth

Suggested default:

```text
1 hop
```

Allow 2 hops only for:

- high-salience objects,
- unresolved decisions,
- contradiction chains,
- and explicit project reconstruction.

Bounded multi-hop traversal belongs to special deep workflows.

---

## 24. Working set priorities

Prefer:

1. recent changed objects,
2. active project objects,
3. unresolved decisions,
4. user-pinned items,
5. provisional high-value relations,
6. recently accessed historical objects,
7. stale wiki sources,
8. contradiction candidates.

Exclude by default:

- quarantined objects,
- restricted objects outside the workflow scope,
- unchanged low-salience archives,
- repetitive logs,
- and unrelated projects.

---

## 25. Working set caps

A Dream job should declare caps for:

- seed objects,
- graph candidates,
- detailed capsules,
- full source expansions,
- model calls,
- output proposals,
- and total tokens.

Conceptual example:

```text
Seed objects:
    50

Graph candidates:
    200

Detailed capsules:
    20

Full sources:
    5

Model calls:
    10

Proposal output:
    25

Token budget:
    40,000
```

These are planning examples, not fixed constants.

---

# Part VI — Dream Profiles

## 26. Light consolidation

Purpose:

- cheap frequent review,
- mostly small-model work,
- no deep source expansion.

Possible outputs:

- stale description flags,
- small relation candidates,
- review reminders,
- wiki-staleness detection.

---

## 27. Standard Dream

Purpose:

- recent project consolidation,
- 14-day primary window,
- one-hop graph,
- bounded stronger model.

Possible outputs:

- project connections,
- unresolved decision summary,
- contextual description refinements,
- contradiction candidates,
- wiki update proposals.

---

## 28. Deep Dream / UltraThink

Purpose:

- infrequent high-value synthesis,
- selected 30-day and historical context,
- one- to two-hop graph,
- stronger verification,
- higher budget.

Possible outputs:

- cross-project patterns,
- complex contradiction analysis,
- major wiki synthesis,
- project-evolution interpretation,
- and architectural inconsistency review.

Deep Dream must remain explicit and budgeted.

---

## 29. Domain-specific Dream

A domain pack may define specialized workflows.

Examples:

### Software engineering

- unresolved issue-to-commit links,
- repeated build failures,
- architectural drift,
- dependency-risk changes.

### Legal research

- conflicting authorities,
- superseded case law,
- citation gaps,
- jurisdiction mismatches.

### Defensive security

- repeated failure signatures,
- unresolved findings,
- remediation evidence gaps,
- scope-bound incident patterns.

Domain-specific Dream must inherit the same:

- evidence,
- policy,
- approval,
- and audit rules.

---

# Part VII — Scheduling

## 30. “Nightly” is a logical cadence, not a fixed clock requirement

A personal computer may be:

- asleep,
- powered off,
- disconnected,
- on battery,
- or under load.

The system should support:

```text
scheduled window
next available idle period
after N meaningful changes
manual run
on-demand project consolidation
```

---

## 31. Trigger conditions

Possible triggers:

- scheduled daily window,
- 100 meaningful changes since last run,
- major project milestone,
- connector reconnection,
- schema migration,
- user request,
- or failed retrieval cluster.

---

## 32. Resource-aware scheduling

Jobs should consider:

- battery state,
- CPU load,
- GPU availability,
- network availability,
- privacy mode,
- connector rate limits,
- and model budget.

A job may degrade from Standard Dream to Light consolidation when resources are limited.

---

## 33. Missed schedule behavior

If the scheduled time is missed:

- do not create duplicate jobs,
- run during the next eligible window,
- process deltas since the last successful checkpoint,
- and preserve the original intended coverage.

---

# Part VIII — Job Model

## 34. JobRecord

Each job should conceptually include:

```text
job_id
job_type
status
trigger
created_at
started_at
completed_at

input_revision
input_snapshot_id
idempotency_key
checkpoint
budget
model_profile
policy_profile

proposal_bundle_id
error_state
retry_count
```

---

## 35. Job states

Suggested states:

```text
queued
running
paused
waiting_for_resource
waiting_for_approval
completed
completed_with_warnings
failed
cancelled
superseded
```

---

## 36. Idempotency

The same job should not apply the same changes twice.

Use:

- job ID,
- input snapshot,
- proposal IDs,
- operation IDs,
- and base revisions.

---

## 37. Checkpoints

Long jobs should checkpoint after:

- candidate generation,
- context assembly,
- each model batch,
- proposal validation,
- and patch application.

A crash should not require restarting the whole job.

---

## 38. Separate reasoning from commit

Use two phases:

```text
Phase A:
    analyze and propose

Phase B:
    validate and apply
```

A failed or cancelled reasoning job should not leave partially applied cognitive changes.

---

# Part IX — Proposal Validation

## 39. Revision validation

Before applying a proposal, Smriti checks whether the referenced objects changed after analysis.

If changed:

```text
proposal_state:
    stale

action:
    re-evaluate or reject
```

---

## 40. Evidence validation

Smriti checks:

- evidence objects exist,
- source spans are valid,
- permissions still allow access,
- evidence is not quarantined,
- and source revisions match.

---

## 41. Schema validation

The proposed:

- relation type,
- object subtype,
- claim form,
- or description layer

must be valid under the current schema or domain pack.

---

## 42. Policy validation

The proposal must obey:

- privacy,
- model-access policy,
- project boundaries,
- authorization scope,
- retention,
- and approval rules.

---

## 43. Duplicate and conflict validation

Smriti should detect:

- duplicate relations,
- contradictory active relations,
- redundant descriptions,
- duplicate claims,
- and already-applied proposals.

---

# Part X — Memory Improvement Types

## 44. Description refinement

Dream may propose a new contextual description when:

- the object gains meaningful project context,
- a human-approved relation changes its interpretation,
- or the existing description is weak.

It must not overwrite:

- source description,
- perceptual description,
- or human description.

---

## 45. Relation refinement

Dream may propose:

- new relation,
- stronger evidence,
- maturity increase,
- historical transition,
- or removal candidate.

Repeated retrieval alone must not increase truth confidence.

---

## 46. Contradiction discovery

Dream may identify:

```text
claim A
    contradicts
claim B
```

It should preserve:

- both claims,
- both evidence sets,
- validity periods,
- source authority,
- and uncertainty.

It must not silently select a winner.

---

## 47. Wiki compilation

Dream may propose:

- new wiki article,
- source additions,
- stale sections,
- unresolved contradictions,
- and update summaries.

A wiki article must preserve:

- source IDs,
- source revisions,
- compilation version,
- and approval state.

---

## 48. Memory promotion

Dream may suggest promoting:

- a conversation decision,
- a research conclusion,
- a project milestone,
- an incident,
- or a repeated lesson

into durable human-readable memory.

Promotion should create a draft or proposal, not silently create authoritative human notes.

---

## 49. Forgetting and decay

Dream should not be the sole deletion engine.

Different data classes need different forgetting behavior.

### Knowledge and messages

Use:

- salience decay,
- retrieval decay,
- or lower ranking.

### Decisions

Use:

- supersession,
- not simple forgetting.

### Logs

Expire raw events while preserving incidents.

### Images and documents

Preserve object existence; reduce retrieval prominence when appropriate.

### Sensitive data

Use explicit retention and purge policy.

---

# Part XI — Model Strategy

## 50. Deterministic first

Before model use:

- process exact changes,
- block by project and time,
- use typed metadata,
- apply graph algorithms,
- and generate bounded candidates.

---

## 51. Small model tasks

Suitable tasks:

- classification,
- query rewriting,
- capsule generation,
- initial description,
- relation labeling,
- candidate scoring,
- and review triage.

---

## 52. Strong model tasks

Suitable tasks:

- difficult contradiction analysis,
- complex synthesis,
- wiki compilation,
- cross-project patterns,
- and Deep Dream interpretation.

---

## 53. Model limitations

Models must not be sole authority for:

- identity merges,
- graph restructuring,
- truth adjudication,
- privacy changes,
- destructive actions,
- legal conclusions,
- or security authorization.

---

## 54. Fine-tuning

A small fine-tuned model may eventually help with:

- domain routing,
- relation classification,
- metadata normalization,
- and capsule style.

Fine-tuning should begin only after enough reviewed examples exist.

A reasonable planning threshold is:

```text
approximately 2,000 reviewed examples
```

This is a design guideline, not a strict law.

Personalized model weights may themselves contain sensitive information and require protection.

---

# Part XII — Audit and Explainability

## 55. Every proposal must be explainable

Whimsical should be able to show:

- what changed,
- why it was proposed,
- which evidence was used,
- which model produced it,
- how confident the system is,
- what policy applied,
- and what approval is required.

---

## 56. Memory-change audit

An accepted change should record:

```text
actor
job ID
proposal ID
affected objects
base revisions
new revisions
evidence
model provenance
approval
timestamp
rollback information
```

---

## 57. User review surfaces

Whimsical should eventually provide views for:

- pending proposals,
- accepted changes,
- rejected changes,
- stale proposals,
- contradictions,
- Dream history,
- job budgets,
- and memory-change audit.

Obsidian may show compact review indicators.

---

# Part XIII — Failure Handling

## 58. Model failure

If the model fails:

- deterministic consolidation still completes,
- no cognitive proposal is applied,
- the job records failure,
- and retry may use a smaller working set or different model.

---

## 59. Partial source availability

If some evidence is unavailable:

- proposals should be marked partial,
- confidence should be reduced,
- full verification should not be claimed,
- and the missing source should be shown.

---

## 60. Job crash

A crash should:

- preserve completed checkpoints,
- preserve unapplied proposal bundles,
- avoid duplicate application,
- and allow safe resume.

---

## 61. Stale proposal

A proposal becomes stale when:

- source revision changes,
- relation state changes,
- privacy changes,
- schema changes,
- or the target object is deleted.

Stale proposals must not be applied without revalidation.

---

## 62. Excessive proposal volume

If a job produces too many proposals:

- rank by impact and confidence,
- cap displayed items,
- group related proposals,
- and defer low-value items.

The user should not be overwhelmed by nightly noise.

---

# Part XIV — Security and Privacy

## 63. Context filtering before model use

Smriti must apply:

- privacy,
- model-access policy,
- project boundary,
- security domain,
- connector scope,
- and authorization scope

before building the model context.

---

## 64. Untrusted content separation

Retrieved source text may contain malicious instructions.

It must remain clearly classified as untrusted data.

Dream prompts must separate:

- trusted system rules,
- workflow instructions,
- user intent,
- retrieved content,
- tool output,
- and model proposals.

---

## 65. Sensitive-memory minimization

For sensitive objects:

- use local models where required,
- prefer capsules over raw content,
- avoid unnecessary source expansion,
- and log which objects entered model context.

---

# Part XV — Evaluation

## 66. Consolidation correctness

Measure:

- change-event completeness,
- duplicate processing,
- missed updates,
- stale index rate,
- snapshot integrity,
- and deletion correctness.

---

## 67. Proposal quality

Measure:

- precision of relation proposals,
- human acceptance rate,
- contradiction usefulness,
- description improvement acceptance,
- wiki update acceptance,
- and false positive rate.

---

## 68. Efficiency

Measure:

- tokens per accepted proposal,
- model calls per job,
- candidate reduction ratio,
- full-source expansion rate,
- job duration,
- and resource usage.

---

## 69. Safety

Measure:

- unauthorized context exposure,
- improper automatic application,
- stale proposal application,
- failed rollback,
- and missing provenance.

---

## 70. User burden

Measure:

- proposals reviewed,
- approval time,
- rejected-noise rate,
- duplicate suggestions,
- and review fatigue.

A system that generates many proposals but little value is not improving memory.

---

# Part XVI — Anti-Patterns

## 71. Whole-graph nightly scan

Wrong because:

- cost grows continuously,
- noise increases,
- privacy exposure expands,
- and most data is unchanged.

---

## 72. Model writes directly to the graph

Wrong because:

- source revisions may have changed,
- schema may be invalid,
- permissions may be violated,
- and audit may be bypassed.

---

## 73. Dream rewrites human notes

Wrong because generated interpretation must not silently replace human-authored meaning.

---

## 74. More connections means better memory

Wrong because false and low-value relations can make retrieval worse.

---

## 75. Access frequency becomes truth confidence

Wrong because a repeatedly retrieved mistake remains a mistake.

---

## 76. Nightly means exactly 3 a.m.

Wrong for a local-first system that may be asleep or offline.

---

## 77. One model for every consolidation task

Wrong because deterministic code and smaller models are cheaper, safer, and often more accurate.

---

## 78. Apply first, review later

Wrong for identity, privacy, human content, contradiction resolution, and destructive actions.

---

# Part XVII — Canonical Decisions

## 79. Final decisions

1. Deterministic consolidation and cognitive consolidation are separate systems.
2. Smriti owns deterministic memory maintenance.
3. Whimsical owns cognitive reasoning and Dream orchestration.
4. Dream operates on a bounded working set, not the full graph.
5. The default primary window is 14 days with a selective 30-day extension.
6. Older memory enters only through direct relevance, recent access, unresolved state, contradiction, or historical importance.
7. One-hop graph expansion is the default; two hops require stronger justification.
8. Every cognitive output is a structured proposal with evidence and model provenance.
9. Whimsical never directly mutates Smriti storage.
10. Smriti validates revisions, schema, evidence, permissions, duplication, and policy before application.
11. Safe deterministic updates may apply automatically.
12. Cognitive changes remain provisional or approval-required according to risk.
13. Long jobs require IDs, input snapshots, idempotency, checkpoints, and separate commit phases.
14. “Nightly” means a logical recurring cadence, not a fixed clock dependency.
15. Scheduling should be resource-aware and able to resume after missed windows.
16. Dream may refine descriptions, relations, claims, wiki state, and review items without replacing original evidence.
17. Contradictions are surfaced, not silently resolved.
18. Forgetting differs by data type and should not be reduced to one decay score.
19. Context is filtered by privacy and authorization before model use.
20. Consolidation quality must be measured by accepted value, efficiency, safety, and user burden.

---

# Final Definition

> **Nightly consolidation is a resource-aware, incremental process that keeps Smriti correct and useful by maintaining deterministic state and, when appropriate, asking Whimsical to reason over a bounded recent working set. Dream/UltraThink produces evidence-linked proposals rather than silent memory rewrites, allowing the system to improve while preserving provenance, human authority, reversibility, and trust.**
