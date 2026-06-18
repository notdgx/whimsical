# 02_CURRENT_REQUIREMENTS.md
# Smriti — Current Requirements
**Extracted from:** Claude conversation (full session)
**Purpose:** Structured requirements for implementation reference
**Date:** 2026-06-11
**Status:** Requirements as understood from conversation — not yet formally reviewed

---

## TABLE OF CONTENTS

1. [Functional Requirements](#1-functional-requirements)
   - 1.1 Vault Management
   - 1.2 Note Lifecycle
   - 1.3 YAML Metadata System
   - 1.4 Templates and Automation
   - 1.5 Wiki Pipeline
   - 1.6 Cognitive Algorithms
   - 1.7 Search and Retrieval
   - 1.8 Panel Plugin
   - 1.9 CLI Interface
   - 1.10 AI Agent Interface
   - 1.11 Connectors
   - 1.12 dx42-search
   - 1.13 Benchmarking
   - 1.14 Installer
2. [Non-Functional Requirements](#2-non-functional-requirements)
3. [Security Requirements](#3-security-requirements)
4. [Performance Requirements](#4-performance-requirements)
5. [UX Requirements](#5-ux-requirements)
6. [Deployment Requirements](#6-deployment-requirements)
7. [Observability Requirements](#7-observability-requirements)
8. [Testing Requirements](#8-testing-requirements)
9. [AI / Agent Requirements](#9-ai--agent-requirements)
10. [Out-of-Scope Items](#10-out-of-scope-items)

---

## 1. FUNCTIONAL REQUIREMENTS

---

### 1.1 Vault Management

| ID | Requirement | Priority | Status |
|----|-------------|----------|--------|
| F-VM-001 | System must scan all .md files in vault, parse YAML frontmatter, and store results in vault.db | Must Have | Needs Implementation |
| F-VM-002 | Vault scan must operate in two modes: full (all files) and incremental (changed files only) | Must Have | Needs Implementation |
| F-VM-003 | Incremental scan must detect new, modified, and deleted notes via MD5 hash comparison | Must Have | Needs Implementation |
| F-VM-004 | System must detect and report conflicts: duplicate IDs, broken parent links, wrong branch values, deleted source notes | Must Have | Needs Implementation |
| F-VM-005 | System must export vault metadata to timestamped CSV from vault.db | Should Have | Needs Implementation |
| F-VM-006 | System must detect orphaned notes (no parent link or parent pointing to non-idx- note) | Should Have | Needs Implementation |
| F-VM-007 | System must detect notes with missing mandatory YAML fields (summary, keywords, difficulty, priority) | Must Have | Needs Implementation |
| F-VM-008 | System must run a lightweight heartbeat/refresh on vault open that: updates colors, highlights keywords on complete/evergreen notes, checks lifecycle rules, flags overdue archives | Must Have | Needs Implementation |
| F-VM-009 | Archive lifecycle: notes with status:archived must auto-move to 08-Archive folder after 14 days | Must Have | Needs Implementation |

---

### 1.2 Note Lifecycle

| ID | Requirement | Priority | Status |
|----|-------------|----------|--------|
| F-NL-001 | Daily notes must auto-transition from status:draft to status:complete at midnight or on next vault login or next vault scan | Must Have | Needs Implementation |
| F-NL-002 | Rough notes with status:processed must auto-archive after 14 days (configurable) | Must Have | Needs Implementation |
| F-NL-003 | Rough notes with status:abandoned must auto-delete after 30 days (configurable) | Must Have | Needs Implementation |
| F-NL-004 | System must prevent setting status:complete or status:evergreen if mandatory fields are empty (summary, keywords, difficulty, priority, domain, lang, topic) | Must Have | Needs Implementation |
| F-NL-005 | Notes with obsolete:true must be excluded from all search results, wiki compilation, and AI queries | Must Have | Needs Implementation |
| F-NL-006 | Notes with strength < 0.05 must be excluded from default search but included in explicit deep research mode | Must Have | Needs Implementation |
| F-NL-007 | System must generate a weekly digest note in 03-Self/Journal/Weekly/ every Monday | Should Have | Needs Implementation |

---

### 1.3 YAML Metadata System

| ID | Requirement | Priority | Status |
|----|-------------|----------|--------|
| F-YM-001 | Every note must have an auto-generated unique ID with type-specific prefix (nt-, idx-, wk-, dly-, rgh-, scr-, reg-, res-, exp-, dec-, con-, mem-, log-, prj-) | Must Have | Needs Implementation |
| F-YM-002 | ID must be generated as prefix + YYYYMMDDHHmmss timestamp, guaranteed unique at 1-second granularity | Must Have | Needs Implementation |
| F-YM-003 | parent field must only accept wikilinks to notes where target note's id starts with idx- AND target note's lang matches current note's lang | Must Have | Needs Implementation |
| F-YM-004 | System must auto-detect domain and lang fields from folder path using a configurable folder-map | Must Have | Needs Implementation |
| F-YM-005 | System must auto-populate branch field from tp.file.folder() (Templater) or folder path (Python) | Must Have | Needs Implementation |
| F-YM-006 | strength field must be initialized to 0.7 and auto-managed by forgetting curve algorithm — never manually set | Must Have | Needs Implementation |
| F-YM-007 | access_count must increment on every note access; last_accessed must update on every access | Must Have | Needs Implementation |
| F-YM-008 | review_due must be calculated from strength score and updated by forgetting curve algorithm | Must Have | Needs Implementation |
| F-YM-009 | compiled, compiled_date, compiled_version, wiki_article fields must be auto-set by wiki_compiler.py — never manually | Must Have | Needs Implementation |
| F-YM-010 | has_contradiction and contradicts fields must be auto-set by contradiction_detector.py | Must Have | Needs Implementation |
| F-YM-011 | schema_cluster field must be auto-assigned on first wiki compilation for a domain/lang/topic combination | Should Have | Needs Implementation |
| F-YM-012 | System must enforce tags maximum of 4 per note | Should Have | Needs Implementation |
| F-YM-013 | System must support dropdown/suggester for controlled vocabulary fields: type, status, domain, difficulty, priority | Must Have | Needs Implementation (Templater + Metadata Menu) |
| F-YM-014 | context and connects_to fields must never be auto-generated or auto-suggested by any AI system | Must Have | Critical constraint |
| F-YM-015 | template_version field must be automatically set from current template version at creation | Must Have | Needs Implementation |

---

### 1.4 Templates and Automation

| ID | Requirement | Priority | Status |
|----|-------------|----------|--------|
| F-TA-001 | Every vault folder must be mapped to a specific template in Templater settings — creating a note auto-applies correct template | Must Have | Needs Configuration |
| F-TA-002 | Rough notes must auto-rename to Title-Rough-YYYYMMDD-XXXX format on creation | Must Have | Needs Implementation (Templater JS) |
| F-TA-003 | Scrap notes must auto-rename to Title-Scrap-YYYYMMDD-XXXX format on creation | Must Have | Needs Implementation (Templater JS) |
| F-TA-004 | Daily notes must auto-rename to YYYY-MM-DD format on creation | Must Have | Needs Implementation (Templater JS) |
| F-TA-005 | Templater "Trigger on new file creation" must be enabled | Must Have | Config requirement |
| F-TA-006 | AI fill (yaml_fill.py) must use single-pass LLM call generating summary + keywords + tag suggestions simultaneously in structured JSON | Must Have | Needs Implementation |
| F-TA-007 | AI fill must never overwrite existing fields — only fill empty fields | Must Have | Needs Implementation |
| F-TA-008 | Tree index generation must support two modes: script-only (free, instant) and AI-enhanced (with one-line descriptions per heading, costs tokens) | Should Have | Needs Implementation |
| F-TA-009 | System must support auto-linking back to Obsidian internal links updating when a file is renamed (Obsidian "auto-update internal links" setting) | Must Have | Config requirement |

---

### 1.5 Wiki Pipeline

| ID | Requirement | Priority | Status |
|----|-------------|----------|--------|
| F-WP-001 | wiki_compiler.py must use summary-first two-pass compilation: pass 1 reads summaries only to select relevant notes, pass 2 sends full content of selected notes only | Must Have | Needs Implementation |
| F-WP-002 | CLAUDE.md must define wiki agent behavior: encyclopedic tone, no first person, cross-linking rules, context field usage | Must Have | Needs Authoring |
| F-WP-003 | Wiki compilation must only process notes where compiled:false AND status IN (complete, evergreen) | Must Have | Needs Implementation |
| F-WP-004 | System must detect wiki article stale conditions: source note modified, source note archived, new connects_to added to source | Must Have | Needs Implementation |
| F-WP-005 | Every wiki compilation must auto-commit to the separate wiki git repository with standard commit message format | Must Have | Needs Implementation |
| F-WP-006 | System must support per-article wiki rollback via git | Must Have | Needs Implementation |
| F-WP-007 | System must generate a natural language compilation log note after every wiki compile/update | Must Have | Needs Implementation |
| F-WP-008 | /wiki-update must recompile ONLY stale articles, not all articles | Must Have | Needs Implementation |
| F-WP-009 | /wiki-compile must compile only new eligible notes (compiled:false), not recompile existing | Must Have | Needs Implementation |
| F-WP-010 | System must detect knowledge gaps: frequently referenced notes that do not exist yet | Should Have | Needs Implementation |
| F-WP-011 | Wiki compilation must incorporate context fields from source notes to surface personal insights in articles | Must Have | Needs Implementation (CLAUDE.md + prompt) |
| F-WP-012 | System must calculate and store compilation confidence score per wiki article | Should Have | Needs Implementation |

---

### 1.6 Cognitive Algorithms

| ID | Requirement | Priority | Status |
|----|-------------|----------|--------|
| F-CA-001 | Nightly consolidation must run at 3am or on vault close | Must Have | Needs Implementation |
| F-CA-002 | Consolidation must strengthen relationship edges for notes co-accessed in same queries | Must Have | Needs Implementation |
| F-CA-003 | Consolidation must apply exponential decay to unused relationship edges: strength *= e^(-days/τ) | Must Have | Needs Implementation |
| F-CA-004 | Consolidation must detect schema shifts by comparing current domain keyword distribution to 30-days-ago distribution | Should Have | Needs Implementation |
| F-CA-005 | Consolidation must update review_due dates for all notes based on current strength | Must Have | Needs Implementation |
| F-CA-006 | Association engine must track co-retrieved notes in query history and create co_retrieved relationships at thresholds (10=weak, 25=medium, 50=strong) | Must Have | Needs Implementation |
| F-CA-007 | Schema tracker must create snapshots per domain/lang/topic on every wiki compilation and every 30 days | Should Have | Needs Implementation |
| F-CA-008 | Forgetting curve must calculate note strength using formula with τ varying by status and modifiers (connects_to count, context field, wiki article existence) | Must Have | Needs Implementation |
| F-CA-009 | Forgetting curve must generate review queue: notes ordered by urgency (lowest strength, most overdue) | Must Have | Needs Implementation |
| F-CA-010 | Contradiction detector must trigger when note status changes to complete | Must Have | Needs Implementation |
| F-CA-011 | Contradiction detector must use semantic similarity (threshold 0.75) + LLM verification for contradiction check | Must Have | Needs Implementation |
| F-CA-012 | Reconstruction layer must assemble 7-source context: wiki + notes + schema evolution + association graph + context fields + connector data + quality signals | Must Have | Needs Implementation |
| F-CA-013 | UltraThink loop must run weekly, analyze entire relationship graph, generate report in 06-Meta/UltraThink/, and NEVER auto-execute any structural changes | Must Have | Needs Implementation |
| F-CA-014 | Future awareness layer must generate weekly Learning-Forecast.md covering: momentum, attention needed, natural next steps, gaps, predicted wiki readiness, upcoming reviews | Should Have | Needs Implementation |
| F-CA-015 | AI learning loop must capture every human correction to AI output in corrections.json | Must Have | Needs Implementation |
| F-CA-016 | All AI operations must read corrections.json before executing to apply learned patterns | Must Have | Needs Implementation |

---

### 1.7 Search and Retrieval

| ID | Requirement | Priority | Status |
|----|-------------|----------|--------|
| F-SR-001 | Hybrid search must combine keyword (SQLite FTS5) and semantic (sqlite-vec) search with weighted scoring | Must Have | Needs Implementation |
| F-SR-002 | Search results must be labeled by source type: [WIKI], [NOTE], [DAILY] | Must Have | Needs Implementation |
| F-SR-003 | Search must support filter combinations: domain, lang, topic, status, type, date range, difficulty, priority | Must Have | Needs Implementation |
| F-SR-004 | Default search must exclude: obsolete:true, status:archived, strength < 0.05, type IN (rough, scrap, daily) | Must Have | Needs Implementation |
| F-SR-005 | Wiki-only search mode must return compiled reference results only | Must Have | Needs Implementation |
| F-SR-006 | Notes-only search mode must return personal knowledge notes only | Must Have | Needs Implementation |
| F-SR-007 | System must support three response styles: YOUR_LANGUAGE, SIMPLER_LANGUAGE, PROFESSIONAL_LANGUAGE | Should Have | Needs Implementation |
| F-SR-008 | System must maintain query history and surface unanswered queries as knowledge gap signals | Should Have | Needs Implementation |
| F-SR-009 | AI queries against wiki must never use LLM training data to fill gaps — explicitly state if answer not in vault | Must Have | Critical constraint |
| F-SR-010 | Search must log co-accessed notes in query_history table for association engine | Must Have | Needs Implementation |

---

### 1.8 Panel Plugin

| ID | Requirement | Priority | Status |
|----|-------------|----------|--------|
| F-PP-001 | Panel must support two display modes: side panel (like Outline) and full tab view | Must Have | Needs Implementation |
| F-PP-002 | Panel must communicate with Python backend exclusively via HTTP fetch to localhost:7823 | Must Have | Needs Implementation |
| F-PP-003 | Panel must check server health on load and show "Start Server" button if server is not running | Must Have | Needs Implementation |
| F-PP-004 | Panel must always show stats: total notes, wiki articles, daily notes, rough/scrap, drafts, pending review, inbox unprocessed, review due, contradictions, wiki stale/pending | Must Have | Needs Implementation |
| F-PP-005 | Inbox section must support: scan, triage mode (one-at-a-time with keyboard shortcuts), archive overdue, derive note, quick create | Must Have | Needs Implementation |
| F-PP-006 | Notes section must support: fill YAML (single-pass), generate summary, generate keywords, suggest tags, tree index, highlight keywords, health score, mark complete/evergreen, split note, context nudge | Must Have | Needs Implementation |
| F-PP-007 | Wiki section must support: status report, compile, update stale, query, view log, diff, rollback, verify, knowledge gaps, compilation confidence | Must Have | Needs Implementation |
| F-PP-008 | Cognitive section must support: consolidate now, ultrathink, schema history, association map, contradiction scan, forgetting report, future forecast, learning velocity | Should Have | Needs Implementation |
| F-PP-009 | Search section must support: hybrid search with filters, AI query, dx42-search, query history, response style selector | Must Have | Needs Implementation |
| F-PP-010 | Benchmark section must show: weekly scorecard, cost report, regression log, improvement trend | Should Have | Needs Implementation |
| F-PP-011 | Panel must implement color system: index notes red/orange/yellow by level, wiki blue, daily green, rough/scrap grey, evergreen star symbol, stale wiki warning triangle | Should Have | Needs Implementation |
| F-PP-012 | "Mark Complete" button must be disabled (with tooltip) if mandatory YAML fields are empty | Must Have | Needs Implementation |
| F-PP-013 | Panel must show note health score 0-100 with expandable breakdown showing which fields are missing | Should Have | Needs Implementation |
| F-PP-014 | Panel must support custom commands (user-defined) | Nice to Have | Future |

---

### 1.9 CLI Interface

| ID | Requirement | Priority | Status |
|----|-------------|----------|--------|
| F-CI-001 | smriti CLI must be installable as a system command (in ~/.smriti/bin/) | Must Have | Needs Implementation |
| F-CI-002 | CLI must support all vault management commands: scan, refresh, export, stats, conflicts | Must Have | Needs Implementation |
| F-CI-003 | CLI must support all note commands: create, fill, fill --batch, summary, keywords, tags, tree, tree --ai, health, derive, split | Must Have | Needs Implementation |
| F-CI-004 | CLI must support all wiki commands: status, compile, update, query, verify, diff, rollback, gaps, log | Must Have | Needs Implementation |
| F-CI-005 | CLI must support search commands: search with filters, wiki-only, notes-only, semantic, history, dx42-search | Must Have | Needs Implementation |
| F-CI-006 | CLI must support cognitive commands: consolidate, ultrathink, schema-snapshot, schema-history, association-map, contradiction-scan, forgetting-report, future-forecast | Should Have | Needs Implementation |
| F-CI-007 | CLI must support benchmark commands: benchmark-run, benchmark-report, benchmark-compare, cost-report | Should Have | Needs Implementation |
| F-CI-008 | CLI must support training commands: training-collect, training-evaluate, training-run, training-compare | Nice to Have | Phase 6 |
| F-CI-009 | CLI and HTTP server must call identical Python functions — no duplicate logic | Must Have | Architecture constraint |

---

### 1.10 AI Agent Interface

| ID | Requirement | Priority | Status |
|----|-------------|----------|--------|
| F-AI-001 | SKILL.md must serve as universal entry point for any AI CLI to understand and use the vault | Must Have | Needs Authoring |
| F-AI-002 | SKILL.md must contain: what system is, how to search, available commands, vault structure, behavior rules | Must Have | Needs Authoring |
| F-AI-003 | Per-CLI config files must exist in ~/.smriti/agents/cli/ for each supported AI tool | Must Have | Needs Implementation |
| F-AI-004 | Agent configs must define: entry_point (SKILL.md), api (localhost:7823), cli (smriti), vault root, commands list, behavior flags | Must Have | Needs Implementation |
| F-AI-005 | AI agents must search vault before answering — never answer from training data alone | Must Have | Critical constraint |
| F-AI-006 | AI agents must cite sources with [WIKI], [NOTE], [WEB] labels | Must Have | Needs Implementation |
| F-AI-007 | AI agents must explicitly state when answer is not in vault rather than fabricating | Must Have | Critical constraint |
| F-AI-008 | commands.json must be maintained as complete command reference readable by AI agents | Must Have | Needs Implementation |

---

### 1.11 Connectors

| ID | Requirement | Priority | Status |
|----|-------------|----------|--------|
| F-CN-001 | All connectors must implement standard interface: connect(), snapshot(), query(), disconnect(), status() | Must Have | Needs Implementation (Phase 3+) |
| F-CN-002 | All connectors must follow MCP (Model Context Protocol) standard | Must Have | Needs Implementation (Phase 3+) |
| F-CN-003 | Connector states must be tracked: connected_live, connected_cached, disconnected, historical_only | Must Have | Needs Implementation (Phase 3+) |
| F-CN-004 | Snapshot must be written on disconnect; snapshot must decay in freshness over time | Must Have | Needs Implementation (Phase 3+) |
| F-CN-005 | Connectors must be triggered by semantic relevance matching, NOT called on every query | Must Have | Architecture constraint |
| F-CN-006 | Maximum 5 active connectors at one time | Should Have | UX constraint |
| F-CN-007 | Banking/financial connector must process locally only — data must never leave machine | Must Have | Security constraint |
| F-CN-008 | Messaging connectors must extract metadata only — never message content | Must Have | Privacy constraint |
| F-CN-009 | Cache freshness rules must be enforced per connector type (music 24h, git 1h, financial 30d, etc.) | Must Have | Performance constraint |
| F-CN-010 | **ALL CONNECTORS DEFERRED TO PHASE 3+** | — | Deferred |

---

### 1.12 dx42-search (Perplexity Clone)

| ID | Requirement | Priority | Status |
|----|-------------|----------|--------|
| F-DS-001 | dx42-search must support three modes: vault-only, web-only, hybrid | Must Have | Needs Implementation (Phase 3) |
| F-DS-002 | Hybrid mode must combine vault results and SearXNG web results with intent-based routing | Must Have | Needs Implementation |
| F-DS-003 | Results must be labeled [WIKI], [NOTE], [WEB] with citations | Must Have | Needs Implementation |
| F-DS-004 | Search-to-Note feature: deep multi-turn conversations must offer to auto-generate a knowledge note in vault | Should Have | Needs Implementation |
| F-DS-005 | SearXNG must be self-hosted via Docker | Must Have | Deployment requirement |
| F-DS-006 | dx42-search config must live in ~/vault/05-System/Brain/Projects/dx42-search/config.json | Should Have | Needs Implementation |

---

### 1.13 Benchmarking

| ID | Requirement | Priority | Status |
|----|-------------|----------|--------|
| F-BM-001 | System must maintain performance_log table tracking all operation timings | Must Have | Needs Implementation |
| F-BM-002 | System must maintain api_cost_log table tracking all LLM API costs | Must Have | Needs Implementation |
| F-BM-003 | System must run weekly benchmark suite across 4 dimensions: Quality, Performance, Efficiency, Improvement | Must Have | Needs Implementation |
| F-BM-004 | Weekly scorecard JSON must be written to 06-Meta/Benchmarks/ | Must Have | Needs Implementation |
| F-BM-005 | System must track North Star metric: answer_better_than_previous (improved/same/worse) on repeated queries | Must Have | Needs Implementation |
| F-BM-006 | System must detect regressions (quality drop > 10% week-over-week) and alert | Must Have | Needs Implementation |
| F-BM-007 | Cognitive layer A/B testing: every 10th query runs with and without cognitive layer | Should Have | Needs Implementation |

---

### 1.14 Installer

| ID | Requirement | Priority | Status |
|----|-------------|----------|--------|
| F-IN-001 | Installer must work on Mac/Linux via curl pipe to install.sh | Must Have | Needs Implementation |
| F-IN-002 | Installer must work on Windows via PowerShell install.ps1 | Must Have | Needs Implementation |
| F-IN-003 | Installer must create complete ~/.smriti/ folder structure | Must Have | Needs Implementation |
| F-IN-004 | Installer must create complete vault folder structure | Must Have | Needs Implementation |
| F-IN-005 | Installer must create all template .md files in 05-System/Templates/ | Must Have | Needs Implementation |
| F-IN-006 | Installer must write .obsidian/ plugin configuration files (community-plugins.json, Templater config, Dataview config) | Must Have | Needs Implementation |
| F-IN-007 | Installer must install all Python dependencies via pip | Must Have | Needs Implementation |
| F-IN-008 | Installer must pull required Ollama models (nomic-embed-text minimum) | Must Have | Needs Implementation |
| F-IN-009 | Installer must initialize SQLite databases with correct schema | Must Have | Needs Implementation |
| F-IN-010 | Installer must leave exactly 3 manual steps: Obsidian plugin install click, API key entry, optional system startup config | Must Have | UX goal |
| F-IN-011 | Installer must support multi-vault configuration (multiple vault paths pointing to same ~/.smriti/) | Should Have | Needs Implementation |
| F-IN-012 | Installer must be idempotent — safe to run multiple times without corruption | Must Have | Needs Implementation |

---

## 2. NON-FUNCTIONAL REQUIREMENTS

| ID | Requirement | Priority |
|----|-------------|----------|
| NF-001 | System must run 90%+ locally — local processing preferred before cloud API fallback | Must Have |
| NF-002 | Monthly API cost must not exceed $3 at active usage (10 queries/day) | Must Have |
| NF-003 | All knowledge data must be stored as plain Markdown (.md) — no proprietary formats | Must Have |
| NF-004 | System must degrade gracefully — if server is down, vault still works as plain Obsidian vault | Must Have |
| NF-005 | All operations must be idempotent — running the same operation twice must produce the same result | Must Have |
| NF-006 | System must support incremental processing — never require full re-scan/re-embed unless forced | Must Have |
| NF-007 | Python scripts must be resumable — if interrupted, restart picks up where stopped | Must Have |
| NF-008 | System must support multiple vaults from single ~/.smriti/ installation | Should Have |
| NF-009 | Schema evolution must be additive only — new fields added, existing fields never removed | Must Have |
| NF-010 | Notes must never be hard-deleted by any automated process — archive or soft-delete only | Must Have |
| NF-011 | System must be portable — moving vault to new machine requires updating only one path in config.json | Must Have |
| NF-012 | All automated operations must be reversible — wiki rollback, archive reversal, contradiction dismissal | Should Have |
| NF-013 | Context and connects_to fields must be permanently excluded from any automation pipeline | Must Have |
| NF-014 | System must not require internet connection for core vault operations | Must Have |
| NF-015 | UltraThink loop must NEVER auto-execute structural changes — generate suggestions only | Must Have |
| NF-016 | Plain text foundation must outlast any individual tool (Obsidian, Python, etc.) | Must Have |

---

## 3. SECURITY REQUIREMENTS

| ID | Requirement | Priority |
|----|-------------|----------|
| S-001 | Banking and financial connector data must never leave local machine — no cloud, no git, no backup sync | Must Have |
| S-002 | Messaging connector must extract metadata only — never access, store, or transmit message content | Must Have |
| S-003 | FastAPI server must bind to localhost only (127.0.0.1), never 0.0.0.0 | Must Have |
| S-004 | API keys (Anthropic, etc.) must never be stored in vault files, git repos, or any markdown | Must Have |
| S-005 | ~/.smriti/ directory must have restrictive permissions (700 on Unix) | Must Have |
| S-006 | Sensitive connector snapshots (banking, health, messaging) must never be committed to git | Must Have |
| S-007 | .obsidianignore must exclude all binary files and sensitive directories from Obsidian indexing | Must Have |
| S-008 | Training data (pairs.jsonl, corrections.jsonl) must remain local — never uploaded to any service | Must Have |
| S-009 | Fine-tuned model weights must remain local — never uploaded without explicit user consent | Must Have |
| S-010 | Server must validate all file paths to prevent directory traversal attacks | Must Have |
| S-011 | Input validation required on all CLI arguments and API parameters | Must Have |
| S-012 | No external API calls must be made without user-visible indication (privacy transparency) | Should Have |

---

## 4. PERFORMANCE REQUIREMENTS

| ID | Requirement | Target | Priority |
|----|-------------|--------|----------|
| P-001 | Hybrid search p50 latency | < 800ms | Must Have |
| P-002 | Hybrid search p99 latency | < 3000ms | Must Have |
| P-003 | Vault scan incremental | < 3s | Must Have |
| P-004 | Vault scan full (500 notes) | < 30s | Must Have |
| P-005 | Wiki compile single article | < 60s | Must Have |
| P-006 | Wiki compile domain (10 notes) | < 5 min | Must Have |
| P-007 | Note fill (single-pass) | < 8s | Must Have |
| P-008 | Embedding generation per note | < 5s | Must Have |
| P-009 | Cognitive layer routing | < 200ms | Must Have |
| P-010 | Full query pipeline (search + synthesis) | < 3s | Should Have |
| P-011 | Nightly consolidation | < 5 min | Must Have |
| P-012 | UltraThink loop | < 60 min | Should Have |
| P-013 | Panel stats refresh | < 500ms | Should Have |
| P-014 | LLM calls per note-fill operation | = 1 (single pass) | Must Have |
| P-015 | LLM calls per wiki compilation | = 2 (summary-first) | Must Have |
| P-016 | Monthly API cost at 10 queries/day active use | < $3 | Must Have |
| P-017 | Local operation percentage | > 70% | Must Have |
| P-018 | Retrieval Precision@1 (test set) | > 0.85 | Should Have |
| P-019 | Answer quality average | > 7.5 / 10 | Should Have |
| P-020 | Personal accuracy test (6 months) | > 0.70 | Nice to Have |

---

## 5. UX REQUIREMENTS

| ID | Requirement | Priority |
|----|-------------|----------|
| UX-001 | System must have a single-command install reducing manual setup to exactly 3 steps | Must Have |
| UX-002 | Panel plugin must check server status on load and show clear "Start Server" option if not running | Must Have |
| UX-003 | Minimum viable daily note = 3 sentences. No structure required below YAML. | Must Have |
| UX-004 | Minimum viable YAML = 8 fields. Not 30. Additional fields added progressively. | Must Have |
| UX-005 | All destructive actions (delete, archive, rollback) must require explicit confirmation | Must Have |
| UX-006 | "Mark Complete" must be disabled with explanatory tooltip when mandatory fields are empty | Must Have |
| UX-007 | Panel must show badge counts on action buttons (e.g., Wiki Compile badge = pending count) | Should Have |
| UX-008 | Panel must have progressive disclosure: simple mode (5 buttons) and advanced mode (everything) | Should Have |
| UX-009 | Context field must show "optional but valuable" nudge when marking note complete without it | Should Have |
| UX-010 | Search results must always show source type label [WIKI] [NOTE] [DAILY] [WEB] | Must Have |
| UX-011 | System must show which fields are blocking "Mark Complete" in a clear list | Must Have |
| UX-012 | Rough note creation must allow empty title (press Enter to skip) | Must Have |
| UX-013 | Activity log must be auto-truncated to last 1000 entries to prevent unbounded growth | Should Have |
| UX-014 | All panel sections must be collapsible | Should Have |
| UX-015 | Response style selector (your/simple/professional) must be accessible from search section | Should Have |

---

## 6. DEPLOYMENT REQUIREMENTS

| ID | Requirement | Priority |
|----|-------------|----------|
| D-001 | System must run on macOS, Linux, and Windows | Must Have |
| D-002 | All system files must reside in ~/.smriti/ (Unix) or equivalent on Windows | Must Have |
| D-003 | FastAPI server must start automatically or via one-click from panel | Must Have |
| D-004 | Ollama must be installed as dependency; nomic-embed-text model must be pulled by installer | Must Have |
| D-005 | SearXNG must run as local Docker container for dx42-search | Should Have (Phase 3) |
| D-006 | 07-Wiki must be initialized as a separate git repository by installer | Must Have |
| D-007 | System must support vault relocation: update one config.json path, everything works | Must Have |
| D-008 | Installer must be idempotent (re-running does not corrupt existing data) | Must Have |
| D-009 | System must not require root/admin privileges for core operation | Must Have |
| D-010 | Minimum hardware: 8GB RAM (16GB recommended for local cognitive layer) | `Needs Confirmation` |
| D-011 | Python 3.11+ required | Must Have |
| D-012 | .obsidianignore must be created by installer to exclude binary/generated files | Must Have |

---

## 7. OBSERVABILITY REQUIREMENTS

| ID | Requirement | Priority |
|----|-------------|----------|
| O-001 | All operations must be logged to ~/.smriti/logs/activity.log with timestamp and operation type | Must Have |
| O-002 | Server requests must be logged to ~/.smriti/logs/server.log | Must Have |
| O-003 | Nightly consolidation results must be logged to ~/.smriti/logs/consolidation.log | Must Have |
| O-004 | Errors must be logged to ~/.smriti/logs/error.log with stack traces | Must Have |
| O-005 | Activity log must be auto-truncated to last 1000 entries | Should Have |
| O-006 | All API costs must be tracked in api_cost_log table with provider, model, tokens, cost | Must Have |
| O-007 | All operation timings must be tracked in performance_log table | Must Have |
| O-008 | Weekly scorecard must be automatically generated and stored in 06-Meta/Benchmarks/ | Must Have |
| O-009 | Regression alerts must be generated when quality drops > 10% week-over-week | Should Have |
| O-010 | System must provide /health endpoint returning server status, db status, model status | Must Have |

---

## 8. TESTING REQUIREMENTS

| ID | Requirement | Priority |
|----|-------------|----------|
| T-001 | Retrieval accuracy test set must contain minimum 150 queries (50 notes × 3 queries each) with ground truth | Must Have |
| T-002 | Retrieval Precision@1, @3, @5 must be measured weekly | Must Have |
| T-003 | Answer quality must be auto-scored across 4 dimensions: factual accuracy, personal relevance, completeness, conciseness | Must Have |
| T-004 | Human spot-check: 10 random answers manually reviewed weekly | Must Have |
| T-005 | Personal accuracy test: 10 questions only the user can answer correctly, run monthly | Should Have |
| T-006 | Cognitive layer A/B test: every 10th query compared with vs without cognitive layer | Should Have |
| T-007 | Scalability tests must run at 50, 100, 250, 500, 1000, 2000 note counts | Should Have |
| T-008 | All Python scripts must handle interruption gracefully (resume from last processed file) | Must Have |
| T-009 | All vault operations must be tested for idempotency | Must Have |
| T-010 | Wiki compilation regression detection: auto-compare new article vs previous version | Must Have |
| T-011 | North Star metric (answer_better_than_previous) must be tracked on every repeated query | Must Have |
| T-012 | Cost regression test: alert if monthly projected cost exceeds $5 | Should Have |

---

## 9. AI / AGENT REQUIREMENTS

| ID | Requirement | Priority |
|----|-------------|----------|
| AG-001 | Cognitive layer must classify query intent before routing: reference / personal / behavioral / future | Must Have |
| AG-002 | Cognitive layer must route to appropriate sources based on intent (wiki for reference, notes for personal, daily for behavioral) | Must Have |
| AG-003 | Cognitive layer must assemble compact pre-filtered context — never dump entire vault into LLM context | Must Have |
| AG-004 | Cognitive layer must apply personal vocabulary from vocabulary.json to all responses | Must Have |
| AG-005 | Cognitive layer must read corrections.json before every operation | Must Have |
| AG-006 | Wiki compilation agent must never include first-person language in compiled articles | Must Have |
| AG-007 | All AI agents must be defined as markdown instruction files in ~/.smriti/agents/global/ | Must Have |
| AG-008 | SKILL.md must be kept current with available commands — auto-inject from commands.json | Must Have |
| AG-009 | Cognitive layer must support three response styles: YOUR_LANGUAGE, SIMPLER_LANGUAGE, PROFESSIONAL_LANGUAGE | Should Have |
| AG-010 | Cognitive layer must log all interactions as training pairs in ~/.smriti/vaults/{vault}/training/pairs.jsonl | Must Have |
| AG-011 | Fine-tuned cognitive layer (Phase 6) must be LoRA-based for efficiency and reversibility | Should Have (Phase 6) |
| AG-012 | Training data collection must begin from day 1 without fine-tuning (collect now, train later) | Must Have |
| AG-013 | Cognitive layer must not generate content for context or connects_to fields under any circumstances | Must Have |
| AG-014 | Search agent must explicitly state "not in vault" rather than answering from training data | Must Have |
| AG-015 | All prompt caching must be enabled for Anthropic API calls (cache_control on system prompts) | Must Have |

---

## 10. OUT-OF-SCOPE ITEMS

The following are explicitly out of scope for MVP (v1.0) and early versions:

| Item | Deferred To | Notes |
|------|-------------|-------|
| All connectors (Spotify, GitHub, Browser, etc.) | Phase 3+ | Build brain first, then give it senses |
| Fine-tuning cognitive layer | Phase 6 (month 6+) | Requires 2000+ training pairs first |
| Custom visualization app (D3.js graph) | Year 2 | Obsidian Graph View is sufficient for now |
| PAKA (autonomous filesystem asset indexer) | Phase 5 | Requires connectors infrastructure first |
| Multi-modal support (embedded images, video) | Year 2 | Text-only for v1 |
| Temporal query interface ("what did I know in March") | Year 2 | Schema snapshots collect data, UI later |
| Mobile sync | Year 3 | Desktop-first always |
| Multi-user / collaboration | Not planned | Single-user assumption baked into design |
| Real-time sub-second consolidation | Long term | Batch processing is sufficient |
| Cross-vault connections | Long term | Single vault focus |
| API layer for external tool integration | Year 3 | After dx42-search proves concept |
| Community connector marketplace | Year 2 | After MCP standard is implemented |
| Autonomous knowledge gap filling (system creates notes) | Long term | Always requires human approval |
| dx42-search perplexity clone | Phase 3 | Not MVP — build core vault first |
| Windows installer polish | Phase 2 | Mac/Linux first, Windows follows |
| Cognitive layer fine-tuning UI | Phase 6 | Command-line only initially |

---

---

## SOURCE BASIS

### Confirmed
- All Must Have functional requirements in sections 1.1–1.9, 1.13–1.14
- Core non-functional requirements (NF-001 through NF-016)
- All security requirements (S-001 through S-012)
- Performance targets (P-001 through P-020) — confirmed from benchmarking design discussion
- UX requirements aligned with explicit user feedback in conversation
- All out-of-scope items explicitly deferred in conversation

### Inferred
- Specific HTTP methods (GET/POST) for API endpoints — implied by REST convention but not all explicitly stated
- performance_log and api_cost_log table structure — implied by benchmarking discussion
- Specific test set size (150 queries) — designed in conversation but exact count may need adjustment
- Windows installer behavior — Mac/Linux confirmed, Windows inferred as parallel

### Suggested
- UX-008 (progressive disclosure: simple/advanced panel mode) — suggested in optimization recommendations, not yet confirmed
- T-012 (cost regression alert at $5) — threshold suggested, not explicitly stated
- S-010, S-011 (path traversal, input validation) — standard security practice, not explicitly discussed

### Needs Confirmation
- Minimum hardware requirements (D-010) — 8GB RAM mentioned, 16GB recommended, but not formally specified
- Whether dx42-search code lives inside vault (04-Output) or separate repo
- Whether wiki-log.db stays separate from vault.db
- Specific configurable thresholds: rough auto-archive days (14), rough auto-delete days (30), consolidation time (3am)
- Whether Windows deployment uses Windows Service or startup folder for server auto-start
- Whether panel plugin progressive disclosure (simple/advanced mode) is v1 or v2 feature
- Exact training pair count required before fine-tuning (conversation says "2000+" — confirm minimum)

---

## RECOMMENDED NEXT FILE
`03_CURRENT_ARCHITECTURE_SNAPSHOT.md`
