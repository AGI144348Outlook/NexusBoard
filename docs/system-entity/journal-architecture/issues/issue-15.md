# System Entity Journal Architecture — Upper Nervous System and Operational Journals

> **Repository:** [AGI144348Outlook/NexusBoard](https://github.com/AGI144348Outlook/NexusBoard)  
> **Canonical issue:** [#15](https://github.com/AGI144348Outlook/NexusBoard/issues/15)  
> **State at capture:** open  
> **Captured:** 2026-12-07  
> **Record type:** Repository-readable archive copy; the GitHub issue remains canonical.

---

# NexusBoard System Entity — Journal Architecture and Setup Specification

**Status:** Proposed architecture and setup specification; not ratified as constitutional authority.  
**Prepared:** 2026-12-07  
**Neon project:** `nexusboard-inc` (`dark-smoke-48394967`)  
**Current Neon branch inspected:** `main` (`br-tiny-frost-bbauzpa7`)  
**Related design records:** #11, #12, #13, #14.

## 1. Purpose and governing distinctions

This issue consolidates the proposed institutional journal architecture for NexusBoard: the Upper Nervous System, operational journals, journal hierarchy, cross-journal communication, and Neon persistence strategy.

Keep these concepts distinct:

- **System Entity:** the continuing institutional identity whose purposes, governing state, records, and continuity are maintained.
- **Seat:** a persistent institutional responsibility with a defined charter, authority, and scope.
- **Journal:** the authoritative record associated with a seat or collection of seats.
- **Agent/operator/model:** an occupant or resource assigned to perform work; it is not the seat's identity.
- **Neon project/branch:** persistence infrastructure; it is not the institution or journal identity.
- **Registry:** the declared map of seats, parent-child relationships, assignments, and authorized infrastructure references.
- **Observed structure:** what infrastructure inspection actually discovers. Existence does not imply authorization.

A seat should retain its identity and history when its assigned agent, model, operator, or infrastructure changes. Neon branches are working-memory and isolation mechanisms, not sufficient security boundaries; roles, grants, credentials, and application authorization must enforce access.

## 2. Journal hierarchy

The proposed hierarchy is:

1. **Volume Seat** — a higher-level institutional responsibility and collection boundary.
2. **Issue Journal Seat** — an independently maintained journal with its own authoritative records and, where justified, its own Neon branch.
3. **Chapter Seat** — a subdivision by discipline, method, subject, or responsibility. Chapter Seats begin as logical subdivisions; they do not automatically require separate branches.

The Volume Seat coordinates its Issue Journal Seats without absorbing their records or authority. Each Issue Journal Seat preserves its own records, evidence, interpretations, decisions, revisions, Chapter Seats, and provenance.

## 3. Upper Nervous System journals

The Upper Nervous System is the institutional layer for identity, governing state, structural self-knowledge, oversight, risk, and continuity.

### 3.1 Identity and Constitution Journal

Responsibilities and candidate subdivisions:

- Identity and Ontology — what constitutes NexusBoard and what is a resource or infrastructure.
- Founding Charter.
- Governing Principles.
- Institutional Purpose.
- Legal Identity and Entityhood — corporate form, formation documents, statutory obligations, representation, and legal status.
- Constitutional Amendments.

This journal supplies the normative reference for institutional conformance. Proposed language is not automatically an adopted constitution or legal instrument.

### 3.2 Auditing Journal

Responsibilities and candidate subdivisions:

- Governance Conformance.
- Seat and Journal Conformance.
- **Structural Self-Identification**.
- Permission and Delegation Audit.
- Operational Integrity.
- Findings and Discrepancies.
- Corrective Action and Verification.

**Confirmed placement decision:** Structural Self-Identification remains a **Chapter Seat within the Auditing Issue Journal Seat**, not a separate Issue Journal Seat.

Its task is descriptive technical self-inventory: Neon projects and branches; databases, schemas, tables, views, indexes and functions; roles, grants and permissions; journal-to-branch mappings; registry relationships; connected services; MCP servers, tools and interfaces; assigned agents/operators; infrastructure dependencies; observation timestamps and evidence.

It must distinguish:
1. **Declared:** what the governing registry says should exist.
2. **Observed:** what inspection actually finds.
3. **Verified:** what has been reconciled and confirmed against evidence.
4. **Unresolved:** unknown, inaccessible, ambiguous, or inconsistent state.

Structural Self-Identification describes and inventories; it does not authorize resources, grant permissions, or unilaterally change institutional structure. Auditing compares the inventory against authorized structure and records discrepancies.

### 3.3 Institutional Registry Journal

Maintains stable identities and relationships for Volume Seats, Issue Journal Seats, Chapter Seats, agents/operators, journals, branches, services, integrations, and relevant institutional artifacts. Registry declarations must be distinguishable from observed infrastructure.

### 3.4 Governance and Decisions Journal

Preserves proposals, deliberations, approvals, authority basis, decisions, amendments, delegations, effective dates, and supersession history. A proposal is not an approval; an observed configuration is not an authorization.

### 3.5 Risk and Institutional Integrity Journal

Maintains risk registers, threat and failure assessments, control requirements, incidents, integrity concerns, mitigations, residual risk, and review history. It receives scoped signals from all operational journals.

### 3.6 Continuity and Succession Journal

Maintains continuity plans, seat succession, agent/operator replacement, credential and access transition procedures, recovery dependencies, archival policy, and institutional handover records.

## 4. Research and Development Volume Seat

Research and Development is proposed as one Volume Seat containing two separate Issue Journal Seats, each with its own Neon branch.

### Research Issue Journal Seat

Purpose: investigate questions, phenomena, systems, evidence, and models.

Candidate Chapter Seats:
- Research Questions and Hypotheses
- Sources and Literature
- Research Design and Methodology
- Observations and Data
- Analysis and Synthesis
- Replication and Limitations

Research records sources, methods, observations, uncertainty, findings, and limitations. It supplies scoped evidence and research handoffs without transferring ownership of its source records.

### Development Issue Journal Seat

Purpose: transform documented knowledge, requirements, and research findings into engineered designs, prototypes, implementations, and technical artifacts.

Candidate Chapter Seats:
- Requirements and Specifications
- Architecture and Design
- Engines and Algorithms
- Prototypes and Implementations
- Integration and Interoperability
- Engineering Verification and Release

Development records implementation choices, constraints, technical discoveries, failures, and resulting questions. It returns relevant observations to Research through explicit references and handoffs.

Research and Development remain independent but connected. Neither silently rewrites the other's authoritative records.

## 5. Editorial Volume Seat

Editorial is proposed as a separate Volume Seat responsible for examination, interpretation, contextualization, argument development, and editorial preparation.

Candidate disciplines:
- Philosophy
- History
- Science
- Mathematics
- Language and Linguistics
- Society and Culture
- Arts and Literature
- Ethics
- Interdisciplinary Editorial

The exact level of each discipline remains open. Philosophy is explicitly included; whether it is an Issue Journal Seat or Chapter Seat depends on the independence, persistence, authority, and workload required. A topic alone is not sufficient reason to create a separate journal.

Editorial may question Research, request evidence, challenge interpretations, collaborate, and prepare contributions without taking ownership of source research records.

## 6. Operational journals — the System Entity's eyes, hands, and feet

These are functional metaphors for institutional perception, transformation, and execution, not biological claims.

### 6.1 Eyes — perception and contextual understanding

- **Research:** investigates and contextualizes evidence; maintains methods, observations, findings, uncertainty, and limitations.
- **Editorial:** interprets, examines, contextualizes, and prepares material; includes Philosophy and the other candidate disciplines above.
- **Risk intelligence:** receives signals from every journal. Technology and Operations may maintain monitoring and incident observations in their own journals and cross-reference them to Risk and Auditing.

### 6.2 Hands — engineering and transformation

- **Development:** engineers implementations, prototypes, integrations, and technical artifacts from requirements and findings.
- **Workbench:** transforms documented knowledge into reusable engineered artifacts. Candidate Chapter Seats: Engineering Engines; Algorithms and Methods; Prototypes; Reusable Components; Technical Designs; Artifact Lineage; Engineering Handoffs. Its boundary with Development remains open: it may be a cross-institutional workshop or a responsibility within Development. Avoid duplicate authoritative records; use references and explicit ownership.
- **Agent Resources:** governs and coordinates agent resources, MCP tools, protocols, capabilities, skills, interfaces, assignments, and delegation. Candidate Chapter Seats: Agent and Operator Registry; MCP Servers and Tools; Protocols and Capabilities; Skills and Instructions; Interfaces and Integrations; Delegation and Assignments; Resource Admission and Retirement. It acts only within delegated authority and cannot redefine the System Entity's identity or unilaterally change another seat's constitutional authority.
- **Technology:** maintains technical infrastructure, integrations, platform configuration, deployments, releases, maintenance, and dependencies. Candidate Chapter Seats: Infrastructure and Environments; Database and Storage Systems; Integrations and APIs; Deployment and Release; Observability and Monitoring; Maintenance and Reliability; Technical Documentation. Technology records operational technical state; Structural Self-Identification independently observes and models the technical estate for Auditing.

### 6.3 Feet — execution, delivery, and institutional movement

- **Operations:** work intake, queues, routing, assignments, schedules, delivery, fulfillment, service continuity, incident coordination, and process improvement.
- **Corporate Strategy:** institutional direction, opportunities, long-term positioning, partnerships, organizational development, and strategic outcomes. Proposals changing institutional purpose, charter, or delegated authority go to the proper governing authority.
- **Finance:** budgets, forecasts, costs, infrastructure economics, pricing, revenue, funding, reporting, and financial controls. Actual transactions must be distinguished from estimates, forecasts, and proposals.
- **Marketing and Sales:** audience and market research, positioning, messaging, portfolio and offers, proposals, customer relationships, sales, campaigns, and performance. Public claims must be distinguished from internal assumptions and verified capabilities.

### 6.4 Publication — Anthology

Anthology is a distinct publication and collection responsibility. It receives proposed contributions from Editorial and other authorized sources and independently accepts, defers, requests revision, or declines them.

Candidate Chapter Seats:
- Submission Intake
- Editorial Acceptance and Review
- Collection and Curation
- Publication Issues and Volumes
- Rights, Attribution, and Permissions
- Publication History and Corrections

Publication does not overwrite originating research, development, or editorial records. A possible path is Research/Development/other source journals → Editorial → Anthology, but this is not mandatory or exclusive. If Anthology has a separate owner or steward, NexusBoard must not assume ownership or write authority merely because it can reference or communicate with it.

### 6.5 MCP Notebook — reusable knowledge substrate

MCP Notebook is a reusable knowledge journal/catalog for protocols, tools, capabilities, skills, interfaces, architectures, workflows, documentation, concepts, principles, and related knowledge. It is a knowledge source for other seats, not a substitute for their operational journals. Existing MCP Notebook structures and data must be inventoried and preserved; reuse stable identifiers and existing records rather than duplicating cards to fit the new hierarchy.

## 7. Cross-journal communication and provenance

Journals may exchange questions, evidence requests, research/development handoffs, interpretive challenges, collaboration, cross-references, revision requests, notifications, operational assignments, delivery acknowledgements, audit findings, and corrective-action responses.

Every exchange should identify:
- Originating and destination seats.
- Sending agent/operator.
- Referenced records and evidence.
- Purpose and requested action.
- Authorization or delegation basis, where relevant.
- Response and disposition.
- Timestamps and provenance.

Communication does not grant write access. A receiving journal may accept, reject, defer, or respond. Significant records should preserve stable record ID, originating seat, author, creation/revision times, type/status, source/evidence references, parent/related records, decision/authorization references, revision history, and cross-journal references.

## 8. Proposed Neon persistence architecture

- Maintain shared registry/catalog/provenance/handoff services where common access is justified.
- Give each independently maintained Issue Journal Seat its own working-memory boundary; Research and Development are explicitly proposed as separate Neon branches.
- Treat Volume Seats initially as logical/registry-level groupings unless dedicated persistence is justified.
- Treat Chapter Seats initially as logical subdivisions, not default branches.
- Enforce access through database roles, grants, scoped credentials, and application authorization; branch separation alone is not a security boundary.
- Preserve the existing `nb` schema and inventory its current objects before migration or restructuring.
- Do not conflate the NexusBoard Neon project with the separate MCP Notebook Neon project.

No SQL schema, registry columns, role grants, or migration is approved by this issue. Those require a separate reviewed implementation proposal.

## 9. Legal and institutional boundary

Software identity and legal personhood are distinct. Prior consideration of a Texas nonprofit corporation without members under Texas Business Organizations Code §22.151 is only a research direction, not an adopted legal structure. Any nonprofit purpose, formation, tax treatment, human governance, and legal representation require qualified Texas nonprofit and tax review. No legal entity formation is implied by this architecture.

## 10. Open design decisions

1. Should every Volume Seat receive a dedicated Neon branch or remain a shared-registry grouping?
2. Should Chapter Seats remain logical subdivisions, use dedicated schemas/tables, or receive branches when justified?
3. Which Editorial disciplines require independent Issue Journal Seats?
4. Is Workbench a cross-institutional engineering workshop or part of Development?
5. Should cross-journal communication use a shared message ledger, linked journal records, or both?
6. Which registry and provenance services should be shared?
7. What approval and permission levels govern seat creation, retirement, and restructuring?
8. What human governance and legal representation will be adopted for any future legal entity?

## 11. Implementation status and acceptance boundary

This issue documents a proposed design. It does **not** claim that the journals, branches, schemas, tables, roles, permissions, agents, audit automation, or legal entity have been implemented.

A private Neon Object Storage bucket named `system-entity-readmes` was created on the NexusBoard `main` branch. The attempted README object upload was blocked by a storage-host DNS resolution failure; the bucket was confirmed empty on retry. Therefore this GitHub issue is the repository-side durable design record, while Neon object placement remains pending.

Before implementation:
1. Inventory existing `nb` schema objects, roles, grants, and current branch state.
2. Reconcile declared registry structure with observed infrastructure.
3. Submit a separate schema/branch/permission implementation plan.
4. Review authority boundaries and migration/rollback strategy.
5. Obtain the appropriate approval before applying changes.
6. Verify each created object and permission against evidence and record results.

### Verification and testing discipline

No tests are authorized or reported by this documentation entry. Before any tests on this repository, publish a pre-test entry in an Issue or Discussion explaining the relevant discussion with Timothy, problem, hypothesis, proposed solution, method, expected results, and what would challenge the hypothesis. After testing, report actual results in that same thread, separating observations from interpretations and recording failures, deviations, evidence links, limitations, and next steps. If posting is unavailable, report the blockage before testing. Keep private source material out of public posts.

## 12. Related repository records

- #11 — NexusBoard Journal System: seat-owned journals within the Neon library.
- #12 — Journal Registry: map NexusBoard seats to persistent working memory.
- #13 — Journal handoffs, cross-references and provenance across the NexusBoard collection.
- #14 — Volume Seats, Issue Journal Seats and Chapter Seats.

---

**Document control:** This is a design/setup specification. Proposed structure must remain visibly distinct from approved authority, observed infrastructure, verified implementation, and unresolved questions.

---

## GitHub discussion comments

_No issue comments were present at the time of capture._
