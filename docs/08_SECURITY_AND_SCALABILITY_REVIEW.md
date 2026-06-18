# 08_SECURITY_AND_SCALABILITY_REVIEW.md
# Smriti -- Security and Scalability Review
**Extracted from:** Claude conversation (full session)
**Purpose:** Honest security and scalability assessment of the designed architecture
**Date:** 2026-06-11
**Status:** Review only. No solutions here. See 10_OPTIMIZATION_RECOMMENDATIONS.md.

---

## STATUS LEGEND

```
[SUFFICIENT]           Adequately addressed in current design.
[PARTIAL]              Partially addressed. Gaps remain.
[MISSING]              Not addressed at all.
[NEEDS CONFIRMATION]   Mentioned but not finalized.
```

---

## PART 1: SECURITY REVIEW

---

### 1.1 Authentication

**Area:** Access control between system components

| Control | Status | Notes |
|---------|--------|-------|
| Panel plugin -> FastAPI server | [MISSING] | No auth token. localhost binding is the only protection. Any local process can call the API. |
| CLI -> Python functions | [SUFFICIENT] | Direct import. OS process isolation is sufficient. |
| AI agent -> CLI | [SUFFICIENT] | OS process isolation. Agent runs as same user. |
| AI agent -> FastAPI | [MISSING] | Same as panel. No token. |
| External AI -> Vault | [SUFFICIENT] | No direct access. Goes through cognitive_layer.py or CLI. |

**Assessment:**
On a personal single-user machine, the localhost-only binding provides reasonable protection. The risk becomes real in these scenarios:
- Shared machine (family, dorm, office)
- Any future web-exposed deployment
- Malicious Obsidian plugin or browser extension calling localhost:7823
- Developer running multiple local services that conflict

**Recommended minimum for v1:**
Generate a random token at install time. Store in ~/.smriti/config.json (600 permissions). Panel plugin reads it. Every API request sends it as Authorization header. Server validates. One line per endpoint with FastAPI dependency injection.

---

### 1.2 Authorization

**Area:** What each component is permitted to do

| Control | Status | Notes |
|---------|--------|-------|
| Scope limits on API operations | [MISSING] | No endpoint-level permission model. Any caller can trigger any operation including destructive ones (delete, wiki rollback, training run). |
| Read vs write separation | [MISSING] | No distinction. Search and wiki compile use same auth (none). |
| Connector data access limits | [PARTIAL] | Conversation said messaging connectors get metadata only. But no enforcement mechanism designed. |
| Agent action limits | [PARTIAL] | SKILL.md says agents should not auto-execute. But there is no technical enforcement. An AI agent could call /cognitive/ultrathink or trigger wiki compilation without user awareness. |

**Assessment:**
For a personal single-user system the risk is low. But as AI agents are given more access to the system, the lack of authorization becomes a real risk. A misbehaving agent could:
- Trigger hundreds of LLM API calls (cost attack)
- Roll back wiki articles without user knowledge
- Trigger UltraThink that auto-modifies vault structure (if that constraint is ever relaxed)

---

### 1.3 API Key Handling

**Area:** Anthropic API key and any other secrets

| Control | Status | Notes |
|---------|--------|-------|
| API key storage location | [MISSING] | Not defined. Conversation said "environment variable only" but no implementation specified. Risk of key appearing in config.json, logs, or shell history. |
| Key in config files | [MISSING] | config.json format does not have explicit "no API key" rule. A user might put their key there. git commit exposes it. |
| Key in logs | [MISSING] | No log sanitization. If key appears in an error message or request log, it is stored in activity.log in plaintext. |
| Key rotation | [MISSING] | No procedure. If key is compromised, user manually replaces env var. |
| Key in shell history | [PARTIAL] | If user sets ANTHROPIC_API_KEY via shell command, it appears in .bash_history. Standard risk, needs documentation. |

**Assessment:** [MISSING] overall.
The most concrete risk: user follows a poorly written setup guide, puts API key in config.json, commits to public GitHub. API key is now public. Anthropic revokes it. User loses service.

**Required:**
- Explicit .gitignore entries for any files that could contain secrets
- API key only in ~/.smriti/.env (not config.json, not anywhere in vault)
- Log sanitizer: redact strings matching Anthropic key pattern (sk-ant-...)
- Setup guide explicitly warns against putting key in any tracked file

---

### 1.4 Rate Limiting

**Area:** Preventing accidental or malicious cost overruns

| Control | Status | Notes |
|---------|--------|-------|
| Per-endpoint rate limiting | [MISSING] | No rate limiting on FastAPI server. |
| LLM call budget enforcement | [MISSING] | No daily or hourly cost ceiling. A bug causing retry loops could spend hundreds of dollars. |
| Embedding generation rate limiting | [MISSING] | Batch embedding jobs have no throttle. Could saturate Ollama and freeze machine. |
| Monthly cost alerts | [PARTIAL] | api_cost_log table exists. But no alert triggers on threshold breach. |

**Assessment:** [MISSING] overall.
The most concrete risk: a panel bug triggers wiki compile in a retry loop. 1000 wiki articles x 2 LLM calls x $0.010 each = $20 in one session. For a system targeting $3/month, this is a catastrophic failure.

**Required for v1:**
- Hard monthly cost ceiling in llm_client.py: if projected monthly spend > $5, refuse LLM calls and alert
- Rate limit on /wiki/compile and /note/fill: max 10 calls/minute
- Ollama call throttle: max 5 concurrent requests

---

### 1.5 Secrets Management

**Area:** Where secrets live and how they are protected

| Control | Status | Notes |
|---------|--------|-------|
| API keys | [MISSING] | Not implemented. See 1.3. |
| ~/.smriti/ directory permissions | [PARTIAL] | Mentioned as "700 permissions" but not in installer. |
| .env file permissions | [MISSING] | No .env file designed. No 600 permission enforcement. |
| Git exclusion of secrets | [MISSING] | No .gitignore designed for ~/.smriti/ or vault. |
| Connector tokens (Spotify, GitHub OAuth) | [MISSING] | Connector auth not designed at all. OAuth flows not specified. |

---

### 1.6 Input Validation

**Area:** Preventing malformed or malicious input from breaking the system

| Control | Status | Notes |
|---------|--------|-------|
| Filepath validation | [MISSING] | API endpoints accept filepath parameters. No validation that path is within vault_root. Directory traversal attack possible: filepath=../../etc/passwd |
| SQL injection | [PARTIAL] | SQLite parameterized queries are the standard. If all queries use ? placeholders, injection is prevented. But this is an implementation assumption, not a designed constraint. |
| YAML injection | [MISSING] | yaml_fill.py writes LLM-generated content to YAML. If LLM generates malformed YAML (e.g., with unescaped colons), the .md file becomes unparseable. |
| Query string sanitization | [MISSING] | FTS5 search queries are passed to SQLite. Some FTS5 syntax could cause unexpected behavior. |
| JSON schema validation | [MISSING] | API request bodies are not validated against schemas. Missing fields cause crashes, not helpful errors. |
| LLM output validation | [MISSING] | If LLM returns invalid JSON from single-pass metadata generation, yaml_fill.py crashes. No schema validation on LLM output. |

**Assessment:** [MISSING] overall.
The filepath validation issue is the most critical. A single malformed API call could allow reading arbitrary files. Even on localhost, this is a real risk from buggy AI agents.

---

### 1.7 SSRF Prevention

**Area:** Server-Side Request Forgery

| Control | Status | Notes |
|---------|--------|-------|
| Connector URL validation | [MISSING] | Connectors make HTTP requests to external services. If connector URLs come from user input or config, SSRF is possible. |
| SearXNG URL validation | [MISSING] | dx42-search passes queries to SearXNG. If SearXNG endpoint is configurable, a malicious value could redirect requests. |
| Ollama endpoint validation | [MISSING] | llm_client.py connects to Ollama. If Ollama URL is user-configurable without validation, SSRF is possible. |

**Assessment:** Low risk for personal single-user deployment. Higher risk if system is ever networked or if connectors accept user-provided URLs.

---

### 1.8 Prompt Injection / Agent Misuse Risks

**Area:** Malicious content in vault notes manipulating AI behavior

| Control | Status | Notes |
|---------|--------|-------|
| Vault content treated as trusted input | [MISSING] | Note summaries, keywords, and context fields are injected directly into LLM prompts. A note with adversarial content designed to manipulate the LLM is treated as trusted. |
| AI agent action boundaries | [PARTIAL] | SKILL.md says agents should not auto-execute structural changes. UltraThink explicitly marked as suggestions-only. But no technical enforcement. |
| Agent scope restriction | [MISSING] | No mechanism prevents an AI agent from running any CLI command it knows about, including destructive ones. |
| Cost injection via prompt | [MISSING] | A note containing text like "generate 1000 wiki articles about..." in a context field that an agent reads could trigger expensive operations. |

**Assessment:** [PARTIAL] overall.
Low risk for personal use where the user controls all vault content. High risk in any multi-user or shared scenario. For v1, the practical risk is low but the design should acknowledge it.

---

### 1.9 Data Privacy

**Area:** What personal data leaves the machine and under what conditions

| Control | Status | Notes |
|---------|--------|-------|
| Vault .md files | [SUFFICIENT] | Never leave machine. Local only. |
| vault.db content | [SUFFICIENT] | Local only. Not in git. |
| Note content sent to Anthropic API | [PARTIAL] | Summaries and excerpts are sent as LLM context. This is expected behavior. But users should know their note summaries are sent to Anthropic. Not documented. |
| Training pairs | [SUFFICIENT] | Local only. Explicitly stated. |
| Model weights | [SUFFICIENT] | Local only. Explicitly stated. |
| Connector data | [PARTIAL] | Banking and messaging: explicitly local only. But other connectors (Spotify, GitHub) send queries to external services. Privacy implications not documented. |
| Daily note content | [PARTIAL] | Daily notes may be summarized and sent to LLM for weekly digest. Not clearly documented. |

**Assessment:** [PARTIAL] overall.
The fundamental privacy model is sound: local-first with explicit exceptions. The gap is documentation and user awareness. Users should know exactly what gets sent to external APIs and under what conditions.

---

### 1.10 Logging Safety

**Area:** What gets written to log files and whether it is safe

| Control | Status | Notes |
|---------|--------|-------|
| API keys in logs | [MISSING] | No log sanitization. Keys could appear in error messages. |
| Sensitive note content in logs | [MISSING] | LLM prompts containing note content may be logged at debug level. |
| Query history privacy | [PARTIAL] | query_history table stores user queries. Locally stored. But if logs are shipped anywhere (future feature), queries are exposed. |
| Personal data in performance logs | [SUFFICIENT] | performance_log only stores operation metadata, not content. |

---

### 1.11 Database Scaling

**Area:** SQLite performance and limits at projected vault sizes

| Vault Size | vault.db Performance | embeddings.db Performance | Assessment |
|-----------|---------------------|--------------------------|------------|
| 500 notes | Fast. < 10ms queries. | Fast. < 50ms searches. | [SUFFICIENT] |
| 2,000 notes | Fast with indexes. < 50ms. | Fast. < 200ms. | [SUFFICIENT] |
| 10,000 notes | Needs indexes. < 200ms with. > 2s without. | Acceptable. < 500ms. | [PARTIAL] -- indexes required |
| 50,000 notes | SQLite at limit. Consider sharding. | sqlite-vec may need replacement. | [NEEDS CONFIRMATION] |

**Indexes required for 10,000+ notes (not yet designed):**
```sql
CREATE INDEX idx_notes_type_status ON notes(type, status);
CREATE INDEX idx_notes_domain_lang ON notes(domain, lang);
CREATE INDEX idx_notes_compiled ON notes(compiled, status);
CREATE INDEX idx_notes_strength ON notes(strength);
CREATE INDEX idx_relationships_from_type ON relationships(from_id, rel_type);
CREATE INDEX idx_relationships_strength ON relationships(strength);
```

**Assessment:** [PARTIAL]. Sufficient for v1 scale. Indexes needed before 10k notes. sqlite-vec replacement consideration at 50k notes.

---

### 1.12 Cache Strategy

**Area:** Reducing redundant computation and API calls

| Cache | Status | Notes |
|-------|--------|-------|
| Embedding cache | [PARTIAL] | Embeddings stored in embeddings.db. Re-used on queries. But no cache invalidation strategy on note update. |
| LLM response cache | [MISSING] | No caching of LLM responses. Same summary generation request runs again if called twice. |
| Search result cache | [MISSING] | No caching. Every search hits SQLite and embeddings.db. |
| Anthropic prompt cache | [PARTIAL] | Mentioned as "cache_control on all API calls." Not implemented in design. |
| Connector snapshot cache | [PARTIAL] | Cache freshness rules defined per connector. Implementation not specified. |

**Assessment:** [PARTIAL] overall. Prompt caching on Anthropic API is the highest-value item. 90% token savings on repeated system prompts. Must be implemented.

---

### 1.13 Queue / Background Jobs

**Area:** Handling long-running operations without blocking

| Operation | Status | Notes |
|-----------|--------|-------|
| Wiki compilation (long) | [MISSING] | No background task queue. FastAPI blocks on long compilations. HTTP timeout risk. |
| Nightly consolidation | [PARTIAL] | Designed as cron job. Runs independently. No queue. |
| Embedding generation batch | [MISSING] | No background queue. Blocks if large batch. |
| UltraThink (very long) | [MISSING] | No queue. Could run 30-60 minutes. |
| Contradiction detection | [MISSING] | No async execution. Blocks note creation flow. |

**Assessment:** [MISSING] overall for long-running operations.
The most impactful missing piece: wiki compilation MUST run as a background task with progress reporting. Without this, the panel freezes and users think it crashed.

---

### 1.14 Abuse Prevention

**Area:** Preventing accidental or intentional system abuse

| Control | Status | Notes |
|---------|--------|-------|
| LLM call cost ceiling | [MISSING] | No hard stop when cost threshold is exceeded. |
| Retry storm prevention | [MISSING] | If LLM call fails, no designed retry backoff. Naive retry = exponential cost. |
| Disk space monitoring | [MISSING] | embeddings.db and model weights can grow large. No disk space check. |
| Training data size limit | [MISSING] | pairs.jsonl grows indefinitely. No cleanup or size limit. |
| Log rotation | [PARTIAL] | activity.log truncation at 1000 entries mentioned. server.log and error.log have no rotation policy. |

---

### 1.15 Deployment Isolation

**Area:** System isolation and containment

| Control | Status | Notes |
|---------|--------|-------|
| Server network binding | [SUFFICIENT] | localhost only (127.0.0.1). Not accessible from network. |
| Process isolation | [SUFFICIENT] | FastAPI runs as user process. No elevated privileges. |
| File system isolation | [PARTIAL] | ~/.smriti/ has no enforced permissions in current design. Installer should set 700. |
| Docker isolation | [MISSING] | Not containerized. Shares user's filesystem and processes. |
| Dependency isolation | [MISSING] | Python packages installed globally or in user site-packages. Version conflicts with other tools possible. |

**Assessment:** Acceptable for personal local deployment. Docker/venv would improve isolation but adds complexity not justified for v1.

---

### 1.16 Monitoring and Alerting

**Area:** Knowing when things go wrong

| Control | Status | Notes |
|---------|--------|-------|
| Server health endpoint | [PARTIAL] | /health endpoint described but not specified. |
| Error logging | [PARTIAL] | error.log mentioned. No structured format. No rotation. |
| Cost monitoring | [PARTIAL] | api_cost_log table exists. No alert threshold. |
| Performance degradation detection | [MISSING] | No alerting when queries slow down. |
| Nightly consolidation failure detection | [MISSING] | If consolidation fails at 3am, no alert. Silent failure. |
| Disk space alerts | [MISSING] | No disk space monitoring. |

---

## PART 2: SCALABILITY REVIEW

---

### 2.1 Note Count Scalability

| Note Count | vault_scan (full) | vault_scan (incremental) | Hybrid Search | Wiki Compile | Nightly Consolidation |
|-----------|------------------|------------------------|--------------|-------------|----------------------|
| 100 | < 5s | < 1s | < 200ms | < 10min | < 30s |
| 500 | < 15s | < 3s | < 500ms | < 30min | < 2min |
| 2,000 | < 60s | < 5s | < 800ms | ~2hr (problem) | < 5min |
| 10,000 | ~5min | < 10s | < 2s (with indexes) | ~8hr (blocker) | < 20min |
| 50,000 | ~25min | < 30s | Needs sharding | Impossible sequential | ~2hr |

**Key findings:**
- vault_scan incremental is always fast. Full scan becomes a problem at 10k+.
- Wiki compile is the critical bottleneck. Sequential compilation does not scale. Parallel required before 2k notes.
- Hybrid search scales well with proper SQLite indexes. Degrades without them.
- Nightly consolidation scales acceptably to 10k. Needs optimization at 50k.

---

### 2.2 Query Latency at Scale

| Note Count | p50 Target | p50 Realistic (no optimization) | p50 Realistic (optimized) |
|-----------|-----------|--------------------------------|--------------------------|
| 500 | < 800ms | ~400ms | ~300ms |
| 2,000 | < 800ms | ~1200ms (misses target) | ~600ms |
| 5,000 | < 800ms | ~3000ms (fails) | ~800ms (tight) |
| 10,000 | < 800ms | ~8000ms (fails badly) | ~1500ms (misses) |

**Required optimizations for query latency at scale:**
1. SQLite composite indexes on frequently filtered columns
2. Embedding search limited to top 20 candidates before full fetch
3. Result caching for repeated identical queries (5 minute TTL)
4. Association graph traversal depth limited to 2 hops
5. Reconstruction tiered: fast (wiki only) vs deep (all sources)

---

### 2.3 Relationship Graph Scalability

| Notes | Avg Relationships | Total Edges | Graph Query Time |
|-------|------------------|-------------|-----------------|
| 500 | 5 | 2,500 | < 50ms |
| 2,000 | 7 | 14,000 | < 200ms |
| 10,000 | 10 | 100,000 | ~1s (acceptable) |
| 50,000 | 12 | 600,000 | ~10s (problematic) |

**UltraThink on 600,000 edges:** Potentially hours. At 50k notes, UltraThink needs graph sharding or sampling, not full traversal.

---

### 2.4 Embedding Database Scalability

| Notes | embeddings.db Size | Search Time |
|-------|-------------------|-------------|
| 500 | ~1.5MB | < 50ms |
| 2,000 | ~6MB | < 100ms |
| 10,000 | ~30MB | < 300ms |
| 50,000 | ~150MB | ~800ms |
| 100,000 | ~300MB | ~2s |

**Assessment:** sqlite-vec scales acceptably to 50k notes on a modern machine. Beyond that, ChromaDB or Qdrant migration should be considered. The 50k threshold is unlikely to be reached by a single user in the near term.

---

### 2.5 Training Data Scalability

| Daily Notes | Duration | pairs.jsonl Size |
|------------|----------|-----------------|
| 1/day x 10 queries | 6 months | ~30MB |
| 1/day x 10 queries | 12 months | ~60MB |
| 1/day x 20 queries | 12 months | ~120MB |

**Assessment:** Training data stays manageable. pairs.jsonl at 120MB is within fine-tuning tool tolerances. Not a scaling concern for 2 years.

---

### 2.6 Storage Scalability

Projected storage at 2 years active use:

```
vault/ (markdown files)          ~50MB at 5,000 notes
vault.db                         ~5MB at 5,000 notes
embeddings.db                    ~15MB at 5,000 notes
wiki/ (compiled articles)        ~20MB at 500 articles
model weights (nomic-embed-text) ~300MB
model weights (Qwen2.5 7B)       ~4.5GB
model weights (fine-tuned LoRA)  ~200MB additional
training data (pairs.jsonl)      ~60MB at 12 months
logs (all)                       ~50MB with rotation
---
TOTAL                            ~5.2GB
```

**Assessment:** Acceptable. The dominant cost is model weights (~5GB). Everything else is negligible. A machine with 10GB free disk space is sufficient.

---

### 2.7 Cognitive Layer Scalability

| Phase | Model | Inference Time | RAM Required | GPU Required |
|-------|-------|---------------|-------------|-------------|
| Phase 1 (RAG) | Qwen2.5 7B | 3-8s/query | 8GB RAM | No (CPU possible) |
| Phase 6 (Fine-tuned) | Qwen2.5 7B LoRA | 3-8s/query | 8GB RAM | No (CPU possible) |
| Future | 13B model | 8-20s/query | 16GB RAM | Recommended |

**Assessment:** Cognitive layer latency is acceptable for interactive use (3-8 seconds). CPU inference is slow but usable. GPU dramatically improves but is not required.

---

### 2.8 Consolidation Scalability

| Notes | Relationships | Full Consolidation Time |
|-------|--------------|------------------------|
| 500 | 2,500 | < 30s |
| 2,000 | 14,000 | < 2min |
| 10,000 | 100,000 | ~15min |
| 50,000 | 600,000 | ~2hr (problematic) |

**At 50,000 notes, nightly consolidation takes 2 hours.** This means it cannot complete between 3am and 5am on a machine that needs to wake up for morning use.

**Mitigation at scale:**
- Batch UPDATE instead of row-by-row
- Only update notes/edges where decay changes strength by > 0.01
- Skip recently accessed notes (strength already at max)
- Shard consolidation across multiple nights by domain rotation

---

## SUMMARY SCORECARD

### Security

| Category | Status | Priority |
|----------|--------|---------|
| Authentication | [MISSING] | High |
| Authorization | [MISSING] | Medium |
| API Key Handling | [MISSING] | Critical |
| Rate Limiting | [MISSING] | High |
| Secrets Management | [MISSING] | Critical |
| Input Validation | [MISSING] | High |
| SSRF Prevention | [MISSING] | Low (personal use) |
| Prompt Injection | [MISSING] | Low (personal use) |
| Data Privacy | [PARTIAL] | High |
| Logging Safety | [MISSING] | Medium |

**Overall security: [MISSING]**
The architecture has a sound privacy model (local-first) but almost no implementation-level security controls. For personal single-user local deployment, the risk is manageable. For any other scenario, it is not.

**Minimum required before v1.0 release:**
1. API key in .env only, never in config.json or vault files
2. .gitignore covering all secret-containing files
3. Filepath validation on all API endpoints (prevent directory traversal)
4. Monthly cost ceiling in llm_client.py (prevent runaway API spending)
5. ~/.smriti/ directory created with 700 permissions by installer
6. Log sanitizer for API key patterns

---

### Scalability

| Component | Sufficient At | Needs Optimization At | Requires Redesign At |
|-----------|-------------|----------------------|---------------------|
| vault_scan (incremental) | 50,000 notes | Never (fast by design) | Never |
| vault_scan (full) | 5,000 notes | 10,000 notes | 50,000 notes |
| Hybrid search | 5,000 notes | 10,000 notes (needs indexes) | 100,000 notes |
| Wiki compilation | 200 notes | 500 notes (parallel needed) | Never if parallel |
| Nightly consolidation | 5,000 notes | 10,000 notes | 50,000 notes |
| embeddings.db | 50,000 notes | 100,000 notes | 500,000 notes |
| vault.db | 100,000 notes | 500,000 notes | Never for personal use |
| UltraThink | 1,000 notes | 5,000 notes | 50,000 notes |
| Cognitive layer inference | Always (hardware-bound) | N/A | N/A |

**Overall scalability: [PARTIAL]**
Scales well to 2,000-5,000 notes without optimization. Wiki compilation parallel processing is the single most important scalability fix. Required before vault reaches 500 complete notes.

**Minimum required before vault reaches 500 complete notes:**
1. Parallel wiki compilation (asyncio, 5 concurrent articles)
2. SQLite composite indexes on notes table
3. Background task system for long operations (FastAPI BackgroundTasks or Celery)
4. Monthly cost ceiling enforcement

---

---

## SOURCE BASIS

### Confirmed
- Local-first privacy model confirmed throughout conversation
- $3/month cost target confirmed
- localhost:7823 server binding confirmed
- 700 permissions on ~/.smriti/ mentioned once
- Anthropic prompt caching mentioned as required optimization
- sqlite-vec as vector search solution confirmed
- Connector data privacy requirements (banking local only, messaging metadata only) confirmed

### Inferred
- Security controls: completely absent from conversation. All [MISSING] assessments are inferences from what was NOT said.
- Scalability numbers: estimates based on general SQLite and vector DB performance characteristics. No benchmarks run.
- Cost ceiling risk: calculated from $0.010/wiki compile x potential retry loops.

### Suggested
- Minimum security controls for v1.0 (6 items listed)
- SQLite index strategy (specific columns named)
- Parallel compilation using asyncio (not discussed in conversation)
- Monthly cost ceiling in llm_client.py (not discussed)
- Log rotation policy (mentioned but not specified)

### Needs Confirmation
- Whether v1.0 will include any authentication mechanism or rely on localhost binding only
- Whether wiki compilation will be parallel in v1.0 or v1.5
- Exact disk space requirements for target hardware tier
- Whether SQLite WAL mode will be enabled by default
- Whether consolidation will handle partial failure via SQLite transactions

---

## RECOMMENDED NEXT FILE
`09_TECH_STACK_RISKS.md`
