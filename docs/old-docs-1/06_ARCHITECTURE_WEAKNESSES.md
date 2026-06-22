# 06_ARCHITECTURE_WEAKNESSES.md
# Smriti -- Architecture Weaknesses
**Extracted from:** Claude conversation (full session)
**Purpose:** Honest critique of the architecture as designed. No softening.
**Date:** 2026-06-11
**Status:** Critique only. Recommendations are in 10_OPTIMIZATION_RECOMMENDATIONS.md.

---

> This document is intentionally critical. The architecture is well-conceived overall,
> but has specific weaknesses that will cause real problems if not addressed before
> or during implementation. These are not hypothetical -- they will happen.

---

## WEAKNESS LEGEND

```
[CRITICAL]  Will cause data loss, security breach, or system failure in production.
[HIGH]      Will cause major UX degradation or performance failure at scale.
[MEDIUM]    Will cause friction, maintenance burden, or limits on capability.
[LOW]       Minor issue. System works but suboptimally.
```

---

## 1. WEAK ASSUMPTIONS

---

### W-WA-001 -- Assumes Daily Note Habit Will Form
**Severity:** [HIGH]

**The assumption:**
The entire behavioral layer (patterns, velocity tracking, mood correlation, future awareness, psychological fingerprinting, AGI training data) depends on consistent daily note writing. The design treats this as a given.

**Why it is weak:**
The user wrote 4 daily notes in 6 months before this conversation. That is a 97.8% skip rate. The entire behavioral intelligence of the system -- its most unique and irreplaceable feature -- collapses to zero if daily notes are not written.

**What breaks:**
- Weekly digest: no data
- Behavioral correlations: no data
- Future awareness layer: guesses not patterns
- Psychological fingerprint for AI training: empty
- Mood/energy correlations with learning quality: no data
- UltraThink behavioral observations: fabricated

**The hard truth:**
If the daily note habit does not form within the first 30 days, the system is just a fancy markdown folder with a Python backend. The architecture has no mechanism to enforce habit formation. It relies on willpower, which the user's own history shows is insufficient.

**What is missing:**
- Friction-reducing design (2-field minimum, voice capture, mobile shortcut)
- Habit tracking for the habit itself
- System feedback when daily notes are skipped
- Degraded-mode warning when behavioral data is insufficient

---

### W-WA-002 -- Assumes context Field Will Be Filled Honestly
**Severity:** [HIGH]

**The assumption:**
The context field is described as "the most valuable field in the system" and "the psychological fingerprint." The architecture treats it as reliably filled with genuine internal monologue.

**Why it is weak:**
context is optional. There is no enforcement. The user will be tired, rushed, or self-conscious. The field will either be empty (useless) or performative ("interesting concept" -- useless). Genuine, raw, embarrassing internal monologue requires sustained psychological safety and habit.

**What breaks:**
- Wiki compilation quality (context ignored if empty)
- Cross-domain insight detection (requires honest connects_to, which requires honest context)
- AI training data quality (empty context = generic training signal)
- Reconstruction layer personal insight surfacing (nothing to surface)

**The hard truth:**
The system is designed around the best version of the user's note-taking behavior. In practice, most context fields will be empty or generic. The architecture does not degrade gracefully when this happens. It just silently becomes a worse RAG system.

---

### W-WA-003 -- Assumes connects_to Will Surface Non-Obvious Insights
**Severity:** [MEDIUM]

**The assumption:**
The connects_to field captures "non-obvious cross-domain insights that only the human can perceive." The relationship graph's most valuable edges come from here.

**Why it is weak:**
Non-obvious cross-domain insight is hard cognitive work. It requires the user to:
1. Notice an unexpected pattern
2. Remember it while writing a note
3. Open the YAML and add it
4. Know which note to link to

In practice, users will leave connects_to empty or fill it with obvious same-domain connections (Cpp-BinaryFileIO -> Cpp-Streams) that are already captured by Obsidian backlinks automatically.

**What breaks:**
- Relationship graph never develops meaningful cross-domain edges
- UltraThink finds no bridges to suggest (they were never built)
- Wiki cross-domain articles never get compiled (no connects_to to trigger them)
- The most unique value proposition of the system never materializes

---

### W-WA-004 -- Assumes RAG-Augmented Cognitive Layer is "Good Enough" in Phase 1
**Severity:** [MEDIUM]

**The assumption:**
The RAG-augmented cognitive layer (Phase 1, no fine-tuning) will be useful from day 1 because it reads corrections.json and vocabulary.json.

**Why it is weak:**
On day 1:
- corrections.json is empty
- vocabulary.json is empty
- patterns.json is empty
- query_history is empty
- The cognitive layer is identical to a generic LLM with a system prompt

The system will feel generic and impersonal for months. Users expecting "personalized AI" from the start will be disappointed. The cold start problem is underemphasized in the design.

**The hard truth:**
The system is genuinely not much better than "ChatGPT but with your notes" for the first 3-6 months. The architecture is designed for a mature state that requires months of data to reach. Onboarding expectations are not calibrated to this reality.

---

## 2. POSSIBLE BOTTLENECKS

---

### W-PB-001 -- Sequential Wiki Compilation Does Not Scale
**Severity:** [HIGH]

**The bottleneck:**
wiki_compiler.py compiles notes sequentially. Two LLM calls per article (summary pass + full content pass). At 50 notes in the cpp domain:

```
50 articles x 2 LLM calls x avg 15 seconds = 25 minutes
```

At 200 notes:

```
200 articles x 2 LLM calls x 15 seconds = 100 minutes
```

Running `/wiki-compile all` on a mature vault is a 2-3 hour blocking operation.

**Likely cause:**
Design prioritized correctness over performance. Sequential is simpler to implement. Parallel was acknowledged but not implemented in the design.

**Impact:**
Users stop running wiki-compile. Wiki goes stale. The entire compiled knowledge layer degrades.

**Recommendation:**
asyncio parallel compilation for cloud API (I/O-bound). ThreadPoolExecutor for Ollama (CPU-bound). At minimum: 5 concurrent compilations.

---

### W-PB-002 -- Reconstruction Layer at Scale (7 Sources Per Query)
**Severity:** [HIGH]

**The bottleneck:**
Every query assembles context from 7 sources:
1. Wiki article retrieval (SQLite + embedding search)
2. Knowledge notes retrieval (SQLite + embedding search)
3. Schema evolution query (SQLite)
4. Association graph traversal (SQLite graph query)
5. Context field retrieval (SQLite)
6. Connector data (HTTP call if active)
7. Quality signal lookup (SQLite)

At 5000+ notes, steps 1, 2, and 4 become slow without proper indexing and query optimization.

**Compound problem:**
If the cognitive layer does two-pass retrieval (summaries first, then full content), the total round trips are:

```
Pass 1: 2 SQLite queries + 2 embedding searches
LLM call 1 (intent/selection)
Pass 2: N file reads for selected notes
LLM call 2 (synthesis)
= 4 DB queries + 2 LLM calls + N file reads per query
```

Target: < 3 seconds p50. This is achievable at 500 notes. At 5000 notes without optimization, it fails.

**Recommendation:**
Pre-indexed views in SQLite. Embedding search limited to top 20 candidates. Association graph traversal depth limited to 2 hops. Connector calls async/non-blocking.

---

### W-PB-003 -- Nightly Consolidation Decay Pass on All Notes
**Severity:** [MEDIUM]

**The bottleneck:**
Consolidation applies forgetting curve decay to every note and every relationship edge nightly:

```
1000 notes x decay calculation = 1000 SQLite updates
5000 relationship edges x decay = 5000 SQLite updates
```

At scale:

```
10,000 notes + 50,000 edges = 60,000 SQLite updates per night
```

Even with batch updates, 60,000 rows per night is significant for a consumer device that may be sleeping.

**Likely cause:**
Consolidation was designed for correctness. Batch efficiency was not specified.

**Recommendation:**
Batch UPDATE statements. Only update notes/edges where decay would change strength by > 0.01 (skip stable notes). Use SQLite WAL mode for better concurrent performance.

---

### W-PB-004 -- Full Vault Embedding Generation on Model Change
**Severity:** [MEDIUM]

**The bottleneck:**
If the embedding model changes (better model available, nomic-embed-text replaced):
- All 5000+ notes must be re-embedded
- All 200+ wiki articles must be re-embedded
- At 5 seconds per note: 7+ hours to regenerate

This is a known limitation but has no designed mitigation.

**Recommendation:**
Store which model generated each embedding (model_id field in embeddings.db). Enable incremental re-embedding of changed notes only when model upgrades. Accept that full re-embedding requires overnight run.

---

## 3. OVERENGINEERING RISKS

---

### W-OE-001 -- 8 Cognitive Algorithms Before Vault Has Content
**Severity:** [HIGH]

**The overengineering:**
The cognitive layer includes 8 algorithms:
1. Consolidation engine
2. Association engine
3. Schema tracker
4. Forgetting curve
5. Contradiction detector
6. Reconstruction layer
7. UltraThink loop
8. Future awareness layer

All 8 are designed in detail. All 8 have been placed in Phase 2.

**The reality:**
With < 100 notes (current state):
- Consolidation: no co-accessed pairs to strengthen
- Association: no query history to find patterns
- Schema tracker: 1 snapshot = no delta = no insight
- Forgetting curve: all notes at 0.7 strength = meaningless
- Contradiction detector: false positives on sparse data
- Reconstruction: assembles from 1-2 sources, not 7
- UltraThink: finds "vault has no connections" (because there are none)
- Future awareness: "you have not written notes recently" (obvious)

8 algorithms running on 50 notes produces noise, not intelligence. The user will see meaningless output and conclude the system does not work.

**The hard truth:**
This is the textbook definition of overengineering. Design the algorithm. Build it only when data justifies it.

**Recommended phasing:**
- Vault < 50 notes: no cognitive algorithms. Just vault_scan + wiki_compile.
- 50-200 notes: forgetting curve only (most immediately useful).
- 200-500 notes: contradiction detector + basic association.
- 500+: full algorithm suite.

---

### W-OE-002 -- 45+ Panel Buttons Before Core Features Work
**Severity:** [MEDIUM]

**The overengineering:**
The panel specification includes 45+ distinct buttons across 8 sections. Buttons that depend on:
- wiki compilation (not yet built)
- cognitive algorithms (not yet built)
- benchmarking system (not yet built)
- connectors (explicitly deferred to Phase 3)
- dx42-search (explicitly deferred to Phase 3)
- fine-tuned cognitive layer (Phase 6)

In v1.0, perhaps 8-10 buttons are actually functional. The rest will show placeholder states, broken states, or nothing.

**The hard truth:**
A panel with 35 broken buttons and 10 working ones looks worse than a panel with 10 working buttons. It signals an unfinished product more loudly than a minimal panel does.

**Recommendation:**
Panel v1.0 should have exactly the buttons that work. Add sections as features are built. No placeholder sections.

---

### W-OE-003 -- YAML Schema Has 25+ Fields on Day 1
**Severity:** [MEDIUM]

**The overengineering:**
The final YAML schema has 25+ fields including:
- strength (meaningless at 0.7 for all notes)
- access_count (0 for all notes, nobody queries it yet)
- schema_cluster (empty until first wiki compilation)
- compiled_version (empty until cognitive layer has versions)
- has_contradiction (false for all notes, detector not built)
- contradicts (empty for all notes)

These fields add visual noise to every note without providing value until the corresponding features are built and data accumulates.

**The hard truth:**
A YAML frontmatter with 25 fields, most empty, discourages note-taking. The friction of seeing an incomplete schema on every note is real.

**Recommendation:**
Template v1.0 uses 8-field minimum schema as explicitly agreed in conversation. Additional fields added to template when the system that uses them is built.

---

### W-OE-004 -- Three Separate SQLite Databases
**Severity:** [LOW]

**The overengineering:**
Three separate files: vault.db, embeddings.db, wiki-log.db. The separation is principled (different concerns, different sizes, different update patterns). But in practice:

- wiki-log.db is a few KB of append-only records
- It requires separate connection management
- Separate backup considerations
- Separate migration handling

**Recommendation:**
Merge wiki-log.db into vault.db as a `compilations` table. Clean enough. Three separate SQLite files is unnecessary complexity at this scale.

---

## 4. UNDERENGINEERING RISKS

---

### W-UE-001 -- Zero Error Handling Designed
**Severity:** [CRITICAL]

**The underengineering:**
The entire 8-layer architecture assumes happy path execution. There is no designed error handling for:
- LLM API failures
- Database corruption
- File write conflicts
- Git operation failures
- Network timeouts
- Model loading failures
- Invalid YAML in source notes

**Why this is critical:**
Error handling is not an implementation detail. It is a core architectural concern. Without error handling:
- Silent data corruption is possible
- Partial writes leave inconsistent state
- Users see crashes with no useful information
- Recovery from failure requires manual intervention

**The hard truth:**
This is the single most dangerous gap in the architecture. A system with beautiful algorithms and no error handling will feel broken in production.

---

### W-UE-002 -- YAML Write-Back Has No Safety Mechanism
**Severity:** [CRITICAL]

**The underengineering:**
yaml_fill.py generates metadata and writes it back to .md files. Obsidian holds file handles. Python writes directly to the filesystem.

This is a data corruption waiting to happen.

Specific failure scenarios:
1. Obsidian autosaves at the same moment Python writes -- partial overwrite
2. Python crashes after writing 50% of YAML -- malformed frontmatter
3. Encoding mismatch between Python and Obsidian -- corrupted characters
4. File locked by Obsidian on Windows -- silent failure

**The hard truth:**
The first time yaml_fill.py writes to a file that Obsidian has open, and the user's note is corrupted, they will lose trust in the entire system permanently. This is a one-strike failure mode.

---

### W-UE-003 -- No Locking on vault.db
**Severity:** [HIGH]

**The underengineering:**
vault_scan.py, wiki_compiler.py, consolidation.py, and the FastAPI server all write to vault.db. SQLite handles concurrent reads well but concurrent writes poorly. Without explicit locking:

- Consolidation running at 3am while user queries via panel = write-write conflict
- vault_scan.py and wiki_compiler.py running simultaneously = connection busy errors
- Multiple panel clicks triggering simultaneous server requests = SQLite "database is locked" errors

**Recommendation:**
SQLite WAL (Write-Ahead Logging) mode. Single-writer queue in the server. Never allow concurrent writes.

---

### W-UE-004 -- Security Layer Essentially Absent
**Severity:** [HIGH]

**The underengineering:**
The server binds to localhost. That is the only security control. No:
- Input validation
- Rate limiting
- Authentication token
- Path traversal prevention
- SQL injection prevention on FTS5 queries
- Prompt injection safeguards

On a personal machine with no other users, the risk is low. But:
- Shared machines (family, dorm, office): high risk
- Future networking of the system: catastrophic risk
- Malicious Obsidian plugin calling the API: possible

**The hard truth:**
Security is cheapest to add at design time and most expensive to retrofit. Building with zero security controls creates technical debt that is painful to pay later.

---

### W-UE-005 -- No Versioning on API Endpoints
**Severity:** [HIGH]

**The underengineering:**
All endpoints are unversioned: /vault/scan, /wiki/compile, /search. When the API changes:
- Old panel plugin versions break immediately
- Old CLI versions break immediately
- Old AI agent configs break immediately

An open source project with versioned users in the wild cannot break their installations on every release.

**Recommendation:**
All endpoints under /v1/ from day 1. Never remove endpoints in a minor version. Mark deprecated before removal.

---

## 5. COUPLING ISSUES

---

### W-CI-001 -- Cognitive Layer Tightly Coupled to File Paths
**Severity:** [MEDIUM]

**The coupling:**
Scripts reference vault paths directly from config.json. vault_root, wiki_path, knowledge_path, daily_path are all hardcoded path strings. If the vault is moved or restructured, every script needs updated config and potentially code changes.

**Better approach:**
Path resolution through a single PathResolver class. All scripts ask PathResolver for paths. PathResolver reads config.json. Vault restructuring requires updating config.json only.

---

### W-CI-002 -- Panel Plugin Directly Calls Specific Endpoints
**Severity:** [MEDIUM]

**The coupling:**
Each panel button calls a specific API endpoint. If the endpoint URL changes, the button breaks. If the endpoint is renamed, the button breaks. There is no abstraction layer.

**Better approach:**
Panel reads commands.json for endpoint URLs. Button action = commands.json lookup. Endpoint URL change = update commands.json only. Panel code unchanged.

---

### W-CI-003 -- CLAUDE.md is Both Config and Instruction
**Severity:** [LOW]

**The coupling:**
CLAUDE.md serves as both wiki agent instructions (what to do) and wiki config (tone, cross-linking rules, field requirements). These concerns should be separate:
- Instructions: how the wiki agent behaves (rarely changes)
- Config: tone preferences, specific rules (changes as system matures)

**Better approach:**
wiki_agent.md for instructions. wiki_config.json for configurable parameters (tone level, cross-link density, article length target).

---

## 6. UNCLEAR BOUNDARIES

---

### W-UB-001 -- Unclear Boundary Between vault.db and .md YAML
**Severity:** [HIGH]

**The problem:**
vault.db is supposed to be an index of the .md files. But some data lives only in vault.db (relationships, schema_snapshots, query_history) and some only in .md files (context, body content). Some lives in both (summary, keywords, status).

When there is a conflict -- vault.db says status:complete, .md file says status:draft -- which wins?

**Specific conflict scenarios:**
1. User edits YAML directly in Obsidian. vault.db not updated until next scan. Panel reads stale data.
2. Python writes status to vault.db. .md file not updated. Obsidian shows wrong status.
3. vault.db is deleted and regenerated from .md files. Relationships table is lost.

**The hard truth:**
The .md file must always be the source of truth for YAML fields. vault.db must always be treated as a derived index, never as primary storage. This rule is not stated explicitly anywhere in the architecture.

---

### W-UB-002 -- Unclear Ownership of YAML Write Operations
**Severity:** [HIGH]

**The problem:**
YAML fields can be written by:
1. Templater (on note creation)
2. Text Generator plugin (when user triggers)
3. yaml_fill.py (Python script via server)
4. Obsidian Metadata Menu plugin (user clicking dropdown)
5. User editing YAML directly in Obsidian

There is no authority hierarchy. Which write wins if two happen simultaneously? How does vault.db stay synchronized when Obsidian's Metadata Menu writes directly to the file?

**Recommendation:**
Single-writer principle for each field category:
- Auto fields (id, date, strength): Python only, never Obsidian plugins
- AI fields (summary, keywords): Python via server, with Obsidian confirmation
- Human fields (context, connects_to, topic): Obsidian only, Python never touches
- Dropdown fields (type, status, domain): Metadata Menu or Python, explicit sync trigger

---

### W-UB-003 -- Unclear Scope of "Cognitive Layer" Term
**Severity:** [LOW]

**The problem:**
"Cognitive layer" is used inconsistently throughout the conversation to mean:
1. The fine-tuned Qwen2.5 7B model (the LLM itself)
2. The Python orchestration code (cognitive_layer.py)
3. All cognitive algorithms together (Layer 6 + Layer 7)

When someone says "the cognitive layer processes this query," it is unclear whether they mean the LLM, the Python code, or the combined system.

**Recommendation:**
Standardize terminology:
- "Cognitive algorithms" = Layer 6 (Python scripts: consolidation, forgetting, etc.)
- "LLM orchestrator" = cognitive_layer.py (the Python code)
- "Personal model" = the fine-tuned Qwen2.5 7B weights
- "Cognitive system" = all three together

---

## 7. SINGLE POINTS OF FAILURE

---

### W-SF-001 -- FastAPI Server is a Single Point of Failure
**Severity:** [HIGH]

**The failure:**
Everything routes through localhost:7823. If the server crashes:
- Panel plugin: completely dead
- CLI commands: may work (direct import) or fail (if they route through server)
- AI agent: completely dead

The server crash scenario has no designed recovery:
- Server crashes at 2am during consolidation
- Consolidation is half-complete
- vault.db is in inconsistent state
- Server does not restart automatically
- User opens Obsidian at 9am: panel is dead
- User does not know how to restart server

**Recommendation:**
Server auto-restart on crash (via supervisor, systemd Restart=always, launchd). Consolidation uses SQLite transactions for atomicity. CLI falls back to direct import mode if server is unreachable.

---

### W-SF-002 -- vault.db Has No Redundancy
**Severity:** [HIGH]

**The failure:**
vault.db contains:
- Entire relationship graph (cannot be rebuilt from .md files)
- Query history (cannot be rebuilt)
- Training pairs (cannot be rebuilt)
- Schema snapshots (cannot be rebuilt)
- Performance logs and cost logs (cannot be rebuilt)

If vault.db is corrupted or deleted:
- The relationship graph is permanently lost
- Months of behavioral history is gone
- Training data for cognitive layer is gone

A single .db file with no backup, no replication, no redundancy.

**Recommendation:**
Daily auto-backup of vault.db to vault/05-System/Brain/DB-Backup/vault-{date}.db. Keep 7 days. Small file, negligible storage.

---

### W-SF-003 -- Ollama Dependency for Local Intelligence
**Severity:** [MEDIUM]

**The failure:**
Local embedding generation, cognitive layer inference, and vision description all depend on Ollama running. If Ollama crashes or fails to load a model:
- No new embeddings: semantic search degrades
- Cognitive layer unavailable: falls back to cloud (costs money)
- Vision connector unavailable: asset descriptions cannot be generated

No designed health check or auto-restart for Ollama.

**Recommendation:**
Health check: /health endpoint verifies Ollama is running and models are loaded. Panel shows warning if Ollama is down. Auto-restart Ollama via supervisor if possible.

---

## 8. SCALING PROBLEMS

---

### W-SP-001 -- Consolidation Cannot Run on Mobile or Low-Power Device
**Severity:** [MEDIUM]

**The problem:**
Nightly consolidation runs at 3am. It requires:
- Machine to be on
- Machine not to be sleeping
- Server to be running (or cron job available)
- vault.db available and writable

On a laptop that sleeps at night (most laptops), consolidation never runs at 3am.

**Impact:**
The system accumulates decay debt. Relationships are never strengthened. Schema snapshots are not taken. The "living brain" never actually lives.

**Recommendation:**
Consolidation runs on next vault open if > 24 hours have passed since last run. Not a scheduled time. A trigger based on elapsed time. Works on any sleep/wake schedule.

---

### W-SP-002 -- Wiki Compilation Timeout on Large Domains
**Severity:** [MEDIUM]

**The problem:**
A domain with 200 eligible notes takes ~100 minutes sequential compilation. FastAPI has no designed timeout for long-running operations. The HTTP connection will timeout (default 30-120 seconds in most clients).

**Impact:**
User clicks "Wiki Compile" in panel. After 2 minutes, the panel shows an error. Compilation actually continues in background (maybe). User has no feedback. Clicks again. Two compilations running simultaneously. Chaos.

**Recommendation:**
Long-running operations use background task pattern. FastAPI returns task_id immediately. Panel polls /task/{id}/status. User sees real-time progress. No timeout issues.

---

### W-SP-003 -- UltraThink on 1000-Node Graph Takes Hours
**Severity:** [LOW]

**The problem:**
UltraThink analyzes the entire relationship graph. At 1000 notes with average 5 connections each = 5000 edges. Graph analysis at this scale:
- Path finding: O(V + E) minimum
- Cluster detection: O(V log V) minimum
- Missing bridge detection: multiple passes

For complex algorithms on a personal laptop without GPU, this could take 30-60 minutes.

**Recommendation:**
UltraThink is a background job with progress tracking. User is not blocked. Panel shows "UltraThink running... (estimated 45 min)". Results appear when complete.

---

## 9. MAINTAINABILITY RISKS

---

### W-MR-001 -- CLAUDE.md Quality Determines Wiki Quality
**Severity:** [HIGH]

**The risk:**
Every wiki article's quality is determined by how well CLAUDE.md instructs the wiki agent. A bad CLAUDE.md produces:
- Wrong tone (too casual or too formal)
- Missing cross-links
- Ignoring context fields
- Generic content indistinguishable from Wikipedia
- Incorrect structure

CLAUDE.md will need continuous refinement as the system matures. But:
- There is no versioning for CLAUDE.md
- There is no way to re-compile with improved CLAUDE.md without re-running full wiki compilation
- There is no evaluation framework for CLAUDE.md quality

**Recommendation:**
CLAUDE.md version tracked in wiki-log.db. When CLAUDE.md changes, all compiled articles are automatically flagged as stale. Users can selectively recompile with new instructions.

---

### W-MR-002 -- corrections.json Grows Without Bound
**Severity:** [MEDIUM]

**The risk:**
Every human correction adds an entry to corrections.json. After 12 months of active use:
- Hundreds of corrections
- Contradicting corrections (early corrections overridden by later ones)
- Corrections for context that no longer exists

The cognitive layer reads ALL corrections before every operation. At 500 corrections, the context injection becomes significant.

**Recommendation:**
Corrections have a confidence score that decays over time. Old contradicted corrections are removed at quarterly fine-tune. corrections.json is summarized into patterns.json periodically. Raw corrections archived.

---

### W-MR-003 -- Patterns Files Have No Schema Validation
**Severity:** [LOW]

**The risk:**
corrections.json, vocabulary.json, patterns.json are written by various Python scripts and human editing. No schema validation means:
- A typo in corrections.json breaks the cognitive layer on load
- An extra comma makes JSON invalid
- AI writes invalid JSON to a patterns file
- Cognitive layer crashes silently or produces wrong output

**Recommendation:**
JSON schema validation on startup for all pattern files. Clear error message if invalid. Backup created before any write.

---

## 10. MIGRATION RISKS

---

### W-MIG-001 -- Existing Vault Notes Are Not Schema-Compatible
**Severity:** [HIGH]

**The risk:**
dx42 has an existing vault with notes that:
- Have no `id` field
- Have no `summary` field
- Have no `strength` field
- Have no `type` field on many notes
- Have inconsistent YAML structure
- Mostly contain LLM copy-paste without personal sections
- Have no `compiled` or `obsolete` fields

The system requires notes to conform to the schema before they can be indexed, compiled, or used intelligently.

**The hard truth:**
The existing vault is essentially incompatible with the system as designed. Migrating 200+ existing notes to the new schema is a significant manual effort that the architecture has no designed path for.

**Recommendation:**
vault_scan.py must handle missing fields gracefully (use defaults). Batch migration tool: reads existing notes, adds missing YAML fields with defaults, writes back. User reviews sample before full run.

---

### W-MIG-002 -- No Path from Old Vault Structure to New
**Severity:** [MEDIUM]

**The risk:**
dx42's vault had folders like 04-Code, 05-Study, 13-Rough, 14-Scrap that have been renamed/reorganized. Notes inside them have `branch` values pointing to old paths. The `parent` field links to old index notes that may have been renamed.

After restructuring:
- Old wikilinks may be broken (if Obsidian did not auto-update)
- `branch` fields in YAML still reference old paths
- `parent` fields reference notes that were renamed

**Recommendation:**
vault_scan.py detects branch/parent mismatches and reports them. Separate migration report shows all inconsistencies. User fixes with panel "Conflict Finder."

---

---

## WEAKNESS SUMMARY

```
CATEGORY                    TOTAL    CRITICAL    HIGH    MEDIUM    LOW
--------                    -----    --------    ----    ------    ---
Weak Assumptions              4         0          2       2         0
Possible Bottlenecks          4         0          2       2         0
Overengineering Risks         4         0          2       2         0
Underengineering Risks        5         2          2       1         0
Coupling Issues               3         0          0       2         1
Unclear Boundaries            3         0          2       0         1
Single Points of Failure      3         0          2       1         0
Scaling Problems              3         0          0       2         1
Maintainability Risks         3         0          1       1         1
Migration Risks               2         0          1       1         0
--------                    -----    -----       ----    ------    ---
TOTAL                        34         2         14      14         4
```

**Two CRITICAL weaknesses:**
1. W-UE-001 -- Zero error handling designed anywhere
2. W-UE-002 -- YAML write-back has no safety mechanism

**The most dangerous combination:**
W-WA-001 (daily note habit unlikely) + W-WA-002 (context field not filled honestly) + W-WA-003 (connects_to stays empty) means the three most unique features of the system -- behavioral intelligence, psychological fingerprinting, and cross-domain insight -- will never materialize for most users including dx42.

The architecture is well-designed for an idealized user who:
- Writes daily notes every day without fail
- Fills context with raw honest internal monologue
- Regularly adds non-obvious cross-domain connects_to links
- Has a mature vault with 500+ processed notes

The actual user (dx42 at current state) has:
- 4 daily notes in 6 months
- Mostly LLM copy-paste notes without context fields
- Zero connects_to entries
- ~200 inconsistently formatted notes

The gap between the designed system and the actual current state is the most important architectural risk in this project.

---

---

## SOURCE BASIS

### Confirmed
- All bottlenecks and overengineering risks are based on explicit design choices in the conversation
- W-WA-001 (daily note habit) based on user explicitly stating 4 notes in 6 months
- W-UE-001 (zero error handling) confirmed by complete absence in conversation
- W-UE-002 (YAML write-back) confirmed by gap analysis
- W-OE-001 (8 algorithms before content) based on Phase 2 timeline vs current vault state

### Inferred
- W-PB-001 (sequential compilation timing) -- calculations based on typical LLM latency
- W-SF-001 (server SPOF) -- standard distributed systems concern, not discussed
- W-SP-002 (HTTP timeout on long operations) -- standard HTTP behavior

### Suggested
- W-MR-001 (CLAUDE.md versioning) -- best practice not discussed in conversation
- W-MR-002 (corrections.json growth) -- logical extrapolation, not discussed

### Needs Confirmation
- Whether W-UB-001 (vault.db vs .md truth) will be formally resolved in architecture
- Whether W-UE-002 (YAML write-back) will use Obsidian Local REST API or another approach
- Whether W-SF-002 (vault.db backup) will be implemented in v1.0 or deferred

---

## RECOMMENDED NEXT FILE
`07_FEATURE_OPPORTUNITIES.md`
