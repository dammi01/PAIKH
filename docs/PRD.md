# PAIKH — Product Requirements Document (MVP)

| Field | Value |
|---|---|
| Project | Personal AI Knowledge Hub (PAIKH) |
| Document | PRD |
| Version | 0.1 |
| Status | **Draft for Review** |
| Date | 2026-12-08 |
| Authoritative sources | Reference Architecture v1.0 (RA); Logical Data Model v0.3, read together with approved errata E-1 and E-2; DuckDB Physical Data Model v0.1 (PDM) |
| Related | [VISION.md](VISION.md), [ARCHITECTURE.md](ARCHITECTURE.md), [DUCKDB_SCHEMA_VALIDATION.md](DUCKDB_SCHEMA_VALIDATION.md) |

> **Scope of this document:** observable product requirements, MVP scope, and acceptance criteria.
> It does not define the internal design (see `ARCHITECTURE.md`). It also does not replace the data contracts that are still to be written (ingestion, publication, data dictionary).
> Requirement IDs are introduced by this draft for traceability. Every requirement cites its authoritative source.

**Requirement keywords:** **MUST** = mandatory for MVP acceptance; **SHOULD** = expected unless a reviewed reason exists; **MAY** = optional.

---

## 1. Problem statement

The owner's AI conversation history is locked in vendor exports. Today it cannot be queried, deduplicated, or audited, and no piece of knowledge drawn from it can be traced back to evidence. The MVP must show a safe, repeatable path from one ChatGPT export to a human-approved Obsidian note that keeps full provenance (RA §8.1).

## 2. Users and roles

| Role | Description | Source |
|---|---|---|
| Owner (human) | Supplies exports, runs the CLI, reviews and approves candidates and tags, resolves conflicts. | RA §3.2, §5.6 |
| AI assistant | MAY help prepare candidate knowledge and propose tags. MUST NOT rewrite canonical knowledge or publish on its own. | RA §3.2; LDM §4.10 |
| System | Runs ingestion, normalization, identity resolution, publication, and edit detection. Records `system` provenance events. | LDM §4.9 |

## 3. MVP scope

### 3.1 In scope (RA §8.2)

1. Project skeleton and explicit configuration.
2. A ChatGPT export adapter for the export format actually selected *(blocked on open question OQ-1)*.
3. An immutable raw archive and a SHA-256 manifest.
4. The canonical source / conversation / message model.
5. Deterministic normalization and identity resolution.
6. Idempotent reprocessing and change detection.
7. A DuckDB schema aligned with the approved PDM v0.1.
8. An import-run log and a reconciliation report.
9. Automated tests that use synthetic or sanitized fixtures.
10. A small candidate-knowledge representation and a manual review mechanism.
11. A minimal Obsidian publication proof for one approved candidate.
12. Reproducible local run instructions and documentation.

### 3.2 Out of scope (RA §8.3; LDM §11; PDM §7)

- Raspberry Pi setup, Hermes, Telegram, Arduino.
- Installing or benchmarking a local LLM.
- An autonomous self-editing wiki, and automatic publication of extracted personal facts.
- Ingestion from more than one platform (Claude, Gemini, and others are later work).
- An MCP server and broad agent integrations, including multi-agent orchestration.
- Nightly schedules or complex orchestration (Kestra, cron).
- Cloud warehouse, GCP, BigQuery, Terraform, or public APIs.
- Parquet as a mandatory second persistence layer.
- Custom backlinks tables or graph engines, automatic wikilink generation, hierarchical tags, and automatic tag creation or merging.
- Fully automated bidirectional synchronization with Obsidian.
- An AI query or retrieval interface (marked "Later" in RA §4.2).

## 4. Functional requirements

### 4.1 Source preservation (Original History Layer)

| ID | Requirement | Source |
|---|---|---|
| FR-01 | The system MUST preserve each original export exactly as received and MUST NOT modify it in place. | RA §5.1, §8.4-1 |
| FR-02 | The system MUST compute and record a SHA-256 hash (lowercase hex, 64 characters) of each original artifact when it is ingested, and that hash MUST be verifiable later. | RA §5.1, §8.4-2; PDM §3 |
| FR-03 | The system MUST record the source platform, filename, format, storage reference, export time (when known), and registration time for each source. | LDM §4.1; PDM §4.1 |
| FR-04 | Re-ingesting the same artifact MUST NOT create a duplicate Source record when artifact identity can be established. | LDM §4.1, §6-1 |
| FR-05 | Moving a preserved source file MUST NOT break its identity or provenance. | RA §5.1 |
| FR-06 | Reprocessing MUST read from the preserved original, not from earlier normalized output. | RA §5.1 |

### 4.2 Import runs and reconciliation

| ID | Requirement | Source |
|---|---|---|
| FR-10 | Every ingestion run MUST create a new Import_Run record with adapter name and version, status (`pending`, `running`, `succeeded`, `partially_succeeded`, `failed`), and timestamps. | LDM §4.2; PDM §4.2 |
| FR-11 | Earlier import runs MUST remain available as history. Reprocessing MUST NOT erase them. | LDM §4.2 |
| FR-12 | Each run MUST produce a reconciliation report of records read, created, updated, skipped, errors, and warnings. The counts MUST reconcile against the input scope the adapter explicitly supports. | RA §3.3, §8.4-5; PDM §4.2 |
| FR-13 | Unsupported content MUST be reported, with its original payload kept and a warning or classification recorded. It MUST NOT be silently discarded. | RA §5.2, §8.4-6 |
| FR-14 | Logs SHOULD contain identifiers, counts, hashes, and error metadata, and SHOULD NOT contain full message bodies by default. | RA §7-7 |

### 4.3 Normalization, identity, and change detection

| ID | Requirement | Source |
|---|---|---|
| FR-20 | Supported ChatGPT structures MUST be normalized into canonical Conversation and Message records, ordered by a linear `sequence_number`. | RA §5.2; PDM §4.5 |
| FR-21 | Conversation identity MUST follow approved decision **P1**: prefer `(platform, external_id)`; otherwise use a deterministic fallback on stable attributes, never title or content hash alone. | LDM §4.3; RA §5.3 |
| FR-22 | Message identity MUST follow **P1**: prefer the provider message ID within its conversation; otherwise use a deterministic fallback; never `normalized_content_hash` alone. | LDM §4.5 |
| FR-23 | When an identity match is ambiguous, the system MUST flag it for review and MUST NOT merge automatically. | LDM §4.3, §6-7 |
| FR-24 | Every observed conversation and message occurrence MUST be recorded per run, following **P2**. Message occurrences are keyed by a deterministic `source_locator` that is unique within the run. | LDM §4.4, §4.6 |
| FR-25 | Identical messages at different source positions MUST remain distinct observations. | RA §5.3; LDM §4.6 |
| FR-26 | When a message is seen again with a changed representation, the system MUST keep the new occurrence and its hashes and MUST signal the difference, following **P5**. It MUST NOT silently overwrite the canonical Message. | RA §5.4; LDM §4.6 |
| FR-27 | Reprocessing the same source MUST be idempotent: no duplicate logical records or occurrences beyond the defined idempotency rules. | RA §8.4-3; LDM §6 |
| FR-28 | A record's absence from a later full export MUST NOT be treated as deletion. | RA §5.3; LDM §6-8 |
| FR-29 | An unknown original timestamp MUST remain NULL and MUST NOT be replaced with the ingestion time. | LDM §7; PDM §3 |
| FR-30 | Every normalized message MUST be traceable to its source and to the exact occurrence where it was observed. | RA §8.4-7 |
| FR-31 | A clean rebuild from the raw inputs MUST produce equivalent normalized results. | RA §8.4-8 |

### 4.4 Knowledge candidates, review, and tags

| ID | Requirement | Source |
|---|---|---|
| FR-40 | The system MUST represent knowledge items with a stable `knowledge_id`, title, content, type, lifecycle status, and authorship type. The canonical authorship values MUST be `human`, `ai`, and `human_ai`, as defined by approved erratum E-1. The legacy value `ai_modified` has no direct mapping and MUST NOT be automatically mapped to `human_ai` or another authorship value. | LDM §4.7, read together with approved erratum E-1; PDM §4.7 |
| FR-41 | Lifecycle statuses MUST be limited to `candidate`, `needs_review`, `approved`, `published`, `rejected`, `deferred`, `superseded`, and `conflicted`. Approval and publication MUST be separate transitions. | RA §5.6; LDM §8 |
| FR-42 | A human MUST be able to inspect a candidate and approve, reject, amend, or defer it before it enters canonical vault content. | RA §4.2, §8.4-11 |
| FR-43 | Source-derived knowledge MUST link to evidence at the exact `Import_Run_Message` occurrence, not just a canonical message. | RA §5.5; LDM §4.8 |
| FR-44 | Lifecycle and review actions MUST be recorded as append-only provenance events with an actor type (`human`, `ai`, or `system`). | LDM §4.9; PDM §4.9 |
| FR-45 | AI-proposed tags MUST start as `proposed`. Only a human can activate a tag. Only `active` tags may be used for new assignments and for publication, following **P3**. | LDM §4.10–4.11 |
| FR-46 | AI extraction MUST NOT turn a statement into an authoritative personal fact. Conflicts and uncertainty MUST stay visible until a human resolves them. | RA §5.5 |
| FR-47 | The candidate review mechanism SHOULD be minimal and manual. Automated extraction is "limited/manual first". | RA §4.2 |

### 4.5 Obsidian publication (minimal proof)

| ID | Requirement | Source |
|---|---|---|
| FR-50 | The system MUST publish at least one approved candidate as a Markdown note in a dedicated Obsidian vault. | RA §6.1, §8.2 |
| FR-51 | Only `approved` items MAY be published. | RA §5.6, §6.3 |
| FR-52 | Published notes MUST carry the minimum frontmatter `knowledge_id`, `title`, `tags`, and `status`. | LDM §9.1 |
| FR-53 | The system MUST record `obsidian_path`, `published_at`, and `last_published_hash` for each successful publication. | PDM §4.7 |
| FR-54 | Generated content MUST be labeled and linked to its evidence. Publication runs MUST be auditable and repeatable. | RA §6.3 |
| FR-55 | Before changing an existing note, the system MUST produce a preview or diff. | RA §6.3 |
| FR-56 | If a note's current hash differs from `last_published_hash`, the system MUST follow **P4**: keep the current file, record `external_edit_detected`, preserve an immutable conflict snapshot outside the vault, record the snapshot hash and storage reference in provenance, mark reconciliation/`conflicted` as appropriate, and reconcile only after explicit human approval. | RA §6.4; LDM §9.3 |
| FR-57 | Removing a note from Obsidian MUST NOT delete the Knowledge_Item. | LDM §4.7 |

## 5. Non-functional requirements

| ID | Requirement | Source |
|---|---|---|
| NFR-01 | **Local-first:** raw exports stay local by default. Any remote model call MUST be opt-in, with its payload scope documented. | RA §7-1, §7-8 |
| NFR-02 | **Git hygiene:** raw exports, private Markdown, databases, and credentials MUST NOT be committed. Only sanitized examples are allowed. | RA §4.3, §7-2, §7-9, §8.4-10 |
| NFR-03 | **Least privilege:** private data lives in dedicated directories with restrictive permissions. Agents do not get unrestricted home-directory access. Read access and write/publish access are separate. | RA §3.3, §7-3..5 |
| NFR-04 | **Explicit approval** is required for sensitive facts, secrets, protected folders, and destructive changes. Destructive retention or deletion MUST be explicit and opt-in. | RA §3.3, §7-6 |
| NFR-05 | **Reproducibility:** deterministic dependencies and reproducible local CLI commands. | RA §3.3, §4.3 |
| NFR-06 | **Configuration:** explicit configuration, with environment-specific values (paths) kept outside the code. | RA §3.3 |
| NFR-07 | **Testability:** every claimed pipeline stage has automated tests on synthetic or sanitized fixtures. No test needs a private production export. | RA §3.3, §8.4-9 |
| NFR-08 | **Documentation accuracy:** documentation MUST NOT claim behavior that is not implemented. | RA §3.3 |
| NFR-09 | **Execution model:** manual/local CLI first. Scheduling and orchestration need later justification. | RA §4.3 |
| NFR-10 | **Backup/restore:** raw sources and curated knowledge are backed up independently and restore is tested. *Policy details are open (OQ-4).* | RA §7-10 |

## 6. Acceptance criteria

The MVP is accepted only when **all** of the following are shown with automated tests or recorded evidence (RA §8.4):

| AC | Criterion | Verifies |
|---|---|---|
| AC-01 | The original export stays byte-for-byte unchanged after ingestion and reprocessing. The pre- and post-run hashes match. | FR-01 |
| AC-02 | The source hash is recorded, and re-hashing the preserved file reproduces it. | FR-02 |
| AC-03 | Reprocessing the same source creates no duplicate Source, Conversation, Message, or occurrence records beyond the defined idempotency rules. A new Import_Run is created. | FR-04, FR-10, FR-27 |
| AC-04 | A fixture with a changed message representation produces a new occurrence with different hashes. The canonical Message is not silently overwritten, and earlier occurrences remain. | FR-26 |
| AC-05 | The reconciliation report's counts reconcile against the adapter's supported input scope. | FR-12 |
| AC-06 | A fixture containing unsupported content produces a reported warning or classification, and the original payload is kept. | FR-13 |
| AC-07 | For every normalized message, a query can traverse message → occurrence → import run → source. | FR-30 |
| AC-08 | Rebuilding from the raw inputs into an empty database produces equivalent normalized results. | FR-31 |
| AC-09 | The test suite passes with only synthetic or sanitized fixtures. | NFR-07 |
| AC-10 | The repository contains no private source data, databases, or credentials (`.gitignore` plus review). | NFR-02 |
| AC-11 | A human can inspect a candidate and approve it before publication. An unapproved candidate cannot be published. | FR-42, FR-51 |
| AC-12 | A manually edited published note is detected. The `external_edit_detected` event is recorded, including the conflict snapshot hash and storage reference. The snapshot is preserved outside the vault, the current edit is kept, nothing is overwritten, and reconciliation occurs only after explicit human approval. | FR-56 |
| AC-13 | Raw sources and curated knowledge are backed up independently. A restore test demonstrates that both can be recovered from their respective backups. | NFR-10 |
| AC-14 | Sensitive facts and protected content cannot enter published vault content without explicit human approval. | NFR-04 |

The exact fixtures, counting rules, and "equivalence" definition for AC-03, AC-05, and AC-08 belong in `DATA_CONTRACTS.md` and `TEST_STRATEGY.md`, which are not yet written.

## 7. Dependencies

| Dependency | Blocks | Source |
|---|---|---|
| A real ChatGPT export format/version and a representative sanitized sample | The provider-specific adapter (FR-20 onward against real data). Scaffolding and synthetic fixtures can start earlier. | RA §10-1 |
| Repository and private-data path decisions | Configuration (NFR-06) and archive/database location | RA §10-2 |
| Obsidian information architecture | Folder layout for FR-50 | RA §10-3 |
| Data contracts (ingestion, publication, data dictionary) | Exact identity fallback, counters, and publication consistency rules | LDM §14; PDM §6 |

## 8. Assumptions

Assumptions are **not** approved decisions and **not** requirements. No FR, NFR, or AC in this document depends on them. Each must be confirmed or rejected before contracts or implementation rely on it.

- **A-P1:** PAIKH is a single-user system (same as VISION A-V1). This is separate from the baseline text in PDM v0.1 §4.3, which itself states an MVP assumption of one account per platform; that statement is cited here, not introduced.
- **A-P2:** The "manual review mechanism" can be a CLI or file-based workflow. No UI is required. RA does not specify one.

## 9. Open questions

The architecture-level open questions are tracked in `ARCHITECTURE.md` §11. These are PRD-specific:

- **OQ-P1:** Which vocabulary for `knowledge_type`, `evidence_type`, and `event_type` is required at MVP? (PDM §6 defers this to the contracts.)
- **OQ-P2:** What are the exact semantics of "amend" in the review actions (RA §4.2)? It is not one of the lifecycle statuses.
- **OQ-P3:** What is the format of the reconciliation report (console, file, or DuckDB query)? It is not specified.

---

*Draft for Review v0.1. Not approved.*
