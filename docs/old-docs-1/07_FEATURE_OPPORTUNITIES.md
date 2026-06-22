# 07_FEATURE_OPPORTUNITIES.md
# Smriti -- Feature Opportunities
**Extracted from:** Claude conversation (full session)
**Purpose:** Useful feature additions and enhancements that fit the project
**Date:** 2026-06-11
**Status:** Opportunities only. Not all should be built. Priority matters.

---

> These are features either suggested in the conversation, implied by the architecture,
> or identified as gaps. Each is evaluated honestly for user value vs implementation cost.
> Build the high-value low-cost ones first. Ignore the rest until they are needed.

---

## TIER LEGEND

```
[MVP]     Must exist before the system is usable at all.
[V1]      Should be in first public release.
[V1.5]    Valuable but can ship after initial release.
[V2]      Significant value but requires v1 foundation.
[FUTURE]  Interesting but premature. Revisit in year 2+.
[SKIP]    Low value or high risk. Not recommended.
```

---

## 1. MVP FEATURES

---

### F-MVP-001 -- Idempotent Vault Scanner
**Tier:** [MVP]
**User Value:** System cannot function without this. All intelligence depends on accurate vault index.
**Implementation Cost:** Low. 150-200 lines Python. python-frontmatter + sqlite3.
**Complexity:** Low.
**Risk:** Medium. YAML write-back from Python to Obsidian files has corruption risk.
**Include Now:** Yes. This is the first script to build.

---

### F-MVP-002 -- Minimal Template System (8 fields)
**Tier:** [MVP]
**User Value:** Every new note gets correct structure automatically. Removes friction from note creation.
**Implementation Cost:** Very low. Templater configuration + .md files.
**Complexity:** Low.
**Risk:** Low. Templater is stable and well-documented.
**Include Now:** Yes. Day 1 task.

---

### F-MVP-003 -- Daily Note Auto-Creation and Completion
**Tier:** [MVP]
**User Value:** Core behavioral data capture. Without daily notes, behavioral layer is dead.
**Implementation Cost:** Very low. Template + Templater config.
**Complexity:** Low.
**Risk:** Low. Simple date-based naming and auto-complete logic.
**Include Now:** Yes. Day 1 task.

---

### F-MVP-004 -- Single-Pass YAML Fill (AI)
**Tier:** [MVP]
**User Value:** Removes the most painful manual task. User writes note, AI fills metadata.
**Implementation Cost:** Low. One LLM API call returning structured JSON. yaml_fill.py.
**Complexity:** Medium. Safe write-back to .md files is the hard part.
**Risk:** High. File write-back corruption risk. Must be solved before shipping.
**Include Now:** Yes. But only after write-back safety is resolved.

---

### F-MVP-005 -- Basic Wiki Compilation
**Tier:** [MVP]
**User Value:** Converts raw notes into usable reference. First real intelligence output.
**Implementation Cost:** Medium. wiki_compiler.py + CLAUDE.md + git integration.
**Complexity:** Medium. Two-pass LLM compilation, git commit, log generation.
**Risk:** Medium. CLAUDE.md quality directly determines output quality.
**Include Now:** Yes. Core value proposition.

---

### F-MVP-006 -- Hybrid Search (Keyword + Semantic)
**Tier:** [MVP]
**User Value:** The primary way to use the vault. Without this, all content is inaccessible.
**Implementation Cost:** Medium. SQLite FTS5 + sqlite-vec + score merging.
**Complexity:** Medium. Two search modes merged with weighted scoring.
**Risk:** Low. Both FTS5 and sqlite-vec are well-documented.
**Include Now:** Yes.

---

## 2. V1 FEATURES

---

### F-V1-001 -- Contradiction Detector
**Tier:** [V1]
**User Value:** High. Vault silently accumulates contradictions without this. Knowledge stays inconsistent.
**Implementation Cost:** Medium. Embedding similarity + LLM verification call.
**Complexity:** Medium. Async is important for UX (do not block note creation).
**Risk:** Medium. False positive rate at small vault size may annoy users.
**Include Now:** Yes, but with async execution and cap of 3 LLM calls max.

---

### F-V1-002 -- Forgetting Curve + Review Queue
**Tier:** [V1]
**User Value:** High. Most immediately useful cognitive algorithm. Surfaces what needs attention.
**Implementation Cost:** Low. Strength calculation + review_due update. Pure SQLite math.
**Complexity:** Low. Exponential decay formula. No LLM required.
**Risk:** Low. Purely deterministic math. Easy to test.
**Include Now:** Yes. Highest value-to-cost ratio of all cognitive algorithms.

---

### F-V1-003 -- Panel Plugin v1 (10 core buttons)
**Tier:** [V1]
**User Value:** High. Without a panel, all operations require terminal. Barrier for non-technical users.
**Implementation Cost:** High. TypeScript Obsidian Plugin API. New language/framework to learn.
**Complexity:** High. Plugin API, HTTP client, state management, Obsidian events.
**Risk:** Medium. Obsidian API changes between versions. Plugin approval process.
**Include Now:** Yes, but start minimal. 10 buttons maximum in v1.

**V1 panel buttons (only these 10):**
```
[+ Daily]        create today's daily note
[+ Note]         guided note creation
[+ Rough]        instant rough note
[Refresh]        vault heartbeat
[Fill YAML]      AI fill current note
[Wiki Status]    show stale/pending counts
[Wiki Compile]   compile new notes
[Search]         hybrid search input
[Vault Scan]     incremental scan
[Health Score]   current note score 0-100
```
Everything else deferred to V1.5.

---

### F-V1-004 -- Git Tracking for Wiki Repo
**Tier:** [V1]
**User Value:** High. Full history of intellectual evolution. Per-article rollback. Public sharing option.
**Implementation Cost:** Low. git_utils.py wraps subprocess git calls.
**Complexity:** Low. Auto-commit on compile. Standard git operations.
**Risk:** Low. git is stable. Error handling for merge conflicts needed.
**Include Now:** Yes. Build alongside wiki compiler.

---

### F-V1-005 -- Compilation Log (Natural Language)
**Tier:** [V1]
**User Value:** Medium-High. The vault observing itself. Reveals patterns invisible to user.
**Implementation Cost:** Medium. One LLM call post-compilation. Writes .md note to Meta.
**Complexity:** Low. Single LLM synthesis from compilation data.
**Risk:** Low. Additive feature. Does not affect core compilation.
**Include Now:** Yes. Small effort, high psychological value.

---

### F-V1-006 -- SKILL.md + commands.json (AI Agent Entry Point)
**Tier:** [V1]
**User Value:** High. Without this, AI CLIs cannot use the vault. Entire AI agent interface is blocked.
**Implementation Cost:** Low. Authoring task. Write the .md file and .json file.
**Complexity:** Low. Content authoring, not code.
**Risk:** Low. If poorly written, agents misroute. Iterative improvement is easy.
**Include Now:** Yes. Should be written early in development.

---

### F-V1-007 -- Orphan Detection and Parent Validation
**Tier:** [V1]
**User Value:** Medium. Vault integrity. Notes without valid parents break tree traversal.
**Implementation Cost:** Low. vault_scan.py extension. SQL query for orphans.
**Complexity:** Low. Query + report.
**Risk:** Low. Read-only operation.
**Include Now:** Yes. Add to vault_scan.py health report.

---

### F-V1-008 -- Single-Command Installer
**Tier:** [V1]
**User Value:** High. Without installer, setup requires expert knowledge. Blocks open source adoption.
**Implementation Cost:** Medium. init.py + install.sh + install.ps1. 300-400 lines.
**Complexity:** Medium. OS detection, idempotency, error handling, progress reporting.
**Risk:** Medium. OS-specific edge cases. Ollama installation varies.
**Include Now:** Yes. Essential for open source release.

---

### F-V1-009 -- Weekly Digest Auto-Generation
**Tier:** [V1]
**User Value:** Medium-High. First real behavioral insight output. Validates that daily notes matter.
**Implementation Cost:** Low-Medium. One LLM call over 7 daily notes. Writes digest .md.
**Complexity:** Low. Simple synthesis task with well-defined inputs.
**Risk:** Low. Additive. Does not affect core system.
**Include Now:** Yes. Small effort. High motivation impact for daily note habit.

---

### F-V1-010 -- Note Health Score
**Tier:** [V1]
**User Value:** Medium. Tells user what is missing. Reduces confusion about what to fill.
**Implementation Cost:** Low. note_health.py. Pure field-presence checking. No LLM.
**Complexity:** Low. Weighted field scoring. Simple arithmetic.
**Risk:** Low. Read-only. Cannot corrupt data.
**Include Now:** Yes.

---

## 3. V1.5 FEATURES

---

### F-V15-001 -- Nightly Consolidation Engine
**Tier:** [V1.5]
**User Value:** High when vault has 200+ notes and 30+ days of query history. Low before that.
**Implementation Cost:** Medium. consolidation.py + cron setup.
**Complexity:** Medium. Decay formula, co-occurrence tracking, schema shift detection.
**Risk:** Medium. Must run atomically or vault.db state is inconsistent.
**Include Now:** No. Build when vault has enough data to make it meaningful.
**Gate:** 200+ knowledge notes, 30+ days of query history.

---

### F-V15-002 -- Association Engine (Co-Occurrence Tracking)
**Tier:** [V1.5]
**User Value:** Medium-High. System learns YOUR connection patterns without you writing them.
**Implementation Cost:** Low. Extension of query_history logging. Relationship creation threshold logic.
**Complexity:** Low. SQL aggregation + relationship insert.
**Risk:** Low. Read-mostly operation during queries.
**Include Now:** No. Requires query history to exist first.
**Gate:** 100+ queries logged.

---

### F-V15-003 -- Schema Evolution Tracker
**Tier:** [V1.5]
**User Value:** Medium. Shows intellectual growth over time. High psychological value.
**Implementation Cost:** Low. Snapshot on wiki compilation. SQL snapshot table.
**Complexity:** Low. Keyword distribution comparison. Delta calculation.
**Risk:** Low. Additive metadata. Does not affect core.
**Include Now:** No. Requires multiple compilations over time to be meaningful.
**Gate:** 3+ wiki compilations per domain.

---

### F-V15-004 -- Panel Plugin v2 (Full Feature Set)
**Tier:** [V1.5]
**User Value:** High. All sections operational. Full cognitive dashboard.
**Implementation Cost:** High. All remaining panel buttons and sections.
**Complexity:** High. Many state dependencies on backend features.
**Risk:** Medium. Each new section adds complexity and potential bugs.
**Include Now:** No. Build each section as the underlying feature is built.
**Approach:** Add one panel section per sprint as features come online.

---

### F-V15-005 -- AI Tag Suggestion with Human Verification
**Tier:** [V1.5]
**User Value:** Medium. Reduces friction on one of the hardest YAML fields to fill.
**Implementation Cost:** Low. Extension of yaml_fill.py. Returns tag suggestions.
**Complexity:** Low. Additional JSON field in the LLM response.
**Risk:** Low. AI suggests, human verifies. No auto-application.
**Include Now:** No. Core YAML fill (summary + keywords) comes first.

---

### F-V15-006 -- Tree Index Generator (Script Version)
**Tier:** [V1.5]
**User Value:** Medium. Useful for long notes (800+ words). Helps navigation.
**Implementation Cost:** Very Low. 30 lines Templater JavaScript.
**Complexity:** Low. Parse headings, build nested list.
**Risk:** Low. Non-destructive. Inserts at top of note.
**Include Now:** No. Nice to have. Not core.

---

### F-V15-007 -- Note Splitting Assistant
**Tier:** [V1.5]
**User Value:** Medium. Old 10,000-word notes are a real problem. Splitting improves RAG quality.
**Implementation Cost:** Medium. note_split.py. AI suggests split points. Script executes.
**Complexity:** Medium. Must preserve all links. Must update parent index.
**Risk:** Medium. Incorrect splitting can break existing wikilinks.
**Include Now:** No. Useful but not urgent.

---

### F-V15-008 -- Context Nudge on Mark Complete
**Tier:** [V1.5]
**User Value:** Medium. Increases probability that context field gets filled at the right moment.
**Implementation Cost:** Very Low. Panel UI addition. Check context field, show prompt.
**Complexity:** Low. Simple conditional in panel code.
**Risk:** Low. Purely additive UX.
**Include Now:** No. Polish feature. Build after panel v1.

---

### F-V15-009 -- Broken Link Detector
**Tier:** [V1.5]
**User Value:** Medium. Vault integrity. Broken links cause confusion in search and navigation.
**Implementation Cost:** Low. Extension of vault_scan.py. Parse wikilinks, verify targets exist.
**Complexity:** Low. String parsing + existence check.
**Risk:** Low. Read-only operation.
**Include Now:** No. Add to vault_scan health report in v1.5.

---

### F-V15-010 -- vault.db Auto-Backup
**Tier:** [V1.5]
**User Value:** High. vault.db contains irreplaceable data (relationships, training pairs, history).
**Implementation Cost:** Very Low. One sqlite3 backup call. Write to vault/Brain/backup/.
**Complexity:** Low. Daily cron job.
**Risk:** Low. Read-only on source. Write to separate location.
**Include Now:** Actually should be [V1] given the data loss risk.
**Correction:** Promote to V1. The cost is trivially low. The risk without it is high.

---

## 4. V2 FEATURES

---

### F-V2-001 -- Cognitive Layer Fine-Tuning Pipeline
**Tier:** [V2]
**User Value:** Very High. Transforms generic LLM into personal AI that knows YOUR patterns.
**Implementation Cost:** High. Training data collection, LoRA fine-tuning scripts, evaluation framework.
**Complexity:** High. Requires GPU or cloud compute. Evaluation methodology.
**Risk:** High. Bad fine-tune = worse than generic model. Requires careful evaluation.
**Include Now:** No. Requires 2000+ training pairs. ~month 6 minimum.
**Gate:** 2000+ interaction pairs in pairs.jsonl.

---

### F-V2-002 -- UltraThink Loop
**Tier:** [V2]
**User Value:** High when vault has 500+ notes and rich relationship graph. Misleading before that.
**Implementation Cost:** High. Graph traversal algorithms. LLM synthesis over large graph.
**Complexity:** High. Graph algorithms + LLM orchestration + report generation.
**Risk:** High. With sparse data, UltraThink will produce hallucinated patterns. Potentially harmful.
**Include Now:** No.
**Gate:** 500+ notes, 1000+ relationship edges, 6+ months of data.

---

### F-V2-003 -- Future Awareness Layer
**Tier:** [V2]
**User Value:** High when behavioral data is rich. Useless before 90 days of daily notes.
**Implementation Cost:** Medium. Pattern analysis over schema snapshots + forgetting curve.
**Complexity:** Medium. Multi-source synthesis. LLM interpretation.
**Risk:** Medium. Predictions from sparse data will be wrong and annoying.
**Include Now:** No.
**Gate:** 90+ consecutive daily notes, 6+ schema evolution snapshots.

---

### F-V2-004 -- GitHub Codebase Connector
**Tier:** [V2]
**User Value:** Very High for developers. Vault becomes aware of actual coding activity.
**Implementation Cost:** High. github_connector.py + MCP server + snapshot system.
**Complexity:** High. Git log parsing, concept extraction via LLM, relationship building.
**Risk:** Medium. Concept extraction quality depends on commit message quality.
**Include Now:** No. Deferred to Phase 3 as confirmed in conversation.

---

### F-V2-005 -- dx42-search (Vault + Web Hybrid)
**Tier:** [V2]
**User Value:** High. Combines personal knowledge with current world information.
**Implementation Cost:** High. SearXNG setup + dx42-search.py + intent detection.
**Complexity:** High. Multi-source synthesis, intent routing, citation system.
**Risk:** Medium. Quality depends on intent classification accuracy.
**Include Now:** No. Deferred to Phase 3 as confirmed in conversation.

---

### F-V2-006 -- Reconstruction Layer (Full 7-Source)
**Tier:** [V2]
**User Value:** High. Produces genuinely richer answers than simple retrieval.
**Implementation Cost:** High. reconstruction.py + all 7 source integrations.
**Complexity:** High. Most complex query operation in the system.
**Risk:** High. Performance risk at scale. Token cost risk.
**Include Now:** No. Start with 2-source (wiki + notes). Add sources incrementally.
**Approach:** Tiered: wiki-only (fast), wiki+notes (standard), all-7 (deep research).

---

### F-V2-007 -- Benchmark Auto-Run and Regression Alerts
**Tier:** [V2]
**User Value:** High. Without this, quality degradation is invisible.
**Implementation Cost:** Medium. benchmark_runner.py + test set + alert system.
**Complexity:** Medium. Test set management + scoring + trend detection.
**Risk:** Low. Read-only evaluation.
**Include Now:** No. Requires enough usage history to benchmark meaningfully.

---

### F-V2-008 -- Note Relationship Navigator (Panel)
**Tier:** [V2]
**User Value:** Medium-High. Shows current note's position in knowledge graph. Good for navigation.
**Implementation Cost:** Medium. Panel section. Graph query for 2-hop neighborhood.
**Complexity:** Medium. D3.js mini-graph or simpler list representation.
**Risk:** Low. Additive panel section.
**Include Now:** No. Requires relationship graph to have meaningful data first.

---

### F-V2-009 -- Learning Velocity Tracker
**Tier:** [V2]
**User Value:** Medium. Shows which domains are active vs stagnant.
**Implementation Cost:** Low. Note creation rate per domain per week. Simple SQL aggregation.
**Complexity:** Low. Time-series aggregation. Panel sparkline.
**Risk:** Low. Read-only metrics.
**Include Now:** No. Useful but not urgent. Requires weeks of usage history.

---

## 5. ADVANCED / FUTURE FEATURES

---

### F-FUT-001 -- Custom Visualization App (D3.js Relationship Graph)
**Tier:** [FUTURE]
**User Value:** High. Relationship graph, timeline, contradiction network visualized properly.
**Implementation Cost:** Very High. Separate web app. D3.js. Real-time updates from vault.db.
**Complexity:** Very High. Frontend engineering. Graph layout algorithms.
**Risk:** Medium. Scope creep risk. Can become a project unto itself.
**Include Now:** No. Year 2+. Obsidian Graph View is sufficient for now.

---

### F-FUT-002 -- PAKA (Autonomous Filesystem Asset Indexer)
**Tier:** [FUTURE]
**User Value:** High. Vault becomes aware of images, videos, documents automatically.
**Implementation Cost:** Very High. Watchdog + LLaVA vision + Whisper + registry notes.
**Complexity:** Very High. Continuous monitoring, vision AI, asset tracking.
**Risk:** Medium. High compute cost for vision processing.
**Include Now:** No. Phase 5 as confirmed in conversation.

---

### F-FUT-003 -- Voice Capture via Whisper.cpp
**Tier:** [FUTURE]
**User Value:** Medium-High. Mobile capture without typing. Transcribed to inbox note.
**Implementation Cost:** Medium. Whisper.cpp integration. iOS Shortcuts or mobile app.
**Complexity:** Medium. Local transcription. Mobile workflow.
**Risk:** Low. Additive feature.
**Include Now:** No. Year 2. Useful but not core.

---

### F-FUT-004 -- Temporal Query Interface
**Tier:** [FUTURE]
**User Value:** High. "What did I know about Rust in March 2026?" -- uniquely powerful.
**Implementation Cost:** High. Schema snapshot query + UI for timeline navigation.
**Complexity:** High. Time-filtered search + snapshot reconstruction.
**Risk:** Low. Read-only.
**Include Now:** No. Requires schema snapshots to accumulate over months first.

---

### F-FUT-005 -- Spotify Music Connector
**Tier:** [FUTURE]
**User Value:** Medium. Correlates music with learning state and mood.
**Implementation Cost:** Medium. Spotify API + connector framework.
**Complexity:** Medium. Requires connector framework (Phase 3) first.
**Risk:** Low. Metadata only, no audio.
**Include Now:** No. Phase 4+.

---

### F-FUT-006 -- Public Wiki on GitHub Pages
**Tier:** [FUTURE]
**User Value:** Medium (for sharing). Compiled impersonal reference as public website.
**Implementation Cost:** Low. GitHub Actions to convert wiki/ to GitHub Pages site.
**Complexity:** Low. Once wiki is in git, GitHub Pages is almost free.
**Risk:** Low. Personal notes never exposed (they are not in wiki repo).
**Include Now:** No. Optional. User decides when/if to publish.

---

### F-FUT-007 -- Multi-Modal Note Support (Images in Notes)
**Tier:** [FUTURE]
**User Value:** Medium. Screenshots embedded in notes become searchable.
**Implementation Cost:** High. LLaVA vision + image registry + embedding of descriptions.
**Complexity:** High. New content type. New embedding strategy.
**Risk:** Low. Additive.
**Include Now:** No. Year 2+.

---

### F-FUT-008 -- API Layer for External Tool Integration
**Tier:** [FUTURE]
**User Value:** Medium-High. Allows any external tool to query the vault.
**Implementation Cost:** Medium. FastAPI already exists. Add versioning + auth token.
**Complexity:** Medium. API versioning, auth, rate limiting, documentation.
**Risk:** Medium. Exposes vault to more attack surface.
**Include Now:** No. Year 3. After dx42-search proves concept.

---

## 6. SKIP / NOT RECOMMENDED

---

### F-SKIP-001 -- Real-Time Sub-Second Consolidation
**Tier:** [SKIP]
**User Value:** Very Low. Nightly batch consolidation is sufficient. Real-time adds complexity.
**Implementation Cost:** Very High. Requires event streaming architecture.
**Complexity:** Very High. Distributed systems complexity for no practical gain.
**Risk:** High. Race conditions, performance degradation.
**Verdict:** Skip. Nightly is enough. Real-time is engineering for engineering's sake.

---

### F-SKIP-002 -- Multi-User Collaboration
**Tier:** [SKIP]
**User Value:** N/A for this project. Personal knowledge system. Single user by design.
**Implementation Cost:** Extremely High. Auth system, conflict resolution, permission model.
**Complexity:** Extremely High. Fundamentally different architecture.
**Risk:** Very High. Breaks privacy model entirely.
**Verdict:** Skip. Not this project.

---

### F-SKIP-003 -- Cloud Sync of vault.db
**Tier:** [SKIP]
**User Value:** Medium (convenience). High risk.
**Implementation Cost:** High. Cloud service, encryption, conflict resolution.
**Complexity:** High. Distributed data with privacy requirements.
**Risk:** Very High. vault.db contains behavioral data, training pairs, relationships. Privacy disaster.
**Verdict:** Skip. Sync vault.db backup to local external drive only. Never cloud.

---

### F-SKIP-004 -- Browser Extension for Clipping
**Tier:** [SKIP] (for now)
**User Value:** Medium. Easier web clipping.
**Implementation Cost:** High. Separate browser extension project.
**Complexity:** High. Extension + API + vault write.
**Risk:** Medium. Security surface expansion.
**Verdict:** Skip for now. Readwise or Obsidian Web Clipper already solves this. Not worth building.

---

### F-SKIP-005 -- Note Quality Scoring by LLM
**Tier:** [SKIP]
**User Value:** Low. Rule-based health score (note_health.py) is sufficient and free.
**Implementation Cost:** Medium. LLM call per note evaluation.
**Complexity:** Low technically. High cost at scale.
**Risk:** Medium. LLM quality scores are inconsistent and expensive.
**Verdict:** Skip. Rule-based health score covers the need without LLM cost.

---

---

## FEATURE PRIORITY MATRIX

```
                    VALUE
                Low          Medium        High
           +-----------+--------------+------------+
    Low    | F-FUT-006 | F-V15-006   | F-V1-009  |
C          | (GH Pages)| (Tree index)| (Digest)  |
O          +-----------+--------------+------------+
S   Medium | F-SKIP-005| F-V15-005   | F-V1-001  |
T          | (LLM qual)| (Tag suggest)|(Contradict)|
           +-----------+--------------+------------+
    High   | F-SKIP-001| F-V2-001    | F-MVP-003 |
           | (Realtime)| (Fine-tune) | (Daily)   |
           +-----------+--------------+------------+

Build quadrant: High Value + Low Cost
  F-MVP-001 through F-MVP-006 (all MVP)
  F-V1-002 (forgetting curve -- pure math, no LLM)
  F-V1-006 (SKILL.md -- authoring task, not code)
  F-V15-010 (vault.db backup -- 5 lines of Python)

Defer quadrant: High Value + High Cost
  F-V2-001 (fine-tuning -- wait for data)
  F-V2-004 (GitHub connector -- Phase 3)
  F-V2-005 (dx42-search -- Phase 3)

Skip quadrant: Low Value + Any Cost
  F-SKIP-001 through F-SKIP-005
```

---

---

## SOURCE BASIS

### Confirmed
- All MVP features are confirmed as core requirements in conversation
- All V1 features are confirmed as Phase 1-2 deliverables in conversation
- Connector deferral (V2+) confirmed explicitly in conversation
- UltraThink, fine-tuning, dx42-search all confirmed as Phase 3+ in conversation

### Inferred
- Tier placements (V1 vs V1.5) are judgment calls based on dependency order
- F-V15-010 (vault.db backup) promoted from V1.5 to V1 based on risk analysis
- F-SKIP ratings are recommendations not stated in conversation

### Suggested
- F-SKIP-001 through F-SKIP-005 are explicit skip recommendations
- Feature priority matrix is a synthesis not explicitly drawn in conversation

### Needs Confirmation
- Whether panel v1 should have 10 buttons (recommended) or more
- Whether dx42-search is Phase 3 or never (user said "i will talk later")
- Whether vault.db backup belongs in v1.0 (should be yes based on risk)
- Exact gates for V1.5 features (note count thresholds are estimates)

---

## RECOMMENDED NEXT FILE
`08_SECURITY_AND_SCALABILITY_REVIEW.md`
