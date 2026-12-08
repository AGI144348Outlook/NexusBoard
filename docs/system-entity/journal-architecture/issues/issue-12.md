# [DESIGN] Journal Registry: map NexusBoard seats to persistent working memory

> **Repository:** [AGI144348Outlook/NexusBoard](https://github.com/AGI144348Outlook/NexusBoard)  
> **Canonical issue:** [#12](https://github.com/AGI144348Outlook/NexusBoard/issues/12)  
> **State at capture:** open  
> **Captured:** 2026-12-07  
> **Record type:** Repository-readable archive copy; the GitHub issue remains canonical.

---

## Discussion with Timothy — 7 December 2026

As part of the proposed NexusBoard Journal System, Timothy described the journal collection as corresponding to the NexusBoard System Entity's organizational seats. This issue records the proposed registry needed to make that relationship explicit.

## Problem

Without a registry, journal names alone do not establish which seat a journal serves, who may act through it, what it may contain, or which other journals may read or reference it. Agent identities can change, so journal identity should not be tied to a particular model or temporary operator.

## Hypothesis

A stable **Journal Registry** can bind each journal to a stable Entity seat while allowing occupants, models and operational status to change under governance. The registry records jurisdiction and access policy; it does not itself grant permissions beyond the governing authorization system.

## Candidate registry fields

- `journal_id`: immutable journal identifier.
- `journal_name`: human-readable name and aliases.
- `seat_id`: stable NexusBoard seat identifier.
- `seat_charter_ref` / `charter_version`: governing responsibility and version.
- `purpose`, `scope_inclusions`, `scope_exclusions`: jurisdiction and boundaries.
- `authority_owner`: governing seat or authorized authority responsible for the journal.
- `assigned_agents`: time-bounded occupants/agents, with assignment history kept separately.
- `storage_ref`: Neon project/branch/schema or other storage location.
- `status`: proposed values `planned`, `active`, `paused`, `retired`.
- `read_policy`, `write_policy`, `cross_reference_policy`: governed access rules.
- `provenance_policy`, `retention_policy`: evidence lineage and lifecycle.
- `created_at`, `effective_at`, `supersedes`: continuity and version history.

These are conceptual fields, not an approved database schema.

## Initial candidate mapping

| Functional seat/division | Candidate journal | Status |
|---|---|---|
| MCP knowledge / MCP responsibility | MCP Notebook | Existing knowledge base; seat association to confirm |
| Engineering / Workbench responsibility | Workbench Journal | Proposed |
| Editorial responsibility | Editorial Journal | Proposed |
| Anthology / publication responsibility | Anthology Journal | Existing Anthology context; preserve its seat ownership |
| Agent Resources | Agent Resources Journal | Candidate |
| Corporate Strategy | Corporate Strategy Journal | Candidate |
| Finance | Finance Journal | Candidate |
| Marketing & Sales | Marketing & Sales Journal | Candidate |
| Operations | Operations Journal | Candidate |
| Research & Development | Research & Development Journal | Candidate |
| Risk, Security & Compliance | Risk, Security & Compliance Journal | Candidate |
| Technology | Technology Journal | Candidate |

The first four are the core journals explicitly named in the conversation; the remaining eight are mappings proposed from known functional divisions. This table does not assert that all twelve are separate, approved or active Entity seats. Official seat IDs and charters must be read from the governing source before provisioning.

## Design constraints

1. Seat identity is stable; agent occupancy is replaceable and historically recorded.
2. A journal's authority derives from the seat charter and governance, not from its database location or the agent currently using it.
3. Read access, write access, delegation and cross-reference rights are separate policy decisions.
4. Planned/empty journals must not be represented as operational.
5. Retiring a journal must preserve historical records and references.
6. The Anthology journal must not be treated as Editorial's property merely because Editorial submits material to it.

## Proposed method

1. Reconcile candidate divisions with the authoritative NexusBoard seat registry and charters.
2. Identify existing journal/storage resources and their current owners.
3. Draft the registry contract and permission matrix.
4. Review with the responsible governance authority.
5. Only after approval, design the Neon representation and migration plan.

## Expected result

Every journal can be traced to a seat, purpose, governing charter, accountable authority, status and access policy. Agent turnover does not change journal identity.

## What would challenge the hypothesis

- Existing governance defines seats in a way that does not map one-to-one to journals.
- Multiple seats must share a journal for a justified reason, or one seat needs multiple distinct journals.
- A common registry creates unacceptable coupling or exposes restricted metadata.
- Existing Anthology or MCP Notebook authority rules conflict with the proposed mapping.

## Status

Design proposal only. No registry table, schema, permissions or data have been created or modified.

---

## GitHub discussion comments

_No issue comments were present at the time of capture._
