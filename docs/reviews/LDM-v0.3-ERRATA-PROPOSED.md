# PAIKH — Logical Data Model v0.3: Proposed Errata

**Document status:** Draft for Review · Version 0.1 · **Proposed. Not in effect.**
**Applies to:** Logical Data Model v0.3 (approved 2026-12-06)
**Basis:** owner decisions on IC-1 and IC-4, recorded 2026-12-07 in [`IC-1-4-RECONCILIATION.md`](IC-1-4-RECONCILIATION.md)

> This document does **not** modify LDM v0.3. The approved LDM text stays as published until these errata are reviewed and approved. After approval, they should be read together with LDM v0.3, or carried into a future LDM revision.
> No errata to Physical Data Model v0.1 are required. None of the changes below needs a DDL change or re-validation.
> IC-2 and IC-3 need **no** LDM errata. Their owner decisions are carried by the future Data Contracts / Data Dictionary and the ChatGPT Ingestion Contract.

---

## E-1 — Authorship vocabulary (IC-1)

**Affected section:** LDM v0.3 §4.7 Knowledge_Item, list "Authorship types".

**Current text (LDM v0.3, unchanged):**

```text
**Authorship types:**
- `human_authored`
- `ai_generated`
- `ai_modified`
```

**Proposed replacement:**

```text
**Authorship types:**
- `human`
- `ai`
- `human_ai`

The canonical stored values are `human`, `ai`, and `human_ai`, consistent with
Reference Architecture v1.0 §5.5 and Physical Data Model v0.1
(ck_knowledge_item_authorship_type).

`authorship_type` classifies the resulting authorship of the item. It does not
record the direction or sequence of modifications. Modification direction
(for example, AI modifying human-authored content, or a human revising
AI-generated content) is represented through Provenance_Event, using
`event_type` (for example `ai_generated`, `modified`, `human_reviewed`)
together with `actor_type` (`human`, `ai`, `system`).
```

**Mapping from the v0.3 terms:**

| LDM v0.3 term | Canonical stored value | Notes |
|---|---|---|
| `human_authored` | `human` | Direct equivalent. |
| `ai_generated` | `ai` | Direct equivalent. |
| `ai_modified` | `human_ai` | **Needs owner confirmation.** No direct equivalent exists. The proposed reading is that content AI has modified has mixed authorship, so it is stored as `human_ai`. The direction of modification is recorded as a `Provenance_Event` (for example `event_type = modified`, `actor_type = ai`). |

---

## E-2 — Provenance events without a Knowledge_Item (IC-4)

**Affected sections:** LDM v0.3 §12 integrity rule 6 (primary). Wording that follows from it: §4.9 (introduction, `knowledge_id` attribute, rules) and §5 (cardinality note).

### E-2a — §12 Logical integrity rule 6

**Current text (LDM v0.3, unchanged):**

```text
6. Every Provenance_Event references an existing Knowledge_Item.
```

**Proposed replacement:**

```text
6. Every Provenance_Event with a non-null `knowledge_id` references an existing
   Knowledge_Item. A Provenance_Event without a `knowledge_id` must explicitly
   identify its subject in `details` (for example `tag_id` for tag lifecycle
   events).
```

### E-2b — §4.9 Provenance_Event (consistency edits)

| Location | Current text (unchanged) | Proposed text |
|---|---|---|
| Introduction | "Stores the historical events associated with a Knowledge_Item." | "Stores historical events associated with a Knowledge_Item or, where no Knowledge_Item applies, with another subject such as a Tag." |
| Attribute `knowledge_id` | "Reference to Knowledge_Item" | "Reference to Knowledge_Item, when the event concerns one (optional)" |
| Rules (new bullet, added after "Tag approval events may also be recorded here, referencing the relevant `tag_id` in `details`.") | — | "An event without `knowledge_id` must identify its subject in `details`; events that identify no subject are invalid." |

### E-2c — §5 Entity relationships (clarifying note)

**Current row (unchanged):** `| Knowledge_Item → Provenance_Event | 1:N |`

**Proposed note below the table:** "A Provenance_Event references at most one Knowledge_Item. Events concerning other subjects, such as tag lifecycle events, have no `knowledge_id` and identify their subject in `details`."

**Enforcement note (not part of the erratum text):** when `knowledge_id` is present, the existing PDM foreign key `fk_provenance_event_knowledge` enforces it. The "subject in `details`" requirement has no DDL CHECK and must be enforced by the application. The exact `details` keys belong in the future Data Contracts.

---

## Review checklist

- [ ] E-1 replacement text approved
- [ ] E-1 mapping `ai_modified → human_ai` confirmed or amended
- [ ] E-2a rule 6 replacement approved
- [ ] E-2b / E-2c consistency edits approved or dropped (E-2a alone fixes the contradiction)
- [ ] Decide how the errata are published: as this companion document, or in a future LDM revision
