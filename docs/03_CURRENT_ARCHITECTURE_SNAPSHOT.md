# 03_CURRENT_ARCHITECTURE_SNAPSHOT.md
# Smriti — Current Architecture Snapshot
**Extracted from:** Claude conversation (full session)
**Purpose:** Snapshot of architecture as designed — not a redesign
**Date:** 2026-06-11
**Status:** Architecture as designed in conversation. Nothing built yet. Phase 0.

---

> **Important:** This is a snapshot, not a recommendation. It describes the architecture as it exists in the conversation. Weaknesses are documented in `06_ARCHITECTURE_WEAKNESSES.md`. Gaps are in `05_GAP_ANALYSIS.md`.

---

## 1. SYSTEM OVERVIEW

Smriti is a **Cognitive Operating System** built on three distinct physical locations:

```
┌─────────────────────────────────────────────────────────┐
│  LOCATION 1: ~/Documents/dx42-vault/                    │
│  (Obsidian vault — markdown files + small config)       │
├─────────────────────────────────────────────────────────┤
│  LOCATION 2: ~/.smriti/                                 │
│  (System files — Python, databases, models, scripts)   │
├─────────────────────────────────────────────────────────┤
│  LOCATION 3: ~/Documents/dx42-wiki/                     │
│  (Separate git repository — compiled wiki articles)     │
└─────────────────────────────────────────────────────────┘
```

These three locations are linked by `05-System/Brain/config.json` inside the vault, which points to `~/.smriti/` paths.

---

## 2. THE EIGHT LAYERS

The system is organized into 8 layers plus external AI:

```
LAYER 0: CONNECTORS (external data sources — Phase 3+)
LAYER 1: PHYSICAL   (markdown files — immortal foundation)
LAYER 2: METADATA   (vault.db SQLite — relational index)
LAYER 3: SEMANTIC   (embeddings.db — vector search)
LAYER 4: COMPILED   (07-Wiki + git — long-term memory)
LAYER 5: BEHAVIORAL (daily notes + patterns files)
LAYER 6: INTELLIGENCE (cognitive algorithms — Python)
LAYER 7: COGNITIVE LAYER (personal LLM orchestrator)
         + EXTERNAL AI (Claude/GPT/Ollama)
```

Each layer is independent. Failure in one does not cascade to others. The physical layer (Layer 1) works without any other layer.

---

## 3. COMPONENT MAP

```
┌─────────────────────────────────────────────────────────────┐
│                    THREE ENTRY SURFACES                     │
├───────────────────┬──────────────────┬──────────────────────┤
│  Obsidian Panel   │   CLI Terminal   │   AI Agent (any)    │
│  (TypeScript)     │   smriti [cmd]   │   reads SKILL.md    │
│  HTTP fetch       │   Python Click   │   runs smriti CLI   │
└─────────┬─────────┴────────┬─────────┴──────────┬──────────┘
          │                  │                     │
          └──────────────────┼─────────────────────┘
                             │  (all call same Python functions)
                             ▼
┌─────────────────────────────────────────────────────────────┐
│               FastAPI Server — localhost:7823               │
│              server/main.py + server/routes/                │
└──────────────────────────┬──────────────────────────────────┘
                           │
          ┌────────────────┼────────────────┐
          ▼                ▼                ▼
┌──────────────┐  ┌──────────────┐  ┌──────────────┐
│   scripts/   │  │   scripts/   │  │   scripts/   │
│    core/     │  │  cognitive/  │  │    notes/    │
│ vault_scan   │  │consolidation │  │  yaml_fill   │
│ wiki_compile │  │ forgetting   │  │  tree_index  │
│ embeddings   │  │ schema_track │  │  note_health │
│ search       │  │contradiction │  │  note_split  │
└──────┬───────┘  │ association  │  └──────────────┘
       │          │reconstruction│
       │          │ ultrathink   │
       │          │future_aware  │
       │          └──────────────┘
       │
       ▼
┌─────────────────────────────────────────────────────────────┐
│                        DATA LAYER                           │
├────────────────────┬────────────────────┬───────────────────┤
│    vault.db        │   embeddings.db    │   wiki-log.db     │
│  (SQLite — meta)   │ (sqlite-vec — vec) │ (compile history) │
│  notes table       │  note vectors      │ compilations      │
│  relationships     │  wiki vectors      │ timestamps        │
│  schema_snapshots  │  asset vectors     │                   │
│  query_history     │                    │                   │
│  performance_log   │                    │                   │
│  api_cost_log      │                    │                   │
└────────────────────┴────────────────────┴───────────────────┘
       │
       ▼
┌─────────────────────────────────────────────────────────────┐
│                     VAULT FILES                             │
│  ~/Documents/dx42-vault/**/*.md                             │
│  Plain markdown + YAML frontmatter                          │
│  The only layer that lasts 100 years                        │
└─────────────────────────────────────────────────────────────┘
```

---

## 4. COMPONENT RESPONSIBILITIES

### 4.1 Obsidian Panel Plugin (TypeScript)

**Responsibility:** UI only. No computation. No business logic.

```
What it does:
- Renders panel in Obsidian right sidebar
- Shows stats, buttons, search inputs
- Sends HTTP requests to localhost:7823
- Renders JSON responses from server
- Reads Brain/config.json for server URL

What it does NOT do:
- No direct file access
- No database queries
- No LLM calls
- No Python execution
```

**Key files:**
```
.obsidian/plugins/smriti-panel/
  main.ts        ← plugin entry point
  panel.ts       ← panel view rendering
  api.ts         ← HTTP client to backend
  styles.css     ← panel styles
```

---

### 4.2 FastAPI Server (Python)

**Responsibility:** HTTP interface. Routes requests to Python scripts. Returns JSON.

```
What it does:
- Listens on localhost:7823
- Routes all HTTP requests to appropriate Python functions
- Returns structured JSON responses
- Logs all requests to server.log

What it does NOT do:
- No business logic (delegated to scripts/)
- No direct database writes (delegated to scripts/)
- No LLM calls directly (delegated to llm_client.py)
```

**Route map:**
```
/vault/*        → scripts/core/vault_scan.py
/note/*         → scripts/notes/*.py
/wiki/*         → scripts/core/wiki_compiler.py
/search/*       → scripts/core/search.py
/cognitive/*    → scripts/cognitive/*.py
/connectors/*   → scripts/connectors/*.py
/benchmarks/*   → benchmark-specific scripts
/stats          → aggregates from vault.db
/health         → server + DB + model status
```

---

### 4.3 smriti CLI (Python Click)

**Responsibility:** Terminal interface. Calls same Python functions as server.

```
~/.smriti/bin/smriti [command] [subcommand] [args]

Examples:
  smriti vault scan
  smriti wiki compile cpp
  smriti search "how does seekg work"
  smriti note fill current
  smriti consolidate now
```

**Architecture:** Python Click app. Each command imports and calls the same functions used by server routes. No duplication of business logic.

---

### 4.4 vault_scan.py

**Responsibility:** Vault indexer. Maintains vault.db as accurate reflection of all .md files.

```
Input:  vault folder path (from config.json)
Output: updated vault.db (notes table)

Process:
1. Walk all .md files recursively
2. For each file: compute MD5 hash
3. Compare hash to stored hash in vault.db
4. If changed or new: parse YAML frontmatter
5. Upsert into notes table
6. For deleted files: mark as missing or remove
7. Return scan summary

Modes:
- full: process all files regardless of hash
- incremental: skip unchanged files (fast)
- health: report only, no DB writes
```

---

### 4.5 wiki_compiler.py

**Responsibility:** Compiles knowledge notes into wiki articles via two-pass LLM approach.

```
Input:  lang parameter (or 'all'), vault.db, source notes
Output: wiki .md articles in 07-Wiki/, updated vault.db, git commit

Process (two-pass):
Pass 1: SELECT summary FROM notes
        WHERE compiled=false AND status IN ('complete','evergreen')
        AND lang={lang}
        → send summaries to LLM for relevance selection

Pass 2: Read full content of selected notes
        → LLM compiles wiki article
        → incorporates context fields
        → cross-links to related wiki articles

Post-process:
- Write article to 07-Wiki/
- Set compiled=true, compiled_date, wiki_article on source notes
- Generate compilation log note
- Git commit wiki repo
- Update wiki-log.db
```

---

### 4.6 embeddings.py

**Responsibility:** Generates and maintains vector embeddings for semantic search.

```
Input:  notes from vault.db without embeddings
Output: updated embeddings.db (sqlite-vec)

Embeds:
- summary field (primary)
- keywords array (secondary)
- context field (personal signal)
- title (tertiary)

NOT embedded (too expensive or not useful):
- full note body
- raw connector data
- daily note body

Uses: nomic-embed-text via Ollama (local, free, offline)
Dimensions: 768
Updates: on note creation, on summary/keywords change
```

---

### 4.7 search.py

**Responsibility:** Hybrid search combining keyword and semantic search.

```
Input:  query string + filters
Output: ranked results with source labels [WIKI] [NOTE] [DAILY]

Process:
1. Keyword search via SQLite FTS5 on notes table
2. Semantic search via sqlite-vec on embeddings.db
3. Combine scores: (keyword * 0.4) + (semantic * 0.6)
4. Apply filters: domain, lang, topic, status, type, strength threshold
5. Default exclusions: obsolete=true, strength<0.05, type IN (rough,scrap), status=archived
6. Rank and return top N results
7. Log co-accessed notes to query_history table
```

---

### 4.8 consolidation.py

**Responsibility:** Nightly processing engine. The "sleep" of the system.

```
Trigger: 3am cron job OR vault close event
Input:   query_history (today), vault.db, all notes

Process:
1. Load today's query history → find co-accessed note pairs
2. Increment strength on co-accessed relationship edges
3. Apply exponential decay to all unused edges:
   strength = strength * e^(-days_since_access / τ)
4. Detect schema shifts (keyword distribution changes)
5. Recalculate all note strength scores (forgetting curve)
6. Update review_due dates for all notes
7. Write consolidation summary to activity.log

τ values by status:
  evergreen: 365 days
  complete: 90 days
  review: 30 days
  draft: 14 days
```

---

### 4.9 contradiction.py

**Responsibility:** Detects semantic conflicts between knowledge notes.

```
Trigger: note status changes to 'complete'
Input:   new/updated note, all notes with embeddings

Process:
1. Embed new note summary + keywords
2. Find top 10 semantically similar notes (cosine similarity > 0.75)
3. For each similar note: LLM check for contradiction
   - Prompt: "Do Note A and Note B make contradictory claims? YES/NO + reason"
4. If contradiction found:
   - Set has_contradiction=true on both notes
   - Add each other's IDs to contradicts[] array
   - Panel badge shows contradiction count

Resolution (human-driven):
  update / contextualize / supersede / dismiss
```

---

### 4.10 cognitive_layer.py

**Responsibility:** Personal LLM orchestrator. Sits between user and external AI.

```
Input:  raw user query
Output: assembled context package for external AI

Process:
1. Read corrections.json, vocabulary.json, patterns.json
2. Classify query intent:
   reference | personal | behavioral | future
3. Determine retrieval strategy based on intent
4. Check connector relevance (if connectors active)
5. Two-pass context assembly:
   - Pass 1: retrieve summaries (cheap)
   - Pass 2: retrieve full content of top matches
6. Apply personal vocabulary from vocabulary.json
7. Select response style (auto/your/simple/professional)
8. Package context as structured JSON for external AI
9. Post-process: log interaction, update co-occurrence, verify against vault
10. Capture training pair for future fine-tuning

Phase 1: RAG-augmented (no model weights — reads context files)
Phase 6+: Fine-tuned weights in models/cognitive/fine-tuned/
```

---

### 4.11 llm_client.py

**Responsibility:** Unified LLM interface. Routes to local or cloud based on availability and cost.

```
Local providers (prefer first):
  Ollama → Qwen2.5 7B (cognitive layer)
  Ollama → nomic-embed-text (embeddings)
  Ollama → LLaVA (vision)
  Whisper.cpp (transcription)

Cloud providers (fallback):
  Anthropic API → Claude (synthesis, complex tasks)

Routing logic:
  1. Is local Ollama running?
  2. Is query complexity within local model capability?
  3. If yes to both → local
  4. Otherwise → cloud (with prompt caching enabled)

Cost tracking:
  All cloud calls → api_cost_log table
  Local calls → $0 tracked for cost reporting
```

---

### 4.12 Brain/ Config Layer (inside vault)

**Responsibility:** Bridge between vault and ~/.smriti/. Small files, human-readable.

```
05-System/Brain/
├── config.json          ← points to ~/.smriti/ paths and server URL
├── SKILL.md             ← universal AI entry point (any CLI reads this)
├── Agents/              ← markdown instruction files per agent role
│   ├── vault-agent.md
│   ├── wiki-agent.md
│   ├── search-agent.md
│   └── CLAUDE.md        ← wiki compilation rules
├── Skills/              ← skill definitions for AI CLIs
├── Commands/
│   └── commands.json    ← complete command reference
└── Patterns/            ← AI learning files (small JSON)
    ├── corrections.json ← human corrections to AI output
    ├── vocabulary.json  ← personal terminology
    ├── preferences.json ← observed preferences
    └── patterns.json    ← behavioral patterns
```

---

## 5. DATA FLOW

### 5.1 Note Creation Flow

```
User creates note in Obsidian
        │
        ▼ (Templater fires immediately)
Templater fills: id, title, date, time, day,
                 branch, template_version, author,
                 type, status, strength (0.7), compiled (false)
        │
        ▼ (note saved)
Obsidian plugin detects save event
        │
        ▼ (HTTP call to backend)
POST /note/process {filepath}
        │
        ▼
yaml_fill.py (single LLM call):
  - generates summary
  - extracts keywords
  - suggests tags
  - detects domain/lang from folder map
  - finds parent (nearest idx- note, same lang)
        │
        ▼ (returns JSON for human review)
Panel shows: "Review generated metadata"
        │
        ▼ (human approves/edits)
YAML written back to note file
        │
        ▼ (async, after approval)
embeddings.py: generates vector for summary+keywords+context
vault.db: upserts note record
        │
        ▼ (if status → complete)
contradiction.py: checks for conflicts with existing notes
```

---

### 5.2 Query Flow

```
User asks question (panel / CLI / AI agent)
        │
        ▼
cognitive_layer.py:
  1. Read corrections.json, vocabulary.json
  2. Classify intent
  3. Determine sources
  4. Pass 1: retrieve summaries from vault.db
  5. Pass 2: retrieve full content of top matches
  6. Check connector cache if active
  7. Assemble context JSON
        │
        ▼
External AI (Claude / Ollama):
  Receives pre-assembled personal context
  Generates answer
  Returns to cognitive_layer.py
        │
        ▼
cognitive_layer.py post-processing:
  - Log interaction to query_history table
  - Log as training pair to pairs.jsonl
  - Update access_count and last_accessed on retrieved notes
  - Update co-occurrence data for association engine
  - Apply vocabulary.json to format response
        │
        ▼
Response with [WIKI] [NOTE] citations returned to user
```

---

### 5.3 Nightly Consolidation Flow

```
3am (or vault close)
        │
        ▼
consolidation.py runs:
  1. Load today's query_history
  2. Find co-accessed note pairs
  3. Strengthen relationship edges
  4. Apply decay to unused edges
  5. Detect schema shifts → create snapshots
  6. Recalculate all strength scores
  7. Update review_due dates
  8. Write summary to activity.log
        │
        ▼
forgetting_curve.py:
  Update strength field in vault.db for all notes
  Update review_due field
  Flag notes below threshold for review queue
        │
        ▼
future_awareness.py (weekly only):
  Analyze patterns
  Generate Learning-Forecast.md in 06-Meta/
```

---

### 5.4 Wiki Compilation Flow

```
User runs /wiki-compile cpp
        │
        ▼
wiki_compiler.py:
  1. Query vault.db:
     SELECT * FROM notes
     WHERE compiled=false
     AND status IN ('complete','evergreen')
     AND lang='cpp'
  
  2. PASS 1 (summaries only):
     Send summaries to LLM
     "Which of these are relevant to compiling
      binary-file-io article?"
     → Returns list of relevant note IDs
  
  3. PASS 2 (full content):
     Read full content of selected notes
     Including context fields
     Send to wiki agent with CLAUDE.md instructions
     → Returns wiki article markdown
  
  4. Write article to 07-Wiki/Code/Cpp/
  5. Update source notes: compiled=true, compiled_date, wiki_article
  6. Update _index.md for cpp domain
  7. Generate compilation log note in 06-Meta/CompilationLogs/
  8. Git commit to wiki repo
  9. Append to wiki-log.db
        │
        ▼
contradiction.py:
  Check new wiki article against existing wiki articles
        │
        ▼
embeddings.py:
  Generate vector for new wiki article
```

---

## 6. API BOUNDARIES

### 6.1 External API Boundaries

| Boundary | Protocol | Direction | Auth |
|----------|----------|-----------|------|
| Obsidian Plugin ↔ Backend | HTTP REST | Plugin → Server | None (localhost only) |
| Backend ↔ Anthropic API | HTTPS REST | Server → Anthropic | API key (env var) |
| Backend ↔ Ollama | HTTP REST | Server → Ollama | None (localhost) |
| Backend ↔ SearXNG | HTTP REST | Server → SearXNG | None (localhost Docker) |
| Backend ↔ Git (wiki repo) | subprocess | Server → Git | SSH key / HTTPS |
| Backend ↔ Vault files | Filesystem | Read/Write | OS file permissions |
| AI Agent ↔ Backend | HTTP REST | Agent → Server | None (localhost only) |
| AI Agent ↔ CLI | subprocess | Agent → CLI | OS process |

### 6.2 Internal Component Boundaries

```
Panel Plugin    → only communicates via HTTP to :7823
CLI             → imports scripts directly OR via server
Server routes   → delegate to scripts/ only, no direct DB
scripts/core/   → access DB via db/queries.py only
scripts/cog/    → access DB via db/queries.py only
llm_client.py   → sole entry point for all LLM calls
embedder.py     → sole entry point for all embedding calls
git_utils.py    → sole entry point for all git operations
frontmatter.py  → sole entry point for all YAML read/write
```

---

## 7. STORAGE LAYER

### 7.1 vault.db (SQLite — primary metadata store)

**Location:** `~/.smriti/db/vault.db`

**Key tables:**

```sql
notes:
  id TEXT PRIMARY KEY          -- YAML id field
  filepath TEXT                -- relative path from vault root
  title TEXT
  date TEXT
  type TEXT                    -- controlled vocab
  status TEXT                  -- controlled vocab
  domain TEXT
  lang TEXT
  topic TEXT
  summary TEXT
  context TEXT
  keywords TEXT                -- JSON array serialized
  tags TEXT                    -- JSON array serialized
  connects_to TEXT             -- JSON array serialized
  difficulty INTEGER
  priority INTEGER
  strength REAL DEFAULT 0.7
  access_count INTEGER DEFAULT 0
  last_accessed TEXT
  review_due TEXT
  compiled INTEGER DEFAULT 0
  compiled_date TEXT
  wiki_article TEXT
  obsolete INTEGER DEFAULT 0
  has_contradiction INTEGER DEFAULT 0
  contradicts TEXT             -- JSON array serialized
  schema_cluster TEXT
  template_version TEXT
  file_hash TEXT               -- MD5 for change detection
  indexed_at TEXT

relationships:
  from_id TEXT
  to_id TEXT
  rel_type TEXT                -- controlled vocab
  strength REAL DEFAULT 0.5
  source TEXT                  -- 'human' or 'auto'
  human_defined INTEGER DEFAULT 0
  created TEXT
  last_accessed TEXT
  access_count INTEGER DEFAULT 0

schema_snapshots:
  id TEXT PRIMARY KEY
  domain TEXT
  lang TEXT
  topic TEXT
  snapshot_date TEXT
  keywords TEXT                -- JSON distribution
  note_count INTEGER
  avg_difficulty REAL
  connects_out INTEGER
  understanding_depth TEXT     -- surface/familiar/working/deep/expert
  delta_summary TEXT

query_history:
  id TEXT PRIMARY KEY
  timestamp TEXT
  query TEXT
  intent TEXT
  sources_used TEXT            -- JSON array of note IDs
  answer_score REAL
  user_feedback TEXT
  notes_co_accessed TEXT       -- JSON array, for association engine
  session_id TEXT

performance_log:
  id TEXT PRIMARY KEY
  operation TEXT
  started_at TEXT
  ended_at TEXT
  duration_ms INTEGER
  input_size INTEGER
  db_queries INTEGER
  llm_calls INTEGER
  cache_hit INTEGER
  success INTEGER
  error TEXT

api_cost_log:
  id TEXT PRIMARY KEY
  timestamp TEXT
  operation TEXT
  provider TEXT
  model TEXT
  input_tokens INTEGER
  output_tokens INTEGER
  cached_tokens INTEGER
  cost_usd REAL
```

### 7.2 embeddings.db (sqlite-vec)

**Location:** `~/.smriti/db/embeddings.db`

```
vectors table (sqlite-vec format):
  id TEXT                     -- matches notes.id or wiki article id
  vector BLOB                 -- 768-dim float32 from nomic-embed-text
  source_type TEXT            -- 'note' | 'wiki' | 'asset'
  indexed_at TEXT
```

### 7.3 wiki-log.db

**Location:** `~/.smriti/db/wiki-log.db`

```
compilations:
  id TEXT PRIMARY KEY
  date TEXT
  lang TEXT
  notes_processed INTEGER
  notes_new INTEGER
  notes_updated INTEGER
  articles_created INTEGER
  articles_updated INTEGER
  git_commit TEXT
  log_note_path TEXT          -- path to compilation log in vault

vault_scans:
  date TEXT
  total_notes INTEGER
  notes_without_summary INTEGER
  orphaned_notes INTEGER
  compiled_false INTEGER
```

---

## 8. AUTH AND SECURITY LAYER

**Current design: minimal auth by design (local-only system)**

```
WHAT EXISTS:
- FastAPI server binds to localhost only (127.0.0.1:7823)
- No authentication between panel and server (same machine)
- API keys stored as environment variables only (never in files)
- ~/.smriti/ directory with 700 permissions

WHAT IS MISSING (see GAP ANALYSIS):
- No rate limiting on server endpoints
- No input validation on file paths (directory traversal risk)
- No authentication if server accidentally exposed
- No secrets manager
- Sensitive connector data relies on file system permissions only
```

---

## 9. OBSERVABILITY LAYER

**Current design: file-based logging + SQLite tracking**

```
~/.smriti/logs/
  server.log          -- HTTP request log (FastAPI middleware)
  activity.log        -- all operation log (truncated at 1000 entries)
  consolidation.log   -- nightly run details
  error.log           -- errors with stack traces

vault.db:
  performance_log     -- all operation timings
  api_cost_log        -- all LLM API costs

06-Meta/:
  Benchmarks/         -- weekly scorecard JSON files
  Activity-Log.md     -- human-readable activity summary
  CompilationLogs/    -- natural language compilation logs

Endpoints:
  GET /health         -- server + DB + model status
  GET /stats          -- complete dashboard data
```

---

## 10. FRONTEND / DASHBOARD LAYER

**Technology:** Obsidian Plugin (TypeScript) + native Obsidian features

### 10.1 Obsidian Panel Plugin

```
Side panel view OR full tab view (toggle)

Panel sections:
  [Always Visible]   Quick create buttons, Stats toggle
  [Inbox]            Scan, Triage, Archive Overdue, Derive, Stats
  [Notes]            Fill YAML, Summary, Keywords, Tags, Tree, Health,
                     Mark Complete/Evergreen, Split, Navigator
  [Wiki]             Status, Compile, Update, Query, Log, Diff,
                     Rollback, Verify, Gaps, Confidence
  [Cognitive]        Consolidate, UltraThink, Schema History,
                     Association Map, Contradictions, Forgetting,
                     Forecast, Velocity
  [Search]           Hybrid Search, AI Query, dx42-search, History,
                     Style Selector
  [Vault Health]     Full Scan, Quick Scan, Conflicts, CSV Export
  [Benchmarks]       Scorecard, Cost, Regression Log, Trend
  [Settings]         All configuration options
```

### 10.2 Obsidian Native Features Used

```
Dataview plugin:
  - Live queries over YAML frontmatter
  - Index note status tables
  - Missing summary detection

Templater plugin:
  - Folder-to-template mapping
  - Auto-rename on creation
  - Auto-fill deterministic fields

Metadata Menu plugin:
  - Dropdown selectors for controlled vocab fields
  - type, status, domain, difficulty, priority

Graph View:
  - Relationship visualization
  - Filter by tag, path

Command Palette:
  - All panel commands accessible via Ctrl+P
  - smriti: prefix for all commands
```

---

## 11. CONNECTORS LAYER (Phase 3+)

**Current status: Architecture designed, not implemented**

```
Location: ~/.smriti/connectors/
  registry.json         -- all known connectors and states
  active/               -- currently connected (live config)
  cached/               -- disconnected with snapshot data
  schemas/              -- data shape per connector type

All connectors implement:
  connect()             -- establish connection, request permissions
  snapshot()            -- minimal signal extraction
  query(params)         -- answer specific question, return JSON
  disconnect()          -- save final snapshot
  status()              -- return current state

Protocol: MCP (Model Context Protocol)

Triggering: semantic relevance matching
  - cognitive_layer.py checks relevance_triggers per connector
  - Only triggered if query relevance > 0.7
  - Never called on every query

Cache strategy:
  music library    24h
  git commits      1h
  bank statements  30d (manual export)
  browser history  daily (manual export)
  fitness          6h

Planned connectors (all deferred to Phase 3+):
  github_connector.py
  spotify_connector.py
  browser_connector.py
  fitness_connector.py
  finance_connector.py
```

---

## 12. CLI AND AGENT INTERFACE

### 12.1 CLI Entry Point

```
~/.smriti/bin/smriti

Built with: Python Click
Structure:
  smriti/
    __init__.py
    cli.py          -- Click app with all command groups
    commands/
      vault.py      -- smriti vault [scan|refresh|export|stats]
      notes.py      -- smriti note [fill|summary|keywords|tags...]
      wiki.py       -- smriti wiki [compile|update|status|query...]
      search.py     -- smriti search / smriti dx42-search
      cognitive.py  -- smriti consolidate / smriti ultrathink...
      benchmarks.py -- smriti benchmark-run / smriti cost-report
```

### 12.2 AI Agent Interface

```
Entry point: ~/dx42-vault/05-System/Brain/SKILL.md

Per-CLI configs: ~/.smriti/agents/cli/
  claude-code.json:
    {
      "entry_point": "Brain/SKILL.md",
      "api": "http://localhost:7823",
      "cli": "smriti",
      "vault": "~/Documents/dx42-vault",
      "behavior": {
        "search_wiki_first": true,
        "cite_sources": true,
        "admit_gaps": true,
        "never_hallucinate": true
      }
    }

AI routing:
  Agent reads SKILL.md → understands commands
  Agent executes smriti CLI → gets JSON response
  Agent formats answer for user
```

---

## 13. DEPLOYMENT MODEL

### 13.1 Local Deployment (Current Design)

```
Single machine deployment:
  OS: macOS, Linux, Windows
  Location: user home directory (~/)

Components and their locations:
  Obsidian vault:    ~/Documents/dx42-vault/ (configurable)
  Wiki repo:         ~/Documents/dx42-wiki/ (configurable)
  System files:      ~/.smriti/ (fixed location)
  Ollama:            ~/.ollama/ (Ollama's own location)
  FastAPI server:    localhost:7823 (bound to 127.0.0.1)
  SearXNG:           localhost:8080 (Docker, Phase 3+)

Server startup:
  Option A: manual (smriti-server command)
  Option B: system service (launchd/systemd/Windows Service)
  Option C: panel "Start Server" button
  Installer creates start.sh for all three options

Multi-vault support:
  ~/.smriti/vaults/
    dx42-vault/config.json    → points to ~/Documents/dx42-vault
    work-vault/config.json    → points to ~/Documents/work-vault
  One Smriti installation, multiple vault configurations
  Separate vault.db and embeddings.db per vault
```

### 13.2 Installer

```
Single command:
  Mac/Linux:  curl -fsSL {url}/install.sh | bash
  Windows:    iwr -useb {url}/install.ps1 | iex
  Universal:  python -c "$(curl -fsSL {url}/init.py)"

Creates:
  ~/.smriti/ structure
  Vault folder structure
  All .md templates
  .obsidian/ plugin configs
  SQLite DB schemas
  start.sh

Pulls:
  nomic-embed-text (via Ollama)
  Python dependencies (via pip)

Manual steps remaining (3):
  1. Open Obsidian → Install plugins (one click)
  2. Text Generator → Add API key (one paste)
  3. Optional: configure system startup
```

---

## 14. COGNITIVE LAYER DEPLOYMENT

```
Phase 1 (current design, day 1):
  Base model: Qwen2.5 7B via Ollama
  Mode: RAG-augmented (no fine-tuning)
  Config: ~/.smriti/models/cognitive/base/system_prompt.md
  Reads: corrections.json, vocabulary.json, patterns.json

Phase 6 (month 6+, when 2000+ pairs collected):
  Method: LoRA fine-tuning
  Hardware: Consumer GPU (RTX 3060+) or Google Colab free tier
  Time: 4-8 hours training
  Output: ~/.smriti/models/cognitive/fine-tuned/
  Evaluation: compare fine-tuned vs RAG-augmented quality

Training data collection:
  Location: ~/.smriti/vaults/dx42-vault/training/pairs.jsonl
  Starts: day 1 (collecting before training begins)
  Format: instruction-response pairs with quality scores
```

---

## 15. KNOWN MISSING PARTS

The following parts of the architecture are designed but not yet implemented, partially designed, or known gaps:

| Component | Status | Notes |
|-----------|--------|-------|
| Obsidian Panel Plugin | Not started | TypeScript implementation needed |
| FastAPI server | Not started | Python implementation needed |
| vault_scan.py | Not started | First Python script to build |
| wiki_compiler.py | Not started | Second script to build |
| embeddings.py | Not started | Requires Ollama setup first |
| search.py | Not started | Requires vault.db and embeddings.db |
| consolidation.py | Not started | Phase 2 |
| contradiction.py | Not started | Phase 2 |
| forgetting_curve.py | Not started | Phase 2 |
| schema_tracker.py | Not started | Phase 2 |
| association.py | Not started | Phase 2 |
| reconstruction.py | Not started | Phase 3 |
| ultrathink.py | Not started | Phase 3 |
| future_awareness.py | Not started | Phase 3 |
| cognitive_layer.py | Not started | Phase 4 |
| All connectors | Not started | Phase 3+ (deferred) |
| dx42-search | Not started | Phase 3 |
| Installer (init.py) | Not started | Can be built in parallel |
| CLAUDE.md (wiki agent) | Not started | Needs authoring |
| SKILL.md (AI entry point) | Not started | Needs authoring |
| commands.json | Not started | Needs authoring |
| All Templates | Not started | Day 1 task for user |
| Templater configuration | Not started | Day 1 task for user |
| vault.db schema | Designed, not created | Needs SQL implementation |
| embeddings.db schema | Designed, not created | Needs sqlite-vec implementation |
| Rate limiting on server | Not designed | Security gap |
| Input validation (path traversal) | Not designed | Security gap |
| DB migration system | Not designed | Architecture gap |
| Fine-tuned model | Not applicable yet | Phase 6 |
| Custom visualization app | Deferred | Year 2 |
| PAKA asset indexer | Deferred | Phase 5 |

---

## 16. CURRENT STATE SUMMARY

```
WHAT EXISTS:
  ✓ Vault folder structure (user created manually)
  ✓ Architecture fully designed (this document)
  ✗ Nothing else built

WHAT NEEDS TO BE BUILT FIRST (Phase 0-1):
  Priority 1: Obsidian templates (T - Note.md, T - Daily.md, etc.)
  Priority 2: Templater folder configuration
  Priority 3: Text Generator configuration
  Priority 4: vault_scan.py (first Python script)
  Priority 5: wiki_compiler.py + CLAUDE.md

WHAT THE USER NEEDS TO DO NOW:
  1. Configure Templater (folder templates, trigger on creation)
  2. Create minimum 2 templates (T - Note.md, T - Daily.md)
  3. Write today's daily note (3 sentences minimum)
  4. Fix YAML on 5 existing notes per day

THE GAP:
  Everything is designed.
  Nothing is built.
  The system needs consistent use before
  most intelligence features become meaningful.
  Cold start: 6-12 months.
```

---

---

## SOURCE BASIS

### Confirmed
- All layer names and responsibilities confirmed from conversation
- Component boundaries confirmed (panel does HTTP only, CLI calls same functions)
- Server at localhost:7823 confirmed
- Three database files confirmed (vault.db, embeddings.db, wiki-log.db)
- Two-pass wiki compilation confirmed
- Nightly consolidation at 3am confirmed
- RAG-augmented Phase 1 → fine-tuned Phase 6 transition confirmed
- All deployment locations (~/vault, ~/.smriti, ~/wiki) confirmed
- Connector deferral to Phase 3+ confirmed

### Inferred
- Exact SQL table column types (TEXT vs INTEGER vs REAL) — inferred from usage discussion
- Python Click as CLI framework — mentioned once, standard choice confirmed
- sqlite-vec API specifics — library chosen, exact API not detailed
- FastAPI middleware setup — implied by logging requirement
- Exact memory structure for RAG-augmented phase — implied from context file usage

### Suggested
- DB migration system (not designed in conversation — suggested as gap)
- Rate limiting on FastAPI server (security gap identified)
- Input validation for path traversal (security gap identified)

### Needs Confirmation
- Exact vault.db schema column names (names assumed from discussion)
- Whether wiki-log.db merges into vault.db or stays separate
- Whether training pairs live in ~/.smriti/vaults/{vault}/training/ or ~/.smriti/training/
- Exact port 7823 configurability
- Whether fine-tuning uses LoRA specifically or other PEFT methods
- DB migrations strategy (not discussed — how to handle schema evolution)

---

## RECOMMENDED NEXT FILE
`04_UNRESOLVED_QUESTIONS.md`
