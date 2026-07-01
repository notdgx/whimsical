# Connector Data and Snapshot Vision

**Document:** `04_CONNECTOR_DATA_AND_SNAPSHOT_VISION.md`  
**Status:** Canonical planning decision  
**Scope:** Connector responsibilities, source-data categories, ingestion policy, preservation, indexing, promotion, snapshots, disconnection, reconnection, data quality, and integration with Smriti  
**Depends on:**  
- `00_REVISED_PROJECT_VISION.md`  
- `01_WHIMSICAL_SMRITI_SYSTEM_BOUNDARY.md`  
- `02_OBSIDIAN_SMRITI_RELATIONSHIP.md`  
- `03_METADATA_AND_MEMORY_OBJECT_MODEL.md`

---

## 1. Purpose

Connectors allow Whimsical and Smriti to interact with information that exists outside the Obsidian vault and outside Smriti's own storage.

Examples include:

- filesystem,
- Obsidian,
- Git,
- GitHub,
- browser,
- email,
- messages,
- calendar,
- cloud drives,
- media libraries,
- logs,
- application events,
- and future domain-specific systems.

Connectors must not simply dump all source data into:

- Obsidian,
- the Smriti graph,
- the vector index,
- or permanent storage.

Different sources produce different kinds of data.

Examples:

```text
Image
    bounded durable artifact

Git commit
    structured historical event

Email thread
    important but rapidly accumulating conversation

Application log
    high-volume, mostly low-value repetition

Sensor stream
    continuous time-series data

PDF
    durable semantic document
```

The connector architecture must therefore separate:

- source access,
- source identity,
- data normalization,
- preservation,
- indexing,
- relationship creation,
- promotion into human memory,
- retention,
- and disconnection behavior.

Canonical principle:

> **Connectors observe and expose external systems. Smriti decides what becomes memory, what remains a source reference, what is indexed, what is summarized, what expires, and what is ignored.**

---

# Part I — Connector Role

## 2. Connectors are adapters, not memory authorities

A connector may:

- authenticate with an external source,
- discover records,
- fetch records,
- detect changes,
- expose source-native IDs,
- expose capabilities,
- create snapshots or deltas,
- and execute permitted source actions.

A connector must not independently decide:

- what becomes permanent memory,
- which relationships are trusted,
- which source is authoritative across the whole graph,
- which content should be promoted into Markdown,
- or how long every record should be retained.

Those decisions belong to Smriti's policy and memory layers.

---

## 3. Connector relationship to Whimsical

Whimsical may:

- let the user connect or disconnect a source,
- choose when a connector should be queried,
- select a connector for a workflow,
- show connector status,
- display connector records,
- request an action,
- and present approvals.

Whimsical does not own the connector's durable synchronization state.

Smriti stores:

- connector identity,
- source-account identity,
- sync cursors,
- snapshot manifests,
- source-record identity mappings,
- availability state,
- retention state,
- and connector-derived memory.

---

## 4. Connector relationship to Smriti

The flow is:

```text
External source
        ↓
Connector
        ↓
Source records and change events
        ↓
Smriti ingress validation
        ↓
Normalization and identity resolution
        ↓
Policy decision
        ↓
Preserve / index / summarize / relate / aggregate / expire / ignore
        ↓
Smriti object graph and indexes
```

The connector supplies source facts.

Smriti controls memory consequences.

---

# Part II — Connector Contract

## 5. Conceptual connector capabilities

A connector should conceptually support some or all of:

```text
health()
capabilities()
discover()
snapshot()
changes_since(cursor)
fetch(native_id)
resolve(native_id)
execute(action, parameters)
disconnect()
```

The exact protocol may evolve, but the logical responsibilities should remain stable.

---

## 6. Connector manifest

Each connector should declare:

- connector ID,
- connector type,
- schema version,
- source provider,
- supported object types,
- read capabilities,
- action capabilities,
- required permissions,
- data policies,
- snapshot support,
- retention defaults,
- disconnection behavior,
- privacy defaults,
- and known limitations.

Example conceptual manifest:

```yaml
connector:
  id: github-personal
  type: github
  schema_version: 1

reads:
  - repositories
  - issues
  - pull_requests
  - comments
  - releases

actions:
  - create_issue
  - comment

privacy:
  default: private
  model_access: local_only
```

---

## 7. Connector mapping

A connector should map provider-native records into normalized Smriti object types.

Example:

```yaml
github_issue:
  kind: task
  subtype: github_issue

  fields:
    title: title
    native_id: node_id
    created_at: created_at
    updated_at: updated_at
    state: state
```

Mapping must remain versioned.

Provider-specific fields may remain in source metadata without entering the universal core.

---

# Part III — Five Decisions for Every Data Type

## 8. Preserve policy

Defines whether source content should be locally retained.

Possible values:

```text
none
pointer_only
metadata_snapshot
content_snapshot
versioned_snapshot
```

### `none`

No durable local source copy.

### `pointer_only`

Smriti stores only enough information to locate the original source.

### `metadata_snapshot`

Smriti preserves normalized metadata but not full content.

### `content_snapshot`

Smriti preserves a local source copy.

### `versioned_snapshot`

Smriti preserves content changes over time.

---

## 9. Index policy

Defines how searchable the data should become.

Possible values:

```text
not_indexed
metadata_only
keyword
semantic_summary
semantic_full
segment_level
```

### `metadata_only`

Search by:

- title,
- date,
- source,
- project,
- participants,
- state,
- type.

### `semantic_summary`

Only a compact capsule or summary is embedded.

### `semantic_full`

Substantial content is semantically indexed.

### `segment_level`

Documents, videos, or conversations are indexed by page, section, scene, or time window.

---

## 10. Relationship policy

Defines how source data may enter the graph.

Possible values:

```text
none
explicit_only
deterministic
candidate_relations
full_relation_analysis
```

### `explicit_only`

Only source-native or user-declared links.

### `deterministic`

Relations derived from exact source structure.

Examples:

```text
commit belongs_to repository
message replies_to message
issue belongs_to repository
```

### `candidate_relations`

Semantic or contextual relationships may be proposed.

### `full_relation_analysis`

Used only for high-value, bounded objects and workflows.

---

## 11. Promotion policy

Defines whether connector data may become durable human memory.

Possible values:

```text
never
manual_only
suggest_only
automatic_with_review
automatic
```

Promotion examples:

- email thread becomes project decision note;
- Git milestone becomes project-history note;
- research session becomes research summary;
- incident becomes incident report.

Promotion should be rare relative to ingestion.

---

## 12. Retention policy

Defines how long raw and derived records survive.

Possible values:

```text
session
24_hours
7_days
30_days
90_days
source_lifetime
permanent
user_defined
```

Retention should differ between:

- raw content,
- normalized metadata,
- summaries,
- embeddings,
- relations,
- snapshots,
- and audit records.

---

# Part IV — Incoming Data Products

## 13. One source item may create several representations

A connector source item may produce up to five products.

### Source reference

Minimal pointer to the original source.

### Source snapshot

Local preserved copy or metadata snapshot.

### Normalized object

Smriti MemoryObject with universal and type-specific fields.

### Search representation

Text, OCR, transcript, caption, summary, or context capsule.

### Human-memory projection

A note, decision, wiki entry, project history, or other human-readable record.

Not every source item creates all five.

---

## 14. Example: Git commit

A Git commit may create:

```text
source reference
normalized commit object
structured metadata index
diff summary
deterministic relations
```

It usually does not create a Markdown note.

A major milestone commit may later be promoted into project history.

---

## 15. Example: image

An image may create:

```text
source reference
normalized image object
metadata snapshot
thumbnail
OCR representation
perceptual description
contextual description
project and event relations
```

An image does not need a separate Markdown file unless the user promotes it into a resource or memory note.

---

## 16. Example: long message thread

A long thread may create:

```text
source thread identity
message-level source references
thread object
time/topic windows
thread summary
participant relations
decision candidates
task candidates
important-message references
```

Only durable conclusions or milestones become Markdown.

---

# Part V — Data Classes and Treatment

## 17. Durable semantic artifacts

Examples:

- Markdown,
- PDF,
- DOCX,
- slides,
- research papers,
- project documents,
- saved web pages.

Recommended treatment:

```text
Preserve:
    pointer or versioned snapshot

Index:
    metadata + keyword + semantic segments

Relations:
    project, author, source, claims, citations

Promotion:
    manual or suggested

Retention:
    long-term
```

These objects usually deserve deep indexing because their semantic content is durable.

---

## 18. Images

Images are bounded artifacts and usually deserve complete normalized fields.

Useful fields include:

- dimensions,
- format,
- orientation,
- capture time,
- source path,
- content hash,
- perceptual hash,
- OCR,
- visual description,
- contextual description,
- privacy,
- and thumbnail.

Raw EXIF may be preserved separately.

Not every EXIF field should enter the hot search index.

Image relationships may include:

```text
illustrates
depicts
created_for
belongs_to
captured_during
supports
```

---

## 19. Video and audio

Recommended treatment:

```text
Preserve:
    source reference or content snapshot by policy

Index:
    metadata
    transcript
    scene or speaker segments
    keyframes
    summaries

Relations:
    event, people, project, decision, source

Promotion:
    meeting summary
    project demo
    personal memory
    research conclusion
```

The binary content itself is not embedded.

---

## 20. Messages and conversations

Messages are important but rapidly accumulate.

Use a hierarchy:

```text
message
    ↓
thread
    ↓
time/topic window
    ↓
summary
    ↓
decision/task/milestone
```

### Message level

Store:

- source ID,
- thread ID,
- sender,
- recipients,
- timestamp,
- reply relation,
- attachments,
- content hash.

### Thread level

Store:

- participants,
- date range,
- topic,
- summary,
- open questions,
- decisions,
- tasks,
- important messages.

### Window level

Split long threads by:

- inactivity gap,
- date,
- topic shift,
- project change,
- or token size.

Raw message content may have limited retention while thread summaries and important-message references remain.

---

## 21. Calendar and task data

These are structured stateful records.

Recommended treatment:

```text
Preserve:
    source pointer and metadata snapshot

Index:
    structured fields

Semantic index:
    only descriptions/notes when useful

Relations:
    people, projects, events, tasks, outcomes

Promotion:
    major event or decision only
```

Structured queries should usually outperform vector retrieval.

---

## 22. Git and development data

### Repository

Durable high-level object.

### Commit

Structured historical object.

### Source file

Indexed by path, language, symbols, imports, and selected chunks.

### Pull request and issue

Stateful collaborative objects.

### CI and build logs

Preserve:

- result,
- duration,
- failure signature,
- affected commit,
- artifacts,
- important errors.

Successful raw logs may expire quickly.

Failed logs may remain until resolution.

---

## 23. Browser and research activity

Raw browsing history is high-volume and sensitive.

Recommended hierarchy:

```text
raw visit
    short retention

saved or important page
    indexed

research session
    grouped by topic/time/project

research conclusion
    promoted to note
```

A page deserves deeper preservation when:

- bookmarked,
- cited,
- repeatedly visited,
- used in a generated answer,
- connected to an active project,
- or likely to disappear.

---

## 24. Logs and telemetry

Logs are primarily change and anomaly data.

Normal stable repetition should not become long-term memory.

Use:

```text
raw log stream
    ↓
short-term retention
    ↓
signature extraction
    ↓
baseline comparison
    ↓
change / anomaly / incident
    ↓
durable observation
```

Index:

- error signatures,
- incident summaries,
- affected components,
- timestamps,
- state changes.

Do not semantically embed every ordinary log line.

---

## 25. Streams and sensors

Examples:

- health data,
- device telemetry,
- application activity,
- system metrics,
- location,
- media consumption.

Use:

```text
raw samples
    ↓
aggregation
    ↓
episodes
    ↓
patterns
    ↓
optional durable observations
```

Raw data may be short-lived and encrypted.

Aggregates and episodes may be retained longer.

---

## 26. Financial data

Recommended treatment:

- encrypted local storage,
- exact structured indexes,
- category/time summaries,
- limited model access,
- no general embedding of sensitive raw transaction details,
- receipts as document objects.

Account numbers, credentials, and secret values must not enter general memory indexes.

---

## 27. Secrets and credentials

Secrets must never enter:

- Markdown YAML,
- semantic indexes,
- vector stores,
- connector snapshots,
- or model prompts.

Smriti stores only an opaque handle and permission scope.

The secret remains in:

- system keyring,
- secure credential store,
- or secrets manager.

---

# Part VI — Ingestion Pipeline

## 28. First-day ingestion

New connector data should become useful quickly without requiring deep reasoning.

Suggested first-day flow:

```text
1. Receive source record or change event
2. Validate schema
3. Verify source and permissions
4. Assign or reuse stable Smriti identity
5. Detect duplicate or version
6. Normalize common metadata
7. Apply data policy
8. Preserve source reference/snapshot
9. Generate initial search representation
10. Create deterministic relationships
11. Create limited relation candidates
12. Index appropriate representations
13. Record snapshot delta
```

Initial outputs may be marked:

```text
description_state: initial
relation_state: candidate
quality_state: unreviewed
index_state: usable
```

---

## 29. Quarantine stage

Incoming records should be quarantined when:

- schema validation fails,
- source identity is inconsistent,
- MIME type is suspicious,
- timestamps are malformed,
- content is incomplete,
- provider data is corrupted,
- or security checks fail.

Quarantined records must not influence trusted retrieval or permanent graph relations.

---

## 30. Incremental processing

Smriti should process changes, not repeatedly rebuild everything.

Use:

- native source IDs,
- content hashes,
- source revisions,
- ETags,
- sync cursors,
- timestamps,
- and snapshot manifests.

Processing should be triggered only when relevant content or metadata changed.

---

# Part VII — Relationship Creation

## 31. New data should not compare against the whole graph

Directly comparing every new object with every existing object is not scalable.

Use staged candidate generation.

---

## 32. Stage 1: deterministic linking

Use exact fields such as:

- project ID,
- repository ID,
- thread ID,
- user/contact ID,
- parent ID,
- file path,
- URL,
- issue number,
- explicit Markdown links,
- timestamps,
- and source-native relations.

These links are cheap and accurate.

---

## 33. Stage 2: blocking

Restrict candidate sets by:

- project,
- connector,
- repository,
- time window,
- people,
- domain,
- topic,
- event,
- or object type.

---

## 34. Stage 3: term and entity overlap

Use:

- named entities,
- topics,
- keywords,
- filenames,
- issue numbers,
- source references,
- and known aliases.

---

## 35. Stage 4: embedding similarity

Use compact context capsules rather than full source objects.

Compare only within the bounded candidate set.

---

## 36. Stage 5: model adjudication

Use a model only for ambiguous high-value candidates.

Example:

```text
Does this email thread explain this architecture decision?
```

The model should receive:

- source summaries,
- candidate relation type,
- bounded evidence,
- and required output schema.

---

## 37. Stage 6: human review

Human review is required when:

- identity merges are proposed,
- privacy boundaries may change,
- a decision's authority changes,
- evidence is sensitive,
- confidence is low,
- or the relation has major downstream effects.

---

# Part VIII — Connection Maturity

## 38. Candidate

Created from weak or incomplete evidence.

Does not strongly affect retrieval.

---

## 39. Provisional

Supported by multiple compatible signals.

May influence retrieval with reduced weight.

---

## 40. Stable

Repeatedly supported across time, sources, or successful use.

Still distinguishable from human confirmation.

---

## 41. Confirmed

Confirmed by:

- human review,
- explicit source-native structure,
- or deterministic evidence.

No model-only relation should become confirmed automatically.

---

# Part IX — Snapshot Model

## 42. Why snapshots are required

External data may:

- change,
- disappear,
- become inaccessible,
- lose permissions,
- be deleted by the provider,
- or be disconnected by the user.

Snapshots preserve continuity and historical reconstruction.

Snapshots should not blindly duplicate all source data.

---

## 43. Connector identity snapshot

Preserves:

- connector type,
- source-account identity,
- permissions,
- schema version,
- connection state,
- and connector configuration.

Useful for reconnection and audit.

---

## 44. Synchronization snapshot

Preserves:

- sync cursor,
- coverage range,
- record count,
- manifest hash,
- previous snapshot ID,
- and last successful sync.

---

## 45. Metadata snapshot

Preserves normalized state such as:

- title,
- status,
- participants,
- timestamps,
- source location,
- project links,
- and object type.

---

## 46. Content snapshot

Preserves source content only when:

- the source may disappear,
- the source is mutable,
- historical reconstruction matters,
- the object was used as evidence,
- the user explicitly requested preservation,
- or policy requires it.

---

## 47. Relationship snapshot

Preserves meaningful graph changes:

- relation additions,
- removals,
- confidence changes,
- human confirmations,
- supersession,
- and historical transitions.

Do not copy the complete graph every night.

Use:

```text
deltas
+
periodic checkpoints
```

---

## 48. Derived-state snapshot

Preserves important generated outputs such as:

- verified summaries,
- wiki versions,
- decision syntheses,
- incident reports,
- project states,
- and approved descriptions.

---

## 49. Policy snapshot

Preserves the policy that applied when the data was processed:

- retention rule,
- privacy rule,
- model-access rule,
- connector version,
- and schema version.

This supports auditability and historical explanation.

---

## 50. Content-addressed snapshot storage

Unchanged content should not be copied repeatedly.

Use:

```text
content hash unchanged
    reuse previous content blob

content hash changed
    create new blob/version
```

Snapshots should reference immutable content by hash where practical.

---

# Part X — Connector States

## 51. Connected live

Fresh source access and incremental synchronization are available.

---

## 52. Connected cached

The source is temporarily unavailable, but Smriti uses recent cached or snapshotted state.

---

## 53. Degraded

Only some source capabilities work.

Examples:

- metadata available, content unavailable;
- read works, actions fail;
- rate limits prevent full sync.

---

## 54. Disconnected snapshot

Credentials are removed.

No new data is fetched.

Retained source state remains available according to policy.

---

## 55. Historical only

The connector is no longer treated as current, but historical evidence remains searchable.

---

## 56. Revoked

Source access is explicitly revoked.

Existing local data waits for retention or purge decisions.

---

## 57. Purged

Connector-derived data is deleted according to lineage and retention policy.

Disconnection and purge must remain separate actions.

---

# Part XI — Disconnect Behavior

## 58. Relationships should not simply break

Example:

```text
email_thread_A
    supports
decision_B
```

After connector disconnection, the relationship remains historical if its evidence was preserved.

The source state becomes:

```text
availability:
    disconnected

freshness:
    frozen

last_verified_at:
    timestamp
```

Whimsical should display:

```text
This relation is based on a frozen source snapshot.
The live source is not currently available.
```

---

## 59. Evidence availability must remain honest

If only metadata was preserved, the system must say:

```text
Relationship preserved
Original full content unavailable
Based on metadata snapshot
```

It must not present unavailable evidence as fully verified.

---

## 60. Disconnect choices

The user should be offered distinct choices such as:

```text
Disconnect and retain snapshots
Disconnect and retain metadata only
Disconnect and keep historical relations
Disconnect and purge source content
Disconnect and purge all derived memory
```

The exact options depend on source type and policy.

---

# Part XII — Reconnection

## 61. Reconnecting the same source

When a connector returns:

```text
Authenticate
    ↓
Identify provider account
    ↓
Compare with previous connector identity
    ↓
Resume from previous cursor if valid
    ↓
Fetch only changes
    ↓
Match native IDs and hashes
    ↓
Reuse existing Smriti IDs
    ↓
Update changed objects
    ↓
Mark source-deleted objects
    ↓
Re-evaluate affected relationships
```

The same source should not create duplicate memory objects.

---

## 62. Reconnecting a different account

A different provider account must receive a distinct connector identity.

Records should not be merged merely because:

- titles match,
- filenames match,
- or semantic content is similar.

Cross-account merging requires identity resolution rules and evidence.

---

## 63. Expired cursor or provider reset

If incremental synchronization cannot resume:

1. create a new source snapshot;
2. compare native IDs and content hashes;
3. preserve existing Smriti identities where possible;
4. avoid duplicate creation;
5. mark uncertain matches for review;
6. record the resynchronization event.

---

# Part XIII — Phase 1 Connector Policies

## 64. Filesystem connector

Phase 1 responsibilities:

- discover approved files,
- detect create/change/move/delete,
- identify MIME/type,
- calculate hashes,
- detect moves and duplicates,
- extract basic metadata,
- preserve path history,
- update availability.

Initial file types:

- Markdown,
- text,
- PDF,
- common images,
- source code.

Default preservation:

```text
source file remains in filesystem
Smriti stores reference, hash, metadata, and indexes
```

Content snapshots are selective.

---

## 65. Obsidian connector

Responsibilities:

- stable note identity,
- Markdown body indexing,
- YAML synchronization,
- wikilinks,
- note lifecycle,
- note path history,
- human-confirmed relations,
- safe plugin-mediated writes.

Obsidian notes are human-memory objects, not generic filesystem files only.

---

## 66. Git connector

Responsibilities:

- repository identity,
- branches,
- commits,
- parent relations,
- file history,
- change summaries,
- project relations,
- symbol/index state.

Git already provides version history.

Smriti should not duplicate the Git object database.

---

## 67. GitHub connector

Responsibilities:

- repository metadata,
- issues,
- pull requests,
- comments,
- releases,
- mutable provider state,
- actions where permitted.

Git remains authoritative for commits and repository content.

GitHub-specific state may require snapshots because it is mutable and provider-owned.

---

# Part XIV — Connector Documentation

## 68. Connector first-day brief

Each connector should include a concise human-readable brief.

Suggested structure:

```text
connectors/<connector-id>/
├── CONNECTOR.md
├── manifest.yaml
├── mapping.yaml
├── policy.yaml
└── tests/
```

`CONNECTOR.md` should explain:

- purpose,
- source of truth,
- data imported,
- data excluded,
- indexing behavior,
- snapshot behavior,
- disconnect behavior,
- privacy,
- current limitations,
- and current status.

---

## 69. Global connector index

A concise human-readable registry may show:

```text
Connector
State
Scope
Last sync
Snapshot state
Attention
```

Obsidian may contain a compact status note.

Whimsical will eventually provide the full connector dashboard.

---

# Part XV — Quality and Preservation

## 70. Connector data quality

Connector records should preserve:

- source identity,
- schema version,
- source revision,
- content completeness,
- normalization warnings,
- integrity checks,
- and provenance.

Quality states may include:

```text
complete
partial
stale
malformed
quarantined
unverified
```

---

## 71. Source quality versus interpretation quality

These must remain distinct.

Example:

```text
Source quality:
    complete GitHub issue record

Interpretation quality:
    low-confidence model summary
```

A high-quality source can produce a poor summary.

A weak source can produce an apparently polished summary.

The system must preserve both quality dimensions.

---

## 72. Preservation priorities

Preserve more aggressively when:

- the source may disappear,
- the source is mutable,
- the data was used as evidence,
- historical reconstruction matters,
- the user marked it important,
- or source access is fragile.

Preserve less aggressively when:

- the data is easily reconstructable,
- low-value and high-volume,
- privacy risk is high,
- or the source already provides reliable version history.

---

# Part XVI — Token Efficiency

## 73. Deterministic before model

Use:

- IDs,
- hashes,
- paths,
- timestamps,
- source-native links,
- and structured fields

before semantic reasoning.

---

## 74. Metadata before content

Filter by:

- type,
- project,
- source,
- date,
- state,
- and privacy

before loading text or media-derived representations.

---

## 75. Capsules before full source

Use:

```text
identity capsule
→ short capsule
→ detailed capsule
→ full source
```

---

## 76. Deltas before complete history

Nightly consolidation and reconnection should receive changes, not the entire source history.

---

## 77. Model only for ambiguity

Models should not decide:

- exact parent relations,
- file moves,
- content-hash equality,
- source-native threads,
- or connector state transitions.

Use models for:

- descriptions,
- topic extraction,
- candidate relations,
- summaries,
- and bounded interpretation.

---

# Part XVII — Deletion and Lineage

## 78. Purge must include derived data

A connector source may have produced:

- snapshots,
- normalized objects,
- embeddings,
- capsules,
- relations,
- wiki statements,
- and Dream proposals.

A purge request must identify:

```text
source records to delete
snapshots to delete
embeddings to delete
capsules to invalidate
relations to remove or weaken
derived outputs to mark stale
audit records allowed to remain
```

---

## 79. Tombstones

A tombstone may preserve only:

- object identity,
- deletion time,
- deletion reason,
- and non-sensitive audit state.

A tombstone must not retain prohibited content.

---

# Part XVIII — Anti-Patterns

## 80. Dump everything into Smriti

Wrong because:

- storage grows unnecessarily,
- privacy risk grows,
- retrieval becomes noisy,
- and high-volume data overwhelms meaningful memory.

---

## 81. Embed everything

Wrong because:

- many records are better served by structured search,
- embeddings cost storage and processing,
- vectors can become stale,
- and semantic similarity may create false context.

---

## 82. Convert everything to Markdown

Wrong because messages, commits, logs, and media do not naturally belong as individual notes.

---

## 83. Delete all history on disconnect

Wrong because:

- project continuity breaks,
- source provenance disappears,
- and historical reconstruction becomes impossible.

---

## 84. Treat disconnected data as live

Wrong because frozen snapshots must not be confused with current source state.

---

## 85. One retention policy for all data

Wrong because:

```text
PDF
message
log line
health sample
Git commit
```

have different value, volume, sensitivity, and reconstructability.

---

## 86. Model-created permanent relations at ingestion

Wrong because first-day interpretation is often incomplete.

Use provisional relation maturity and later refinement.

---

# Part XIX — Canonical Decisions

## 87. Final decisions

1. Connectors expose external data and capabilities but do not control memory policy.
2. Smriti owns normalization, retention, indexing, snapshots, and graph consequences.
3. Every data type receives explicit preserve, index, relationship, promotion, and retention policies.
4. One source item may produce several representations without becoming a Markdown note.
5. Durable documents receive deeper indexing than high-volume logs.
6. Images receive rich normalized metadata and layered descriptions.
7. Messages are organized into threads and windows rather than treated as equal permanent nodes.
8. Logs and streams are aggregated; changes and incidents matter more than stable repetition.
9. New data enters through validation, normalization, and quarantine.
10. Relationships are generated through deterministic linking, blocking, similarity, bounded model review, and human approval.
11. Connector data begins with initial descriptions and provisional links that may improve later.
12. Snapshots preserve continuity without blindly duplicating all source content.
13. Disconnect, revoke, historical retention, and purge remain separate states.
14. Disconnected relationships remain historical only when evidence and policy permit.
15. Reconnection reuses existing identities and fetches deltas where possible.
16. Phase 1 begins with Filesystem, Obsidian, Git, and GitHub.
17. Connectors include concise human briefs plus machine-readable manifests, mappings, and policies.
18. Purge must account for derived memory through lineage.
19. Metadata and capsules improve retrieval, but original evidence remains authoritative.
20. Connector design remains adaptable to future data types through versioned policy rather than hardcoded assumptions.

---

# Final Definition

> **A connector is a versioned, policy-governed adapter that exposes external source records, changes, snapshots, and capabilities to Smriti. It does not decide what becomes permanent memory. Smriti preserves only the evidence, metadata, indexes, relationships, and historical state justified by the source type, user policy, retrieval value, sensitivity, and reconstructability.**
