# Whimsical + Smriti — Revised Project Vision

**Document:** `00_REVISED_PROJECT_VISION.md`  
**Status:** Canonical vision from the current planning discussion  
**Purpose:** Define what the project is, why it exists, how its major parts relate, and what principles must remain stable as implementation evolves.

---

## 1. Canonical statement

> **Smriti remembers and reconstructs. Whimsical interprets, orchestrates, presents, and acts.**

Whimsical and Smriti are two connected parts of one larger intelligence system.

- **Smriti** is the persistent memory substrate.
- **Whimsical** is the executive intelligence, universal interface, and control plane.
- **Obsidian** is the focused human-readable Markdown workspace inside the wider system.
- **Connectors** provide access to external information and capabilities.
- **Raw sources** preserve evidence.
- **Metadata** gives that evidence identity, structure, state, context, and relationships.
- **Human authority** determines the purpose and limits of the system.

The project is intended to reduce the distance between:

> **human intention and meaningful, accountable execution.**

---

## 2. The problem

Modern computing is powerful but fragmented.

A person's information may be distributed across:

- Markdown notes,
- daily journals,
- project documentation,
- source-code repositories,
- images,
- videos,
- documents,
- browser sessions,
- messages,
- email,
- calendars,
- application databases,
- logs,
- cloud services,
- and unfinished work spread across many tools.

Each application sees only a small part of the person's context.

The user is forced to remember:

- where information is located,
- what was previously decided,
- why a decision was made,
- which version is current,
- what changed,
- what evidence supported a conclusion,
- which tool should be opened,
- and how results should be transferred from one application to another.

The user becomes the integration layer between disconnected systems.

Whimsical + Smriti proposes a different structure:

```text
Human intention
      ↓
Whimsical understands the goal
      ↓
Smriti reconstructs relevant context
      ↓
Whimsical selects research, tools, skills, agents, or applications
      ↓
Work is performed and observed
      ↓
The result is verified
      ↓
Smriti records the outcome, evidence, and changed state
```

The system is not intended to eliminate judgment, learning, responsibility, or meaningful effort.

Its purpose is to reduce unnecessary fragmentation and mechanical coordination.

---

# Part I — The Two Core Systems

## 3. Smriti

Smriti is the persistent memory and context intelligence.

It is not merely:

- a folder of documents,
- a vector database,
- a semantic search system,
- an Obsidian plugin,
- or an archive.

Smriti should preserve continuity across:

- work,
- decisions,
- projects,
- experiments,
- sources,
- mistakes,
- revisions,
- events,
- changing understanding,
- external artifacts,
- and time.

Smriti should help answer:

- What was I trying to accomplish?
- What did I decide?
- Why did I decide it?
- Which alternatives were rejected?
- What changed afterward?
- Which information remains current?
- Which belief was later corrected?
- Which source supports this conclusion?
- Which project, person, artifact, or event is related?
- What was true at a particular time?
- What information was available when a decision was made?
- How did a project evolve into its current form?
- Which patterns repeat across projects or domains?

The goal is not endless accumulation.

The goal is **continuity, reconstruction, and trustworthy context**.

### 3.1 Smriti's central responsibilities

Smriti is responsible for:

- stable identities,
- object registration,
- metadata,
- sources and representations,
- typed relationships,
- temporal state,
- snapshots and historical state,
- provenance and evidence,
- indexes and retrieval structures,
- context capsules,
- connector-derived memory,
- synchronization,
- retention,
- deletion lineage,
- and durable memory updates.

Smriti should remain useful even if a particular model, provider, or interface is replaced.

### 3.2 Smriti is not only Markdown

Markdown is a major part of Smriti, but it is not the whole system.

The complete memory may include:

- notes,
- images,
- video,
- audio,
- PDFs,
- DOCX files,
- slides,
- code,
- repositories,
- Git history,
- messages,
- events,
- connector records,
- logs,
- streams,
- and derived observations.

These objects do not all belong physically inside an Obsidian vault.

They participate in Smriti through stable identity, structured metadata, relationships, provenance, and appropriate indexes.

---

## 4. Whimsical

Whimsical is the executive intelligence and complete human-facing control plane.

It receives an intention and attempts to understand what the user is actually trying to accomplish.

It may then:

- retrieve context from Smriti,
- select a search mode,
- research missing information,
- recognize ambiguity,
- construct a plan,
- select tools,
- select skills,
- delegate to agents,
- coordinate applications,
- initiate actions,
- observe results,
- verify outcomes,
- present evidence,
- and submit validated memory updates to Smriti.

Whimsical should not merely produce answers.

It should help move an intention toward a completed and verified result.

### 4.1 Whimsical's mature role

In the mature system, Whimsical becomes the unrestricted-by-format primary interface for the entire project.

It should support dedicated views for:

- Markdown,
- images,
- video,
- audio,
- PDFs,
- documents,
- slides,
- code,
- repositories,
- Git history,
- messages,
- calendars,
- tasks,
- projects,
- timelines,
- graphs,
- logs,
- streams,
- connectors,
- tools,
- skills,
- agents,
- automations,
- permissions,
- models,
- and audit history.

Whimsical is **format-unrestricted but policy-restricted**.

It may display any supported data type, but access must still obey:

- privacy,
- permissions,
- connector scopes,
- model-access rules,
- project boundaries,
- domain boundaries,
- and human authority.

### 4.2 Whimsical does not replace every application

Whimsical should coordinate specialized applications rather than rebuilding all of them as one giant monolith.

Applications can remain:

- data sources,
- capability providers,
- visual workspaces,
- trusted action surfaces,
- and replaceable tools.

Whimsical owns the coherent experience, orchestration, policy, and state of work.

Specialized systems retain responsibility for their own domains.

---

# Part II — Obsidian and Human Memory

## 5. Obsidian's role

Obsidian remains deeply significant.

It is the focused environment for the user's human-authored, human-readable, and consciously preserved memory.

This includes:

- learning notes,
- daily notes,
- journals,
- self-observations,
- personal progress,
- project documentation,
- project history,
- decisions,
- philosophies,
- reflections,
- research conclusions,
- compiled knowledge,
- and a Karpathy-inspired personal wiki.

Obsidian is not merely a viewing application.

It remains:

- a Markdown editor,
- a thinking environment,
- a note-management system,
- a journal,
- a project-documentation workspace,
- a wiki workspace,
- and a human review surface.

However, it should not be forced to become:

- an email database,
- a media database,
- a log platform,
- a vector store,
- a stream processor,
- a universal file viewer,
- or the complete operational interface for Smriti.

---

## 6. Markdown and YAML

### 6.1 Markdown body

The Markdown body remains authoritative for human-authored meaning:

- reasoning,
- explanation,
- reflection,
- lessons,
- decisions,
- documentation,
- and personal context.

### 6.2 YAML as a synchronized human projection

YAML should remain visible because a completely external metadata system would make memory feel machine-only and opaque.

YAML therefore acts as a compact, synchronized human-readable representation of selected Smriti state.

It can show:

- stable identity,
- object type,
- human classification,
- project,
- topic,
- lifecycle state,
- privacy,
- human-confirmed relationships,
- synchronization status,
- connection summaries,
- and attention warnings.

Example:

```yaml
---
id: project_01JWHIMSICAL
type: project
status: active
topics:
  - orchestration
  - personal-memory
privacy: private

smriti_sync: clean
smriti_connections: "14 notes · 6 images · 1 repository"
smriti_attention: "2 unresolved decisions"
---
```

YAML is not the runtime database.

Smriti synchronizes human edits into indexed database structures and writes selected status projections back through a safe synchronization process.

### 6.3 The complete data view

Obsidian shows a clean and compressed view.

Whimsical will eventually provide the complete interactive view of:

- all relationships,
- all external artifacts,
- complete metadata,
- connector state,
- timelines,
- provenance,
- conflicts,
- and machine-derived context.

---

# Part III — The Metadata-Driven Memory Model

## 7. Raw evidence and metadata

The project is metadata-driven, but metadata must not replace evidence.

The correct structure is:

```text
Raw source
    preserves the original evidence

Stable identity
    defines what the object is across moves and versions

Metadata
    describes state, type, source, time, privacy, and meaning

Relationships
    connect the object to projects, people, events, concepts, and evidence

Provenance
    explains where conclusions and derived data came from

Context capsules
    provide token-efficient summaries for retrieval

Models
    interpret selected evidence and propose new understanding
```

Examples:

```text
Image description ≠ image
Document summary ≠ document
Message summary ≠ conversation
Incident summary ≠ raw evidence
Wiki article ≠ original sources
```

Every derived interpretation must remain traceable to its source.

---

## 8. Universal memory objects

Every important thing may be represented as a Smriti memory object.

Examples:

- note,
- project,
- decision,
- person,
- organization,
- concept,
- image,
- video,
- audio,
- document,
- repository,
- commit,
- issue,
- message thread,
- event,
- task,
- skill,
- tool,
- connector record,
- stream,
- observation,
- incident,
- claim,
- and wiki article.

Each object has a small universal core:

- stable ID,
- type and subtype,
- schema version,
- lifecycle state,
- temporal state,
- source,
- privacy,
- provenance,
- and revision.

Type-specific extensions provide additional fields.

Examples:

```text
Image:
    dimensions, format, capture time, OCR, visual description

Repository:
    remote identity, default branch, head revision, symbol index

Legal case:
    jurisdiction, court, date, citation, precedential state

Security finding:
    affected asset, authorized scope, evidence, remediation state
```

The core remains stable while domain-specific packs extend it.

---

## 9. Relationships

The relationship graph is a foundational part of Smriti.

Relationships should be:

- typed,
- evidenced,
- temporal,
- versioned,
- and distinguishable by source.

Examples:

```text
project → has_note → architecture note
image → illustrates → decision
commit → implements → issue
document → supports → claim
claim → contradicts → claim
meeting → produced → task
wiki article → compiled_from → notes
```

Relationship information should preserve:

- relation type,
- source,
- evidence,
- confidence,
- strength,
- salience,
- validity period,
- maturity,
- and human confirmation.

Relationship maturity may progress through:

```text
candidate
→ provisional
→ stable
→ confirmed
```

A model-generated guess must not have the same authority as:

- an explicit human confirmation,
- a Git parent relationship,
- or a source-native thread relationship.

---

## 10. Claims and evidence

Objects and relationships alone are not sufficient for accurate contradiction analysis.

Smriti should eventually support claims:

```text
document → asserts → claim
evidence → supports → claim
claim → contradicts → claim
decision → depends_on → claim
```

A claim should preserve:

- normalized statement,
- subject,
- predicate,
- value,
- valid time,
- assertion type,
- confidence,
- source,
- evidence,
- and verification state.

This is important for:

- legal research,
- scientific research,
- security analysis,
- wiki synthesis,
- contradiction detection,
- and historical reconstruction.

---

## 11. Time as a first-class structure

Smriti must preserve more than the latest state.

It should understand:

- creation time,
- modification time,
- observation time,
- ingestion time,
- valid-from time,
- valid-to time,
- archive time,
- supersession time,
- and source snapshot time.

This allows the system to distinguish:

```text
When something became true
from
When Smriti learned that it was true
```

Historical information should remain available without silently dominating current truth.

---

# Part IV — External Data and Connectors

## 12. Connectors

Connectors are controlled adapters between Smriti and external systems.

Initial and future examples include:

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
- applications,
- and event streams.

A connector does not decide what becomes permanent memory.

It provides:

- source access,
- typed records,
- native IDs,
- change events,
- snapshots,
- and capabilities.

Smriti decides what to:

- preserve,
- index,
- summarize,
- relate,
- promote,
- aggregate,
- expire,
- quarantine,
- or ignore.

---

## 13. Different data requires different treatment

The project should not apply one storage and indexing policy to every data type.

### Durable semantic artifacts

Examples:

- notes,
- PDFs,
- documents,
- slides,
- project records.

Treatment:

- full metadata,
- structured indexing,
- semantic indexing,
- citations,
- durable relationships,
- optional promotion to Markdown.

### Rich media

Examples:

- images,
- audio,
- video.

Treatment:

- source reference,
- format-specific metadata,
- OCR or transcript,
- layered descriptions,
- scene or segment indexes,
- selected relationships.

### Messages and conversations

Messages can quickly become high-volume.

Treatment:

```text
individual message events
    ↓
thread
    ↓
time/topic window
    ↓
summary
    ↓
decision, task, milestone, or durable memory
```

Not every message should become a permanent Markdown note.

### Logs and streams

Stable operation is usually not long-term memory.

Treatment:

```text
raw short-term stream
    ↓
aggregation
    ↓
change, anomaly, or incident
    ↓
durable observation or incident report
```

Changes matter more than repeated normal state.

### Code and Git data

Treatment:

- repository identity,
- structured commit metadata,
- exact relationships,
- selective diff summaries,
- test and incident context,
- milestone promotion.

---

## 14. Connector snapshots and disconnection

Connector disconnection must not automatically destroy historical continuity.

Connector states may include:

- connected live,
- connected cached,
- degraded,
- disconnected snapshot,
- historical only,
- revoked,
- and purged.

When disconnected:

- credentials are removed,
- new data stops,
- retained snapshots remain according to policy,
- relationships remain historical,
- freshness is frozen,
- unavailable evidence is marked honestly.

Reconnection should:

- recognize the same source account,
- resume from prior state where possible,
- fetch only changes,
- reuse existing Smriti IDs,
- and avoid duplication.

Snapshots should be content-addressed and delta-based where practical rather than duplicating all data repeatedly.

---

# Part V — Retrieval and Intelligence

## 15. Multiple search modes

Whimsical should provide different search modes with different tradeoffs.

### Instant

- exact IDs,
- titles,
- structured metadata,
- current active data,
- no model where possible.

### Quick

- hybrid retrieval,
- recent data,
- compact capsules,
- limited graph expansion.

### Standard

- default project-aware retrieval,
- active memory,
- relevant recent connector data,
- one or two relationship hops,
- selective source expansion.

### Deep

- broader graph expansion,
- archived and historical objects,
- selected snapshots,
- stronger verification,
- higher token budget.

### Historical / Forensic

- old versions,
- past graph state,
- connector snapshots,
- temporal reconstruction,
- evidence valid at a specific time.

### Research / Maximum

- internal memory,
- selected live connectors,
- external research,
- iterative retrieval,
- contradiction checking,
- strongest permitted model,
- explicit budget.

Search modes describe cost, depth, and scope.

They do not guarantee accuracy merely by loading more data.

---

## 16. Token-efficient context

Smriti should not send full source material to a model immediately.

Objects can have several context levels:

```text
Identity capsule
    very small identification

Short capsule
    key state and meaning

Detailed capsule
    structured context and important relations

Full source
    loaded only for final evidence
```

Typical retrieval:

```text
metadata filtering
→ identity capsules
→ candidate ranking
→ short capsules
→ detailed capsules
→ full source expansion
```

This allows the system to remain efficient as memory grows.

---

## 17. Nightly consolidation

Nightly consolidation is a bounded maintenance and improvement process.

Smriti should perform deterministic maintenance such as:

- processing change events,
- refreshing indexes,
- updating hashes,
- applying exact relationships,
- expiring temporary data,
- recording snapshots,
- and maintaining state.

Whimsical may orchestrate higher-level consolidation such as:

- improving context capsules,
- reviewing relation candidates,
- identifying stale wiki pages,
- proposing description refinement,
- and surfacing unresolved conflicts.

Durable changes must be validated and applied through Smriti.

---

## 18. Dream / UltraThink

Dream or UltraThink is not a whole-brain scan.

It is a bounded reasoning process over:

- the previous 14 days,
- an extended 30-day window,
- active projects,
- recently changed objects,
- recently accessed historical objects,
- directly related data,
- contradiction candidates,
- and unresolved decisions.

It may propose:

- deeper connections,
- missing bridges,
- contradictions,
- patterns,
- description improvements,
- wiki updates,
- and new questions.

Dream produces hypotheses and proposals.

It does not automatically rewrite permanent human memory.

---

# Part VI — Models, Adaptation, and Domains

## 19. Model hierarchy

The project should not depend on a single model.

### Deterministic code

Used for:

- identity,
- hashes,
- exact relationships,
- synchronization,
- state transitions,
- retention,
- permissions,
- and schema validation.

### Small local model

Useful for:

- routing,
- classification,
- initial descriptions,
- context capsules,
- metadata normalization,
- query rewriting,
- and relation candidate scoring.

### Stronger reasoning model

Useful for:

- complex synthesis,
- difficult contradictions,
- wiki compilation,
- deep reconstruction,
- and bounded Dream interpretation.

### Human

Final authority for:

- privacy,
- destructive actions,
- sensitive merges,
- disputed evidence,
- major memory changes,
- and the system's goals.

The database remembers.

Models interpret.

---

## 20. Domain adaptation

The Smriti core should remain domain-neutral.

Domain packs can define:

- object types,
- relation types,
- required metadata,
- evidence standards,
- retrieval policies,
- privacy rules,
- retention rules,
- specialized tools,
- workflows,
- and evaluation benchmarks.

Possible domains include:

- personal knowledge,
- software engineering,
- scientific research,
- legal research,
- organizational memory,
- and authorized defensive security.

The system may improve through:

- domain documents,
- reviewed examples,
- user corrections,
- accepted relations,
- domain ontologies,
- query history,
- and specialized evaluation sets.

Adaptation must remain:

- versioned,
- reviewable,
- testable,
- and reversible.

The system should not freely mutate its permanent schema without a migration.

---

## 21. Simulated and real environments

Synthetic simulations, test environments, and real data must remain separated.

Every object should eventually support an environment boundary such as:

- real,
- synthetic,
- simulated,
- test,
- or imported.

Sensitive analytical and defensive-security uses also require:

- authorization scope,
- scenario identity,
- data boundary,
- and chain-of-custody rules.

Simulated data must never silently merge into real-world memory.

---

# Part VII — Governing Principles

## 22. Human authority

The system remains subordinate to the person.

The goal is not unlimited autonomy.

The goal is:

> **delegated agency under human authority**

Important operations should preserve:

- visible intent,
- understandable scope,
- explicit permissions,
- reversibility where possible,
- confirmation for sensitive actions,
- provenance,
- and audit records.

Canonical rule:

> **The model proposes. The policy layer decides. The execution layer acts. The audit layer records.**

---

## 23. Provenance over apparent confidence

Every important conclusion should remain traceable.

The system should distinguish:

- human-authored,
- source-observed,
- connector-provided,
- deterministically derived,
- model-inferred,
- human-confirmed,
- disputed,
- simulated,
- and superseded information.

A confident generated statement without evidence should not outrank a traceable source.

---

## 24. Modularity and replaceability

Whimsical and Smriti should avoid unnecessary dependence on:

- one model,
- one application,
- one cloud,
- one storage provider,
- one agent framework,
- one vector database,
- or one interface.

Durable formats, explicit contracts, versioned schemas, exports, and modular components protect user freedom.

---

## 25. Local-first and portable memory

The initial system should prioritize:

- local ownership,
- inspectability,
- exportability,
- recoverability,
- and understandable storage.

Markdown remains durable human memory.

Smriti's structured state should support:

- backups,
- migrations,
- rebuilds,
- documented APIs,
- and future replacement of storage implementations.

---

## 26. Evidence must survive optimization

Optimization must not make the system confidently wrong.

Summaries, capsules, descriptions, and graph relations improve efficiency, but they must remain connected to original evidence.

> **Metadata organizes reality; it does not replace reality.**

---

# Part VIII — Scope and Evolution

## 27. Practical starting point

The first credible project should focus on:

- filesystem,
- Obsidian,
- Git,
- GitHub,
- stable identities,
- source and representation records,
- metadata,
- typed relationships,
- provenance,
- basic snapshots,
- incremental indexing,
- and Instant, Quick, and Standard search.

This is enough to prove the central loop:

```text
source detected
→ stable identity assigned
→ useful metadata extracted
→ object connected with evidence
→ retrieved through Whimsical
→ original source shown
→ move, archive, or disconnection handled
→ history preserved without duplication
```

---

## 28. Intermediate direction

The system may expand toward:

- richer Whimsical project views,
- connector dashboards,
- description refinement,
- bounded nightly consolidation,
- relation review,
- PDF and image intelligence,
- deeper search,
- messages and calendar,
- claims and contradiction analysis,
- and domain packs.

---

## 29. Long-term direction

The long-term vision may include:

- complete cross-format Whimsical workspaces,
- advanced temporal reconstruction,
- multimodal personal memory,
- skills and tool orchestration,
- agents,
- automations,
- policy-governed actions,
- specialized domain intelligence,
- multiple devices,
- and operating-environment capability contracts.

The architecture may support this direction without falsely claiming that it already exists.

---

# Part IX — Anti-Goals

## 30. What the project must not become

### Not an Obsidian dumping ground

Do not create a Markdown file for every external object, message, commit, log line, or sensor event.

### Not a machine-only black box

Human memory must remain readable, visible, and controllable.

### Not a source-replacing summary system

Generated metadata must not replace original evidence.

### Not a monolithic application

Specialized tools and applications should remain replaceable.

### Not a whole-brain prompt

The system must retrieve progressively rather than sending all memory to a model.

### Not an autonomous authority

Whimsical may interpret, recommend, plan, and act only within policy and human authority.

### Not an unbounded self-modifying ontology

Domain adaptation must be versioned and reviewed.

### Not a false claim of completion

The project must distinguish:

- what is implemented,
- what is planned,
- and what belongs to the long-term vision.

---

# Part X — Definition of Success

## 31. Smriti succeeds when

- objects retain stable identity across movement and change;
- current and historical state remain distinguishable;
- relationships contain evidence and provenance;
- retrieval finds relevant context without loading everything;
- disconnected sources do not silently erase history;
- derived information remains traceable to original evidence;
- the user can inspect, correct, export, and delete memory;
- and the system becomes more useful without becoming less trustworthy.

## 32. Whimsical succeeds when

- users can express goals rather than manually coordinate applications;
- the system selects appropriate search, models, tools, and skills;
- results are verified and explained;
- permissions remain visible;
- all supported data types can be viewed through coherent workspaces;
- actions leave an accountable history;
- and context continues across time, projects, and interfaces.

## 33. The project succeeds when

```text
remembered context
        becomes
accountable understanding
        becomes
meaningful action
        becomes
new trustworthy memory
```

---

# Final canonical definitions

## Whimsical

> **Whimsical is the executive intelligence and future universal interface that interprets human intention, reconstructs context through Smriti, coordinates tools and applications, verifies outcomes, and acts under explicit human authority.**

## Smriti

> **Smriti is the persistent metadata-driven memory substrate that connects human-authored Markdown with external files, applications, events, and evidence through stable identity, typed relationships, temporal state, provenance, and token-efficient context.**

## Obsidian

> **Obsidian is the focused human authoring, reflection, note-management, and Markdown-memory workspace inside the wider Smriti system.**

## Metadata

> **Metadata is the structural layer that gives raw information identity, organization, relationships, time, policy, and retrieval context without replacing the original evidence.**

## Final statement

> **Raw sources preserve evidence. Metadata creates structure. Relationships create context. Provenance creates trust. Smriti creates continuity. Whimsical turns that continuity into accountable action.**
