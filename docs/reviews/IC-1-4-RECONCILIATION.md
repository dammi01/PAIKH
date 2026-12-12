# PAIKH — IC-1 to IC-4 Reconciliation

**Document status:** Owner decisions recorded · Version 0.4 · IC-1 to IC-4 decisions preserved; LDM errata E-1 and E-2 approved on 2026-12-08.
**Status:** Sections 1–6 of each table preserve the original analysis and recommendations. Row 7 records the owner's decisions, originally made on 2026-12-07. The approved LDM errata E-1 and E-2 formalize the decisions for IC-1 and IC-4. This document records the reconciliation and does not independently modify either approved baseline.
**Baselines:** Logical Data Model v0.3 (LDM, approved 2026-12-06), read together with its approved companion errata E-1 and E-2 (2026-12-08) · DuckDB Physical Data Model v0.1 (PDM, approved 2026-12-06) · Reference Architecture v1.0 (RA, approved 2026-12-07).
**Principle applied:** LDM and PDM were each approved independently. Neither is treated as overriding the other because of its abstraction level.

---

## IC-1 — `knowledge_item.authorship_type` vocabulary

| # | Item | Content |
|---|---|---|
| 1 | LDM v0.3 (§4.7 Knowledge_Item) | Attribute: "`authorship_type` \| Authorship classification". Then: "**Authorship types:** - `human_authored` - `ai_generated` - `ai_modified`". (Unlike the role and evidence lists, this one is **not** marked "Typical" or "may include".) |
| 2 | PDM v0.1 (§4.7) | `authorship_type VARCHAR NOT NULL,` … `CONSTRAINT ck_knowledge_item_authorship_type CHECK (authorship_type IN ('human','ai','human_ai'))`. Design note: "`authorship_type` distinguishes `human`, `ai`, and `human_ai` authorship." Also **RA v1.0 §5.5**: "The approved `authorship_type` vocabulary is: `human`, `ai`, `human_ai`." |
| 3 | Interpretation in PR #1 (rev. 2657d0c) | ARCHITECTURE §6 stated "Authorship [Approved — RA §5.5, PDM]: `human`, `ai`, `human_ai`", and §11.2 said the draft follows the PDM DDL. **Updated in the latest revision:** §6 now records the owner's decision to adopt `human`, `ai`, and `human_ai`, with the corresponding LDM erratum E-1 still pending approval. The published LDM v0.3 remains unchanged until the erratum is approved. |
| 4 | Classification | **Genuine contradiction.** Both documents give a closed vocabulary for the same attribute, and the values do not map one-to-one: `ai_modified` (AI changed existing content) ≠ `human_ai` (joint authorship). |
| 5 | Implications | **LDM values:** every insert fails against the validated PDM CHECK, so the DDL would need changing, which is forbidden without a new approval. This keeps the *direction* of modification. **PDM values:** consistent with the validated DDL and RA v1.0. The `authorship_type` attribute no longer distinguishes between "AI modified human text" and "human modified AI text". This distinction is expected to be represented through `Provenance_Event`, but the canonical event vocabulary and semantics must be defined in the Data Contracts. The former `ai_modified` term has no direct mapping and its exact handling remains deferred. **Unresolved:** each adapter or reviewer may pick values on its own; the publication contract can't define frontmatter or authorship labels. |
| 6 | Recommendation | Owner ruling to **adopt `human / ai / human_ai`** as the stored vocabulary, recorded as an **LDM v0.3 erratum or ADR**. The erratum should map the LDM terms (`human_authored→human`, `ai_generated→ai`) and state that modification direction (`ai_modified`) is expressed through `Provenance_Event`, not through `authorship_type`. **Why:** (a) RA v1.0 is the most recent approved document and names this vocabulary explicitly as "approved", so this is not a case of PDM overriding LDM; (b) no DDL change; (c) modification history can be preserved through `Provenance_Event`, provided that its canonical event vocabulary and semantics are explicitly defined in the Data Contracts. **Alternative:** if the owner wants `ai_modified` semantics stored as a classification, that needs a PDM revision (v0.2) and re-validation. |
| 7 | **OWNER DECISION** (Michael, 2026-12-07; erratum approval 2026-12-08) | **Adopt `human`, `ai`, `human_ai`** as the canonical stored vocabulary, consistent with PDM v0.1 and RA v1.0. Approved companion erratum E-1 formalizes the LDM mapping: `human_authored → human`, `ai_generated → ai`. The former `ai_modified` has no direct equivalent and is not mapped to `human_ai` or another value. Modification history and direction are captured through `Provenance_Event`; exact handling is deferred to the Data Contracts. **Status:** decided; E-1 approved and in effect (2026-12-08). **PDM change:** none. |

## IC-2 — `evidence_link.evidence_type` examples

| # | Item | Content |
|---|---|---|
| 1 | LDM v0.3 (§4.8 Evidence_Link) | "`evidence_type` \| Evidence classification". "**Typical evidence types:** - `supporting` - `contradicting` - `contextual`" |
| 2 | PDM v0.1 (§4.8) | `evidence_type VARCHAR NOT NULL,` (no CHECK). Design note: "`evidence_type` remains open as `VARCHAR`; initial conceptual examples include `supports`, `contradicts`, and `context`, but this vocabulary is not frozen by the DDL." PDM §6 lists "consistent vocabularies for … `evidence_type`" as an application responsibility. |
| 3 | Interpretation in PR #1 | Neither spelling adopted. Listed as IC-2. PRD OQ-P1 defers the vocabulary to the contracts. Unchanged. |
| 4 | Classification | **Missing detail, not a contradiction.** Both documents give non-normative examples ("Typical", "conceptual examples … not frozen") with the same three meanings and different spellings. The schema accepts either. |
| 5 | Implications | No database enforcement either way. **Risk:** mixed spellings (`supporting` alongside `supports`) would split queries and reports. No baseline change is needed whichever spelling is chosen. |
| 6 | Recommendation | Fix one controlled vocabulary in **DATA_CONTRACTS.md / Data Dictionary v0.1** (both baselines already defer it there). Prefer the **LDM spellings `supporting / contradicting / contextual`**: they are adjectives like the other status vocabularies, and the LDM is the semantic model. Enforce the vocabulary in the application, since there is no DDL CHECK. No erratum required. An optional editorial note in a future PDM revision would align the example spelling. |
| 7 | **OWNER DECISION** (Michael, 2026-12-07) | **Use `supporting`, `contradicting`, `contextual`** as the controlled vocabulary. **Status: resolved at the conceptual level.** Detailed operational rules (enforcement and validation) are deferred to the Data Contracts / Data Dictionary. **Baseline changes:** none. |

## IC-3 — `message.role` vocabulary

| # | Item | Content |
|---|---|---|
| 1 | LDM v0.3 (§4.5 Message) | "`role` \| Message role". "**Typical roles:** - `user` - `assistant` - `system` - `tool` - Other platform-specific roles when necessary" |
| 2 | PDM v0.1 (§4.5) | `role VARCHAR NOT NULL,` … `CONSTRAINT ck_message_role CHECK (role IN ('system', 'developer', 'user', 'assistant', 'tool'))`. Design note: "Canonical roles are limited to `system`, `developer`, `user`, `assistant`, and `tool`. Platform-specific details remain available in the original payload and metadata where appropriate." |
| 3 | Interpretation in PR #1 | ARCHITECTURE §4 summarizes "role CHECK". The earlier §11.2 paragraph said the draft follows PDM; that is removed in the latest revision. No role mapping is adopted. |
| 4 | Classification | **Mainly a difference in abstraction level, with one genuine tension.** The PDM is a stricter, closed refinement of an open logical list, and it adds `developer`. The tension is the LDM clause "other platform-specific roles when necessary": the CHECK rejects such values, and the PDM sends them to raw payload and metadata instead. |
| 5 | Implications | **LDM-open reading:** an adapter could store e.g. a provider-specific role verbatim, and the insert fails against the CHECK. **PDM-closed reading:** every provider role must map to one of 5 canonical roles. Unmapped roles need an explicit rule; otherwise they risk silent coercion or loss, which would violate RA §5.2 / FR-13 ("unsupported content … reported, not silently discarded"). Including `developer` matters for OpenAI/ChatGPT exports, which may carry developer-level instructions. Whether the real ChatGPT export has roles outside this set is **unknown until OQ-1** (export sample). |
| 6 | Recommendation | No baseline change now. Treat the PDM set as the **MVP canonical role set**. This is consistent with the LDM's "typical" plus "when necessary" wording, since the PDM is where "necessary" was decided for the MVP. Require the **ChatGPT Ingestion Contract** to define (a) the provider-role → canonical-role mapping, and (b) unmapped roles: keep the original role in raw payload/metadata, record a warning or unsupported classification, never coerce silently. If the export sample shows a role that can't be mapped, raise a PDM change through approval. Optional LDM erratum: add `developer` to the typical roles list. |
| 7 | **OWNER DECISION** (Michael, 2026-12-07) | **Retain the five canonical roles in PDM v0.1** (`system`, `developer`, `user`, `assistant`, `tool`). The ChatGPT Ingestion Contract must explicitly define the role mapping and how unmapped roles are handled: keep the original values and never coerce them silently. **Status: resolved at the conceptual level.** Detailed operational rules are deferred to the Data Contracts (ChatGPT Ingestion Contract). **Baseline changes:** none for now. |

## IC-4 — `provenance_event.knowledge_id` optionality

| # | Item | Content |
|---|---|---|
| 1 | LDM v0.3 | §4.9 attribute: "`knowledge_id` \| Reference to Knowledge_Item". §4.9 rule: "Tag approval events may also be recorded here, referencing the relevant `tag_id` in `details`." §4.10 rule: "Tag approval and status transitions must be traceable through Provenance_Event." §12 integrity rule 6: "Every Provenance_Event references an existing Knowledge_Item." §5: "Knowledge_Item → Provenance_Event \| 1:N". |
| 2 | PDM v0.1 (§4.9) | `knowledge_id UUID,` (nullable) with `CONSTRAINT fk_provenance_event_knowledge FOREIGN KEY (knowledge_id) REFERENCES knowledge_item (knowledge_id)`. Design note: "`knowledge_id` is nullable so events can concern entities other than knowledge items, such as tag approval or deprecation." "For tag lifecycle events, `tag_id` … are recorded in `details` JSON, avoiding an artificial knowledge item or an additional event-target table in the MVP." |
| 3 | Interpretation in PR #1 | ARCHITECTURE §4 summarizes "Nullable `knowledge_id`". The earlier §11.2 paragraph said the draft follows PDM; removed in the latest revision. No rule is adopted. |
| 4 | Classification | **Genuine contradiction between the LDM's own rules and the PDM, which originates inside the LDM.** Read literally, rule 6 makes `knowledge_id` mandatory, while LDM §4.9/§4.10 require tag events that may have no knowledge item. The PDM resolves this by making the column nullable. The FK still enforces rule 6 whenever a value is present. |
| 5 | Implications | **LDM-literal reading (mandatory):** a tag approval that isn't tied to a knowledge item can't be recorded. P3 traceability (LDM §4.10) then needs either an artificial knowledge item (which the PDM explicitly rejects) or a new event-target table, plus a DDL change. **PDM reading (nullable):** P3 works without schema change, but an event could carry neither a `knowledge_id` nor a subject in `details` (an orphan event). That needs an application rule. **Unresolved:** implementers may write NOT NULL checks or orphan events inconsistently. |
| 6 | Recommendation | Owner ruling to **clarify LDM rule 6 via erratum**: "Every Provenance_Event **with a non-null `knowledge_id`** references an existing Knowledge_Item; an event without `knowledge_id` must identify its subject (e.g., `tag_id`) in `details`." Specify the application check in DATA_CONTRACTS.md. **Why:** it satisfies P3 and LDM §4.9–4.10, needs no DDL change, keeps rule 6's referential intent through the existing FK, and matches the PDM's documented rationale. **Alternative:** keep rule 6 strict and introduce a PDM v0.2 with a separate tag-event table, plus re-validation. More change and no MVP benefit. |
| 7 | **OWNER DECISION** (Michael, 2026-12-07; erratum approval 2026-12-08) | **Adopt nullable `knowledge_id`**, consistent with PDM v0.1. Approved companion erratum E-2 formalizes the correction to LDM §12, rule 6: events with a non-null `knowledge_id` must reference an existing Knowledge_Item; events without one must explicitly identify their subject in `details` (for example, `tag_id` for tag lifecycle events). **Status:** decided; E-2 approved and in effect (2026-12-08). **PDM change:** none. |

---

## Summary

| IC | Classification | Resolution | Approved outcome / follow-up |
|---|---|---|---|
| IC-1 | Genuine contradiction | Resolved by approved LDM companion erratum E-1 | Canonical authorship vocabulary: `human`, `ai`, `human_ai`. Modification history in Provenance_Event; details deferred to Data Contracts. |
| IC-2 | Missing detail | Resolved at the conceptual level | Controlled vocabulary: `supporting`, `contradicting`, `contextual`. Operational rules in Data Contracts / Data Dictionary. |
| IC-3 | Abstraction difference (+ minor tension) | Resolved at the conceptual level | Retain five PDM canonical roles. Mapping and unmapped-role handling in the ChatGPT Ingestion Contract. |
| IC-4 | Genuine contradiction (internal to LDM) | Resolved by approved LDM companion erratum E-2 | Nullable `knowledge_id`; events without it must identify their subject in `details`. |

None of these decisions requires a DDL change or re-validation of PDM v0.1. E-1 and E-2 are companion errata to LDM v0.3 and are approved and in effect.

## Owner decisions (recorded 2026-12-07)

| IC | Owner decision | Current status | Baseline effect | Follow-up artifact |
|---|---|---|---|---|
| IC-1 | Canonical stored vocabulary: `human`, `ai`, `human_ai`. Mapped: `human_authored → human`, `ai_generated → ai`. `ai_modified` has no direct equivalent and is not mapped to `human_ai`. Modification direction goes in `Provenance_Event`. | Decision recorded 2026-12-07; E-1 approved 2026-12-08 and in effect. | LDM companion erratum E-1; no PDM change. | `LDM-v0.3-ERRATA.md`; `ai_modified` handling in Data Contracts. |
| IC-2 | Controlled vocabulary: `supporting`, `contradicting`, `contextual`. | Resolved at the conceptual level (2026-12-07). | None. | Operational rules in Data Contracts / Data Dictionary. |
| IC-3 | Keep the five PDM canonical roles. The mapping and handling of unmapped roles are defined in the ingestion contract (keep originals, no silent coercion). | Resolved at the conceptual level (2026-12-07). | None for now. | Data Contracts (ChatGPT Ingestion Contract). |
| IC-4 | Nullable `knowledge_id`. Events without one must identify their subject in `details`. | Decision recorded 2026-12-07; E-2 approved 2026-12-08 and in effect. | LDM companion erratum E-2, limited to §12 rule 6; no PDM change. | `LDM-v0.3-ERRATA.md`; `details` keys in Data Contracts. |

The companion errata E-1 and E-2 were explicitly approved by the owner on 2026-12-08 and are in effect. The original LDM v0.3 remains unchanged and must be read together with these approved errata.
