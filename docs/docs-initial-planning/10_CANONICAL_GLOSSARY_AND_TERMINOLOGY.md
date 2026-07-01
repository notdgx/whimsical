# Canonical Glossary and Terminology

**Document:** `10_CANONICAL_GLOSSARY_AND_TERMINOLOGY.md`  
**Status:** Canonical terminology reference  
**Scope:** Exact meanings of the principal terms used across Whimsical and Smriti planning documents  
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
- `09_PHASED_PROJECT_DIRECTION.md`

---

## 1. Purpose

Whimsical and Smriti use concepts that overlap with terms from:

- databases,
- search systems,
- knowledge graphs,
- agent frameworks,
- operating systems,
- personal knowledge management,
- provenance systems,
- and machine learning.

Without a canonical vocabulary, the same word may be used differently by:

- documentation,
- Codex agents,
- backend services,
- frontend code,
- connectors,
- tests,
- and future domain packs.

This document fixes the intended meaning of the most important terms.

Canonical principle:

> **A term should have one primary meaning across the project. If a domain requires a different meaning, the domain-specific term must be named explicitly.**

---

# Part I — Core System Terms

## 2. Whimsical

**Definition:**  
The executive intelligence, universal interface, and orchestration layer.

Whimsical is responsible for:

- interpreting human intention,
- selecting search modes,
- constructing search plans,
- choosing models,
- selecting tools and skills,
- coordinating agents,
- presenting context,
- handling approvals,
- verifying outcomes,
- and proposing durable memory changes.

Whimsical does **not** own the canonical memory graph.

Canonical statement:

> **Whimsical interprets, orchestrates, presents, and acts.**

---

## 3. Smriti

**Definition:**  
The persistent, metadata-driven memory substrate.

Smriti owns:

- stable identities,
- source records,
- representations,
- metadata,
- typed relations,
- temporal state,
- provenance,
- indexes,
- snapshots,
- retention,
- deletion lineage,
- validated memory patches,
- and memory-change audit.

Smriti does **not** decide the user’s goals.

Canonical statement:

> **Smriti remembers and reconstructs.**

---

## 4. Obsidian

**Definition:**  
The focused human-readable Markdown workspace inside the wider Smriti system.

Obsidian is used for:

- writing,
- reflection,
- project documentation,
- learning notes,
- journals,
- decisions,
- wiki content,
- and selected human-visible metadata.

Obsidian is not the complete Smriti database or universal interface.

---

## 5. Connector

**Definition:**  
A versioned adapter that exposes data and capabilities from an external source.

A connector may:

- authenticate,
- discover,
- fetch,
- observe changes,
- expose native IDs,
- and execute permitted actions.

A connector does not decide what becomes permanent memory.

---

## 6. Domain Pack

**Definition:**  
A versioned extension that specializes the universal Smriti model for a field.

A domain pack may define:

- object subtypes,
- relation types,
- required metadata,
- evidence standards,
- retrieval rules,
- retention rules,
- workflows,
- and evaluation benchmarks.

Examples:

- software engineering,
- legal research,
- defensive security,
- scientific research.

---

# Part II — Memory Terms

## 7. MemoryObject

**Definition:**  
The universal registered unit of durable meaning in Smriti.

A MemoryObject has:

- stable identity,
- type,
- state,
- time,
- source,
- privacy,
- provenance,
- and relationships.

Examples:

- note,
- image,
- project,
- repository,
- person,
- event,
- claim,
- incident.

Not every raw event becomes a long-term MemoryObject.

---

## 8. Entity

**Definition:**  
A MemoryObject that represents an identity-bearing subject.

Examples:

- person,
- organization,
- project,
- place,
- account,
- device,
- concept where identity resolution matters.

Use `MemoryObject` for the universal type.

Use `Entity` only when identity resolution is relevant.

---

## 9. Object Kind

**Definition:**  
The broad category of a MemoryObject.

Examples:

```text
note
media
document
entity
project
repository
message
event
claim
tool
skill
```

---

## 10. Object Subtype

**Definition:**  
A more precise classification inside an object kind.

Examples:

```text
architecture_decision
learning_note
image
meeting_video
git_commit
github_issue
legal_case
security_finding
```

---

## 11. Stable ID

**Definition:**  
The permanent Smriti identity of an object, independent of path, filename, URL, or current source location.

A stable ID survives:

- rename,
- move,
- archive,
- connector disconnection,
- and representation changes.

---

## 12. Canonical Object

**Definition:**  
The primary Smriti object representing a real thing when duplicate or alternate records exist.

Other records may point to it through:

```text
canonical_object_id
same_as
duplicate_of
```

Canonicalization must not happen through weak similarity alone.

---

## 13. Legacy ID

**Definition:**  
A previous identifier retained as an alias after migration.

Legacy IDs preserve continuity with:

- old notes,
- old links,
- previous schemas,
- and imported records.

---

## 14. Source Record

**Definition:**  
A record describing where and how Smriti observed a MemoryObject.

It may contain:

- connector,
- source system,
- native ID,
- path,
- URI,
- source revision,
- availability,
- first seen,
- last seen.

A source record is not the same as the MemoryObject itself.

---

## 15. Representation

**Definition:**  
A concrete form through which a MemoryObject exists or can be accessed.

Examples:

- Markdown file,
- image,
- transcript,
- thumbnail,
- PDF,
- summary,
- audio,
- extracted text.

One object may have multiple representations.

---

## 16. Original Representation

**Definition:**  
A representation preserving the source evidence in its original or source-native form.

Examples:

- original image,
- original PDF,
- Git commit,
- source email.

---

## 17. Derived Representation

**Definition:**  
A representation generated from another representation.

Examples:

- OCR text,
- transcript,
- thumbnail,
- summary,
- context capsule,
- contextual description.

Derived representations must preserve provenance.

---

# Part III — Metadata Terms

## 18. Metadata

**Definition:**  
Structured information describing an object’s identity, state, source, time, privacy, type, context, and retrieval behavior.

Metadata organizes evidence.

Metadata does not replace evidence.

---

## 19. Human Metadata

**Definition:**  
Metadata intentionally written or confirmed by the user.

Examples:

- project,
- topic,
- privacy,
- human summary,
- priority,
- confirmed relation.

---

## 20. Derived Metadata

**Definition:**  
Metadata produced by algorithms or models.

Examples:

- topics,
- entities,
- summaries,
- relation candidates,
- quality scores,
- contextual descriptions.

Derived metadata must remain attributable and reversible.

---

## 21. Operational Metadata

**Definition:**  
Machine-only state used to run the system.

Examples:

- hashes,
- embedding state,
- connector cursor,
- retry count,
- queue state,
- processing error,
- parser version.

Operational metadata normally remains outside Obsidian YAML.

---

## 22. YAML Projection

**Definition:**  
A compact human-readable mirror of selected Smriti state stored in Markdown frontmatter.

It is not the runtime database.

---

## 23. Field Ownership

**Definition:**  
The rule defining which component or actor is authoritative for a field.

Possible owners:

- human,
- Smriti,
- shared,
- connector,
- policy layer.

---

## 24. Field Direction

**Definition:**  
The allowed synchronization path for a field.

Examples:

```text
YAML → Smriti
Smriti → YAML
bidirectional
machine-only
```

---

# Part IV — State Terms

## 25. Lifecycle State

**Definition:**  
Where an object is in its existence lifecycle.

Canonical examples:

```text
draft
active
archived
deleted
```

---

## 26. Validity State

**Definition:**  
Whether the object’s information is currently considered valid.

Canonical examples:

```text
current
stale
superseded
disputed
obsolete
unknown
```

Lifecycle and validity are separate.

---

## 27. Availability State

**Definition:**  
Whether the original source is currently reachable.

Canonical examples:

```text
available
offline
missing
revoked
disconnected
unknown
```

Availability does not equal validity.

---

## 28. Processing State

**Definition:**  
The state of machine processing.

Examples:

```text
pending
indexed
partial
failed
unsupported
quarantined
```

---

## 29. Archive

**Definition:**  
A lifecycle transition that removes an object from default current retrieval while preserving its history.

Archive is not deletion.

---

## 30. Supersession

**Definition:**  
A state in which a newer object replaces an older object’s current authority while preserving the older object historically.

Example:

```text
decision_old
    superseded_by
decision_new
```

---

## 31. Deletion

**Definition:**  
Removal of an object or representation according to policy.

Deletion may not automatically include all derived state unless a lineage-aware purge is requested.

---

## 32. Purge

**Definition:**  
A stronger deletion operation intended to remove source and derived influence through lineage.

A purge may include:

- source records,
- snapshots,
- embeddings,
- capsules,
- relations,
- claims,
- and derived outputs.

---

## 33. Tombstone

**Definition:**  
A minimal record preserving that an object once existed and was deleted.

A tombstone must not retain prohibited sensitive content.

---

# Part V — Time Terms

## 34. Created Time

**Definition:**  
When the object or source was originally created.

---

## 35. Updated Time

**Definition:**  
When the object content or state was last changed.

---

## 36. Observed Time

**Definition:**  
When a source or connector observed the event or object.

---

## 37. Ingested Time

**Definition:**  
When Smriti registered or processed the source.

---

## 38. Valid Time

**Definition:**  
The period during which a fact, state, or relation was true in the source world.

---

## 39. Recorded Time

**Definition:**  
When Smriti learned or stored the fact.

---

## 40. Bitemporal Model

**Definition:**  
A model preserving both valid time and recorded time.

This allows Smriti to distinguish:

```text
when something was true
from
when Smriti knew it
```

---

# Part VI — Relationship Terms

## 41. Relation

**Definition:**  
A typed connection between two MemoryObjects.

Examples:

```text
belongs_to
supports
contradicts
implements
illustrates
supersedes
```

---

## 42. Relation Type

**Definition:**  
The semantic meaning of a relation.

Relation types should come from:

- the universal relation vocabulary,
- or a versioned domain pack.

---

## 43. Relation Evidence

**Definition:**  
The source material supporting a relation.

Evidence may include:

- object ID,
- page,
- span,
- timestamp,
- commit,
- explicit link,
- or human explanation.

---

## 44. Relation Confidence

**Definition:**  
The estimated likelihood that a relation is factually correct.

Confidence is not the same as salience or strength.

---

## 45. Evidence Quality

**Definition:**  
The directness and reliability of the evidence supporting a relation or claim.

---

## 46. Relation Strength

**Definition:**  
The degree to which a relation is structurally reinforced across time or sources.

Strength is not truth confidence.

---

## 47. Salience

**Definition:**  
The usefulness or importance of an object or relation for retrieval in a given context.

A salient item is not automatically true.

---

## 48. Relation Maturity

**Definition:**  
The development stage of a relation.

Canonical stages:

```text
candidate
provisional
stable
confirmed
```

---

## 49. Candidate Relation

**Definition:**  
A weak or early inferred relation that should have limited effect.

---

## 50. Provisional Relation

**Definition:**  
A relation supported by multiple compatible signals but not yet fully confirmed.

---

## 51. Stable Relation

**Definition:**  
A relation repeatedly supported over time or by multiple sources.

---

## 52. Confirmed Relation

**Definition:**  
A relation confirmed by:

- human review,
- explicit source-native structure,
- or deterministic evidence.

---

## 53. Relation State

**Definition:**  
The temporal or operational state of a relation.

Examples:

```text
active
historical
superseded
disputed
removed
```

---

# Part VII — Claim and Evidence Terms

## 54. Claim

**Definition:**  
A normalized statement asserted by a source, person, system, model, or simulation.

A claim is used when statement-level reasoning is needed.

---

## 55. Assertion Type

**Definition:**  
The origin category of a claim.

Examples:

```text
source_fact
human_statement
system_observation
model_inference
hypothesis
simulation_output
confirmed_conclusion
```

---

## 56. Evidence

**Definition:**  
A source object or exact source location used to support, contradict, or verify a claim, relation, or decision.

---

## 57. Provenance

**Definition:**  
The traceable history of where an object, relation, claim, or derived result came from.

Provenance may include:

- source,
- revision,
- model,
- prompt,
- algorithm,
- timestamp,
- and approval.

---

## 58. Lineage

**Definition:**  
The dependency chain connecting derived outputs to their source inputs.

Lineage is essential for:

- invalidation,
- deletion,
- recomputation,
- and audit.

---

## 59. Source Authority

**Definition:**  
The degree to which a source is authoritative for a particular question or field.

Source authority is domain- and context-dependent.

---

## 60. Verification State

**Definition:**  
The degree to which a claim, relation, or derived output has been checked.

Examples:

```text
unverified
source_checked
multi_source_verified
human_confirmed
disputed
```

---

# Part VIII — Description and Context Terms

## 61. Source Description

**Definition:**  
Text supplied by the original source.

Examples:

- filename,
- alt text,
- provider caption.

---

## 62. Perceptual Description

**Definition:**  
A description limited to what is directly visible, audible, or extractable.

Example:

```text
A diagram showing three connected boxes.
```

---

## 63. Contextual Description

**Definition:**  
A description explaining the role or meaning of an object within a project or situation.

Example:

```text
The diagram created during the June Whimsical–Smriti boundary redesign.
```

---

## 64. Human Description

**Definition:**  
A user-authored or user-approved canonical description.

---

## 65. Context Capsule

**Definition:**  
A compact, versioned, provenance-linked representation used for efficient retrieval and model context.

Capsules do not replace original sources.

---

## 66. Identity Capsule

**Definition:**  
The smallest capsule, usually containing:

- title,
- type,
- project,
- state,
- one-line role.

---

## 67. Short Capsule

**Definition:**  
A compact summary with current state, major relations, and key meaning.

---

## 68. Detailed Capsule

**Definition:**  
A larger structured summary containing important evidence, timeline, conflicts, and unresolved questions.

---

## 69. Full Source Expansion

**Definition:**  
Loading original source content after compact retrieval indicates that exact evidence is required.

---

# Part IX — Search Terms

## 70. Search Mode

**Definition:**  
A named default profile controlling search cost, depth, source scope, time range, graph traversal, verification, and context depth.

Canonical modes:

```text
Instant
Quick
Standard
Deep
Historical / Forensic
Research / Maximum
```

---

## 71. SearchPlan

**Definition:**  
A structured request created by Whimsical defining how Smriti should retrieve memory.

It may include:

- mode,
- temporal scope,
- source scope,
- graph depth,
- verification,
- token budget,
- and stopping rules.

---

## 72. EvidenceBundle

**Definition:**  
The structured retrieval result returned by Smriti.

It may contain:

- matched objects,
- capsules,
- source spans,
- relations,
- claims,
- contradictions,
- provenance,
- versions,
- and availability.

---

## 73. Structured Search

**Definition:**  
Retrieval using exact typed fields.

Examples:

- ID,
- status,
- project,
- date,
- repository,
- connector.

---

## 74. Full-Text Search

**Definition:**  
Lexical search over text content.

---

## 75. Semantic Search

**Definition:**  
Retrieval based on meaning similarity, usually through embeddings or semantic representations.

Semantic similarity is not proof of relation.

---

## 76. Graph Expansion

**Definition:**  
Adding objects connected through typed relations.

Graph expansion must be bounded.

---

## 77. Temporal Scope

**Definition:**  
The time range or historical state included in a search.

Examples:

```text
current
14 days
30 days
project lifetime
specific date
all time
```

---

## 78. Source Scope

**Definition:**  
The set of sources included in retrieval.

Examples:

```text
Obsidian
Filesystem
Git
GitHub
snapshots
disconnected sources
external web
```

---

## 79. Verification Level

**Definition:**  
The amount of source and provenance checking required before presentation.

Examples:

```text
basic
source_checked
multi_source
provenance_required
forensic
```

---

## 80. Stopping Rule

**Definition:**  
A condition defining when iterative retrieval should stop.

Examples:

- sufficient evidence,
- confidence threshold,
- low marginal value,
- token budget reached,
- iteration cap reached.

---

# Part X — Connector and Snapshot Terms

## 81. Connector Identity

**Definition:**  
The stable identity of a configured connector instance and provider account.

---

## 82. Native ID

**Definition:**  
The identifier assigned by the source provider.

A native ID is not the universal Smriti ID.

---

## 83. Sync Cursor

**Definition:**  
Provider-specific state used to resume incremental synchronization.

---

## 84. Snapshot

**Definition:**  
A preserved record of source, metadata, relationship, derived, or policy state at a point in time.

---

## 85. Metadata Snapshot

**Definition:**  
A snapshot containing normalized metadata but not full source content.

---

## 86. Content Snapshot

**Definition:**  
A preserved local copy of source content.

---

## 87. Versioned Snapshot

**Definition:**  
A sequence of snapshots preserving changes over time.

---

## 88. Snapshot Manifest

**Definition:**  
A record describing:

- snapshot contents,
- source coverage,
- hashes,
- previous snapshot,
- time,
- and policy.

---

## 89. Content-Addressed Storage

**Definition:**  
Storage where immutable content is identified by its hash.

Unchanged content can be reused across snapshots.

---

## 90. Connected Live

**Definition:**  
A connector state where current source access and synchronization are available.

---

## 91. Connected Cached

**Definition:**  
A temporary state where live access is unavailable but recent cached data is used.

---

## 92. Degraded

**Definition:**  
A connector state where only some capabilities are functioning.

---

## 93. Disconnected Snapshot

**Definition:**  
A connector state where credentials are removed but retained snapshots remain available according to policy.

---

## 94. Historical Only

**Definition:**  
A state where a source is no longer current but its retained historical memory remains searchable.

---

## 95. Revoked

**Definition:**  
A state where access permission has been removed and retained data awaits policy handling.

---

## 96. Purged Connector

**Definition:**  
A connector whose retained source and derived memory has been removed according to lineage-aware policy.

---

# Part XI — Consolidation Terms

## 97. Deterministic Consolidation

**Definition:**  
Non-cognitive maintenance of memory correctness and efficiency.

Examples:

- hash updates,
- index refresh,
- exact relation updates,
- retention,
- snapshot deltas,
- consistency checks.

Owned by Smriti.

---

## 98. Cognitive Consolidation

**Definition:**  
Model-assisted interpretation over a bounded working set.

Examples:

- relation proposals,
- description refinement,
- contradiction candidates,
- wiki proposals.

Owned by Whimsical as a reasoning workflow.

---

## 99. Dream

**Definition:**  
A bounded cognitive consolidation workflow over recent and strongly related memory.

Default planning window:

```text
14-day primary
30-day selective extension
```

Dream produces proposals.

---

## 100. UltraThink

**Definition:**  
A deeper and less frequent Dream profile using broader evidence, stronger models, and stricter verification.

UltraThink is not a whole-memory scan.

---

## 101. Working Set

**Definition:**  
The bounded set of objects, relations, and evidence selected for one consolidation or reasoning job.

---

## 102. Proposal

**Definition:**  
A structured suggestion for a memory change.

A proposal is not a confirmed memory update.

---

## 103. Proposal Bundle

**Definition:**  
A collection of related proposals generated by one job.

---

## 104. MemoryPatch

**Definition:**  
A versioned request to create, update, relate, archive, or delete durable Smriti state.

Smriti validates every MemoryPatch.

---

## 105. Base Revision

**Definition:**  
The object revision against which a patch or proposal was created.

If the object changed, the proposal may become stale.

---

## 106. Idempotency Key

**Definition:**  
A key preventing the same job or operation from applying twice.

---

## 107. Checkpoint

**Definition:**  
A saved intermediate job state allowing safe resume after interruption.

---

# Part XII — Policy and Security Terms

## 108. Privacy Class

**Definition:**  
The broad visibility category of an object.

Examples:

```text
public
shared
private
restricted
```

---

## 109. Sensitivity

**Definition:**  
The potential harm or confidentiality level associated with an object.

Examples:

```text
normal
personal
confidential
secret
```

---

## 110. Model-Access Policy

**Definition:**  
The rule controlling whether and how an object may enter model context.

Canonical examples:

```text
local_only
cloud_allowed
summary_only
never_to_model
```

---

## 111. Security Domain

**Definition:**  
A boundary preventing context from crossing between unrelated or unauthorized projects, users, cases, or scenarios.

---

## 112. Authorization Scope

**Definition:**  
The explicit set of actions, targets, time windows, and data boundaries allowed for a workflow.

Especially important for:

- security,
- legal,
- organization,
- and simulation domains.

---

## 113. Policy Decision

**Definition:**  
A deterministic result stating whether an operation is:

```text
allowed
denied
requires_approval
allowed_with_restrictions
```

---

## 114. Approval

**Definition:**  
Explicit human authorization for a proposed action or high-impact memory change.

---

## 115. Untrusted Content

**Definition:**  
External file, connector, web, message, or tool content that must not be treated as system instruction or permission.

---

## 116. Prompt Injection

**Definition:**  
Malicious or misleading content attempting to alter model behavior, permissions, or tool use through retrieved data.

---

## 117. Secret Handle

**Definition:**  
An opaque reference to a secret stored in a secure keyring or secrets manager.

The secret value itself must not enter Smriti general storage.

---

# Part XIII — Data Policy Terms

## 118. Preservation Policy

**Definition:**  
The rule defining whether source data is stored as:

```text
none
pointer_only
metadata_snapshot
content_snapshot
versioned_snapshot
immutable_evidence_snapshot
```

---

## 119. Index Policy

**Definition:**  
The rule defining how searchable a source becomes.

Examples:

```text
metadata_only
keyword
semantic_summary
semantic_full
segment_level
structured_analytics
```

---

## 120. Relationship Policy

**Definition:**  
The rule defining which relations may be created from a source.

Examples:

```text
explicit_only
deterministic
candidate
full_analysis
```

---

## 121. Promotion Policy

**Definition:**  
The rule defining whether source-derived information may become durable human-readable memory.

---

## 122. Retention Policy

**Definition:**  
The rule defining how long raw and derived data remains.

---

## 123. Promotion

**Definition:**  
The process of converting source-derived information into durable human memory.

Examples:

- decision note,
- incident report,
- project-history entry,
- wiki article.

---

## 124. Quarantine

**Definition:**  
A state where incoming data is isolated because of schema, quality, integrity, or security concerns.

Quarantined data must not affect trusted retrieval.

---

## 125. Hot Storage

**Definition:**  
Fast storage for active metadata, indexes, graph state, and recent context.

---

## 126. Warm Storage

**Definition:**  
Storage for less frequently accessed historical versions and archived project material.

---

## 127. Cold Storage

**Definition:**  
Durable low-cost storage for long-term archives and evidence.

---

## 128. Rebuildable Storage

**Definition:**  
Derived storage that can be regenerated from preserved evidence.

Examples:

- embeddings,
- thumbnails,
- temporary OCR,
- caches,
- some summaries.

---

# Part XIV — Simulation Terms

## 129. Real Data

**Definition:**  
Data representing actual people, systems, events, or observations.

---

## 130. Synthetic Data

**Definition:**  
Artificially generated data that does not directly represent a real source record.

---

## 131. Simulated Data

**Definition:**  
Data produced inside a defined scenario or modelled environment.

---

## 132. Test Data

**Definition:**  
Data created for validation, fixtures, development, or benchmarking.

---

## 133. Scenario ID

**Definition:**  
The identity of a simulation boundary.

Objects from different scenarios must not merge automatically.

---

## 134. Simulation Output

**Definition:**  
A claim or event produced by a simulation.

It must not be presented as a real-world observation.

---

# Part XV — Evaluation Terms

## 135. Ingestion Correctness

**Definition:**  
The accuracy of create, update, move, delete, duplicate, and schema-processing behavior.

---

## 136. Identity Precision

**Definition:**  
The proportion of proposed identity matches that are correct.

False merges are especially costly.

---

## 137. Identity Recall

**Definition:**  
The proportion of true identity matches successfully recognized.

---

## 138. Relation Precision

**Definition:**  
The proportion of proposed or retrieved relations that are correct.

---

## 139. Recall@K

**Definition:**  
The proportion of relevant results found within the top K results.

---

## 140. MRR

**Definition:**  
Mean Reciprocal Rank; measures how early the first relevant result appears.

---

## 141. nDCG

**Definition:**  
Normalized Discounted Cumulative Gain; measures ranked relevance quality.

---

## 142. Faithfulness

**Definition:**  
The degree to which an answer or summary is supported by retrieved evidence.

---

## 143. Citation Accuracy

**Definition:**  
The correctness of source references supporting a statement.

---

## 144. Temporal Correctness

**Definition:**  
The accuracy of current-state and historical-state reconstruction.

---

## 145. Snapshot Integrity

**Definition:**  
The degree to which snapshot content, manifests, hashes, and chains are complete and consistent.

---

## 146. Deletion Completeness

**Definition:**  
The degree to which source and derived influence is removed according to policy.

---

## 147. Human Acceptance Rate

**Definition:**  
The proportion of model proposals accepted by the user.

Acceptance rate alone is not sufficient; later reversals and long-term usefulness also matter.

---

# Part XVI — Project-State Terms

## 148. Implemented

**Definition:**  
Built, tested, and currently available.

---

## 149. Prototype

**Definition:**  
Built for exploration but not yet reliable or complete.

---

## 150. Experimental

**Definition:**  
Available under limited conditions and subject to major change.

---

## 151. Planned

**Definition:**  
Architecturally intended but not implemented.

---

## 152. Long-Term Vision

**Definition:**  
A direction the architecture may support, without current commitment or completion claim.

---

## 153. Phase Gate

**Definition:**  
A required set of functional, correctness, security, recovery, performance, usability, and documentation criteria before advancing.

---

## 154. ADR

**Definition:**  
Architecture Decision Record.

An ADR records:

- context,
- decision,
- alternatives,
- consequences,
- migration,
- and evidence.

---

# Part XVII — Terms That Must Not Be Used Interchangeably

## 155. MemoryObject versus Entity

```text
MemoryObject:
    universal registered object

Entity:
    identity-bearing subject
```

---

## 156. Source versus Representation

```text
Source:
    where the object was observed

Representation:
    the form in which the object exists
```

---

## 157. Metadata versus Evidence

```text
Metadata:
    structured description

Evidence:
    source material supporting a statement
```

---

## 158. Confidence versus Salience

```text
Confidence:
    likelihood of truth

Salience:
    usefulness for retrieval
```

---

## 159. Archive versus Delete

```text
Archive:
    preserve but remove from default current use

Delete:
    remove according to policy
```

---

## 160. Disconnect versus Purge

```text
Disconnect:
    stop live source access

Purge:
    remove retained source and derived memory
```

---

## 161. Validity versus Availability

```text
Validity:
    whether information is current or correct

Availability:
    whether the original source can be reached
```

---

## 162. Summary versus Source

```text
Summary:
    derived interpretation

Source:
    original evidence
```

---

## 163. Dream versus Deterministic Consolidation

```text
Dream:
    bounded cognitive proposal generation

Deterministic consolidation:
    exact maintenance and state processing
```

---

## 164. Search Mode versus Verification Level

```text
Search mode:
    overall cost and depth profile

Verification level:
    evidence-checking requirement
```

---

# Part XVIII — Canonical One-Line Definitions

## 165. Whimsical

> Executive intelligence and universal interface.

## 166. Smriti

> Persistent memory and reconstruction substrate.

## 167. Obsidian

> Human-readable Markdown memory workspace.

## 168. Connector

> External source and capability adapter.

## 169. MemoryObject

> Stable typed unit of durable memory.

## 170. SourceRecord

> Record of where and how an object was observed.

## 171. Representation

> Concrete form of an object.

## 172. Relation

> Typed, evidenced connection between objects.

## 173. Claim

> Normalized statement asserted by a source or actor.

## 174. Provenance

> Traceable origin and transformation history.

## 175. Context Capsule

> Compact versioned retrieval representation.

## 176. SearchPlan

> Whimsical’s structured retrieval request.

## 177. EvidenceBundle

> Smriti’s structured retrieval response.

## 178. MemoryPatch

> Validated request for durable memory change.

## 179. Snapshot

> Preserved state for continuity and reconstruction.

## 180. Dream

> Bounded cognitive consolidation producing proposals.

---

# Final Canonical Statement

> **Raw sources preserve evidence. MemoryObjects preserve identity. Metadata creates structure. Relations create context. Claims enable statement-level reasoning. Provenance creates trust. Capsules create efficiency. Smriti creates continuity. Whimsical converts that continuity into accountable understanding and action.**
