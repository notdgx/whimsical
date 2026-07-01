# Phased Project Direction

**Document:** `09_PHASED_PROJECT_DIRECTION.md`  
**Status:** Canonical planning roadmap  
**Scope:** The staged evolution of Whimsical and Smriti from foundational contracts to a mature cross-format memory and orchestration system  
**Depends on:**  
- `00_REVISED_PROJECT_VISION.md`  
- `01_WHIMSICAL_SMRITI_SYSTEM_BOUNDARY.md`  
- `02_OBSIDIAN_SMRITI_RELATIONSHIP.md`  
- `03_METADATA_AND_MEMORY_OBJECT_MODEL.md`  
- `04_CONNECTOR_DATA_AND_SNAPSHOT_VISION.md`  
- `05_SEARCH_MODES_AND_CONTEXT_DEPTH.md`  
- `06_NIGHTLY_CONSOLIDATION_AND_DREAMS.md`  
- `07_DATA_TYPES_RETENTION_AND_INDEXING.md`  
- `08_LIMITATIONS_RISKS_AND_OPEN_QUESTIONS.md`

---

## 1. Purpose

Whimsical and Smriti are large enough that they must be built as an evolving sequence of complete, testable systems rather than as one giant implementation.

The project should not begin by attempting:

- every connector,
- every file format,
- every search mode,
- every domain pack,
- every model workflow,
- every agent,
- and every future interface.

Instead, each phase should prove one meaningful architectural layer while preserving the ability to evolve.

Canonical principle:

> **Build the smallest trustworthy end-to-end loop first. Expand only after the previous loop is measurable, recoverable, and useful.**

The phases are not merely chronological feature lists.

Each phase should answer a different architectural question.

---

# Part I — Development Philosophy

## 2. Freeze invariants, not every future detail

Before implementation, only the core invariants should be frozen.

These include:

- stable object identity,
- source and representation separation,
- typed and evidenced relationships,
- provenance,
- temporal state,
- versioned schemas,
- safe Smriti write boundaries,
- Obsidian field ownership,
- retention awareness,
- policy checks,
- and auditability.

The following should remain adaptable:

- exact ranking weights,
- model choice,
- vector backend,
- graph backend,
- UI layout,
- connector implementation details,
- capsule sizes,
- Dream budgets,
- and domain-specific ontology.

---

## 3. Complete vertical slices over broad partial coverage

A narrow complete loop is more valuable than many unfinished subsystems.

Preferred:

```text
Markdown note
    → stable identity
    → indexed representation
    → evidenced relation to project
    → retrieved through Whimsical
    → source shown
    → rename/archive handled
    → state remains recoverable
```

Avoid:

```text
ten connectors
    but no reliable identity,
    no provenance,
    no recovery,
    and no useful retrieval.
```

---

## 4. Real failures guide optimization

Do not build distributed infrastructure, fine-tuning, complex graph algorithms, or universal ontology support based only on imagined future scale.

Use this cycle:

```text
build
→ measure
→ observe failure
→ isolate repeated problem
→ change architecture
→ migrate safely
→ add regression test
→ record ADR
```

---

## 5. Every phase must remain honest

Every public or internal status should distinguish:

```text
implemented
prototype
experimental
planned
long-term vision
```

The project should never describe future vision as current capability.

---

# Part II — Phase 0: Contracts, Boundaries, and Evaluation Baseline

## 6. Goal

Define the minimum stable contracts required so that Phase 1 components do not invent incompatible assumptions.

Phase 0 is not meant to fully design the future system.

It establishes the rules that should not be improvised separately by:

- Smriti,
- Whimsical,
- Obsidian,
- connectors,
- search,
- and background jobs.

---

## 7. Phase 0 scope

Define conceptual and initial versioned forms of:

1. `MemoryObject`
2. `SourceRecord`
3. `RepresentationRecord`
4. `RelationRecord`
5. `ProvenanceRecord`
6. `SnapshotManifest`
7. `ConnectorChangeEvent`
8. `SearchPlan`
9. `EvidenceBundle`
10. `MemoryPatch`
11. `MemoryPatchResult`
12. `AuditEvent`
13. `JobRecord`
14. `ObsidianSyncPatch`
15. migration metadata
16. retention profile
17. permission decision
18. benchmark case

---

## 8. Phase 0 decisions

The following must be selected clearly enough for implementation:

- canonical typed ID format,
- minimum object fields,
- lifecycle states,
- validity states,
- availability states,
- processing states,
- minimum provenance,
- initial relation vocabulary,
- source and representation rules,
- initial YAML ownership matrix,
- first backup format,
- first migration approach,
- first retrieval benchmark,
- and first security assumptions.

These decisions may later evolve through migrations.

---

## 9. Phase 0 evaluation baseline

Create small reviewed examples for:

- new object ingestion,
- file rename,
- file move,
- duplicate content,
- archive,
- source disconnection,
- reconnect,
- exact search,
- semantic search,
- project retrieval,
- relation evidence,
- deletion,
- and restore.

The benchmark should exist before major optimization begins.

---

## 10. Phase 0 completion gate

Phase 0 is complete when:

- the contracts are documented,
- ownership is unambiguous,
- all modules use the same terms,
- migrations are possible,
- and a small benchmark set exists.

Phase 0 should not turn into months of speculative design.

---

# Part III — Phase 1: Foundational Personal Memory Substrate

## 11. Goal

Prove that Smriti can register, preserve, relate, retrieve, and reconstruct real personal project memory across the first four sources:

```text
Filesystem
Obsidian
Git
GitHub
```

This is the foundational phase.

The project should not proceed to complex Dream, messaging, health, or broad multimodal ingestion before this loop works reliably.

---

## 12. Phase 1 source scope

### Filesystem

Initial support for:

- Markdown,
- text,
- PDF,
- common images,
- source code,
- and basic documents where practical.

### Obsidian

Support for:

- stable note IDs,
- Markdown body indexing,
- selected YAML synchronization,
- wikilinks,
- path history,
- archive/supersession state,
- and safe plugin-mediated updates.

### Git

Support for:

- repository identity,
- branches,
- commits,
- parent relationships,
- file history,
- selected diff summaries,
- and project links.

### GitHub

Support for:

- repository metadata,
- issues,
- pull requests,
- comments,
- releases,
- mutable provider state,
- and reconnect-safe source identity.

---

## 13. Phase 1 memory capabilities

Phase 1 should prove:

- stable IDs across moves and renames,
- source and representation separation,
- current state,
- basic historical path state,
- typed relations,
- relation evidence,
- provenance,
- content hashes,
- incremental indexing,
- object revisions,
- connector availability state,
- snapshot manifests,
- disconnection without immediate history loss,
- reconnect without duplication,
- export,
- backup,
- and rebuild.

---

## 14. Phase 1 search capabilities

Implement only:

- Instant,
- Quick,
- Standard.

### Instant

- exact ID,
- exact title,
- metadata,
- direct relation.

### Quick

- recent data,
- hybrid keyword/semantic retrieval,
- one-hop relations,
- short capsules.

### Standard

- project-aware retrieval,
- one- to two-hop bounded expansion,
- current evidence,
- selected historical context,
- provenance display.

Deep and Historical modes may remain prototypes or internal tests until version history and snapshot behavior are reliable.

---

## 15. Phase 1 interface scope

The first interface should prioritize:

- project view,
- search,
- object details,
- source location,
- relation explanation,
- connector health,
- snapshot state,
- and provenance.

It does not need to be the complete future Whimsical universal interface.

The Obsidian plugin should focus on:

- synchronization,
- ID handling,
- selected relation review,
- status,
- and opening full context.

---

## 16. Phase 1 non-goals

Do not include as mandatory:

- email,
- messages,
- calendar,
- health,
- finance,
- mass logs,
- universal media understanding,
- Dream/UltraThink,
- autonomous wiki compilation,
- fine-tuned personal model,
- multi-device sync,
- distributed infrastructure,
- enterprise tenancy,
- legal-grade claim analysis,
- or operating-system control.

---

## 17. Phase 1 proof loop

The phase should demonstrate:

```text
1. Detect a note, image, PDF, or repository.
2. Assign or reuse stable Smriti identity.
3. Record source and current revision.
4. Extract type-appropriate metadata.
5. Create deterministic or provisional relations.
6. Retrieve through Whimsical.
7. Show original source and provenance.
8. Rename or move the source.
9. Archive or disconnect it.
10. Reconnect or restore without duplication.
11. Delete or purge and verify lineage effects.
```

---

## 18. Phase 1 completion gate

Phase 1 is complete only when:

- ingestion is repeatable,
- identity is stable,
- source moves do not break memory,
- relations are explainable,
- retrieval is measurable,
- snapshots are honest,
- reconnect avoids duplication,
- backups restore correctly,
- and the system provides real daily value.

A visually impressive interface is not enough.

---

# Part IV — Phase 2: Whimsical Project Control Plane

## 19. Goal

Turn the foundational Smriti substrate into a coherent project-oriented interface.

Phase 2 proves that Whimsical can reconstruct and present project context without becoming a second memory database.

---

## 20. Phase 2 capabilities

Whimsical should provide:

- project workspaces,
- current project context,
- object browsing,
- timeline views,
- relation views,
- source inspection,
- connector views,
- snapshot views,
- relation review,
- description review,
- and search-plan inspection.

---

## 21. Search planning visibility

Users should be able to understand:

- selected search mode,
- included sources,
- date range,
- archived/snapshot inclusion,
- graph depth,
- model usage,
- token budget,
- and verification level.

This does not require exposing every low-level technical detail by default.

Use progressive disclosure.

---

## 22. Proposal review

Phase 2 should introduce review surfaces for:

- relation candidates,
- entity-match candidates,
- description refinements,
- conflicts,
- stale capsules,
- and memory-promotion suggestions.

The proposal workflow must use Smriti patches.

---

## 23. Deterministic nightly maintenance

Phase 2 may add:

- scheduled incremental indexing,
- snapshot compaction,
- retention jobs,
- stale-derived-state detection,
- and consistency checks.

This is not yet full Dream.

---

## 24. Phase 2 completion gate

Phase 2 is complete when:

- Whimsical clearly reconstructs project context,
- users can inspect why results appeared,
- proposal review is usable,
- Smriti remains independently operable,
- and the interface does not hide source authority or uncertainty.

---

# Part V — Phase 3: Bounded Consolidation and Dream

## 25. Goal

Add safe cognitive consolidation only after the graph contains enough useful real history.

Dream should not be implemented merely because the concept is attractive.

It should be introduced when:

- there are enough active objects,
- relationships have real evidence,
- retrieval benchmarks exist,
- and the user has reviewed enough proposals to judge quality.

---

## 26. Phase 3 capabilities

Introduce:

- Light consolidation,
- Standard Dream,
- bounded 14-day working set,
- selective 30-day extension,
- relation proposals,
- description refinement,
- contradiction candidates,
- stale-wiki detection,
- and project review summaries.

Deep Dream/UltraThink may remain manual and experimental.

---

## 27. Proposal safety

All Dream outputs must include:

- evidence,
- source revisions,
- model ID,
- prompt version,
- confidence,
- risk class,
- and approval requirement.

Dream must not:

- merge identities automatically,
- rewrite human notes,
- change privacy,
- resolve important contradictions,
- or delete memory.

---

## 28. Phase 3 evaluation

Measure:

- accepted relation proposals,
- rejected proposals,
- later reversals,
- description usefulness,
- contradiction usefulness,
- token cost,
- model-call cost,
- review burden,
- and retrieval improvement.

Dream should continue only if it measurably improves memory.

---

## 29. Phase 3 completion gate

Phase 3 is complete when:

- bounded jobs resume safely,
- proposals are traceable,
- review burden is acceptable,
- accepted outputs improve retrieval,
- and no cognitive path bypasses Smriti validation.

---

# Part VI — Phase 4: Rich Documents and Media

## 30. Goal

Expand Smriti beyond primarily textual and development-oriented memory.

Phase 4 introduces richer support for:

- PDFs,
- DOCX,
- slides,
- images,
- audio,
- and video.

---

## 31. Document capabilities

Add:

- page and section indexing,
- outlines,
- citation spans,
- table and figure references,
- document versions,
- and source-linked summaries.

---

## 32. Image capabilities

Add:

- normalized metadata,
- OCR,
- perceptual descriptions,
- contextual descriptions,
- thumbnails,
- project relations,
- and selective scene/object relationships.

Contextual descriptions must remain separate from visual descriptions.

---

## 33. Audio and video capabilities

Add:

- transcript,
- speaker or topic segmentation,
- scene/time windows,
- keyframes,
- and project/event relations.

Raw binary content remains in source storage unless policy requires snapshots.

---

## 34. Phase 4 non-goals

Do not require:

- perfect person recognition,
- unrestricted surveillance analysis,
- all-media scene understanding,
- or automatic long-term promotion of every media file.

---

## 35. Phase 4 completion gate

Phase 4 is complete when:

- rich media is searchable through appropriate representations,
- source timing/page provenance is preserved,
- binary files are not confused with embeddings,
- and media retrieval remains policy-aware.

---

# Part VII — Phase 5: Communication, Calendar, Tasks, and Historical Search

## 36. Goal

Add high-value personal and project context from:

- email,
- messages,
- calendar,
- tasks,
- and contacts.

This phase also matures Historical/Forensic search.

---

## 37. Communication model

Implement:

```text
message
→ thread
→ topic/time window
→ summary
→ decision/task/milestone
```

Do not create permanent full-depth graph objects for every low-value message unless a domain specifically requires it.

---

## 38. Calendar and task model

Add:

- event identity,
- participants,
- project links,
- outcomes,
- task state,
- dependencies,
- and state history.

Structured indexing should remain primary.

---

## 39. Historical search

Mature:

- version selection,
- snapshot reconstruction,
- recorded-time filtering,
- valid-time filtering,
- source availability,
- supersession,
- and historical graph state.

The user should be able to ask:

```text
What was known at this date?
What was current then?
What evidence was available?
What changed later?
```

---

## 40. Phase 5 completion gate

Phase 5 is complete when:

- communication data remains manageable,
- durable decisions can be promoted cleanly,
- calendar/tasks enrich project context,
- and historical answers distinguish past knowledge from present knowledge.

---

# Part VIII — Phase 6: High-Volume and Sensitive Data

## 41. Goal

Add selected support for:

- logs,
- telemetry,
- browser activity,
- health data,
- financial data,
- and high-frequency streams.

This phase requires stronger privacy, retention, and aggregation.

---

## 42. High-volume principle

The system should preserve:

```text
change
anomaly
episode
incident
pattern
```

rather than every repeated stable event forever.

---

## 43. Logs and telemetry

Add:

- raw rolling retention,
- signatures,
- aggregation,
- anomalies,
- incidents,
- and state transitions.

Do not embed routine logs.

---

## 44. Health and financial data

Require:

- encrypted local storage,
- explicit retention,
- structured analytics,
- restricted model access,
- and limited promotion.

Health interpretation must not be presented as diagnosis.

Financial streams should not be broadly embedded.

---

## 45. Browser and activity data

Use:

- short raw retention,
- research sessions,
- repeated-use signals,
- saved pages,
- and promoted conclusions.

Browsing history is sensitive and should not become default global context.

---

## 46. Phase 6 completion gate

Phase 6 is complete when:

- data volume remains bounded,
- sensitive data is isolated,
- raw retention works,
- aggregates remain useful,
- and deletion can be verified through derived lineage.

---

# Part IX — Phase 7: Mature Universal Interface and Agentic Control

## 47. Goal

Expand Whimsical into the mature primary interface described in the long-term vision.

This phase builds on a reliable memory substrate rather than trying to replace it.

---

## 48. Mature interface

Whimsical may provide dedicated views for:

- notes,
- documents,
- images,
- audio,
- video,
- code,
- repositories,
- messages,
- calendar,
- tasks,
- projects,
- graphs,
- timelines,
- logs,
- streams,
- connectors,
- models,
- skills,
- tools,
- agents,
- automations,
- permissions,
- and audit.

---

## 49. Skills, tools, and agents

Introduce capability contracts for:

- tool inputs,
- tool outputs,
- permissions,
- risk level,
- verification,
- and audit.

The execution flow remains:

```text
intent
→ plan
→ policy
→ approval
→ action
→ observation
→ verification
→ memory update
```

---

## 50. Operating-environment direction

Whimsical may eventually coordinate:

- applications,
- operating-system functions,
- local services,
- cloud tools,
- and device capabilities.

This must remain modular.

Whimsical should orchestrate capability providers rather than reimplement every application.

---

## 51. Phase 7 completion gate

Phase 7 is mature only when:

- actions are policy-governed,
- approvals are clear,
- outcomes are verified,
- audit is complete,
- memory updates remain traceable,
- and the universal interface does not bypass specialized source authority.

---

# Part X — Future Domain Expansion

## 52. Domain packs

After the core proves itself, domain packs may extend:

- object types,
- relations,
- evidence standards,
- workflows,
- retrieval rules,
- and evaluation.

Possible packs:

- software engineering,
- scientific research,
- legal research,
- organizational memory,
- authorized defensive security,
- personal learning,
- and simulation environments.

---

## 53. Legal research direction

Requires:

- claims,
- citation precision,
- jurisdiction,
- authority,
- temporal validity,
- source authenticity,
- and contradiction structure.

It should not be declared legal-grade merely because PDFs can be searched.

---

## 54. Defensive security direction

Requires:

- authorization scope,
- target ownership,
- test windows,
- evidence handling,
- action limits,
- and incident audit.

The system must not normalize unscoped offensive use.

---

## 55. Simulation direction

Requires:

- real/synthetic/simulated boundaries,
- scenario IDs,
- tenant isolation,
- policy scopes,
- and explicit non-merging rules.

Simulation output must not silently become real-world fact.

---

# Part XI — Cross-Phase Capabilities

## 56. Security grows in every phase

Security is not one late phase.

Every phase should improve:

- permissions,
- secret handling,
- prompt-injection resistance,
- audit,
- sandboxing,
- and deletion.

---

## 57. Evaluation grows in every phase

Each phase must add benchmarks for its own capabilities.

Examples:

### Phase 1

- identity,
- ingestion,
- rename,
- reconnect,
- retrieval.

### Phase 3

- proposal precision,
- acceptance,
- cost.

### Phase 4

- OCR/transcript retrieval,
- page/timestamp citation.

### Phase 5

- thread summarization,
- historical reconstruction.

### Phase 6

- aggregation,
- privacy,
- deletion.

### Phase 7

- action verification,
- policy enforcement,
- audit completeness.

---

## 58. Recovery grows in every phase

Every new durable representation must define:

- backup,
- rebuild,
- migration,
- deletion,
- and restore behavior.

---

## 59. Provenance grows in every phase

Every new derived capability must answer:

- what source was used,
- which revision,
- which model or algorithm,
- which policy,
- and how to invalidate it.

---

# Part XII — Phase Gates

## 60. Why gates are required

Phases should not advance merely because coding has started on later features.

A gate protects the system from layering new complexity over unstable foundations.

---

## 61. Gate categories

Each phase should pass:

1. functional gate,
2. correctness gate,
3. recovery gate,
4. security gate,
5. performance gate,
6. usability gate,
7. documentation gate.

---

## 62. Functional gate

The phase’s main user loop works end to end.

---

## 63. Correctness gate

The system handles:

- expected cases,
- edge cases,
- duplicates,
- changes,
- and failure states.

---

## 64. Recovery gate

The phase can be:

- backed up,
- restored,
- rebuilt,
- or migrated.

---

## 65. Security gate

Permissions, secrets, untrusted content, and destructive actions are controlled.

---

## 66. Performance gate

Latency, storage, tokens, and background work remain within defined limits.

---

## 67. Usability gate

The user can understand:

- what happened,
- why,
- what is current,
- and what needs review.

---

## 68. Documentation gate

The implemented behavior matches:

- current architecture docs,
- status documents,
- ADRs,
- and known limitations.

---

# Part XIII — Git and Milestone Discipline

## 69. Milestone workflow

Each phase or major milestone should begin from a clean main branch.

Suggested workflow:

```text
main
    ↓
feature/milestone branch
    ↓
small conventional commits
    ↓
tests and verification
    ↓
review against acceptance criteria
    ↓
merge
    ↓
annotated milestone tag
    ↓
changelog and status update
```

---

## 70. Commit discipline

Avoid:

- large uncommitted multi-feature changes,
- mixed refactors and features,
- silent schema changes,
- and history rewrites without explicit approval.

---

## 71. Migration discipline

Every schema change should include:

- migration,
- rollback or recovery plan,
- fixture,
- compatibility note,
- and ADR when architecturally meaningful.

---

## 72. Suggested milestone labels

Examples:

```text
v0.1-contracts
v0.2-filesystem
v0.3-obsidian
v0.4-git
v0.5-github
v0.6-search
v0.7-snapshots
v0.8-project-ui
v0.9-consolidation
v1.0-foundational-release
```

Exact versioning may change.

---

# Part XIV — Portfolio and Demonstration Direction

## 73. Strong portfolio proof

A convincing demo should show:

1. a note, image, repository, and commit receive stable IDs;
2. they are connected with visible evidence;
3. Instant and Standard search return different depth;
4. original evidence can be opened;
5. a file move preserves identity;
6. archive changes retrieval behavior;
7. connector disconnect freezes historical state;
8. reconnect reuses IDs without duplication;
9. token and latency metrics are visible;
10. deletion or purge updates derived state correctly.

---

## 74. What makes the project impressive

The project becomes strong when it demonstrates:

- architecture,
- reliability,
- provenance,
- temporal reasoning,
- system boundaries,
- data policies,
- retrieval evaluation,
- and secure orchestration.

The vision alone is not enough.

---

## 75. Honest positioning

Before implementation:

> A planned local-first memory and orchestration architecture.

After Phase 1:

> A working local-first memory substrate connecting Obsidian, filesystem, Git, and GitHub through stable identity, provenance, typed relationships, snapshots, and multi-depth retrieval.

After later phases, claims may expand only as capabilities are proven.

---

# Part XV — Explicitly Deferred Work

## 76. Deferred until justified

The following should not delay Phase 1:

- complete domain ontology,
- mass-scale graph storage,
- distributed event streaming,
- autonomous schema learning,
- fine-tuned personal models,
- organization tenancy,
- multi-device synchronization,
- universal media understanding,
- unrestricted automation,
- legal-grade research,
- surveillance-scale simulation,
- and operating-system control.

---

## 77. Why deferral is correct

Deferral prevents:

- scope collapse,
- unused abstractions,
- premature optimization,
- and false completion.

It also allows actual data and benchmarks to guide future architecture.

---

# Part XVI — Canonical Phase Summary

## 78. Phase map

```text
Phase 0
    Contracts, boundaries, evaluation baseline

Phase 1
    Filesystem + Obsidian + Git + GitHub
    Stable memory foundation
    Instant / Quick / Standard search

Phase 2
    Whimsical project control plane
    Review, provenance, connector and snapshot views

Phase 3
    Bounded consolidation and Dream
    Proposal-based cognitive improvement

Phase 4
    Rich documents and media
    PDF, images, audio, video

Phase 5
    Communication, calendar, tasks
    Historical / Forensic search

Phase 6
    High-volume and sensitive data
    Logs, telemetry, browser, health, finance

Phase 7
    Mature universal interface
    Skills, tools, agents, automations, OS capabilities
```

---

# Part XVII — Canonical Decisions

## 79. Final decisions

1. The project is built through gated vertical phases.
2. Phase 0 freezes only foundational contracts and evaluation baselines.
3. Phase 1 is limited to Filesystem, Obsidian, Git, and GitHub.
4. Phase 1 must prove identity, provenance, search, snapshots, reconnect, deletion, backup, and recovery.
5. Only Instant, Quick, and Standard search are required initially.
6. Whimsical’s complete universal interface is not required in Phase 1.
7. Phase 2 focuses on project control, inspection, and review.
8. Cognitive consolidation is deferred until enough real data and evaluation exist.
9. Dream is bounded, proposal-based, and introduced only after the substrate is trustworthy.
10. Rich media is a later expansion, not a foundation blocker.
11. Messaging and high-volume data require specialized retention and aggregation.
12. Historical search matures only after versions and snapshots are reliable.
13. Sensitive and high-volume sources require stronger privacy before integration.
14. Agents and OS-level control belong after memory, policy, and audit are mature.
15. Domain packs extend the core only after the universal foundation proves stable.
16. Every phase has functional, correctness, recovery, security, performance, usability, and documentation gates.
17. Git is used as a formal milestone system.
18. Migrations and ADRs accompany meaningful architectural changes.
19. Implementation claims must match verified capability.
20. Real failures and benchmarks, not imagination alone, determine future optimization.

---

# Final Direction

> **Whimsical and Smriti should begin as a trustworthy local-first memory substrate for Filesystem, Obsidian, Git, and GitHub. Once stable identity, provenance, relationships, snapshots, retrieval, deletion, and recovery are proven, Whimsical can grow into the project control plane, bounded consolidation can improve the memory graph, richer data types can be added, and policy-governed tools and agents can eventually operate over the same durable foundation.**
