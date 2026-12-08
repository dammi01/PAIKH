# PAIKH — Vision

| Field | Value |
|---|---|
| Project | Personal AI Knowledge Hub (PAIKH) |
| Document | VISION |
| Version | 0.1 |
| Status | **Draft for Review** |
| Date | 2026-12-08 |
| Authoritative sources | PAIKH Reference Architecture v1.0 (approved 2026-12-07); Logical Data Model v0.3 (approved 2026-12-06); DuckDB Physical Data Model v0.1 (approved 2026-12-06) |
| Related | [PRD.md](PRD.md), [ARCHITECTURE.md](ARCHITECTURE.md) |

> **Scope of this document:** why PAIKH exists, the principles it follows, the outcomes it aims for, and its boundaries.
> Detailed requirements are in `PRD.md`. Components and approved decisions are in `ARCHITECTURE.md`.
> If this draft and an authoritative source disagree, the authoritative source wins.

---

## 1. Purpose

Over time, AI conversations build up a large personal history of ideas, decisions, and project context. Today that history is scattered across vendor platforms. It is hard to search and impossible to trust as a record, because nobody can trace where a piece of knowledge came from.

PAIKH is a **local-first, privacy-first, vendor-independent personal knowledge system**. It:

1. Preserves original AI conversation exports unchanged, as evidence.
2. Transforms them into structured, traceable data.
3. Identifies knowledge that may be reusable.
4. Publishes only **human-approved** knowledge to a dedicated Obsidian vault.

*(Source: Reference Architecture v1.0 §2; LDM v0.3 §1.)*

## 2. Vision statement

> A personal knowledge hub where every piece of curated knowledge can be traced back to the exact conversation it came from. The owner stays in control of what becomes canonical, and no single AI vendor, cloud service, or tool can lock the knowledge in.

## 3. Guiding principles

These principles restate the approved baseline. They are not new decisions.

| # | Principle | Source |
|---|---|---|
| 1 | **Originals are immutable evidence.** Original exports are preserved exactly as received and never edited in place. | RA §5.1; LDM §2.1 |
| 2 | **Separation of layers.** Original history, structured data, and curated knowledge are distinct layers. They are linked through identifiers, hashes, and provenance, and they are not interchangeable. | RA §2; LDM §3 |
| 3 | **Obsidian holds curated knowledge only.** It is not a raw conversation dump and not the operational database. | RA §4.3; LDM §2.3 |
| 4 | **Human approval before publication.** AI may propose. Only a human approves knowledge for publication and activates proposed tags. | RA §3.2, §5.6; LDM §2.5 |
| 5 | **Traceability.** Source-derived knowledge keeps links to the exact observed source occurrences that support it. | RA §5.5; LDM §2.4 |
| 6 | **Incremental and idempotent processing.** Reprocessing the same input creates no duplicates and destroys no history. | RA §5.3; LDM §2.6 |
| 7 | **Rebuildability.** The structured layer can be rebuilt from the preserved originals. | RA §3.3; LDM §2.7 |
| 8 | **Manual edits are protected.** Manual edits in Obsidian are never silently overwritten. | RA §6.3–6.4; LDM §2.10 |
| 9 | **Local-first and privacy-first.** Private data stays local by default. Every remote model call is treated as an opt-in data-transfer boundary. | RA §7 |
| 10 | **Vendor independence.** PAIKH uses portable formats (Markdown, DuckDB, optional Parquet) and tool-neutral agent instructions. | RA §2, §3.1 |
| 11 | **Documentation matches implementation.** PAIKH claims no behavior that is not implemented, tested, and evidenced. | RA §3.3 |
| 12 | **Simplicity before automation.** The MVP favors explicit contracts and reliable provenance over automation and advanced graph features. | LDM §2.11 |

## 4. Intended outcomes

### 4.1 MVP outcome

The MVP must show that PAIKH can do all of the following safely and repeatably with a ChatGPT export:

- Ingest the export.
- Preserve the original.
- Normalize supported conversation data.
- Detect duplicates and changes.
- Make the structured result queryable in DuckDB.
- Provide a reviewable knowledge-candidate workflow with source traceability, ending in a minimal Obsidian publication proof.

*(RA §8.1.)*

### 4.2 Longer-term outcomes (direction, not commitments)

The longer-term direction is human and AI retrieval with source-backed answers, plus more source platforms. These are marked "later" in RA §4.1–4.2. Each one needs its own approved requirement before work starts.

## 5. Who it is for

PAIKH serves a **single owner**: the individual whose AI conversations and knowledge it manages. AI agents act as assistants inside explicit access boundaries. They are not autonomous maintainers of canonical knowledge (RA §3.2).

*Assumption A-V1:* PAIKH is a single-user system. RA v1.0 implies this ("personal", "the owner"), and PDM v0.1 §4.3 assumes one account per platform. Neither document states it as a formal requirement. This assumption is not an approved decision or a requirement.

## 6. Boundaries

### 6.1 PAIKH is

- A local pipeline: export → preserved original → structured DuckDB records → reviewed candidates → curated Obsidian notes.
- A system of evidence and provenance for personal knowledge.

### 6.2 PAIKH is not (MVP)

These boundaries come from RA §8.3, LDM §11, and PDM §7.

- Not an autonomous, self-editing wiki. Personal facts it extracts are never published automatically.
- Not a multi-platform ingestion system. The MVP supports ChatGPT only.
- Not a cloud or warehouse system. It uses no GCP, BigQuery, Terraform, or public APIs unless a later approved requirement justifies them.
- Not a scheduled or orchestrated platform. It uses no nightly schedules, Kestra, or cron.
- Not a local-LLM, Raspberry Pi, Hermes, Telegram, Arduino, MCP, or multi-agent project.
- Not a custom graph or backlinks engine. Native Obsidian features are used.
- Not a migration of the previous Nick Milo-based vault (RA §6.1).

## 7. Success indicators (MVP)

The MVP succeeds when the 12 acceptance principles in RA §8.4 are shown with tests and evidence. They are listed as testable requirements in `PRD.md` §6.

## 8. Approved decisions, assumptions, and open questions

- **Approved decisions** relevant to the vision: the three-layer separation, human approval, immutable originals, a dedicated new Obsidian vault, and decisions P1–P5. See `ARCHITECTURE.md` §9. They are not reopened here.
- **Assumptions:** A-V1 (single user).
- **Open questions:** these belong to RA §10 and are tracked in `ARCHITECTURE.md` §11. None of them changes the vision.

---

*Draft for Review v0.1. Not approved. Prepared from the authoritative sources listed above.*
