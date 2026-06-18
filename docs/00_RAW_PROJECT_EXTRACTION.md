# 00_RAW_PROJECT_EXTRACTION.md
# Smriti — Raw Project Knowledge Extraction
**Extracted from:** Claude conversation (full session)
**Prepared for:** Next AI assistant to continue architecture design
**Date of extraction:** 2026-06-11
**Status:** Raw extraction only — do not treat as finalized architecture

---

## 1. PROJECT IDENTITY

| Field | Value |
|-------|-------|
| Project Name | **Smriti** (स्मृति) |
| Sanskrit meaning | "that which is remembered" / "living memory" — compiled knowledge built from raw experience |
| Alternate name used in chat | DX42 Knowledge Brain |
| Author/User handle | dx42 |
| Current phase | Phase 0 — vault restructured, no scripts, no templates yet |
| Project type | Personal cognitive operating system |
| Tagline candidates | "Your knowledge, compiled." / "Living Memory" / "The memory that grows while you sleep." |

---

## 2. ORIGINAL PROBLEM BEING SOLVED

### What existing systems fail at:
- Note-taking apps (Notion, Obsidian vanilla, Evernote) optimize for **storage not thinking**
- Standard RAG systems are stateless — every query starts from zero, no memory of past queries
- Generic AI (ChatGPT, Claude, Perplexity) knows everything about the world but nothing personal about the user
- No existing system implements all 5 human knowledge types AND all 7 memory processes simultaneously
- Existing systems feel "static" — they do not change without explicit user action
- No system learns from user corrections or adapts to user vocabulary

### Core thesis:
> A 1.5B model fine-tuned on one person's knowledge patterns will give better answers about that person's life and learning than GPT-4, which knows nothing personal about them.

---

## 3. TARGET USER

- **Primary:** dx42 (the conversation participant) — developer/student building this for personal use
- **Secondary:** Technical users who can self-host and run Python scripts
- **Future (open source):** Anyone with a similar profile — developer, learner, knowledge worker
- **Not targeting:** Non-technical users (at least not in v1)

---

## 4. MAIN GOAL

Build a **Cognitive Operating System** that:
1. Captures knowledge across all 5 human knowledge types
2. Implements all 7 core memory processes automatically
3. Gets smarter every night without user action (nightly consolidation)
4. Learns user patterns, vocabulary, and corrections
5. Connects external data sources as "senses"
6. Runs 90%+ locally with zero privacy compromise
7. Costs less than $3/month
8. Lasts 100 years because its foundation is plain text (Markdown)
9. Works as both a personal second brain AND a memory substrate for AI agents

---

## 5. PSYCHOLOGICAL GROUNDING

### 5 Knowledge Types (fully mapped to system components):

| Type | Meaning | System Component |
|------|---------|-----------------|
| Declarative | Knowing that (facts) | Knowledge notes + Wiki |
| Procedural | Knowing how (skills) | Experiment notes + Git connector |
| Episodic | Knowing when/where | Daily notes + Memory notes + context field |
| Conceptual | Knowing why (deep understanding) | Wiki articles + Connection notes + context field |
| Metacognitive | Knowing about knowing | Compilation logs + Weekly digests + Schema snapshots |

### 7 Memory Processes (fully mapped):

| Process | System Implementation |
|---------|----------------------|
| Encoding | Note creation + YAML auto-fill + embedding generation |
| Consolidation | Nightly consolidation engine (3am run) |
| Retrieval/Reconstruction | 7-source reconstruction layer on every query |
| Forgetting Curve | Strength score decay algorithm (Ebbinghaus) |
| Spaced Repetition | review_due field from strength score |
| Association Forming | Co-occurrence tracking (Hebbian learning) |
| Schema Building | Schema evolution snapshots per domain/lang/topic |

### Additional processes:
- Interference/Contradiction Detection → contradiction_detector.py
- UltraThink Loop → weekly deep graph analysis (analog to REM sleep)
- Future Awareness Layer → weekly learning forecast

---

## 6. COMPLETE FEATURE LIST

### 6.1 YAML Metadata System

**Auto-generated fields (Templater or Python):**
- `id` — prefix + timestamp (e.g., `nt-20260503110642`)
- `title` — from filename
- `date`, `time`, `day` — creation timestamp
- `template_version` — schema version tracking
- `author` — default `dx`, changes to `AI` or `dx+AI`
- `branch` — folder path (for external tools)
- `parent` — nearest idx- note in same folder, same lang
- `domain` — auto from folder map
- `lang` — auto from folder map
- `strength` — default 0.7 (forgetting curve)
- `access_count` — default 0
- `compiled` — default false
- `obsolete` — default false
- `has_contradiction` — default false

**AI-generated fields (Text Generator / Python):**
- `summary` — one precise sentence (AI generates, human approves)
- `keywords` — 5-15 specific technical terms (AI extracts, human appends)
- `tags` — max 4 suggestions (AI suggests, human verifies)

**Human-only fields (never automated):**
- `topic` — specific concept within subject
- `context` — raw internal monologue while learning
- `connects_to` — non-obvious cross-domain insights
- `difficulty` — 1-5 (mandatory before complete)
- `priority` — 1-3 (mandatory before complete)

**System-managed fields:**
- `review_due` — calculated from strength
- `last_accessed` — updated on every access
- `compiled_date`, `compiled_version`, `wiki_article`
- `contradicts` — list of conflicting note IDs
- `schema_cluster` — assigned on first compilation

### 6.2 ID System

```
FORMAT: prefix-YYYYMMDDHHmmss

Prefixes:
nt-   note
idx-  index
wk-   wiki
dly-  daily
rgh-  rough
scr-  scrap
reg-  registry
res-  resource
exp-  experiment
dec-  decision
con-  connection
mem-  memory
log-  compilation-log
prj-  project
```

### 6.3 Note Types

```
note, index, wiki, daily, rough, scrap, registry,
resource, experiment, decision, connection, memory,
roadmap, project, compilation-log, weekly-digest
```

### 6.4 Status Lifecycle

```
Notes:   draft → review → complete → evergreen → archived
Wiki:    compiled → verified → stale
Rough:   draft → processed → abandoned
Scrap:   unprocessed → processed
Daily:   draft → complete (auto at midnight)
```

### 6.5 Note Lifecycle Rules

- **Daily notes** → auto-complete at midnight or next login
- **Rough (processed)** → auto-archive after 14 days
- **Rough (abandoned)** → auto-delete after 30 days (configurable)
- **Archived notes** → auto-move to Archive folder after 14 days
- **Compiled: false notes** → wiki compilation eligible when complete/evergreen
- **Obsolete: true** → permanently excluded from all compilation and search
- **status: complete or evergreen required** before wiki compilation

### 6.6 YAML Validation Rules

Cannot set `status: complete` or `status: evergreen` if:
- `summary` is empty
- `keywords` is empty
- `difficulty` is empty
- `priority` is empty
- `domain` is empty
- `lang` is empty
- `topic` is empty

### 6.7 Wiki Pipeline

1. `/wiki-compile [lang|all]` command triggered
2. **Pass 1:** Read summaries only → LLM selects relevant notes (cheap)
3. **Pass 2:** Full content of selected notes sent to LLM
4. LLM compiles encyclopedic article (no first person, no confusion)
5. Context fields from source notes used to add personal insights
6. `compiled: true` set on processed source notes
7. Compilation log generated in natural language (06-Meta/CompilationLogs/)
8. Git commit to wiki repo: `wiki-update: {lang} | {new} new | {updated} updated | {date}`
9. Per-article rollback available via git

**Wiki stale triggers:**
- Source note modified after compilation
- Source note status changed to archived
- New connects_to added to source note

**CLAUDE.md** controls wiki agent behavior (encyclopedic tone, structure rules, cross-linking rules, context field usage).

### 6.8 Cognitive Algorithms

#### Algorithm 1: Nightly Consolidation Engine
- Runs at 3am or on vault close
- Strengthens co-accessed relationship edges
- Applies exponential decay to unused relationships
- Detects schema shifts (new keywords entering domain cluster)
- Recalculates all strength scores
- Updates review_due dates
- Writes consolidation summary to activity log

#### Algorithm 2: Association Engine
- Tracks which notes are retrieved together in queries
- 10 co-retrievals → weak `co_retrieved` relationship (strength 0.3)
- 25 co-retrievals → strengthen to 0.5
- 50 co-retrievals → strong permanent link (0.7)
- Also tracks emotional context (daily note mood × notes modified same day)
- Also tracks git connector co-occurrence

#### Algorithm 3: Schema Evolution Tracker
- Takes snapshot per domain/lang/topic on every wiki compilation
- Records: note_count, keywords distribution, understanding_depth, connects_out
- Depth levels: surface → familiar → working → deep → expert
- Delta between snapshots = intellectual growth (measurable, queryable)

#### Algorithm 4: Forgetting Curve
```
strength_t = strength_0 * e^(-t / τ)
τ base: evergreen=365, complete=90, review=30, draft=14
τ modifiers: connects_to>5 → +50, context filled → +30, wiki exists → +20
Review schedule: strength 1.0 → 30 days, 0.7 → 14 days, 0.5 → 7 days, 0.3 → 3 days
Excluded from default search at strength < 0.05
Accessible in deep research mode
```

#### Algorithm 5: Contradiction Detector
- Triggers on note creation when status → complete
- Embeds summary + keywords
- Finds top 10 semantically similar notes (similarity > 0.75)
- LLM checks each for contradiction
- Flags both notes: `has_contradiction: true`, `contradicts: [id]`
- Resolution options: update / contextualize / supersede / dismiss

#### Algorithm 6: Reconstruction Layer
- Triggered on every AI query
- Sources pulled: wiki article, knowledge notes, schema evolution, association graph neighbors, context fields, connector data, strength/contradiction signals
- Synthesized into single context package for external AI

#### Algorithm 7: UltraThink Loop
- Runs weekly overnight (or manual `/ultrathink`)
- Analyzes entire relationship graph
- Finds: weak clusters, strong hubs, isolated notes, contradiction chains, missing bridges
- Generates report in 06-Meta/UltraThink/
- Suggests actions — NEVER auto-executes without human approval

#### Algorithm 8: Future Awareness Layer
- Weekly generation of Learning-Forecast.md in 06-Meta/
- Based on: schema snapshots, forgetting curve, git gaps, velocity data, connects_to patterns, query history
- Sections: MOMENTUM, ATTENTION NEEDED, NATURAL NEXT STEPS, KNOWLEDGE GAPS, PREDICTED WIKI READINESS, UPCOMING REVIEWS

### 6.9 Cognitive Layer (Personal LLM Orchestrator)

- **Model size:** 7-8B parameters
- **Base model:** Qwen2.5 7B (recommended) or Llama 3.1 8B / Mistral 7B
- **Phase 1 (day 1):** RAG-augmented (no fine-tuning, reads patterns.json/corrections.json)
- **Phase 2 (month 6+):** LoRA fine-tune on 2000+ collected interaction pairs
- **Location:** ~/.smriti/models/cognitive/
- **Function:** sits between user and external AI — routes, assembles context, applies personal patterns

**On every query:**
1. Classify intent (reference / personal / behavioral / future)
2. Determine retrieval strategy
3. Check connector relevance
4. Summary-first context assembly (two-pass)
5. Apply personal patterns from vocabulary.json + patterns.json
6. Select response style (your/simple/professional/auto)
7. Package for external AI
8. Post-process: verify vs vault, flag contradictions, log training data

**AI Learning Loop:**
- Corrections captured → corrections.json → AI reads before next operation
- Vocabulary learned → vocabulary.json
- Behavioral patterns → patterns.json
- Quarterly fine-tune on collected data
- Two-speed learning: fast (context files, immediate) + slow (model fine-tune, quarterly)

**Response Styles:**
- `YOUR_LANGUAGE` — your terminology, references your notes, casual
- `SIMPLER_LANGUAGE` — explains from scratch, good analogies
- `PROFESSIONAL_LANGUAGE` — formal, precise, citable
- `AUTO_DETECT` — reads query tone, matches style

### 6.10 Connectors (Sensory Layer)

**Core principle:** Connectors are senses, not databases. Triggered by relevance. Not streaming.

**Protocol:** MCP (Model Context Protocol) standard for all connectors.

**Connector states:**
- `connected_live` — real-time queries
- `connected_cached` — using snapshot
- `disconnected` — snapshot only (decays over time)
- `historical_only` — deep research mode only

**Planned connectors:**
| Connector | Data Extracted | Privacy Level |
|-----------|---------------|---------------|
| GitHub/Git | Commit history, file changes, PR descriptions, activity patterns | Low risk |
| Spotify | Track metadata, BPM, energy, listening history (no audio) | Low risk |
| Browser history | Search queries (categorized), domains, time patterns | Medium risk |
| Banking/Financial | Category totals only, subscription detection, trends (NOT transactions) | High risk — local only |
| YouTube Studio | Video performance, retention curves, CTR, traffic sources | Low risk |
| Fitness trackers | Steps, sleep, HRV, workouts | Medium risk |
| WhatsApp/Messaging | Metadata ONLY — frequency, timing (NEVER message content) | High risk |

**Deferred to Phase 3+** — not in MVP.

### 6.11 dx42-search (Perplexity Clone)

- Hybrid vault + web search
- SearXNG (self-hosted Docker) for web component
- Intent detection routing (vault_only / web_only / hybrid)
- [WIKI] [NOTE] [WEB] citation labels in answers
- **Search-to-Note feature:** deep multi-turn conversation auto-generates knowledge note in vault
- Vault only / Web only / Hybrid modes selectable
- Config: ~/.smriti/vaults/dx42-vault/Brain/Projects/dx42-search/config.json
- Code lives: 04-Output/CodeProjects/dx42-search/

### 6.12 Panel Plugin Features

**Display modes:**
- Side panel (like Obsidian Outline panel)
- Full tab preview mode (structured dashboard)

**Panel sections:**
- Inbox (scan, triage, archive overdue, derive note, quick create, stats)
- Notes (fill YAML, generate summary/keywords, suggest tags, tree index, highlight keywords, health score, mark complete/evergreen, split note, context nudge, relationship navigator)
- Wiki (status, compile, update, query, view log, diff, rollback, verify, knowledge gaps, compilation confidence)
- Cognitive (consolidate, ultrathink, schema history, association map, contradiction scan, forgetting report, future forecast, learning velocity)
- Search (search vault, AI query, dx42-search, history, response style selector)
- Index (explorer, orphan finder, health, tree view)
- Vault Health (full scan, quick scan, conflict finder, export CSV, embed new notes, broken link detector)
- Benchmarks (weekly scorecard, cost report, regression log, improvement trend)
- Settings (custom commands, auto-archive days, auto-delete days, keyword style, LLM provider, prefer local, wiki auto-commit, embedding model, template version)

**Always visible:**
- [+ Daily] [+ Note] [+ Rough] [+ Scrap] [Refresh] [Stats toggle]

**Color system:**
- idx- notes: red (level 0) → orange (level 1) → yellow (level 2)
- wiki notes: blue
- daily notes: green
- rough/scrap: grey
- status overlays: evergreen = star symbol, stale wiki = warning triangle

### 6.13 Installer (Single Command)

**Goal:** One command sets up ~95% of the system. 3 manual steps remain.

```bash
# Mac/Linux
curl -fsSL https://raw.githubusercontent.com/dx42/smriti/main/install.sh | bash

# Windows
iwr -useb https://raw.githubusercontent.com/dx42/smriti/main/install.ps1 | iex

# Universal Python
python -c "$(curl -fsSL https://raw.githubusercontent.com/dx42/smriti/main/init.py)"
```

**What installer automates:**
- Creates ~/.smriti/ full structure
- Creates vault folder structure
- Creates all template .md files
- Writes Brain/ config files
- Initializes SQLite databases (schema)
- Writes .obsidian/ settings (plugin list, Templater config)
- Installs Python dependencies
- Pulls Ollama models (nomic-embed-text)
- Creates start.sh

**What cannot be automated (3 steps):**
1. Open Obsidian → click "Install plugins" (one click)
2. Add Anthropic API key to Text Generator settings (one paste)
3. Optionally: configure start on system login

### 6.14 Benchmarking System

**4 Dimensions:**
1. **Quality** — Retrieval P@1 (target >0.85), Answer factual accuracy (target >8.0/10), Personal relevance (target >7.5/10), Personal accuracy test (target >0.70 at 6 months)
2. **Performance** — search_hybrid p50 <800ms, wiki_compile_single <60s, cognitive_layer_route <200ms, consolidation <5min
3. **Efficiency** — monthly API cost <$3, local operation % >70%, LLM calls per note-fill = 1 (single pass)
4. **Improvement** — North Star Metric: `answer_better_than_previous` (improved / same / worse), target improved% growing each month

**Weekly scorecard** stored in 06-Meta/Benchmarks/weekly-scorecard.json

**Cognitive layer A/B test:** Every 10th query runs with and without cognitive layer. Value score = quality_diff / cost_diff, target >2.0.

---

## 7. ARCHITECTURE: THE EIGHT LAYERS

```
LAYER 0: EXTERNAL WORLD (Connectors / Sensory)
LAYER 1: PHYSICAL (Markdown + Git — the immortal layer)
LAYER 2: METADATA (SQLite vault.db — relational)
LAYER 3: SEMANTIC (embeddings.db — vector search via sqlite-vec)
LAYER 4: COMPILED + VERSION CONTROL (07-Wiki + git)
LAYER 5: BEHAVIORAL (daily notes + patterns files)
LAYER 6: INTELLIGENCE (cognitive algorithms — Python scripts)
LAYER 7: COGNITIVE LAYER (personal fine-tuned LLM orchestrator)
+ EXTERNAL AI (Claude/GPT/Ollama — world knowledge)
```

---

## 8. FOLDER STRUCTURES

### 8.1 Obsidian Vault (dx42-vault/)

```
dx42-vault/
├── .obsidianignore
├── 00 - Inbox/
│   ├── 00 - Rough/
│   ├── 01 - Scrap/
│   ├── 02 - Clippings/
│   └── 03 - Phone/
├── 01 - Knowledge/
│   ├── Code/ (C, Cpp, Python, Rust, JavaScript, HtmlCSS, Linux, Git, Docker, WebTheory, Binary, Topics)
│   ├── ComputerScience/ (Hardware, CompOrg, OS, Algorithms, Networks)
│   ├── AI-ML/
│   ├── Maths/ (Statistics)
│   ├── Science/ (Physics, Chemistry, Biology, Neuro)
│   ├── Philosophy/
│   ├── Psychology/
│   ├── Business/ (Ecom, Marketing, Finance)
│   ├── Design/ (Gimp, UI, Figma, Motion)
│   ├── English/
│   ├── Environment/
│   ├── Management/
│   ├── History/ (India, Tech)
│   ├── Law/ (India)
│   ├── Books/
│   └── Resources/ (Tools, References, Links, Snippets)
├── 02 - Active/
│   ├── College/
│   ├── Goals/
│   ├── Decisions/
│   └── Projects/
│       ├── Coding/ (Cpp, Python, Website)
│       └── ContentCreation/ (GeoVideo, RumiCat, notdgx)
├── 03 - Self/
│   ├── Journal/ (Daily, Weekly)
│   ├── Identity/
│   ├── Habits/
│   ├── Health/
│   ├── Finance/
│   ├── Relationships/
│   ├── Preferences/ (Music, Reading, Food, Entertainment, Setup, Travel, Curated)
│   └── Memories/
├── 04 - Output/
│   ├── ContentCreation/
│   ├── Writing/
│   ├── CodeProjects/
│   └── Achievements/
├── 05 - System/
│   ├── Templates/ (T - Note.md, T - Daily.md, T - Rough.md, T - Scrap.md, T - Index.md, T - Wiki.md, etc.)
│   ├── Assets/ (PastedImages)
│   ├── Canvas/
│   ├── Excalidraw/
│   ├── Brain/
│   │   ├── config.json       ← points to ~/.smriti
│   │   ├── SKILL.md          ← AI entry point
│   │   ├── Agents/
│   │   ├── Skills/
│   │   ├── Commands/
│   │   │   └── commands.json
│   │   └── Patterns/
│   │       ├── corrections.json
│   │       ├── vocabulary.json
│   │       ├── preferences.json
│   │       └── patterns.json
│   └── Prompts/
│       ├── LLM/
│       ├── Research/
│       └── Writing/
├── 06 - Meta/
│   ├── Vault-Index.md
│   ├── Vault-Manual.md
│   ├── Structure.md
│   ├── Changelog.md
│   ├── Query-Guide.md
│   ├── FAQ.md
│   ├── Learning-Forecast.md
│   ├── Activity-Log.md
│   ├── CompilationLogs/
│   ├── UltraThink/
│   └── Benchmarks/
├── 07 - Wiki/                ← separate git repo
│   ├── _Master-Index.md
│   ├── CLAUDE.md
│   └── [mirrors Knowledge structure]
└── 08 - Archive/
    ├── Knowledge/
    ├── Active/
    ├── Self/
    └── Output/
```

### 8.2 ~/.smriti/ (System — outside vault)

```
~/.smriti/
├── VERSION
├── README.md
├── start.sh / stop.sh
├── requirements.txt
├── setup.py
├── bin/
│   ├── smriti              ← main CLI entry point (Python Click)
│   └── smriti-server
├── server/
│   ├── main.py             ← FastAPI app init
│   ├── middleware/
│   └── routes/
│       ├── vault.py        ← /vault/*
│       ├── notes.py        ← /note/*
│       ├── wiki.py         ← /wiki/*
│       ├── search.py       ← /search/*
│       ├── cognitive.py    ← /cognitive/*
│       ├── connectors.py   ← /connectors/*
│       ├── benchmarks.py   ← /benchmarks/*
│       └── stats.py        ← /stats
├── scripts/
│   ├── core/
│   │   ├── vault_scan.py
│   │   ├── wiki_compiler.py
│   │   ├── embeddings.py
│   │   └── search.py
│   ├── cognitive/
│   │   ├── consolidation.py
│   │   ├── forgetting_curve.py
│   │   ├── schema_tracker.py
│   │   ├── contradiction.py
│   │   ├── association.py
│   │   ├── reconstruction.py
│   │   ├── ultrathink.py
│   │   └── future_awareness.py
│   ├── notes/
│   │   ├── yaml_fill.py
│   │   ├── tree_index.py
│   │   ├── keyword_highlight.py
│   │   ├── note_health.py
│   │   └── note_split.py
│   ├── connectors/
│   │   ├── connector_base.py
│   │   ├── github_connector.py
│   │   ├── spotify_connector.py
│   │   ├── browser_connector.py
│   │   ├── fitness_connector.py
│   │   └── finance_connector.py
│   └── utils/
│       ├── frontmatter.py
│       ├── git_utils.py
│       ├── llm_client.py
│       ├── db.py
│       └── embedder.py
├── db/
│   ├── schema/
│   │   ├── vault.sql
│   │   ├── embeddings.sql
│   │   └── wiki_log.sql
│   └── migrations/
├── models/
│   ├── embedding/
│   │   └── nomic-embed-text/
│   └── cognitive/
│       ├── base/
│       │   └── system_prompt.md
│       └── fine-tuned/         ← empty until phase 6
├── agents/
│   ├── global/
│   │   ├── vault-agent.md
│   │   ├── wiki-agent.md
│   │   ├── search-agent.md
│   │   ├── cognitive-agent.md
│   │   ├── note-agent.md
│   │   └── connector-agent.md
│   └── cli/
│       ├── claude-code.json
│       ├── cursor.json
│       ├── aider.json
│       └── custom.json
├── connectors/
│   ├── registry.json
│   ├── active/
│   ├── cached/
│   └── schemas/
├── vaults/
│   └── dx42-vault/
│       ├── config.json
│       ├── benchmarks/
│       ├── training/
│       │   ├── pairs.jsonl
│       │   └── corrections.jsonl
│       └── snapshots/
└── logs/
    ├── server.log
    ├── activity.log
    ├── consolidation.log
    └── error.log
```

---

## 9. DATABASE SCHEMA (Summary)

### vault.db (SQLite)
```sql
notes              -- all YAML fields indexed
relationships      -- from_id, to_id, rel_type, strength, human_defined, created, last_accessed
schema_snapshots   -- domain, lang, topic, date, keywords, depth, connects_out, delta
query_history      -- query, intent, notes_co_accessed, session_id, answer_score
performance_log    -- operation, duration_ms, input_size, db_queries, llm_calls
api_cost_log       -- operation, provider, model, input_tokens, output_tokens, cached_tokens, cost_usd
```

### embeddings.db (sqlite-vec)
```
note vectors: summary + keywords + context embedded (768 dim, nomic-embed-text)
wiki article vectors
asset description vectors
```

### wiki-log.db
```
compilations: date, lang, notes_processed, articles_created, git_commit, log_note_path
```

### Key relationship types:
```
connects_to, same_topic, co_retrieved, co_modified, compiled_from,
git_connected, contradicts, emotionally_linked, evolved_from, parent_of
```

---

## 10. API ENDPOINTS (FastAPI localhost:7823)

```
GET  /vault/scan                  full scan
GET  /vault/scan/incremental
GET  /vault/stats
GET  /vault/health
GET  /vault/conflicts

POST /note/fill                   single-pass YAML fill
POST /note/summary
POST /note/keywords
POST /note/tags
POST /note/tree
GET  /note/health
GET  /note/review-queue

GET  /wiki/status
POST /wiki/compile                body: {lang}
POST /wiki/update                 body: {lang}
POST /wiki/query                  body: {question}
GET  /wiki/gaps
GET  /wiki/log

GET  /search                      ?q=query
GET  /search/wiki
GET  /search/notes
GET  /search/history

POST /cognitive/consolidate
POST /cognitive/ultrathink
GET  /cognitive/forecast
GET  /cognitive/schema/{lang}
GET  /cognitive/associations/{id}

GET  /stats
GET  /health
```

---

## 11. CLI COMMANDS (smriti CLI)

```
smriti vault scan [--incremental|--health]
smriti vault refresh
smriti vault export
smriti vault stats
smriti vault conflicts

smriti note create [--domain --lang --topic]
smriti note fill [filepath|current]
smriti note fill --batch [folder]
smriti note summary [filepath]
smriti note keywords [filepath]
smriti note tags [filepath]
smriti note tree [filepath]
smriti note tree --ai [filepath]
smriti note health [filepath]
smriti note derive [inbox-path] --target [index]
smriti note split [filepath]

smriti wiki status
smriti wiki compile [lang|all]
smriti wiki update [lang|all]
smriti wiki query [question]
smriti wiki verify [article|all]
smriti wiki diff [article]
smriti wiki rollback [article]
smriti wiki gaps
smriti wiki log [lang] [date-range]

smriti search [query] [--wiki-only|--notes-only|--semantic]
smriti search --filter domain:X lang:Y status:Z [query]
smriti search --history
smriti dx42-search [query] [--vault|--web|--hybrid]

smriti consolidate [now|schedule]
smriti ultrathink
smriti schema-snapshot [domain]
smriti schema-history [domain]
smriti association-map [note]
smriti contradiction-scan
smriti forgetting-report
smriti future-forecast

smriti daily-new
smriti daily-review [--week|--month]

smriti benchmark-run [weekly|full]
smriti cost-report [period]

smriti training-collect
smriti training-evaluate
smriti training-run
smriti training-compare
```

---

## 12. INTERACTION MODEL

### Three Surfaces, One Backend:

```
SURFACE 1: Human via Obsidian Panel
  Button click → TypeScript plugin
              → HTTP fetch → localhost:7823
              → FastAPI route → Python function
              → JSON result → panel renders

SURFACE 2: Human/AI via CLI
  smriti [command] [args]
              → Python Click CLI (bin/smriti)
              → same Python function OR routes to server
              → prints/returns result

SURFACE 3: AI Agent via SKILL.md
  Claude Code / any AI reads Brain/SKILL.md
              → understands available commands
              → executes smriti CLI commands
              → parses JSON results
              → answers user
```

### Agent Routing Flow:
```
Agent reads ~/.smriti/agents/cli/claude-code.json
  → entry_point: Brain/SKILL.md
  → api: localhost:7823
  → cli: smriti
  → vault: ~/Documents/dx42-vault
  → commands list
```

---

## 13. TECH STACK

### Core:
| Component | Technology |
|-----------|-----------|
| Primary UI | Obsidian |
| Note storage | Markdown (.md) + YAML frontmatter |
| Version control (wiki) | Git (separate repo) |
| Backend server | Python 3.11+ + FastAPI |
| CLI | Python Click |
| Metadata DB | SQLite 3 |
| Vector search | sqlite-vec extension |
| Local LLM runner | Ollama |
| Cognitive layer base | Qwen2.5 7B |
| Embeddings | nomic-embed-text (768 dim) |
| Vision (assets) | LLaVA via Ollama |
| Voice transcription | Whisper.cpp |
| External AI fallback | Anthropic API (Claude Sonnet) |
| Web search | SearXNG (self-hosted Docker) |
| Obsidian plugin | TypeScript / Node.js |

### Obsidian Plugins Required:
| Plugin | Purpose | Critical? |
|--------|---------|-----------|
| Templater | Template automation, auto-ID | Yes |
| Dataview | YAML queries | Yes |
| Text Generator | AI field generation | Yes |
| Metadata Menu | Dropdown field selection | Recommended |
| Obsidian Git | Wiki repo sync | Recommended |

### Python Libraries:
- `python-frontmatter` — YAML parsing
- `fastapi` + `uvicorn` — HTTP server
- `sqlite3` (stdlib) — database
- `watchdog` — filesystem watching (PAKA)
- `pathlib` (stdlib) — file operations
- `asyncio` (stdlib) — parallel processing
- `httpx` — async HTTP
- `ollama` — local model SDK
- `subprocess` (stdlib) — git operations

### Hardware Requirements:
| Tier | Specs | Capability |
|------|-------|-----------|
| Minimum | 8GB RAM, no GPU | Local embeddings only, cloud AI |
| Recommended | 16GB RAM, RTX 3060+ | Full local 7B cognitive layer |
| Optimal | 32GB RAM, RTX 4090 | Faster inference, 13B possible |

---

## 14. NAMING CONVENTIONS

```
Index notes:    "00 - DomainName"  (keeps at top, idx- prefix in id)
Sub-indexes:    "0N - TopicName"   (01-09 range)
Knowledge notes: Domain-Topic      (e.g., Cpp-BinaryFileIO)
Rough notes:    Title-Rough-YYYYMMDD-XXXX
Scrap notes:    Title-Scrap-YYYYMMDD-XXXX
Daily notes:    YYYY-MM-DD
Wiki articles:  topic-subtopic.md  (lowercase-hyphenated)
Registry notes: reg-YYYYMMDDHHMMSS-description

Rule: separator is hyphen (-), never underscore or dot in note name
Rule: max 4 segments per name
Rule: no redundancy (CppNoteCpp → Cpp-Note)
```

---

## 15. TAGS SYSTEM

- Max 4 tags per note
- Tags are **big picture cross-domain themes** only
- NOT duplicates of domain/lang/topic
- AI suggests 1-2 from lang (e.g., `cpp` → suggests `cpp` tag)
- Human verifies and applies

**Valid tag categories:**
- Content format: `algorithm`, `cheatsheet`, `comparison`, `troubleshooting`, `reference`, `mental-model`
- Cross-cutting concerns: `optimization`, `failure-mode`, `abstraction`, `tradeoff`, `hierarchy`, `emergence`, `feedback-loop`, `scale`, `pattern`, `recursion`
- Relationship types: `comparison`, `connection`, `dependency`, `causality`
- Vault flags: `evergreen`, `pillar`, `moc`, `seed`
- Project markers: `proj-website`, `proj-rumicat`, `proj-vault`, `college-sem6`

---

## 16. VERSIONING ROADMAP

| Version | Timeline | Goal |
|---------|----------|------|
| 1.0 | Months 1-3 | Vault structure + wiki + basic Python indexer + daily note habit |
| 2.0 | Months 3-6 | Living system: cognitive algorithms, forgetting curve, schema tracker |
| 3.0 | Months 6-12 | Fine-tuned cognitive layer + dx42-search + first connectors |
| 4.0 | Year 2 | Full connectors + behavioral correlations + PAKA |
| 5.0+ | Year 3+ | Custom visualization app, multi-modal, API layer |

---

## 17. OPEN SOURCE STRATEGY

- Fully open source (all code)
- Personal data NEVER shared
- GitHub: `dx42/smriti` (or `smriti` organization)
- Core always free
- Optional paid: managed fine-tuning, connector hosting, encrypted cloud backup
- Contribution model: community connectors (MCP servers), cognitive algorithms, plugin improvements

---

## 18. KNOWN FLAWS AND LIMITATIONS

| Flaw | Severity | Notes |
|------|----------|-------|
| Cold start (6-12 months to reach potential) | Critical | No shortcut — system needs data |
| Daily note habit dependency | Critical | If habit breaks, behavioral layer dies |
| Context field easily skipped | High | Cannot be automated — requires genuine insight |
| Fine-tuning requires technical skill + GPU | High | Barrier for non-technical users |
| Obsidian UI dependency | Medium | Physical layer is markdown, but UI is Obsidian |
| No real-time processing (batch only) | Medium | Consolidation is nightly not continuous |
| Single-user assumption | Low | No multi-user design |
| No uncertainty representation | Low | Notes treated as equally certain |
| Reconstruction layer expensive at scale | Medium | 7 sources per query, needs optimization at 5000+ notes |
| Fine-tuning model staleness | Medium | Model frozen at training time, new notes need RAG fallback |
| Contradiction false positives at scale | Medium | 5% false positive rate = maintenance burden |

---

## 19. DEFERRED / OUT OF SCOPE FOR MVP

- Connectors (all) — Phase 3+
- Fine-tuning cognitive layer — Phase 6, month 6+
- Custom visualization app (D3.js graph) — Year 2
- PAKA autonomous asset indexer — Phase 5
- Multi-modal support (images, voice, video) — Year 2
- Temporal query UI — Year 2
- Mobile sync — Year 3
- Multi-user / collaboration — Not planned
- Real-time sub-second processing — Long term
- Cross-vault connections — Long term

---

## 20. CURRENT STATUS (dx42's Vault as of Extraction)

```
Vault folder structure:  ✓ Created (matches plan)
Obsidian plugins:        ✗ Not yet configured
Templates:               ✗ Not yet created
Brain/ config:           ✗ Not yet configured
SKILL.md:                ✗ Not yet created
Daily notes:             ✗ ~4 total in 6 months (habit not established)
Knowledge notes YAML:    ✗ Inconsistent, mostly LLM copy-paste
Wiki articles:           ✗ Zero
Python scripts:          ✗ Zero
SQLite DB:               ✗ Zero
Panel plugin:            ✗ Not started
Cognitive layer:         ✗ Not started
Connectors:              ✗ Deferred
```

**Recommended immediate next steps:**
1. Configure Templater with folder templates
2. Create T - Note.md and T - Daily.md (minimum viable templates — 8 fields only)
3. Write 3 sentences as today's daily note — tonight
4. Fix YAML on 5 existing notes per day
5. Only after 30 days of consistent use: begin vault_scan.py

---

## 21. REPEATED THEMES FROM CONVERSATION

- System felt "static" — the biggest recurring complaint → addressed by nightly consolidation engine
- Token cost concern → addressed by single-pass metadata, summary-first compilation, prompt caching, local-first
- Confusion about "where does X go" → addressed by role-based folder structure (not topic-based)
- Over-engineering anxiety → addressed by brutal honesty: "start with 3 sentences tonight"
- Hybrid approach (Templater + Python) → confirmed as correct — Templater for fast dumb fields, Python for intelligent enrichment
- Plain text as immortal foundation → recurring confirmation, non-negotiable
- Privacy as non-negotiable → all sensitive data local only, no cloud sync
- "Smriti" as project name → confirmed after Sanskrit name brainstorm (over Chitta, Spanda, Prajna, Kosha)

---

## 22. ABANDONED OR RECONSIDERED IDEAS

| Idea | Status | Reason |
|------|--------|--------|
| Year-based archive (2025, 2026...) | Abandoned | Breaks topic tree; replaced with status-based archive |
| Single master note listing all notes | Abandoned | Maintenance nightmare at scale; replaced with Dataview live queries |
| Manually maintained index of everything | Abandoned | Use Dataview instead; only curated domain indexes |
| Having `related:` field | Merged | Renamed to `connects_to:` for clarity |
| `connects_to` with relationship field (domain, relationship type) | Simplified | Too complex; relationship lives in `context` prose; `connects_to` is simple wikilink list |
| Branch field as folder path | Kept but reconsidered | Redundant with Dataview `file.folder` inside Obsidian; kept for external Python scripts |
| Putting all Python scripts inside vault | Rejected | Obsidian indexes binaries, causes crashes; moved to ~/.smriti/ |
| Naming folder "Smriti" inside System | Changed | Renamed to "Brain" — Smriti is project name, Brain is folder role |
| Full connector pipeline in MVP | Deferred | Phase 3+ — build brain first, then give it senses |

---

---

## SOURCE BASIS

### Confirmed
- Project name: Smriti (explicitly decided and agreed)
- Vault folder structure (current state verified with tree output)
- ~/.smriti/ as system location (outside vault, Unix convention)
- FastAPI at localhost:7823 as server
- SQLite as metadata database
- sqlite-vec for vector search
- Qwen2.5 7B as cognitive layer base model
- nomic-embed-text as local embedding model
- Hybrid Templater + Python approach
- Plain text markdown as immortal foundation
- Local-first, privacy-first constraints
- Monthly API cost target < $3
- 5 human knowledge types mapped to system components
- 7 memory processes mapped to system components
- 8 YAML fields as minimum viable (id, title, date, type, status, domain, summary, keywords)
- UltraThink loop never auto-executes without human approval
- context field human-only forever
- connects_to field human-only forever
- dx42-search for perplexity clone
- Open source strategy

### Inferred
- Fine-tuning will happen at month 6+ (based on data collection timeline)
- SearXNG for web search (recommended, not explicitly confirmed as final choice)
- Panel plugin in TypeScript (standard for Obsidian plugins, inferred)
- Wiki repo separate from vault repo (implied by git tracking discussion)
- LoRA for fine-tuning (mentioned as efficient/reversible, inferred as preferred method)

### Suggested
- Psychology subfolders (Physics, Chemistry, etc.) within Science
- History, Law, Psychology as top-level Knowledge folders
- 03-Self/Memories/ for significant experiences
- 04-Output/Achievements/ folder
- 02-Active/Decisions/ folder

### Needs Confirmation
- Whether Templater will be fully replaced by Python or kept permanently
- Exact SQLite schema field names and types (only conceptual so far)
- Whether wiki-log.db is separate or part of vault.db
- Whether connector snapshots go in ~/.smriti/vaults/dx42-vault/snapshots/ or elsewhere
- Final SKILL.md format and content
- Whether dx42-search code lives in 04-Output or a separate repository
- Index note creation threshold (conversation said "3rd note triggers index creation" — confirmed?)
- Whether MIS, Binary, Topics folders stay or get dissolved
- Exact Obsidian plugin configuration for Templater folder templates

---

## RECOMMENDED NEXT FILE
`01_CONFIRMED_DECISIONS.md`
