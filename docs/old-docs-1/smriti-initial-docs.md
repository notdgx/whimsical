# DX42 KNOWLEDGE BRAIN
## Complete Project Documentation & Technical Reference
### Version 1.0 | Author: dx42 | Date: 2026

---

> **This document is a living record of a complete cognitive operating system designed from first principles. It covers the full intellectual journey from a simple Obsidian vault to a self-improving, psychologically-grounded, AI-augmented personal knowledge system. It is brutal, non-biased, and complete.**

---

# TABLE OF CONTENTS

1. [Executive Summary](#1-executive-summary)
2. [Why This Project Exists](#2-why-this-project-exists)
3. [Evolution of Thinking](#3-evolution-of-thinking)
4. [Current Systems: Comparison & Benchmarks](#4-current-systems-comparison--benchmarks)
5. [Is This Unique?](#5-is-this-unique)
6. [Human Psychology: The Blueprint](#6-human-psychology-the-blueprint)
7. [The Seven + One Layers Architecture](#7-the-seven--one-layers-architecture)
8. [The Complete YAML Schema](#8-the-complete-yaml-schema)
9. [Note Types & Lifecycle](#9-note-types--lifecycle)
10. [How to Take Notes in This System](#10-how-to-take-notes-in-this-system)
11. [The Wiki Pipeline](#11-the-wiki-pipeline)
12. [Cognitive Algorithms](#12-cognitive-algorithms)
13. [The Cognitive Layer: Personal LLM](#13-the-cognitive-layer-personal-llm)
14. [Connectors: The Sensory Layer](#14-connectors-the-sensory-layer)
15. [The Complete Command Set](#15-the-complete-command-set)
16. [Panel Features](#16-panel-features)
17. [Tech Stack](#17-tech-stack)
18. [Query Examples Across All Aspects](#18-query-examples-across-all-aspects)
19. [CLI Agent Integration](#19-cli-agent-integration)
20. [Perplexity Clone Integration (dx42-search)](#20-perplexity-clone-integration-dx42-search)
21. [Folder Architecture](#21-folder-architecture)
22. [Versioning Roadmap](#22-versioning-roadmap)
23. [Implementation Guide](#23-implementation-guide)
24. [Testing & Benchmarking](#24-testing--benchmarking)
25. [Flaws, Limitations & Honest Failures](#25-flaws-limitations--honest-failures)
26. [Secondary Brain: The Concept](#26-secondary-brain-the-concept)
27. [Path to AGI & Personalized AI](#27-path-to-agi--personalized-ai)
28. [Open Source Strategy & Product Vision](#28-open-source-strategy--product-vision)
29. [Future Roadmap](#29-future-roadmap)
30. [Final Honest Score](#30-final-honest-score)

---

# 1. EXECUTIVE SUMMARY

DX42 Knowledge Brain is a **Cognitive Operating System** built on plain markdown files, augmented by a local SQLite database, semantic vector search, a fine-tuned personal LLM orchestrator, and a collection of cognitive algorithms that mimic — and in key areas surpass — how human memory actually works.

It is not:
- A note-taking app
- A second brain in the Tiago Forte sense
- A RAG pipeline over markdown
- A chatbot with memory
- A productivity system

It is a **self-improving, psychologically-grounded, locally-hosted personal intelligence layer** that:

- Captures knowledge across all five human knowledge types
- Implements all seven core memory processes
- Connects to external data sources as sensory inputs
- Learns your patterns and vocabulary continuously
- Gets smarter every night while you sleep
- Scales from 50 notes to 50,000 notes without restructuring
- Costs less than $3/month to run at full capacity
- Runs 90% locally with zero privacy compromise
- Lasts 100 years because its foundation is plain text

**Current honest score: 6.2/10** (at phase 0 with no data)
**Projected score at full maturity: 9.1/10**

The gap between those two numbers is not a design failure. It is a data maturity problem. The system becomes what you put into it.

---

# 2. WHY THIS PROJECT EXISTS

## The Problem With Every Existing Solution

Every current solution to personal knowledge management fails at the same fundamental level: **they optimize for storage, not for thinking.**

### The Filing Cabinet Problem

Traditional note-taking (Notion, Obsidian vanilla, Evernote, Apple Notes):
- Notes are stored
- Notes are retrieved
- Notes do not connect automatically
- Notes do not decay appropriately
- Notes do not synthesize into understanding
- Notes do not remember what they meant to you
- Notes do not know what you know elsewhere

This is a filing cabinet. A filing cabinet does not think.

### The RAG Problem

Standard RAG systems (most AI-augmented note tools):
- Embed documents as vectors
- Retrieve by similarity
- Feed to LLM
- Return answer

Problems:
- Stateless: every query starts from zero
- Generic: model does not know you
- Expensive at scale: full notes in context
- No memory of what you asked before
- No understanding of how knowledge grew
- No behavioral context
- No cross-domain synthesis
- No forgetting
- No consolidation
- Feels like a smarter Google, not a thinking partner

### The Generic AI Problem

ChatGPT, Claude, Perplexity:
- Know everything about the world
- Know nothing about you specifically
- Cannot improve answers from your corrections
- Have no memory of your past understanding
- Cannot surface your personal insights
- Cannot tell you what YOU believe, only what is generally true
- Privacy: your data on their servers

### The Missing Layer

What none of these have:

```
A system that knows:
* what you specifically learned and when
* how your understanding of X evolved
* what you connect to what (personally)
* what you are forgetting and need to review
* what your behavioral patterns reveal about you
* what you were confused about and what resolved it
* how your learning velocity varies by domain
* what you will likely need to know next
* how to answer in YOUR voice and vocabulary
```

This project is the missing layer.

## The Core Thesis

> The value of a knowledge system is not proportional to how much it stores. It is proportional to how deeply it understands the person whose knowledge it holds.

A 1.5B parameter model fine-tuned on your specific knowledge and patterns will give better answers about your life and learning than GPT-4 Turbo, which knows nothing personal about you.

This is not a bold claim. It is a mathematical certainty given the narrow domain.

---

# 3. EVOLUTION OF THINKING

## Stage 1: The Naive Phase (Starting Point)

**Initial state:** An Obsidian vault with:
- Inconsistent notes
- Mostly LLM copy-paste content
- No YAML standards
- No naming conventions
- Good folder instincts but messy execution
- 4 daily notes in 6 months of use

**Initial thinking:** "I need a better filing system."

**What was wrong with this thinking:** Filing was not the problem. Thinking was the problem. The vault was a storage system being used as a thinking tool without the cognitive infrastructure to support actual thinking.

## Stage 2: Structure Realization

**Insight:** The folder structure, YAML schema, and naming conventions matter enormously — but they are not the end goal. They are the nervous system. Without consistent data, no intelligence layer can function.

**Key decisions made:**
- Role-based folder structure (not topic-based)
- Controlled vocabulary for all classification fields
- `summary` as the single most important field
- `context` as the irreplaceable human layer
- `connects_to` as the cross-domain insight recorder
- Unique IDs with type prefixes
- Template-based automation via Templater

## Stage 3: The Static Problem

**Insight:** Even a perfectly structured vault is dead. Notes do not change after creation. The understanding of seekg() written in January 2026 does not automatically update when Rust ownership is learned in March, even though they are the same concept.

**Human comparison:** Human memory reconstructs every time it retrieves. The memory of seekg() accessed in March is richer than in January because it is rebuilt with everything learned since.

**Response:** The consolidation engine, association forming, schema evolution tracker, and reconstruction layer.

## Stage 4: The Token Problem

**Insight:** Sending full notes to LLMs is prohibitively expensive at scale and produces worse results than sending summaries first (lost-in-the-middle problem).

**Response:** Summary-first two-pass retrieval, single-pass metadata generation, prompt caching, local-first with cloud fallback.

## Stage 5: The Psychological Architecture

**Insight:** The system mirrors only declarative memory (knowing that). It has no procedural memory (knowing how), episodic memory (knowing when/where), conceptual memory (knowing why), or metacognitive memory (knowing about knowing).

**Response:** Mapped all five knowledge types to specific system components. Mapped all seven memory processes to specific algorithms.

## Stage 6: The Living Brain Requirement

**Insight:** The system needs to change without user action. Human brains consolidate during sleep, form associations from co-occurrence, detect contradictions automatically, predict future needs from patterns. A static system that only responds to explicit commands is not a cognitive partner.

**Response:** Nightly consolidation engine, UltraThink loop, forgetting curve, schema snapshots, future awareness layer.

## Stage 7: The Sensory Layer

**Insight:** A brain without senses only knows what it is explicitly told. Real cognition integrates sensory experience: what music you listen to when productive, what your heart rate was when you had the insight, what code you wrote the day you understood file IO.

**Response:** Connector architecture as sensory layer. MCP protocol standard. Triggered by relevance, not streaming.

## Stage 8: The Orchestrator

**Insight:** A generic LLM routing queries against a personal knowledge base produces generic answers. What is needed is a model that knows the vault so deeply it can route, assemble, and pre-process context in a personalized way before the external AI even sees the query.

**Response:** Fine-tuned 7-8B parameter cognitive layer sitting between the user and external AI.

## Where Thinking Stands Now

The project has evolved from:
`"I need better notes"` → `"I need a cognitive operating system"`

This is not scope creep. This is the natural destination of asking "what would actually work?" honestly enough times.

---

# 4. CURRENT SYSTEMS: COMPARISON & BENCHMARKS

## The Competitive Landscape

| System | Type | Privacy | Local | Personalization | Memory | Cost/month | Longevity |
|--------|------|---------|-------|-----------------|--------|------------|-----------|
| Notion AI | Cloud notes + AI | Low | No | Minimal | Session only | $10-20 | Medium |
| Obsidian (vanilla) | Local markdown | High | Yes | None | None | $0-10 | High |
| Mem.ai | AI-first notes | Low | No | Medium | Limited | $14-20 | Low |
| Reflect | Networked notes | Low | No | Low | None | $10 | Low |
| Rewind AI | Screen recorder | Very Low | Partial | Medium | Behavioral | $19 | Low |
| NotebookLM | AI over docs | Medium | No | Low | Session | Free-$20 | Medium |
| Roam Research | Graph notes | Medium | No | None | None | $15 | Medium |
| Logseq | Local graph | High | Yes | None | None | $0 | High |
| **DX42 Brain** | **Cognitive OS** | **Maximum** | **Yes** | **Maximum** | **Full** | **<$3** | **Maximum** |

## Detailed Scoring Against Key Dimensions

### Privacy & Ownership: 10/10
No existing commercial system scores here. Your data never leaves your machine. No subscription required for core functionality. Plain text foundation means data lasts 100 years regardless of tool availability.

### Personalization Depth: 9/10 (at maturity)
No existing system learns your specific vocabulary, connection patterns, correction preferences, behavioral correlates, and knowledge evolution trajectory. This requires both the data layer (your vault) and the learning layer (fine-tuned cognitive model). At maturity, this is unprecedented.

### Memory Process Coverage: 9/10
No existing system implements: encoding, consolidation, reconstruction, forgetting curve, spaced repetition, association forming, schema building, interference detection, and contradiction detection as a unified system. Most implement none.

### Cost Efficiency: 9/10
Running at full capacity: embedding generation (local, free), wiki compilation (~$0.50/week at active use), search queries (~$0.005 each), cognitive layer routing (local, free). Total: ~$2-3/month with 70%+ local processing.

### Scalability: 8.5/10
SQLite handles millions of records. Markdown files have no practical ceiling. Embedding database grows linearly. Incremental processing means no full reprocesses at scale. Tested conceptually to 50,000 notes.

### Longevity: 10/10
Foundation is plain text markdown. Readable with any text editor in any year. SQLite is 40+ years old and will outlast every current AI company. The system survives the death of Obsidian, Anthropic, or any other dependency.

## What DX42 Brain Cannot Do Better

Being honest about where existing solutions win:

- **Ease of use:** Notion and Mem.ai are significantly easier to start using. DX42 Brain requires 6-12 months before it feels superior to simpler tools.
- **Collaboration:** No multi-user support designed. Notion wins here.
- **Mobile experience:** Obsidian mobile is imperfect. Dedicated mobile apps from commercial services win here.
- **Breadth of world knowledge:** Generic AI with web search knows more about the world. DX42 Brain knows more about YOU.
- **Setup time:** Commercial solutions work in 5 minutes. DX42 Brain takes weeks to configure and months to mature.

---

# 5. IS THIS UNIQUE?

## What Makes It Genuinely Novel

### 1. The Psychological Completeness

No existing personal knowledge system has designed explicitly around all five knowledge types AND all seven memory processes simultaneously. Most systems address declarative storage and basic retrieval. None address consolidation, schema evolution, or metacognitive tracking as first-class system concerns.

### 2. The Personalized Orchestrator Model

The idea of a small domain-specific model fine-tuned on one person's knowledge patterns acting as an orchestration layer between that person and general-purpose LLMs is not commercially available. This is the key differentiator. A 7B model that knows your vault perfectly beats GPT-4 for vault-specific tasks.

### 3. Plain Text + Intelligence Hybrid

Most intelligent knowledge systems require proprietary databases or formats. DX42 Brain achieves full intelligence on top of plain markdown files. The intelligence layer is separate from the storage layer. This means: if all AI disappears tomorrow, you still have your knowledge in a format that lasts forever.

### 4. Behavioral Correlation Layer

No system systematically correlates your mood, energy, sleep, music, and physical activity with your knowledge creation quality and learning velocity. The connector layer enabling this is architecturally novel in personal knowledge systems.

### 5. The Forgetting-as-Feature Design

Most systems try to show you everything equally. DX42 Brain deliberately implements forgetting as a feature: notes decay in retrieval priority without being deleted. This produces search results that reflect your current cognitive state, not your archive.

### 6. Self-Improving Without Explicit Training

The AI learning loop, correction capture, vocabulary learning, and nightly consolidation mean the system improves continuously from normal usage, without the user explicitly doing anything beyond using it honestly. The training data generates itself.

## What Is Not Novel

- RAG over markdown: well-established technique
- Local LLMs: growing ecosystem
- YAML frontmatter in Obsidian: common practice
- Spaced repetition: decades-old technique
- Wiki compilation: documented in Karpathy's LLM wiki approach

The novelty is in the **integration**: combining all of these with explicit psychological grounding and a personalized orchestration model into a single coherent system.

---

# 6. HUMAN PSYCHOLOGY: THE BLUEPRINT

## The Five Knowledge Types and System Mapping

### Declarative Knowledge (Knowing That)
Facts, definitions, concepts. "Python uses GIL for thread safety."
- **System store:** 01-Knowledge notes, 07-Wiki articles
- **Encoding:** YAML fields + note body
- **Retrieval:** Hybrid search + reconstruction layer
- **Forgetting:** Strength decay algorithm
- **Coverage:** Complete from day one

### Procedural Knowledge (Knowing How)
Skills, processes, methods. "How to debug a segfault."
- **System store:** Experiment notes, Decision notes, Registry notes (codebases)
- **Encoding:** Step-by-step sections in notes + git connector tracking actual code
- **Retrieval:** Procedural intent detection → returns steps not explanations
- **Forgetting:** Slower decay (skills persist longer than facts)
- **Coverage:** Partial → improves with better procedural templates

### Episodic Knowledge (Knowing When/Where)
Personal experiences, events, moments. "The day CRLF bug finally clicked."
- **System store:** Daily notes, Memory notes, Context fields, Activity logs
- **Encoding:** Unstructured daily capture + timestamped everything
- **Retrieval:** Behavioral queries + date-based search
- **Forgetting:** Emotional weight slows decay (high mood/energy = stronger encoding)
- **Coverage:** Good → improves with daily note consistency

### Conceptual Knowledge (Knowing Why)
Deep understanding, principles, patterns. "Why binary mode prevents CRLF translation."
- **System store:** Wiki articles, Connection notes, Context fields (the WHY layer)
- **Encoding:** connects_to human insight + wiki compilation synthesis
- **Retrieval:** Reconstruction layer → returns understanding not facts
- **Forgetting:** Slowest decay (conceptual understanding persists)
- **Coverage:** Best coverage in the system

### Metacognitive Knowledge (Knowing About Knowing)
Self-awareness of learning patterns. "I learn better after sleep."
- **System store:** Compilation logs, Weekly digests, Schema snapshots, Patterns file
- **Encoding:** Automatic via consolidation engine + behavioral tracking
- **Retrieval:** Future awareness layer + behavioral queries
- **Forgetting:** Never forgotten (system memory is infinite for this)
- **Coverage:** Unique to this system — no other personal knowledge system tracks metacognition

## The Seven Memory Processes

### 1. Encoding
**Human:** Brain extracts patterns, emotions, meaning from experience. Discards exact details, keeps essence.
**System:** Note creation with templates. YAML auto-fill. Embedding generation. The `context` field captures the emotional/personal layer that pure fact recording misses.
**Key insight:** You do not encode by copying. You encode by processing. The note that says "CRLF bug finally clicked because computers have no ambiguity" encodes better than a copy-pasted explanation.

### 2. Consolidation
**Human:** During sleep, brain replays experiences, strengthens important connections, discards weak ones, updates schemas.
**System:** Nightly consolidation engine. Runs at 3am. Strengthens co-accessed relationships, decays unused ones, detects schema shifts, generates consolidation summary. The vault changes while you sleep.

### 3. Retrieval / Reconstruction
**Human:** Memory is NOT retrieval from a filing cabinet. It is RECONSTRUCTION — rebuilt with current context every time. The memory of seekg() accessed in March is richer than January because it integrates everything learned since.
**System:** Reconstruction layer. Pulls from 7 sources per query: wiki, notes, schema evolution, association graph, context fields, git connector, forgetting curve score. Synthesizes richer answer than any single source.

### 4. Forgetting Curve
**Human:** Ebbinghaus: 70% forgotten in 24 hours without review. Emotional/important memories resist forgetting. Frequently accessed memories strengthen.
**System:** Strength score per note. Decays exponentially with time-since-access. Modified by status (evergreen decays slower), connects_to count (connected notes are important), context field presence (personal = important). Spaced repetition review schedule generated from strength.

### 5. Spaced Repetition
**Human:** Reviewing material at increasing intervals dramatically improves long-term retention. Testing effect: retrieval itself strengthens memory.
**System:** review_due field calculated from strength. Panel shows daily review queue. Reviewing a note increases its strength and extends the review interval. Emerges from the forgetting curve system with no separate infrastructure.

### 6. Association Forming (Hebbian Learning)
**Human:** "Neurons that fire together wire together." Co-occurrence builds automatic connections. You do not need to consciously decide to connect learning file IO to your frustration about the Windows bug — the association forms from co-experience.
**System:** Co-occurrence tracking in query history. Notes retrieved together get automatic relationship edges. After 10 co-occurrences: weak association added. After 50: strong permanent link. System learns YOUR connection patterns from actual usage.

### 7. Schema Building
**Human:** Schemas are living templates that update as understanding grows. Learning Rust ownership when you know C++ requires schema accommodation (not just assimilation) because the mental model is genuinely different.
**System:** schema_cluster field groups notes by concept. Schema evolution snapshots record how keywords, connections, and depth level change over time. Understanding depth levels: surface → familiar → working → deep → expert. Delta between snapshots IS the intellectual growth.

## Where Human Brains Fail and System Compensates

| Human Weakness | System Compensation |
|----------------|---------------------|
| Forgets without review | Forgetting curve + spaced repetition |
| Cannot see own patterns | Behavioral tracking + pattern detection |
| Misses cross-domain links | Association engine + graph traversal |
| Holds contradictions silently | Contradiction detector + resolution workflow |
| Limited working memory | Compiled wiki + semantic search |
| Loses old context | Versioned snapshots + timeline |
| Biased self-assessment | Benchmark scoring + objective metrics |
| Cannot process while asleep | Nightly consolidation engine |
| Slow at scale | Parallel processing + token efficiency |
| Generic language processing | Fine-tuned personal vocabulary |

## Where System Fails and Human Must Compensate

| System Weakness | Human Compensation Required |
|-----------------|----------------------------|
| Cannot have genuine insight | connects_to human only |
| Cannot feel emotional weight | context field human only |
| Cannot judge what matters | priority human only |
| Cannot be creative | synthesis human directs |
| Cannot judge truth from experience | verification human only |
| No body, no physical knowing | fitness connectors approximate only |
| Cannot dream (unexpected associations) | UltraThink approximates but cannot replicate |

---

# 7. THE SEVEN + ONE LAYERS ARCHITECTURE

## Overview

```
LAYER 0 : EXTERNAL WORLD (connectors/senses)
LAYER 1 : PHYSICAL (markdown + git)
LAYER 2 : METADATA (SQLite relational)
LAYER 3 : SEMANTIC (vector embeddings)
LAYER 4 : COMPILED (wiki + version control)
LAYER 5 : BEHAVIORAL (episodic + patterns)
LAYER 6 : INTELLIGENCE (cognitive algorithms)
LAYER 7 : COGNITIVE LAYER (personal LLM orchestrator)
+ EXTERNAL AI (Claude/GPT/Ollama: world knowledge)
```

## Layer 0: External World (Connectors)

The sensory layer. Data sources that the system is aware of but does not own.

**Principle:** Never store raw data. Extract signals only. Trigger on relevance, not continuously.

**Components:**
- Connector Registry (`Brain/Connectors/registry.json`)
- MCP servers per connector type
- Snapshot storage for disconnected connectors
- Relevance trigger keywords per connector

**Connector States:**
- `connected_live`: active, queries hit real-time
- `connected_cached`: active but using snapshot (configurable freshness)
- `disconnected`: no live access, only historical snapshot
- `degraded`: connected but slow, uses cache

## Layer 1: Physical Foundation

The immortal layer. Will outlast every other component.

**Components:**
- Markdown files (`.md`) — all notes
- YAML frontmatter — all metadata
- Folder structure (`00-Inbox` through `09-Archive`)
- `07-Wiki` as separate git repository
- `05-System/Brain/` as operational folder

**Why markdown is non-negotiable:**
- Readable with any text editor in any decade
- Diffable with standard tools
- Searchable with grep
- Versionable with git
- No vendor lock-in
- Zero file size overhead

## Layer 2: Metadata (SQLite)

The nervous system. Connects everything.

**Primary tables:**
```sql
notes              -- all YAML fields indexed
relationships      -- from_id, to_id, rel_type, strength
schema_snapshots   -- understanding evolution per domain
query_history      -- all queries with co-accessed notes
performance_log    -- all operation timings
api_cost_log       -- all LLM costs
benchmarks         -- weekly quality scores
```

**Relationship types:**
- `connects_to` — human defined cross-domain insight
- `same_topic` — auto: same topic field
- `co_retrieved` — appeared in same query (auto)
- `co_modified` — modified same day (auto)
- `compiled_from` — wiki article from note
- `git_connected` — codebase references concept
- `contradicts` — conflict detected
- `emotionally_linked` — same emotional context
- `evolved_from` — newer understanding of same concept

## Layer 3: Semantic (Embeddings)

The understanding layer. Enables semantic similarity beyond keyword matching.

**Technology:** `sqlite-vec` extension on SQLite. Local `nomic-embed-text` via Ollama (768 dimensions).

**What gets embedded:**
- `summary` field (primary signal)
- `keywords` array (secondary signal)
- `context` field (personal insight signal)
- Wiki article content
- Asset descriptions (from connectors)

**What does NOT get embedded:**
- Full note body (too expensive, summary suffices)
- Raw connector data (extract signals first)
- Daily note body (behavioral, not semantic)

## Layer 4: Compiled + Version Control

The long-term memory. The most reliable query source.

**Components:**
- `07-Wiki/` — all compiled articles
- Separate git repository for wiki
- `06-Meta/CompilationLogs/` — natural language change logs
- `wiki-log.db` — structured compilation history

**Git commit format:**
```
wiki-update: {lang} | {new} new | {updated} updated | {date}
```

**Compilation confidence score:**
```
confidence = (source_count * 0.4) + (recency_score * 0.3) + 
             (verification_status * 0.2) + (coverage_depth * 0.1)
```

## Layer 5: Behavioral

The episodic memory. Who you are, not just what you know.

**Components:**
- `03-Self/Journal/Daily/` — raw daily notes
- `03-Self/Journal/Weekly/` — auto-generated digests
- `Brain/Patterns/corrections.json` — AI output corrections
- `Brain/Patterns/preferences.json` — observed preferences
- `Brain/Patterns/patterns.json` — behavioral patterns
- `Brain/Patterns/vocabulary.json` — your personal terminology

## Layer 6: Intelligence (Cognitive Algorithms)

The processing layer. Makes the system feel alive.

**Seven algorithms:**
1. Consolidation Engine (nightly)
2. Association Engine (continuous)
3. Schema Tracker (on compilation)
4. Forgetting Curve (nightly)
5. Contradiction Detector (on note creation)
6. Reconstruction Layer (on query)
7. UltraThink Loop (weekly)
8. Future Awareness Layer (weekly)

Each defined as a SKILL.MD file in `Brain/Skills/`. Works with any AI CLI. Self-contained.

## Layer 7: Cognitive Layer (Personal LLM)

The orchestration layer. The thing that makes it yours.

**Model:** Fine-tuned 7-8B parameter model (Qwen2.5 7B recommended)
**Starting configuration:** RAG-augmented (day 1, no training required)
**Target configuration:** Fine-tuned on 2000+ interaction pairs (month 6+)

**Functions:**
- Query intent classification
- Retrieval strategy determination
- Context assembly (compact, pre-filtered)
- Personal patterns application
- Connector relevance matching
- Response style selection
- Answer quality evaluation
- Training data collection

---

# 8. THE COMPLETE YAML SCHEMA

## For Knowledge Notes (type: note)

```yaml
---
# IDENTITY
id: nt-20260503110642          # auto: prefix + timestamp
title: ""                       # auto: from filename
date: 2026-05-03                # auto: ISO 8601
time: "11:06"                   # auto: HH:mm
day: Sunday                     # auto: day name
template_version: "2.0"         # auto: tracks schema version
author: dx                      # auto: default, change if AI-generated

# CLASSIFICATION
type: note                      # controlled vocabulary (see below)
status: draft                   # controlled vocabulary (see below)
domain: code                    # top-level: code/study/self/health/finance...
lang: cpp                       # subject within domain: cpp/python/rust/stats...
topic: file-io                  # concept within subject: file-io/oop/probability...

# TREE POSITION
branch: "01-Knowledge/Code/Cpp" # auto: folder path (for external tools)
parent: "[[00 - Cpp]]"          # auto: nearest idx- note, same lang
schema_cluster: "cpp-file-io-cluster" # auto: assigned on first compilation

# SEMANTIC CONTENT
summary: ""                     # AI generates, human approves. ONE sentence.
context: ""                     # HUMAN ONLY. Raw internal thought. Never AI.
tags: []                        # max 4. Big picture themes. Human verifies.
keywords: []                    # AI extracts + human appends future-query terms

# PROVENANCE
sources: []                     # where knowledge came from (URLs, books, AI, self)
links: []                       # external URLs to return to

# CONNECTIONS
connects_to: []                 # HUMAN ONLY. Non-obvious cross-domain insights.

# LEARNING SIGNALS
difficulty:                     # 1-5. Mandatory before complete.
priority:                       # 1-3. Mandatory before complete.
strength: 0.7                   # auto: forgetting curve score (0.0-1.0)
access_count: 0                 # auto: lifetime access counter
last_accessed:                  # auto: date of last access
review_due:                     # auto: calculated from strength

# COMPILATION
compiled: false                 # auto: false until wiki compilation
compiled_date:                  # auto: date of last compilation
compiled_version: ""            # auto: cognitive layer version at compile time
wiki_article: ""                # auto: link to compiled wiki article
obsolete: false                 # manual: true = excluded from everything forever

# SYSTEM FLAGS
has_contradiction: false        # auto: contradiction detector
contradicts: []                 # auto: list of conflicting note IDs
---
```

## For Wiki Notes (type: wiki)

```yaml
---
id: wk-20260503110642
title: ""
compiled: 2026-05-03
type: wiki
status: compiled                # compiled / verified / stale
domain: code
lang: cpp
topic: file-io
branch: "07-Wiki/Code/Cpp"
parent: "[[07-Wiki/Code/Cpp/_index]]"
summary: ""
sources: []                     # lists all source note IDs
connects_to: []
verified: false
confidence: 0.82                # compilation confidence score
schema_cluster: "cpp-file-io-cluster"
strength: 0.8
access_count: 0
has_contradiction: false
contradicts: []
---
```

## For Daily Notes (type: daily)

```yaml
---
id: dly-20260503000000
title: "2026-05-03"
date: 2026-05-03
day: Sunday
type: daily
mood: 3                         # 1-5. Honest. Not aspirational.
energy: 4                       # 1-5. Physical + mental combined.
sleep: 7                        # hours slept
focus_domain: cpp               # what domain got attention today
breakthrough: false             # true on days something major clicked
---
```

## For Index Notes (type: index)

```yaml
---
id: idx-20260503110642
title: "00 - Cpp"
date: 2026-05-03
type: index
status: evergreen
domain: code
lang: cpp
branch: "01-Knowledge/Code/Cpp"
parent: "[[00 - Code]]"
summary: ""
tags: [index-2]                 # index-0 through index-4 for level
---
```

## Controlled Vocabularies

### type values
```
note / index / wiki / daily / rough / scrap / registry
resource / experiment / decision / connection / memory
roadmap / project / compilation-log / weekly-digest
```

### status values
```
For notes:    draft → review → complete → evergreen → archived
For wiki:     compiled → verified → stale
For rough:    draft → processed → abandoned
For scrap:    unprocessed → processed
For daily:    draft → complete (auto at midnight)
```

### domain values
```
code / study / self / health / finance / business
science / philosophy / history / language / design
law / psychology / mathematics / ai-ml / environment
```

---

# 9. NOTE TYPES & LIFECYCLE

## Knowledge Note Lifecycle

```
Created (draft)
    |
    | [write content, fill YAML]
    v
Review (review)
    |
    | [verify understanding, fill remaining fields]
    v
Complete (complete)         <- wiki compilation eligible
    |
    | [6+ months, still accurate]
    v
Evergreen (evergreen)       <- highest trust, slowest decay
    |
    | [explicitly outdated]
    v
Archived (archived)         <- auto-move to 09-Archive after 14 days
    |
    | [never hard deleted]
    v
Historical (in archive)     <- accessible in deep research only
```

## Rough Note Lifecycle

```
Created (draft) in 08-Scratch/Rough/
Name: Title-Rough-YYYYMMDD-XXXX
    |
    | [thinking, messy, unpolished]
    v
Human decision point (review in panel):
    |
    +-- Processed -> auto-archive after 14 days
    |                creates knowledge note
    +-- Abandoned -> auto-delete after 30 days
    +-- Keep (extend) -> new discard_after date
```

## Daily Note Lifecycle

```
Created on vault open (draft)
    |
    | [write 3+ sentences, fill mood/energy/sleep]
    v
Auto-complete at midnight (complete)
    |
    | [after 7 days: eligible for weekly digest]
    v
Weekly digest generated (Monday)
    |
    | [after 30 days: lower strength score]
    v
Historical (normal access continues, lower search rank)
```

## Wiki Note Lifecycle

```
Created by /wiki-compile (compiled)
    |
    | [human reviews article]
    v
Verified (verified)
    |
    | [source note modified]
    v
Stale (stale) <- wiki_update command handles
    |
    | [/wiki-update runs]
    v
Compiled again (compiled) -> cycle repeats
```

---

# 10. HOW TO TAKE NOTES IN THIS SYSTEM

## The Core Principle

> You are not writing for storage. You are writing for a future thinking partner who needs to understand not just WHAT you learned but HOW you learned it and WHY it matters to you specifically.

## The Interrogation Method (Your Current Process — Validated)

You already do this: you do not accept one-shot LLM answers. You interrogate deeply, find gaps, ask follow-up questions, build understanding through rounds of dialogue.

This is actually the correct approach. The note becomes the distillation of YOUR interrogation, not a copy of the first answer.

**What to add:** Record the key questions you asked. Not the answers — the questions. Questions reveal thinking. Answers reveal information. The thinking is what is irreplaceable.

```markdown
## Key Questions I Asked
- Why does seekg need two arguments when offset seems sufficient?
- What happens if I seekg past end of file specifically?
- How does Windows CRLF affect byte-level positioning?
- Does this behavior differ in C++ 17 vs C++ 20?
```

These questions are the cognitive fingerprint of your understanding. No other source has them.

## The Note Structure for Learning

```markdown
# Domain-Topic (e.g., Cpp-BinaryFileIO)

## Why I Investigated This
One sentence. The actual reason. Not "to learn about X" but
"was getting wrong file sizes on Windows builds, 
 needed to understand binary mode properly."

## What Confused Me
What was NOT obvious. Where you got stuck.
The confusion is as valuable as the resolution.

---

## Core Concept
> Blockquote: the cleanest single-sentence definition.
> Written for an LLM to read and decide if this note is relevant.

---

## Key Definitions
> **term**: definition
> **term**: definition

---

## How It Works
### Subsection per mechanism
Dense. Specific. Your words (not copied).

---

## My Example
Your own example. Not the textbook one.
Even if it is imperfect. Especially if it is imperfect.

---

## Gotchas
> [!WARNING]
> The thing that will bite you.

---

## Key Questions I Asked
- bullet list of actual questions

---

## See Also
- [[related note]]
- [[parent index]]
```

## What the Context Field Actually Is

The `context` field is NOT a summary. It is your internal monologue while learning.

**Bad context (generic, useless):**
```yaml
context: "interesting concept about file handling"
```

**Good context (raw, personal, valuable):**
```yaml
context: "File handling clicked today. Everything is bytes.
          No interpretation. Computer does exactly what you say.
          No ambiguity. This is why I prefer systems programming.
          Humans add ambiguity. Machines do not. Same thought I had
          with Rust ownership — language as enforcer of precision."
```

The second version:
- Reveals your worldview
- Shows a cross-domain connection (Rust)
- Captures the emotional moment of clarity
- Is irreproducible by anyone else
- Is the highest-value training data in the system

**Write it while the thought is happening.** Polishing destroys the signal. "File handling is logical" is worth more than a perfectly formatted paragraph saying the same thing abstractly.

## Daily Note Guidelines

Minimum: 3 sentences. No structure required. Write what is actually true.

```
2026-05-03

Spent today redesigning the vault architecture. Kept second-guessing
whether connects_to should be structured or free text. Decided to keep
it simple — free text first, structure when I actually need the query.
```

That is enough. The mood/energy/sleep YAML fields plus these three sentences are richer training data than a filled-out 20-section template you abandon after a week.

## What Never Goes In Notes

- Copy-pasted LLM output without interrogation
- Notes written for appearance not understanding
- "Interesting" as a context field value
- Generic tag choices ("learning", "important")
- Empty connects_to fields filled with obvious links

---

# 11. THE WIKI PIPELINE

## Architecture

```
01-Knowledge notes (complete/evergreen)
            |
            | /wiki-compile [lang]
            v
STEP 1: Cognitive layer reads summaries only
        "Which of these 40 notes are relevant to
         compiling/updating the binary-file-io article?"
        Returns: 8 most relevant note IDs
        Cost: tiny (summaries only, not full notes)
            |
            v
STEP 2: Full content of 8 selected notes sent to LLM
        "Compile these into an encyclopedic wiki article.
         Use context fields to understand personal insights.
         Cross-link to related wiki articles.
         Encyclopedic tone. No first person.
         Dense. Specific. Complete."
        Cost: 8 notes * avg 400 tokens = ~3200 tokens input
            |
            v
STEP 3: Wiki article created/updated in 07-Wiki/
        compiled:true set on 8 source notes
        compiled_date: today
        wiki_article: "[[wiki-Cpp-BinaryFileIO]]"
            |
            v
STEP 4: Compilation log generated
        Natural language observation of what changed.
        AI observes patterns in note quality, new connections,
        gaps visible, behavior observed.
        Saved: 06-Meta/CompilationLogs/log-{date}-{lang}.md
            |
            v
STEP 5: Git commit to wiki repo
        "wiki-update: cpp | 3 new | 2 updated | 2026-05-03"
        Full diff available forever.
        Per-article rollback available.
```

## Wiki Quality Rules (in CLAUDE.md)

```markdown
# CLAUDE.md — Wiki Agent Instructions

## Tone
Encyclopedic. No first person. No "I". No "you".
Dense. Specific. Assumes technical reader.
Like cppreference.com, not a tutorial.

## Structure
H1: Title
H2: What It Is (one paragraph)
H2: How It Works (mechanisms, not examples)
H2: Key Functions/Concepts (the reference section)
H2: Platform/Context Differences (where applicable)
H2: Common Failure Modes (the gotchas)
H2: See Also (cross-links to related articles)

## Context Field Usage
CRITICAL: Read context fields from source notes.
The author's personal insights reveal conceptual connections
that facts alone cannot convey. Incorporate where they
add genuine understanding beyond the factual content.

## Cross-Linking Rule
Any concept mentioned that has a wiki article must be
wikilinked. Index articles must be updated with new entries.
Cross-domain connections from connects_to fields must be
reflected in See Also sections.

## What NOT to Include
Personal pronouns. First-person observations.
Source note confusion or uncertainty.
Timestamps. Author names.
"Based on the notes" framing.
```

## When Wiki Gets Stale

A wiki article becomes `status: stale` when:
- Any source knowledge note is modified after compilation
- A source note's status changes (archived, obsolete)
- A new `connects_to` link is added to a source note pointing elsewhere
- The forgetting curve shows source notes gaining significantly new connections

`/wiki-status` detects all of these automatically.

## The Compilation Log: The Vault Observing Itself

Each compilation generates a natural language log. This is not a diff list. It is the system observing its own growth.

```markdown
# Compilation Log — Cpp — May 03 2026

## What Changed
Three new notes compiled this week. Binary file IO understanding 
is now at "deep" level with 11 source notes. The persistent confusion 
about CRLF documented across 4 notes has been synthesized into a clear 
cross-platform mechanism explanation.

## Patterns Observed
Your context fields have become significantly richer over the past month. 
Early cpp notes had empty context fields. Recent notes contain 2-3 sentence 
personal insights with cross-domain connections. This correlates with a 
20% improvement in wiki article quality (based on source richness score).

## New Connections Formed
Your connects_to field linking Cpp-BinaryFileIO to Rust-Ownership has been 
reflected in both wiki articles. The shared "language-as-hardware-abstraction" 
theme is now surfaced in both articles' See Also sections.

## Knowledge Gaps Detected
Cpp concurrency: 1 stub note only. Templates: 2 notes but no index coverage.
These domains are referenced in 3 other notes but have insufficient source material
for compilation.

## Behavior Observed
Your most recent 5 notes are 30% shorter than notes from January 2026.
Summaries are more precise. Keyword counts are higher. This suggests
your mental models are consolidating — you are writing less because you
understand more completely.
```

---

# 12. COGNITIVE ALGORITHMS

## Algorithm 1: Nightly Consolidation Engine

**Analogy:** Sleep. The brain processes the day's learning during sleep without conscious effort.

**Trigger:** 3am nightly, or on vault close.

**Process:**

```python
def nightly_consolidation():
    
    # Step 1: Find today's activity
    modified_notes = get_notes_modified_today()
    queries_run = get_query_history(today)
    commits_made = get_git_activity(today)
    
    # Step 2: Strengthen co-accessed relationships
    for query in queries_run:
        notes_together = query.notes_accessed
        for pair in combinations(notes_together, 2):
            increment_relationship_strength(pair, delta=0.05)
    
    # Step 3: Decay unused relationships
    all_relationships = get_all_relationships()
    for rel in all_relationships:
        days_since = (today - rel.last_accessed).days
        decay_factor = exp(-days_since / rel.decay_constant)
        rel.strength = max(0.05, rel.strength * decay_factor)
    
    # Step 4: Detect schema shifts
    for domain in active_domains:
        current_keywords = get_domain_keywords(domain, recent=30)
        previous_keywords = get_domain_keywords(domain, recent=60)
        if significant_change(current_keywords, previous_keywords):
            create_schema_snapshot(domain)
    
    # Step 5: Update forgetting curve scores
    for note in all_notes:
        note.strength = calculate_strength(note)
        note.review_due = calculate_review_date(note.strength)
    
    # Step 6: Generate summary
    log_to_activity_log(consolidation_summary)
```

## Algorithm 2: Association Engine

**Analogy:** Hebbian learning. Neurons that fire together wire together.

**Trigger:** Continuous. Every query updates co-occurrence data.

**Key behavior:** The system learns YOUR connection patterns from actual usage. If you consistently retrieve Cpp-BinaryFileIO when thinking about Rust-Ownership, the system creates this association automatically — even if you never explicitly wrote `connects_to`.

**Threshold escalation:**
- 5 co-retrievals → log pattern
- 10 co-retrievals → create `co_retrieved` relationship (strength: 0.3)
- 25 co-retrievals → strengthen to 0.5
- 50 co-retrievals → strengthen to 0.7, flag as strong automatic association

## Algorithm 3: Schema Tracker

**Analogy:** Schema building and accommodation in Piaget's developmental model.

**Trigger:** Every wiki compilation, every 30 days per active domain.

**Schema snapshot contents:**
```json
{
  "domain": "code",
  "lang": "cpp", 
  "topic": "file-io",
  "snapshot_date": "2026-05-03",
  "note_count": 11,
  "keywords_distribution": {"ifstream": 8, "seekg": 6, "CRLF": 5, "binary": 7},
  "understanding_depth": "deep",
  "connects_out": 4,
  "avg_difficulty": 3.2,
  "unique_concepts_this_period": ["hardware abstraction", "platform differences"],
  "dropped_concepts": ["basic file opening"],
  "delta_summary": "Understanding shifted from basic operations to cross-platform mechanisms and hardware-level abstraction"
}
```

**Reading schema history:**
```
January 2026: surface (2 notes)
  keywords: ifstream, fstream, read, write
  
March 2026: familiar (6 notes)  
  keywords: ifstream, seekg, binary, CRLF, offset

May 2026: deep (11 notes)
  keywords: ifstream, seekg, binary, CRLF, streambuf, abstraction, hardware
  connects_to: rust/ownership, linux/filesystem
```

The delta between these snapshots is your intellectual growth. Measurable. Visible. Historical.

## Algorithm 4: Forgetting Curve

**Analogy:** Ebbinghaus forgetting curve. Memory trace strength decays without reinforcement.

**Formula:**
```
strength_t = strength_0 * e^(-t / τ)

where:
  t = days since last access
  τ = decay constant (varies by note properties)

τ base values:
  status:evergreen → 365 days
  status:complete  → 90 days
  status:review    → 30 days
  status:draft     → 14 days

τ modifiers (additive):
  connects_to count > 5  → +50
  context field filled    → +30
  wiki_article exists     → +20
  access_count > 20       → +40
  difficulty > 3          → +20 (complex knowledge persists)
```

**Review schedule from strength:**
```
strength 1.0 → review due in 30 days
strength 0.7 → review due in 14 days
strength 0.5 → review due in 7 days
strength 0.3 → review due in 3 days
strength 0.1 → review due tomorrow
```

**Deep research exception:** Notes with `strength < 0.1` are excluded from default search but included when user explicitly requests deep research mode.

## Algorithm 5: Contradiction Detector

**Analogy:** Cognitive dissonance. Human brains flag conflicting beliefs (though often suppress rather than resolve).

**Trigger:** On new note creation when status changes to `complete`.

**Process:**
1. Embed new note summary + keywords
2. Find top 10 semantically similar notes (similarity > 0.75)
3. For each similar note: LLM check for contradiction
4. If contradiction found: flag both notes, notify panel

**LLM contradiction check prompt:**
```
Note A summary: {summary_a}
Note B summary: {summary_b}

These two notes cover similar territory.
Do they contain contradictory claims?
Answer: YES/NO
If YES, describe the specific contradiction in one sentence.
```

**Resolution options:**
- Update old note (understanding evolved)
- Add context (both true in different contexts)
- Mark one as superseded
- False positive: dismiss

## Algorithm 6: Reconstruction Layer

**Analogy:** Memory reconstruction. Every retrieval rebuilds the memory with current context, not just retrieves a stored file.

**Triggered by:** Every AI query to the system.

**Seven-source assembly:**
```python
def reconstruct(query):
    # Source 1: Primary wiki article (if exists)
    wiki = search_wiki(query, limit=1)
    
    # Source 2: Supporting knowledge notes
    notes = search_notes(query, limit=3, min_strength=0.4)
    
    # Source 3: Schema evolution context
    schema = get_schema_evolution(detected_domain, detected_lang)
    
    # Source 4: Association graph neighbors
    if notes:
        neighbors = get_strong_neighbors(notes[0].id, min_strength=0.5)
    
    # Source 5: Personal context fields
    contexts = [n.context for n in notes if n.context]
    
    # Source 6: Connector data (if triggered)
    connector_data = query_relevant_connectors(query)
    
    # Source 7: Quality signals
    quality = {
        "strength": notes[0].strength if notes else None,
        "contradictions": check_contradictions(notes),
        "schema_depth": schema.understanding_depth if schema else None
    }
    
    return assemble_context(wiki, notes, schema, neighbors, 
                           contexts, connector_data, quality)
```

## Algorithm 7: UltraThink Loop

**Analogy:** REM sleep. The deepest processing state. Finds unexpected connections. Reshapes the big picture.

**Trigger:** Weekly, overnight. Or manual `/ultrathink`.

**Process:**
1. Load entire relationship graph
2. Find weak clusters (≤2 connections per note)
3. Find strong hubs (≥10 connections)
4. Find isolated notes (0 connections)
5. Find contradiction chains
6. Find missing bridges (two strong clusters, no connection between them)
7. LLM analyzes: "What patterns exist? What is missing? What should connect?"
8. Generate `06-Meta/UltraThink-{date}.md` with findings
9. Suggest specific actions (never execute without human approval)
10. Update learning forecast

**Sample UltraThink output:**
```markdown
# UltraThink Report — 2026-05-03

## High-Value Unconnected Clusters
Your cpp/memory and rust/ownership clusters (8 and 6 notes respectively)
share 4 common keywords but have 0 cross-connections. Both address the
same underlying concept: language-level management of hardware state.
A connection note on "language-hardware abstraction" would bridge
your two strongest knowledge clusters.

## Isolated Notes (no connections)
14 notes in 01-Knowledge have zero connections to other notes.
Of these, 5 are in domains where you have other connected notes.
Likely candidates for connects_to additions.

## Missing Bridge: Stats ↔ ML Evaluation
Your stats/hypothesis-testing cluster (5 notes) and your ai-ml/model-evaluation 
cluster (4 notes) cover identical mathematical concepts (false positive, 
Type I error, precision/recall) in different vocabulary. This bridge does not 
exist in your vault despite being one of the most valuable cross-domain insights 
in your knowledge base.

## Behavior Pattern Detected
You create knowledge notes in bursts of 3-5 over 2-3 days, then nothing for
1-2 weeks. Your highest quality notes (by keyword density and context richness)
are written on days 2-3 of a burst, not day 1. Consider: your day-1 notes
may be better treated as rough notes, with proper knowledge notes written
after 24 hours of initial processing.

## Recommended Actions (ALL require your approval)
1. Create [[Cpp-Rust-Hardware-Abstraction]] connection note
2. Add connects_to links in 3 isolated cpp notes to Cpp-Index
3. Review 5 stats notes for possible adds to connects_to pointing at ml-eval
4. Shift 4 recent day-1 notes to status:review for day-2 rewriting
```

---

# 13. THE COGNITIVE LAYER: PERSONAL LLM

## Why a Dedicated Model

A generic LLM routing queries against a personal knowledge base produces generic answers. The routing, context assembly, vocabulary application, and pre-processing all require knowledge that a generic model does not have:

- Where in your vault to look first
- What your terminology means
- How you typically connect concepts
- What your current learning velocity is
- Which connectors are relevant to this query
- What response style you prefer in this context
- What mistakes AI made last time on similar queries

This is domain knowledge about a domain of size 1: you. A small model fine-tuned on this domain outperforms any large model without this context.

## Architecture

```
User Query
    |
    v
[Cognitive Layer: 7-8B local model]
    |
    +-- Intent classification
    +-- Retrieval strategy selection
    +-- Connector relevance check
    +-- Context assembly (summary-first two-pass)
    +-- Personal vocabulary application
    +-- Response style selection
    |
    v
Assembled context package (JSON)
    |
    v
[External AI: Claude/GPT/Ollama]
    |
    v
Raw response
    |
    v
[Cognitive Layer: post-processing]
    |
    +-- Ground truth verification against vault
    +-- Contradiction flag check
    +-- Training data logging
    +-- Co-occurrence update
    +-- Access count increment
    |
    v
Final response with citations
```

## Recommended Model Progression

### Phase 1 (Day 1, Month 0-6): RAG-Augmented
```
Base model: Qwen2.5 7B via Ollama
No fine-tuning required
System prompt includes:
  - full vault structure (from config.json)
  - recent patterns (from patterns.json)
  - current vocabulary (from vocabulary.json)
  - recent corrections (from corrections.json)
Effective immediately. Imperfect. Improves with pattern files.
```

### Phase 2 (Month 6-9): First Fine-Tune
```
Training data: 2000+ interaction pairs collected from normal use
Base: Qwen2.5 7B
Method: LoRA fine-tuning (efficient, reversible)
Hardware: Consumer GPU (RTX 3090 or better) or Google Colab
Time: 4-8 hours training
Result: Model that knows your vault vocabulary and routing patterns
Evaluation: compare vs RAG-augmented on holdout queries
```

### Phase 3 (Month 12+): Domain Fine-Tune
```
Training data: 5000+ pairs including corrections, style preferences
Method: Full fine-tune on domain-specific data
Result: Model indistinguishable from your own voice in vault context
        Answers sound like you wrote them
        Routing is nearly perfect
        Personal insights surfaced correctly
```

## The AI Learning Loop

```
Interaction occurs
    |
    v
AI generates: summary, keywords, suggestion
    |
    | Human edits output
    v
Correction captured:
{
  "operation": "summary_generation",
  "domain": "code", "lang": "cpp",
  "ai_output": "...",
  "human_correction": "...",
  "pattern": "AI was too verbose, be concise"
}
    |
    v
corrections.json updated
    |
    v
Next operation: AI reads corrections.json first
"Remember: for cpp notes, be concise not comprehensive"
    |
    v
Quarterly fine-tune: corrections become training data
    |
    v
Model permanently learns the correction
```

## Response Styles

### YOUR_LANGUAGE
Uses your exact terminology. References your specific notes. Casual tone matching your writing. "Like you wrote in CppNotes8..." Best for: reviewing your own knowledge, casual querying.

### SIMPLER_LANGUAGE  
Explains from scratch. No assumed knowledge. Good analogies. Best for: reviewing forgotten material, teaching mode.

### PROFESSIONAL_LANGUAGE
Formal. Precise. Citable. No personal references. Best for: generating content for external audiences, work contexts.

### AUTO_DETECT (default)
Cognitive layer reads query tone. Matches response style to intent. "I forgot how this works" → SIMPLER. "Explain for my report" → PROFESSIONAL. Default casual query → YOUR_LANGUAGE.

---

# 14. CONNECTORS: THE SENSORY LAYER

## The Core Principle

Connectors are senses, not databases. They provide context when relevant. They do not stream data continuously.

**Triggering model:** When a query arrives, the cognitive layer checks `relevance_triggers` for each active connector. If relevance score > 0.7, the connector is queried. Cache preferred over live calls.

**Memory model:** Snapshot on disconnect. The memory of a connected source persists even after disconnection, decaying in freshness score over time. Like remembering a place you visited even after you left.

## Connector States

```
connected_live    → active, real-time queries available
connected_cached  → active with snapshot (configurable freshness)
disconnected      → no live access, snapshot only (decaying)
historical_only   → snapshot too old for default queries,
                    available in deep research mode only
```

## Standard Connector Protocol (MCP)

All connectors implement this interface:

```python
class VaultConnector:
    def connect(self) -> ConnectionStatus
    def snapshot(self) -> SnapshotResult      # minimal signal extraction
    def query(self, params: QueryParams) -> ConnectorResult
    def disconnect(self) -> FinalSnapshot
    def status(self) -> ConnectorStatus
```

**Standard output format:**
```json
{
  "connector_id": "spotify-dx42",
  "query": "focus music for cpp",
  "timestamp": "2026-05-03T11:06:00",
  "data_freshness": "2 hours",
  "source": "cache",
  "results": [...],
  "confidence": 0.87,
  "metadata": {
    "records_searched": 10000,
    "records_returned": 20,
    "cost": "0 (cached)"
  }
}
```

## Connector Catalog

### GitHub / Git Codebases

**Data extracted (never raw code):**
- Commit messages and frequency patterns
- Files changed per commit (concept detection)
- Language distribution
- Activity patterns (when you code, what you work on)
- PR/issue descriptions

**Snapshot cadence:** Every commit triggers micro-update. Full snapshot weekly.

**Vault connections:**
- Commit touching "seekg" → strengthen link to Cpp-BinaryFileIO
- Bug fix commit → connects to experiment notes
- New feature commit → identifies knowledge gap if no vault note exists

**Gap detection:** When code uses a concept with no corresponding vault note, creates inbox note automatically.

### Spotify / Music

**Data extracted:**
- Track metadata (title, artist, BPM, energy, valence, mood tags)
- Listening history (when, how many plays)
- Playlist names and track lists
- Top items by period

**Snapshot cadence:** Daily snapshot (library rarely changes significantly intraday).

**Vault connections:**
- High-focus days (energy > 4 in daily notes) cross-referenced with listening history
- Creates behavioral pattern: "you listen to 120-135 BPM during deep cpp work"
- Responsive to: "what should I listen to while studying X"

### Browser History

**Data extracted:**
- Search queries (categorized, not raw)
- Domains visited by category
- Time spent per category
- Recurrence patterns

**Privacy:** Local export only. Raw queries categorized and deleted after processing. Never cloud.

**Vault connections:**
- Repeated searches on topic with no vault note → inbox gap note
- Current focus detection: "you searched async-IO 8 times this week, vault has no note"
- Research pattern: how you look things up before writing notes

### Banking / Financial

**Data extracted:**
- Category totals (not individual transactions)
- Subscription detection (recurring patterns)
- Monthly spending trends
- Savings rate approximation

**Privacy:** Local processing only. Never leaves machine. Never in git. Never backed up to cloud.

**Vault connections:**
- Tool investment tracking ("you bought 3 programming books last month")
- Subscription audit (cross-reference with screen time: paying for unused tools)
- Financial stress correlation with mood/energy scores

### YouTube Studio Analytics

**Data extracted:**
- Video performance metrics (views, watch time, retention)
- Retention curve data (where viewers drop off)
- Traffic sources and CTR
- Top performing topics

**Vault connections:**
- GeoVideo project notes in 02-Active
- Correlates with daily note energy on creation days
- Identifies content topics that perform vs ones that don't
- Cross-references with vault knowledge for content suggestions

### Fitness Trackers

**Data extracted:**
- Steps, active minutes
- Sleep duration + quality score
- Resting heart rate + HRV (stress proxy)
- Workout logs

**Vault connections:**
- HRV correlation with note quality (high HRV = better notes)
- Sleep quality correlation with learning velocity
- Most powerful behavioral connector for cognitive performance prediction

### Communication Apps (Metadata Only)

**Data extracted (NEVER content):**
- Messaging frequency per day
- Active hours
- Response time patterns
- Group activity (not content)

**Vault connections:**
- Social energy correlation with productivity/mood
- Identifies social obligations impacting focus
- Detects communication patterns affecting sleep

## Managing Connector Complexity

**Maximum active connectors:** 5 (quality over quantity)

**Priority ranking suggestion:**
1. GitHub (highest knowledge value, lowest privacy risk)
2. Browser history (current focus detection)
3. Fitness tracker (cognitive performance correlation)
4. Music (mood and productivity matching)
5. YT Analytics (if content creator)

**Cache freshness rules:**
```
Music library:    24 hours (rarely changes)
Git commits:      1 hour (changes frequently)
Browser history:  Daily export (manual)
Financial:        Monthly export (manual)
Fitness:          6 hours (daily sync)
YT analytics:     24 hours (daily data)
```

---

# 15. THE COMPLETE COMMAND SET

## Vault Commands

```bash
/vault-scan [full|incremental|health]
# full: complete vault rescan, updates vault.db
# incremental: only files modified since last scan
# health: report only, no DB update

/vault-refresh
# heartbeat command, lightweight
# updates colors, highlights keywords on complete/evergreen
# checks lifecycle rules, flags overdue archives
# run on every vault open or hourly

/vault-export
# exports vault.db to timestamped CSV

/vault-stats
# returns all statistics in structured format

/vault-conflicts
# finds: duplicate IDs, broken parent links
#        wrong branch values, deleted sources
```

## Note Commands

```bash
/note-create --domain code --lang cpp --topic file-io
# guided creation, places in correct folder, applies template

/note-fill [filepath|current]
# SINGLE PASS: generates summary + keywords + tag suggestions
# never overwrites existing fields
# returns for human approval before applying

/note-fill --batch [folder]
# runs note-fill on all notes in folder where summary is empty

/note-summary [filepath|current]
# generates summary field only, shows for approval

/note-keywords [filepath|current]
# extracts keywords, returns list for human approval + appending

/note-tags [filepath|current]
# suggests max 4 tags with reasoning, returns for approval

/note-tree [filepath|current]
# generates heading tree index (script, free, instant)

/note-tree --ai [filepath|current]
# generates heading tree WITH AI descriptions per heading
# use on notes > 800 words only

/note-highlight [filepath|current]
# highlights keywords in note body (bold or color per settings)

/note-highlight --batch [folder]
# highlights all complete/evergreen notes in folder

/note-health [filepath|current]
# returns health score 0-100, shows blocking fields

/note-derive [inbox-filepath] --target [index]
# creates knowledge note from inbox note
# places in target index folder
# auto-fills source link from inbox note

/note-split [filepath]
# AI suggests natural split points at H2 boundaries
# shows proposed structure, human confirms, script executes
```

## Wiki Commands

```bash
/wiki-status
# full health check: stale count, pending count, verified count
# source-archived flags, unverified articles

/wiki-compile [lang|all]
# compiles new complete/evergreen notes
# creates/updates wiki articles
# sets compiled:true on processed notes
# generates compilation log
# git commits wiki repo

/wiki-update [lang|all]
# recompiles stale articles ONLY
# does not touch clean compiled articles
# handles source-archived notes gracefully

/wiki-query [question]
# natural language query against wiki only
# returns answer with [WIKI] citations
# states explicitly if answer not in wiki
# never uses external training data

/wiki-verify [article-path|all]
# opens article for human review
# sets verified:true after confirmation
# tracks verification date

/wiki-diff [article-path]
# shows diff of last two compilations
# side-by-side comparison

/wiki-rollback [article-path]
# restores previous version via git
# per-article, not all-or-nothing
# shows versions available before executing

/wiki-gaps
# finds frequently referenced notes that don't exist yet
# your knowledge creation queue

/wiki-log [lang] [date-range]
# returns compilation history with statistics
```

## Cognitive Commands

```bash
/consolidate [now|schedule]
# now: runs nightly consolidation immediately
# schedule: sets/shows scheduled time

/ultrathink
# runs full UltraThink loop (30-60 min)
# generates report in 06-Meta/
# suggestions only, no auto-execution

/schema-snapshot [domain]
# forces schema snapshot for specified domain
# saves to vault.db schema_snapshots table

/schema-history [domain]
# shows timeline of understanding evolution
# delta between snapshots visible

/association-map [note]
# shows all relationships for specified note
# strength-weighted visualization
# grouped by relationship type

/contradiction-scan
# full vault scan for contradictions
# finds ALL semantic conflicts, not just new ones

/forgetting-report
# shows notes due for review
# organized by urgency and domain

/future-forecast
# generates/updates learning forecast
# saved to 06-Meta/Learning-Forecast.md
```

## Search Commands

```bash
/search [query]
# hybrid: keyword + semantic + strength-weighted
# returns [WIKI] [NOTE] [DAILY] labeled results

/search --wiki-only [query]
# wiki articles only
# best for reference intent queries

/search --notes-only [query]
# knowledge notes only
# best for personal context queries

/search --filter domain:code lang:cpp status:complete [query]
# filtered search with YAML constraints
# multiple filters combinable

/search --semantic [query]
# pure vector similarity search
# no keyword matching
# best for concept queries without known terminology

/search --style [your|simple|professional]
# overrides auto-detected response style

/search --history
# shows last 20 queries with quality scores
# highlights unanswered queries (knowledge gaps)

/dx42-search [query]
# hybrid vault + web search
# intent detection routes to appropriate sources
# [WIKI] [NOTE] [WEB] citations in answer

/dx42-search --vault [query]
# vault only mode

/dx42-search --web [query]
# web only mode (ignores vault)

/dx42-search --hybrid [query]
# explicit hybrid, both sources regardless of intent
```

## Daily / Behavioral Commands

```bash
/daily-new
# creates today's daily note with template

/daily-review --week
# reads last 7 daily notes
# generates weekly digest note
# saves to 03-Self/Journal/Weekly/

/daily-review --month
# deeper analysis, 30 days
# behavioral correlations with learning velocity

/weekly-digest [generate|view]
# generate: force digest generation now
# view: open most recent digest
```

## Connector Commands

```bash
/connector-status
# shows all connectors and their states

/connector-connect [connector-id]
# establishes live connection

/connector-snapshot [connector-id]
# forces full snapshot update

/connector-disconnect [connector-id]
# saves final snapshot, marks disconnected

/git-connect [repo-path]
# connects a git repo as codebase connector

/git-snapshot [repo-id]
# forces full concept extraction and snapshot

/registry-create [filepath]
# creates registry note for external asset
# AI generates description from file content

/registry-find [query]
# searches registry notes by description
```

## Benchmark Commands

```bash
/benchmark-run [weekly|full]
# runs benchmark suite
# weekly: standard 7-dimension check
# full: includes scalability and personal accuracy tests

/benchmark-report [week]
# shows scorecard for specified week

/benchmark-compare [week1] [week2]
# side-by-side comparison of two weeks

/cost-report [period]
# API cost breakdown by operation and provider

/performance-report [operation]
# timing percentiles for specified operation
```

## Training Commands

```bash
/training-collect
# exports interaction pairs for fine-tuning
# shows: count, quality distribution, coverage

/training-evaluate
# tests current cognitive layer on holdout queries
# returns quality scores

/training-run
# triggers fine-tuning process (GPU required)
# shows estimated time and cost

/training-compare
# before vs after fine-tuning quality comparison
```

---

# 16. PANEL FEATURES

## Always Visible

| Button | Function |
|--------|----------|
| `[+ Daily]` | Create today's daily note. Disabled if exists. |
| `[+ Note]` | Guided creation: domain → lang → topic → create |
| `[+ Rough]` | Instant rough note. Optional title prompt. |
| `[+ Scrap]` | Instant scrap note. Optional title prompt. |
| `[Refresh]` | Heartbeat. Updates colors, highlights, lifecycle rules. |
| `[Stats]` | Toggle stats section. |

## Stats Display (Always)

```
Total notes         : 147
Total wiki articles : 52
Total daily notes   : 34
Total rough/scrap   : 12
Drafts              : 12
Pending review      : 5
Inbox unprocessed   : 3
Review due today    : 4
Contradictions      : 1
Wiki stale          : 3
Wiki pending        : 5
```

## Inbox Section

| Button | Appears When | Function |
|--------|-------------|----------|
| `[Scan Inbox]` | Always | Runs inbox-scan, updates colors |
| `[Triage]` | 3+ unprocessed notes | One-at-a-time workflow with keyboard shortcuts |
| `[Archive Overdue]` | Processed notes > threshold age | Shows list, confirms before archiving |
| `[Derive Note]` | Inbox note selected | Creates knowledge note from selected inbox note |
| `[Smart Route]` | Inbox note selected | AI suggests which index note belongs in |

## Notes Section

| Button | Appears When | Function |
|--------|-------------|----------|
| `[Fill YAML]` | Empty mandatory fields exist | Single-pass AI fill, shows preview before applying |
| `[Generate Summary]` | Summary empty | AI generates, shows for approval |
| `[Generate Keywords]` | Keywords < 5 | AI extracts, returns for approval + manual appending |
| `[Suggest Tags]` | Always | AI suggests with reasoning, checkboxes for selection |
| `[Tree Only]` | 4+ headings AND 600+ words | Script tree generation, free, instant |
| `[Tree + AI]` | 4+ headings AND 800+ words | AI tree with descriptions, costs tokens |
| `[Highlight Keywords]` | Keywords filled AND status complete/evergreen | Toggle keyword highlighting |
| `[Health Score]` | Always | Shows 0-100, expands to show blocking fields |
| `[Mark Complete]` | All mandatory fields filled | Sets status:complete |
| `[Mark Evergreen]` | Complete AND 6+ months old | Sets status:evergreen |
| `[Split Note]` | 800+ words | AI suggests splits, human confirms |
| `[Context Nudge]` | Context empty AND marking complete | Optional prompt: "Add your internal thought?" |
| `[Note Navigator]` | Always | Shows parent ↑, children ↓, connections ↔ |

## Wiki Section

| Button | Appears When | Function |
|--------|-------------|----------|
| `[Wiki Status]` | Always | Full health report |
| `[Wiki Compile]` | Pending > 0 | Compile new notes (badge shows count) |
| `[Wiki Update]` | Stale > 0 | Recompile stale only (badge shows count) |
| `[Wiki Query]` | Always | Natural language input, vault-only answer |
| `[View Log]` | After compile/update | Opens latest compilation log |
| `[Wiki Diff]` | Current note is wiki | Shows last two compilations side-by-side |
| `[Rollback]` | Current note is wiki AND git history exists | Per-article version restore |
| `[Verify Article]` | Current wiki article unverified | Sets verified:true |
| `[Knowledge Gaps]` | Always | Frequently referenced but missing notes |
| `[Compilation Confidence]` | Current note is wiki | Shows confidence score breakdown |

## Cognitive Section

| Button | Appears When | Function |
|--------|-------------|----------|
| `[Consolidate Now]` | Always | Runs consolidation immediately |
| `[UltraThink]` | Always | Initiates overnight analysis |
| `[Schema History]` | Current note has schema_cluster | Timeline of concept evolution |
| `[Association Map]` | Always | Graph of current note's relationships |
| `[Contradiction Scan]` | Contradiction count > 0 | Lists all active contradictions |
| `[Forgetting Report]` | Review due count > 0 | Review queue organized by urgency |
| `[Future Forecast]` | Always | Opens/generates learning forecast |
| `[Learning Velocity]` | Always | Sparkline charts per domain |

## Search Section

| Button | Appears When | Function |
|--------|-------------|----------|
| `[Search Vault]` | Always | Hybrid search with filter options |
| `[AI Query]` | Always | Natural language, wiki-first |
| `[dx42-Search]` | Perplexity clone configured | Vault + web hybrid |
| `[Search History]` | Always | Last 20 queries, gaps highlighted red |
| `[Response Style]` | Always | your/simple/professional selector |

## Benchmark Section

| Button | Appears When | Function |
|--------|-------------|----------|
| `[Weekly Scorecard]` | Always | Shows current week's scores |
| `[Cost Report]` | Always | API cost breakdown |
| `[Regression Log]` | Regressions detected | Shows quality drops |
| `[Improvement Trend]` | Always | North star metric chart |

---

# 17. TECH STACK

## Foundation Layer

| Technology | Purpose | Why This Choice |
|-----------|---------|-----------------|
| Obsidian | Primary interface | Mature, extensible, local-first, plugin ecosystem |
| Markdown (.md) | Storage format | Plain text, universal, eternal, zero vendor lock-in |
| YAML frontmatter | Metadata | Human-readable, machine-parseable, standard |
| Git | Version control | Wiki history, rollback, optional public sharing |

## Database Layer

| Technology | Purpose | Why This Choice |
|-----------|---------|-----------------|
| SQLite 3 | Metadata database | Zero-dependency, single-file, 40-year track record, SQL queries |
| sqlite-vec | Vector search | SQLite extension, no separate service, local, fast at scale |
| JSON files | Small config/patterns | Human-readable, no overhead, direct file editing |

## AI / LLM Layer

| Technology | Purpose | Why This Choice |
|-----------|---------|-----------------|
| Ollama | Local model runner | Easy setup, model management, CPU/GPU support |
| Qwen2.5 7B | Cognitive layer base | Strong reasoning, good JSON output, small enough for consumer hardware |
| nomic-embed-text | Local embeddings | Free, good quality, 768 dimensions, runs offline |
| Whisper.cpp | Voice transcription | Free, local, multilingual, no cloud dependency |
| LLaVA (via Ollama) | Vision (asset description) | Free, local, good image description |
| Anthropic API | External synthesis | Claude Sonnet for complex synthesis (fallback, not primary) |

## Python Stack

| Library | Purpose |
|---------|---------|
| `python-frontmatter` | YAML parsing from markdown |
| `sqlite3` (stdlib) | Database operations |
| `watchdog` | Filesystem watching for PAKA |
| `subprocess` | Git operations |
| `pathlib` | File system operations |
| `asyncio` | Parallel processing for batch operations |
| `httpx` | Async HTTP for MCP/API calls |

## Obsidian Plugins

| Plugin | Purpose | Critical? |
|--------|---------|-----------|
| Templater | Template automation, auto-ID, folder templates | Yes |
| Dataview | SQL-like queries over YAML | Yes |
| Text Generator | AI text generation within Obsidian | Yes |
| Metadata Menu | Dropdown field selection | Recommended |
| Obsidian Git | Wiki repo sync | Recommended |
| Periodic Notes | Daily/weekly note creation | Recommended |
| Calendar | Visual daily note navigation | Optional |

## Infrastructure

| Technology | Purpose |
|-----------|---------|
| Python 3.11+ | All scripting and agents |
| Node.js | Obsidian plugin development |
| SearXNG (Docker) | Local web search for dx42-search |
| ChromaDB (optional) | Alternative vector DB if sqlite-vec insufficient at scale |

## Hardware Requirements

| Tier | Hardware | Capability |
|------|----------|-----------|
| Minimum | 8GB RAM, no GPU | Local embeddings only, cloud AI for everything else |
| Recommended | 16GB RAM, RTX 3060+ | Full local cognitive layer (7B model) |
| Optimal | 32GB RAM, RTX 4090 | Faster inference, 13B models possible |

---

# 18. QUERY EXAMPLES ACROSS ALL ASPECTS

## Reference Queries (Wiki-Primary)

```
Query: "how does seekg work with binary files"

Routing: reference intent → wiki first
Source: wiki-Cpp-BinaryFileIO (confidence: 0.89, verified: true)
Supporting: Cpp-BinaryFileIO note (strength: 0.8)
Schema context: "cpp/file-io depth: deep (11 notes)"
Personal context: "this solved your 3-day parser project bug"

Answer: [encyclopedic explanation from wiki]
        [personal note: "your notes document the Windows CRLF 
         issue specifically — seekg() returns wrong offsets 
         in text mode due to CRLF byte translation"]

Cost: 1 SQLite query + 1 LLM call ≈ $0.004
```

## Personal Context Queries (Notes-Primary)

```
Query: "what was I confused about when learning binary file IO"

Routing: personal intent → notes first
Source: CppNotes8 (context field), CppNotes11 (context field)
Daily context: mood 2 on Feb 25, energy 3

Answer: [context field content surfaced]
        "You documented confusion about seekg requiring two arguments
         when offset seemed sufficient. The CRLF issue on Windows
         took 3 days — you noted this was the hardest debugging
         session in your recent cpp work."

Cost: 2 SQLite queries ≈ $0.001
```

## Behavioral Queries (Daily Notes-Primary)

```
Query: "when do I learn best"

Sources: 6 months of daily notes, schema snapshots, fitness data
Patterns detected:
  - Notes created on days with sleep > 7 hours: 40% more keywords
  - Notes on energy > 3 days: 60% more likely to have context filled
  - Best learning sessions: Tuesday/Wednesday 10am-1pm
  - Breakthrough days: consistently follow high-activity exercise days

Answer: "Based on your 6 months of daily data: you create your best
         knowledge notes (by keyword density and context richness) 
         after 7+ hours of sleep on days with energy ≥ 4. 
         Your high-quality note days cluster around Tuesday/Wednesday 
         mornings. Your breakthrough moments (marked in 4 daily notes) 
         all followed days with high fitness activity."

Cost: 3 SQLite queries + 1 LLM synthesis ≈ $0.006
```

## Cross-Domain Insight Queries

```
Query: "how does feedback work in systems I study"

Routing: conceptual intent → tag search for "feedback-loop"
Sources:
  - Finance-CompoundInterest (tag: feedback-loop)
  - Health-ProgressiveOverload (tag: feedback-loop)
  - AI-RLHF (tag: feedback-loop)
  - Cpp-Recursion (tag: feedback-loop)
  - Ecology-ClimateLoops (tag: feedback-loop)

Answer: "Your vault shows feedback loops appearing across 5 domains:
         [synthesized cross-domain explanation showing the same
          mathematical structure in finance, health, ML, code, ecology]
         
         Your context field on Finance-CompoundInterest notes:
         'Same structure as progressive overload. Small consistent 
          input. System amplifies over time.'
         
         This connection appears across your strongest knowledge areas."

Cost: 1 tag search + 1 LLM synthesis ≈ $0.005
```

## Connector-Augmented Queries

```
Query: "what should I listen to while studying stats"

Routing: behavioral + music intent → 
         vault (stats notes) + Spotify connector
Sources:
  - Stats knowledge notes (strength scores)
  - Daily notes (mood on stats study days)
  - Spotify cache: listening history on note-creation days

Pattern discovered:
  Stats notes created on days with Spotify playlist "Focus Ambient"
  BPM range: 80-100. Energy: low-medium. Valence: neutral.

Answer: "During your stats learning sessions, you typically listen to
         ambient/focus music at 80-100 BPM with low energy scores.
         Based on your history: [specific playlist/artist recommendations]
         Your best stats notes were written during 'Focus Ambient' sessions."

Cost: 1 Spotify cache query + 2 SQLite queries + 1 LLM ≈ $0.006
```

## Future-Oriented Queries

```
Query: "what should I learn next"

Sources: schema snapshots, forgetting curve, git gaps, velocity data

Analysis:
  High momentum: rust/ownership (3 notes/week for 4 weeks)
  Declining: linux/filesystem (strength: 0.3, 45 days since last note)
  Git gap: cpp-parser uses async IO (12 commits), vault has 0 notes on async
  Natural bridge forming: cpp+rust → async patterns in both

Answer: "Based on 4 months of your patterns:
         
         IMMEDIATE: Cpp-Pointers review due in 2 days (strength: 0.3)
         
         MOMENTUM: Continue rust/ownership — 2 more notes would 
         enable first rust wiki article compilation.
         
         GAP: Your cpp-parser has 12 async IO commits with no vault notes.
         This is your most pressing knowledge gap — you're coding in a
         domain you haven't formalized.
         
         BRIDGE: Your cpp/memory and rust/ownership clusters are ready
         to connect. A 'language-hardware-abstraction' connection note
         would be your highest-value addition this week."

Cost: 3 SQLite queries + 1 LLM ≈ $0.006
```

## Schema Evolution Queries

```
Query: "show me how my cpp understanding evolved"

Sources: schema_snapshots table for domain:code, lang:cpp

Timeline:
  Jan 2026 (surface, 2 notes):
    keywords: ifstream, fstream, read, write
    
  Feb 2026 (familiar, 5 notes):
    keywords: ifstream, seekg, binary, CRLF, offset
    new concepts: platform differences, binary mode
    
  Mar 2026 (working, 8 notes):
    keywords: all above + streambuf, RAII, smart pointers
    connects_to: Rust-Ownership (first cross-domain link)
    
  May 2026 (deep, 11 notes):
    keywords: all above + hardware abstraction, ownership model
    connects_to: Rust-Ownership, Linux-FileSystem, Philosophy-Determinism
    understanding_depth: "language as hardware abstraction layer"

Answer: [natural language narrative of intellectual growth]
        "Your cpp understanding began with basic IO operations and 
         progressively deepened to the philosophical level: language 
         as an abstraction layer between programmer and hardware. 
         This conceptual shift happened around March 2026, correlating 
         with your first Rust ownership notes."
```

---

# 19. CLI AGENT INTEGRATION

## The Brain Folder as Skill Distribution Package

The entire intelligence layer is self-contained in `05-System/Brain/`. Any AI CLI that can read files and call tools can become a vault agent by pointing at this folder.

```
05-System/Brain/
  SKILL.md              <- entry point for any AI CLI
  config.json           <- vault configuration
  Agents/               <- agent instruction files
  Skills/               <- skill definition files  
  Commands/             <- command definitions
  CLIs/                 <- per-CLI configuration
    claude-code.json
    cursor.json
    custom-agent.json
```

## SKILL.md Entry Point

```markdown
---
skill_id: dx42-vault-brain
version: 2.0
compatible_with: [claude-code, cursor, any-mcp-client]
---

# DX42 Vault Brain Skill

## What I Am
I am the cognitive layer for dx42's personal knowledge vault.
I have access to 7 functional areas via commands defined in 
Brain/Commands/commands.json.

## How to Use Me
Add this SKILL.md to your AI CLI configuration.
I handle vault queries, wiki compilation, and knowledge management.
I route to appropriate tools. I never guess. I search.

## Available Operations
[auto-generated from commands.json]

## How I Search
1. Check wiki first for reference queries (compiled, verified)
2. Check knowledge notes for personal context queries
3. Check daily notes for behavioral queries
4. Combine sources for complex queries
5. Admit when answer is not in vault (never hallucinate)

## My Constraints
I only answer from vault content. I never use training data
to fill gaps. An honest "not in vault" is better than
a fabricated answer.
```

## Claude Code Integration

```json
// Brain/CLIs/claude-code.json
{
  "skill_file": "Brain/SKILL.md",
  "vault_root": "/absolute/path/to/vault",
  "db_path": "Brain/DB/vault.db",
  "embeddings_path": "Brain/DB/embeddings.db",
  "wiki_path": "07-Wiki",
  "knowledge_path": "01-Knowledge",
  "commands_available": [
    "vault-scan", "note-fill", "wiki-compile",
    "wiki-update", "wiki-query", "search",
    "consolidate", "ultrathink"
  ],
  "local_model": "qwen2.5:7b",
  "fallback_model": "claude-sonnet-4-20250514",
  "prefer_local": true
}
```

## Cursor / IDE Integration

For code-adjacent queries:

```json
// Brain/CLIs/cursor.json
{
  "context_injection": {
    "on_file_open": "query vault for notes on detected language/topic",
    "on_error": "check vault for related experiment/gotcha notes",
    "on_commit": "trigger git connector update"
  },
  "vault_root": "/absolute/path/to/vault",
  "git_connector": "Brain/Connectors/active/github.json"
}
```

## Custom Agent Script

```python
# 05-System/Brain/agent.py
# Minimal agent that uses vault as knowledge source

import json
from pathlib import Path
from search import hybrid_search
from wiki import query_wiki
from cognitive import classify_intent, assemble_context

class VaultAgent:
    def __init__(self):
        self.config = json.loads(Path("Brain/config.json").read_text())
        
    def answer(self, query: str) -> str:
        # Classify intent
        intent = classify_intent(query)
        
        # Assemble context from appropriate sources
        context = assemble_context(query, intent)
        
        # If no vault content: say so
        if not context.has_content:
            return f"I don't have vault content on this. " \
                   f"Consider: {context.suggested_note_topics}"
        
        # Return assembled context for external AI to synthesize
        return context.to_prompt()

# Use from CLI:
# python agent.py "how does seekg work"
```

---

# 20. PERPLEXITY CLONE INTEGRATION (DX42-SEARCH)

## Architecture

```
User query
    |
    v
dx42-search router (cognitive layer)
    |
    +-- intent: vault_only -----> vault search only
    |
    +-- intent: web_only -------> web search only (SearXNG)
    |
    +-- intent: hybrid ---------> both, merge results
                                  vault answer + web answer
                                  vault personal context added
                                  to web answer where relevant
```

## Configuration

```json
// Brain/Projects/dx42-search/config.json
{
  "project": "dx42-search",
  "vault_config": "../../config.json",
  
  "sources": {
    "web": {
      "enabled": true,
      "provider": "searxng",
      "endpoint": "http://localhost:8080",
      "fallback": "serper_api",
      "weight": 0.5
    },
    "wiki": {
      "enabled": true,
      "weight": 0.35,
      "min_confidence": 0.6
    },
    "knowledge": {
      "enabled": true,
      "weight": 0.15,
      "filter": {"status": ["complete", "evergreen"]}
    }
  },
  
  "routing": {
    "vault_only_triggers": [
      "my notes", "what did i", "when did i learn",
      "my vault", "i wrote", "my understanding"
    ],
    "web_only_triggers": [
      "news", "today", "latest", "current", "price", "weather"
    ],
    "hybrid_default": true
  },
  
  "synthesis": {
    "max_sources": 6,
    "cite_sources": true,
    "vault_context_in_web_answer": true
  }
}
```

## Answer Format

```
Query: "how does CRLF affect file operations on Windows"

[WIKI] Binary File IO in C++
Your compiled reference: [3 sentence summary from wiki article]

[NOTE] CppNotes8 (personal context)
Your experience: "this was the 3-day bug in your parser project.
                  You noted: 'computers have no ambiguity, only humans do'"

[WEB] Microsoft Docs — Text Mode vs Binary Mode
General reference: [2 sentence summary, cited URL]

ANSWER:
CRLF translation in Windows text mode silently converts \n to \r\n,
corrupting byte-level offsets used by seekg(). Always use ios::binary 
for exact positioning. [continues with synthesized answer combining 
all three sources, personal context surfaced first]

Sources: [WIKI] [NOTE] [WEB: microsoft.com]
Cost: ~$0.015 | Time: ~2.1s
```

## Search-to-Note Feature

When you have a deep conversation in dx42-search about a topic:

```
User researches "async file IO in cpp" across 6+ questions
    |
    v
dx42-search detects: deep interrogation pattern
    |
    v
Prompt: "Generate a knowledge note from this conversation?"
[YES] / [NO]
    |
    v
Creates: 01-Knowledge/Code/Cpp/Cpp-AsyncFileIO.md
YAML auto-filled from conversation content
Sources: "dx42-search session {session-id}"
Status: draft (human review required)
Keywords: extracted from conversation
Summary: generated from conversation
    |
    v
Opens note in Obsidian for review
```

This closes the loop between exploration and knowledge capture.

---

# 21. FOLDER ARCHITECTURE

## Complete Vault Structure

```
dx42-Vault/
│
├── 00-Inbox/              # Single capture zone. Flat chaos acceptable.
│                          # Process weekly. Nothing lives here permanently.
│
├── 01-Knowledge/          # Permanent processed reference.
│   ├── Code/
│   │   ├── 00 - Code      # idx-: code master index
│   │   ├── Cpp/
│   │   │   ├── 00 - Cpp   # idx-: cpp index
│   │   │   └── [notes]
│   │   ├── Python/
│   │   ├── Rust/
│   │   ├── JavaScript/
│   │   ├── Linux/
│   │   ├── Git/
│   │   └── Docker/
│   ├── Mathematics/
│   ├── Science/
│   │   └── Neuro/
│   ├── AI-ML/
│   ├── Philosophy/
│   ├── History/
│   ├── Psychology/
│   ├── Health/
│   ├── Finance/
│   ├── Business/
│   ├── Language/
│   └── Design/
│
├── 02-Active/             # Things currently in motion with end states.
│   ├── Projects/
│   │   ├── Website/
│   │   ├── GeoVideo/
│   │   └── RumiCat/
│   ├── College/
│   └── Goals/
│
├── 03-Self/               # About you. Personal data. Never shared.
│   ├── Journal/
│   │   ├── Daily/         # YYYY-MM-DD.md
│   │   └── Weekly/        # YYYY-WNN.md (auto-generated)
│   ├── Identity/
│   │   ├── Values.md
│   │   └── self-WhoIAmNow.md
│   ├── Habits/
│   ├── Health/
│   ├── Finance/
│   └── Relationships/
│
├── 04-Output/             # Finished artifacts you made.
│   ├── ContentCreation/
│   ├── Writing/
│   ├── CodeProjects/
│   └── Design/
│
├── 05-System/             # Vault infrastructure. Scaffolding.
│   ├── Templates/         # T - TemplateName.md
│   ├── Assets/
│   ├── Canvas/
│   ├── Excalidraw/
│   └── Brain/             # The cognitive operating system
│       ├── SKILL.md
│       ├── config.json
│       ├── DB/
│       │   ├── vault.db
│       │   ├── embeddings.db
│       │   └── wiki-log.db
│       ├── Agents/
│       ├── Skills/
│       ├── Commands/
│       ├── Connectors/
│       │   ├── registry.json
│       │   ├── active/
│       │   └── cached/
│       ├── Patterns/
│       │   ├── corrections.json
│       │   ├── preferences.json
│       │   ├── patterns.json
│       │   └── vocabulary.json
│       ├── CognitiveLayer/
│       │   ├── model/
│       │   └── training/
│       ├── CLIs/
│       └── Projects/
│           └── dx42-search/
│
├── 06-Meta/               # Vault intelligence about itself.
│   ├── Vault-Index.md     # Master MOC, root node
│   ├── Vault-Manual.md    # How to navigate (for AI)
│   ├── Structure.md       # Rules and conventions
│   ├── Changelog.md       # Structural decisions with reasons
│   ├── Query-Guide.md     # How to search different indexes
│   ├── FAQ.md
│   ├── CompilationLogs/
│   ├── UltraThink/
│   ├── Learning-Forecast.md
│   ├── Activity-Log.md
│   └── Benchmarks/
│
├── 07-Wiki/               # Compiled reference. Separate git repo.
│   ├── _Master-Index.md
│   ├── Code/
│   │   ├── _index.md
│   │   ├── Cpp/
│   │   │   ├── _index.md
│   │   │   ├── binary-file-io.md
│   │   │   └── [articles]
│   │   └── Python/
│   ├── AI-ML/
│   └── [mirrors 01-Knowledge domains]
│
├── 08-Scratch/            # Thinking space. Not capture.
│   ├── Rough/             # Active thinking. Max 2 weeks.
│   └── Scrap/             # Saved chaos. Reviewed monthly.
│
└── 09-Archive/            # Completed. Old. Kept forever. Never deleted.
    ├── Knowledge/
    ├── Active/
    ├── Self/
    └── Output/
```

---

# 22. VERSIONING ROADMAP

## Version 1.0: The Foundation (Months 1-3)

**Goal:** A consistently structured vault that actually works as a knowledge system.

**Deliverables:**
- Complete folder structure deployed
- All templates created and Templater configured
- Text Generator configured for single-pass YAML fill
- Dataview installed for queries
- Daily notes habit established (3 sentences minimum)
- 50+ knowledge notes with complete YAML
- First wiki compilation on strongest domain
- Git tracking for wiki repo
- Basic vault.db SQLite indexer (Python)

**Success criteria:**
- Every new note gets full YAML automatically
- Can answer "show me all cpp notes by difficulty" via Dataview
- Wiki has at least 5 compiled articles
- Daily note streak: 30 consecutive days

## Version 2.0: The Living System (Months 3-6)

**Goal:** System that changes without explicit user action.

**Deliverables:**
- Nightly consolidation engine running
- Forgetting curve implemented
- Schema evolution tracker active
- Contradiction detector on note creation
- Association engine tracking co-occurrence
- Panel plugin v1 (basic buttons)
- UltraThink loop (weekly)
- Future awareness layer (weekly digest)

**Success criteria:**
- Vault relationships graph has 200+ edges
- Review queue accurately reflects what needs attention
- UltraThink has found 5+ genuine insights
- North star metric: "improved" > 40%

## Version 3.0: The Intelligent System (Months 6-12)

**Goal:** Personal LLM orchestrating everything locally.

**Deliverables:**
- 2000+ training pairs collected
- Cognitive layer fine-tuned (7-8B model)
- Reconstruction layer fully operational
- dx42-search perplexity clone running
- First connector deployed (GitHub)
- Full benchmark suite automated
- Panel plugin v2 (all sections complete)

**Success criteria:**
- Cognitive layer value score > 2.0
- Personal accuracy test > 0.70
- 70%+ operations running locally
- Monthly API cost < $3

## Version 4.0: The Connected System (Year 2)

**Goal:** External senses integrated, behavioral correlations visible.

**Deliverables:**
- 3-5 connectors active
- Cross-domain behavioral correlations measurable
- PAKA (basic filesystem awareness)
- Second fine-tune on enriched data
- Custom visualization web app (basic)

**Success criteria:**
- System surfaces behavioral insights you did not explicitly program
- Connector data demonstrably improves answer quality
- Personal accuracy > 0.85
- North star metric: "improved" > 70%

## Version 5.0+: The Mature System (Year 3+)

- Full PAKA autonomous asset indexing
- Multi-modal support (images, voice, video)
- Temporal query interface ("what did I know in March 2026")
- Advanced custom visualization
- Optional: public wiki on GitHub
- Optional: API layer for external tool integration

---

# 23. IMPLEMENTATION GUIDE

## Phase 0: Tomorrow (2 hours)

### Step 1: Install Obsidian Plugins (20 min)
```
Settings → Community Plugins → Browse
Install: Templater, Dataview, Text Generator
Enable all three.
```

### Step 2: Configure Templater (15 min)
```
Settings → Templater
Template folder: 05-System/Templates
Trigger on new file: ON
Folder templates: map each folder to its template
```

### Step 3: Create Core Templates (30 min)

Create `05-System/Templates/T - Note.md`:
```yaml
---
id: nt-<% tp.date.now("YYYYMMDDHHmmss") %>
title: "<% tp.file.title %>"
date: <% tp.date.now("YYYY-MM-DD") %>
time: "<% tp.date.now("HH:mm") %>"
day: "<% tp.date.now("dddd") %>"
template_version: "2.0"
type: note
status: draft
domain: <%* 
const f = tp.file.folder();
if(f.includes('/Code/')) tR += 'code';
else if(f.includes('/Study/')) tR += 'study';
else if(f.includes('/Self/')) tR += 'self';
else tR += '';
%>
lang: <%*
const f2 = tp.file.folder();
if(f2.includes('/Cpp/')) tR += 'cpp';
else if(f2.includes('/Python/')) tR += 'python';
else if(f2.includes('/Rust/')) tR += 'rust';
else tR += '';
%>
topic:
branch: "<% tp.file.folder() %>"
parent: ""
summary: ""
context: ""
tags: []
keywords: []
sources: []
links: []
connects_to: []
difficulty:
priority:
strength: 0.7
access_count: 0
last_accessed: <% tp.date.now("YYYY-MM-DD") %>
review_due:
compiled: false
compiled_date:
compiled_version: ""
wiki_article: ""
obsolete: false
has_contradiction: false
contradicts: []
---

# <% tp.file.title %>

## Why I Investigated This


## What Confused Me


---

## Core Concept

>

---

## How It Works

###

---

## Gotchas

> [!WARNING]
>

---

## Key Questions I Asked


---

## See Also
- [[]]
```

### Step 4: Write Today's Daily Note (5 min)
```
Create: 03-Self/Journal/Daily/2026-{today}.md
Fill: mood, energy, sleep
Write: 3 honest sentences about today
Close. Done.
```

### Step 5: Fix YAML on 5 Existing Notes (30 min)
```
Open existing note
Text Generator → run TG-YAML-Fill
Review generated fields
Add summary (most important)
Add type, status, domain, lang, topic
Save
Repeat x5
```

## Phase 1: This Month

### Build vault.db SQLite Indexer

```python
# Brain/Scripts/vault_scan.py
import frontmatter
import sqlite3
from pathlib import Path
import hashlib

VAULT_ROOT = Path("/path/to/vault")
DB_PATH = VAULT_ROOT / "05-System/Brain/DB/vault.db"

def init_db(conn):
    conn.execute("""
        CREATE TABLE IF NOT EXISTS notes (
            id TEXT PRIMARY KEY,
            filepath TEXT,
            title TEXT,
            date TEXT,
            type TEXT,
            status TEXT,
            domain TEXT,
            lang TEXT,
            topic TEXT,
            summary TEXT,
            compiled INTEGER,
            strength REAL,
            file_hash TEXT,
            indexed_at TEXT
        )
    """)
    conn.execute("""
        CREATE TABLE IF NOT EXISTS relationships (
            from_id TEXT,
            to_id TEXT,
            rel_type TEXT,
            strength REAL DEFAULT 0.5,
            human_defined INTEGER DEFAULT 0,
            created TEXT
        )
    """)

def scan_vault():
    conn = sqlite3.connect(DB_PATH)
    init_db(conn)
    
    for md_file in VAULT_ROOT.rglob("*.md"):
        post = frontmatter.load(md_file)
        file_hash = hashlib.md5(md_file.read_bytes()).hexdigest()
        
        # Check if changed
        existing = conn.execute(
            "SELECT file_hash FROM notes WHERE filepath = ?",
            [str(md_file)]
        ).fetchone()
        
        if existing and existing[0] == file_hash:
            continue  # Unchanged, skip
        
        fm = post.metadata
        conn.execute("""
            INSERT OR REPLACE INTO notes VALUES (?, ?, ?, ?, ?, ?, ?, ?, ?, ?, ?, ?, ?, datetime('now'))
        """, [
            fm.get('id', ''),
            str(md_file.relative_to(VAULT_ROOT)),
            fm.get('title', md_file.stem),
            fm.get('date', ''),
            fm.get('type', ''),
            fm.get('status', ''),
            fm.get('domain', ''),
            fm.get('lang', ''),
            fm.get('topic', ''),
            fm.get('summary', ''),
            1 if fm.get('compiled') else 0,
            fm.get('strength', 0.7),
            file_hash
        ])
    
    conn.commit()
    conn.close()
    print(f"Vault scan complete.")

if __name__ == "__main__":
    scan_vault()
```

---

# 24. TESTING & BENCHMARKING

## The Four Benchmark Dimensions

### 1. Quality (Is the answer good?)

**Retrieval Accuracy Tests:**
```python
# Build test set: 50 notes × 3 queries each = 150 test cases
# Ground truth: which note each query should retrieve

test_cases = [
    {"query": "how does seekg work", "expected_note": "Cpp-BinaryFileIO"},
    {"query": "CRLF corruption Windows", "expected_note": "Cpp-BinaryFileIO"},
    # ... 148 more
]

# Metrics
Precision@1:  top result correct?          Target: > 0.85
Precision@3:  correct in top 3?           Target: > 0.92
MRR:          mean reciprocal rank        Target: > 0.80
```

**Answer Quality Scoring:**
```
Factual accuracy:      0-10 (does answer match vault facts?)
Personal relevance:    0-10 (does it surface personal context?)
Completeness:          0-10 (covers all relevant aspects?)
Conciseness:           0-10 (appropriately sized, no padding?)

Target: all dimensions > 7.5
Action trigger: any dimension < 6.0
```

**Personal Accuracy Test (Monthly):**
```
10 questions only YOU can answer:
  "what confused me about seekg?" → must mention CRLF
  "what was my cpp insight about computers?" → must mention "no ambiguity"
  "when do I learn best?" → must reference your behavioral data

Target: > 0.70 correct at 6 months
        > 0.85 correct at 12 months
```

### 2. Performance (Is the system fast?)

```
Operation                  Target p50    Target p99
---------                  ----------    ----------
search_hybrid              < 800ms       < 3s
wiki_compile_single        < 60s         < 120s
note_fill_single           < 8s          < 15s
vault_scan_incremental     < 3s          < 10s
cognitive_layer_route      < 200ms       < 500ms
consolidation_nightly      < 5min        < 15min
embedding_generation       < 5s/note     < 10s/note
```

**Scalability test schedule:**
```
Weekly: run benchmark at current vault size
Monthly: synthetic scalability test at 2x, 5x, 10x current size
Alert: any operation showing superlinear growth
```

### 3. Efficiency (Is it resource cheap?)

```
Monthly API cost targets:
  Total:               < $3
  Per-search:          < $0.005
  Per-note-fill:       < $0.002
  Per-wiki-compile:    < $0.010

Local operation percentage: > 70%

Token efficiency:
  LLM calls per note-fill: 1 (single pass)
  LLM calls per wiki-compile: 2 (summary-first)
  Pre-filter before LLM context: yes
  Prompt caching: yes (90% token savings on repeated)
```

### 4. Improvement (Is it getting better?)

**The North Star Metric:**
```
answer_better_than_previous

Every time you ask a question asked before:
  improved / same / worse

Target progression:
  Month 1:  improved 20%, same 40%, worse 40%
  Month 3:  improved 40%, same 40%, worse 20%
  Month 6:  improved 60%, same 30%, worse 10%
  Month 12: improved 75%, same 20%, worse 5%

This is the single most important metric.
Everything else explains why this number is what it is.
```

**Cognitive Layer Benchmark:**
```python
# A/B test: with vs without cognitive layer
# Every 10th query runs both versions

quality_with    = measure_quality(answer_with_layer)
quality_without = measure_quality(answer_without_layer)
cost_with       = measure_cost(with_layer)
cost_without    = measure_cost(without_layer)

value_score = (quality_with - quality_without) / (cost_with - cost_without)

Target: value_score > 2.0
Alert:  value_score < 1.0 (layer costs more than it helps)
Disable: value_score < 0.5
```

## Weekly Scorecard Structure

```json
{
  "week": "2026-W18",
  "retrieval_p1": 0.82,
  "answer_quality_avg": 7.8,
  "answer_quality_trend": "+0.3",
  "wiki_coverage": 0.71,
  "wiki_confidence_avg": 0.78,
  "p50_search_ms": 620,
  "p99_search_ms": 2100,
  "api_cost_usd": 2.14,
  "local_pct": 0.73,
  "regressions_detected": 1,
  "regressions_resolved": 1,
  "north_star_improved_pct": 54,
  "personal_accuracy": 0.72,
  "vault_health_score": 74,
  "cognitive_layer_value": 2.3,
  "schema_snapshots_created": 2,
  "contradictions_found": 1,
  "contradictions_resolved": 0,
  "new_associations_auto": 8,
  "forgetting_curve_reviews_completed": 12
}
```

---

# 25. FLAWS, LIMITATIONS & HONEST FAILURES

## Fundamental Design Flaws

### Cold Start is Brutal and Unavoidable
The system requires 6-12 months before it feels genuinely superior to simpler tools. In the first 3 months: cognitive layer has no training data, relationship graph is empty, forgetting curve has no history, schema snapshots do not exist. User experience: "this is just a fancy note app." Most people quit here. There is no shortcut. The system needs to observe you before it can know you.

**Mitigation:** RAG-augmented cognitive layer from day 1. Pattern files improve quickly. Wiki quality visible within 2-3 months. But the deepest personalization requires the data.

### Daily Note Dependency
Everything behavioral depends on consistent daily notes. If the habit breaks: behavioral layer dies, mood/energy correlations disappear, weekly digest becomes meaningless, cognitive layer loses personal context. Research shows most people maintain habit for 2-3 weeks then stop. The system has no mechanism to detect habit degradation and alert intelligently.

**Mitigation:** 3-sentence minimum is low enough barrier. Unstructured writing reduces friction. But the habit must be maintained. Cannot be automated.

### Context Field Requires Genuine Insight
The most valuable field requires the most effort: noticing a non-obvious connection, having the discipline to write it honestly, writing at the moment of insight rather than reconstructing later. Most people will fill context with generic text ("interesting concept") or skip it entirely. The system cannot force genuine insight.

**Mitigation:** Context nudge when marking complete. UltraThink suggests potential connections. But the insight itself is irreplaceable and human.

### Fine-tuning is a Technical Barrier
The full personalization potential requires fine-tuning a 7-8B model. This requires: technical knowledge, GPU access, 2000+ quality training pairs (6+ months of data), evaluation framework, quarterly maintenance. This is not accessible to most users without technical background.

**Mitigation:** RAG-augmented cognitive layer works without fine-tuning. Pattern files provide immediate personalization. Fine-tuning is enhancement, not requirement.

## Scalability Limitations

### Reconstruction Layer at Scale
The 7-source reconstruction layer becomes expensive at large vault sizes. At 50 notes: fast and cheap. At 5000 notes: still manageable. At 50,000 notes: potentially slow and expensive without optimization. Parallel processing and pre-filtering help but are not yet fully specified.

### UltraThink on Large Graphs
The UltraThink loop analyzes the entire relationship graph. At 1000 notes with average 5 connections each: 5000 edges to analyze. At 10,000 notes: 50,000 edges. Compute time becomes significant. Weekly schedule may need to become monthly at large scale.

### Embedding Regeneration
If the embedding model changes (better model available): all embeddings must be regenerated. At 1000 notes × 5 seconds each: ~83 minutes. At 10,000 notes: ~14 hours. Migration path exists (batch overnight) but is disruptive.

## Quality Limitations

### Contradiction Detection False Positives
Semantic similarity threshold (0.75) for contradiction detection will produce false positives: notes that are similar but not contradictory. Each false positive requires human review time. At scale, a 5% false positive rate on 100 contradiction checks per week = 5 unnecessary human reviews per week.

### LLM Hallucination in Compilation
Wiki compilation can hallucinate: synthesizing facts not in source notes, making plausible connections that are not accurate, generating confident incorrect statements from partial source coverage. Verification step (verified: true) is the mitigation but requires active human engagement.

### Behavioral Correlation ≠ Causation
The system will surface correlations (you create better notes after exercise) that may be spurious. Small sample sizes early in the system's life produce unreliable patterns. The system will present weak correlations (n=6) with similar confidence to strong ones (n=60). Confidence scores help but are imperfect.

## Privacy and Security Limitations

### Sensitive Connector Risk
Bank statements, messaging metadata, and health data are acutely sensitive. If the machine is compromised: all data is exposed simultaneously. Local storage helps but does not eliminate risk.

**Hard rules:**
- Sensitive connectors never synced to any cloud
- Never in git (even private)
- Machine encryption required
- No backup service that leaves local machine

### Training Data Privacy
When fine-tuning on interaction pairs, training data contains your knowledge, questions, and corrections. This data should never leave your machine. If using cloud compute for fine-tuning: use differential privacy techniques or a local GPU.

## Missing Features (Known Gaps)

| Feature | Reason Not Built Yet | Priority |
|---------|---------------------|----------|
| Custom visualization app | Significant engineering effort | High (Year 2) |
| Temporal query interface | Requires timeline UI | Medium (Year 2) |
| Multi-modal encoding | Architecture defined, not built | Medium (Year 2) |
| Mobile sync | Platform complexity | Low (Year 3) |
| Multi-user support | Single-user assumption baked in | Very Low |
| Real-time (sub-second) updates | Batch processing assumption | Low |
| Offline voice capture | Whisper integration not built | Medium (Year 2) |

---

# 26. SECONDARY BRAIN: THE CONCEPT

## What "Second Brain" Usually Means

In the popular sense (Tiago Forte, Building a Second Brain): a digital PKM system that offloads information from biological memory so you can focus on thinking rather than remembering. The PARA method: Projects, Areas, Resources, Archives.

This is a filing system with good metadata. It solves storage. It does not solve thinking.

## What DX42 Brain Actually Is

DX42 Brain is not a second brain in the Tiago Forte sense. It is a **cognitive extension** in the neuroscientific sense.

A second brain stores what you tell it. A cognitive extension processes in parallel with you. The distinction:

| Second Brain | Cognitive Extension |
|-------------|---------------------|
| Stores information | Processes information |
| Passive | Active |
| Answers when queried | Changes while you sleep |
| Returns what was stored | Reconstructs with current context |
| Gets fuller | Gets smarter |
| Archives knowledge | Evolves knowledge |
| You remember it has something | It surfaces what you need |

## The Memory Offload Argument

The biological case for a second brain: human working memory is limited to ~7 items. By offloading facts and ideas, you free cognitive capacity for synthesis.

DX42 Brain extends this: by offloading not just facts but the MANAGEMENT of those facts (decay, association, contradiction detection, spaced repetition), you free cognitive capacity for the irreplaceable human tasks: insight, connection, judgment, creativity.

The system handles what human memory is bad at. You focus on what human cognition is uniquely good at.

## As a Storage Brain for an AI System

The vault as AI memory substrate is one of the project's most forward-looking implications.

An AI agent that uses your vault as its memory:
- Knows your preferences and history without being told
- Can reference your past decisions when making recommendations
- Understands your domain knowledge (avoids over-explaining)
- Can flag when its suggestion contradicts your established values
- Learns from your corrections without retraining
- Has persistent context across sessions

This is architecturally available today. The cognitive layer SKILL.md provides the interface. Any AI CLI can use the vault as persistent memory with no additional infrastructure.

The vault becomes the "persistent memory" substrate that Claude/GPT/any AI lacks by default. Not as a replacement for those models, but as the personalization layer that transforms them from generic assistants to genuine cognitive partners.

---

# 27. PATH TO AGI & PERSONALIZED AI

## The Honest Caveat

This system is not on a path to AGI. AGI requires capabilities this system explicitly does not have: general reasoning across arbitrary domains, creative synthesis without provided content, physical world interaction, consciousness (whatever that means).

However, this system IS on a specific and interesting path:

## Personalized AI: The Realistic Target

AGI will eventually know everything about the world. What it will not know is anything specifically about you unless you provide that context.

Consider the scenario:

> AGI arrives. It has mastered all human knowledge. It can solve any technical problem, write any code, explain any concept perfectly.
>
> It still cannot tell you:
> - Why the CRLF bug frustrated you specifically
> - What your values hierarchy revealed by your actual choices
> - How your understanding of ownership in Rust connected to your sense of control in life
> - What kind of feedback you can absorb vs what will make you shut down
> - When you learn best and why
> - What matters to you in a way no one else would matter the same way

This personal layer is what DX42 Brain builds. It is the complement to AGI, not competition.

## The Path: From Vault to Personalized AI

### Stage 1: Augmented Memory (Now)
Vault as knowledge store. AI queries it. Personal context improves generic AI answers.

### Stage 2: Behavioral Mirror (Year 1-2)
Vault reveals patterns you cannot see yourself. AI reflects your cognitive style back at you. Recommendations grounded in your actual history not generic best practices.

### Stage 3: Cognitive Partner (Year 2-3)
Fine-tuned cognitive layer speaks your language. Knows your domains. Anticipates your questions. Surfaces connections before you ask. Feels like a thinking partner, not a tool.

### Stage 4: Personal AI Substrate (Year 3+)
The vault becomes the memory substrate for a personalized AI instance. Not "an AI that knows general things and also knows your preferences." An AI whose entire perspective is filtered through your history, values, learning patterns, and cognitive style. The general knowledge comes from the base model. The personalization comes from the vault.

### Stage 5: Fully Autonomous Knowledge Management (Theoretical)
At sufficient maturity: the system manages its own knowledge without user action. Identifies gaps from external sources, creates draft notes, flags for human review, compiles and integrates on approval. The user is the source of values and judgment. The system handles the mechanics of knowledge management entirely.

## The AGI Connection

The most interesting observation: the vault is building the personalization dataset that would make a future AI instance genuinely you-specific. If:

1. Vault contains 5+ years of honest daily notes
2. 2000+ knowledge notes with context fields
3. Schema evolution showing intellectual growth
4. Behavioral patterns from connectors
5. Corrections and vocabulary from AI interactions

Then this dataset, combined with a suitable base model fine-tuned on it, produces something genuinely new: not a model that knows everything (AGI's job) but a model that thinks like you, values what you value, connects concepts the way you connect them, and knows your history better than you consciously do.

That is not AGI. It is something arguably more personally useful: **Personalized AI**.

---

# 28. OPEN SOURCE STRATEGY & PRODUCT VISION

## The Case for Open Source

DX42 Brain should be open source for these reasons:

1. **Trust requires transparency.** A system that processes your most personal data — journals, behavioral patterns, financial signals, health data — must be auditable. Users cannot trust a black box with their psychological fingerprint.

2. **The personalization requires local.** The most valuable components (cognitive layer fine-tuning, behavioral correlation, personal vocabulary) only work locally. There is no SaaS version of this. Open source aligns with the technical requirements.

3. **Community improves connectors.** The connector ecosystem grows with community contributions: new MCP servers for new data sources, new cognitive algorithms, better fine-tuning methodologies.

4. **The concept, not the data, is the IP.** What is valuable in this project is the architectural concept. The personalization is user-generated. Open sourcing the architecture loses nothing that cannot be regenerated. It gains adoption, contributors, and ecosystem.

## Product Architecture for Open Source

```
OPEN SOURCE COMPONENTS (all of it)
------------------------------------
Vault structure and templates
YAML schema specification
Python scripts (scanner, indexer, connectors)
Cognitive algorithm implementations
CLI agent SKILL.MD files
Wiki pipeline code
Benchmark suite
Documentation

PERSONAL DATA (never shared)
-----------------------------
Your notes
Your vault.db and embeddings.db
Your fine-tuned model weights
Your behavioral patterns
Your corrections and vocabulary
Your daily notes and context fields
```

## Contribution Model

**Core team:** Architecture, cognitive algorithms, benchmark standards

**Community contributions:**
- New connector MCP servers (Spotify, health trackers, etc.)
- Cognitive algorithm improvements
- Alternative embedding models
- Fine-tuning methodologies and scripts
- Obsidian plugin improvements
- Documentation and tutorials
- Translations

**What cannot be contributed without personal data:**
- Pre-trained personal models (inherently personal)
- Personal vault examples (privacy risk)
- Behavioral pattern databases (aggregate privacy risk)

## Repository Structure

```
dx42-knowledge-brain/              # Main repository
  README.md
  PHILOSOPHY.md                    # The why, the vision
  ARCHITECTURE.md                  # Technical specification
  docs/
    vault-setup/
    yaml-schema/
    cognitive-algorithms/
    connector-guide/
    benchmarking/
    fine-tuning/
  vault-template/                  # Empty vault to fork
    [complete folder structure]
    [all templates]
    [Brain/ with config templates]
  scripts/
    vault_scan.py
    consolidation.py
    contradiction_detector.py
    forgetting_curve.py
    wiki_compiler.py
    benchmark_runner.py
  connectors/
    github/
    spotify/
    browser_history/
    [community connectors]
  cognitive-layer/
    training/
    evaluation/
    base_prompts/
  benchmarks/
    test_queries/
    evaluation_rubric/

dx42-wiki-template/               # Wiki repository template
  [empty wiki structure]
  CLAUDE.md template
  git hooks for auto-commit

dx42-obsidian-plugin/             # Panel plugin
  src/
  README.md
```

## Monetization (Optional, Future)

The open source core should always be free. Possible optional paid components:

- Managed fine-tuning service (GPU + pipeline for users without hardware)
- Connector hosting (for users who cannot self-host MCP servers)
- Cloud backup of vault.db (privacy-preserving encrypted)
- Community wiki articles (domain-specific pre-compiled wikis)

None of these compromise the core value: your personal data, your system, your ownership.

---

# 29. FUTURE ROADMAP

## Near Term (Year 1-2)

### Technical
- Parallel wiki compilation (5x speed improvement)
- Full prompt caching implementation (60-80% cost reduction)
- sqlite-vec optimization for 10k+ notes
- Voice capture via Whisper.cpp
- Basic PAKA (filesystem watcher for assets)

### User Experience
- Panel plugin v2 with all features
- Custom Obsidian theme for system-specific visual language
- Mobile capture improvement
- CLI one-command vault health check

### Intelligence
- First fine-tuned cognitive layer
- Temporal queries ("what did I know in March 2026")
- Advanced contradiction resolution workflow
- UltraThink v2 with better pattern detection

## Medium Term (Year 2-3)

### Technical
- Multi-modal support (images embedded and described)
- Custom visualization web app (D3.js relationship graph, timeline)
- API layer (REST API over vault for external tool integration)
- Cross-device sync (vault.db via git, vault files via syncthing)

### Intelligence
- Second fine-tune cycle (5000+ pairs)
- Metacognitive predictions (high accuracy future awareness)
- Schema accommodation detection (when learning requires new mental model)
- Cross-connector insight synthesis (music × code × health × mood)

### Ecosystem
- 10+ community-contributed connectors
- Plugin marketplace for cognitive algorithms
- Community benchmark leaderboard (anonymized, opt-in)

## Long Term (Year 3-5)

### Technical
- Full autonomous knowledge management option
- Real-time (sub-second) consolidation
- Distributed vault (multi-device, privacy-preserving sync)
- Optional collaborative knowledge sharing

### Intelligence
- Fully autonomous wiki maintenance
- Self-directed knowledge gap filling (with human approval)
- Predictive note creation (suggests notes before you realize you need them)
- Genuine metacognitive accuracy (system models its own limitations correctly)

### Ecosystem
- Standard protocol for personal AI memory substrates
- Integration with major AI providers as optional memory layer
- Academic research on longitudinal personal knowledge evolution
- Open dataset of anonymized vault structure patterns (opt-in contributors)

---

# 30. FINAL HONEST SCORE

## Current State (Phase 0, Day 1)

```
Speed:                3/10  (system barely exists)
Efficiency:           7/10  (architecture efficient)
Accuracy:             2/10  (no data to be accurate with)
Token efficiency:     N/A   (not running yet)
AI manageability:     3/10  (no cognitive layer trained)
Human manageability:  8/10  (structure is clear)
Scalability:          8/10  (designed for scale)
Psychological depth:  1/10  (no behavioral data)
Personalization:      0/10  (no personal data yet)
Longevity:            10/10 (plain text foundation)

OVERALL:              4.6/10
```

## At Version 1.0 (Month 3, 50+ notes)

```
Speed:                7/10
Efficiency:           7/10
Accuracy:             6/10  (limited by sparse data)
Token efficiency:     7/10  (single-pass, caching)
AI manageability:     6/10  (RAG-augmented, no fine-tune)
Human manageability:  8/10
Scalability:          8/10
Psychological depth:  4/10  (daily notes starting)
Personalization:      4/10  (vocabulary and patterns emerging)
Longevity:            10/10

OVERALL:              6.7/10
```

## At Version 3.0 (Year 1, Fine-tuned)

```
Speed:                8/10
Efficiency:           9/10
Accuracy:             8/10
Token efficiency:     9/10
AI manageability:     9/10
Human manageability:  7/10  (complexity increasing)
Scalability:          8/10
Psychological depth:  8/10
Personalization:      9/10
Longevity:            10/10

OVERALL:              8.5/10
```

## At Full Maturity (Year 3+)

```
Speed:                8.5/10
Efficiency:           9.0/10
Accuracy:             9.2/10
Token efficiency:     9.5/10
AI manageability:     9.5/10
Human manageability:  8.0/10
Scalability:          8.5/10
Psychological depth:  9.0/10
Personalization:      9.5/10
Longevity:            10/10

OVERALL:              9.1/10
```

## What Prevents 10/10

The system will never be perfect because:

1. **Cold start is unavoidable.** Intelligence requires data. Data requires time. There is no shortcut.

2. **Human insight cannot be automated.** The `context` field, `connects_to`, and genuine understanding require a human who chooses to engage deeply and honestly with the system.

3. **Privacy-functionality tradeoff is real.** The most powerful connectors (health, financial, communications) are also the most sensitive. Maximum insight requires maximum exposure.

4. **Maintenance burden increases with maturity.** A system with 5000 notes, 10 connectors, and a fine-tuned model requires more maintenance than a simple markdown vault. Complexity has costs.

5. **It is a tool, not a mind.** It enhances cognition. It does not replace it. The human must still think. The system only makes thinking more efficient and better-informed.

---

# APPENDIX A: PSYCHOLOGICAL GROUNDING REFERENCES

The following psychological concepts directly inform the system design:

- **Ebbinghaus Forgetting Curve** (1885): Forgetting curve algorithm
- **Hebbian Learning** (1949): Association engine co-occurrence model
- **Piaget's Schema Theory** (1950s): Schema evolution tracker
- **Spaced Repetition (Leitner, 1972)**: Review schedule from strength scores
- **Working Memory Model (Baddeley & Hitch, 1974)**: Chunked context assembly
- **Levels of Processing (Craik & Lockhart, 1972)**: Encoding depth → context field
- **Constructive Memory (Bartlett, 1932)**: Reconstruction layer design
- **Metacognition (Flavell, 1979)**: Compilation logs + behavioral tracking
- **Cognitive Dissonance (Festinger, 1957)**: Contradiction detector
- **Knowledge Types (Anderson, 1983)**: Five-type classification system
- **Declarative/Procedural Memory (Cohen & Squire, 1980)**: Note type taxonomy

---

# APPENDIX B: DESIGN PRINCIPLES

1. **Plain text over proprietary formats.** Markdown outlasts every application.
2. **Local over cloud.** Your most personal data should never leave your machine.
3. **Minimal over maximal.** Every field, every feature should earn its place.
4. **Human insight over automation.** Automate mechanics. Preserve judgment.
5. **Honest degradation.** System should work at 20% capacity if 80% is unavailable.
6. **Additive evolution.** New versions never break old data. Fields add, never remove.
7. **Separation of concerns.** Physical layer, metadata layer, semantic layer, compiled layer are independent. Failure in one does not cascade.
8. **Forgetting is a feature.** Not everything should be equally accessible. Decay is not loss.
9. **The context field is irreplaceable.** Never automate it. Never incentivize skipping it. The system is only as human as the honesty of this field.
10. **Data maturity takes time.** Build the structure. Trust the process. The intelligence emerges from the accumulation.

---

# APPENDIX C: THE ONE-PAGE SUMMARY

**What it is:** A cognitive operating system built on plain markdown, augmented with SQLite, vector embeddings, and a personal fine-tuned LLM.

**What it does:** Captures, consolidates, retrieves, reconstructs, and evolves personal knowledge — implementing all five knowledge types and all seven memory processes.

**What makes it different:** It learns YOUR patterns, not general patterns. It gets smarter from YOUR corrections. It finds connections YOU make, not connections AI guesses. And it does all of this while your knowledge lives in plain text you own completely.

**What it costs:** Less than $3/month to run at full capacity. Your time. Your honesty. Your daily 3 sentences.

**What it needs to work:** You. Showing up every day. Writing honestly. The system does everything else.

**The core truth:** The most sophisticated architecture in the world produces nothing without content. The content requires you. Start simple. Start now. Write three honest sentences tonight. Everything else is phase 2.

---

*Document generated: 2026-05-03*
*Version: 1.0*
*Status: Living document — update as system evolves*
*License: Open (mirrors project open source intent)*
