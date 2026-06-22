# 04_UNRESOLVED_QUESTIONS.md
# Smriti -- Unresolved Questions
**Extracted from:** Claude conversation (full session)
**Purpose:** Questions that must be answered before or during implementation
**Date:** 2026-06-11
**Status:** None of these are answered. All block or affect implementation.

---

## PRIORITY LEGEND

```
[CRITICAL] Blocks implementation. Cannot proceed without answer.
[HIGH]     Affects major architecture decisions.
[MEDIUM]   Affects specific component design.
[LOW]      Nice to resolve but can defer.
```

---

## 1. PRODUCT SCOPE

---

### Q-PS-001 -- What is the actual v1.0 scope boundary?
**Priority:** [CRITICAL]

**Question:**
The conversation oscillated between "build everything" and "just start with 3 sentences tonight." There is no formally agreed v1.0 feature list. What is the hard cutoff?

**Why it matters:**
Without a locked scope, implementation will never start. The system as designed is 2-3 years of work. v1.0 needs to be 2-3 months.

**Options:**
- Option A (minimal): vault structure + templates + Templater + daily note habit. Zero Python. Zero plugin. Month 1 only.
- Option B (core): Option A + vault_scan.py + wiki_compiler.py + basic search CLI. No panel plugin yet. Month 1-3.
- Option C (functional): Option B + panel plugin v1 + consolidation + forgetting curve. Month 1-6.

**Recommended default:** Option B. Build Python backend first. Panel plugin second. Never try to build everything at once.

---

### Q-PS-002 -- Is dx42-search part of v1.0 or not?
**Priority:** [HIGH]

**Question:**
Conversation deferred dx42-search to Phase 3. But it was also described as a key feature. Is it in v1.0 or not?

**Why it matters:**
dx42-search requires SearXNG (Docker), a separate config, a hybrid search architecture, and intent detection. That is significant scope.

**Options:**
- Option A: Completely out of v1.0. Pure vault search only.
- Option B: Vault-only mode of dx42-search in v1.0 (no web). Web added later.
- Option C: Full dx42-search in v1.0.

**Recommended default:** Option A. Vault search is the core value. Web search is additive.

---

### Q-PS-003 -- Who is the actual target user beyond dx42?
**Priority:** [MEDIUM]

**Question:**
The system was designed for one person (dx42). If open-sourced, who is the next user? The setup currently assumes:
- Developer comfortable with terminal
- Obsidian user
- Can run Python scripts
- Has Anthropic API key
- Has 16GB RAM for local models

**Why it matters:**
Target user determines installer complexity, documentation depth, fallbacks for missing hardware, and whether the system needs a simpler onboarding path.

**Options:**
- Option A: Developer-only. No handholding. Raw README.
- Option B: Technical user. Good documentation, one-command install, clear hardware requirements.
- Option C: Non-technical user someday. Requires GUI installer, no terminal required.

**Recommended default:** Option B for open source release. Option A for initial personal use.

---

## 2. TARGET USERS

---

### Q-TU-001 -- What happens if Ollama is not installed?
**Priority:** [HIGH]

**Question:**
Installer pulls Ollama models. But what if Ollama is not installed, GPU is too weak for 7B model, or user wants cloud-only?

**Why it matters:**
Fallback strategy affects the entire cognitive layer design and installer logic.

**Options:**
- Option A: Require Ollama. Hard dependency. Installer fails if not present.
- Option B: Detect Ollama. If missing, fall back to cloud-only mode (Anthropic API for everything). Slower, costs more.
- Option C: Cloud-only mode as a first-class option. Ollama optional.

**Recommended default:** Option B. Graceful degradation to cloud. Ollama strongly recommended.

---

### Q-TU-002 -- What is the minimum hardware requirement?
**Priority:** [MEDIUM]

**Question:**
Conversation mentioned 8GB RAM minimum and 16GB recommended. But the 7B cognitive layer model requires ~8GB VRAM on GPU or significant RAM for CPU inference.

**Why it matters:**
Affects installer warnings, documentation, and whether system works on budget hardware.

**Options:**
- Option A: 8GB RAM minimum, CPU inference only. Slow but functional.
- Option B: 16GB RAM minimum. No exceptions.
- Option C: 8GB RAM minimum with cloud fallback for cognitive layer. Local only for embeddings.

**Recommended default:** Option C. Most accessible without sacrificing capability.

---

## 3. ARCHITECTURE

---

### Q-AR-001 -- Does wiki-log.db stay separate from vault.db?
**Priority:** [MEDIUM]

**Question:**
Three separate SQLite files were designed (vault.db, embeddings.db, wiki-log.db). The conversation noted this as an open question. Merging wiki-log into vault.db simplifies the stack.

**Why it matters:**
Affects db/schema/ structure, db.py queries, and migration strategy.

**Options:**
- Option A: Keep separate. wiki-log.db is append-only audit log. Clean separation.
- Option B: Merge into vault.db as a compilations table. Simpler. One file.

**Recommended default:** Option B. One less file to manage. compilations table in vault.db is sufficient.

---

### Q-AR-002 -- Where does dx42-search code live?
**Priority:** [MEDIUM]

**Question:**
Conversation placed dx42-search config in Brain/Projects/ (inside vault) and code in 04-Output/CodeProjects/ (also inside vault). But it is a separate application, not just a project note.

**Why it matters:**
If dx42-search is a standalone app it should have its own repo. If it is a script it belongs in ~/.smriti/scripts/.

**Options:**
- Option A: ~/.smriti/scripts/dx42_search.py. Part of Smriti backend. Same server.
- Option B: Separate repo. dx42/dx42-search. Independent project.
- Option C: 04-Output/CodeProjects/dx42-search/ with its own Python project structure.

**Recommended default:** Option A. Simpler. dx42-search is a feature of Smriti, not a separate product. New route on the FastAPI server: /dx42-search.

---

### Q-AR-003 -- How does the panel plugin get the vault path?
**Priority:** [HIGH]

**Question:**
The panel plugin needs to know the vault path to call the right server endpoints (since multiple vaults can exist). How does it get this?

**Why it matters:**
If the server handles multiple vaults, the plugin must send a vault identifier with every request. If single-vault only, simpler.

**Options:**
- Option A: Plugin reads Brain/config.json from current vault path (Obsidian knows its own vault path). Sends vault_id with every request.
- Option B: Server detects active vault from a running context (less clean).
- Option C: Single-vault only for v1. No multi-vault support yet. Plugin hardcoded to one vault path.

**Recommended default:** Option A. Clean. Obsiditi knows its own vault. config.json has the vault_id.

---

### Q-AR-004 -- How does the server know which vault to operate on per request?
**Priority:** [HIGH]

**Question:**
Multiple vaults can point to one ~/.smriti/ installation. Every API request needs to target the correct vault's data (vault.db, embeddings.db, markdown files).

**Why it matters:**
All Python scripts need to know the vault root path to read/write files and query the right database.

**Options:**
- Option A: vault_id header on every request. Server looks up ~/.smriti/vaults/{vault_id}/config.json.
- Option B: Separate server instance per vault (different ports). Simple but not scalable.
- Option C: Single vault only for v1. vault path hardcoded in config at startup.

**Recommended default:** Option A for correctness. Option C for v1 simplicity if multi-vault is deferred.

---

### Q-AR-005 -- Is the FastAPI server always running or started on demand?
**Priority:** [HIGH]

**Question:**
The panel checks server health on load and shows "Start Server" if down. But should the server auto-start with the OS, or only when Obsidian opens?

**Why it matters:**
Affects installer (create system service vs not), user experience (delay on first panel open), and nightly consolidation (3am job requires server or separate scheduler).

**Options:**
- Option A: System service (launchd/systemd/Windows Service). Always running. Nightly consolidation works.
- Option B: Start when Obsidian opens (via plugin). Stop when Obsidian closes. No always-on.
- Option C: Hybrid. Panel starts server. Consolidation runs as separate cron job independent of server.

**Recommended default:** Option C. Most practical. Panel starts server for interactive use. Cron handles nightly consolidation separately.

---

### Q-AR-006 -- How are DB migrations handled when schema evolves?
**Priority:** [HIGH]

**Question:**
Conversation confirmed schema must be additive (fields added never removed). But there is no migration system designed. How does vault.db get updated when a new version of Smriti adds columns?

**Why it matters:**
Without migrations, a schema change breaks the installation for existing users. ALTER TABLE in SQLite is limited.

**Options:**
- Option A: Alembic (SQLAlchemy migration tool). Standard but heavy for SQLite.
- Option B: Hand-written SQL migration files in db/migrations/. Run sequentially on startup.
- Option C: Check on startup: if column missing, ADD COLUMN with default. Simple, covers additive-only changes.
- Option D: VERSION file tracks schema version. Run migrations/NNN.sql on startup if VERSION < current.

**Recommended default:** Option D. Simple, versioned, explicit. Matches the additive-only constraint.

---

### Q-AR-007 -- Where do training pairs live: per-vault or global?
**Priority:** [MEDIUM]

**Question:**
Training pairs (pairs.jsonl) are collected from interactions. If multiple vaults exist, are training pairs per-vault or merged globally?

**Options:**
- Option A: Per-vault. ~/.smriti/vaults/{vault_id}/training/pairs.jsonl
- Option B: Global. ~/.smriti/training/pairs.jsonl. All vaults contribute.

**Recommended default:** Option A. Training data should reflect the specific vault's knowledge domain. Cross-vault contamination is a risk.

---

## 4. BACKEND

---

### Q-BE-001 -- What is the exact folder-to-domain mapping in config?
**Priority:** [HIGH]

**Question:**
yaml_fill.py auto-detects domain and lang from folder path. This requires a configurable mapping. What is the exact format and who maintains it?

**Why it matters:**
If the mapping is hardcoded, users cannot customize. If it is in config.json, the installer must generate it from the vault structure.

**Options:**
- Option A: config.json contains folder_map section. User edits to add new folders.
- Option B: Hardcoded in yaml_fill.py for dx42's specific structure. Simple but not reusable.
- Option C: Auto-generated from vault structure scan. Installer creates initial mapping.

**Recommended default:** Option A. config.json folder_map section. Installer generates initial mapping. User extends.

**Example format:**
```json
"folder_map": {
  "01-Knowledge/Code/Cpp": {"domain": "code", "lang": "cpp"},
  "01-Knowledge/Code/Python": {"domain": "code", "lang": "python"},
  "01-Knowledge/Maths/Statistics": {"domain": "study", "lang": "stats"}
}
```

---

### Q-BE-002 -- How does the server start the nightly consolidation?
**Priority:** [MEDIUM]

**Question:**
Consolidation runs at 3am. If the server is not always running (Option C from Q-AR-005), how is 3am triggered?

**Options:**
- Option A: Cron job (Unix) / Task Scheduler (Windows). Runs consolidation.py directly.
- Option B: APScheduler inside FastAPI server. Only runs if server is running.
- Option C: Separate lightweight scheduler process started by start.sh.

**Recommended default:** Option A. Cron is the right tool. Does not depend on server being up.

---

### Q-BE-003 -- How does yaml_fill.py write back to vault .md files safely?
**Priority:** [HIGH]

**Question:**
yaml_fill.py generates new YAML fields and must write them back to the note file. If Obsidian has the file open, concurrent writes can corrupt the file.

**Why it matters:**
YAML write-back is high-risk. Wrong implementation = data corruption.

**Options:**
- Option A: Use Obsidian Local REST API plugin to write via Obsidian itself (safest, Obsidian handles conflicts).
- Option B: Write to temp file, then atomic rename. Works but bypasses Obsidian's internal state.
- Option C: python-frontmatter write directly. Risk of corruption if Obsidian has file locked.
- Option D: Return generated fields as JSON for panel to display. Panel uses Text Generator or Obsidian plugin API to write. No direct file writes from Python.

**Recommended default:** Option D for panel-triggered fills. Option A as fallback. Never Option C.

---

### Q-BE-004 -- How does contradiction detection scale at 500+ complete notes?
**Priority:** [MEDIUM]

**Question:**
Contradiction detector checks every new complete note against ALL complete notes with similarity > 0.75. At 500 complete notes this is 500 embedding comparisons + up to 50 LLM calls per note completion.

**Why it matters:**
At scale, marking a note complete could take minutes. That is unacceptable UX.

**Options:**
- Option A: Run contradiction check async in background. Panel shows "checking..." then updates.
- Option B: Limit to top 10 semantically similar only (already designed). Cap LLM calls at 3.
- Option C: Queue contradiction checks. Run during nightly consolidation, not at note completion.

**Recommended default:** Option A + B. Async with a cap of 10 similarity checks and 3 LLM calls max.

---

### Q-BE-005 -- How does the reconstruction layer avoid being too expensive?
**Priority:** [HIGH]

**Question:**
Reconstruction pulls from 7 sources per query. At 1000+ notes, each source query takes time and tokens. The conversation noted this as a known flaw.

**Options:**
- Option A: Strict token budget per source. Each source gets max 500 tokens in context.
- Option B: Tiered reconstruction. Fast (wiki only) for simple queries. Deep (all 7 sources) for complex queries.
- Option C: Reconstruction depth as user-configurable setting. Default: 3 sources. Max: 7.

**Recommended default:** Option B. Fast/deep tiers based on intent classification. Reference queries = wiki only. Personal queries = notes + context. Deep research = all 7.

---

## 5. FRONTEND

---

### Q-FE-001 -- Which Obsidian API events trigger backend calls?
**Priority:** [HIGH]

**Question:**
The panel needs to react to vault events (file saved, note opened, status changed). Obsidian provides events but they need careful implementation.

**Why it matters:**
Calling the backend on every keystroke is too frequent. Never calling it misses updates.

**Events to decide on:**
- `vault.on('modify', file)` -- fires on every save. Too frequent?
- `workspace.on('active-leaf-change')` -- fires when user opens a note. Use for access_count update?
- `metadataCache.on('changed', file)` -- fires when YAML changes. Best trigger for YAML-dependent actions?

**Options:**
- Option A: Debounce all events. 2 second delay after last modification. Then call backend.
- Option B: Explicit user action only. No auto-triggers. User clicks panel buttons.
- Option C: Hybrid. Auto-trigger on file close (not modify). Explicit for heavy operations.

**Recommended default:** Option C. Least surprising. Auto on file close for lightweight updates. Explicit for anything that costs tokens.

---

### Q-FE-002 -- How does the panel handle server being down?
**Priority:** [HIGH]

**Question:**
The panel checks /health on load. If server is down, it shows "Start Server." But what if:
- User closes and reopens Obsidian without starting server?
- Server crashes mid-session?
- Network port conflicts?

**Options:**
- Option A: Show "Server offline" banner. Disable all server-dependent buttons. Basic Obsidian functions still work.
- Option B: Panel attempts to start server automatically via shell command. Risk on some OS security configs.
- Option C: Health check every 30 seconds. Update UI state dynamically as server comes/goes.

**Recommended default:** Option A + C. Show offline state clearly. Poll every 30 seconds. Never auto-start (too risky).

---

### Q-FE-003 -- Does the panel plugin need to be published to Obsidian Community Plugins?
**Priority:** [MEDIUM]

**Question:**
Community plugin submission requires review and approval (takes weeks). Alternatively, users can install via BRAT (beta tester plugin) or manual install.

**Options:**
- Option A: Manual install only. Installer copies plugin to .obsidian/plugins/.
- Option B: BRAT (Beta Reviewers Auto-update Tool). GitHub releases. Easy for users.
- Option C: Submit to Community Plugins. Months of wait. Requires meeting Obsidian standards.

**Recommended default:** Option A for v1. Installer handles it. Option B for wider open-source adoption.

---

## 6. DATABASE

---

### Q-DB-001 -- How is vault.db backed up?
**Priority:** [MEDIUM]

**Question:**
vault.db is outside the vault (in ~/.smriti/). Standard vault backups (Obsidian Sync, iCloud, git) do not cover it. If vault.db is lost, the entire metadata layer (relationships, strength scores, query history) is gone.

**Options:**
- Option A: Periodic backup to vault/05-System/Brain/backup/ (inside vault, gets backed up with vault).
- Option B: Separate backup script. User responsibility.
- Option C: Rebuild from vault: vault_scan.py can regenerate most of vault.db from .md files. Accept metadata loss.

**Recommended default:** Option A. Auto-backup vault.db to vault folder daily. Small file. Gets included in whatever vault backup exists. Full rebuild possible if needed.

---

### Q-DB-002 -- How does sqlite-vec get installed?
**Priority:** [HIGH]

**Question:**
sqlite-vec is a SQLite extension that requires loading a compiled binary. It is not a pure Python package. Installation varies by OS.

**Why it matters:**
If installation fails, the entire semantic search layer breaks. No embeddings = no semantic search = major capability loss.

**Options:**
- Option A: sqlite-vec Python package (sqlite-vec-python). pip install works. Extension auto-loaded.
- Option B: Manual extension compilation. Fragile. Not suitable for installer.
- Option C: Fall back to pure Python vector search (e.g., numpy cosine similarity) if sqlite-vec fails.

**Recommended default:** Option A. sqlite-vec-python package handles OS-specific binaries. Option C as fallback.

---

### Q-DB-003 -- What is the indexing strategy for vault.db at scale?
**Priority:** [MEDIUM]

**Question:**
At 5000+ notes, queries without proper indexes will be slow. Which columns need indexes?

**Minimum required indexes:**
```sql
CREATE INDEX idx_notes_type ON notes(type);
CREATE INDEX idx_notes_status ON notes(status);
CREATE INDEX idx_notes_domain ON notes(domain);
CREATE INDEX idx_notes_lang ON notes(lang);
CREATE INDEX idx_notes_compiled ON notes(compiled);
CREATE INDEX idx_notes_strength ON notes(strength);
CREATE INDEX idx_relationships_from ON relationships(from_id);
CREATE INDEX idx_relationships_to ON relationships(to_id);
CREATE INDEX idx_relationships_type ON relationships(rel_type);
```

**Needs Confirmation:** Whether FTS5 virtual table is used for full-text search or if LIKE queries are sufficient at personal vault scale.

---

## 7. SECURITY

---

### Q-SE-001 -- How are API keys managed?
**Priority:** [CRITICAL]

**Question:**
The Anthropic API key must be available to llm_client.py but must never appear in:
- config.json (could be committed to git)
- Any .md file (Obsidian indexes them)
- Any log file
- Any code file

**Options:**
- Option A: Environment variable only. ANTHROPIC_API_KEY in shell profile. Standard practice.
- Option B: ~/.smriti/.env file with 600 permissions. python-dotenv loads it. Never in git.
- Option C: OS keychain integration (Keychain on macOS, Credential Manager on Windows).

**Recommended default:** Option B for simplicity. Option C for better security. Option A as fallback. Start with B.

---

### Q-SE-002 -- Should localhost:7823 have any authentication at all?
**Priority:** [HIGH]

**Question:**
Currently no auth on the local server. On a shared machine or with network access, this is a risk. On a personal single-user machine, the risk is minimal.

**Options:**
- Option A: No auth. localhost binding is sufficient for personal machine.
- Option B: Simple bearer token. Plugin reads token from config. Prevents cross-app access.
- Option C: OS-level protection only. 700 permissions on ~/.smriti/ cover it.

**Recommended default:** Option B for any production use. One-time token generated at install. Stored in ~/.smriti/config.json with 600 permissions.

---

### Q-SE-003 -- How is the .obsidianignore file maintained?
**Priority:** [MEDIUM]

**Question:**
.obsidianignore must exclude binary files (vault.db, embeddings.db if inside vault, model weights if inside vault). But these files are outside vault in the current design. What does .obsidianignore actually need?

**Required contents based on current design:**
```
# Currently nothing critical to ignore since all binary files
# are in ~/.smriti/ (outside vault)

# But as a safety net:
05-System/Brain/DB/        # if DB files end up here
05-System/Brain/models/    # if model weights end up here
**/__pycache__/
**/*.pyc
*.db
*.sqlite
```

**Needs Confirmation:** Whether installer puts any binary files inside vault. Current design says no.

---

## 8. DEPLOYMENT

---

### Q-DE-001 -- How does Obsidian auto-update internal links when files are renamed?
**Priority:** [HIGH]

**Question:**
When Templater renames a rough note from "My Idea" to "My-Idea-Rough-20260503-a3f9", any wikilinks to [[My Idea]] break unless Obsidian updates them. This requires a specific setting.

**Setting required:**
Settings -> Files and Links -> Automatically update internal links: ON

**Needs Confirmation:** Whether this setting is written by installer to .obsidian/app.json or must be manually enabled.

---

### Q-DE-002 -- Windows deployment: what replaces cron?
**Priority:** [MEDIUM]

**Question:**
Nightly consolidation uses cron (Unix). Windows does not have cron. What is the Windows equivalent?

**Options:**
- Option A: Windows Task Scheduler. Installer creates scheduled task.
- Option B: APScheduler inside the FastAPI server. Server must be running for consolidation.
- Option C: PowerShell scheduled job.

**Recommended default:** Option A. Windows Task Scheduler. Installer creates .xml task file and imports it.

---

### Q-DE-003 -- How does the installer handle existing vault migration?
**Priority:** [HIGH]

**Question:**
dx42 already has an existing vault with notes. The installer is designed for a fresh vault. How does it handle an existing vault without destroying current notes?

**Options:**
- Option A: Installer detects existing vault. Skips folder creation. Only creates missing folders. Never overwrites existing files.
- Option B: Separate "migrate" mode. smriti migrate --vault /path/to/existing.
- Option C: Manual migration. User follows documented steps. Installer not involved.

**Recommended default:** Option A. Installer is idempotent. Only creates what is missing. Existing notes untouched.

---

## 9. SCALING

---

### Q-SC-001 -- At what note count does sqlite-vec become a bottleneck?
**Priority:** [LOW]

**Question:**
sqlite-vec is designed for personal-scale vector search. At what point (note count) does it need to be replaced with a proper vector DB?

**Estimated thresholds (not confirmed):**
- < 10,000 notes: sqlite-vec is fine
- 10,000-50,000: may see latency, add indexes
- 50,000+: consider ChromaDB or Qdrant migration

**Needs Confirmation:** Actual benchmark data does not exist. This is an assumption.

---

### Q-SC-002 -- How does parallel wiki compilation work?
**Priority:** [MEDIUM]

**Question:**
Conversation identified sequential wiki compilation as a bottleneck at scale. Parallel processing was mentioned. How exactly?

**Why it matters:**
Wiki compile on 50 domain notes takes ~50 minutes sequential. With 5 parallel workers: ~10 minutes.

**Options:**
- Option A: asyncio with concurrent LLM calls. Simplest.
- Option B: Python multiprocessing. True parallelism but complex state management.
- Option C: Thread pool (concurrent.futures.ThreadPoolExecutor). Middle ground.

**Recommended default:** Option A for cloud API (I/O bound). Option C for local Ollama (CPU bound).

---

### Q-SC-003 -- What is the upper limit on vault size before full redesign needed?
**Priority:** [LOW]

**Question:**
The conversation targeted 50,000 notes as the practical ceiling. Is this accurate? What breaks first?

**Estimated breakpoints (unconfirmed):**
- 1,000 notes: all features work fine
- 5,000 notes: consolidation may take 15+ min, need optimization
- 10,000 notes: full vault scan needs 2+ min, need incremental only
- 50,000 notes: sqlite-vec needs replacement, nightly consolidation needs sharding

**Needs Confirmation:** These are estimates. No benchmarks run.

---

## 10. MONITORING

---

### Q-MO-001 -- How are regression alerts delivered to the user?
**Priority:** [MEDIUM]

**Question:**
When answer quality drops > 10% week-over-week, a regression is detected. But how does the user find out?

**Options:**
- Option A: Panel badge on "Benchmarks" section showing regression count.
- Option B: A note created in 06-Meta/Benchmarks/regressions.md.
- Option C: Both. Badge for immediate visibility, note for details.

**Recommended default:** Option C. Badge in panel. Regression note with details.

---

### Q-MO-002 -- What triggers the weekly benchmark run?
**Priority:** [MEDIUM]

**Question:**
Weekly benchmarks need to run automatically. Is this another cron job? Or triggered by vault scan?

**Options:**
- Option A: Separate cron job. Runs every Sunday at midnight.
- Option B: Triggered at end of nightly consolidation on Sunday.
- Option C: Manual only. User runs smriti benchmark-run.

**Recommended default:** Option B. Piggyback on Sunday consolidation run. One cron job triggers both.

---

## 11. TESTING

---

### Q-TE-001 -- Who builds the retrieval test set?
**Priority:** [HIGH]

**Question:**
The benchmark system requires a test set of 150 queries with ground truth (which note each query should retrieve). This test set must be built from the actual vault. Who builds it and when?

**Options:**
- Option A: User builds it manually when vault has 50+ notes.
- Option B: System auto-generates test queries from existing notes using LLM. User reviews and approves.
- Option C: System generates queries. No human review. Quality unknown.

**Recommended default:** Option B. LLM generates 3 test queries per note. User reviews sample. Stores as test_set.json in 06-Meta/Benchmarks/.

---

### Q-TE-002 -- How is "personal accuracy" measured without ground truth?
**Priority:** [MEDIUM]

**Question:**
The personal accuracy test requires 10 questions "only the user can answer correctly." But who grades the answers?

**Options:**
- Option A: User grades manually. Monthly 10-question quiz. User marks: correct/partial/wrong.
- Option B: LLM grades against vault content. Cheaper but less accurate.
- Option C: Skip personal accuracy until vault is mature (6+ months).

**Recommended default:** Option A. Manual grading. 10 questions per month. 10 minutes of user time. Non-negotiable human judgment required here.

---

## 12. AI / AGENT BEHAVIOR

---

### Q-AI-001 -- What happens when context exceeds the LLM context window?
**Priority:** [HIGH]

**Question:**
Reconstruction assembles 7 sources. At large vault size, combined content could exceed even 200k token context windows. What is the truncation strategy?

**Options:**
- Option A: Strict token budget per source. Total context cap: 50k tokens.
- Option B: Summarize each source before adding to context if over budget.
- Option C: Tiered context: essential (wiki, top note) always included. Additional sources added if budget allows.

**Recommended default:** Option C. Essential tier always. Additional tier if budget. Never truncate essential context.

---

### Q-AI-002 -- How does the cognitive layer handle a query it cannot classify?
**Priority:** [MEDIUM]

**Question:**
Intent classification may fail on ambiguous queries. What is the fallback?

**Options:**
- Option A: Default to hybrid (wiki + notes). Most comprehensive.
- Option B: Ask user to clarify intent via panel.
- Option C: Default to wiki only. Conservative.

**Recommended default:** Option A. Hybrid as default. Better to over-retrieve than under-retrieve.

---

### Q-AI-003 -- What is the exact SKILL.md format?
**Priority:** [HIGH]

**Question:**
SKILL.md is the universal AI entry point. Its format determines whether Claude Code, Cursor, and other AI tools can actually use it. No final format was defined in conversation.

**Needs Confirmation:** The exact SKILL.md format must be defined before any AI agent integration can be tested. Draft format exists in conversation but was not finalized.

---

### Q-AI-004 -- How does the cognitive layer verify answers against vault?
**Priority:** [MEDIUM]

**Question:**
Post-processing step: "verify against vault ground truth." How exactly? An LLM checking another LLM's output costs tokens and may not catch subtle errors.

**Options:**
- Option A: Keyword match. Answer should mention terms from retrieved notes. Cheap.
- Option B: Separate verification LLM call. "Does this answer contradict the source notes?" Expensive.
- Option C: No verification. Trust the primary LLM output. Fast.

**Recommended default:** Option A for speed and cost. Option B only for wiki query mode where accuracy is critical.

---

## 13. RELEASE STRATEGY

---

### Q-RS-001 -- What is the open source release timeline?
**Priority:** [LOW]

**Question:**
Conversation confirmed open source but gave no timeline. When? After v1 is built? After fine-tuning works?

**Options:**
- Option A: Open source from day 1. Build in public.
- Option B: Open source after v1.0 is functional (month 3).
- Option C: Open source after it works well for dx42 personally (month 6+).

**Recommended default:** Option B. Release when there is something functional to share. Too early = half-baked reputation.

---

### Q-RS-002 -- What license?
**Priority:** [LOW]

**Question:**
Not discussed in conversation at all.

**Options:**
- MIT: maximum freedom. Anyone can use, modify, redistribute.
- Apache 2.0: MIT + patent protection. Better for enterprise adoption.
- GPL v3: copyleft. Derivatives must also be open source.
- AGPL v3: copyleft + network use. Prevents SaaS wrappers without open sourcing.

**Recommended default:** MIT for now. Simple. Maximum adoption. Change later if needed.

---

### Q-RS-003 -- How is the fine-tuned model distributed?
**Priority:** [LOW]

**Question:**
If Smriti is open source, the cognitive layer training scripts are public. But fine-tuned weights are personal data. Can/should users share their weights?

**Answer (from conversation logic):**
Fine-tuned weights ARE personal data. They encode the user's patterns, corrections, vocabulary, and behavioral fingerprints. Sharing them = sharing yourself. Weights should never be shared by default.

**Needs Confirmation:** Should the documentation make this explicit? And should the system prevent weight upload by default?

---

---

## SUMMARY TABLE

```
CATEGORY          TOTAL    CRITICAL    HIGH    MEDIUM    LOW
---------         -----    --------    ----    ------    ---
Product Scope       3         1          1       1         0
Target Users        2         0          2       0         0
Architecture        7         0          5       2         0
Backend             5         0          3       2         0
Frontend            3         0          2       1         0
Database            3         1          1       1         0
Security            3         1          1       1         0
Deployment          3         0          2       1         0
Scaling             3         0          0       1         2
Monitoring          2         0          0       2         0
Testing             2         0          1       1         0
AI / Agent          4         0          2       2         0
Release Strategy    3         0          0       0         3
---------         -----    --------    ----    ------    ---
TOTAL              43         3         19      15         5
```

**Must answer before writing a single line of code:**
- Q-PS-001 (v1.0 scope)
- Q-DB-001 (vault.db backup)
- Q-SE-001 (API key management)
- Q-BE-003 (YAML write-back safety)
- Q-AR-005 (server always-on vs on-demand)

---

---

## SOURCE BASIS

### Confirmed
- All questions listed here are genuine open questions from the conversation
- No question was already answered and then listed here as unresolved
- Priority ratings are honest assessments of implementation impact

### Inferred
- Scaling thresholds (Q-SC-001 through Q-SC-003) are estimates based on general SQLite and vector DB knowledge, not benchmarks
- Windows deployment specifics (Q-DE-002) inferred from platform differences, not explicitly discussed

### Suggested
- Q-DB-003 (indexing strategy) -- standard SQL best practice, not discussed
- Q-SE-003 (.obsidianignore contents) -- derived from current design, not explicitly designed
- Q-AI-004 (answer verification) -- gap identified from design, not resolved

### Needs Confirmation
- Every single item in this document requires confirmation before implementation
- The three CRITICAL items (Q-PS-001, Q-SE-001, Q-DB-001) block all other implementation work

---

## RECOMMENDED NEXT FILE
`05_GAP_ANALYSIS.md`
