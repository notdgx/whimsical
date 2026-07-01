# Metadata and Memory Object Model

**Document:** `03_METADATA_AND_MEMORY_OBJECT_MODEL.md`  
**Status:** Canonical planning decision  
**Scope:** The conceptual data model used by Smriti to identify, describe, relate, retrieve, preserve, and evolve notes, files, media, connector records, events, claims, and other memory-bearing objects  
**Depends on:**  
- `00_REVISED_PROJECT_VISION.md`  
- `01_WHIMSICAL_SMRITI_SYSTEM_BOUNDARY.md`  
- `02_OBSIDIAN_SMRITI_RELATIONSHIP.md`

---

## 1. Purpose

Smriti is metadata-driven, but metadata is not a replacement for original evidence.

The canonical model is:

```text
Raw source
    preserves evidence

Stable identity
    preserves continuity

Metadata
    defines type, state, time, source, privacy, and meaning

Relationships
    connect objects across projects, people, events, concepts, and evidence

Provenance
    explains where information came from

Descriptions and context capsules
    make retrieval efficient

Whimsical
    interprets selected evidence and proposes new understanding
```

The project requires one shared conceptual model capable of representing:

- Markdown notes,
- images,
- videos,
- audio,
- PDFs,
- documents,
- code,
- repositories,
- commits,
- issues,
- messages,
- events,
- people,
- organizations,
- projects,
- tools,
- skills,
- logs,
- streams,
- claims,
- observations,
- snapshots,
- and future domain-specific records.

The model must remain:

- human-understandable,
- machine-efficient,
- extensible,
- versioned,
- traceable,
- secure,
- and adaptable to different domains.

---

# Part I — Core Principles

## 2. Metadata is structure, not truth

Metadata can say:

- what an object is,
- where it came from,
- when it existed,
- how it is related,
- whether it is current,
- and how it should be retrieved.

Metadata cannot replace the source itself.

Examples:

```text
Image description ≠ image
Document summary ≠ document
Message summary ≠ message history
Incident summary ≠ raw incident evidence
Wiki article ≠ original sources
```

Every derived description, summary, relation, or claim must remain traceable to the original evidence.

---

## 3. Universal core, typed extensions

Smriti should not use:

- one enormous table containing hundreds of optional fields;
- one Markdown file for every object;
- or an unrestricted key-value system with no schema.

The preferred model is:

```text
Small universal object core
        +
Type-specific extension
        +
Source and representation records
        +
Typed relationships
        +
Claims and evidence
        +
Temporal and provenance records
```

This keeps the core stable while allowing new data types and domains.

---

## 4. Every important thing receives a stable identity

A stable Smriti ID should survive:

- file movement,
- renaming,
- connector disconnection,
- source-provider changes,
- archiving,
- supersession,
- and representation changes.

Examples:

```text
note_01J...
image_01J...
project_01J...
person_01J...
repo_01J...
event_01J...
claim_01J...
```

Paths, filenames, URLs, and connector-native IDs are locators or aliases, not the permanent identity.

---

## 5. Not every record deserves the same depth

A note, image, log event, and person should not all receive identical processing.

Examples:

```text
Image:
    rich media metadata, OCR, visual description

Log line:
    minimal event record, short retention

Person:
    identity resolution, external identifiers, privacy

Markdown note:
    human context, topic, lifecycle, semantic indexing
```

The universal core defines shared behavior.

Type-specific policies define depth.

---

# Part II — Memory Object

## 6. MemoryObject

A `MemoryObject` is the universal registered unit in Smriti.

It represents a meaningful item that may participate in:

- retrieval,
- relationships,
- timelines,
- projects,
- evidence,
- or memory operations.

Examples:

- one Markdown note,
- one image,
- one repository,
- one email thread,
- one project,
- one event,
- one person,
- one claim,
- one incident,
- one skill,
- one stream aggregate.

Raw events may exist without becoming full long-term MemoryObjects.

---

## 7. Universal identity fields

Every MemoryObject should conceptually support:

```text
id
kind
subtype
schema_version
canonical_object_id
legacy_ids
```

### `id`

Permanent Smriti identity.

### `kind`

Broad category.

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
stream
claim
skill
tool
```

### `subtype`

More specific meaning.

Examples:

```text
learning_note
architecture_decision
image
meeting_video
git_commit
github_issue
daily_journal
security_finding
legal_case
```

### `schema_version`

Version of the object schema used to validate and migrate the record.

### `canonical_object_id`

Used when duplicate or alternate records refer to the same canonical object.

### `legacy_ids`

Preserves previous IDs and old note identifiers during migration.

---

## 8. Human-readable identity

Conceptual fields:

```text
title
display_name
description
content_language
```

### `title`

Canonical title.

### `display_name`

UI-friendly label where it differs from the canonical title.

### `description`

A short current human-facing description.

This should not replace layered description records.

### `content_language`

Natural language such as:

```text
en
hi
pa
```

Programming language or subject should not be stored in the same field.

---

## 9. Lifecycle and truth state

One `status` field is not enough.

The model should distinguish several independent state dimensions.

### Lifecycle state

Where the object is in its lifecycle:

```text
draft
active
archived
deleted
```

### Validity state

Whether its information is currently considered operationally valid:

```text
current
stale
superseded
disputed
obsolete
unknown
```

### Availability state

Whether the original source is currently reachable:

```text
available
offline
missing
revoked
disconnected
unknown
```

### Processing state

Whether machine processing is complete:

```text
pending
indexed
partial
failed
unsupported
quarantined
```

These states must remain separate.

Example:

```text
Lifecycle:
    archived

Validity:
    historically valid

Availability:
    source disconnected

Processing:
    indexed
```

---

## 10. Temporal fields

Important conceptual timestamps include:

```text
created_at
updated_at
observed_at
ingested_at
valid_from
valid_to
archived_at
superseded_at
deleted_at
```

### Valid time versus recorded time

Smriti must distinguish:

```text
When something became true
from
When Smriti learned it
```

Example:

```text
Architecture changed:
    June 10

Smriti observed change:
    June 14
```

Both times matter for historical reconstruction.

---

## 11. Authorship and ownership

Conceptual fields:

```text
owner_id
created_by
generated_by
```

Contributors should normally be represented through typed relationships rather than repeated arrays.

Examples:

```text
person_dx
    created
note_architecture

agent_research
    generated
report_connector_analysis
```

---

## 12. Privacy and access metadata

Every important object should support:

```text
privacy_class
sensitivity
retention_policy
model_access_policy
security_domain
```

Possible values:

### Privacy

```text
public
shared
private
restricted
```

### Sensitivity

```text
normal
personal
confidential
secret
```

### Model access

```text
local_only
cloud_allowed
summary_only
never_to_model
```

### Security domain

Used to prevent unrelated or unauthorized context crossing.

Examples:

```text
personal
project_whimsical
project_client_a
legal_case_x
simulation_scenario_y
```

Semantic relevance must not override policy.

---

## 13. Revision and content identity

Conceptual fields:

```text
revision
content_hash
mime_type
size_bytes
```

### `revision`

Increments when meaningful object state changes.

Used for:

- synchronization,
- conflict detection,
- proposal validation,
- and derived-output invalidation.

### `content_hash`

Used for:

- change detection,
- deduplication,
- stale-index prevention,
- and selective reprocessing.

A source hash is not a permanent object ID.

Two objects may share content while remaining distinct objects.

---

# Part III — Sources and Representations

## 14. SourceRecord

A MemoryObject may be observed through one or more source systems.

Examples:

- local filesystem,
- Obsidian vault,
- Git,
- GitHub,
- email provider,
- cloud drive,
- calendar provider.

A SourceRecord conceptually contains:

```text
source_id
object_id
source_system
connector_id
native_id
locator
canonical_uri
path
source_revision
source_etag
first_seen_at
last_seen_at
availability_state
is_primary
```

The source record answers:

- Where did this object come from?
- Which connector observed it?
- What is its native ID?
- Where can it currently be found?
- Is it still available?
- Is it the primary source?

---

## 15. RepresentationRecord

One MemoryObject may have multiple representations.

Examples:

```text
Meeting
├── calendar event
├── video
├── audio
├── transcript
├── summary note
└── action-item list
```

Conceptual fields:

```text
representation_id
object_id
representation_type
mime_type
format
locator
content_hash
size_bytes
is_primary
created_at
extraction_state
```

Representations are not automatically separate identities unless they have independent meaning.

---

## 16. Original evidence versus derived representation

Representations should distinguish:

```text
original
normalized
extracted
transcribed
summarized
generated
thumbnail
preview
```

Example:

```text
image.png
    original

image thumbnail
    preview

OCR text
    extracted representation

context capsule
    derived representation
```

Smriti must preserve which representation was used to create each derived result.

---

# Part IV — Classification and Terms

## 17. Human and machine classification

Useful classification dimensions include:

```text
domain
subject
topic
tag
keyword
alias
language
```

Examples:

```text
domain:
    software

subject:
    python

topic:
    decorators
```

This resolves ambiguity in older fields where `lang` could mean either human language or programming language.

---

## 18. Classification provenance

A classification should preserve whether it was:

```text
human-authored
connector-provided
deterministically-derived
model-suggested
human-confirmed
```

Human-confirmed and machine-suggested classifications should not be treated as identical.

---

## 19. Normalized terms

Frequently used terms should be normalized for:

- filtering,
- grouping,
- search,
- and schema consistency.

Aliases may remain:

```text
AI orchestration
agent orchestration
tool orchestration
```

but Smriti may map them to one normalized concept while preserving the original human wording.

---

# Part V — Relationships

## 20. RelationRecord

Relationships form the structural graph.

Conceptual fields:

```text
relation_id
from_object_id
relation_type
to_object_id

source_type
source_object_id
created_by
human_confirmed

confidence
evidence_quality
strength
salience

maturity
state

valid_from
valid_to
created_at
updated_at

schema_version
```

---

## 21. Relationship dimensions must remain separate

### Truth confidence

How likely the relationship is factually correct.

### Evidence quality

How strong and direct the supporting evidence is.

### Strength

How structurally or repeatedly reinforced the relationship is.

### Salience

How useful the relationship is for current retrieval.

### Usage frequency

How often the relationship has appeared in successful retrieval.

### Temporal relevance

Whether it is relevant now or primarily historical.

Repeated retrieval must not automatically increase truth confidence.

---

## 22. Relationship maturity

Suggested maturity levels:

```text
candidate
provisional
stable
confirmed
```

### Candidate

One or more weak signals.

### Provisional

Multiple compatible signals.

### Stable

Repeatedly supported across time or sources.

### Confirmed

Human-confirmed or deterministically true.

---

## 23. Relationship lifecycle

Separately from maturity:

```text
active
historical
superseded
disputed
removed
```

A confirmed relation can later become historical.

A provisional relation can remain active but uncertain.

---

## 24. Relation source types

Possible sources:

```text
human
system
connector
imported
inferred
```

Examples:

```text
Git commit belongs to repository
    deterministic connector relation

Image illustrates decision
    model-inferred candidate

User confirms image relation
    human-confirmed relation
```

---

## 25. Relation families

### Structural

```text
part_of
contains
parent_of
belongs_to
```

### Semantic

```text
about
related_to
same_as
instance_of
```

### Evidence

```text
derived_from
sourced_from
supports
contradicts
cites
```

### Evolution

```text
supersedes
superseded_by
evolved_from
precedes
follows
```

### Project and execution

```text
implements
produced
resulted_in
blocked_by
depends_on
```

### Media

```text
illustrates
represents
transcript_of
recording_of
thumbnail_of
```

### Identity and communication

```text
created_by
owned_by
sent_by
sent_to
involves
```

Domain packs may extend this vocabulary through versioned schemas.

---

## 26. Relation evidence

A relation should be able to point to evidence such as:

```text
source object
document span
page
timestamp range
message
commit
explicit link
human explanation
```

Conceptual fields:

```text
relation_id
evidence_object_id
source_span
page_number
timestamp_start
timestamp_end
explanation
```

This allows Whimsical to explain why two objects are connected.

---

# Part VI — Claims and Evidence

## 27. Why a Claim model is required

Objects and relationships are not enough for precise contradiction detection.

This is too broad:

```text
Document A contradicts Document B
```

A more accurate model is:

```text
Document A asserts Claim X
Document B asserts Claim Y
Claim X contradicts Claim Y
```

---

## 28. ClaimRecord

A claim conceptually supports:

```text
claim_id
normalized_statement
subject_id
predicate
object_id_or_value
assertion_type
confidence
verification_state
valid_from
valid_to
```

Possible assertion types:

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

## 29. Claim relationships

Examples:

```text
document
    asserts
claim

evidence
    supports
claim

claim
    contradicts
claim

decision
    depends_on
claim
```

Claims are especially important for:

- legal research,
- scientific work,
- security analysis,
- contradiction detection,
- and wiki synthesis.

---

## 30. EvidenceRecord

Evidence should identify:

- original source,
- exact location,
- source revision,
- capture time,
- integrity information,
- extraction method,
- and verification state.

Evidence must remain distinguishable from model interpretation.

---

# Part VII — Provenance

## 31. ProvenanceRecord

Every derived object should preserve:

```text
object_id
source_object_id
source_system
extraction_method
extractor_version
generated_by
observed_at
source_span
confidence
human_verified
```

Examples:

```text
This summary came from document X.

This contextual image description used project note Y.

This wiki article was compiled from notes A, B, and C.

This relationship was inferred by model Z.
```

---

## 32. Derived-memory safety

A generated result must not silently become primary truth.

Derived outputs should record:

```text
source revisions
model ID
model version
prompt version
creation time
verification state
approval state
```

A change in source evidence should be able to invalidate or mark derived outputs stale.

---

## 33. Provenance chain

Whimsical should be able to expand:

```text
Wiki statement
    ↓
Synthesis record
    ↓
Context capsule
    ↓
Document section
    ↓
Original source file
```

Optimization must not destroy this chain.

---

# Part VIII — Descriptions

## 34. Description layers

Objects such as images, videos, documents, events, and repositories may have multiple descriptions.

### Source description

Filename, alt text, source caption, or provider text.

### Perceptual description

What is directly visible or extractable from the object.

Example:

```text
A monochrome diagram with three connected blocks.
```

### Contextual description

What the object means within a project or situation.

Example:

```text
A diagram created during the June redesign of the Whimsical–Smriti boundary.
```

### Human description

A user-authored or approved canonical description.

These fields must remain separate.

Contextual interpretation must not overwrite perceptual description.

---

## 35. Description state

Useful conceptual metadata:

```text
description_revision
description_confidence
description_generated_by
description_source_revision
description_state
```

Possible states:

```text
initial
refined
human_approved
stale
disputed
```

---

## 36. Description refinement

Descriptions should be refined only when:

- important new relationships appear,
- project identity becomes known,
- the existing description is low quality,
- the object is promoted to durable memory,
- the object is frequently retrieved,
- or the user requests improvement.

Do not regenerate all descriptions nightly.

---

# Part IX — Context Capsules

## 37. Purpose

Context capsules make retrieval token-efficient.

They are derived, versioned summaries linked to source revisions.

They do not replace original content.

---

## 38. Capsule levels

### Identity capsule

Approximate purpose:

- identify the object,
- state its type,
- state its project or role.

Usually very small.

### Short capsule

Contains:

- key meaning,
- current state,
- important relations,
- recent change.

### Detailed capsule

Contains:

- structured summary,
- important evidence,
- timeline,
- conflicts,
- and selected relationships.

### Full source

Loaded only when required for final evidence.

---

## 39. Capsule provenance

Each capsule should conceptually preserve:

```text
capsule_id
object_id
capsule_level
text
token_count
source_revision
language
generated_by
verified_state
created_at
```

A capsule becomes stale when the source revision or critical relationships change.

---

# Part X — Retrieval Metadata

## 40. Retrieval profile

Dynamic retrieval information should remain outside human YAML.

Conceptual fields:

```text
search_visibility
semantic_visibility
default_excluded

human_priority
salience_score
memory_strength
quality_score
authority_score

access_count
last_accessed_at
review_due_at

identity_token_cost
short_token_cost
detailed_token_cost

last_indexed_at
last_embedded_at
embedded_content_hash
embedding_model_id
```

---

## 41. Retrieval values are not truth values

A highly retrieved object is not automatically more truthful.

A recent object is not automatically more authoritative.

A strongly connected object is not automatically correct.

Retrieval ranking should combine:

- query fit,
- source authority,
- evidence quality,
- validity state,
- temporal relevance,
- privacy permission,
- and user context.

---

## 42. Token-aware retrieval

Suggested progression:

```text
structured filtering
→ identity capsules
→ candidate ranking
→ short capsules
→ detailed capsules
→ full evidence
```

This should be applied before sending context to a model.

---

# Part XI — Type-Specific Extensions

## 43. Markdown note

Possible note-specific fields:

```text
vault_id
relative_path
note_type
template_version

domain
subject
topic
content_language

human_summary
human_context
difficulty
priority

review_due_at
wiki_state
```

Human-visible subsets may be synchronized into YAML.

---

## 44. Image

Possible image-specific fields:

```text
width
height
format
orientation
color_space
captured_at
camera_make
camera_model
perceptual_hash

ocr_state
ocr_representation_id
perceptual_description
contextual_description
thumbnail_representation_id
```

Detected people, places, objects, and projects should generally be represented as relations.

---

## 45. Video

Possible video-specific fields:

```text
duration_ms
width
height
fps
video_codec
audio_codec
captured_at

transcript_representation_id
scene_index_version
scene_count
keyframe_count
thumbnail_representation_id
```

Scene segments should preserve timestamp ranges.

---

## 46. Audio

Possible audio-specific fields:

```text
duration_ms
codec
sample_rate
channels
captured_at
language

transcript_representation_id
speaker_index_version
```

Speakers should relate to person entities where confidence and privacy allow.

---

## 47. Document

Possible document-specific fields:

```text
document_format
page_count
document_author
document_date
document_version
text_extraction_state
outline_representation_id
```

Citations should preserve:

- page,
- section,
- span,
- or coordinates where possible.

---

## 48. Repository

Possible repository-specific fields:

```text
vcs_type
root_locator
remote_uri
default_branch
head_commit_id
repository_state
language_index_version
symbol_index_version
dependency_snapshot_id
last_scanned_at
```

Files, commits, symbols, issues, and dependencies should remain separate objects or representations.

---

## 49. Commit

Possible commit-specific fields:

```text
repository_id
commit_sha
parent_commit_ids
author_entity_id
committed_at
message
changed_file_count
insertions
deletions
branch_name
```

---

## 50. Message or conversation

A message object may include:

```text
connector_id
native_message_id
native_thread_id
sent_at
received_at
sender_entity_id
body_availability
attachment_count
```

Long-running conversations should support:

- thread objects,
- time/topic windows,
- thread summaries,
- important-message references,
- and promoted decisions or tasks.

---

## 51. Event

Possible fields:

```text
event_type
started_at
ended_at
timezone
all_day
location_entity_id
recurrence_id
event_state
```

Participants, projects, and produced artifacts should be relations.

---

## 52. Stream

Possible fields:

```text
stream_type
source_connector_id
event_schema_id
sampling_mode
sampling_interval
retention_policy
aggregation_policy
current_watermark
last_event_at
```

Raw stream events should normally remain outside the long-term object graph until aggregated into:

- episodes,
- anomalies,
- incidents,
- or observations.

---

## 53. Person or organization

Possible fields:

```text
entity_type
canonical_name
display_name
identity_resolution_state
```

External identifiers should remain separate:

```text
email
GitHub username
contact ID
provider account ID
```

Identity merges should require strong deterministic evidence or human approval.

---

## 54. Project

Possible fields:

```text
project_state
started_at
completed_at
owner_entity_id
primary_note_id
primary_repository_id
```

Goals, decisions, reasoning, and project history remain human-readable in Markdown where appropriate.

---

## 55. Skill and tool

Possible skill fields:

```text
version
input_schema
output_schema
required_permissions
verification_policy
risk_level
```

Possible tool fields:

```text
provider
capability_type
input_schema
output_schema
permission_scope
availability_state
risk_level
```

---

# Part XII — Domain Packs

## 56. Purpose

The universal core should remain domain-neutral.

A domain pack extends:

- object subtypes,
- relation vocabulary,
- required fields,
- evidence standards,
- retention rules,
- retrieval policies,
- workflows,
- and evaluation criteria.

---

## 57. Example: software engineering

Objects:

```text
repository
commit
branch
issue
pull request
test
build
deployment
incident
dependency
symbol
```

Relations:

```text
implements
modifies
fixes
depends_on
tested_by
deployed_as
caused
```

---

## 58. Example: legal research

Objects:

```text
case
statute
regulation
judgment
claim
evidence
jurisdiction
party
legal issue
citation
```

Relations:

```text
cites
overrules
distinguishes
applies
supports
contradicts
governed_by
```

Legal metadata may require:

```text
jurisdiction
court
decision_date
validity
precedential_weight
source_authenticity
citation_location
```

---

## 59. Example: authorized defensive security

Objects:

```text
asset
vulnerability
advisory
finding
configuration
test
control
incident
evidence
remediation
```

Relations:

```text
affects
detected_by
mitigated_by
validated_by
caused_by
depends_on
```

Required boundaries:

```text
authorization_scope
target_ownership
test_window
allowed_actions
evidence_policy
```

---

## 60. Domain-pack governance

Domain packs must be:

- versioned,
- validated,
- documented,
- testable,
- and migratable.

The system may propose schema improvements.

It must not freely create permanent unreviewed schemas.

---

# Part XIII — Real, Simulated, and Synthetic Data

## 61. Environment boundary

Objects should eventually support:

```text
real
synthetic
simulated
test
imported
```

Also:

```text
tenant_id
scenario_id
authorization_scope
security_domain
```

Simulated data must never silently merge into real-world memory.

---

## 62. Simulation interpretation

A simulation output is not an observed real-world fact.

Its assertion type should remain:

```text
simulation_output
```

Whimsical must present this distinction clearly.

---

# Part XIV — Data Quality

## 63. Ingestion quality

Incoming data should support:

```text
ingestion_quality
schema_valid
content_complete
source_available
normalization_warnings
```

New connector records may pass through:

```text
received
→ validated
→ normalized
→ accepted or quarantined
→ indexed
→ related
```

---

## 64. Quarantine

Objects should remain quarantined when:

- schema validation fails,
- MIME type is suspicious,
- timestamps are malformed,
- source identity is inconsistent,
- content is incomplete,
- provider data is corrupted,
- or security checks fail.

Quarantined data should not influence trusted retrieval or permanent relationships.

---

# Part XV — Migration from Previous Note Metadata

## 65. Previous YAML purposes remain important

Older fields should not be removed merely to reduce frontmatter.

Their meanings should be reassigned to appropriate layers.

Examples:

| Previous concept | New placement |
|---|---|
| Stable note ID | Universal identity |
| Type | `kind` + `subtype` |
| Status | lifecycle + validity |
| Domain/topic | classification |
| Context | human note metadata |
| Connections | human-confirmed relation projection |
| Strength | retrieval profile or relation strength |
| Access count | machine-only retrieval metadata |
| Review due | retrieval/review profile |
| Compiled state | wiki/compilation record |
| Contradictions | claim and relation system |
| Sources | selected human-visible sources + full provenance |

The purpose is preserved while the storage becomes cleaner.

---

# Part XVI — Anti-Patterns

## 66. One giant object schema

Wrong because it creates:

- hundreds of null fields,
- weak validation,
- difficult migrations,
- and slow indexing.

---

## 67. Arbitrary unversioned key-value metadata

Wrong because it causes:

- inconsistent field names,
- duplicate concepts,
- incompatible domain extensions,
- and difficult querying.

---

## 68. Embeddings as identity

Wrong because embeddings:

- change across models,
- are probabilistic,
- and do not define object continuity.

---

## 69. Summary as evidence

Wrong because a summary may omit or distort original meaning.

---

## 70. Relationship without evidence

Wrong for important or high-impact conclusions.

---

## 71. One score for truth and importance

Wrong because:

```text
important ≠ true
frequently retrieved ≠ authoritative
strongly connected ≠ current
```

---

## 72. Paths as permanent identity

Wrong because files move and connectors change.

---

## 73. Automatic identity merging

Wrong because false merges can leak context and corrupt the graph.

---

# Part XVII — Canonical Decisions

## 74. Final decisions

1. Every important object receives a stable Smriti identity.
2. Raw sources remain evidence and are not replaced by metadata.
3. The universal object core remains small.
4. Type-specific extensions hold specialized fields.
5. Sources and representations remain separate from canonical identity.
6. Relations are typed, evidenced, temporal, and versioned.
7. Confidence, evidence quality, strength, and salience remain separate.
8. Claims become first-class when statement-level reasoning is needed.
9. Provenance is required for derived memory.
10. Descriptions remain layered: source, perceptual, contextual, and human.
11. Context capsules improve token efficiency without replacing sources.
12. Human and machine classifications remain distinguishable.
13. Privacy and model-access policy are object-level concerns.
14. Bitemporal state is required for accurate historical reconstruction.
15. Domain packs extend the core through versioned schemas.
16. Real, simulated, synthetic, and test data remain isolated.
17. Quarantined data cannot silently influence trusted memory.
18. Existing YAML field purposes are preserved through normalized placement.
19. Whimsical consumes this model through Smriti APIs rather than direct storage access.
20. Metadata creates structure, but original evidence remains authoritative.

---

# Final Definition

> **A Smriti MemoryObject is a stable, versioned identity that connects one or more source representations to structured metadata, temporal state, privacy policy, provenance, claims, and typed relationships. The model is intentionally small at its core, extended by data type and domain, and designed so that efficient machine context never replaces original human-readable or source evidence.**
