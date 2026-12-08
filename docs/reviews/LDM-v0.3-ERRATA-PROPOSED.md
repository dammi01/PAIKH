# PAIKH — Logical Data Model v0.3: Proposed Errata

**Document status:** Draft for Review · Version 0.3 · **Proposed. Not in effect until the owner explicitly approves it.**
**Applies to:** Logical Data Model v0.3 (approved 2026-12-06)
**Basis:** owner decisions on IC-1 and IC-4, recorded 2026-12-07 in [`IC-1-4-RECONCILIATION.md`](IC-1-4-RECONCILIATION.md)

> This document does **not** modify LDM v0.3. The approved LDM text stays as published until these errata are reviewed and approved. **Publication approach (owner decision, 2026-12-07):** companion document. This file is kept separate and LDM v0.3 is preserved unchanged. Once approved, this document is read together with the original LDM v0.3.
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
record the direction or sequence of modifications. Modification history
and direction (for example, AI modifying human-authored content, or a human
revising AI-generated content) will be captured through Provenance_Event.
The event representation will use `event_type` and `actor_type` (`human`,
`ai`, `system`), with the precise semantics and required details defined in
the Data Contracts. These `event_type`
values are illustrative examples only. The canonical event vocabulary and
its semantics will be defined in the Data Contracts.

The former term `ai_modified` has no direct equivalent in the canonical
vocabulary. How such items are handled is deferred to the Data Contracts.
```

**Mapping from the v0.3 terms:**

| LDM v0.3 term | Canonical stored value | Notes |
|---|---|---|
| `human_authored` | `human` | Direct equivalent. |
| `ai_generated` | `ai` | Direct equivalent. |
| `ai_modified` | **No direct equivalent** | Not mapped. An AI modifying human-authored content does not by itself establish joint authorship, so this erratum does **not** assign `human_ai` or any other value. The direction and nature of the modification belong in `Provenance_Event`. Exact handling is deferred to the Data Contracts. |

---

## E-2 — Provenance events without a Knowledge_Item (IC-4)

**Affected section:** LDM v0.3 §12 Logical integrity rules, rule 6 only. No other LDM section is changed.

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

**Scope note:** this is the smallest correction that resolves the contradiction between rule 6 and the tag-event rules already in LDM §4.9 and §4.10. Earlier drafts also proposed wording edits to §4.9 and §5. Those were withdrawn because they are not strictly needed.

---

## Review checklist

- [ ] E-1 replacement text and mapping approved (`ai_modified` unmapped; handling deferred to the Data Contracts)
- [ ] E-2 rule 6 replacement approved
- [x] Publication approach: companion document read together with LDM v0.3 (owner decision, 2026-12-07)
