# PAIKH — DuckDB Schema Validation Record

| Field | Value |
|---|---|
| Document | DuckDB schema validation record |
| Version | 0.1 |
| Status | **Draft for Review** |
| Date | 2026-12-08 |
| Schema under test | DuckDB Physical Data Model v0.1 (approved 2026-12-06) |
| Nature | **Historical validation evidence.** This is not an authoritative specification and does not replace PDM v0.1. |

> No standalone consolidated validation report exists. This record restates the results the project owner confirmed on 2026-12-08.
> The test scripts and fixtures were **not available** when this was prepared. Individual test cases are therefore not listed, and nothing here was re-executed by the author of this draft.

---

## 1. Confirmed results (executed)

| # | Result | Status |
|---|---|---|
| V-1 | All 11 PDM v0.1 tables were created successfully with **DuckDB 1.5.6** | Confirmed by owner |
| V-2 | All 11 PDM v0.1 tables were created successfully with **DuckDB 2.0.1** | Confirmed by owner |
| V-3 | Valid fixture tests passed | Confirmed by owner |
| V-4 | All **14 negative constraint tests** were rejected as expected | Confirmed by owner |
| V-5 | All tests ran in **isolated validation databases** | Confirmed by owner |

Tables covered: `source`, `import_run`, `conversation`, `import_run_conversation`, `message`, `import_run_message`, `knowledge_item`, `evidence_link`, `provenance_event`, `tag`, `knowledge_tag`.

## 2. What this evidence establishes

- The PDM v0.1 DDL is syntactically valid and can be created in dependency order on both DuckDB versions.
- The constraints exercised by the 14 negative tests reject invalid data as designed in isolated databases.

## 3. What this evidence does NOT establish (untested)

| Area | Status |
|---|---|
| Execution in the **official PAIKH database** | **Not performed.** The schema has not been executed there. |
| Which specific constraints the 14 negative tests covered | Unknown to this record (scripts not available) |
| Application-level rules in PDM §6 (fallback identity, ambiguous-match handling, append-only provenance, tag status before assignment, publication lifecycle, P4 detection) | Not testable by DDL. Untested. |
| Ingestion, normalization, idempotency, rebuild equivalence | Not implemented. Untested. |
| Obsidian publication and conflict handling | Not implemented. Untested. |
| Behavior under concurrent writers, large volumes, or with secondary indexes | Untested |
| Upgrade or migration between DuckDB versions on a persisted database | Untested |

## 4. Follow-up (requires owner decision)

- Add the validation scripts and fixtures to the repository (sanitized) so the evidence can be reproduced, and list the 14 negative cases here.
- Applying the schema to the official database is a separate, explicitly authorized task. It is **not** part of this documentation handoff.

---

*Draft for Review v0.1. Not approved.*
