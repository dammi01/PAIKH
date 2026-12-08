# PAIKH — Architecture

| Field | Value |
|---|---|
| Project | Personal AI Knowledge Hub (PAIKH) |
| Document | ARCHITECTURE |
| Version | 0.1 |
| Status | **Draft for Review** |
| Date | 2026-12-08 |
| Authoritative sources | Reference Architecture v1.0 (RA, approved 2026-12-07); Logical Data Model v0.3 (LDM, approved 2026-12-06); DuckDB Physical Data Model v0.1 (PDM, approved 2026-12-06) |
| Validation evidence | [DUCKDB_SCHEMA_VALIDATION.md](DUCKDB_SCHEMA_VALIDATION.md) (historical evidence, not a specification) |
| Related | [VISION.md](VISION.md), [PRD.md](PRD.md) |

> **Scope of this document:** components, responsibilities, data flows, boundaries, and approved decisions.
> It **summarizes** the approved architecture and models. It does not change them. The authoritative DDL lives in PDM v0.1 and is not reproduced here.
> Every statement is labeled **[Approved]**, **[Assumption]**, or **[Open]** where the difference matters.
> **[Assumption]** items are not approved decisions and are not implementation requirements (see §10).

---

## 1. Architectural style

PAIKH is a **local-first, privacy-first, vendor-independent** system run manually from a local CLI. It is organized as three data layers linked by identifiers, hashes, provenance, and evidence references **[Approved — RA §2, §4.3]**.

| Layer | Responsibility | Authority | Technology |
|---|---|---|---|
| Original History | Preserve original exports and associated material, unchanged | Authoritative evidence of what was exported | Immutable files and a SHA-256 manifest |
| Structured Data | Normalize, identify, reconcile, query, and audit | Operational structured representation | DuckDB (canonical for MVP); Parquet optional and derived |
| Curated Knowledge | Present reviewed, approved knowledge | Human-facing curated knowledge | Dedicated Obsidian vault (Markdown) |

## 2. Context and data flow

```text
 Owner-provided ChatGPT export
            │
            ▼
 ┌──────────────────────┐   original bytes + SHA-256     ┌─────────────────────────┐
 │ Source adapter       │ ─────────────────────────────▶ │ Original archive         │
 │ (ChatGPT, MVP)       │                                │ (immutable, external)    │
 └──────────┬───────────┘                                └─────────────────────────┘
            │ parsed structures + source_locator
            ▼
 ┌──────────────────────┐
 │ Normalization &      │  P1 identity, P2 occurrences, P5 change detection
 │ identity resolution  │
 └──────────┬───────────┘
            ▼
 ┌──────────────────────────────────────────────────────────┐
 │ DuckDB operational database (PDM v0.1, 11 tables)         │
 │ source · import_run · conversation · import_run_conv.     │
 │ message · import_run_message · knowledge_item ·           │
 │ evidence_link · provenance_event · tag · knowledge_tag    │
 └──────────┬───────────────────────────────────────────────┘
            ▼
 ┌──────────────────────┐   human approve / reject / defer
 │ Candidate generation │ ◀───────────────────────────────── Owner
 │ & human review       │   (P3 tag activation)
 └──────────┬───────────┘
            │ approved items only
            ▼
 ┌──────────────────────┐   hash compare (P4)            ┌─────────────────────────┐
 │ Obsidian publisher   │ ─────────────────────────────▶ │ Conflict snapshots       │
 │ (minimal proof)      │                                │ (immutable, external)    │
 └──────────┬───────────┘                                └─────────────────────────┘
            ▼
     Dedicated Obsidian vault  ──▶  Human & AI retrieval (Later)
     (snapshots are stored outside the vault)
```

Lifecycle **[Approved — RA §5]**: `Extract → Preserve → Normalize → Identify → Deduplicate → Validate → Store → Review → Publish`. Enrichment and summarization are optional derived processing, not ingestion stages.

## 3. Components and responsibilities

| Component | Responsibility | MVP | Source |
|---|---|---|---|
| Source adapter | Read a provider export, identify its format, emit structures with deterministic `source_locator`s | Yes: ChatGPT only | RA §4.2; PDM §4.6 |
| Original archive | Keep the original bytes, compute SHA-256, record the storage reference and metadata. Raw payloads and conflict snapshots are external files; DuckDB stores references and hashes. | Yes | RA §5.1; PDM §2 |
| Normalization | Convert supported structures to the canonical model. Report unsupported content and keep it. | Yes | RA §5.2 |
| Identity & deduplication | Apply P1/P2/P5. Flag ambiguous matches. Enforce idempotency. | Yes | RA §5.3–5.4 |
| Structured storage | Persist and query normalized records and operational metadata | Yes: DuckDB | RA §4.3; PDM |
| Parquet representation | Portable analytical datasets, reproducible from authoritative inputs | Optional; not in the first slice | RA §4.3 |
| Knowledge extraction | Propose facts, decisions, project updates, and summaries as candidates | Limited/manual first | RA §4.2 |
| Human review | Approve, reject, amend, or defer candidates. Activate tags. | Yes | RA §4.2; LDM §4.10 |
| Obsidian publisher | Publish approved items, record the baseline hash, detect external edits, keep conflict snapshots | Minimal proof | RA §6; LDM §9 |
| AI query interface | Source-backed retrieval | Later | RA §4.2 |
| Scheduling/orchestration | Unattended recurring runs | Later | RA §4.2 |

**Technology responsibilities [Approved — RA §4.3]:**
- **Python** handles adapters, normalization, validation, identity resolution, orchestration, and controlled publication.
- **DuckDB** is the operational database.
- **Parquet** is optional and derived only.
- **Obsidian** holds curated knowledge only.
- **Git** holds code and public-safe documentation only.
- **Execution** is a manual local CLI.

## 4. Data model summary

**[Approved — LDM v0.3, PDM v0.1.]** This is a summary only. The DDL in PDM v0.1 is authoritative and **is not modified by this document**.

| Table | Role | Key / uniqueness |
|---|---|---|
| `source` | Original artifact | PK `source_id`; `file_hash` deliberately not unique |
| `import_run` | One ingestion run | PK `import_run_id`; FK source; status and timestamp CHECKs |
| `conversation` | Canonical conversation | PK; UNIQUE `(platform, external_id)` |
| `import_run_conversation` | Conversation occurrence per run (P2) | PK `(import_run_id, conversation_id)`; UNIQUE `(import_run_id, source_locator)` |
| `message` | Selected canonical message | PK; UNIQUE `(conversation_id, external_id)`, `(conversation_id, sequence_number)`; role CHECK (see IC-3) |
| `import_run_message` | Message occurrence (P2/P5) | PK; UNIQUE `(import_run_id, source_locator)`; raw and observed hashes |
| `knowledge_item` | Reviewable/publishable knowledge | PK; status (8 values) and authorship CHECKs; `last_published_hash` |
| `evidence_link` | Knowledge → exact occurrence | FK `import_run_message_id` |
| `provenance_event` | Append-only history (application policy) | Nullable `knowledge_id` (see IC-4); actor CHECK; `details` JSON |
| `tag` | Flat vocabulary (P3) | UNIQUE `tag_name`; status CHECK |
| `knowledge_tag` | Assignment | PK `(knowledge_id, tag_id)` |

**Provenance chain:** `evidence_link → import_run_message → import_run → source`.

**Physical conventions [Approved — PDM §3]:**
- Native `UUID`, serialized as canonical strings outside DuckDB.
- `TIMESTAMPTZ`, with unknown source times stored as NULL.
- `JSON` only for genuinely variable metadata.
- SHA-256 as lowercase 64-character hex.
- Status vocabularies enforced by CHECK.
- No secondary indexes until query patterns justify them.

**Application responsibilities not enforced by the DDL [Approved — PDM §6]:**
- Deterministic fallback identity.
- No automatic merge on ambiguous matches.
- Deterministic serialization before hashing.
- Stable `source_locator` generation.
- Counter semantics.
- `updated_at` maintenance.
- Publication lifecycle rules.
- P4 edit detection and snapshotting.
- Append-only provenance.
- Tag normalization and the status check before assignment.
- Open vocabularies (`knowledge_type`, `message_type`, `evidence_type`, `event_type`).

These are deferred to the data contracts. They are not gaps to fill in implicitly.

## 5. Identity, occurrence, and change handling

- **P1 — Identity [Approved]:** stable provider IDs come first (`(platform, external_id)` for conversations; provider message ID within a conversation for messages). The fallback is deterministic and uses stable attributes, never title or content hash alone. Ambiguous matches are flagged for review and never merged automatically.
- **P2 — Occurrences [Approved]:** at most one conversation occurrence per run. Message occurrences are keyed by `(import_run_id, source_locator)`. Repeated identical content at different positions stays distinct.
- **P5 — Changed representations [Approved]:** each occurrence keeps `raw_payload_hash` and `observed_normalized_hash`. A difference is signalled, and the canonical `message` is not silently overwritten.
- **Ordering [Approved — RA §5.2]:** a linear `sequence_number`. Branches and alternative paths stay in the raw payload and metadata. No `parent_message_id` in the MVP.
- **Deletion [Approved]:** absence from a later export is not deletion. Tombstones require an explicit signal and policy (LDM §6-9).
- **Attachments/multimodal [Approved — RA §10]:** keep the original payload and references. Report unsupported structures. No separate attachment entity in the MVP.

## 6. Knowledge, review, and publication

- **Lifecycle [Approved]:** `candidate → needs_review → approved → published`, plus `rejected`, `deferred`, `superseded`, and `conflicted`. Approval and publication are distinct.
- **P3 — Tags [Approved]:** flat. Changes go `proposed → active/deprecated` and need human approval. Each transition is recorded in `provenance_event.details` with `tag_id`.
- **Authorship vocabulary [Decided — IC-1; E-1 pending approval]:** the two approved baselines list different values for `authorship_type`. LDM v0.3 §4.7 has `human_authored`, `ai_generated`, `ai_modified`. PDM v0.1 §4.7 (CHECK) and RA v1.0 §5.5 have `human`, `ai`, `human_ai`. The owner has decided to adopt the PDM/RA vocabulary (`human`, `ai`, `human_ai`), as recorded in the reconciliation document. The corresponding LDM erratum (E-1) remains proposed and is not in effect until explicitly approved. The handling of the former `ai_modified` term is deferred to the Data Contracts. **[Approved — RA §5.5]:** authorship and review state are separate concepts.
- **Minimum frontmatter [Approved — LDM §9.1]:** `knowledge_id`, `title`, `tags`, `status`.
- **Ownership [Approved — LDM §9.2]:** PAIKH manages the ID, status, provenance, and publication baseline. The human edits prose, wikilinks, formatting, and the choice of approved tags.
- **P4 — Manual edits [Approved]:** three states (published baseline, current vault state, conflict snapshot). A hash mismatch triggers this sequence: keep the file → `external_edit_detected` → immutable snapshot outside the vault, with its hash and reference in provenance → no automatic overwrite or merge → reconcile only after explicit approval.
- **Vault [Approved — RA §6.1]:** a dedicated, purpose-built vault. There is no migration from the earlier Nick Milo vault. Folder layout and templates are **[Open]**.

## 7. Boundaries and trust zones

| Zone | Contents | Access |
|---|---|---|
| Git repository | Code, public-safe documentation, sanitized fixtures | Public-safe only. Never raw exports, the database, the vault, or credentials. |
| Private data area *(path [Open] — OQ-2)* | Raw archive and conflict snapshots as external immutable files (RA §5.1; LDM §9.3; PDM §2). The DuckDB file is kept outside Git (RA §4.3) and outside the vault (LDM §2.2). | Restrictive filesystem permissions. Agents have no broad home-directory access. |
| Obsidian vault *(path [Open])* | Curated notes, candidate/review area separate from canonical areas | Read access is separate from write/publish access |
| Remote model boundary | Any external AI call | Opt-in, with documented payload scope (RA §7-8) |

Logs record identifiers, counts, hashes, and errors, not full message bodies (RA §7-7).

## 8. Out of architectural scope (MVP)

The following are excluded:

- Cloud, GCP, BigQuery, Terraform, and public APIs.
- Kestra, cron, and schedulers.
- MCP and multi-agent systems.
- Local LLMs.
- Telegram, Hermes, Raspberry Pi, and Arduino.
- Custom backlink or graph engines.
- Hierarchical tags.
- Bidirectional sync.
- Parquet as a mandatory store.

*(RA §8.3; LDM §11; PDM §7.)*

## 9. Approved decision register

These are approved baselines. **They are not reopened here.** Future ADRs should record them, not revisit them (RA §9).

| ID | Decision area | Approved baseline | Authority |
|---|---|---|---|
| — | System-of-record boundaries | Immutable originals; structured DuckDB model; curated Obsidian | RA; LDM; PDM |
| — | Canonical entities | 11 logical entities and 11 physical tables | LDM v0.3; PDM v0.1 |
| P1 | Identity and fallback matching | Stable provider IDs first; deterministic fallback; ambiguous matches reviewed | LDM §4.3, §4.5 |
| P2 | Occurrence model | Conversation occurrence per run; message occurrence by source locator | LDM §4.4, §4.6 |
| P3 | Tag lifecycle | Proposed → active/deprecated, with human approval and provenance | LDM §4.10 |
| P4 | Manual Obsidian edits | Hash-based detection, immutable conflict snapshot, explicit reconciliation | LDM §9.3; RA §6.4 |
| P5 | Changed message representations | Keep each occurrence and its observed hashes; no silent canonical overwrite | LDM §4.6; RA §5.4 |
| — | Physical schema | DuckDB PDM v0.1, validated in isolated DuckDB 1.5.6 and 2.0.1 databases. **Not executed in the official PAIKH database.** | PDM v0.1; validation evidence |
| — | DuckDB vs Parquet | DuckDB is the operational store; Parquet is optional and derived | RA §10 |
| — | Attachments | Keep the original payload and references; no attachment entity in the MVP | RA §10 |
| — | Vault boundary | A dedicated new vault; no migration of the earlier vault | RA §6.1 |

## 10. Assumptions

Assumptions are **not** approved decisions and **not** implementation requirements. No requirement in `PRD.md` depends on them. Before implementation relies on any of them, each must be confirmed, rejected, or turned into an approved decision (for example in `DATA_CONTRACTS.md` or an ADR).

- **A-A1:** The raw archive, DuckDB file, and conflict snapshots share one private data area. Several placement rules are already approved and are not part of this assumption: no databases or raw exports in Git (RA §4.3, §7-2), structured data outside the vault (LDM §2.2), and snapshots outside the vault (LDM §9.3). The actual paths are OQ-2.
- **A-A2:** One local process writes to DuckDB at a time (manual CLI, no scheduler). This is inferred from RA §4.3 and is not stated explicitly.
- **A-A3:** If a later task authorizes applying the schema to the official database, the validated PDM v0.1 DDL is expected to be applied unchanged, in PDM §4 order. This draft does **not** authorize that step.

## 11. Open questions

### 11.1 Architectural open decisions (RA §10, verbatim scope)

| ID | Open decision | Impact |
|---|---|---|
| OQ-1 | The actual ChatGPT export contract: format, version, and a sanitized sample | A hard dependency for the real adapter. Scaffolding and synthetic fixtures are allowed; inventing the provider schema is not. |
| OQ-2 | Repository location and private-data, archive, and database paths | Configuration and the trust zones in §7 |
| OQ-3 | Obsidian information architecture: folders, note types, templates, maps, and candidate/review/published boundaries. The Substack source is to be evaluated as inspiration only. | Publisher layout |
| OQ-4 | Retention, backup destinations, encryption, and restore tests | NFR-10 |
| OQ-5 | Sensitive-data policy: which categories always need approval and which must never go to external models | NFR-01, NFR-04 |

### 11.2 Inconsistencies found between authoritative sources

| ID | Inconsistency | Where |
|---|---|---|
| IC-1 | Authorship vocabulary: LDM uses `human_authored / ai_generated / ai_modified`. PDM CHECK and RA use `human / ai / human_ai`. | LDM §4.7 vs PDM §4.7, RA §5.5 |
| IC-2 | Evidence type examples: LDM uses `supporting / contradicting / contextual`. PDM uses `supports / contradicts / context` (open VARCHAR, not frozen). **Resolved at the conceptual level** (owner, 2026-12-07); operational rules deferred to the Data Contracts. | LDM §4.8 vs PDM §4.8 |
| IC-3 | Message roles: the PDM CHECK allows `system, developer, user, assistant, tool`. The LDM lists typical roles without `developer` and allows "other platform-specific roles", which the CHECK would reject. **Resolved at the conceptual level** (owner, 2026-12-07); operational rules deferred to the Data Contracts. | LDM §4.5 vs PDM §4.5 |
| IC-4 | `provenance_event.knowledge_id`: LDM integrity rule 6 requires every event to reference a Knowledge_Item. PDM makes it nullable for tag events. | LDM §12-6 vs PDM §4.9 |
| IC-5 | PDM status text ("schema not yet executed/tested") predates the validation. RA §9 and the validation evidence supersede it. | PDM header, §8 |
| IC-6 | LDM §6 says "four different hash purposes" but lists five (including `last_published_hash`). | LDM §6 |
| IC-7 | LDM §10 names a `Tags.md` catalog. RA §10-3 leaves the vault structure open. | LDM §10 vs RA §10 |
| IC-8 | LDM §3.1 lists Claude and Gemini exports as layer examples. MVP scope is ChatGPT only. This is consistent, but the LDM examples could be read as scope. | LDM §3.1 vs RA §8.3 |

Logical Data Model v0.3 and Physical Data Model v0.1 were each approved independently. This draft does not treat either one as overriding the other, and it adopts no resolution of its own for IC-1 to IC-4. Where §4 summarizes the PDM DDL, it describes the DDL as written; it is not a ruling against the LDM. A separate reconciliation analysis with non-binding recommendations is in [`reviews/IC-1-4-RECONCILIATION.md`](reviews/IC-1-4-RECONCILIATION.md) for owner review. Owner decisions on IC-1 to IC-4 were recorded there on 2026-12-07. The resulting LDM errata are proposed in [`reviews/LDM-v0.3-ERRATA-PROPOSED.md`](reviews/LDM-v0.3-ERRATA-PROPOSED.md) and are pending review. IC-2 and IC-3 are resolved at the conceptual level and need no baseline change; their detailed operational rules are deferred to the Data Contracts. IC-1 and IC-4 stay marked open in this draft until the proposed errata are explicitly approved. Any resolution requires an explicit owner decision, recorded outside this draft (for example as baseline errata or an ADR).

## 12. Next documents (RA §11)

The next documents are, in order:

1. `DATA_CONTRACTS.md` (ingestion, normalization, identity, idempotency, evidence, provenance, publication).
2. `THREAT_MODEL.md`, `TEST_STRATEGY.md`, and `RUNBOOK.md`.
3. ADRs recording P1–P5.
4. The Obsidian vault design.
5. A bounded first vertical slice using synthetic fixtures.

Implementation starts only after the contracts are approved.

---

*Draft for Review v0.1. Not approved.*
