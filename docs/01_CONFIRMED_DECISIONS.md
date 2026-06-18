# 01_CONFIRMED_DECISIONS.md
# Smriti — Confirmed Decisions
**Extracted from:** Claude conversation (full session)
**Purpose:** Decisions clearly supported by conversation — safe to implement without re-confirmation
**Date:** 2026-06-11

---

## DECISION CATEGORIES

1. [Project Identity](#1-project-identity)
2. [Core Philosophy and Constraints](#2-core-philosophy-and-constraints)
3. [Folder Architecture](#3-folder-architecture)
4. [YAML Schema](#4-yaml-schema)
5. [Note Types and Lifecycle](#5-note-types-and-lifecycle)
6. [Naming Conventions](#6-naming-conventions)
7. [Templates and Automation](#7-templates-and-automation)
8. [Wiki Pipeline](#8-wiki-pipeline)
9. [Cognitive Algorithms](#9-cognitive-algorithms)
10. [Interaction Model](#10-interaction-model)
11. [Storage and Database](#11-storage-and-database)
12. [Tech Stack](#12-tech-stack)
13. [AI and LLM Strategy](#13-ai-and-llm-strategy)
14. [Benchmarking](#14-benchmarking)
15. [Open Source and Distribution](#15-open-source-and-distribution)
16. [Human vs Automated Responsibilities](#16-human-vs-automated-responsibilities)

---

## 1. PROJECT IDENTITY

---

### D-001 — Project Name: Smriti

| Field | Value |
|-------|-------|
| **Decision** | Project is named **Smriti** (स्मृति) |
| **Category** | Project Identity |
| **Reason** | Sanskrit word meaning "living memory" / "that which is remembered". Philosophically precise: in Indian tradition, Smriti = knowledge compiled from raw experience (Shruti), organized, cross-linked, updated over generations — exactly what the wiki pipeline does. Two syllables, globally pronounceable, unique in tech space. |
| **Supporting Evidence** | Explicit brainstorm of Sanskrit names (Chitta, Smriti, Spanda, Kosha, Prajna); user confirmed Smriti after detailed explanation. User asked "how about smriti?" and conversation confirmed it as final choice. |
| **Confidence** | High |
| **Implementation Impact** | CLI binary named `smriti`, system folder `~/.smriti/`, GitHub repo `dx42/smriti`, all documentation uses Smriti |
| **May Need Re-confirmation** | No |

---

### D-002 — Author Handle: dx42

| Field | Value |
|-------|-------|
| **Decision** | User handle is `dx42`; default `author:` field value is `dx` |
| **Category** | Project Identity |
| **Reason** | User's established handle throughout conversation |
| **Confidence** | High |
| **Implementation Impact** | `author: dx` in all templates; `dx42` in GitHub org/repo name |
| **May Need Re-confirmation** | No |

---

## 2. CORE PHILOSOPHY AND CONSTRAINTS

---

### D-003 — Plain Text as Immortal Foundation

| Field | Value |
|-------|-------|
| **Decision** | All knowledge storage uses plain Markdown (.md) files with YAML frontmatter. This layer must survive all tool changes. |
| **Category** | Core Philosophy |
| **Reason** | "Plain text outlives every application ever written." Readable with any text editor in any decade. Zero vendor lock-in. Diffable with standard tools. |
| **Supporting Evidence** | Repeated throughout conversation as non-negotiable. Explicitly stated: "The only layer that lasts 100 years." |
| **Confidence** | High |
| **Implementation Impact** | No proprietary formats anywhere in the knowledge layer. SQLite, models, scripts are all separate from the knowledge files. |
| **May Need Re-confirmation** | No |

---

### D-004 — Local-First, Privacy-First

| Field | Value |
|-------|-------|
| **Decision** | System runs 90%+ locally. Sensitive data never leaves the machine. No mandatory cloud sync. |
| **Category** | Core Constraint |
| **Reason** | System handles personal journals, health data, financial signals, behavioral patterns — maximum privacy required. |
| **Supporting Evidence** | Stated explicitly: "local first. Private. Owned completely." Specific rules: bank/messaging connectors local-only, never in git, never backed up to cloud. |
| **Confidence** | High |
| **Implementation Impact** | Ollama for local LLM, nomic-embed-text for local embeddings, sqlite-vec instead of cloud vector DB, SearXNG self-hosted for web search |
| **May Need Re-confirmation** | No |

---

### D-005 — Monthly API Cost Target < $3

| Field | Value |
|-------|-------|
| **Decision** | System should cost less than $3/month in external API calls at active usage |
| **Category** | Performance Constraint |
| **Reason** | Sustainability. System should not require ongoing significant spend. |
| **Supporting Evidence** | Explicitly stated multiple times; cost breakdown provided: search ~$1.50, wiki compile ~$0.80, other ~$0.50 |
| **Confidence** | High |
| **Implementation Impact** | Single-pass metadata generation, prompt caching, local-first routing, summary-first retrieval all required |
| **May Need Re-confirmation** | No — but threshold may shift with usage |

---

### D-006 — 70%+ Operations Local

| Field | Value |
|-------|-------|
| **Decision** | Target: 70% or more of all operations run locally without any API calls |
| **Category** | Performance Constraint |
| **Reason** | Cost, privacy, offline capability |
| **Confidence** | High |
| **Implementation Impact** | Routing logic in cognitive layer must prefer local first; cloud only for complex synthesis |
| **May Need Re-confirmation** | No |

---

### D-007 — System is a Cognitive OS, Not a Note App

| Field | Value |
|-------|-------|
| **Decision** | Smriti is explicitly categorized as a **Cognitive Operating System** — not a note-taking app, not a second brain in the Tiago Forte sense, not a RAG pipeline |
| **Category** | Core Philosophy |
| **Reason** | Framing drives all design decisions. A note app optimizes storage. A Cognitive OS implements all memory processes. |
| **Supporting Evidence** | Stated repeatedly. All 5 knowledge types and 7 memory processes explicitly mapped to system components. |
| **Confidence** | High |
| **Implementation Impact** | Marketing, documentation, feature priority all align to cognitive OS framing |
| **May Need Re-confirmation** | No |

---

## 3. FOLDER ARCHITECTURE

---

### D-008 — Role-Based Root Folders (Not Topic-Based)

| Field | Value |
|-------|-------|
| **Decision** | Root folders represent **roles information plays in life**, not topics. Topics grow unpredictably; roles are stable for decades. |
| **Category** | Vault Architecture |
| **Reason** | Topic-based folders require constant restructuring as interests change. Role-based folders (capture, knowledge, active, self, output, system, meta, wiki, scratch, archive) never change. |
| **Supporting Evidence** | Explicit design principle repeated throughout. Final structure confirmed with user's tree output. |
| **Confidence** | High |
| **Implementation Impact** | Installer creates exactly these folders; no folder created for a topic at root level |
| **May Need Re-confirmation** | No |

---

### D-009 — Confirmed Vault Root Folder Numbers

| Field | Value |
|-------|-------|
| **Decision** | 00-Inbox, 01-Knowledge, 02-Active, 03-Self, 04-Output, 05-System, 06-Meta, 07-Wiki, 08-Archive |
| **Category** | Vault Architecture |
| **Reason** | Numbered prefixes force deterministic sort order in Obsidian file explorer |
| **Supporting Evidence** | Confirmed by user sharing actual tree output matching this structure |
| **Confidence** | High |
| **Implementation Impact** | Installer creates exactly these folders |
| **May Need Re-confirmation** | No — 08-Scratch was discussed but user chose to use Inbox subfolders instead |

---

### D-010 — Inbox Subfolders: Rough and Scrap Inside Inbox

| Field | Value |
|-------|-------|
| **Decision** | Rough and Scrap notes live as subfolders inside 00-Inbox, not as a separate 08-Scratch folder |
| **Category** | Vault Architecture |
| **Reason** | User explicitly stated: "i have decided to make the rough and scrap in inbox from now" |
| **Supporting Evidence** | User's own tree output shows: 00-Inbox / 00-Rough / 01-Scrap |
| **Confidence** | High |
| **Implementation Impact** | Templater folder templates map to Inbox/Rough and Inbox/Scrap |
| **May Need Re-confirmation** | No |

---

### D-011 — ~/.smriti/ as System Home (Outside Vault)

| Field | Value |
|-------|-------|
| **Decision** | All Python scripts, databases, model weights, server code, and logs live in `~/.smriti/` — completely outside the Obsidian vault |
| **Category** | System Architecture |
| **Reason** | Obsidian indexes everything in the vault. Binary files (vault.db, embeddings.db, model weights) would cause Obsidian to crash or freeze if inside vault. ~/.smriti follows Unix hidden directory convention (like ~/.ssh, ~/.ollama, ~/.config). |
| **Supporting Evidence** | Explicitly decided in "~/.smriti or System folder" discussion. User confirmed: "~/.smriti" as correct location. |
| **Confidence** | High |
| **Implementation Impact** | Installer creates ~/.smriti/ tree. vault only contains markdown + small JSON. |
| **May Need Re-confirmation** | No |

---

### D-012 — 05-System/Brain/ as Bridge Folder

| Field | Value |
|-------|-------|
| **Decision** | `05-System/Brain/` exists inside vault and contains ONLY small config files (config.json, SKILL.md, Agents/, Skills/, Commands/, Patterns/). It bridges vault to ~/.smriti/ system. |
| **Category** | System Architecture |
| **Reason** | These are human-readable markdown and small JSON files Obsidian handles fine. They are the "how to think" layer — belong with the vault for version control and portability. |
| **Supporting Evidence** | Explicitly designed in architecture discussion. Renamed from "Smriti" to "Brain" during conversation. |
| **Confidence** | High |
| **Implementation Impact** | Brain/ is in vault, system files are in ~/.smriti/. config.json in Brain/ points to ~/.smriti/ paths. |
| **May Need Re-confirmation** | No |

---

### D-013 — 07-Wiki as Separate Git Repository

| Field | Value |
|-------|-------|
| **Decision** | 07-Wiki is a **separate git repository** from the main vault. Every wiki compilation results in a git commit. |
| **Category** | Wiki Architecture |
| **Reason** | Clean history of wiki evolution. Per-article rollback. Optional public sharing. Clean separation from personal vault. |
| **Supporting Evidence** | Explicitly stated: "07-Wiki is a separate git repository." Git commit format defined. |
| **Confidence** | High |
| **Implementation Impact** | Installer initializes separate wiki git repo. wiki_compiler.py commits after each compile. |
| **May Need Re-confirmation** | No |

---

### D-014 — Archive Mirrors Main Structure

| Field | Value |
|-------|-------|
| **Decision** | 08-Archive contains subfolders: Knowledge/, Active/, Self/, Output/ — mirroring the main vault structure |
| **Category** | Vault Architecture |
| **Reason** | Archived notes keep their domain context. Easy to find where something came from. |
| **Supporting Evidence** | Confirmed in folder design discussion. User's tree shows this structure. |
| **Confidence** | High |
| **Implementation Impact** | Installer creates Archive/Knowledge, Archive/Active, Archive/Self, Archive/Output |
| **May Need Re-confirmation** | No |

---

### D-015 — Index Notes Only Created When 3+ Notes Exist

| Field | Value |
|-------|-------|
| **Decision** | An index note is created for a folder only when the **third note** is added to that folder — not before |
| **Category** | Vault Architecture |
| **Reason** | An index with 1-2 links is pure overhead. An index with 3+ links is genuinely useful for navigation and LLM traversal. |
| **Supporting Evidence** | Explicitly stated: "Create an index note when the third note added to a folder. Not before." |
| **Confidence** | High |
| **Implementation Impact** | No pre-created empty index notes. User creates as folders fill organically. |
| **May Need Re-confirmation** | No |

---

## 4. YAML SCHEMA

---

### D-016 — Minimum Viable YAML (8 Fields Only for Initial Setup)

| Field | Value |
|-------|-------|
| **Decision** | Minimum viable template uses only 8 fields: `id, title, date, type, status, domain, summary, keywords` |
| **Category** | YAML Schema |
| **Reason** | Reduce friction. More fields before need = overhead that stops note-taking. Add fields when actually needed. |
| **Supporting Evidence** | Explicitly stated when user was overwhelmed: "Stop using the 30-field schema. Start with this: 8 fields." |
| **Confidence** | High |
| **Implementation Impact** | Initial templates use minimal schema. Full schema available but not enforced on day 1. |
| **May Need Re-confirmation** | No |

---

### D-017 — ID System: Prefix + Timestamp

| Field | Value |
|-------|-------|
| **Decision** | IDs follow format: `prefix-YYYYMMDDHHmmss`. Each note type has a unique prefix. |
| **Category** | YAML Schema |
| **Reason** | Type immediately identifiable from ID alone without opening note. Guaranteed unique if one note per second. Auto-generated by Templater. |
| **Supporting Evidence** | Explicitly designed and confirmed. Full prefix table created. |
| **Confidence** | High |
| **Implementation Impact** | All Templater templates use `<% tp.date.now("YYYYMMDDHHmmss") %>` with appropriate prefix |
| **May Need Re-confirmation** | No |

**Confirmed prefix table:**
```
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

---

### D-018 — Three-Level Classification: domain / lang / topic

| Field | Value |
|-------|-------|
| **Decision** | Three separate YAML fields for classification: `domain` (area of life), `lang` (subject within domain), `topic` (concept within subject) |
| **Category** | YAML Schema |
| **Reason** | Enables three independent query axes. `topic` field uniquely creates cross-domain connections: same topic across different domains/langs reveals unexpected patterns. |
| **Supporting Evidence** | Extensively discussed and justified. Multiple cross-domain query examples given. Explicitly confirmed over single-tag approach. |
| **Confidence** | High |
| **Implementation Impact** | Three separate indexed fields in vault.db. Queries can filter any combination independently. |
| **May Need Re-confirmation** | No |

---

### D-019 — Summary Field is Mandatory Before Complete

| Field | Value |
|-------|-------|
| **Decision** | `summary` must be filled before `status` can be set to `complete` or `evergreen`. Panel enforces this. |
| **Category** | YAML Schema |
| **Reason** | Summary is the LLM traversal decision field. Empty summary = note invisible to wiki compilation and cognitive layer. |
| **Supporting Evidence** | Stated repeatedly: "Summary is the most important field." Validation rules explicitly list summary as mandatory. |
| **Confidence** | High |
| **Implementation Impact** | Panel plugin disables "Mark Complete" button if summary is empty. Validation in note_health.py. |
| **May Need Re-confirmation** | No |

---

### D-020 — context Field: Human Only, Never AI Generated

| Field | Value |
|-------|-------|
| **Decision** | The `context` field is permanently human-only. AI must never generate, suggest, or fill it. |
| **Category** | YAML Schema |
| **Reason** | Context is the raw internal monologue — psychological fingerprint, irreplaceable personal insight. AI-generated context is noise. "An empty context is honest. An AI-generated context is noise." |
| **Supporting Evidence** | Stated multiple times with emphasis. Template shows it as human section. |
| **Confidence** | High |
| **Implementation Impact** | AI tools (Text Generator, yaml_fill.py, note-agent) must explicitly skip context field |
| **May Need Re-confirmation** | No |

---

### D-021 — connects_to Field: Human Only, Never Auto-Generated

| Field | Value |
|-------|-------|
| **Decision** | The `connects_to` field is permanently human-only. AI may suggest candidates but never auto-apply. |
| **Category** | YAML Schema |
| **Reason** | connects_to is for non-obvious cross-domain insights that only the human can perceive. Obvious connections are already captured by Obsidian backlinks automatically. |
| **Supporting Evidence** | Explicitly stated: "connects_to human only. never AI." Repeated in multiple sections. |
| **Confidence** | High |
| **Implementation Impact** | All automation skips connects_to. Panel shows suggestions only with human checkbox approval. |
| **May Need Re-confirmation** | No |

---

### D-022 — Forgetting Curve Fields in YAML

| Field | Value |
|-------|-------|
| **Decision** | Three forgetting curve fields added to YAML: `strength` (default 0.7), `access_count` (default 0), `last_accessed`, `review_due` |
| **Category** | YAML Schema |
| **Reason** | Forgetting curve requires tracking access history per note. These fields power the review queue and search ranking. |
| **Supporting Evidence** | Explicitly designed as "UPGRADE 4: Forgetting Curve" in architecture. Fields confirmed in final schema. |
| **Confidence** | High |
| **Implementation Impact** | All auto-managed. Templater sets defaults. Python updates on access. |
| **May Need Re-confirmation** | No |

---

### D-023 — Contradiction Flags in YAML

| Field | Value |
|-------|-------|
| **Decision** | Two contradiction fields: `has_contradiction: false` (default) and `contradicts: []` (list of conflicting note IDs) |
| **Category** | YAML Schema |
| **Reason** | Contradiction detector needs to flag both notes and surface in panel. Auto-set by contradiction_detector.py. |
| **Supporting Evidence** | Part of confirmed YAML schema in architecture discussion. |
| **Confidence** | High |
| **Implementation Impact** | Auto-managed. Never manually set. |
| **May Need Re-confirmation** | No |

---

### D-024 — Compilation Tracking Fields in YAML

| Field | Value |
|-------|-------|
| **Decision** | Four compilation fields: `compiled: false`, `compiled_date`, `compiled_version`, `wiki_article` |
| **Category** | YAML Schema |
| **Reason** | wiki_compiler.py needs to track what was compiled, when, and which wiki article it produced. `compiled: false` is the primary trigger for wiki compilation eligibility. |
| **Supporting Evidence** | Explicitly confirmed in YAML upgrade discussion. |
| **Confidence** | High |
| **Implementation Impact** | wiki_compiler.py sets all four on compilation. |
| **May Need Re-confirmation** | No |

---

### D-025 — Tags: Max 4, Big Picture Themes Only

| Field | Value |
|-------|-------|
| **Decision** | Maximum 4 tags per note. Tags are cross-domain big picture themes ONLY — not duplicates of domain/lang/topic/keywords/status. |
| **Category** | YAML Schema |
| **Reason** | Tags serve a unique purpose: connecting same CONCERN across different DOMAINS. If a field is already covered by domain/lang/topic, it must not be repeated as a tag. |
| **Supporting Evidence** | Explicitly stated: "Tags are NOT duplicates of domain/lang/topic." Complete tag vocabulary defined. Max 4 confirmed multiple times. |
| **Confidence** | High |
| **Implementation Impact** | AI tag suggestions filtered to ensure no duplication of other YAML fields. Validation in note_health.py. |
| **May Need Re-confirmation** | No |

---

### D-026 — template_version Field

| Field | Value |
|-------|-------|
| **Decision** | Every note includes `template_version: "1.0"` to track which schema version was used at creation |
| **Category** | YAML Schema |
| **Reason** | Enables identifying notes that need migration when schema evolves. Without it, impossible to know which notes have old fields. |
| **Supporting Evidence** | Explicitly included in final schema. Migration strategy designed around it. |
| **Confidence** | High |
| **Implementation Impact** | Every Templater template hardcodes current version. vault_scan.py groups notes by version. |
| **May Need Re-confirmation** | No |

---

## 5. NOTE TYPES AND LIFECYCLE

---

### D-027 — Daily Notes Are Unstructured (3 Sentences Minimum)

| Field | Value |
|-------|-------|
| **Decision** | Daily notes have NO required structure below the YAML. Minimum: 3 honest sentences. User explicitly rejected structured templates. |
| **Category** | Note Lifecycle |
| **Reason** | Structured templates become "homework" and get abandoned. Unstructured writing captures authentic psychological fingerprint. |
| **Supporting Evidence** | User stated: "i am not a fan of structuring the daily notes because it goes with flow." Confirmed unstructured approach. |
| **Confidence** | High |
| **Implementation Impact** | T - Daily.md template has only YAML + one blank line |
| **May Need Re-confirmation** | No |

---

### D-028 — Daily Notes Auto-Complete at Midnight

| Field | Value |
|-------|-------|
| **Decision** | Daily notes automatically transition from `status: draft` to `status: complete` at midnight, or on next vault login, or on next vault scan |
| **Category** | Note Lifecycle |
| **Reason** | Removes manual step. Day is over = note is complete. |
| **Supporting Evidence** | Explicitly stated in lifecycle rules |
| **Confidence** | High |
| **Implementation Impact** | vault_scan.py checks daily notes, applies auto-complete logic |
| **May Need Re-confirmation** | No |

---

### D-029 — Rough Notes Auto-Archive/Delete

| Field | Value |
|-------|-------|
| **Decision** | Processed rough notes auto-archive after 14 days. Abandoned rough notes auto-delete after 30 days (configurable). |
| **Category** | Note Lifecycle |
| **Reason** | Rough notes are temporary thinking tools. Without auto-cleanup they accumulate as noise. |
| **Supporting Evidence** | Stated explicitly in lifecycle rules. Panel setting for configuring days. |
| **Confidence** | High |
| **Implementation Impact** | consolidation.py or vault_scan.py checks discard_after field and status |
| **May Need Re-confirmation** | Threshold values (14/30 days) may need adjustment based on use |

---

### D-030 — Wiki Compilation Requires complete or evergreen Status

| Field | Value |
|-------|-------|
| **Decision** | A knowledge note is only eligible for wiki compilation if `status: complete` OR `status: evergreen`. Draft and review notes are excluded. |
| **Category** | Wiki Lifecycle |
| **Reason** | Only mature, verified knowledge should be compiled. Drafts contain confusion and uncertainty that would contaminate wiki articles. |
| **Supporting Evidence** | Stated as explicit compilation gate: "type:notes will only be compiled if they are completed or evergreen" |
| **Confidence** | High |
| **Implementation Impact** | wiki_compiler.py filters: WHERE status IN ('complete', 'evergreen') AND compiled = false |
| **May Need Re-confirmation** | No |

---

### D-031 — obsolete: true Permanently Excludes from Everything

| Field | Value |
|-------|-------|
| **Decision** | Setting `obsolete: true` permanently excludes a note from wiki compilation, search results, and all queries. Note is kept but invisible to the system. |
| **Category** | Note Lifecycle |
| **Reason** | Some notes become permanently wrong or irrelevant but should be kept for historical record. Hard deletion loses history. |
| **Supporting Evidence** | Explicitly stated in lifecycle rules and YAML schema |
| **Confidence** | High |
| **Implementation Impact** | Every query, compilation, and search adds WHERE obsolete = false |
| **May Need Re-confirmation** | No |

---

### D-032 — parent Field Only Accepts idx- Prefixed Notes, Same Lang

| Field | Value |
|-------|-------|
| **Decision** | The `parent` field only accepts wikilinks to notes where the target note's `id` starts with `idx-` AND the target note's `lang` matches the current note's `lang` |
| **Category** | Note Architecture |
| **Reason** | Prevents broken tree hierarchy. A leaf note pointing to another leaf note as parent breaks tree traversal. Cross-language parents break semantic grouping. |
| **Supporting Evidence** | Explicitly designed with constraint enforcement. Panel plugin validates this. |
| **Confidence** | High |
| **Implementation Impact** | Panel shows validation: [✓] valid index note / [✗] not an index note. Most specific folder depth wins if multiple candidates. |
| **May Need Re-confirmation** | No |

---

## 6. NAMING CONVENTIONS

---

### D-033 — Index Notes Named "00 - DomainName"

| Field | Value |
|-------|-------|
| **Decision** | Index notes are named `"00 - DomainName"` — zero prefix forces top position in file explorer |
| **Category** | Naming Convention |
| **Reason** | The 00 prefix keeps index at top of any folder always. Dash-space separator is clean and consistent. |
| **Supporting Evidence** | User confirmed: "i want to use index as '00 - Rust'" |
| **Confidence** | High |
| **Implementation Impact** | Template auto-renames using this convention. Obsidian colors/arrows system recognizes this pattern. |
| **May Need Re-confirmation** | No |

---

### D-034 — Hyphen as Standard Separator (Never Underscore or Dot in Note Names)

| Field | Value |
|-------|-------|
| **Decision** | Hyphens (-) are the ONLY separator in note names. Never underscore. Never dot (except for 00. prefix in index notes). |
| **Category** | Naming Convention |
| **Reason** | Consistency for Obsidian search, URL-safety, parser-safety. Dot in filenames causes issues with some parsers. |
| **Supporting Evidence** | Explicitly stated in naming convention rules |
| **Confidence** | High |
| **Implementation Impact** | Templater rename scripts strip non-hyphen separators |
| **May Need Re-confirmation** | No |

---

### D-035 — Rough/Scrap Auto-Rename Convention

| Field | Value |
|-------|-------|
| **Decision** | Rough notes: `Title-Rough-YYYYMMDD-XXXX`. Scrap notes: `Title-Scrap-YYYYMMDD-XXXX`. XXXX = 4-char random suffix. Title optional (skip with Enter). |
| **Category** | Naming Convention |
| **Reason** | Self-describing filenames that sort chronologically and identify type without opening. Date embedded for discard tracking. |
| **Supporting Evidence** | Explicitly stated in feature spec. Auto-rename script designed in Templater. |
| **Confidence** | High |
| **Implementation Impact** | T - Rough.md and T - Scrap.md templates contain Templater auto-rename JS |
| **May Need Re-confirmation** | No |

---

### D-036 — Daily Notes Named YYYY-MM-DD

| Field | Value |
|-------|-------|
| **Decision** | Daily notes always named `YYYY-MM-DD` — ISO date format, auto-set by template |
| **Category** | Naming Convention |
| **Reason** | Sorts perfectly chronologically. Universal format. Cannot conflict. |
| **Supporting Evidence** | Stated explicitly. Templater template uses `tp.date.now("YYYY-MM-DD")` for rename. |
| **Confidence** | High |
| **Implementation Impact** | T - Daily.md auto-renames to today's date |
| **May Need Re-confirmation** | No |

---

## 7. TEMPLATES AND AUTOMATION

---

### D-037 — Hybrid Templater + Python Approach (Permanent Architecture)

| Field | Value |
|-------|-------|
| **Decision** | Templater handles fast dumb fields (id, date, branch, auto-rename). Python backend handles intelligent fields (domain/lang auto-detection, summary, keywords, parent detection). This is the permanent architecture — not a temporary workaround. |
| **Category** | Template Architecture |
| **Reason** | Templater is faster than any Python script for deterministic field filling (milliseconds vs 200-500ms). Python handles what requires intelligence. They serve different purposes and do not compete. Even in Phase 5 both are retained. |
| **Supporting Evidence** | Explicitly confirmed: "Hybrid approach is not a compromise. It is the correct architecture." |
| **Confidence** | High |
| **Implementation Impact** | Templater always runs on note creation. Python enriches on save (via server call). |
| **May Need Re-confirmation** | No |

---

### D-038 — Folder-to-Template Mapping via Templater

| Field | Value |
|-------|-------|
| **Decision** | Every folder is mapped to a specific template in Templater settings. Creating a note in any folder automatically applies the correct template. |
| **Category** | Template Architecture |
| **Reason** | Eliminates manual template selection. Ensures correct YAML for each note type automatically. |
| **Supporting Evidence** | Explicitly configured. Folder template table provided. |
| **Confidence** | High |
| **Implementation Impact** | Installer writes .obsidian/plugins/templater-obsidian/data.json with folder mappings |
| **May Need Re-confirmation** | No — exact mappings confirmed in conversation |

**Confirmed mappings:**
```
00-Inbox/00-Rough/     → T - Rough.md
00-Inbox/01-Scrap/     → T - Scrap.md
03-Self/Journal/Daily/ → T - Daily.md
07-Wiki/               → T - Wiki.md
All other folders      → T - Note.md
```

---

### D-039 — Single-Pass Metadata Generation (Not 4 Separate Calls)

| Field | Value |
|-------|-------|
| **Decision** | One LLM call generates summary + keywords + tag suggestions simultaneously. Never 4 separate calls. |
| **Category** | AI Efficiency |
| **Reason** | 4 separate calls = 4x the token cost for identical information. Single-pass JSON output covers all metadata needs. |
| **Supporting Evidence** | Explicitly designed as "UPGRADE 1: Single Pass Metadata." Token cost analysis provided. |
| **Confidence** | High |
| **Implementation Impact** | yaml_fill.py makes exactly 1 LLM call per note. Returns structured JSON with all fields. |
| **May Need Re-confirmation** | No |

---

### D-040 — Templater Trigger on New File Creation: ON

| Field | Value |
|-------|-------|
| **Decision** | Templater setting "Trigger Templater on new file creation" must be enabled |
| **Category** | Template Configuration |
| **Reason** | Required for folder-to-template mapping to fire automatically on note creation |
| **Supporting Evidence** | Listed in Day 3 setup steps |
| **Confidence** | High |
| **Implementation Impact** | Installer writes this setting to Templater config |
| **May Need Re-confirmation** | No |

---

## 8. WIKI PIPELINE

---

### D-041 — Summary-First Two-Pass Wiki Compilation

| Field | Value |
|-------|-------|
| **Decision** | Wiki compilation uses two passes: (1) send summaries only → LLM selects relevant notes cheaply, (2) send full content of selected notes only |
| **Category** | Wiki Pipeline |
| **Reason** | Sending full content of all source notes is prohibitively expensive. Average 80% token reduction compared to single-pass full-content compilation. |
| **Supporting Evidence** | Explicitly designed as core optimization. Described in detail in wiki pipeline section. |
| **Confidence** | High |
| **Implementation Impact** | wiki_compiler.py implements two-pass logic |
| **May Need Re-confirmation** | No |

---

### D-042 — context Fields Used in Wiki Compilation

| Field | Value |
|-------|-------|
| **Decision** | CLAUDE.md instructs the wiki agent to read and incorporate context fields from source notes. Personal insights enhance wiki article quality. |
| **Category** | Wiki Pipeline |
| **Reason** | Context fields contain the author's personal insights. Ignoring them produces generic articles identical to what an LLM would write from scratch. Including them makes wiki articles uniquely valuable. |
| **Supporting Evidence** | Explicitly stated: "context field is the most important field not being used in compilation" and CLAUDE.md section confirms this. |
| **Confidence** | High |
| **Implementation Impact** | wiki_compiler.py passes context fields to LLM. CLAUDE.md instructions explicitly reference context. |
| **May Need Re-confirmation** | No |

---

### D-043 — Git Commit After Every Compilation

| Field | Value |
|-------|-------|
| **Decision** | Every wiki compile/update results in an automatic git commit with standard format |
| **Category** | Wiki Pipeline |
| **Reason** | Full history of every wiki article. Per-article rollback. Intellectual evolution visible. Optional public sharing. |
| **Supporting Evidence** | Explicitly confirmed. Commit format defined. |
| **Confidence** | High |
| **Implementation Impact** | wiki_compiler.py calls git_utils.py after compilation |

**Confirmed commit format:**
```
wiki-update: {lang} | {new} new | {updated} updated | {date}
```

---

### D-044 — Compilation Log Generated After Every Compile

| Field | Value |
|-------|-------|
| **Decision** | After every wiki compile or update, AI generates a natural language compilation log note in 06-Meta/CompilationLogs/ |
| **Category** | Wiki Pipeline |
| **Reason** | The vault observing itself. Not a diff list — natural language observation of what changed, patterns emerging, gaps visible, note quality behavior. |
| **Supporting Evidence** | Explicitly designed as "compilation note by AI." Example output provided. |
| **Confidence** | High |
| **Implementation Impact** | wiki_compiler.py triggers log generation after compile |
| **May Need Re-confirmation** | No |

---

### D-045 — Wiki Stale Detection: Three Triggers

| Field | Value |
|-------|-------|
| **Decision** | A wiki article becomes `status: stale` when: (1) any source note is modified after compilation, (2) a source note is archived, (3) a new connects_to is added to a source note |
| **Category** | Wiki Pipeline |
| **Reason** | Wiki must stay current with source knowledge. Stale articles should be visible and actionable. |
| **Supporting Evidence** | Explicitly stated in wiki status feature description |
| **Confidence** | High |
| **Implementation Impact** | vault_scan.py detects these conditions and updates wiki article status |
| **May Need Re-confirmation** | No |

---

## 9. COGNITIVE ALGORITHMS

---

### D-046 — Nightly Consolidation at 3am (or on Vault Close)

| Field | Value |
|-------|-------|
| **Decision** | Consolidation engine runs nightly at 3am OR when vault is closed. This is the system's "sleep" — it processes the day's learning without user action. |
| **Category** | Cognitive Engine |
| **Reason** | Human brain consolidates during sleep. System must do the same — change without user action. |
| **Supporting Evidence** | Explicitly designed as nightly process. Described as "sleep analog." |
| **Confidence** | High |
| **Implementation Impact** | consolidation.py runs as scheduled task. start.sh sets up cron/launchd/systemd job. |
| **May Need Re-confirmation** | No |

---

### D-047 — UltraThink Loop Never Auto-Executes Changes

| Field | Value |
|-------|-------|
| **Decision** | The UltraThink loop finds patterns and suggests actions but **NEVER auto-executes structural changes**. All suggestions require human approval. |
| **Category** | Cognitive Engine |
| **Reason** | UltraThink reshapes the big picture. Incorrect reshaping without human judgment could break carefully curated connections. |
| **Supporting Evidence** | Explicitly stated: "Suggestions only. Humans approve all structural changes." Stated twice for emphasis. |
| **Confidence** | High |
| **Implementation Impact** | ultrathink.py generates report only. Never modifies vault. Never calls any write operations. |
| **May Need Re-confirmation** | No |

---

### D-048 — Forgetting Curve: Notes Deprioritized, Never Deleted

| Field | Value |
|-------|-------|
| **Decision** | Forgetting curve reduces search ranking of unused notes. Notes are NEVER deleted by the forgetting curve system. Notes with very low strength are accessible in deep research mode. |
| **Category** | Cognitive Engine |
| **Reason** | "Forgetting is a feature not a bug." Human memory deprioritizes unused information but doesn't delete it. Same principle applies. |
| **Supporting Evidence** | Explicitly stated: "Not deleted. Just harder to access." Deep research exception confirmed. |
| **Confidence** | High |
| **Implementation Impact** | strength field affects search ranking. WHERE strength > 0.05 for default search. Deep research removes this filter. |
| **May Need Re-confirmation** | No |

---

### D-049 — Contradiction Detection Triggers on status → complete

| Field | Value |
|-------|-------|
| **Decision** | Contradiction detector runs automatically when a note's status changes to `complete` |
| **Category** | Cognitive Engine |
| **Reason** | Only check mature notes against each other. Running on drafts produces too many false positives from incomplete content. |
| **Supporting Evidence** | Explicitly stated as trigger condition |
| **Confidence** | High |
| **Implementation Impact** | Panel plugin or vault_scan.py triggers contradiction.py when status changes |
| **May Need Re-confirmation** | No |

---

## 10. INTERACTION MODEL

---

### D-050 — Three Surfaces, One Backend

| Field | Value |
|-------|-------|
| **Decision** | Three ways to interact with the system: (1) Obsidian Panel (TypeScript → HTTP), (2) CLI commands (Python Click), (3) AI Agent via SKILL.md. ALL THREE call the same Python functions. |
| **Category** | System Architecture |
| **Reason** | Single source of truth for all operations. No duplicate logic. Panel is UI wrapper, CLI is terminal wrapper, AI agent is config-driven wrapper. |
| **Supporting Evidence** | Explicitly designed and confirmed: "ALL THREE CALL THE SAME PYTHON FUNCTIONS." |
| **Confidence** | High |
| **Implementation Impact** | Python functions in scripts/ are the canonical implementation. Server routes call them. CLI calls them. |
| **May Need Re-confirmation** | No |

---

### D-051 — FastAPI Server at localhost:7823

| Field | Value |
|-------|-------|
| **Decision** | Python backend runs as FastAPI server at `localhost:7823`. Obsidian plugin communicates via HTTP fetch(). |
| **Category** | System Architecture |
| **Reason** | Clean separation between TypeScript UI and Python logic. Standard REST API. Language-agnostic interface. Any tool that can make HTTP requests can interact with the backend. |
| **Supporting Evidence** | Explicitly chosen. Port 7823 specified. |
| **Confidence** | High |
| **Implementation Impact** | server/main.py runs on startup. Panel plugin base URL hardcoded or from config. |
| **May Need Re-confirmation** | Port 7823 — may want to make this configurable |

---

### D-052 — SKILL.md as Universal AI Entry Point

| Field | Value |
|-------|-------|
| **Decision** | `05-System/Brain/SKILL.md` is the single entry point for any AI CLI to understand and use the vault. Point any AI at this file = full vault access. |
| **Category** | AI Integration |
| **Reason** | "The entire AI capability distributed as one file." Works with Claude Code, Cursor, any MCP-compatible client. No special integration per AI tool. |
| **Supporting Evidence** | Explicitly designed and confirmed. File structure defined. |
| **Confidence** | High |
| **Implementation Impact** | SKILL.md must be kept current. commands.json auto-injected into SKILL.md. |
| **May Need Re-confirmation** | No |

---

### D-053 — AI Agent CLI Configs in ~/.smriti/agents/cli/

| Field | Value |
|-------|-------|
| **Decision** | Per-AI-CLI configuration files live in `~/.smriti/agents/cli/` (claude-code.json, cursor.json, etc.) |
| **Category** | AI Integration |
| **Reason** | Each AI CLI may need slightly different configuration (path formats, available tools, behavior flags). Centralized in system folder. |
| **Supporting Evidence** | Explicitly designed. JSON structure defined. |
| **Confidence** | High |
| **Implementation Impact** | Installer creates base configs. User adds AI-specific configs. |
| **May Need Re-confirmation** | No |

---

## 11. STORAGE AND DATABASE

---

### D-054 — Three Separate SQLite Databases

| Field | Value |
|-------|-------|
| **Decision** | Three separate SQLite files: `vault.db` (metadata + relationships), `embeddings.db` (vectors via sqlite-vec), `wiki-log.db` (compilation history) |
| **Category** | Storage Architecture |
| **Reason** | Separation of concerns. embeddings.db can be regenerated without losing metadata. wiki-log.db is append-only audit log. |
| **Supporting Evidence** | Explicitly defined in storage architecture |
| **Confidence** | High |
| **Implementation Impact** | db/schema/ contains separate SQL files for each |
| **May Need Re-confirmation** | Whether wiki-log.db stays separate or merges into vault.db (mentioned as open question) |

---

### D-055 — Relationships Table in vault.db (Not Separate Graph DB)

| Field | Value |
|-------|-------|
| **Decision** | Relationship graph stored in vault.db as a `relationships` table. No separate graph database. |
| **Category** | Storage Architecture |
| **Reason** | SQLite handles relationship queries efficiently at personal vault scale (50k notes max). No additional service to run. Single-file simplicity. |
| **Supporting Evidence** | Explicitly designed. Schema defined with from_id, to_id, rel_type, strength, human_defined, created. |
| **Confidence** | High |
| **Implementation Impact** | sqlite-vec extension covers vector search. relationships table covers graph queries. |
| **May Need Re-confirmation** | No |

---

### D-056 — sqlite-vec for Vector Search (Not ChromaDB or Qdrant)

| Field | Value |
|-------|-------|
| **Decision** | `sqlite-vec` extension for vector similarity search — keeps vectors in same SQLite ecosystem |
| **Category** | Storage Architecture |
| **Reason** | No separate service. Single file (embeddings.db). Works offline. Free. Standard SQLite tooling applies. ChromaDB/Qdrant mentioned as fallback only if sqlite-vec insufficient at extreme scale. |
| **Supporting Evidence** | Explicitly chosen. ChromaDB mentioned as "optional alternative at scale." |
| **Confidence** | High |
| **Implementation Impact** | embedder.py uses sqlite-vec API. No separate vector DB service required. |
| **May Need Re-confirmation** | No |

---

## 12. TECH STACK

---

### D-057 — Core Tech Stack (Confirmed)

| Field | Value |
|-------|-------|
| **Decision** | The following technologies are confirmed for use |
| **Category** | Tech Stack |
| **Confidence** | High |

| Technology | Role | Confirmed |
|-----------|------|-----------|
| Obsidian | Primary UI | Yes |
| Markdown + YAML | Storage format | Yes |
| Git | Wiki version control | Yes |
| Python 3.11+ | All backend logic | Yes |
| FastAPI + Uvicorn | HTTP server | Yes |
| Python Click | CLI framework | Yes |
| SQLite 3 | Metadata database | Yes |
| sqlite-vec | Vector search | Yes |
| Ollama | Local LLM runner | Yes |
| Qwen2.5 7B | Cognitive layer base model | Yes |
| nomic-embed-text | Local embedding model (768 dim) | Yes |
| LLaVA (via Ollama) | Vision for asset description | Yes |
| Whisper.cpp | Voice transcription | Yes |
| Anthropic API | External AI fallback | Yes |
| SearXNG (Docker) | Local web search | Yes |
| TypeScript/Node.js | Obsidian plugin | Yes |
| python-frontmatter | YAML parsing | Yes |
| Templater plugin | Template automation | Yes |
| Dataview plugin | YAML queries in Obsidian | Yes |
| Text Generator plugin | AI generation in Obsidian | Yes |

---

### D-058 — Obsidian Plugin in TypeScript

| Field | Value |
|-------|-------|
| **Decision** | Obsidian panel plugin written in TypeScript using the Obsidian Plugin API |
| **Category** | Tech Stack |
| **Reason** | Obsidian's official plugin API is TypeScript/JavaScript. No alternative. |
| **Confidence** | High |
| **Implementation Impact** | Node.js required for development. Plugin compiled and placed in .obsidian/plugins/ |
| **May Need Re-confirmation** | No |

---

## 13. AI AND LLM STRATEGY

---

### D-059 — RAG-Augmented Cognitive Layer First (No Fine-Tuning on Day 1)

| Field | Value |
|-------|-------|
| **Decision** | Start with RAG-augmented Qwen2.5 7B (no fine-tuning). Fine-tuning begins after 2000+ interaction pairs collected (approximately month 6). |
| **Category** | AI Strategy |
| **Reason** | Fine-tuning requires data. Data requires time. Cannot shortcut the cold start. RAG-augmented with corrections.json and vocabulary.json provides immediate personalization. |
| **Supporting Evidence** | Explicitly stated in cognitive layer section. Training timeline confirmed. |
| **Confidence** | High |
| **Implementation Impact** | models/cognitive/base/ contains RAG config. models/cognitive/fine-tuned/ empty until month 6. |
| **May Need Re-confirmation** | No |

---

### D-060 — AI Learning Loop via Correction Capture

| Field | Value |
|-------|-------|
| **Decision** | Every human correction to AI output is captured in corrections.json. AI reads corrections.json before every operation. Two-speed learning: immediate (context files) + quarterly (fine-tune). |
| **Category** | AI Strategy |
| **Reason** | AI makes same mistakes without feedback. Correction capture enables continuous improvement without waiting for full fine-tune. |
| **Supporting Evidence** | Explicitly designed as "AI Learning Loop." File structure confirmed. |
| **Confidence** | High |
| **Implementation Impact** | All AI operations begin with corrections.json read. Pattern detection runs on corrections monthly. |
| **May Need Re-confirmation** | No |

---

### D-061 — Prompt Caching for All Repeated Calls

| Field | Value |
|-------|-------|
| **Decision** | Anthropic prompt caching enabled on all API calls. System prompts and agent instructions cached. Estimated 60-80% token savings on repeated operations. |
| **Category** | AI Efficiency |
| **Reason** | Same system prompt sent on every call without caching = massive waste. Anthropic supports cache_control. |
| **Supporting Evidence** | Explicitly listed as optimization. "One line change per agent." |
| **Confidence** | High |
| **Implementation Impact** | llm_client.py adds cache_control to all API requests |
| **May Need Re-confirmation** | No |

---

## 14. BENCHMARKING

---

### D-062 — Four-Dimension Benchmarking System

| Field | Value |
|-------|-------|
| **Decision** | System quality measured across 4 dimensions: Quality, Performance, Efficiency, Improvement |
| **Category** | Benchmarking |
| **Supporting Evidence** | Explicitly designed. Confirmed as the evaluation framework. |
| **Confidence** | High |

**Confirmed targets:**
```
Quality:     Retrieval P@1 > 0.85, Answer quality avg > 7.5/10
Performance: search_hybrid p50 < 800ms, p99 < 3s
Efficiency:  Monthly cost < $3, local operations > 70%
Improvement: North Star — answer_better_than_previous improved% growing each month
```

---

### D-063 — North Star Metric: answer_better_than_previous

| Field | Value |
|-------|-------|
| **Decision** | The single most important metric is whether repeated queries produce better answers over time (improved / same / worse) |
| **Category** | Benchmarking |
| **Reason** | All other metrics exist to explain this one. A system getting better over time shows increasing improved% monthly. |
| **Supporting Evidence** | Explicitly stated as "north star metric." |
| **Confidence** | High |
| **Implementation Impact** | query_history table tracks scores. Weekly scorecard calculates improved%. |
| **May Need Re-confirmation** | No |

---

### D-064 — Weekly Scorecard in 06-Meta/Benchmarks/

| Field | Value |
|-------|-------|
| **Decision** | Weekly benchmark results stored as JSON in 06-Meta/Benchmarks/weekly-scorecard.json |
| **Category** | Benchmarking |
| **Reason** | Queryable. Human-readable. In vault for historical comparison. Dataview can display trends. |
| **Supporting Evidence** | Explicitly confirmed with full JSON structure |
| **Confidence** | High |
| **Implementation Impact** | benchmark_runner.py generates and writes weekly scorecard |
| **May Need Re-confirmation** | No |

---

## 15. OPEN SOURCE AND DISTRIBUTION

---

### D-065 — Fully Open Source

| Field | Value |
|-------|-------|
| **Decision** | All Smriti code is open source. Core always free. Personal data never shared. |
| **Category** | Distribution |
| **Reason** | Trust requires transparency for a system handling personal psychological data. Personalization only works locally. Open source aligns with technical requirements. |
| **Supporting Evidence** | Explicitly confirmed in open source strategy section |
| **Confidence** | High |
| **Implementation Impact** | GitHub repo public from start. MIT or Apache 2.0 license. |
| **May Need Re-confirmation** | Specific license choice |

---

### D-066 — Single-Command Installer (~95% Automated)

| Field | Value |
|-------|-------|
| **Decision** | One command installs the entire system. 3 manual steps remain (Obsidian plugins install, API key, optional system login config). |
| **Category** | Distribution |
| **Reason** | User-friendliness for adoption. Reduce setup friction to minimum. |
| **Supporting Evidence** | Explicitly designed. Install commands defined for Mac/Linux/Windows/Universal. |
| **Confidence** | High |
| **Implementation Impact** | install.sh, install.ps1, init.py must be written as part of distribution |
| **May Need Re-confirmation** | No |

---

## 16. HUMAN VS AUTOMATED RESPONSIBILITIES

---

### D-067 — Permanent Division of Labor

| Field | Value |
|-------|-------|
| **Decision** | Human and system have permanent, non-swappable responsibilities |
| **Category** | Core Philosophy |
| **Confidence** | High |

**Human fills forever (cannot be automated):**
```
topic          — requires subject matter judgment
context        — raw internal monologue, never AI
connects_to    — non-obvious cross-domain insight
difficulty     — requires expertise calibration
priority       — requires personal judgment
```

**System fills automatically:**
```
id             — Templater (deterministic)
title          — Templater (from filename)
date/time/day  — Templater (from system clock)
branch         — Templater (from folder path)
template_version — Templater (hardcoded)
author         — Templater (hardcoded "dx")
strength       — Python (forgetting curve)
access_count   — Python (on each access)
last_accessed  — Python (on each access)
review_due     — Python (calculated from strength)
compiled_*     — Python (on wiki compilation)
has_contradiction/contradicts — Python (contradiction detector)
schema_cluster — Python (on first compilation)
```

**AI generates, human approves:**
```
summary        — AI generates, human reviews
keywords       — AI extracts, human appends future-query terms
tags           — AI suggests (1-2 from lang), human verifies
domain/lang    — Python auto from folder map, human can override
parent         — Python from idx- scan, human can override
```

---

---

## SOURCE BASIS

### Confirmed
All 67 decisions above are confirmed with supporting evidence from the conversation. Each has a specific statement, design choice, or explicit user confirmation backing it.

### Inferred
- Fine-tuning will use LoRA specifically (mentioned as efficient/reversible but not the only method explicitly confirmed)
- Weekly scorecard Dataview query format (implied from design but not explicitly written out)
- Port 7823 will be configurable (mentioned as may need confirmation but not confirmed)

### Suggested
- MIT or Apache 2.0 license (not discussed in conversation)
- Making port 7823 configurable via config.json

### Needs Confirmation
- Whether wiki-log.db stays separate or merges into vault.db (mentioned as open question in extraction)
- Specific license for open source release
- Whether port 7823 is configurable or hardcoded
- Whether fine-tune method is specifically LoRA or left open
- Whether dx42-search code lives in 04-Output/CodeProjects/ or a separate repository outside the vault

---

## RECOMMENDED NEXT FILE
`02_CURRENT_REQUIREMENTS.md`
