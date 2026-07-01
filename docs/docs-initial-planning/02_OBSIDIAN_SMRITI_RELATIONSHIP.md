# Obsidian–Smriti Relationship

**Document:** `02_OBSIDIAN_SMRITI_RELATIONSHIP.md`  
**Status:** Canonical planning decision  
**Scope:** The role of Obsidian inside Smriti, Markdown ownership, YAML synchronization, note identity, external-data references, field authority, conflict handling, and future Whimsical integration  
**Depends on:**  
- `00_REVISED_PROJECT_VISION.md`  
- `01_WHIMSICAL_SMRITI_SYSTEM_BOUNDARY.md`

---

## 1. Purpose

Obsidian is a central part of the Smriti vision, but it is not the complete Smriti system.

The correct relationship is:

> **Obsidian is the focused human-readable memory workspace. Smriti is the wider persistent memory substrate surrounding and connecting it.**

Obsidian is where the user writes and manages meaningful Markdown memory.

Smriti is where the system maintains:

- durable identity,
- structured metadata,
- external references,
- indexes,
- relationships,
- timelines,
- provenance,
- snapshots,
- and machine-oriented state.

The goal is to preserve both:

1. **human readability and control**, and  
2. **machine-scale memory and connectivity**.

The system must avoid both extremes:

```text
Wrong extreme 1:
Everything is dumped into Obsidian.

Wrong extreme 2:
Everything is hidden in an external database and the user loses visibility.

Correct model:
Human-readable Markdown + synchronized YAML + richer Smriti state.
```

---

# Part I — Obsidian's Core Role

## 2. Obsidian is the human-memory workspace

Obsidian is the main workspace for memory that is consciously authored, reviewed, and preserved by the user.

This includes:

- learning notes,
- daily notes,
- journals,
- self-observations,
- personal progress,
- project notes,
- architecture notes,
- project documentation,
- decisions,
- reflections,
- philosophies,
- experiments,
- research conclusions,
- long-term understanding,
- and the Karpathy-inspired compiled wiki.

These records are meaningful because a person can:

- read them,
- edit them,
- understand them,
- reorganize them,
- version them,
- and preserve them independently of Smriti.

Markdown remains the durable human-readable memory format.

---

## 3. Obsidian is not merely a viewer

Obsidian should not be reduced to a passive display layer.

It remains:

- a Markdown editor,
- a note-management environment,
- a project-documentation workspace,
- a journal,
- a thinking environment,
- a wiki environment,
- a human classification surface,
- and a review interface for selected Smriti state.

However, it should not be forced to become:

- a universal file viewer,
- an email database,
- a message archive,
- a media library,
- a vector database,
- a log platform,
- a stream processor,
- or the complete control interface for Whimsical and Smriti.

Those broader functions eventually belong in Whimsical.

---

## 4. Obsidian is not the whole brain

The Smriti brain includes both:

```text
Human-authored memory
    Obsidian Markdown

External and machine-observed memory
    images, videos, documents, Git data,
    connector records, events, logs, streams

Structured memory
    metadata, relations, provenance, time,
    snapshots, indexes, permissions

Derived memory
    summaries, embeddings, descriptions,
    context capsules, relation candidates
```

Obsidian exposes the human-readable layer and selected projections of the rest.

The complete cross-format system is not required to fit into Markdown.

---

# Part II — Source of Truth

## 5. Markdown body authority

The Markdown body is authoritative for human-authored meaning.

Examples:

- explanations,
- reasoning,
- reflections,
- decisions,
- lessons,
- project history,
- philosophies,
- journal content,
- and wiki text.

Smriti may:

- index it,
- summarize it,
- connect it,
- version its derived representations,
- and suggest changes.

Smriti must not silently rewrite human-authored content.

Any AI-generated rewrite or expansion should be:

- proposed,
- visible,
- reviewable,
- attributable,
- and reversible.

---

## 6. YAML authority

YAML is the human-readable metadata and control surface attached to a Markdown note.

It should expose enough state that the note remains understandable without opening Smriti's database.

YAML may include:

- stable identity,
- note type,
- lifecycle state,
- project,
- domain,
- subject,
- topic,
- privacy,
- priority,
- human-confirmed relationships,
- selected sources,
- synchronization state,
- and concise Smriti summaries.

YAML is not the runtime database.

Smriti should parse YAML during synchronization, then use indexed database state for normal retrieval and graph operations.

---

## 7. Smriti database authority

Smriti's database is authoritative for machine-managed operational state such as:

- content hashes,
- current indexed revision,
- embeddings,
- embedding models,
- connector IDs,
- source availability,
- automatic relationships,
- relation confidence,
- access statistics,
- processing state,
- snapshot references,
- event history,
- retrieval salience,
- cache state,
- and synchronization internals.

These fields should not clutter the visible YAML unless a compact summary benefits the user.

---

## 8. External source authority

For external objects, the original system generally remains the source of truth.

Examples:

```text
Git commit
    Git repository

GitHub issue
    GitHub while connected

Image
    filesystem or media library

Email
    email provider

Calendar event
    calendar provider

PDF
    original file or cloud source
```

Smriti stores:

- stable internal identity,
- source pointers,
- selected snapshots,
- normalized metadata,
- provenance,
- and relationships.

Obsidian may display a concise reference, but does not become the canonical storage location for every external object.

---

# Part III — The Three-Layer Note Model

## 9. Layer 1: Markdown body

The Markdown body contains the actual human knowledge.

Example:

```markdown
# Whimsical–Smriti Boundary

Whimsical owns orchestration, reasoning, tools, and the complete interface.

Smriti owns durable identity, relationships, provenance, snapshots, and memory state.

## Decision

Whimsical may propose memory changes but cannot write Smriti tables directly.
```

This content should remain readable with no Smriti service running.

---

## 10. Layer 2: YAML projection

The YAML gives the human a compact view of note identity and state.

Example:

```yaml
---
id: decision_01JBOUNDARY
schema_version: 2

type: decision
status: active
validity: current

project:
  - project_01JWHIMSICAL
  - project_01JSMRITI

domain: architecture
topic: system-boundary
privacy: private

connects_to:
  - note_01JMEMORYMODEL
  - note_01JCONNECTORS

smriti_sync: clean
smriti_version: 17
smriti_connections: "6 notes · 2 projects · 1 repository"
smriti_attention: none
---
```

This remains useful to the human even though the complete graph is external.

---

## 11. Layer 3: Smriti operational record

The Smriti record may additionally contain:

```text
content hash
current file path
previous paths
embedding state
retrieval profile
automatic relationships
external connector references
source snapshots
access history
relation evidence
derived descriptions
timeline events
graph revision
```

The user does not need to see all of this in frontmatter.

Whimsical may later provide the complete interactive view.

---

# Part IV — Note Identity

## 12. Stable identity is independent of path

A note's identity must not depend on:

- filename,
- folder,
- Obsidian display title,
- or current vault location.

Example:

```yaml
id: note_01JARCHITECTURE
```

The note may move from:

```text
02-Active/Whimsical/Architecture.md
```

to:

```text
08-Archive/Whimsical/Architecture.md
```

Its identity remains:

```text
note_01JARCHITECTURE
```

Smriti updates the current path but preserves:

- relationships,
- history,
- snapshots,
- citations,
- and external references.

---

## 13. Legacy IDs

Existing note IDs should not be discarded.

Example:

```yaml
id: note_01JARCHITECTURE
legacy_id: nt-20260503110642
```

Smriti can use aliases so previous references remain valid.

Migration should preserve continuity rather than rewrite the entire vault at once.

---

## 14. Note creation

When a new Smriti-aware note is created:

1. the Obsidian plugin requests or generates a stable ID;
2. the note template includes the ID;
3. Smriti registers the note;
4. Smriti stores the vault and path;
5. the first content hash is calculated;
6. human-visible YAML is synchronized;
7. indexing begins according to policy.

If Smriti is unavailable, the plugin may generate a collision-safe offline ID and register it later.

---

# Part V — YAML Field Ownership

## 15. Field categories

Every synchronized YAML field must belong to one of four categories.

### A. Human-owned fields

The user is authoritative.

Examples:

```text
title
topic
summary
context
tags
priority
privacy
human-selected project
```

Smriti mirrors these fields into its database.

---

### B. Shared fields

Both Smriti and the user may affect them, but changes require versioned synchronization.

Examples:

```text
status
validity
supersedes
confirmed relations
selected sources
wiki state
```

Shared fields need explicit conflict handling.

---

### C. Smriti-generated fields

Smriti writes these as compact human-readable projections.

Examples:

```text
smriti_sync
smriti_version
smriti_connections
smriti_attention
smriti_review_due
smriti_conflicts
smriti_wiki_state
```

These fields summarize operational state.

They are not the runtime source of truth.

---

### D. Machine-only fields

These stay outside YAML.

Examples:

```text
embedding vector
embedding model ID
chunk offsets
content hash
parser version
connector cursor
retry count
raw source IDs
cache status
relation score
stream watermark
queue state
```

---

## 16. Field authority matrix

| Field | Primary owner | Direction | Human editable |
|---|---|---|---:|
| `id` | Smriti/plugin at creation | Smriti → YAML | No |
| `legacy_id` | Smriti migration | Smriti → YAML | No |
| `schema_version` | Smriti schema registry | Smriti → YAML | No |
| `title` | Human | YAML → Smriti | Yes |
| `type` | Human/shared | Bidirectional | Yes |
| `status` | Human/shared | Bidirectional | Yes |
| `validity` | Shared | Bidirectional | Yes, with validation |
| `project` | Human/shared | Bidirectional | Yes |
| `domain` | Human | YAML → Smriti | Yes |
| `subject` | Human | YAML → Smriti | Yes |
| `topic` | Human | YAML → Smriti | Yes |
| `language` | Human/system suggestion | Bidirectional | Yes |
| `summary` | Human or approved AI | Bidirectional | Yes |
| `context` | Human | YAML/body → Smriti | Yes |
| `tags` | Human | YAML → Smriti | Yes |
| `keywords` | Human/approved AI | Bidirectional | Yes |
| `priority` | Human | YAML → Smriti | Yes |
| `privacy` | Human/policy | YAML → Smriti | Yes |
| `sources` | Human-selected | Bidirectional | Yes |
| `connects_to` | Human-confirmed | Bidirectional | Yes |
| `supersedes` | Shared | Bidirectional | Yes |
| `smriti_sync` | Smriti | Smriti → YAML | No |
| `smriti_version` | Smriti | Smriti → YAML | No |
| `smriti_connections` | Smriti | Smriti → YAML | No |
| `smriti_attention` | Smriti | Smriti → YAML | No |
| `smriti_review_due` | Smriti/shared | Smriti → YAML | Optional |
| `smriti_conflicts` | Smriti | Smriti → YAML | No |
| `smriti_wiki_state` | Smriti | Smriti → YAML | No |

A more complete field schema belongs in the later metadata and object-model document.

---

# Part VI — YAML Synchronization

## 17. YAML is synchronized, not queried at runtime

Smriti should not repeatedly parse all YAML during every query.

Correct flow:

```text
Note created or changed
        ↓
Plugin detects save
        ↓
YAML and body changes are parsed
        ↓
Patch is validated
        ↓
Smriti database is updated
        ↓
Indexes and graph are updated
        ↓
Runtime search uses indexed state
```

This provides:

- speed,
- predictable validation,
- easier migrations,
- and reduced repeated parsing.

---

## 18. Bidirectional synchronization

### Human change

Example:

```yaml
status: active
```

becomes:

```yaml
status: archived
```

The plugin sends a versioned patch to Smriti.

Smriti:

- validates the object revision,
- updates lifecycle state,
- records the transition,
- updates affected graph state,
- adjusts retrieval behavior,
- and returns a new YAML projection.

---

### Smriti change

Example:

Smriti detects that a note is superseded by a newly confirmed decision.

Smriti does not directly overwrite the file from a backend process.

Instead:

1. Smriti creates a validated sync patch;
2. the Obsidian plugin checks the note revision;
3. the plugin applies the update through the Obsidian API;
4. the plugin returns the resulting hash and version;
5. Smriti records the synchronization result.

---

## 19. Preventing synchronization loops

Every synchronized note needs:

- note revision,
- YAML revision,
- last write origin,
- content hash,
- and synchronization state.

Example internal state:

```json
{
  "object_id": "note_01JARCHITECTURE",
  "smriti_revision": 17,
  "yaml_revision": 17,
  "last_write_origin": "smriti",
  "sync_status": "clean"
}
```

A Smriti-generated YAML update must not be interpreted as a new human edit.

---

## 20. Conflict handling

A conflict occurs when both sides change the same shared field from the same previous revision.

Example:

```text
Obsidian:
    status changed to active

Smriti:
    status changed to superseded
```

The system should not silently choose one.

The YAML projection may show:

```yaml
smriti_sync: conflict
smriti_attention: "Status changed in both Obsidian and Smriti"
```

The plugin presents:

```text
Obsidian value: active
Smriti value: superseded

[Keep Obsidian]
[Keep Smriti]
[Review history]
```

The user remains authoritative for meaningful conflicts.

---

## 21. Offline editing

A user may edit notes while Smriti is unavailable.

The plugin should preserve:

- local note revision,
- changed fields,
- previous synchronized revision,
- and write origin.

When Smriti returns:

1. changed notes are discovered;
2. hashes and revisions are compared;
3. non-conflicting changes are synchronized;
4. conflicts are surfaced;
5. no silent full-file overwrite occurs.

---

# Part VII — External Data and Obsidian

## 22. External objects do not all become Markdown

Smriti may know about:

- images,
- videos,
- PDFs,
- Git commits,
- GitHub issues,
- emails,
- messages,
- browser sessions,
- logs,
- and streams.

Obsidian should not create a Markdown file for every one of these objects.

Instead, external data may appear in Obsidian as:

- selected durable references,
- human-written summaries,
- promoted memories,
- live Smriti panels,
- generated views,
- or compact YAML counts.

---

## 23. Three levels of external visibility

### Level 1 — Explicit Markdown reference

Used when the external object is important to the human meaning of the note.

Example:

```markdown
## Supporting evidence

- [Architecture diagram](smriti://image/01JDIAGRAM)
- [Git milestone](smriti://commit/01JMILESTONE)
```

---

### Level 2 — Dynamic Smriti view

The note may request a live view:

```text
Related images
Related commits
Recent project activity
Supporting documents
Connected conversations
```

The actual results are queried from Smriti and shown by the plugin.

They do not need to be written into the Markdown file.

---

### Level 3 — Machine-only relationship

Some external relationships are useful for retrieval but not worth showing in the note.

Examples:

- automatic similarity candidates,
- background connector references,
- low-salience event links,
- operational index state.

These remain in Smriti and may appear later in Whimsical.

---

## 24. YAML connection summaries

A compact YAML field may help the human understand that a note is connected to a wider context.

Example:

```yaml
smriti_connections: "8 notes · 5 images · 2 documents · 1 repository"
```

This is a summary, not the complete relationship list.

The complete graph belongs in Smriti and later Whimsical.

---

## 25. Avoiding YAML churn

Smriti should not rewrite YAML every time a minor automatic relation changes.

Generated summaries should update when:

- the note is opened,
- the user requests refresh,
- a meaningful state changes,
- synchronization completes,
- a conflict appears,
- an attention condition appears,
- or a scheduled low-frequency projection refresh runs.

Detailed live counts belong mainly in the plugin panel.

---

# Part VIII — Archiving, Supersession, and Deletion

## 26. Archive

Archiving means:

- the note remains part of history,
- the note is no longer current by default,
- historical retrieval remains possible,
- relationships may become historical,
- and dependent content may require review.

Archive does not mean delete.

---

## 27. Supersession

Supersession means:

- the note or decision remains historically important,
- a newer object replaces its current authority,
- provenance remains intact,
- and retrieval should prefer the newer object for current questions.

Example:

```text
decision_old
    superseded_by
decision_new
```

The old note should not be erased.

---

## 28. Deletion

Deletion may involve:

- Markdown file removal,
- tombstone creation,
- derived-index invalidation,
- relation cleanup,
- snapshot policy,
- and lineage-aware deletion.

The user must be able to distinguish:

```text
Remove from Obsidian
Archive in Smriti
Disconnect source
Delete local representation
Purge all derived memory
```

These are not the same action.

---

# Part IX — Obsidian Plugin Responsibilities

## 29. Core plugin responsibilities

The plugin should eventually provide:

- stable-ID creation,
- YAML schema validation,
- safe synchronization,
- conflict resolution,
- Smriti status display,
- related-note and external-object views,
- provenance inspection,
- archive/supersede controls,
- relation confirmation,
- memory-promotion actions,
- and connection-health indicators.

The plugin should not contain the complete Smriti business logic.

It should communicate through versioned Smriti APIs.

---

## 30. Plugin side panel

A note side panel may display:

```text
SMRITI CONTEXT

State
    Active
    Current
    Synchronized

Connections
    8 related notes
    5 images
    2 documents
    1 repository

Attention
    1 possible contradiction
    Review due in 6 days
    1 wiki article may be stale

Sources
    3 human-confirmed
    4 connector-derived
```

The panel is a live view.

The Markdown file remains clean.

---

## 31. Human confirmation actions

The plugin may allow the user to:

- confirm a relation,
- reject a relation,
- promote an external object into a note,
- archive a note,
- mark a note superseded,
- correct an entity,
- resolve a conflict,
- approve a generated summary,
- or request a detailed Whimsical view.

These actions are sent to Smriti as validated patches.

---

# Part X — Future Whimsical Relationship

## 32. Obsidian remains important after Whimsical matures

Whimsical's future universal interface does not make Obsidian irrelevant.

Obsidian remains valuable for:

- focused writing,
- local Markdown ownership,
- personal reflection,
- note organization,
- offline authoring,
- and human-readable durability.

Whimsical becomes the broader cross-format environment.

---

## 33. Division of interface responsibility

### Obsidian

Best for:

- writing,
- reading Markdown,
- editing YAML,
- journaling,
- wiki authoring,
- and focused note management.

### Whimsical

Best for:

- all-data project workspaces,
- images and media,
- code and repositories,
- messages and events,
- connector state,
- full relationship graphs,
- historical timelines,
- search modes,
- agents,
- tools,
- approvals,
- and audit.

Canonical relationship:

```text
Obsidian:
    focused Markdown memory workspace

Whimsical:
    complete unrestricted-by-format system interface
```

---

## 34. Opening related data

A user may begin in Obsidian and then open the complete object context in Whimsical.

Example:

```text
Obsidian note
    "Whimsical Architecture"

[Open full context in Whimsical]
        ↓
Notes
Images
Documents
Commits
Research
Timeline
Graph
Decisions
Sources
```

This preserves Obsidian's simplicity without limiting the larger system.

---

# Part XI — Required Principles

## 35. Human readability

A Markdown note should remain useful when:

- Smriti is stopped,
- Whimsical is unavailable,
- embeddings are missing,
- or models are replaced.

The user should not need the database merely to understand their own note.

---

## 36. Machine efficiency

Smriti should not rely on repeatedly scanning all YAML at query time.

Synchronization and indexing should convert human-visible metadata into efficient structures.

---

## 37. Transparency

The user should be able to tell:

- what they wrote,
- what a connector observed,
- what Smriti derived,
- what a model inferred,
- and what was human-confirmed.

---

## 38. Reversibility

Generated metadata and relationships should be:

- versioned,
- attributable,
- reviewable,
- and reversible.

Human-authored meaning must not be silently overwritten.

---

## 39. No unnecessary duplication

Do not duplicate every external source into Markdown.

Do not duplicate every graph relation into YAML.

Do not duplicate every source file into Smriti storage.

Store only what each layer needs.

---

# Part XII — Anti-Patterns

## 40. YAML as the complete database

Wrong because it creates:

- large frontmatter,
- repeated parsing,
- merge conflicts,
- Git noise,
- and weak support for external data.

---

## 41. Database-only invisible metadata

Wrong because the user loses:

- understanding,
- control,
- portability,
- and trust.

Selected state must remain visible through YAML and the plugin.

---

## 42. One Markdown note per external object

Wrong for:

- messages,
- commits,
- logs,
- images,
- sensor events,
- and connector records.

External objects should become Markdown only when promoted into durable human memory.

---

## 43. Backend rewriting open notes

Wrong because it risks:

- lost edits,
- YAML corruption,
- race conditions,
- and confusing conflicts.

Writes should be mediated by the Obsidian plugin.

---

## 44. Automatic relation truth

Wrong because inferred relationships may be inaccurate.

Machine-generated relations should remain:

- candidate,
- provisional,
- or stable,

until deterministic evidence or human confirmation makes them confirmed.

---

# Part XIII — Canonical Decisions

## 45. Final decisions

1. Obsidian is the primary human-readable Markdown workspace.
2. Obsidian is not the complete Smriti system.
3. Markdown body remains authoritative for human-authored meaning.
4. YAML remains important as a synchronized human control and status projection.
5. Smriti's database is authoritative for machine-managed operational state.
6. External files and connector data remain outside the vault unless deliberately promoted or attached.
7. Stable Smriti IDs connect notes to the wider graph.
8. YAML is parsed during synchronization, not used as the runtime graph.
9. Smriti-generated YAML fields summarize state rather than dumping complete metadata.
10. Human edits to shared YAML fields must update Smriti through versioned synchronization.
11. Smriti writes to Markdown through the Obsidian plugin, not through uncontrolled backend file writes.
12. Conflicts must be visible and resolved explicitly.
13. Archiving, supersession, deletion, and source disconnection are different states.
14. Whimsical eventually provides the complete cross-format view.
15. Obsidian remains valuable even after Whimsical matures.

---

# Final Definition

> **Obsidian is the human-readable memory workspace where the user writes, reflects, documents, and manages durable Markdown knowledge. Smriti surrounds that workspace with stable identity, structured metadata, external references, relationships, time, provenance, indexing, and synchronization. YAML keeps the relationship visible to the human, while Whimsical eventually exposes the complete unrestricted-by-format system.**
