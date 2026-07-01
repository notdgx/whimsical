# Limitations, Risks, and Open Questions

**Document:** `08_LIMITATIONS_RISKS_AND_OPEN_QUESTIONS.md`  
**Status:** Canonical planning review  
**Scope:** Known limitations, architectural risks, unresolved decisions, scale boundaries, security concerns, governance gaps, implementation assumptions, and questions that remain open after the current planning discussion  
**Depends on:**  
- `00_REVISED_PROJECT_VISION.md`  
- `01_WHIMSICAL_SMRITI_SYSTEM_BOUNDARY.md`  
- `02_OBSIDIAN_SMRITI_RELATIONSHIP.md`  
- `03_METADATA_AND_MEMORY_OBJECT_MODEL.md`  
- `04_CONNECTOR_DATA_AND_SNAPSHOT_VISION.md`  
- `05_SEARCH_MODES_AND_CONTEXT_DEPTH.md`  
- `06_NIGHTLY_CONSOLIDATION_AND_DREAMS.md`  
- `07_DATA_TYPES_RETENTION_AND_INDEXING.md`

---

## 1. Purpose

Whimsical and Smriti are architecturally viable, but they are not complete or risk-free.

The purpose of this document is not to reject the design.

It is to make explicit:

- where the design is still uncertain,
- which assumptions may fail,
- which tradeoffs are unavoidable,
- which decisions can safely wait,
- which decisions must be frozen before implementation,
- and which risks grow as the system expands.

The project should begin before every future problem is solved.

However, it should not begin by ignoring foundational risks that could later corrupt memory, break trust, leak private data, or force a complete redesign.

Canonical principle:

> **Freeze the invariants. Prototype the uncertain parts. Measure real failures. Evolve through versioned decisions and migrations.**

---

# Part I — Overall Feasibility

## 2. What is realistically buildable

A strong Phase 1 is realistically buildable with:

- filesystem integration,
- Obsidian synchronization,
- Git and GitHub connectors,
- stable object IDs,
- typed metadata,
- provenance,
- source and representation records,
- basic relationships,
- incremental indexing,
- snapshots,
- and Instant, Quick, and Standard search.

This can become a real and useful personal memory substrate.

---

## 3. What is not realistic as one immediate implementation

The following complete vision is too large for one short implementation cycle:

- all data connectors,
- universal multimodal understanding,
- legal-grade evidence reasoning,
- surveillance-scale simulation,
- multi-device encrypted synchronization,
- organization-scale tenancy,
- advanced agents,
- full operating-system control,
- autonomous domain adaptation,
- complete Dream/UltraThink,
- and distributed high-volume infrastructure.

These may remain long-term directions.

They should not be presented as already solved.

---

## 4. Shared concept does not mean shared infrastructure

The same conceptual model may support:

- personal memory,
- software development,
- legal research,
- defensive security,
- scientific research,
- and large simulations.

However, the same physical deployment will not serve all scales unchanged.

A personal version may use:

```text
SQLite
local filesystem
local search index
single-user policy
local workers
```

A larger deployment may require:

```text
PostgreSQL or distributed metadata storage
object storage
event streaming
distributed search
tenant isolation
policy services
job queues
distributed workers
formal evidence custody
```

The architecture should preserve replaceable storage interfaces without prematurely building distributed infrastructure.

---

# Part II — Foundational Conceptual Risks

## 5. Metadata may be mistaken for memory truth

The statement “metadata is the brain” is useful but incomplete.

Metadata provides:

- identity,
- structure,
- relationships,
- state,
- and retrieval context.

It does not replace:

- raw evidence,
- human-authored meaning,
- exact source content,
- or historical versions.

### Failure mode

```text
weak source description
→ wrong relation
→ wrong retrieval
→ wrong summary
→ wrong wiki statement
→ repeated retrieval strengthens the mistake
```

### Required protection

- preserve original evidence,
- store source revisions,
- keep derived layers separate,
- record model provenance,
- penalize indirect derivation,
- and allow invalidation and rollback.

---

## 6. Derived-memory feedback contamination

The system may generate:

- summaries,
- descriptions,
- capsules,
- relation candidates,
- claims,
- and wiki articles.

If later models treat these derived objects as independent evidence, the system can reinforce its own errors.

### Required rule

A derived object must preserve its full lineage.

Ten derived summaries from one document count as one source lineage, not ten independent sources.

---

## 7. One universal model may become too generic

A universal `MemoryObject` is necessary, but excessive generality may create:

- weak validation,
- arbitrary fields,
- inconsistent terminology,
- slow queries,
- and difficult migrations.

### Required protection

Use:

```text
small universal core
+
typed extensions
+
versioned domain packs
```

Do not allow arbitrary permanent schema mutation at runtime.

---

## 8. Domain adaptation may cause ontology drift

The system may encounter new vocabulary and concepts in:

- law,
- security,
- science,
- software,
- or personal knowledge.

Uncontrolled adaptation could create overlapping types such as:

```text
security_finding
vulnerability_finding
vuln_issue
security_issue
```

### Required protection

- domain-pack registry,
- schema versions,
- normalized terms,
- aliases,
- migration rules,
- reviewed ontology changes.

The system may propose schema changes but should not silently apply them.

---

# Part III — Whimsical and Smriti Boundary Risks

## 9. Circular dependency risk

If Smriti needs Whimsical to maintain itself and Whimsical needs Smriti for context, the system can become circular.

### Failure example

```text
Smriti needs Whimsical for indexing decisions
Whimsical needs Smriti indexes to reason
Neither can recover independently
```

### Canonical protection

Smriti must independently handle:

- identity,
- deterministic updates,
- source state,
- indexing,
- snapshots,
- retention,
- migration,
- and recovery.

Whimsical owns:

- intent,
- reasoning,
- model routing,
- tools,
- agents,
- workflows,
- approvals,
- and synthesis.

---

## 10. Direct memory mutation risk

If Whimsical, a model, or a connector directly writes Smriti tables, it may bypass:

- schema checks,
- permissions,
- revisions,
- provenance,
- audit,
- and conflict handling.

### Required protection

All durable changes must pass through versioned Smriti patch APIs.

---

## 11. Hidden duplicate state risk

Whimsical may be tempted to keep its own memory graph for speed or convenience.

This creates two possible truths.

### Required protection

Whimsical may cache temporary context.

It must not own a second canonical graph.

---

## 12. Interface lock-in risk

If Smriti becomes inseparable from Whimsical’s UI, the user may lose access when:

- the interface changes,
- the web app fails,
- the model provider changes,
- or the product is abandoned.

### Required protection

Smriti needs:

- documented APIs,
- export,
- rebuild tools,
- inspectable storage,
- and independent operation.

---

# Part IV — Obsidian and YAML Risks

## 13. Dual-source-of-truth risk

Obsidian YAML and Smriti database may disagree.

Example:

```text
YAML:
    status = active

Smriti:
    status = superseded
```

### Required protection

Every synchronized field must define:

- owner,
- allowed writers,
- direction,
- revision,
- conflict strategy,
- and history.

---

## 14. Synchronization-loop risk

A Smriti-generated YAML update may be interpreted as a human change and sent back again.

### Required protection

Track:

- write origin,
- YAML revision,
- Smriti revision,
- file hash,
- and synchronization state.

---

## 15. Open-file corruption risk

Backend file writes may overwrite unsaved Obsidian edits.

### Required protection

Smriti should generate patches.

The Obsidian plugin should apply them through the Obsidian API after checking revisions.

---

## 16. YAML churn risk

If Smriti writes counts, graph changes, or dynamic state too frequently, the vault may suffer:

- noisy Git diffs,
- unnecessary file updates,
- merge conflicts,
- and user distraction.

### Required protection

Only refresh generated YAML on:

- meaningful state change,
- note open,
- user request,
- conflict,
- attention condition,
- or low-frequency scheduled projection.

Detailed dynamic data belongs in the plugin panel or Whimsical.

---

## 17. Frontmatter bloat risk

Trying to expose the complete Smriti graph in YAML will make notes unreadable.

### Required protection

YAML should remain a compact projection, not a database dump.

---

## 18. Markdown promotion overload

Automatically converting every message, image, commit, and event into Markdown will destroy the usefulness of the vault.

### Required protection

Promotion must remain selective and evidence-linked.

---

# Part V — Identity Risks

## 19. False merge risk

False identity merges are more damaging than missed merges.

Examples:

- two people with the same name,
- two repositories with similar titles,
- two files with identical content but different roles,
- simulated and real entities sharing attributes.

A false merge can:

- leak private context,
- corrupt timelines,
- contaminate retrieval,
- and misattribute actions.

### Required protection

Use states such as:

```text
unresolved
candidate_match
probable_match
confirmed_match
rejected_match
```

Automatic merge should require deterministic identity evidence.

---

## 20. False split risk

One object may appear as multiple objects because of:

- file move,
- connector reconnection,
- path change,
- provider-native ID change,
- duplicate import,
- or incomplete metadata.

### Required protection

Use:

- stable IDs,
- source aliases,
- native IDs,
- content hashes,
- path history,
- and reconciliation jobs.

---

## 21. Path-based identity risk

Paths are mutable.

Using paths as permanent identity will break:

- moves,
- archives,
- repository reorganizations,
- and source remounting.

### Required protection

Paths remain locators, never canonical identity.

---

## 22. Cross-account identity risk

Two provider accounts may contain similar objects.

Similarity alone must not merge them.

### Required protection

Identity keys should include:

- connector type,
- provider account,
- namespace,
- native ID,
- and evidence.

---

# Part VI — Relationship and Graph Risks

## 23. Relationship overgrowth

A large graph may accumulate:

- weak semantic links,
- redundant relations,
- stale relations,
- and low-value associations.

This can reduce retrieval accuracy.

### Required protection

- typed relations,
- maturity states,
- evidence requirements,
- salience decay,
- historical transition,
- and relation cleanup.

---

## 24. One-score risk

Combining confidence, importance, usage, and recency into one score creates misleading behavior.

### Required protection

Keep separate:

- truth confidence,
- evidence quality,
- structural strength,
- salience,
- usage frequency,
- temporal relevance,
- and human confirmation.

---

## 25. Repetition-as-truth risk

Repeated retrieval may make a wrong relationship look important.

### Required rule

Usage may affect salience.

It must not automatically increase truth confidence.

---

## 26. Graph-hop explosion

Unbounded multi-hop retrieval can reach:

- unrelated projects,
- private journals,
- distant weak associations,
- and large token sets.

### Required protection

- project boundaries,
- graph-depth limits,
- relation-type filters,
- candidate caps,
- privacy filtering,
- and stopping rules.

---

## 27. Missing statement-level contradiction model

Object-level contradiction is too coarse.

Example:

```text
Document A contradicts Document B
```

may be inaccurate when only one statement differs.

### Required protection

A first-class claim and evidence model is required for advanced contradiction handling.

---

# Part VII — Temporal Risks

## 28. Current-state bias

A system that stores only the latest state cannot reconstruct:

- what the user knew earlier,
- which source was available,
- why a decision was reasonable,
- or how a project evolved.

### Required protection

Preserve:

- versions,
- snapshots,
- relation history,
- supersession,
- and bitemporal fields.

---

## 29. Old-source dominance

Historical objects may have more links and stronger graph history than current objects.

They may incorrectly dominate current answers.

### Required protection

Current queries should rank:

- current validity,
- authority,
- and recent verification

above historical graph strength.

---

## 30. Present knowledge leaking into past reconstruction

A current summary may contain information that was unknown at the historical target date.

### Required protection

Historical search must filter by:

- valid time,
- recorded time,
- snapshot availability,
- and source state at the target date.

---

## 31. Incomplete snapshot risk

A historical snapshot may preserve metadata but not full content.

The system may overstate reconstruction quality.

### Required protection

Historical output must disclose:

- complete,
- partial,
- metadata only,
- or unavailable evidence.

---

# Part VIII — Connector Risks

## 32. Connector schema drift

Providers may change:

- APIs,
- fields,
- permissions,
- identifiers,
- pagination,
- or rate limits.

### Required protection

- connector schema versions,
- mapping versions,
- migration tests,
- degraded states,
- and compatibility monitoring.

---

## 33. Partial-permission risk

A connector may see only part of a source.

Example:

- some GitHub repositories,
- selected email folders,
- limited calendar visibility.

The system may incorrectly assume absence means nonexistence.

### Required protection

Store coverage and permission state.

Distinguish:

```text
not found
not permitted
not synchronized
deleted
unknown
```

---

## 34. Connector-content prompt injection

External content may contain malicious instructions intended for models or agents.

### Required protection

Treat connector content as untrusted data.

Keep separate:

- system policy,
- user intent,
- trusted skills,
- retrieved content,
- tool output,
- and model proposals.

---

## 35. Disconnect-versus-purge confusion

Users may assume disconnect deletes data or assume it preserves everything.

### Required protection

Make distinct:

- disconnected snapshot,
- historical only,
- revoked,
- metadata retained,
- content retained,
- and purged.

---

## 36. Reconnection duplication

A source may reconnect under changed credentials or expired cursors.

### Required protection

Use provider account identity, native IDs, hashes, and reconciliation before creating new objects.

---

## 37. Source disappearance

Cloud pages, messages, comments, or files may vanish.

### Required protection

Preserve more aggressively when the source:

- is mutable,
- was used as evidence,
- is fragile,
- or cannot be reconstructed.

---

# Part IX — Retention and Deletion Risks

## 38. Snapshot versus deletion conflict

Snapshots preserve history.

Deletion requires removal.

These goals conflict.

### Required protection

Every derived object must have lineage.

A purge must traverse:

- source records,
- snapshots,
- embeddings,
- capsules,
- relations,
- claims,
- wiki outputs,
- Dream proposals,
- and backups where policy allows.

---

## 39. Hidden derived influence after deletion

Deleting the raw source but retaining:

- summary,
- embedding,
- relation,
- or wiki statement

may preserve the source’s influence.

### Required protection

Deletion must either:

- remove derived artifacts,
- mark them stale,
- or recompute them without the deleted source.

---

## 40. Backup retention conflict

A user may purge active storage while backups still contain the data.

### Open issue

The project must define:

- backup expiration,
- encrypted backup handling,
- deletion propagation,
- and legal limitations.

---

## 41. Tombstone privacy

A tombstone may reveal that a sensitive object once existed.

### Open issue

Determine which deletions may retain:

- identity only,
- audit only,
- anonymized tombstone,
- or no trace.

---

## 42. Retention-policy inheritance conflict

Data may receive different policies from:

- connector,
- project,
- domain,
- user,
- legal hold,
- or privacy class.

### Required principle

The more restrictive rule should generally win, except where a legal hold overrides deletion.

Exact precedence remains to be specified.

---

# Part X — Search and Retrieval Risks

## 43. More context can reduce accuracy

Deep search may retrieve:

- stale summaries,
- redundant sources,
- weak graph links,
- and unrelated history.

### Required protection

Deep modes need stronger filtering, not just larger context.

---

## 44. Semantic similarity false positives

Two objects may use similar language while:

- disagreeing,
- belonging to different projects,
- or describing different people.

### Required protection

Combine embeddings with:

- project,
- entities,
- source,
- time,
- relation type,
- and evidence.

---

## 45. Derived-summary ranking risk

A polished summary may outrank a less polished but authoritative source.

### Required protection

Authority ranking must prefer direct evidence over generated fluency.

---

## 46. Search-mode complexity

Multiple modes and advanced controls may confuse users.

### Required protection

Use:

- sensible defaults,
- a simple mode selector,
- progressive disclosure,
- and inspectable advanced plans.

Standard remains the default.

---

## 47. Historical search cost

Historical reconstruction may be expensive in:

- storage,
- indexing,
- time,
- and reasoning.

### Open issue

Determine which object types require full history and which need only periodic snapshots.

---

## 48. Retrieval benchmark weakness

Without a reviewed benchmark, the system may appear intelligent while failing on real questions.

### Required protection

Create evaluation sets for:

- exact search,
- semantic search,
- project context,
- cross-connector retrieval,
- timeline,
- historical state,
- contradiction,
- and privacy filtering.

---

# Part XI — Consolidation and Dream Risks

## 49. Whole-graph processing risk

Scanning the whole memory every night will become:

- expensive,
- slow,
- noisy,
- and privacy-heavy.

### Required protection

Use:

- change deltas,
- 14-day primary window,
- selective 30-day extension,
- active projects,
- unresolved states,
- and bounded graph neighborhoods.

---

## 50. Proposal overload

A nightly job may generate too many suggestions.

This can create review fatigue and loss of trust.

### Required protection

- impact ranking,
- proposal caps,
- grouping,
- expiry,
- and acceptance-rate measurement.

---

## 51. Silent rewrite risk

Dream may accidentally become an authority that changes:

- descriptions,
- relations,
- wiki content,
- or decisions

without review.

### Required protection

Dream outputs proposals.

Smriti validates.

Human or policy approves where required.

---

## 52. Model drift

A new model or prompt may produce different relations or summaries.

### Required protection

Store:

- model ID,
- prompt version,
- schema version,
- source revision,
- and evaluation results.

---

## 53. Nightly scheduling unreliability

A local machine may be asleep or offline.

### Required protection

Use:

- next idle window,
- checkpointing,
- missed-run recovery,
- resource awareness,
- and manual runs.

---

## 54. Stale proposal application

A proposal may be generated from old revisions and applied after the source changed.

### Required protection

Validate base revisions before application.

---

# Part XII — Security and Privacy Risks

## 55. Universal-viewer attack surface

Whimsical may eventually render:

- HTML,
- SVG,
- PDF,
- DOCX,
- archives,
- code,
- video,
- audio,
- and generated previews.

These formats can contain malicious or malformed content.

### Required protection

- sandboxed rendering,
- active-content disabling,
- MIME verification,
- archive-bomb limits,
- parser isolation,
- path-traversal protection,
- size limits,
- and secure preview generation.

---

## 56. Permission leakage through semantic relevance

A private object may be semantically relevant to an unrelated workflow.

### Required protection

Permission filtering must occur before:

- retrieval,
- graph expansion,
- capsule generation,
- and model context assembly.

---

## 57. Model-provider exposure

Cloud models may receive sensitive context.

### Required protection

Per-object model policies:

```text
local_only
cloud_allowed
summary_only
never_to_model
```

The system should log which objects entered model context.

---

## 58. Secret leakage

Credentials may appear in:

- notes,
- logs,
- code,
- environment files,
- or connector responses.

### Required protection

- secret scanning,
- redaction,
- secure handles,
- and exclusion from indexes and prompts.

---

## 59. Authorization complexity

Future legal, organizational, or security uses require permissions across:

- connector,
- object,
- field,
- action,
- model,
- destination,
- time,
- and domain.

A simple “private/public” flag will not be enough.

### Open issue

Define the future policy model without overcomplicating Phase 1.

---

## 60. Agentic action risk

Whimsical may eventually:

- edit files,
- create issues,
- send messages,
- modify tasks,
- or operate applications.

### Required protection

```text
model proposes
policy decides
human approves where required
execution acts
audit records
```

---

## 61. Surveillance-scale ethical and governance risk

A system capable of large-scale entity, relation, and event memory could be adapted for invasive monitoring.

### Required limitation

Any future simulation or defensive analysis must include:

- explicit authorization,
- scenario isolation,
- data minimization,
- policy boundaries,
- auditability,
- and real-versus-simulated separation.

The project should not normalize unrestricted real-world surveillance.

---

# Part XIII — Scalability Risks

## 62. SQLite scale limit

SQLite is suitable for a strong local Phase 1.

It may become insufficient for:

- high concurrent writes,
- many workers,
- multi-device synchronization,
- organization-scale tenancy,
- or very large event streams.

### Required protection

Use storage interfaces so the backend can later change.

---

## 63. Vector-index growth

Embedding every object and every version can create:

- storage growth,
- stale vectors,
- high rebuild cost,
- and noisy retrieval.

### Required protection

- embed selectively,
- prefer capsules,
- use revision-based invalidation,
- and avoid embeddings for structured high-volume data.

---

## 64. Graph growth

Relations can grow faster than objects.

### Required protection

- relation-type limits,
- maturity,
- salience,
- historical compaction,
- and graph partitioning by project/domain/time.

---

## 65. Snapshot growth

Versioned snapshots can consume substantial storage.

### Required protection

- content-addressing,
- delta storage,
- retention tiers,
- deduplication,
- and selective preservation.

---

## 66. Background-job pressure

OCR, transcription, embeddings, relation analysis, and Dream may compete for:

- CPU,
- GPU,
- battery,
- network,
- and model budget.

### Required protection

Use:

- queues,
- priorities,
- resource-aware scheduling,
- cancellation,
- and budget caps.

---

## 67. Multi-device conflict

Future use across devices may create:

- duplicate edits,
- clock differences,
- offline branches,
- conflicting IDs,
- and privacy inconsistencies.

### Open issue

Choose among:

- single-device local,
- self-hosted server,
- encrypted cloud sync,
- peer-to-peer sync,
- or hybrid.

Phase 1 can remain single-device but should use globally unique IDs and revision history.

---

# Part XIV — Recovery and Durability Risks

## 68. Database loss

Markdown may survive, but the system could lose:

- relations,
- source mappings,
- connector cursors,
- snapshots,
- graph history,
- proposals,
- and audit state.

### Required protection

- periodic database backup,
- append-only event journal,
- schema-versioned export,
- snapshot manifests,
- and rebuild tools.

---

## 69. Untested backups

A backup that has never been restored is not reliable.

### Required protection

Recovery tests should verify:

- database restore,
- vault re-indexing,
- connector-state reconstruction,
- relation restoration,
- and snapshot integrity.

---

## 70. Migration failure

Schema changes may corrupt or strand old objects.

### Required protection

- forward migrations,
- rollback strategy,
- migration backups,
- test fixtures,
- and explicit schema versions.

---

## 71. Partial transaction failure

Long jobs may apply only some changes.

### Required protection

Separate:

```text
analysis phase
commit phase
```

Use:

- transactions,
- checkpoints,
- idempotency,
- and rollback.

---

# Part XV — Product and User-Experience Risks

## 72. Interface overload

Whimsical may eventually include:

- notes,
- media,
- code,
- graphs,
- timelines,
- connectors,
- tools,
- agents,
- logs,
- and approvals.

Showing everything at once would be overwhelming.

### Required protection

Organize around:

- intention,
- project,
- task,
- and progressive disclosure.

---

## 73. Too many configuration choices

Policies for retention, indexing, models, privacy, and snapshots could burden the user.

### Required protection

Provide:

- safe defaults,
- understandable profiles,
- domain presets,
- and advanced overrides.

---

## 74. False sense of intelligence

Polished summaries and graphs may make weak inference appear authoritative.

### Required protection

Show:

- source type,
- confidence,
- evidence,
- freshness,
- and whether content is inferred or confirmed.

---

## 75. Cold-start weakness

Advanced context and Dream require enough history.

A new user may see little value at first.

### Required protection

Immediate value should come from:

- exact search,
- project organization,
- Git integration,
- source linking,
- and current-state retrieval.

---

## 76. Trust loss from one severe mistake

A false identity merge, private-data leak, or silent note rewrite can damage trust permanently.

### Required priority

Correctness and transparency are more important than appearing autonomous.

---

# Part XVI — Model and Fine-Tuning Risks

## 77. Fine-tuning too early

A small personalized model may seem attractive before enough reviewed examples exist.

### Risks

- privacy leakage,
- model lock-in,
- contaminated training data,
- poor evaluation,
- and difficult debugging.

### Required principle

Build:

- schemas,
- retrieval,
- provenance,
- reviewed examples,
- and benchmarks

before fine-tuning.

---

## 78. Model as memory risk

A fine-tuned model does not replace the database.

Weights are:

- opaque,
- hard to delete from,
- hard to audit,
- and not suitable for exact historical reconstruction.

### Canonical rule

The database remembers.

The model interprets and routes.

---

## 79. Strong-model dependency

If only one expensive cloud model can run Dream or deep search, the system loses:

- portability,
- cost control,
- and privacy flexibility.

### Required protection

Use a model hierarchy and graceful degradation.

---

# Part XVII — Evaluation Risks

## 80. No objective definition of “good memory”

Without evaluation, the project may optimize for:

- number of objects,
- number of relations,
- or impressive visualizations

instead of usefulness and correctness.

### Required evaluation areas

- ingestion correctness,
- identity precision,
- relation precision,
- retrieval quality,
- temporal correctness,
- snapshot integrity,
- deletion completeness,
- latency,
- token cost,
- and privacy.

---

## 81. False merge cost must be weighted heavily

Identity evaluation should treat false merges as more severe than missed matches.

---

## 82. Human acceptance rate may be misleading

A user may accept suggestions quickly without careful review.

### Required protection

Measure:

- later reversals,
- retrieval benefit,
- contradiction rate,
- and long-term usefulness.

---

## 83. Benchmark overfitting

The system may become good at a fixed evaluation set while failing on real use.

### Required protection

Use:

- rotating tests,
- real failed queries,
- new connectors,
- and unseen domain examples.

---

# Part XVIII — Open Architectural Questions

## 84. Storage architecture

Open questions:

1. Should Phase 1 use SQLite only?
2. Which parts require append-only event storage?
3. Should vectors live in SQLite, a separate local index, or another service?
4. How should graph traversal be implemented initially?
5. Which storage interfaces must be frozen before coding?

---

## 85. Source and representation model

Open questions:

1. When is a representation a separate MemoryObject?
2. Can one source record map to multiple canonical objects?
3. How are transformed media versions grouped?
4. How are encrypted source representations handled?
5. How much source metadata remains provider-specific?

---

## 86. Identity model

Open questions:

1. Which ID format should be canonical: ULID, UUIDv7, or another typed format?
2. Who generates IDs when Smriti is offline?
3. How are legacy note IDs migrated?
4. What deterministic signals permit automatic identity reuse?
5. How are identity splits and undo operations represented?

---

## 87. Relation model

Open questions:

1. Which relation types belong in the universal vocabulary?
2. Which belong only in domain packs?
3. What evidence threshold moves a relation from candidate to provisional?
4. Can deterministic relations become confirmed automatically?
5. How are relation conflicts represented?
6. How are stale relations decayed or archived?

---

## 88. Claim model

Open questions:

1. Should claims exist in Phase 1 or later?
2. How are claims normalized without losing original wording?
3. How are uncertain quantities and ranges represented?
4. How are citations attached at page/span/timestamp level?
5. How is claim identity resolved across multiple documents?

---

## 89. Temporal model

Open questions:

1. Which object types require full bitemporal history?
2. Which use only version timestamps?
3. How are uncertain dates represented?
4. How are retroactive corrections handled?
5. How is historical graph reconstruction stored efficiently?

---

## 90. Obsidian synchronization

Open questions:

1. Which exact YAML fields are included in the first schema?
2. Which fields are human-owned, shared, or Smriti-owned?
3. Should Smriti-generated fields use a nested YAML block?
4. How are offline conflicts presented?
5. How frequently are projections refreshed?
6. How does the plugin handle malformed frontmatter?
7. How are manual vault edits outside Obsidian detected safely?

---

## 91. Connector architecture

Open questions:

1. What is the exact connector manifest schema?
2. Are connectors in-process, worker processes, or remote services?
3. How are credentials stored and rotated?
4. How are provider rate limits handled?
5. How are partial permissions represented?
6. How are connector migrations tested?
7. What source coverage information must every connector expose?

---

## 92. Snapshot policy

Open questions:

1. Which Phase 1 objects receive content snapshots?
2. How often are relation checkpoints created?
3. How are content-addressed blobs encrypted?
4. How are snapshots garbage-collected?
5. What happens when the user deletes the original file?
6. Which snapshots survive source disconnection?
7. How are snapshot guarantees shown to the user?

---

## 93. Search and ranking

Open questions:

1. Which exact retrieval stack powers Phase 1?
2. What are the initial ranking weights?
3. How are current authority and semantic similarity balanced?
4. How are source diversity and lineage calculated?
5. What are the first benchmark questions?
6. Which modes are exposed in the first UI?
7. Should users be able to inspect the full SearchPlan immediately?

---

## 94. Context capsules

Open questions:

1. Which objects receive capsules automatically?
2. Who generates the first capsule?
3. How often are capsules refreshed?
4. What source changes invalidate each level?
5. How are human-approved capsules represented?
6. How are multilingual capsules handled?

---

## 95. Consolidation and Dream

Open questions:

1. Which deterministic jobs run in Phase 1?
2. What minimum data volume justifies Dream?
3. Which proposals may apply automatically?
4. What are the initial token and candidate caps?
5. How are proposal reviews grouped?
6. How is Dream disabled for sensitive projects?
7. How are model costs reported?

---

## 96. Retention and deletion

Open questions:

1. What are the default retention profiles?
2. How are policies inherited?
3. What happens to backups after purge?
4. Which audit records may legally remain?
5. How is deletion verified?
6. How are derived wiki statements recomputed after source deletion?
7. What does “forget this” mean in each data class?

---

## 97. Security and policy

Open questions:

1. What is the Phase 1 permission model?
2. How are object and field scopes represented?
3. How is cloud-model access controlled?
4. How are sensitive source spans redacted?
5. How are malicious files previewed safely?
6. How are action approvals represented?
7. How is authorization scope stored for security workflows?

---

## 98. Recovery

Open questions:

1. What is the backup format?
2. How often are backups created?
3. Can Smriti rebuild entirely from sources?
4. Which state is unrecoverable without backup?
5. How are backups encrypted?
6. How is restore tested automatically?
7. How are schema migrations rolled back?

---

## 99. Multi-device and deployment

Open questions:

1. Is the long-term deployment local-only, self-hosted, cloud, P2P, or hybrid?
2. How are conflicts resolved across devices?
3. Which data may leave the local machine?
4. How is remote Whimsical access secured?
5. Can Smriti run headlessly?
6. How are long-running jobs handled when the main device is offline?

---

# Part XIX — Decisions That Must Be Frozen Before Phase 1

## 100. Blocking decisions

Before implementation begins, the following should be defined clearly enough to code:

1. canonical object ID format;
2. universal `MemoryObject` minimum fields;
3. source and representation separation;
4. lifecycle, validity, availability, and processing states;
5. initial relation record;
6. provenance minimum fields;
7. initial Obsidian YAML schema;
8. YAML field ownership rules;
9. safe plugin write path;
10. connector event envelope;
11. snapshot manifest minimum fields;
12. `SearchPlan` minimum fields;
13. `EvidenceBundle` minimum fields;
14. `MemoryPatch` validation path;
15. audit-event minimum fields;
16. retention defaults for Phase 1;
17. backup and rebuild strategy;
18. migration strategy;
19. Phase 1 security assumptions;
20. evaluation baseline.

These do not need to be perfect.

They must be stable enough that the first implementation does not invent incompatible versions in different modules.

---

# Part XX — Decisions That Can Safely Wait

## 101. Deferrable decisions

The following can remain future work during the first implementation:

- complete legal ontology,
- complete security ontology,
- fine-tuned personal model,
- multi-device synchronization,
- distributed graph database,
- organization tenancy,
- surveillance-scale simulation,
- full claim reasoning,
- advanced forgetting model,
- complete universal viewer,
- agent marketplace,
- operating-system control,
- complex Dream workflows,
- and cross-domain autonomous schema learning.

Deferring these is not failure.

It is scope control.

---

# Part XXI — Risk Prioritization

## 102. Critical risks

These can corrupt memory or violate trust:

1. direct model or Whimsical writes to Smriti;
2. false identity merges;
3. permission leakage;
4. silent rewriting of human notes;
5. deletion that leaves hidden derived influence;
6. untraceable generated conclusions;
7. connector content treated as trusted instruction;
8. simulated and real data mixing;
9. unrecoverable database loss;
10. missing audit for destructive actions.

---

## 103. High risks

These can make the system unreliable or expensive:

1. relationship overgrowth;
2. whole-graph nightly processing;
3. YAML synchronization conflicts;
4. snapshot storage growth;
5. stale embeddings and capsules;
6. connector schema drift;
7. historical reconstruction errors;
8. proposal overload;
9. interface overload;
10. premature fine-tuning.

---

## 104. Medium risks

These are manageable through iterative development:

1. imperfect ranking weights;
2. incomplete domain packs;
3. uneven description quality;
4. limited first-day summaries;
5. missing advanced search controls;
6. inconsistent connector documentation;
7. basic UI limitations;
8. limited multimodal coverage.

---

# Part XXII — Practical Development Rule

## 105. Evolutionary architecture

The project should use this cycle:

```text
Build a narrow working loop
        ↓
Collect real failures and measurements
        ↓
Identify repeated limitations
        ↓
Change schema, policy, or algorithm
        ↓
Create migration and regression tests
        ↓
Record the decision
```

Do not optimize from imagination alone.

---

## 106. Architecture Decision Records

Meaningful changes should be documented as ADRs.

Examples:

```text
ADR-001 Stable object identity
ADR-002 YAML and database authority
ADR-003 Connector snapshot policy
ADR-004 Derived-memory provenance
ADR-005 Search-mode separation
ADR-006 Claim model introduction
ADR-007 Multi-device synchronization
```

Each ADR should record:

- problem,
- context,
- chosen decision,
- alternatives,
- consequences,
- migration,
- and evidence.

---

# Part XXIII — Honest Project Positioning

## 107. What may be claimed after planning

The project may be described as:

> A planned local-first personal memory and orchestration architecture connecting human-readable Markdown with structured metadata, external sources, provenance, multi-depth retrieval, and policy-governed agentic workflows.

---

## 108. What may be claimed after a working Phase 1

After a real implementation, the project may claim:

- stable cross-source identity,
- Obsidian synchronization,
- Filesystem/Git/GitHub integration,
- typed relationship retrieval,
- provenance-aware search,
- snapshot continuity,
- and measurable search behavior.

---

## 109. What must not be claimed prematurely

Do not claim:

- complete AI operating system,
- autonomous universal memory,
- surveillance-scale platform,
- legal-grade intelligence,
- perfect self-improving memory,
- or production-ready enterprise security

until those capabilities are actually implemented and evaluated.

---

# Part XXIV — Final Assessment

## 110. Will the design work?

Yes, as a staged system.

The design is strong enough to begin because it already establishes:

- separate Whimsical and Smriti responsibilities,
- stable object identity,
- source and representation separation,
- metadata-driven relationships,
- provenance,
- temporal history,
- connector policies,
- search modes,
- bounded consolidation,
- data-type-aware retention,
- and human authority.

It is not complete enough to implement every long-term capability immediately.

That is acceptable.

---

## 111. The most important unresolved dangers

The highest-priority dangers remain:

```text
derived-memory contamination
false identity merges
dual sources of truth
unclear field authority
permission leakage
snapshot/deletion conflict
unbounded graph growth
historical-state errors
connector prompt injection
recovery failure
scope explosion
```

---

## 112. Final principle

> **The project does not need a perfect final architecture before development begins. It needs stable invariants, visible uncertainty, reversible derived intelligence, traceable evidence, safe write boundaries, and enough scope discipline to learn from real use without destroying trust.**
