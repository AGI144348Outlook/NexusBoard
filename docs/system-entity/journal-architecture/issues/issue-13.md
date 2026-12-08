# [WORKFLOW] Journal handoffs, cross-references and provenance across the NexusBoard collection

> **Repository:** [AGI144348Outlook/NexusBoard](https://github.com/AGI144348Outlook/NexusBoard)  
> **Canonical issue:** [#13](https://github.com/AGI144348Outlook/NexusBoard/issues/13)  
> **State at capture:** open  
> **Captured:** 2026-12-07  
> **Record type:** Repository-readable archive copy; the GitHub issue remains canonical.

---

## Discussion with Timothy — 7 December 2026

Timothy proposed a Workbench Journal where engines and other technical artifacts are engineered from the MCP Notebook Journal, within a larger collection of journals corresponding to NexusBoard Entity seats.

## Problem

A multi-journal library needs to support collaboration without collapsing the journals into one shared workspace. In particular, it must preserve the lineage between source knowledge, engineering work, verification, editorial interpretation and published material while respecting each seat's authority.

## Hypothesis

A typed handoff and provenance model can let journals exchange references and deliverables while keeping ownership, decisions and permissions local to the responsible seat.

## Proposed knowledge-to-output lifecycle

1. **MCP Notebook — understand:** capture and contextualize protocols, tools, capabilities, skills, architectures, concepts and source documentation.
2. **Workbench — engineer:** use selected MCP references to develop engines, algorithms, technical architectures, prototypes, implementations and design decisions.
3. **Verification — establish:** record methods, test conditions, observations, failures, limitations and evidence. Verification is proposed as a cross-cutting independent function unless governance establishes a dedicated seat/journal.
4. **Editorial — interpret:** investigate implications, compare sources, synthesize findings, fact-check and prepare candidate contributions.
5. **Anthology — preserve and publish:** accept, curate and preserve authorized contributions in collections, issues, chapters and volumes.

This is a conceptual workflow, not a claim that all five journals or handoffs are implemented. Workbench is an engineering transformation workspace, not simply another topic cabinet. Editorial submits to Anthology; it does not unilaterally publish into or govern Anthology.

## Handoff record (conceptual)

A journal-to-journal handoff should identify:
- handoff ID and timestamp;
- originating and receiving journal/seat;
- originating agent/operator and accountable authority;
- purpose and requested disposition;
- source journal/card/artifact references and immutable version identifiers;
- payload classification and handling restrictions;
- proposed output or artifact type;
- allowed actions and explicit exclusions;
- acceptance, refusal, deferral or return status;
- resulting artifact references and provenance links;
- review/approval references where required.

A handoff is a request or transfer of a scoped artifact, not an automatic transfer of authority.

## Provenance relationships

Preserve relationships such as:
- `derived_from`: engineering artifact references source MCP knowledge;
- `implemented_as`: design or specification references implementation revision;
- `verified_by`: artifact references verification record;
- `reviewed_by`: claim or draft references editorial review;
- `submitted_to` / `accepted_by`: contribution records the Anthology intake decision;
- `supersedes`: new version points to the prior version without erasing it;
- `disputes` / `qualifies`: dissent and limitations remain visible.

Keep source claims, observations, interpretations, proposals, decisions and verified outcomes distinguishable. A reference does not imply endorsement, acceptance or truth.

## Design principles

- Journals remain independently accountable and may have different access policies.
- Cross-journal links should be explicit, typed and revocable where access policy requires it.
- Information may be processed without being integrated into another journal.
- Do not duplicate restricted source content merely to create a cross-reference; use authorized summaries and pointers.
- Preserve dissent, failed attempts, unknowns and negative results.
- Verification should remain distinguishable from the team that produced the artifact.
- Publication is a governed acceptance decision, not an automatic result of editorial drafting.

## Expected result

A reviewer can trace a published item or engineered artifact back through its journal handoffs, source references, decisions, versions and verification evidence, while identifying which seat owned each step.

## What would challenge the hypothesis

- A required workflow cannot be represented without merging authority boundaries.
- A cross-journal reference leaks restricted content or metadata.
- A provenance link becomes ambiguous after version replacement or journal retirement.
- Editorial or Anthology governance requires a different intake/publication boundary.

## Scope and status

Documentation/design only. No code, Neon schema, data, access controls, workflows or automated handoffs have been implemented or tested.

---

## GitHub discussion comments

_No issue comments were present at the time of capture._
