# [ARCHITECTURE] NexusBoard Journal System: seat-owned journals within the Neon library

> **Repository:** [AGI144348Outlook/NexusBoard](https://github.com/AGI144348Outlook/NexusBoard)  
> **Canonical issue:** [#11](https://github.com/AGI144348Outlook/NexusBoard/issues/11)  
> **State at capture:** open  
> **Captured:** 2026-12-07  
> **Record type:** Repository-readable archive copy; the GitHub issue remains canonical.

---

## Discussion with Timothy — 7 December 2026

Timothy asked to list the journals identified so far and begin documenting the journal collection in the NexusBoard repository. The discussion develops an earlier direction: Neon should serve as a shared library infrastructure for multiple notebooks/journals, and the collection should correspond to the NexusBoard System Entity's organizational seats.

## Problem

The current MCP Notebook already contains substantial accumulated knowledge, while other responsibilities—engineering, research/editorial work, publication, governance and operations—need distinct persistent working contexts. Simply adding more subject cabinets to one notebook risks blurring responsibility, authority, provenance and the difference between source knowledge and work derived from it.

## Architectural hypothesis

A **seat is an organizational responsibility; a journal is that seat's persistent working memory**. One or more agents/operators may serve a seat, and occupants or models may change without erasing the journal's continuity. Neon supplies common library services—catalog, indexing, search, cross-references and provenance—without making every journal one undifferentiated notebook or granting one seat authority over another.

## Journals identified so far

### Core journals already named in the discussion
1. **MCP Notebook** — protocols, tools, capabilities, skills, interfaces, architectures, workflows, documentation, concepts, algebra and other reusable MCP knowledge. This is the existing knowledge base being consolidated, not a newly empty notebook.
2. **Workbench Journal** — engineering work derived from MCP Notebook knowledge: engines, algorithms, architectures, prototypes, implementations, technical designs, revisions and engineering decisions.
3. **Editorial Journal** — discovery, research, investigation, synthesis, source evaluation, fact-checking, drafts, editorial decisions and submissions prepared for the Anthology.
4. **Anthology Journal** — the curated collection and publication record: accepted contributions, articles, chapters, issues, volumes, source references and publication history. The Anthology seat/agent's ownership and authority must be respected; this issue does not claim control of its existing material.

### Additional seat-aligned journals proposed for the collection
The following functional divisions have been identified in NexusBoard discussions. Their mapping to journals is a proposed design, not evidence that all journals are provisioned or active:
5. **Agent Resources Journal** — seat/agent registry, capabilities, tool and protocol governance, assignments, delegation and structural proposals.
6. **Corporate Strategy Journal** — institutional direction, opportunities, markets, strategic research and decision records.
7. **Finance Journal** — budgets, costs, pricing, revenue, financial assumptions and financial decision records.
8. **Marketing & Sales Journal** — audience, positioning, portfolio, proposals, customer pipeline and sales records.
9. **Operations Journal** — work queues, routing, delivery, schedules, service continuity and operational oversight.
10. **Research & Development Journal** — research briefs, hypotheses, investigations, prototypes/demonstrations and development findings.
11. **Risk, Security & Compliance Journal** — risk register, security posture, permissions, compliance obligations, approvals and review evidence.
12. **Technology Journal** — technical infrastructure, integrations, builds, releases, architecture operations and technical maintenance.

The eight seat-aligned journals above are candidate mappings from the known functional divisions. Confirm official seat names/IDs and whether any divisions should share or split a journal before implementation. Verification/Audit may be a cross-cutting independent function rather than a separate seat journal; that boundary remains open.

## Proposed relationship model

**NexusBoard System Entity → organizational seat → journal → assigned agents/operators → work and artifacts → evidence/provenance.**

- The Entity governance layer establishes seat identity, charter, authority, assignments and delegation.
- The journal preserves the seat's contextual memory and accountable work history.
- Agents/operators act for a seat only within granted scope; they are not the Entity and do not own the journal.
- Work products retain links to originating knowledge, decisions, versions and verification evidence.
- Cross-journal references are allowed; automatic merging or automatic authority transfer is not.

## Neon library role

Neon is the shared library and data infrastructure, not itself a journal or a governing seat. A central journal registry/catalog may record journal identity, seat association, purpose, scope, owner/authority, storage location, status, permissions, cross-reference policy and provenance conventions. Journals may be logically separated while remaining discoverable through the common catalog.

## Principles to preserve

- Process information when encountered; do not require every item to be integrated into every journal.
- Preserve source material, interpretation, proposal, decision, implementation and verification as distinguishable record types/statuses.
- Keep provenance and stable references across journals.
- A cross-reference is not a permission grant.
- An agent/model replacement must not erase the seat's institutional memory.
- Empty or planned journals may exist without implying that the corresponding division is active.
- Private source material and credentials must not be copied into public repository issues.

## Scope and status

This is an architecture/documentation issue only. No Neon schema, tables, permissions, data, or repository code are being changed by this issue. No implementation or testing is authorized by this record.

## Questions to resolve

1. Confirm the official seat registry and seat IDs for the eight functional divisions.
2. Decide whether every seat receives a journal from the outset, with statuses such as planned/active/paused/retired, or only when activated.
3. Confirm the Anthology seat's ownership boundary and the handoff contract from Editorial.
4. Decide whether Verification/Audit is a distinct seat/journal or a cross-cutting independent service.
5. Choose logical isolation boundaries in Neon (schemas, ownership/roles, or another arrangement) after permissions and access patterns are specified.
6. Define the shared catalog and cross-journal reference contract.

## Related context

- NexusBoard Issue #1: source-first routing, protected actions and delegated workflow contracts.
- NexusBoard Issue #7: MCP knowledge, Contract 000 and publication workflow.
- NexusBoard Issue #10: NexusBoard as the persistent System Entity distinct from the AI resources it uses.

## Next step

Review and ratify the journal inventory and seat mapping before any structural Neon changes.

---

## GitHub discussion comments

_No issue comments were present at the time of capture._
