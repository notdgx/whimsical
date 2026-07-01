# Data Types, Retention, and Indexing

**Document:** `07_DATA_TYPES_RETENTION_AND_INDEXING.md`  
**Status:** Canonical planning decision  
**Scope:** Data classification, preservation depth, indexing depth, summarization, relationship behavior, promotion into durable memory, retention, deletion, privacy, and cost-aware treatment across major data types  
**Depends on:**  
- `00_REVISED_PROJECT_VISION.md`  
- `01_WHIMSICAL_SMRITI_SYSTEM_BOUNDARY.md`  
- `02_OBSIDIAN_SMRITI_RELATIONSHIP.md`  
- `03_METADATA_AND_MEMORY_OBJECT_MODEL.md`  
- `04_CONNECTOR_DATA_AND_SNAPSHOT_VISION.md`  
- `05_SEARCH_MODES_AND_CONTEXT_DEPTH.md`  
- `06_NIGHTLY_CONSOLIDATION_AND_DREAMS.md`

---

## 1. Purpose

Smriti must not treat every incoming object as equally valuable, equally sensitive, equally searchable, or equally permanent.

A Markdown architecture decision, a photo, a Git commit, a health sample, an email thread, and a log line have different:

- semantic value,
- evidence value,
- source stability,
- sensitivity,
- volume,
- change rate,
- reconstructability,
- retrieval probability,
- and retention needs.

The system therefore requires **data-type-aware policies**.

Canonical principle:

> **The source type determines how Smriti preserves, indexes, relates, summarizes, promotes, retains, and deletes data.**

The goal is not maximum accumulation.

The goal is:

- useful memory,
- accurate reconstruction,
- controlled cost,
- strong provenance,
- and appropriate privacy.

---

# Part I — Policy Dimensions

## 2. Every data class needs an explicit policy

Each data class should declare at least:

1. preservation policy,
2. indexing policy,
3. segmentation policy,
4. relationship policy,
5. promotion policy,
6. retention policy,
7. privacy policy,
8. model-access policy,
9. snapshot policy,
10. deletion behavior.

These policies may vary by:

- domain,
- project,
- connector,
- user choice,
- sensitivity,
- and legal requirement.

---

## 3. Preservation levels

Possible preservation levels:

```text
none
pointer_only
metadata_snapshot
content_snapshot
versioned_snapshot
immutable_evidence_snapshot
```

### None

Smriti does not retain durable source state.

Suitable for:

- easily reconstructable low-value caches,
- ephemeral processing artifacts,
- or records explicitly excluded by policy.

### Pointer only

Smriti stores:

- source identity,
- locator,
- native ID,
- minimal metadata,
- and availability.

Suitable when the source is:

- stable,
- trusted,
- and easily re-fetched.

### Metadata snapshot

Smriti preserves structured metadata but not full content.

Suitable for:

- calendar events,
- message metadata,
- cloud records,
- or provider-owned mutable state.

### Content snapshot

Smriti preserves one local content copy.

Suitable when:

- source loss is possible,
- content is used as evidence,
- or offline access matters.

### Versioned snapshot

Smriti preserves changes over time.

Suitable for:

- documents,
- mutable project records,
- wiki articles,
- or provider content with important history.

### Immutable evidence snapshot

Used where chain of custody or forensic reliability matters.

Requires:

- content hash,
- capture time,
- source identity,
- capture method,
- immutable storage,
- and audit record.

---

## 4. Indexing levels

Possible indexing levels:

```text
not_indexed
identity_only
metadata_only
keyword
semantic_summary
semantic_full
segment_level
structured_analytics
```

### Identity only

Only exact lookup by ID or source-native identifier.

### Metadata only

Search by:

- title,
- date,
- type,
- source,
- project,
- participants,
- state.

### Keyword

Full-text or lexical indexing.

### Semantic summary

Embed a compact capsule, not full content.

### Semantic full

Embed substantial content.

### Segment level

Index:

- pages,
- sections,
- scenes,
- transcript windows,
- or topic windows.

### Structured analytics

Use exact fields, aggregations, and time-series queries instead of general embeddings.

---

## 5. Segmentation levels

Possible segmentation:

```text
none
whole_object
section
page
paragraph
scene
time_window
topic_window
message_window
event_bucket
symbol
diff_hunk
```

Segmentation should follow the natural structure of the data type.

---

## 6. Relationship levels

Possible relationship policies:

```text
none
explicit_only
deterministic
candidate
full_analysis
```

These were defined in the connector vision and apply here per data class.

---

## 7. Promotion levels

Possible promotion policies:

```text
never
manual_only
suggest
automatic_with_review
automatic
```

Promotion means converting source-derived information into durable human-readable memory, such as:

- a project note,
- decision record,
- wiki article,
- incident report,
- or research summary.

Promotion should be much rarer than indexing.

---

## 8. Retention levels

Possible retention classes:

```text
session
24_hours
7_days
30_days
90_days
one_year
source_lifetime
project_lifetime
permanent
user_defined
legal_hold
```

Different representations of the same source may have different retention.

Example:

```text
Raw message content:
    30 days

Thread summary:
    project lifetime

Confirmed decision:
    permanent
```

---

# Part II — Decision Factors

## 9. Semantic value

How much durable meaning the object contains.

High:

- architecture decision,
- legal judgment,
- research paper.

Low:

- routine successful log line,
- cache record,
- repeated telemetry sample.

---

## 10. Change value

Whether changes to the object matter more than the stable state.

Examples:

```text
Configuration:
    changes matter

Logs:
    anomalies and failures matter

Git:
    diffs and commits matter
```

---

## 11. Retrieval probability

How likely the user or agent is to need the object again.

Repeated successful retrieval may increase salience, but not truth confidence.

---

## 12. Source stability

A local Git commit is durable.

A mutable cloud issue or disappearing web page is less stable.

Unstable sources justify stronger snapshot policies.

---

## 13. Reconstructability

Can the source be rebuilt or re-fetched later?

Examples:

```text
Git history:
    highly reconstructable

Deleted message:
    may be unrecoverable

Generated summary:
    reconstructable only if source and prompt remain
```

---

## 14. Volume

High-volume sources require:

- aggregation,
- selective indexing,
- compaction,
- and short raw retention.

Examples:

- logs,
- messages,
- browser visits,
- telemetry,
- sensor streams.

---

## 15. Sensitivity

Sensitive data may require:

- local-only processing,
- encryption,
- no semantic embedding,
- reduced retention,
- restricted views,
- and explicit deletion.

---

## 16. Temporal value

Some data is useful mainly for:

- current state,
- recent history,
- long-term history,
- or exact forensic reconstruction.

---

## 17. Relationship value

Some objects are valuable mainly because they connect other objects.

Examples:

- project,
- event,
- person,
- repository,
- conversation thread.

---

## 18. Processing cost

OCR, transcription, scene detection, code indexing, and full semantic embedding can be expensive.

Processing depth should be proportional to likely value.

---

# Part III — Human-Authored Markdown

## 19. Data class

Examples:

- notes,
- journals,
- decisions,
- project documents,
- learning notes,
- wiki articles,
- reflections.

### Preservation

```text
versioned_snapshot
```

The Markdown file remains the primary human-readable source.

Git history may provide versioning where enabled.

### Indexing

```text
metadata
keyword
semantic_full or section-level
```

### Segmentation

Prefer:

- heading sections,
- paragraphs,
- explicit blocks,
- and frontmatter metadata.

### Relationships

- explicit wikilinks,
- project,
- author,
- supersession,
- source,
- claim,
- topic,
- decision.

### Promotion

Not applicable; this data is already human memory.

### Retention

```text
permanent unless user deletes
```

### Model access

Based on note-level privacy.

### Important rule

Machine-generated refinements must not overwrite human-authored meaning without approval.

---

# Part IV — PDFs, DOCX, Slides, and Durable Documents

## 20. Data class

Examples:

- research papers,
- reports,
- manuals,
- legal documents,
- presentations,
- project briefs.

### Preservation

```text
pointer_only
or
content_snapshot
or
versioned_snapshot
```

Depends on:

- source stability,
- licensing,
- evidentiary importance,
- and user policy.

### Indexing

```text
metadata
keyword
semantic segment-level
```

### Segmentation

Prefer:

- page,
- heading,
- section,
- paragraph,
- slide,
- table,
- or figure reference.

### Derived representations

- extracted text,
- outline,
- page map,
- table index,
- figure descriptions,
- short capsule,
- detailed capsule.

### Relationships

- authored_by,
- cites,
- supports,
- contradicts,
- belongs_to_project,
- derived_from,
- version_of.

### Promotion

Suggested for:

- important conclusions,
- decisions,
- reusable procedures,
- project requirements,
- or personal lessons.

### Retention

Long-term for indexed metadata and provenance.

Content retention follows source policy.

### Important rule

A summary must remain linked to exact source pages or sections where possible.

---

# Part V — Images

## 21. Data class

Examples:

- screenshots,
- diagrams,
- photos,
- scanned pages,
- design references,
- generated assets.

### Preservation

```text
pointer_only
or
content_snapshot
```

Use stronger preservation when:

- source may disappear,
- image is project evidence,
- or the image is human-created.

### Indexing

```text
metadata
OCR text
perceptual description
semantic summary
```

### Type-specific metadata

- width,
- height,
- format,
- orientation,
- color space,
- capture time,
- file hash,
- perceptual hash,
- camera metadata where allowed,
- OCR state.

### Description layers

- source caption,
- perceptual description,
- contextual description,
- human description.

### Relationships

- illustrates,
- depicts,
- belongs_to,
- captured_during,
- supports,
- version_of,
- created_for.

### Promotion

Manual or suggested.

Examples:

- architecture diagram becomes project resource,
- meaningful photo becomes journal memory,
- design reference becomes project asset note.

### Retention

Object identity and metadata may remain long-term.

Raw file retention follows source policy.

### Important rule

Contextual interpretation must not overwrite direct visual description.

---

# Part VI — Audio

## 22. Data class

Examples:

- voice notes,
- meetings,
- interviews,
- lectures,
- personal recordings.

### Preservation

```text
pointer_only
or
content_snapshot
```

### Indexing

- metadata,
- transcript,
- speaker segments,
- semantic transcript windows,
- summary capsules.

### Segmentation

Prefer:

- speaker turns,
- topic windows,
- silence boundaries,
- or fixed-duration windows.

### Relationships

- recording_of,
- involves,
- produced,
- supports,
- mentions,
- belongs_to_project.

### Promotion

Suggest:

- meeting decisions,
- tasks,
- important reflections,
- research insights,
- or durable lessons.

### Retention

Raw audio may be shorter-lived than approved transcripts and summaries.

### Privacy

Audio is sensitive by default when it contains:

- personal conversation,
- third-party voices,
- or private environments.

---

# Part VII — Video

## 23. Data class

Examples:

- meetings,
- project demos,
- lectures,
- screen recordings,
- personal media.

### Preservation

```text
pointer_only
or
content_snapshot
```

### Indexing

- metadata,
- transcript,
- scene boundaries,
- keyframes,
- visual descriptions,
- speaker segments,
- summary capsules.

### Segmentation

Prefer:

- scenes,
- chapters,
- transcript topic windows,
- or time ranges.

### Relationships

- recording_of,
- demonstrates,
- contains_scene,
- involves,
- produced_by,
- belongs_to_project.

### Promotion

Suggest:

- project milestone,
- meeting summary,
- tutorial note,
- incident evidence,
- or personal memory.

### Retention

Keyframes, transcript, and summary may outlive raw local cache.

### Important rule

The binary file is not embedded directly.

---

# Part VIII — Git Repositories and Code

## 24. Repository data

### Preservation

The Git repository remains authoritative.

Smriti stores:

- repository identity,
- current location,
- remote identity,
- branch state,
- index versions,
- and selected summaries.

Do not duplicate the Git object database.

### Indexing

- repository metadata,
- filenames,
- symbols,
- imports,
- dependencies,
- selected code chunks,
- README and documentation,
- commit messages,
- issue links.

### Segmentation

Prefer:

- file,
- symbol,
- class,
- function,
- module,
- diff hunk.

### Relationships

- file belongs_to repository,
- symbol defined_in file,
- commit modifies file,
- commit implements issue,
- test validates component,
- deployment uses commit.

### Retention

Repository identity and project relations are long-term.

Generated indexes can be rebuilt and may be compacted.

---

## 25. Commits

### Preservation

Git already preserves commit content.

Smriti stores:

- commit identity,
- parent relation,
- metadata,
- selected diff summary,
- project relations.

### Indexing

- commit SHA,
- message,
- author,
- timestamp,
- changed files,
- diff summary,
- issue references.

### Promotion

Suggest for:

- milestone,
- architectural change,
- bug fix with lasting lesson,
- release,
- or incident remediation.

### Retention

Permanent as long as the repository remains known.

---

## 26. Source files

### Indexing

Use:

- keyword,
- symbol index,
- semantic code chunks,
- dependency graph,
- and exact path lookup.

### Retention

Derived indexes are rebuildable.

Source content remains in Git/filesystem.

### Model access

Respect repository privacy and project boundary.

---

## 27. Build and CI data

### Raw successful logs

Short retention.

### Failure logs

Retain:

- failure signature,
- affected commit,
- stack trace,
- environment,
- remediation,
- and resolution.

### Promotion

Incidents and recurring failures may become durable project memory.

---

# Part IX — GitHub and Development Platforms

## 28. Issues and pull requests

### Preservation

```text
metadata snapshot
or
versioned snapshot
```

Because provider state is mutable.

### Indexing

- title,
- body,
- comments,
- labels,
- participants,
- status,
- linked commits,
- review decisions.

### Segmentation

Prefer:

- issue body,
- comment,
- review thread,
- change window.

### Relationships

- belongs_to repository,
- fixed_by commit,
- discussed_in thread,
- blocked_by issue,
- supersedes request.

### Retention

Long-term for project history.

---

## 29. Releases and project boards

Structured indexing is usually more useful than full semantic indexing.

Preserve:

- state transitions,
- milestone dates,
- linked issues,
- release artifacts,
- and project status.

---

# Part X — Email

## 30. Data class

Email is high-value, high-volume, and sensitive.

### Preservation

Possible defaults:

```text
metadata snapshot
content pointer
selective content snapshot
```

### Indexing

- sender,
- recipients,
- subject,
- date,
- thread,
- labels,
- attachments,
- semantic thread summary,
- important message text.

### Segmentation

Prefer:

- thread,
- inactivity window,
- topic window,
- important individual message.

### Relationships

- sent_by,
- sent_to,
- replies_to,
- belongs_to_thread,
- discusses_project,
- produced_decision,
- contains_attachment.

### Promotion

Suggest only when email contains:

- decision,
- commitment,
- milestone,
- requirement,
- important evidence,
- or reusable procedure.

### Retention

Raw content may follow mailbox/source lifetime.

Local snapshots should be selective.

### Privacy

Private by default.

Model access should be explicit and minimised.

---

# Part XI — Chat and Messaging

## 31. Data class

Examples:

- Slack,
- Discord,
- messaging apps,
- team chat,
- direct messages.

### Preservation

Raw message retention should be bounded.

### Indexing

- thread,
- participants,
- timestamp,
- topic window,
- project,
- important messages,
- summary.

### Segmentation

Use:

- thread,
- inactivity gap,
- date boundary,
- topic shift,
- token-size window.

### Promotion

Only:

- decisions,
- tasks,
- milestones,
- incident notes,
- or durable lessons.

### Retention example

```text
Raw message content:
    30–90 days

Thread summary:
    project lifetime

Confirmed decision:
    permanent
```

### Important rule

Do not create one long-term graph node for every low-value message unless the use case truly requires it.

---

# Part XII — Calendar and Tasks

## 32. Calendar events

### Preservation

Metadata snapshot.

### Indexing

Structured fields:

- title,
- date,
- duration,
- participants,
- location,
- recurrence,
- project.

### Semantic indexing

Only description and notes where useful.

### Relationships

- involves person,
- belongs_to project,
- produced artifact,
- resulted_in decision,
- scheduled_for task.

### Retention

Historical metadata may remain useful long-term.

---

## 33. Tasks

### Preservation

State history may matter.

### Indexing

- status,
- deadline,
- project,
- assignee,
- dependencies,
- source,
- completion time.

### Promotion

Completed routine tasks generally do not need Markdown promotion.

Milestones and meaningful outcomes may.

---

# Part XIII — Browser and Research Activity

## 34. Raw browsing visits

### Preservation

Short retention or none.

### Indexing

Usually metadata only.

### Privacy

Sensitive by default.

### Promotion triggers

A page deserves deeper memory when it is:

- bookmarked,
- cited,
- repeatedly visited,
- used in an answer,
- connected to a project,
- saved by the user,
- or likely to disappear.

---

## 35. Saved pages

### Preservation

Pointer, metadata snapshot, or content snapshot.

### Indexing

- title,
- URL,
- author,
- publication date,
- extracted text,
- summary,
- citations,
- project.

### Retention

Long-term when intentionally saved.

---

## 36. Research sessions

Group browsing into:

- topic,
- project,
- time window,
- source set,
- and conclusion.

Promote the conclusion rather than every visit.

---

# Part XIV — Logs and Telemetry

## 37. Raw logs

### Preservation

Short-term rolling retention.

### Indexing

Avoid general semantic indexing.

Use:

- exact search,
- signature extraction,
- timestamps,
- component,
- severity,
- event code.

### Aggregation

Create:

- counts,
- rates,
- percentiles,
- error signatures,
- state transitions,
- anomaly windows.

### Promotion

Promote only:

- incident,
- repeated failure,
- security event,
- or significant behavior change.

---

## 38. Telemetry

### Preservation

Short raw retention.

### Indexing

Structured analytics.

### Aggregation

- hourly,
- daily,
- weekly,
- episode,
- anomaly.

### Important rule

Normal repeated state is not durable memory.

Changes, anomalies, and incidents are.

---

# Part XV — Health and Personal Sensor Data

## 39. Data class

Examples:

- sleep,
- heart rate,
- steps,
- exercise sessions,
- device usage,
- personal routines.

### Preservation

Encrypted and local-first.

Raw retention should be limited unless explicitly requested.

### Indexing

Prefer structured analytics over semantic embedding.

### Aggregation

- daily summary,
- weekly trend,
- episode,
- deviation,
- user-authored reflection.

### Promotion

Only meaningful patterns, episodes, or user-selected observations.

### Model access

Local-only by default.

### Important rule

The system must not treat health inferences as diagnoses.

---

# Part XVI — Financial Data

## 40. Data class

Examples:

- transactions,
- invoices,
- receipts,
- budgets,
- subscriptions.

### Preservation

Encrypted.

### Indexing

Exact structured fields:

- date,
- amount,
- merchant,
- category,
- account alias,
- project,
- receipt reference.

### Semantic indexing

Limited to receipt/document text when useful.

Avoid embedding full sensitive transaction streams.

### Promotion

- major purchase,
- project expense,
- recurring-cost insight,
- or user-authored financial note.

### Model access

Local-only or highly restricted.

---

# Part XVII — Legal and Compliance Data

## 41. Data class

Examples:

- statutes,
- judgments,
- contracts,
- policies,
- evidence,
- case files.

### Preservation

Often requires:

```text
versioned_snapshot
or
immutable_evidence_snapshot
```

### Indexing

- structured metadata,
- full text,
- page/section segments,
- citation graph,
- claims,
- jurisdiction,
- validity.

### Relationships

- cites,
- applies,
- overrules,
- distinguishes,
- supports,
- contradicts,
- governed_by.

### Retention

Long-term or legal hold.

### Important rule

Source authenticity, jurisdiction, validity date, and citation location are mandatory for serious legal use.

---

# Part XVIII — Defensive Security Data

## 42. Data class

Examples:

- assets,
- findings,
- advisories,
- incidents,
- test results,
- remediation evidence,
- configuration snapshots.

### Preservation

Based on evidence and authorization scope.

### Indexing

- structured finding fields,
- affected assets,
- evidence,
- timeline,
- severity,
- remediation state,
- exact signatures.

### Relationships

- affects,
- detected_by,
- validated_by,
- mitigated_by,
- caused_by,
- depends_on.

### Retention

Incidents and verified findings may be long-term.

Raw test artifacts may be shorter-lived.

### Required metadata

- authorization scope,
- target ownership,
- permitted actions,
- test window,
- evidence policy.

### Important rule

Unscoped or unauthorized data must not be processed as an operational security target.

---

# Part XIX — Simulations and Synthetic Data

## 43. Data class

Examples:

- synthetic people,
- simulated events,
- scenario outputs,
- generated datasets,
- red-team simulations.

### Environment metadata

Every object must carry:

```text
environment:
    synthetic
    simulated
    test

scenario_id
authorization_scope
tenant_id
security_domain
```

### Preservation

Depends on simulation value and reproducibility.

### Indexing

May be broad inside the scenario boundary.

### Relationships

Must not cross into real-world identity without explicit controlled mapping.

### Retention

Scenario-specific.

### Important rule

Simulation output is not an observed real-world fact.

---

# Part XX — Configuration and System State

## 44. Configuration

### Preservation

Snapshot only when:

- content hash changes,
- state changes,
- or a deployment/milestone occurs.

### Indexing

- exact fields,
- diff summaries,
- current and previous state.

### Retention

Keep meaningful change history.

Avoid repeated identical snapshots.

---

## 45. Application state

Preserve:

- meaningful transitions,
- user decisions,
- errors,
- and significant environment changes.

Do not preserve every transient UI state.

---

# Part XXI — Secrets and Credentials

## 46. Prohibited storage

Secrets must never enter:

- Markdown body,
- YAML,
- semantic index,
- vector index,
- context capsule,
- graph relation text,
- snapshot content,
- model prompt,
- or audit payload.

### Allowed record

Smriti stores only:

```text
credential_handle
provider
scope
availability
last_verified_at
```

The secret remains in a secure keyring or secrets manager.

---

# Part XXII — Promotion into Human Memory

## 47. Promotion triggers

Source-derived data may be promoted when it:

- contains a user-confirmed decision,
- records a commitment,
- explains a project change,
- captures a meaningful experience,
- contains a durable procedure,
- records an important meeting,
- records an incident,
- provides a reusable lesson,
- is repeatedly retrieved across sessions,
- or is needed for project history or wiki compilation.

---

## 48. Promotion does not mean copying everything

A promoted note should contain:

- human-readable meaning,
- concise context,
- important evidence references,
- and source links.

It should not blindly duplicate all raw source content.

---

## 49. Promotion workflow

```text
source object
    ↓
promotion candidate
    ↓
draft human-memory object
    ↓
review or approval
    ↓
Markdown note or wiki entry
    ↓
provenance back to source
```

---

# Part XXIII — Retention Mechanics

## 50. Raw versus derived retention

Different layers may expire separately.

Example:

```text
Raw video:
    source lifetime

Transcript:
    project lifetime

Short capsule:
    rebuildable

Approved meeting decision:
    permanent
```

---

## 51. Retention inheritance

An object may inherit default policy from:

- data class,
- connector,
- project,
- domain,
- or security scope.

A more restrictive rule should generally win.

---

## 52. Retention exceptions

Possible exceptions:

- user pin,
- legal hold,
- incident hold,
- active investigation,
- project preservation,
- or explicit purge.

---

## 53. Expiration

Expiration may mean:

```text
delete raw representation
keep metadata
keep tombstone
invalidate embeddings
retain approved summary
retain audit
```

Expiration is not always total deletion.

---

# Part XXIV — Deletion and Lineage

## 54. Deletion levels

Users may request:

```text
remove from current search
archive
delete local copy
disconnect source
delete normalized object
purge derived memory
purge all retained evidence
```

These actions must remain distinct.

---

## 55. Lineage-aware purge

A purge operation should identify:

- source records,
- snapshots,
- content blobs,
- embeddings,
- indexes,
- capsules,
- derived descriptions,
- claims,
- relations,
- wiki outputs,
- Dream proposals,
- and backups where policy allows.

---

## 56. Derived-state recalculation

When a source is deleted:

- relations may be weakened or removed,
- capsules may become stale,
- wiki articles may require refresh,
- claims may lose support,
- and retrieval rankings may change.

---

# Part XXV — Storage Tiers

## 57. Hot storage

Contains:

- active metadata,
- current indexes,
- recent capsules,
- current graph,
- active connector state.

Optimized for low latency.

---

## 58. Warm storage

Contains:

- historical versions,
- recent snapshots,
- archived project material,
- conversation windows,
- incident records.

Optimized for moderate retrieval cost.

---

## 59. Cold storage

Contains:

- old content snapshots,
- long-term archives,
- immutable evidence,
- infrequently accessed history.

Optimized for cost and durability.

---

## 60. Rebuildable storage

Examples:

- embeddings,
- thumbnails,
- cached OCR,
- code indexes,
- temporary summaries.

Rebuildable artifacts do not need the same backup guarantees as original evidence.

---

# Part XXVI — Indexing Strategy

## 61. Structured indexes first

Use exact indexes for:

- IDs,
- types,
- timestamps,
- projects,
- people,
- repository,
- status,
- source,
- privacy,
- connector,
- and validity.

---

## 62. Full-text indexes

Use for:

- Markdown,
- documents,
- message bodies,
- transcripts,
- issue text,
- and code comments.

---

## 63. Semantic indexes

Use when lexical search is insufficient.

Good candidates:

- notes,
- research documents,
- summaries,
- image descriptions,
- transcripts,
- issue discussions.

Poor candidates:

- secret values,
- raw financial streams,
- routine log lines,
- exact configuration fields,
- high-frequency telemetry.

---

## 64. Graph indexes

Use for:

- direct neighbors,
- project membership,
- provenance,
- supersession,
- citation,
- identity,
- and temporal relation lookup.

---

## 65. Time-series indexes

Use for:

- telemetry,
- health,
- metrics,
- application activity,
- financial history,
- and sensor data.

---

## 66. Geospatial indexes

Use only where location is required and permitted.

Location data is sensitive and should not be collected merely because it is available.

---

# Part XXVII — Cost and Efficiency

## 67. Avoid full reprocessing

Reprocess only when:

- content hash changes,
- relevant metadata changes,
- parser version changes,
- model version changes,
- or policy changes.

---

## 68. Cache by revision

Derived outputs should be keyed by:

```text
object revision
representation hash
model ID
prompt version
schema version
```

---

## 69. Process in batches

Batch:

- embeddings,
- OCR,
- transcript analysis,
- relation candidates,
- and capsule generation

when this reduces cost without delaying important user-visible results.

---

## 70. Spend more on durable value

High-cost processing is justified for:

- important decisions,
- legal evidence,
- major project documents,
- long-lived media,
- repeated retrieval failures,
- and high-value domain knowledge.

---

# Part XXVIII — Data-Type Policy Matrix

## 71. Summary matrix

| Data type | Preserve | Index | Segment | Default retention | Promotion |
|---|---|---|---|---|---|
| Markdown notes | Versioned | Full | Section | Permanent | Already human memory |
| PDFs/documents | Pointer or snapshot | Full | Page/section | Long-term | Suggest |
| Images | Pointer/snapshot | Metadata + OCR + description | Whole/region later | Long-term | Manual/suggest |
| Audio | Pointer/snapshot | Transcript + summary | Speaker/topic window | Policy-based | Suggest |
| Video | Pointer/snapshot | Transcript + scenes | Scene/time | Policy-based | Suggest |
| Git repositories | Source authoritative | Metadata + symbols | File/symbol | Project lifetime | Milestones only |
| Commits | Git authoritative | Structured + summary | Commit/diff | Permanent | Milestones only |
| GitHub issues/PRs | Metadata/versioned | Full discussion | Body/comment/thread | Project lifetime | Suggest |
| Email | Selective snapshot | Thread + important messages | Thread/window | Source or policy | Decisions only |
| Chat | Short raw retention | Thread/window summaries | Topic/time | 30–90 days raw | Decisions/tasks |
| Calendar | Metadata snapshot | Structured | Event | Long-term metadata | Major events |
| Tasks | State history | Structured | Task | Project lifetime | Milestones |
| Browser visits | Minimal | Metadata | Session | Short | Rare |
| Saved research | Pointer/snapshot | Full | Section | Long-term | Conclusions |
| Logs | Short raw | Exact/signature | Event bucket | Short raw | Incidents only |
| Telemetry | Short raw | Structured analytics | Time bucket | Short raw | Patterns only |
| Health | Encrypted/local | Structured aggregates | Daily/episode | Explicit | User-selected |
| Financial | Encrypted | Structured | Transaction/month | Explicit | Summaries only |
| Legal evidence | Immutable/versioned | Full + claims | Page/section | Long-term/legal hold | Case notes |
| Security findings | Evidence-based | Structured + exact | Finding/event | Policy/incident | Incident/remediation |
| Simulations | Scenario-specific | Broad within boundary | Scenario/time | Scenario policy | Explicit only |
| Secrets | Never | Never | None | Secure store only | Never |

---

# Part XXIX — Anti-Patterns

## 72. One retention policy for everything

Wrong because data types differ in:

- value,
- volume,
- privacy,
- and reconstructability.

---

## 73. One vector index for everything

Wrong because:

- structured data loses precision,
- sensitive data may leak,
- and noisy data harms retrieval.

---

## 74. Preserve every raw event forever

Wrong because:

- cost grows,
- privacy risk grows,
- and useful signals become harder to find.

---

## 75. Delete raw data but keep hidden derived influence

Wrong because deletion must follow lineage.

---

## 76. Promote every connector object to Markdown

Wrong because human memory becomes unreadable.

---

## 77. Treat summaries as canonical sources

Wrong because summaries are derived and may be incomplete.

---

## 78. Treat availability as validity

Wrong because a source may be unavailable but historically valid, or available but obsolete.

---

## 79. Let high-volume data dominate graph salience

Wrong because repetition is not importance.

---

# Part XXX — Canonical Decisions

## 80. Final decisions

1. Every major data class receives explicit preservation, indexing, relationship, promotion, retention, privacy, and deletion policies.
2. Raw evidence, metadata, derived representations, and human memory may have different retention periods.
3. Durable semantic artifacts receive deeper indexing than high-volume operational data.
4. Markdown remains permanent human-readable memory unless the user deletes it.
5. Documents use page/section-level provenance.
6. Images use layered descriptions and OCR without replacing the image.
7. Audio and video use transcript and scene/time segmentation.
8. Git remains authoritative for repository history; Smriti indexes and relates it.
9. Messages and email are summarized at thread/window level; only durable conclusions are promoted.
10. Logs and telemetry preserve change, anomaly, and incident rather than stable repetition.
11. Health and financial data are sensitive, local-first, and primarily structured.
12. Legal and forensic data require stronger preservation, authenticity, and chain-of-custody rules.
13. Security data requires explicit authorization scope.
14. Simulated and real data remain strictly isolated.
15. Secrets never enter general memory storage or model context.
16. Promotion into Markdown is selective and evidence-linked.
17. Retention is layered and may remove raw data while preserving approved summaries or tombstones.
18. Purge follows lineage through indexes, relations, capsules, snapshots, and derived outputs.
19. Storage may be divided into hot, warm, cold, and rebuildable tiers.
20. Indexing method is chosen by data type rather than convenience.

---

# Final Definition

> **Smriti applies data-type-aware memory policies so that each source is preserved, indexed, related, summarized, promoted, retained, and deleted according to its semantic value, evidence value, sensitivity, volume, source stability, temporal importance, and reconstructability. The system preserves meaningful continuity without turning every raw record into permanent memory.**
