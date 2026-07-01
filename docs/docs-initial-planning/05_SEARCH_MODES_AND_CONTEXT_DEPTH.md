# Search Modes and Context Depth

**Document:** `05_SEARCH_MODES_AND_CONTEXT_DEPTH.md`  
**Status:** Canonical planning decision  
**Scope:** Search modes, temporal scope, source scope, verification level, graph depth, context capsules, retrieval planning, historical reconstruction, budget controls, stopping rules, and the Whimsical–Smriti search boundary  
**Depends on:**  
- `00_REVISED_PROJECT_VISION.md`  
- `01_WHIMSICAL_SMRITI_SYSTEM_BOUNDARY.md`  
- `02_OBSIDIAN_SMRITI_RELATIONSHIP.md`  
- `03_METADATA_AND_MEMORY_OBJECT_MODEL.md`  
- `04_CONNECTOR_DATA_AND_SNAPSHOT_VISION.md`

---

## 1. Purpose

Whimsical and Smriti require multiple search modes because not every question deserves the same:

- latency,
- token cost,
- graph expansion,
- historical depth,
- source coverage,
- model strength,
- or verification effort.

A simple request such as:

```text
Open my current Whimsical architecture note.
```

should not trigger:

- historical reconstruction,
- archived snapshots,
- deep graph traversal,
- or a large reasoning model.

A different request such as:

```text
Reconstruct how the Whimsical–Smriti boundary changed over the last six months and show which documents supported each decision.
```

requires:

- versions,
- snapshots,
- superseded records,
- timelines,
- claims,
- provenance,
- and stronger verification.

The search system must therefore expose deliberate tradeoffs instead of hiding all retrieval behind one vague “smart search.”

Canonical principle:

> **Search mode defines the cost and breadth of retrieval. It does not guarantee correctness. Accuracy comes from source quality, provenance, temporal validity, authority, conflict handling, and verification.**

---

# Part I — Search Responsibility

## 2. Whimsical plans the search

Whimsical owns:

- interpreting the user’s intent,
- deciding whether the request is exact, semantic, historical, or investigative,
- selecting the search mode,
- choosing temporal and source scope,
- setting graph depth,
- setting verification requirements,
- setting token and model budgets,
- and deciding when enough evidence has been gathered.

Whimsical creates a structured `SearchPlan`.

---

## 3. Smriti executes memory retrieval

Smriti owns:

- object filtering,
- structured search,
- full-text search,
- semantic retrieval,
- graph expansion,
- temporal filtering,
- snapshot access,
- source authority handling,
- provenance expansion,
- policy enforcement,
- capsule selection,
- and evidence packaging.

Smriti returns an `EvidenceBundle`.

Smriti does not decide the user’s final goal or compose the final answer.

---

## 4. The search boundary

```text
User request
    ↓
Whimsical interprets intent
    ↓
Whimsical builds SearchPlan
    ↓
Smriti validates policy and scope
    ↓
Smriti retrieves and ranks evidence
    ↓
Smriti returns EvidenceBundle
    ↓
Whimsical verifies, synthesizes, and presents
```

Whimsical must not bypass Smriti’s:

- access rules,
- source restrictions,
- temporal filters,
- or provenance requirements.

---

# Part II — Search Is Multi-Axis

## 5. Search mode is not one slider

A search plan should be composed from several independent axes.

The main axes are:

1. **retrieval depth**
2. **temporal scope**
3. **source scope**
4. **graph depth**
5. **verification level**
6. **context depth**
7. **model budget**
8. **latency target**
9. **privacy and permission scope**

A mode supplies defaults, but the axes remain inspectable and adjustable.

---

## 6. Retrieval depth

Possible levels:

```text
exact
light
standard
deep
forensic
research
```

This determines how many retrieval stages are permitted.

---

## 7. Temporal scope

Possible scopes:

```text
current
recent_14_days
recent_30_days
project_lifetime
all_time
specific_date
date_range
historical_versions
```

Temporal scope should be independent from retrieval depth.

A user may request:

```text
Instant search
within a specific project

Deep search
only for the last 14 days

Historical search
for one exact date
```

---

## 8. Source scope

Possible source scopes:

```text
active_memory
selected_projects
selected_connectors
all_connected_sources
archived_memory
snapshots
disconnected_sources
deleted-source tombstones
external_web
```

External web research belongs to Whimsical’s broader research workflow, not directly to Smriti’s internal memory retrieval.

---

## 9. Verification level

Possible levels:

```text
none
basic
source_checked
multi_source
provenance_required
forensic
```

### None

Useful only for low-risk navigation and rough recall.

### Basic

Checks source state and object revision.

### Source checked

Confirms that important claims are linked to accessible evidence.

### Multi-source

Prefers corroboration across independent sources.

### Provenance required

Every important conclusion must trace to original evidence.

### Forensic

Requires:

- version,
- timestamp,
- source state,
- snapshot state,
- chain of custody,
- and explicit uncertainty.

---

## 10. Graph depth

Possible defaults:

```text
0 hops
1 hop
2 hops
bounded multi-hop
```

Graph depth should be tightly controlled.

More hops increase:

- recall,
- token use,
- noise,
- privacy exposure,
- and false association risk.

---

# Part III — Canonical Search Modes

## 11. Mode 0 — Instant

### Purpose

Fast navigation and exact retrieval.

### Typical questions

```text
Open my current Smriti overview note.
Find the GitHub issue numbered 42.
Show the file with this exact title.
What is the current status of Project Whimsical?
```

### Data scope

- current active objects,
- exact IDs,
- titles,
- aliases,
- structured metadata,
- direct source-native relationships,
- current paths,
- current connector state.

### Methods

- direct ID lookup,
- exact metadata filters,
- full-text lookup,
- direct graph edges,
- no model by default.

### Excludes by default

- archived objects,
- historical snapshots,
- deep semantic similarity,
- disconnected sources,
- multi-hop graph traversal,
- model synthesis.

### Characteristics

```text
Latency:
    minimal

Token cost:
    none or near zero

Graph depth:
    0–1

Verification:
    basic
```

### Failure behavior

If exact retrieval fails, Whimsical may suggest moving to Quick rather than silently expanding scope.

---

## 12. Mode 1 — Quick

### Purpose

Fast semantic recall with limited context.

### Typical questions

```text
Find the note where I discussed metadata as the structural brain.
Show recent images related to the Whimsical redesign.
What did I recently decide about connector snapshots?
```

### Data scope

- active memory,
- recent 30-day data by default,
- selected project,
- current connected sources,
- direct archived matches only when strongly relevant.

### Methods

- metadata filters,
- full-text search,
- semantic search over short capsules,
- one-hop graph expansion,
- small local model optional.

### Characteristics

```text
Latency:
    low

Token cost:
    small

Graph depth:
    1

Verification:
    basic or source-checked
```

### Appropriate use

Quick is suitable for:

- recall,
- navigation,
- recent project context,
- finding likely notes or files,
- and low-risk summarization.

---

## 13. Mode 2 — Standard

### Purpose

Default project-aware retrieval for ordinary reasoning and work.

### Typical questions

```text
Summarize the current Whimsical–Smriti architecture.
What are the unresolved decisions in this project?
Which files and commits support the current connector design?
```

### Data scope

- active memory,
- current project,
- relevant recent connectors,
- current snapshots,
- strongly related historical objects,
- selected archived material,
- source records required for evidence.

### Methods

- structured filtering,
- full-text search,
- semantic search,
- entity and topic matching,
- one- to two-hop graph expansion,
- context capsules,
- selective source expansion,
- limited contradiction checking.

### Characteristics

```text
Latency:
    moderate

Token cost:
    bounded

Graph depth:
    1–2

Verification:
    source-checked
```

### Standard behavior

Standard should:

- prioritize current authoritative objects,
- include historical context only when directly relevant,
- penalize stale derived summaries,
- expand original sources before final claims,
- and return clear provenance.

This is the default mode for most Whimsical workspaces.

---

## 14. Mode 3 — Deep

### Purpose

Investigative retrieval across current and historical memory.

### Typical questions

```text
Find inconsistencies across the Whimsical and Smriti planning documents.
Explain how the project vision changed and why.
Which previous decisions conflict with the current architecture?
```

### Data scope

- active objects,
- archived objects,
- selected snapshots,
- disconnected-source history,
- related project history,
- claims,
- contradictions,
- provenance,
- relevant derived outputs.

### Methods

- multi-stage retrieval,
- structured and semantic search,
- two-hop graph traversal by default,
- timeline reconstruction,
- contradiction candidates,
- evidence diversity,
- source comparison,
- stronger reasoning model where permitted.

### Characteristics

```text
Latency:
    higher

Token cost:
    significant but capped

Graph depth:
    usually 2

Verification:
    multi-source or provenance-required
```

### Deep search safeguards

Deep search must include:

- candidate limits,
- source authority ranking,
- stale-source penalties,
- duplicate suppression,
- historical/current separation,
- derived-source penalties,
- privacy boundaries,
- and explicit stopping criteria.

Deep search should not become “load everything.”

---

## 15. Mode 4 — Historical / Forensic

### Purpose

Reconstruct what was true, known, believed, or available at a specific time.

### Typical questions

```text
What was the Whimsical architecture on June 1?
Which information was available before this decision?
When did this relationship first appear?
How did this GitHub issue evolve before it was closed?
```

### Data scope

- object versions,
- snapshots,
- path history,
- superseded records,
- historical graph edges,
- tombstones,
- connector snapshot state,
- bitemporal validity.

### Methods

- version selection,
- valid-time filtering,
- recorded-time filtering,
- snapshot reconstruction,
- relation-state reconstruction,
- source availability verification,
- timeline generation.

### Characteristics

```text
Latency:
    high

Token cost:
    moderate to high

Graph depth:
    bounded by historical relevance

Verification:
    forensic
```

### Mandatory distinction

Historical search must distinguish:

```text
Valid time:
    when something was true

Recorded time:
    when Smriti learned it
```

### Output requirements

A historical answer should state:

- target date or range,
- which snapshot or versions were used,
- what evidence was available then,
- what was learned later,
- and which sources were unavailable or incomplete.

---

## 16. Mode 5 — Research / Maximum

### Purpose

Highest-depth synthesis across Smriti, selected live connectors, and external research.

### Typical questions

```text
Create a verified architecture review using all current project evidence and relevant external research.
Compare this system design with current local-first memory architectures.
Build a legal or scientific research brief with citations and contradictions.
```

### Data scope

- all permitted relevant Smriti memory,
- selected live connectors,
- current and historical evidence,
- selected external web research,
- claims and contradiction structures,
- domain-specific sources.

### Methods

- iterative retrieval,
- query decomposition,
- external research,
- source comparison,
- citation verification,
- contradiction analysis,
- multiple evidence passes,
- strongest permitted model,
- explicit token and cost budget.

### Characteristics

```text
Latency:
    highest

Token cost:
    highest, explicit

Graph depth:
    bounded multi-hop

Verification:
    provenance-required or forensic
```

### Maximum does not mean unlimited

Research / Maximum must still enforce:

- source limits,
- iteration limits,
- token caps,
- model-call caps,
- time budgets,
- permissions,
- and stop conditions.

---

# Part IV — Scope Controls

## 17. Temporal scope controls

A user or workflow should be able to choose:

```text
Current only
Last 14 days
Last 30 days
Project lifetime
All time
Specific date
Date range
Include historical versions
```

These controls should remain visible in advanced search planning.

---

## 18. Source scope controls

Possible toggles:

```text
Current Smriti memory
Obsidian
Filesystem
Git
GitHub
Selected connector
All connected connectors
Archived objects
Snapshots
Disconnected sources
External web
```

The user should understand when external or disconnected data is included.

---

## 19. State scope controls

Possible object-state filters:

```text
active
draft
archived
superseded
disputed
deleted tombstones
unavailable source
quarantined
```

Quarantined objects should be excluded from normal trusted retrieval.

---

## 20. Project scope

Project scope is one of the most important retrieval boundaries.

Default behavior should prefer:

- the active project,
- directly linked subprojects,
- relevant people,
- related repositories,
- and recent project events.

Cross-project expansion should require:

- explicit relation strength,
- user request,
- or a deep/research mode.

This helps prevent unrelated personal data from leaking into a task.

---

# Part V — Retrieval Pipeline

## 21. Stage 1 — Policy and scope validation

Before retrieval, Smriti checks:

- user identity,
- object permissions,
- model-access policy,
- security domain,
- connector scope,
- project boundary,
- source availability,
- and requested historical scope.

Unauthorized context must not enter the candidate set.

---

## 22. Stage 2 — Structured filtering

Filter using:

- object type,
- project,
- source,
- time,
- lifecycle,
- validity,
- people,
- repository,
- connector,
- domain,
- and privacy.

Structured filtering should happen before semantic retrieval.

---

## 23. Stage 3 — Exact and full-text retrieval

Use:

- IDs,
- titles,
- aliases,
- filenames,
- paths,
- issue numbers,
- commit hashes,
- keywords,
- and note text.

Exact matches should generally outrank vague semantic similarity.

---

## 24. Stage 4 — Semantic candidate retrieval

Semantic search should use:

- short capsules,
- selected text chunks,
- OCR,
- transcripts,
- and domain-specific representations.

It should not automatically search every raw object.

---

## 25. Stage 5 — Entity and relation expansion

Expand through:

- projects,
- people,
- repositories,
- events,
- decisions,
- sources,
- and explicit links.

Expansion should obey graph-depth and candidate limits.

---

## 26. Stage 6 — Temporal filtering

Filter or rank by:

- current validity,
- target date,
- source snapshot,
- supersession,
- archive state,
- and last verification.

Current questions should prefer current sources.

Historical questions should reconstruct the target state rather than merely retrieve old text.

---

## 27. Stage 7 — Authority and evidence ranking

Rank using:

- human authority,
- source authority,
- evidence quality,
- deterministic provenance,
- verification state,
- current validity,
- and directness.

Suggested general precedence:

```text
Human-approved canonical source
    >
Verified source-derived record
    >
Deterministic metadata
    >
High-quality connector source
    >
Model-derived summary
    >
Model-inferred relation
```

This precedence may be adapted by domain packs.

---

## 28. Stage 8 — Deduplication and diversity

The retrieval system should remove:

- duplicate representations,
- repeated summaries of the same source,
- copied connector records,
- and near-identical historical versions.

It should also preserve useful diversity:

- multiple independent sources,
- current and historical views,
- supporting and contradicting evidence,
- and different source types.

---

## 29. Stage 9 — Context assembly

Use progressive context depth:

```text
identity capsule
→ short capsule
→ detailed capsule
→ selected source span
→ full source
```

Full sources should be expanded only for high-value candidates.

---

## 30. Stage 10 — Verification

Depending on mode, verify:

- source availability,
- object revision,
- claim evidence,
- temporal validity,
- contradiction state,
- and citation path.

---

## 31. Stage 11 — Stop or iterate

Whimsical should stop when:

- the user’s intent is satisfied,
- required evidence is present,
- confidence threshold is met,
- additional retrieval produces low marginal value,
- or the budget is reached.

Whimsical may iterate when:

- key evidence is missing,
- sources conflict,
- identity is uncertain,
- a historical gap exists,
- or the answer would otherwise rely only on derived summaries.

---

# Part VI — Context Capsules

## 32. Why capsules exist

Memory can grow far beyond any single model context window.

Context capsules provide efficient layered representations.

They are:

- derived,
- versioned,
- source-linked,
- and invalidated when important evidence changes.

---

## 33. Level 0 — Identity capsule

Approximate size:

```text
20–50 tokens
```

Contains:

- title,
- object type,
- project,
- current state,
- one-line role.

Example:

```text
Architecture decision defining Whimsical as the orchestration layer and Smriti as the persistent memory substrate.
```

---

## 34. Level 1 — Short capsule

Approximate size:

```text
100–250 tokens
```

Contains:

- short summary,
- current status,
- important entities,
- key relations,
- recent change,
- source authority.

---

## 35. Level 2 — Detailed capsule

Approximate size:

```text
500–1500 tokens
```

Contains:

- structured summary,
- decision history,
- important claims,
- supporting evidence,
- contradictions,
- timeline,
- unresolved questions,
- and selected relation context.

---

## 36. Full source

Used when:

- final evidence is required,
- exact wording matters,
- a claim is disputed,
- a citation is needed,
- or a derived summary may be insufficient.

Full source loading should remain selective.

---

## 37. Capsule invalidation

A capsule should become stale when:

- source revision changes,
- human summary changes,
- important relationships change,
- object validity changes,
- a contradiction is confirmed,
- or the generating model/prompt is deprecated.

Capsules should preserve:

```text
source revision
relation revision
model ID
prompt version
creation time
verification state
```

---

# Part VII — SearchPlan

## 38. Conceptual SearchPlan fields

A SearchPlan may include:

```text
plan_id
query
intent_type
mode

temporal_scope
source_scope
project_scope
object_types
state_filters

graph_depth
verification_level
context_depth

token_budget
model_budget
latency_target
iteration_limit

include_archived
include_snapshots
include_disconnected
include_external_web

required_evidence_types
output_requirements
```

---

## 39. Example Standard SearchPlan

```json
{
  "mode": "standard",
  "query": "What are the unresolved architecture decisions?",
  "project_scope": ["project_whimsical", "project_smriti"],
  "temporal_scope": "project_lifetime",
  "source_scope": [
    "obsidian",
    "filesystem",
    "git",
    "github"
  ],
  "graph_depth": 2,
  "verification_level": "source_checked",
  "context_depth": "detailed_for_top_results",
  "token_budget": 12000,
  "include_archived": true,
  "include_snapshots": false,
  "iteration_limit": 2
}
```

---

## 40. SearchPlan inspection

Whimsical should eventually allow advanced users to inspect:

- selected mode,
- included sources,
- excluded sources,
- date range,
- graph depth,
- model usage,
- token budget,
- and verification level.

This improves trust and debuggability.

---

# Part VIII — EvidenceBundle

## 41. Purpose

Smriti returns evidence in a structured package rather than composing the final answer.

An EvidenceBundle may include:

```text
matched objects
ranked capsules
source references
selected source spans
relations
claims
contradictions
provenance paths
versions
snapshot state
availability
permissions
ranking explanations
token estimates
```

---

## 42. Evidence classification

Each item should declare whether it is:

```text
human-authored
original source
connector-provided
deterministically-derived
model-derived
model-inferred
human-confirmed
historical snapshot
simulated
```

Whimsical must not present these categories as equally authoritative.

---

## 43. Retrieval explanation

Where useful, the bundle should explain:

```text
Matched exact title
Linked to active project
Current valid decision
Supported by Git commit
Historical source excluded
Archived contradiction included
```

This helps diagnose poor search behavior.

---

# Part IX — Historical Reconstruction

## 44. Historical search is not old-text search

Finding a document written in the past is not enough.

Historical reconstruction must answer:

- What state existed at the target time?
- Which objects were current then?
- Which sources were connected?
- Which relations existed?
- Which facts were known then?
- Which later facts must be excluded?
- Which evidence is missing?

---

## 45. Bitemporal reconstruction

Use both:

```text
valid time
recorded time
```

Example:

```text
Decision valid from:
    June 10

Smriti learned it:
    June 14
```

A query asking:

```text
What did the user know on June 12?
```

must not include information first learned on June 14, even if the event itself occurred on June 10.

---

## 46. Snapshot honesty

Historical outputs should show:

- snapshot coverage,
- source availability,
- missing content,
- frozen connector state,
- and whether reconstruction is complete or partial.

Example:

```text
Git history:
    complete

Obsidian snapshots:
    complete

GitHub issue comments:
    metadata only

Email source:
    disconnected; full content unavailable
```

---

# Part X — Accuracy and Noise Controls

## 47. More context is not always better

Adding more:

- snapshots,
- graph hops,
- archived data,
- and semantic matches

can reduce answer quality.

Deep modes must use stronger filtering, not merely larger retrieval.

---

## 48. Current authority versus historical relevance

For current questions:

- prefer current valid sources,
- include historical sources only for explanation,
- penalize superseded records.

For historical questions:

- reconstruct the target date,
- do not allow present-day summaries to overwrite past state.

---

## 49. Derived-source penalty

A generated summary based on another generated summary should be ranked below direct evidence.

Example:

```text
Original document
    >
verified capsule from document
    >
wiki article compiled from capsule
    >
Dream insight based on wiki article
```

The provenance chain remains useful, but indirect derivation should reduce authority.

---

## 50. Duplicate evidence control

Ten summaries derived from one document are not ten independent sources.

Evidence diversity should be calculated from original source lineage.

---

## 51. Contradiction handling

When important sources disagree, retrieval should include:

- both claims,
- their supporting evidence,
- validity periods,
- source authority,
- and verification state.

Whimsical should present the disagreement rather than average it into one answer.

---

# Part XI — Privacy and Permission

## 52. Relevance does not grant access

An object may be highly relevant but forbidden.

Search must enforce:

- object privacy,
- project boundary,
- connector scope,
- security domain,
- model-access policy,
- and user identity.

A private journal should not enter a coding-agent context unless explicitly permitted.

---

## 53. Model-access filtering

Before context reaches a model, Smriti should apply:

```text
local_only
cloud_allowed
summary_only
never_to_model
```

A search result may be visible to the user but unavailable to a cloud model.

Whimsical must adapt the workflow accordingly.

---

## 54. Sensitive source minimization

For sensitive data:

- prefer structured fields,
- use local models,
- use short capsules,
- exclude unnecessary raw content,
- and record which data entered the model context.

---

# Part XII — Budget and Performance

## 55. Budget dimensions

Every non-trivial search should be bounded by some combination of:

- candidate count,
- graph nodes,
- graph edges,
- source expansions,
- token count,
- model calls,
- external requests,
- time,
- and cost.

---

## 56. Candidate caps

Example conceptual defaults:

```text
Exact candidates:
    100

Semantic candidates:
    50

Graph-expanded candidates:
    100

Detailed capsules:
    10

Full source expansions:
    3–5
```

These are planning examples, not final implementation constants.

---

## 57. Cache strategy

Cache:

- exact query results,
- stable capsules,
- embedding candidates,
- graph neighborhoods,
- source expansions,
- and verified evidence bundles

when:

- permissions match,
- object revisions have not changed,
- search-plan scope is equivalent,
- and source freshness is acceptable.

---

## 58. Incremental invalidation

Invalidate only affected search artifacts when:

- source content changes,
- relation state changes,
- privacy changes,
- project membership changes,
- or a connector is disconnected.

Do not rebuild the entire search system for every change.

---

## 59. Latency targets

Early planning targets may include:

```text
Exact metadata search:
    p95 under 100 ms

Hybrid local search:
    p95 under 750 ms

One-hop graph expansion:
    under 150 ms

Context assembly:
    under 1 second

First useful response:
    3–5 seconds where possible
```

These are evaluation targets, not guarantees.

---

# Part XIII — Search Evaluation

## 60. Retrieval benchmarks

Search should be evaluated separately for:

- exact lookup,
- semantic recall,
- project context,
- entity retrieval,
- timeline retrieval,
- cross-connector retrieval,
- historical reconstruction,
- and contradiction retrieval.

Metrics may include:

```text
Recall@K
Precision@K
MRR
nDCG
citation accuracy
faithfulness
source diversity
temporal correctness
```

---

## 61. Mode-specific evaluation

### Instant

Evaluate:

- exactness,
- latency,
- false positive rate.

### Quick

Evaluate:

- recent-context recall,
- semantic usefulness,
- latency.

### Standard

Evaluate:

- project relevance,
- evidence quality,
- current-state correctness.

### Deep

Evaluate:

- contradiction discovery,
- historical relevance,
- source diversity,
- token efficiency.

### Historical

Evaluate:

- version correctness,
- valid-time accuracy,
- recorded-time accuracy,
- snapshot completeness.

### Research / Maximum

Evaluate:

- citation quality,
- evidence coverage,
- contradiction handling,
- final faithfulness,
- cost.

---

## 62. Human usefulness

A technically relevant result may still be unhelpful.

The system should collect reviewed examples of:

- useful retrieval,
- irrelevant retrieval,
- missing evidence,
- wrong historical state,
- excessive context,
- and privacy boundary violations.

These examples become the basis for improving retrieval profiles and domain packs.

---

# Part XIV — Anti-Patterns

## 63. One search mode for everything

Wrong because:

- simple requests become slow and expensive,
- complex requests become shallow,
- and the user cannot control tradeoffs.

---

## 64. Deep means load everything

Wrong because:

- noise increases,
- privacy exposure increases,
- token cost explodes,
- and contradictory stale context may dominate.

---

## 65. Semantic similarity as truth

Wrong because two objects can be semantically similar but unrelated or contradictory.

---

## 66. Graph depth without bounds

Wrong because multi-hop expansion can quickly reach unrelated personal data.

---

## 67. Recent means authoritative

Wrong because recent content may be speculative, while an older confirmed decision remains valid.

---

## 68. Historical search using current summaries

Wrong because current summaries may contain later knowledge.

---

## 69. Ten derived summaries as ten sources

Wrong because independent evidence must be calculated from source lineage.

---

## 70. Model decides permissions

Wrong because policy must filter context before model access.

---

## 71. Search without stopping criteria

Wrong because iterative retrieval can consume unlimited tokens without improving the answer.

---

# Part XV — Canonical Decisions

## 72. Final decisions

1. Search is planned by Whimsical and executed by Smriti.
2. Search mode is composed from multiple inspectable axes.
3. The canonical modes are Instant, Quick, Standard, Deep, Historical/Forensic, and Research/Maximum.
4. Standard is the default for ordinary project work.
5. Search modes describe cost, depth, and scope; they do not guarantee correctness.
6. Temporal scope remains independent from search depth.
7. Source scope must explicitly distinguish active, archived, snapshot, disconnected, and external sources.
8. Structured filtering occurs before semantic retrieval.
9. Exact matches generally outrank vague semantic similarity.
10. Graph expansion remains bounded.
11. Context capsules provide progressive token-efficient context.
12. Full sources are loaded selectively for evidence.
13. Current questions prefer current valid authority.
14. Historical questions reconstruct target-time state using bitemporal records.
15. Derived sources receive lower authority than direct evidence.
16. Duplicate evidence is detected through source lineage.
17. Contradictions are preserved and presented rather than silently merged.
18. Relevance never overrides privacy or permission.
19. Search plans require budgets and stopping criteria.
20. Retrieval quality is evaluated separately by mode and task type.

---

# Final Definition

> **Whimsical search is a policy-governed planning process that chooses the appropriate depth, time range, source scope, graph expansion, context level, verification standard, and computational budget for a user’s intention. Smriti executes that plan through structured, semantic, relational, temporal, and provenance-aware retrieval, returning evidence rather than an untraceable answer.**
