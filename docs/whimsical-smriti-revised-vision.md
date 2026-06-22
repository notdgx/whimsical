# Whimsical and Smriti — Revised Unified Vision

**Document type:** Architectural vision and product-direction report  
**Status:** New canonical direction  
**Date:** 2026-06-22  
**Scope:** Whimsical, Smriti, Obsidian integration, external data, metadata synchronization, and the future universal interface

---

## 1. Executive summary

The project consists of two closely connected forms of intelligence:

> **Smriti remembers, relates, reconstructs, and preserves continuity.**  
> **Whimsical interprets intention, orchestrates capabilities, acts, verifies, and presents the complete system to the user.**

Obsidian remains deeply important, but it is not the complete interface or complete storage model of Smriti.

Obsidian is the focused environment in which the user writes, edits, navigates, and understands human-readable Markdown memory:

- learning notes,
- project documentation,
- decisions,
- daily notes,
- journals,
- philosophies,
- personal observations,
- research conclusions,
- progress records,
- and the compiled Karpathy-style wiki.

However, a real personal memory system must also understand information that cannot naturally or safely be placed inside an Obsidian vault:

- images,
- video,
- audio,
- PDFs,
- DOCX files,
- slides,
- source-code repositories,
- Git history,
- emails,
- calendar events,
- browser data,
- application data,
- connector records,
- event streams,
- logs,
- telemetry,
- temporary observations,
- system state,
- permissions,
- embeddings,
- derived relationships,
- and other machine-oriented metadata.

These external objects are still part of the Smriti brain. They are registered, indexed, related, and retrieved through Smriti without being converted into thousands of Markdown files.

The mature system therefore has three major surfaces:

```text
Obsidian
    Focused human authoring and Markdown-memory environment

Smriti
    Persistent identity, state, graph, retrieval, provenance,
    synchronization and memory-reconstruction substrate

Whimsical
    Future unrestricted universal interface, executive intelligence
    and control plane across all supported data types and capabilities
```

The goal is neither to dump everything into Obsidian nor to hide everything inside an invisible database.

The goal is:

> **Human-readable memory synchronized with a richer machine-readable memory graph, eventually presented without format restrictions through Whimsical.**

---

## 2. The problem being solved

Modern personal information is fragmented.

A person’s meaningful life and work may be spread across:

- notes,
- journals,
- files,
- code repositories,
- emails,
- chats,
- browser sessions,
- images,
- recordings,
- cloud drives,
- project folders,
- task systems,
- calendars,
- device logs,
- and many different applications.

Obsidian is excellent for human-readable thought, but it is not designed to become:

- an email database,
- a photo-library database,
- a vector store,
- a stream processor,
- a log platform,
- a Git analytics system,
- a universal file renderer,
- or the complete operational interface for an intelligence system.

At the same time, replacing Markdown with only a hidden database would make the system machine-centric and difficult for a person to understand or control.

The revised vision resolves this by giving different responsibilities to different layers.

---

## 3. Canonical system model

```text
                           HUMAN INTENTION
                                  │
                                  ▼
                           ┌─────────────┐
                           │ WHIMSICAL   │
                           │ Executive   │
                           │ intelligence│
                           └──────┬──────┘
                                  │
                interprets, plans, orchestrates, verifies
                                  │
                                  ▼
                           ┌─────────────┐
                           │   SMRITI    │
                           │ Persistent  │
                           │ memory and  │
                           │ context     │
                           └──────┬──────┘
                                  │
              ┌───────────────────┼────────────────────┐
              │                   │                    │
              ▼                   ▼                    ▼
      ┌──────────────┐   ┌────────────────┐   ┌─────────────────┐
      │ OBSIDIAN     │   │ EXTERNAL DATA  │   │ DERIVED SYSTEM  │
      │ Markdown     │   │ AND CONNECTORS │   │ STATE           │
      │ memory       │   │                │   │                 │
      ├──────────────┤   ├────────────────┤   ├─────────────────┤
      │ Notes        │   │ Images         │   │ Embeddings      │
      │ Journals     │   │ Videos         │   │ Search indexes  │
      │ Projects     │   │ Documents      │   │ Graph scores    │
      │ Decisions    │   │ Repositories   │   │ Access history  │
      │ Wiki         │   │ Emails         │   │ Sync state      │
      │ Philosophy   │   │ Logs/streams   │   │ Provenance      │
      └──────────────┘   └────────────────┘   └─────────────────┘
```

All three lower domains belong to Smriti.

They are not required to use the same storage format.

---

# Part I — Product identities

## 4. Smriti

Smriti is the persistent memory intelligence.

Its purpose is not merely to store information or retrieve semantically similar fragments. It preserves and reconstructs continuity across:

- time,
- projects,
- decisions,
- people,
- sources,
- changes,
- revisions,
- contradictions,
- external artifacts,
- and the current context of the user.

Smriti should answer questions such as:

- What was I trying to accomplish?
- What did I decide, and why?
- Which decision replaced an older one?
- Which notes, files, commits, conversations, and sources contributed to this project?
- Which external artifact supports this claim?
- What was true at a particular time?
- What remains current?
- Which memory is relevant now?
- Which relationships were confirmed by the user?
- Which relationships were inferred by the system?
- What changed after a note or project was archived?
- Which derived views or wiki articles may now be stale?

Smriti is therefore both:

1. a human-memory system centred around durable Markdown, and  
2. a machine-memory system capable of understanding external objects, relationships, timelines, state, and provenance.

---

## 5. Whimsical

Whimsical is the executive intelligence and complete user-facing control plane.

It receives an intention and can:

- reconstruct context through Smriti,
- search internal and external information,
- research missing facts,
- plan work,
- select tools,
- select skills,
- delegate to agents,
- coordinate applications,
- initiate actions,
- observe results,
- verify outcomes,
- display the complete data context,
- and return the result to Smriti as remembered history.

Whimsical is not restricted to a chat interface.

Its mature web interface should support dedicated renderers and workspaces for:

- Markdown,
- images,
- video,
- audio,
- PDFs,
- DOCX,
- slides,
- code,
- repositories,
- commits,
- email threads,
- calendars,
- tasks,
- logs,
- event streams,
- charts,
- timelines,
- knowledge graphs,
- connector data,
- tools,
- agents,
- skills,
- automations,
- permissions,
- and system state.

Whimsical becomes the unrestricted primary interface of the mature system.

---

## 6. Obsidian

Obsidian remains the focused human authoring and Markdown-memory environment.

It is where the user naturally writes and manages:

- knowledge notes,
- learning notes,
- project pages,
- architecture notes,
- project histories,
- daily notes,
- journals,
- philosophical reflections,
- decisions,
- research conclusions,
- personal progress,
- self-observations,
- important events,
- and the compiled wiki.

Obsidian is not reduced to a passive viewer.

It remains:

- a Markdown editor,
- a thinking environment,
- a note-navigation system,
- a project-documentation workspace,
- a journal,
- a human-review surface,
- and a focused interface into Smriti.

However, it is not forced to become the universal interface for every file format and data source.

---

# Part II — One brain, multiple representations

## 7. The central principle

The Smriti brain contains more than Markdown.

```text
SMRITI BRAIN
│
├── Human-authored memory
│   └── Obsidian Markdown
│
├── External and machine-observed memory
│   ├── files
│   ├── media
│   ├── connectors
│   ├── application records
│   ├── events
│   └── streams
│
├── Structured memory
│   ├── entities
│   ├── relationships
│   ├── timelines
│   ├── state
│   ├── provenance
│   └── permissions
│
└── Derived memory
    ├── embeddings
    ├── summaries
    ├── chunks
    ├── search indexes
    ├── confidence
    └── reconstruction state
```

Obsidian displays the human-readable part of the brain.

Smriti understands and manages the complete brain.

Whimsical eventually displays the complete brain without Obsidian’s format restrictions.

---

## 8. Every important object receives a stable identity

A stable ID connects all representations.

Examples:

```text
smriti://note/01J...
smriti://project/01J...
smriti://decision/01J...
smriti://image/01J...
smriti://video/01J...
smriti://document/01J...
smriti://repository/01J...
smriti://commit/01J...
smriti://email/01J...
smriti://event/01J...
smriti://person/01J...
smriti://skill/01J...
```

A Markdown note may be moved, renamed, reorganized, archived, restored, or superseded without losing its identity.

Example:

```yaml
id: smriti://decision/01JWHIMSICALARCH
```

The file path may change:

```text
02-Active/Whimsical/Architecture.md
```

to:

```text
08-Archive/Whimsical/Architecture.md
```

But the Smriti ID remains the same.

Therefore relationships remain stable:

```text
project:whimsical
    has_decision → decision:01JWHIMSICALARCH

image:architecture-v3
    illustrates → decision:01JWHIMSICALARCH

commit:7f91c0a
    implements → decision:01JWHIMSICALARCH

wiki:whimsical-architecture
    compiled_from → decision:01JWHIMSICALARCH
```

---

## 9. One object may have multiple representations

A single real-world object may appear in several forms.

Example: a meeting.

```text
meeting:whimsical-architecture
├── calendar event
├── video recording
├── audio track
├── transcript
├── summary note
├── participants
├── action items
└── related project
```

These are not unrelated records.

Smriti understands that they represent the same event.

Obsidian may contain only the human-written meeting summary.

Whimsical may later display the video, transcript, action items, participants, timeline, and project links together.

---

# Part III — Markdown, YAML, and the Smriti database

## 10. The three-part note model

Every Smriti-aware Markdown note has three conceptual layers.

### 10.1 Markdown body

The source of truth for human-authored knowledge and meaning.

It contains:

- explanations,
- reasoning,
- reflections,
- project documentation,
- personal context,
- journal content,
- decisions,
- lessons,
- and wiki content.

### 10.2 YAML synchronization surface

A compact, human-readable representation of selected identity, state, classification, and Smriti status.

It allows a person to understand and control the note without opening a database.

### 10.3 Smriti database representation

The complete operational object used by:

- search,
- graph traversal,
- retrieval,
- connector linking,
- event handling,
- state transitions,
- provenance,
- embeddings,
- permissions,
- and derived intelligence.

---

## 11. YAML is not the runtime database

The system must not perform normal graph queries or searches by repeatedly parsing the entire vault.

Instead:

```text
Note saved or changed
        ↓
YAML and body parsed during synchronization
        ↓
Validated changes written to Smriti database
        ↓
Runtime operations use indexed Smriti state
```

Therefore:

> **YAML is a synchronized human-readable control and status surface, not the main runtime database.**

Smriti still reads YAML during synchronization because human changes must be respected.

---

## 12. YAML field ownership

YAML fields should be divided into four classes.

### 12.1 Human-owned fields

The user edits these in Obsidian.

```yaml
title:
type:
project:
topics:
summary:
privacy:
```

The YAML change is synchronized into Smriti.

### 12.2 Shared state fields

Both the user and Smriti may affect these, but changes must pass through synchronization and validation.

```yaml
status:
supersedes:
related:
people:
sources:
```

Examples:

- the user archives a note,
- the user confirms a relationship,
- Smriti marks a note as superseded after a reviewed decision,
- Smriti suggests that a wiki source became stale.

### 12.3 Smriti-generated visualization fields

These are compact projections written by Smriti for the human.

```yaml
smriti_sync:
smriti_last_sync:
smriti_connections:
smriti_attention:
smriti_graph_version:
```

These are not the operational source used by search or graph traversal.

They summarize the current database state.

### 12.4 Machine-only fields

These never need to appear in Obsidian.

Examples:

- embedding vectors,
- chunk offsets,
- file hashes,
- parser versions,
- connector cursors,
- retry state,
- queue IDs,
- cache records,
- retrieval scores,
- co-occurrence counters,
- raw API IDs,
- temporary confidence features,
- event-stream checkpoints.

---

## 13. Recommended standard YAML projection

```yaml
---
# Human-visible identity and control
id: smriti://project/01JWHIMSICAL
type: project
status: active
created: 2026-06-19
updated: 2026-06-22
project: whimsical
topics:
  - ai-orchestration
  - persistent-memory
privacy: private

# Human-confirmed semantic state
supersedes: []
related:
  - smriti://project/01JSMRITI

# Smriti-generated compact visualization
smriti_sync: clean
smriti_graph_version: 17
smriti_last_sync: 2026-06-22T20:15:00+05:30
smriti_connections: "12 notes · 4 connectors · 5 images · 3 documents · 1 codebase"
smriti_attention: "2 unresolved decisions"
---
```

The database may contain hundreds of related records, but YAML displays only a compact summary.

---

## 14. What must not be placed in YAML

Do not dump complete machine state into frontmatter.

Bad example:

```yaml
related_git_commits:
  - commit-1
  - commit-2
  - commit-3
  - hundreds more

related_images:
  - image-1
  - image-2

connector_payload_hashes:
  - ...
```

This would cause:

- huge frontmatter,
- constant file modifications,
- Git noise,
- synchronization conflicts,
- slower vault processing,
- visual clutter,
- and reduced trust.

YAML should answer:

- What is this note?
- What state is it in?
- Which project or topic does it belong to?
- Is it synchronized?
- How connected is it?
- Does it need attention?

The detailed data belongs in the Smriti panel and, later, Whimsical.

---

# Part IV — Synchronization model

## 15. Bidirectional synchronization

```text
┌────────────────────────────┐
│ Obsidian Markdown + YAML   │
└──────────────┬─────────────┘
               │ save/change
               ▼
┌────────────────────────────┐
│ Smriti Obsidian plugin     │
│ detects meaningful changes│
└──────────────┬─────────────┘
               │ sends patch
               ▼
┌────────────────────────────┐
│ Smriti synchronization     │
│ engine                     │
│ validate · resolve · apply │
└──────────────┬─────────────┘
               ▼
┌────────────────────────────┐
│ Smriti database and graph  │
└──────────────┬─────────────┘
               │ projection
               ▼
┌────────────────────────────┐
│ Obsidian plugin updates    │
│ generated YAML fields      │
└────────────────────────────┘
```

The backend should not directly and blindly overwrite open Markdown files.

The safer design is:

1. Smriti returns a validated patch or generated projection.
2. The Obsidian plugin performs the actual write through the Obsidian API.
3. The write is tagged as Smriti-originated.
4. The plugin does not send the same generated write back as a new human edit.

---

## 16. Preventing synchronization loops

Each note requires synchronization versions.

Example:

```yaml
smriti_graph_version: 17
smriti_sync: clean
```

Internal state:

```json
{
  "object_id": "smriti://project/01JWHIMSICAL",
  "db_version": 17,
  "yaml_version": 17,
  "last_write_origin": "smriti",
  "sync_status": "clean"
}
```

This prevents:

```text
Human changes YAML
→ Smriti updates database
→ Smriti writes YAML
→ plugin sees the write
→ sends it back as another human change
→ infinite loop
```

---

## 17. Conflict handling

A conflict occurs when both representations changed from the same previous version.

Example:

```text
Obsidian version 17:
status changed to active

Smriti version 18:
status changed to archived
```

Smriti must not silently choose one.

The note projection becomes:

```yaml
smriti_sync: conflict
smriti_attention: "Status changed in both Obsidian and Smriti"
```

The panel shows:

```text
Obsidian value: active
Smriti value: archived

[Keep Obsidian]
[Keep Smriti]
[Review history]
```

Human authority remains explicit.

---

## 18. Example: archiving a note

The user changes:

```yaml
status: active
```

to:

```yaml
status: archived
```

The plugin sends:

```json
{
  "object_id": "smriti://decision/01JARCH",
  "base_version": 16,
  "changes": {
    "status": {
      "old": "active",
      "new": "archived"
    }
  }
}
```

Smriti then:

1. updates the object state;
2. records `archived_at`;
3. removes it from default-current retrieval;
4. preserves it in historical retrieval;
5. changes active graph relationships into historical relationships where appropriate;
6. updates the project timeline;
7. marks dependent wiki articles or summaries as potentially stale;
8. preserves provenance;
9. updates Obsidian’s generated projection.

Archiving does not delete the memory.

It changes how that memory participates in current reasoning.

---

# Part V — External memory registry

## 19. Why an external memory registry is required

Many things belong to the user’s memory but do not belong physically inside the Obsidian vault.

Examples:

- image libraries,
- recorded video,
- audio,
- large documents,
- code repositories,
- Git commits,
- email threads,
- cloud files,
- browser research,
- application records,
- logs,
- sensors,
- and streams.

Smriti requires an external memory registry that answers:

- What is this object?
- Where does it currently exist?
- Which system owns it?
- Is it available?
- Which project, person, note, event, or topic is it related to?
- How can it be retrieved?
- Has it moved or changed?
- Which representations belong to the same real-world object?
- What is its provenance?
- What privacy and retention rules apply?

---

## 20. External object record

Example:

```json
{
  "id": "smriti://image/01JARCHITECTUREV3",
  "kind": "image",
  "source_system": "filesystem",
  "current_locator": "/home/dx/projects/whimsical/assets/architecture-v3.png",
  "content_hash": "sha256:7cb4...",
  "title": "Whimsical Architecture Diagram v3",
  "created_at": "2026-06-22T14:32:00+05:30",
  "summary": "Diagram of Whimsical, Smriti and connector relationships",
  "privacy": "private",
  "related_objects": [
    "smriti://project/01JWHIMSICAL",
    "smriti://decision/01JARCH"
  ]
}
```

The file remains in its appropriate source location.

Smriti stores identity, location, searchable signals, relationships, and provenance.

---

## 21. Durable references

A raw filesystem path is not a stable identity.

Fragile reference:

```text
D:\Projects\Whimsical\architecture.png
```

Smriti should additionally store:

- stable Smriti ID,
- current path,
- previous paths,
- content hash,
- file size,
- creation time,
- last-seen time,
- connector/source identity,
- availability status.

Markdown should refer to the stable Smriti ID when durable linking is needed:

```markdown
[Architecture diagram](smriti://image/01JARCHITECTUREV3)
```

Smriti resolves the current location.

---

## 22. Connector ownership

The original application often remains the source of truth.

Examples:

```text
Email content             → email provider/application
Git commit                → Git repository
Calendar event            → calendar provider
Photo                     → filesystem/photo library
Browser visit             → browser/history store
Cloud document            → cloud provider
```

Smriti stores:

- stable internal identity,
- external source ID,
- source pointer,
- important searchable metadata,
- summaries or extracted signals,
- timestamps,
- relationships,
- provenance,
- and optional snapshots according to policy.

It does not automatically copy all raw data into Markdown.

---

# Part VI — Raw streams and events

## 23. Streaming data must not become Markdown records

Examples of streaming or high-volume data:

- CPU/GPU telemetry,
- application events,
- browser events,
- file-change events,
- music playback,
- health readings,
- device logs,
- network activity,
- continuous location updates.

Creating one Markdown note per event would destroy the vault.

Use this pipeline:

```text
Raw stream
    ↓
short-term event store
    ↓
filtering and aggregation
    ↓
episode or observation
    ↓
relationship to project/person/event/note
    ↓
optional human-memory promotion
```

Example:

```text
10,000 application events
        ↓
3h 42m of work associated with Whimsical
        ↓
Most activity related to connector architecture
        ↓
Linked as an observation to project:whimsical
```

Only a meaningful reflection or milestone may later become Markdown.

---

## 24. Memory promotion

External information moves through maturity levels.

```text
LEVEL 0 — Raw
Temporary events, payloads, streams and logs

LEVEL 1 — Registered
Stable identity and source pointer

LEVEL 2 — Indexed
Searchable metadata, summary or extracted signals

LEVEL 3 — Related
Connected to a project, person, topic, event or note

LEVEL 4 — Significant
Important, repeatedly used, user-confirmed or decision-relevant

LEVEL 5 — Human memory
Promoted into a Markdown note, decision, project history or wiki article
```

Not every external object should become Markdown.

Markdown is for consciously preserved human meaning.

---

# Part VII — The relationship graph

## 25. Shared graph across all data types

Markdown notes and external objects participate in one graph.

Example:

```text
project:whimsical
├── has_note → note:architecture
├── has_decision → decision:local-first
├── has_asset → image:architecture-v3
├── has_asset → video:connector-demo
├── has_repository → repository:whimsical
├── has_commit → commit:7f91c0a
├── has_research → source:mcp-spec
├── has_session → session:memory-redesign
├── has_skill → skill:technical-research
└── related_project → project:smriti
```

The graph may contain thousands of objects.

Obsidian shows only selected human-readable summaries.

Whimsical later exposes the complete interactive graph.

---

## 26. Relationship authority

Relationships require provenance.

Each relation should record:

```text
source:
    human
    system
    connector
    imported
    inferred

confidence:
    confirmed
    high
    medium
    low

state:
    active
    historical
    superseded
    disputed
```

Human-confirmed relationships are not equal to automatic similarity links.

Example:

```text
note:A
    human_confirmed_connects_to → note:B

note:A
    system_inferred_related_to → image:C
```

Both are useful, but they should remain distinguishable.

---

# Part VIII — Obsidian experience

## 27. Obsidian remains clean

The vault contains:

- Markdown,
- compact YAML,
- deliberate attachments when useful,
- small human-readable configuration,
- and the compiled wiki.

It does not contain:

- every external file,
- every connector payload,
- every event,
- every stream record,
- vectors,
- caches,
- operational logs,
- or complete graph state.

---

## 28. Smriti Obsidian panel

While viewing a note, the plugin can display live context:

```text
SMRITI CONTEXT — WHIMSICAL

Related notes                  12
Images                          5
Documents                       3
Repositories                    1
Relevant commits               47
Research sessions               6
Connected skills                1
Connectors                      4

Attention
• Two unresolved architecture decisions
• One wiki article may be stale
```

This view is queried from Smriti.

It is not dumped into Markdown.

---

## 29. Obsidian YAML display levels

### Minimal

```yaml
id: smriti://project/01JWHIMSICAL
type: project
status: active
smriti_sync: clean
```

### Standard — recommended

```yaml
id: smriti://project/01JWHIMSICAL
type: project
status: active
project: whimsical
topics: [orchestration, memory]
smriti_sync: clean
smriti_connections: "32 related objects"
smriti_attention: none
```

### Detailed

```yaml
smriti_notes: 12
smriti_connectors: 4
smriti_images: 5
smriti_documents: 3
smriti_codebases: 1
smriti_skills: 1
smriti_graph_version: 17
smriti_last_sync: 2026-06-22T20:15:00+05:30
```

The default should be Standard.

Detailed live data belongs mainly in the plugin panel.

---

## 30. Avoiding constant vault modification

Generated YAML should not be rewritten whenever a minor graph count changes.

Update it when:

- the note is opened,
- the user requests refresh,
- a meaningful state changes,
- synchronization completes,
- a conflict appears,
- an attention condition appears,
- or a scheduled low-frequency projection refresh runs.

Detailed counts can remain live in the panel.

This avoids unnecessary Git diffs and file churn.

---

# Part IX — Whimsical as the mature universal interface

## 31. Whimsical removes format restrictions

In the mature architecture, Whimsical becomes the primary interface for the complete system.

Unlike Obsidian, it is not limited to Markdown-centric presentation.

Whimsical should be able to open a project, person, event, topic, or memory object and display every relevant representation together.

Example project workspace:

```text
PROJECT: WHIMSICAL

Overview
Notes
Wiki
Decisions
Documents
Images
Video
Audio
Code
Repositories
Commits
Research
Conversations
Email
Tasks
Calendar
Skills
Agents
Automations
Timeline
Memory graph
Activity
Permissions
Audit
```

---

## 32. Data-type-specific renderers

| Data type | Whimsical interface |
|---|---|
| Markdown | rich Markdown reader/editor |
| Image | gallery, zoom, metadata and relationships |
| Video | player, chapters, transcript and linked events |
| Audio | player, waveform, transcript and speakers |
| PDF | full document viewer, annotations and citations |
| DOCX | document renderer/editor |
| Slides | deck viewer and slide-level search |
| Code | repository browser, symbols and dependency context |
| Git | commits, branches, diffs and project timeline |
| Email | thread view with entities and project links |
| Calendar | event and temporal-commitment views |
| Logs | structured search, filtering and event correlation |
| Streams | charts, windows, episodes and historical trends |
| Entities | identity, timeline and relationship profile |
| Projects | unified project intelligence workspace |
| Memory | graph, timeline, provenance and conflict views |
| Tools | schemas, permissions and execution history |
| Skills | procedures, versions, requirements and verification |
| Agents | delegation, context, responsibility and outputs |
| Automations | triggers, steps, runs, errors and approvals |

Whimsical should not force every data type into a chat transcript.

---

## 33. Whimsical does not need to own every source

The interface is unified, but storage remains modular.

```text
Original source
    ↓
connector or resolver
    ↓
Smriti identity, state and relationships
    ↓
Whimsical renderer
```

The source may remain:

- Obsidian,
- filesystem,
- Git,
- email,
- calendar,
- cloud storage,
- photo library,
- application database,
- event store,
- or a specialized service.

Whimsical owns the coherent experience, orchestration, policy, and action flow.

Specialized systems retain their domain responsibilities.

---

# Part X — Sources of truth

## 34. Authority matrix

| Concern | Primary authority |
|---|---|
| Markdown body | Markdown file |
| Personal thought and journal content | Markdown file |
| Stable note identity | Smriti ID mirrored in YAML |
| Human classification | YAML/Markdown, synchronized to DB |
| Shared state such as archive/supersede | synchronized state with version history |
| Current file location | filesystem, mirrored in Smriti |
| Search indexes | Smriti |
| Embeddings | Smriti |
| Automatic relationships | Smriti |
| Human-confirmed relationships | Markdown/YAML plus Smriti mirror |
| External file contents | original file/source |
| Connector records | original app plus Smriti registry |
| Stream events | event store |
| Project graph | Smriti |
| Wiki body | Markdown/Git |
| Wiki freshness | Smriti, optionally projected to YAML |
| Full universal visualization | Whimsical |
| Human action authority | user |

---

# Part XI — State changes and propagation

## 35. Event-driven note lifecycle

Meaningful note changes become events:

```text
note.created
note.content_changed
note.metadata_changed
note.renamed
note.moved
note.archived
note.restored
note.superseded
note.deleted
```

A change event can trigger only the affected downstream work.

Example:

```text
note.archived
    ├── update object state
    ├── update current search visibility
    ├── retain historical search visibility
    ├── update project timeline
    ├── revise active/historical graph edges
    ├── mark dependent wiki content for review
    ├── preserve provenance
    └── refresh human-visible projection
```

The system should avoid full reprocessing when a targeted update is enough.

---

## 36. Deletion, archive and supersession are different

### Archive

The object remains historically valid but is no longer current.

### Supersede

A newer object replaces its operational authority, while the older object remains part of the history.

### Delete

The object is removed or no longer available. Tombstone and provenance may still remain according to policy.

These states must not be collapsed into one boolean.

---

# Part XII — Security and human authority

## 37. Important design rules

1. The user remains the authority over goals, privacy, memory boundaries, and sensitive actions.
2. Smriti-generated metadata must remain distinguishable from human-authored information.
3. Connector data must preserve provenance.
4. Sensitive external data must not be copied into Markdown by default.
5. Secrets must never be stored directly in YAML or memory indexes.
6. Conflicting edits must be surfaced, not silently overwritten.
7. Destructive actions require explicit policy and confirmation.
8. Every meaningful action should leave an audit record.
9. External source access should be scoped by connector permissions.
10. Whimsical may orchestrate, but policy enforcement remains separate from model suggestions.

Canonical principle:

> **The model may suggest. Whimsical may plan. The policy layer decides what is allowed. The execution layer acts. The audit layer records what happened.**

---

# Part XIII — Anti-goals

## 38. What the system must not become

### Not an Obsidian dumping ground

Do not create a Markdown file for every email, commit, image, sensor event, or log line.

### Not a machine-only black box

The person must retain readable notes, visible state, synchronization status, provenance, and control.

### Not a monolithic storage system

Original sources, connectors, file stores, and applications should remain replaceable.

### Not a chat-only interface

Whimsical should provide purpose-built views for different object and work types.

### Not an autonomous authority

Automation and agency remain delegated under human authority.

### Not a false claim of completion

The long-term universal interface and operating-intelligence layer must be clearly separated from what is implemented now.

---

# Part XIV — Implementation direction

## 39. Near-term architecture

Build the foundation around Markdown and stable identity.

### Obsidian and note layer

- minimal clean note templates,
- stable Smriti IDs,
- note-change detection,
- YAML synchronization,
- safe plugin-mediated writes,
- conflict display,
- basic Smriti context panel.

### Smriti core

- object registry,
- Markdown document records,
- stable relations,
- state-transition history,
- hybrid search,
- provenance,
- basic external file references,
- event log,
- versioned synchronization.

### Initial object types

Start with:

```text
note
project
decision
wiki
person
file
image
document
repository
commit
source
event
```

Do not start with every possible connector and stream type.

---

## 40. Intermediate architecture

Add:

- Git connector,
- filesystem registry,
- browser/research connector,
- image/document extraction,
- project dashboards,
- relationship graph,
- timeline reconstruction,
- memory-promotion workflow,
- wiki dependency and freshness tracking,
- connector permission model,
- Whimsical project and research views.

---

## 41. Long-term architecture

Expand toward:

- unrestricted Whimsical universal interface,
- media renderers,
- code and repository intelligence,
- email and calendar workspaces,
- logs and streams,
- multi-device context,
- tool and skill registry,
- agent delegation,
- automation and schedules,
- operating-system capability contracts,
- complete permission and audit systems,
- and intention-centric computing across applications.

---

# Part XV — Required schemas

## 42. Human Document Schema

Defines:

- stable note identity,
- human-visible type,
- project/topic classification,
- lifecycle state,
- privacy,
- human-confirmed relations,
- synchronization projection.

## 43. Universal Memory Object Schema

Defines:

- ID,
- kind,
- source,
- title,
- summary,
- state,
- time,
- privacy,
- provenance,
- representations,
- availability,
- and ownership.

## 44. Relationship Schema

Defines:

- source object,
- relation type,
- destination object,
- source of the relationship,
- confidence,
- active/historical state,
- validity period,
- and human confirmation.

## 45. Connector Record Schema

Defines:

- connector identity,
- external source ID,
- source pointer,
- normalized fields,
- snapshot policy,
- privacy,
- retention,
- and retrieval method.

## 46. Event and Stream Schema

Defines:

- source,
- timestamp,
- event type,
- payload reference,
- retention level,
- aggregation status,
- and promoted observations.

## 47. Synchronization Schema

Defines:

- object version,
- YAML version,
- database version,
- changed fields,
- origin,
- conflict state,
- projection state,
- and resolution history.

## 48. Whimsical View Schema

Defines:

- object type,
- supported renderer,
- related views,
- actions,
- permissions,
- and context panels.

---

# Part XVI — Open decisions

## 49. Decisions still requiring implementation design

1. Exact stable-ID format and whether IDs use ULID, UUIDv7, or typed prefixes.
2. Exact YAML field names and standard/minimal/detailed projection settings.
3. Whether one SQLite database or multiple logical databases are used initially.
4. How connector snapshots are encrypted and retained.
5. How external-file moves are detected reliably.
6. Which relation types are allowed in v1.
7. Exact conflict-resolution workflow.
8. Which state transitions may be system-suggested versus automatically applied.
9. Exact Obsidian plugin event triggers and debounce rules.
10. How `smriti://` links are resolved inside Obsidian and Whimsical.
11. Which object types may be promoted automatically and which always require approval.
12. How complete data export and recovery work if Smriti databases are lost.
13. How future Whimsical renderers are registered and extended.
14. How sensitive connector data is redacted before model access.
15. How the public and private project repositories are separated.

These questions do not invalidate the vision. They define the next architecture-design phase.

---

# Part XVII — Final canonical statements

## 50. Canonical sentence

> **Smriti remembers and reconstructs. Whimsical interprets, orchestrates, presents, and acts.**

## 51. Obsidian definition

> **Obsidian is the focused human authoring, reflection, note-management, and Markdown-memory workspace inside the wider Smriti system.**

## 52. Smriti definition

> **Smriti is the persistent identity, memory, relationship, timeline, provenance, synchronization, and context-reconstruction substrate connecting human-authored Markdown with external files, applications, connectors, and machine-observed data.**

## 53. Whimsical definition

> **Whimsical is the executive intelligence and future unrestricted universal interface that presents and coordinates every supported form of memory, data, tool, application, skill, agent, and action.**

## 54. YAML definition

> **YAML is a synchronized human-readable control and status projection of selected Smriti state; it is not the complete operational database.**

## 55. External-memory definition

> **External objects remain in the storage system best suited to them, while Smriti assigns stable identities, indexes useful signals, preserves provenance, and connects them to the user’s meaningful memory.**

## 56. Final architecture principle

> **Markdown preserves what the person consciously understands and chooses to remember. Smriti preserves the larger interconnected context required by the machine. Whimsical eventually makes the complete system visible and actionable without format restrictions.**

---

# Appendix A — Compact architecture diagram

```text
                              WHIMSICAL
            universal interface · executive intelligence
                  orchestration · tools · actions
                                  │
                                  ▼
                                SMRITI
       identity · graph · state · retrieval · provenance · sync
                ┌─────────────────┼──────────────────┐
                │                 │                  │
                ▼                 ▼                  ▼
           OBSIDIAN          EXTERNAL DATA      DERIVED STATE
           Markdown          and connectors     and indexes
                │                 │                  │
       notes · projects     files · media      vectors · graph
       journals · wiki      apps · Git         events · scores
       decisions · self     logs · streams     permissions · audit
```

---

# Appendix B — Storage-placement examples

| Object | Obsidian | Smriti | Original source |
|---|---:|---:|---:|
| Learning note | Full body + YAML | index, graph, state | Obsidian |
| Daily journal | Full body + YAML | timeline and relations | Obsidian |
| Wiki article | Full body + YAML | provenance and freshness | Markdown/Git |
| Image | optional embed/link | ID, metadata, relations | filesystem/photo app |
| Video | optional link | ID, transcript links, relations | filesystem/media store |
| PDF | optional link/attachment | ID, chunks, provenance | filesystem/cloud |
| Git commit | selected milestone only | normalized commit object | Git |
| Email | promoted summary only | pointer, metadata, relations | email provider |
| Browser visit | rarely | selected index or aggregate | browser |
| Log line | never | event/aggregate only | application |
| Sensor sample | never | event/aggregate only | source connector |
| Embedding | never | vector store | Smriti |
| Connector cursor | never | connector state | Smriti |
| Project graph | compact summary | complete graph | Smriti |
| Complete cross-format view | limited | data provider | Whimsical |

---

# Appendix C — Alignment with previous project documents

This revised report preserves the strongest principles from the existing project documentation:

- Markdown remains the durable and human-readable foundation.
- Obsidian remains deeply significant to personal thought and memory.
- Structured storage is necessary for entities, relations, timelines, state, provenance, permissions, and fast queries.
- Smriti is responsible for memory continuity and reconstruction.
- Whimsical is responsible for interpretation, orchestration, accountable action, and the future coherent interface.
- Applications and connectors remain modular capabilities rather than isolated kingdoms.
- Human authority, visible provenance, privacy, and reversible state remain governing requirements.
- Near-term implementation must remain clearly separated from the long-term operating-intelligence vision.

This report replaces the narrower assumption that the Obsidian vault itself must physically contain every meaningful part of the brain.

The new canonical position is:

> **The vault contains the durable human-readable memory. Smriti contains the complete interconnected memory system. Whimsical becomes the complete interface.**
