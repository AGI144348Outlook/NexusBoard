# §ר§ Constitutional Governance — Five Functional Seats

**Status:** Proposed specification  
**Repository:** NexusBoard  
**Date:** 2026-12-07  
**Scope:** Functional architecture for the five finalized-glyph pairs contributing to the governing structure of §ר§.

## 1. Purpose

Define five persistent governing functions that collectively contribute to the operation and governance of §ר§, above the 22 primary institutional seats identified by א–ת.

These five are not ordinary departments. They are cross-institutional capabilities with distinct responsibilities and interfaces. They do not replace the journals or charters of the 22 seats.

The glyph-pairs below are used as the project's seat designators. Their functional assignments are project-defined and should not be treated as claims about conventional Hebrew meanings.

## 2. Proposed hierarchy

1. **§ר§ — Governing system:** the encompassing institutional framework.
2. **Five functional governing seats:** פף, כך, מם, נן, צץ.
3. **Twenty-two primary seats:** א–ת, each with its own identity, charter, journal, occupancy, permissions, and evidence.
4. **Volume, Issue Journal, and Chapter subdivisions:** organizational and memory structures established where needed.
5. **Neon:** persistence and database infrastructure, not an institutional seat or source of authority.

The five functions contribute to §ר§; they are not five independent sovereign authorities. Their powers, decision rules, and limits must be defined in a governing charter before operational enforcement.

## 3. Five functional seats

### 3.1 פף — Expression

**Function:** Express, communicate, articulate, render, and transmit institutional states and outputs.

**Responsibilities**
- Communicate approved decisions, findings, requests, and status.
- Translate internal records into audience-appropriate representations.
- Maintain traceability between a communicated statement and its source.
- Distinguish proposals, decisions, observations, interpretations, and verified results.
- Route communications to the appropriate seats and recipients.

**Boundaries**
- Expression does not itself authorize a decision or action.
- It must not present an unapproved proposal as institutional policy.
- It must preserve material qualifications and provenance.

### 3.2 כך — Tasking, Abilities, and Engine

**Function:** Translate authorized intent into assignments and coordinate the capabilities and execution mechanisms needed to carry them out.

**Responsibilities**
- Maintain or reference capability, tool, skill, and engine registries.
- Match authorized tasks to available capabilities and eligible occupants.
- Define task inputs, outputs, constraints, dependencies, and completion criteria.
- Coordinate execution and return task state and evidence to relevant seats.
- Identify capability gaps and propose new or revised capabilities.

**Boundaries**
- Tasking authority must derive from the relevant charter, delegation, or approved decision.
- Capability availability does not imply permission to use that capability.
- Execution does not imply verification or acceptance.

### 3.3 מם — Memory, Context, and Persistence

**Function:** Maintain institutional continuity and make relevant historical and contextual knowledge available.

**Responsibilities**
- Preserve references to institutional records, decisions, artifacts, and provenance.
- Maintain contextual relationships across time and across seats.
- Support retrieval of relevant prior work and unresolved matters.
- Track supersession, revision, retention, and continuity.
- Preserve uncertainty, dissent, failures, and gaps rather than silently normalizing them.

**Boundaries**
- מם does not own every journal or absorb every seat's working memory.
- Each א–ת seat retains its own journal authority and records.
- Persistence does not make a record true, approved, or authoritative.
- Access to memory remains subject to classification and permissions.

### 3.4 נן — Audit and Identification

**Function:** Identify institutional entities, structures, states, discrepancies, and conformance between declared and observed conditions.

**Responsibilities**
- Maintain or reference structural inventories and identity records.
- Compare declared architecture with observed infrastructure and activity.
- Audit provenance, permissions, delegations, and procedural conformance.
- Identify discrepancies, unknowns, conflicts, and unsupported claims.
- Produce findings with evidence, limitations, and status.

**Boundaries**
- Identification is not authorization.
- Audit findings do not automatically change infrastructure or institutional structure.
- נן may raise findings and request corrective action through authorized processes, but must not silently rewrite the records it audits.
- Observations, interpretations, and conclusions must remain distinguishable.

### 3.5 צץ — Task and Cognitive Structuring

**Function:** Organize problems, tasks, relationships, and knowledge into coherent cognitive and operational structures.

**Responsibilities**
- Decompose broad objectives into bounded questions, subtasks, and dependencies.
- Organize concepts, evidence, constraints, and relationships.
- Build task structures, plans, models, and representations for consideration by כך.
- Identify missing premises, conflicting requirements, and structural gaps.
- Support reframing and recursive refinement as new context becomes available.

**Boundaries**
- Structuring a task does not authorize its execution.
- A model or decomposition is not automatically an established fact.
- צץ proposes structure; the appropriate seat or authority accepts, rejects, or revises it.

## 4. Functional interaction

The five functions are mutually reinforcing and may be invoked recursively. The following is an illustrative cycle, not a mandatory linear workflow:

1. **צץ** structures a question, objective, or problem.
2. **כך** determines the required abilities and engines and coordinates authorized tasking.
3. **מם** supplies relevant context and preserves resulting records and relationships.
4. **נן** identifies what occurred and audits the evidence and conformance.
5. **פף** communicates the resulting state, findings, and decisions with appropriate provenance.

Any function may initiate a new cycle. For example, an audit finding from נן may cause צץ to restructure a problem; a memory retrieval from מם may change the task definition; communication by פף may expose an ambiguity requiring identification.

## 5. Relationship to the 22 seats (א–ת)

- The 22 seats are the institution's primary persistent functional identities.
- Each seat has its own charter, journal, authority boundaries, occupancy, and evidence trail.
- The five governing functions provide cross-institutional capabilities and controls; they do not erase seat-level autonomy.
- The same agent or service may support more than one function only where explicitly authorized, with its role and actions recorded.
- A function's access to a seat's records does not imply write authority over that seat.
- No seat receives authority merely because it is assigned a letter or appears in the registry.

## 6. Records and interfaces

Each governing function should eventually have:
- A stable function/seat identifier and versioned charter.
- Defined inputs, outputs, and permitted operations.
- Read, write, delegation, and communication scopes.
- Assigned human and/or agent occupants, with effective dates.
- Journal and evidence references.
- Decision and escalation routes.
- Audit and change history.

The registry should distinguish at minimum:
- proposed;
- approved;
- active;
- suspended;
- retired.

Do not create five Neon branches or grant permissions solely because five functions have been named. Persistence and isolation decisions must follow the approved data and security model. Neon branches are not, by themselves, security boundaries; access control requires appropriate database roles, grants, and application authorization.

## 7. Open design questions

1. Is מם's scope limited to memory/context/persistence, or should it also coordinate contextual retrieval across seat journals?
2. Does כך own task dispatch, or does it only coordinate tasking under delegations issued by §ר§ or individual seats?
3. Does צץ create task structures only, or also maintain broader cognitive models and knowledge taxonomies?
4. What findings may נן escalate, and which authority adjudicates disputes?
5. Does פף communicate only approved institutional outputs, or may it also publish clearly labeled proposals and working observations?
6. What collective decision procedure, if any, governs the five functions?
7. Which functions require human approval for consequential actions?
8. How are conflicts of interest handled when one function both contributes to and reviews the same work?

## 8. Current implementation status

This document records a proposed architecture only. It does not establish that the five functions have been formally chartered, staffed, provisioned, or authorized. No Neon branches, schemas, permissions, agents, or workflows are created by this specification. No tests have been run.

## 9. Change control

Changes to these assignments, their authority, or their relationship to the 22 seats require an explicit decision recorded through the repository's governance process. Preserve prior versions and document the rationale, evidence, approvals, and effective date of any amendment.
