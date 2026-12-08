# [ARCHITECTURE] Volume Seats, Issue Journal Seats and Chapter Seats

> **Repository:** [AGI144348Outlook/NexusBoard](https://github.com/AGI144348Outlook/NexusBoard)  
> **Canonical issue:** [#14](https://github.com/AGI144348Outlook/NexusBoard/issues/14)  
> **State at capture:** open  
> **Captured:** 2026-12-07  
> **Record type:** Repository-readable archive copy; the GitHub issue remains canonical.

---

## Discussion with Timothy — 7 December 2026

Timothy refined the NexusBoard Journal System: Research & Development should be a **Volume Seat** containing two separate Neon branch **Issue Journal Seats**—Research and Development—each with its own subdivisional **Chapter Seats**. The Editorial collection should also be a Volume Seat containing Philosophy and other editorial seats. Research and Editorial may communicate and collaborate without merging their journals.

## 1. Three-level journal hierarchy

**NexusBoard System Entity → Volume Seat → Issue Journal Seats → Chapter Seats**

- **Volume Seat:** higher-level institutional responsibility and collection boundary.
- **Issue Journal Seat:** distinct journal identity, represented by its own Neon branch.
- **Chapter Seat:** a bounded subdivision within an Issue Journal Seat.
- **Agent/operator:** an assigned occupant serving a seat; it is not the seat itself.

A Neon branch provides a distinct storage/working location. A branch alone does not enforce authorization; database roles, grants and server-side controls must do that.

## 2. Research & Development Volume Seat

The Research & Development Volume Seat contains two distinct Issue Journal Seats:

1. **Research** — its own Neon branch and journal identity.
2. **Development** — its own Neon branch and journal identity.

Each Issue Journal Seat has its own Chapter Seats. The chapter inventory is deliberately left open until each seat's charter and work scope are defined.

This arrangement keeps research and development separately accountable while grouping them within one Volume Seat.

## 3. Editorial Volume Seat

Editorial is a Volume Seat containing multiple editorial Issue Journal Seats and/or Chapter Seats.

**Philosophy** is explicitly included within the Editorial volume as a seat/domain, alongside other editorial disciplines to be identified. It is not automatically a separate top-level corporate division. The precise placement—Issue Journal Seat or Chapter Seat—should be determined when the Editorial volume is decomposed.

The existing Anthology remains a separate publication/collection responsibility. Editorial prepares and submits contributions; it does not thereby acquire Anthology's authority or ownership.

## 4. Communication between Research and Editorial

Research and Editorial may communicate, exchange scoped work, cite one another's records, ask questions, challenge interpretations and collaborate.

Example reciprocal cycle:
1. A Research Chapter Seat records a finding, sources, method, observations and uncertainty in the Research branch.
2. Research sends a scoped, provenance-bearing handoff to an appropriate Editorial seat, such as Philosophy.
3. Editorial reviews the material, develops interpretations, asks questions or requests further evidence.
4. Those questions may return to Research for investigation.
5. Editorial may prepare a contribution for the Anthology's independent intake and acceptance process.

Communication does not merge branches, transfer ownership of source records or grant new authority. Each seat preserves its own decisions, interpretations, responses and provenance.

## 5. Candidate registry model

The registry should be able to represent:
- `volume_seat_id`, `issue_journal_seat_id`, `chapter_seat_id`;
- parent/child seat relationships and seat level;
- journal identity, charter and scope at each level;
- Neon project, branch and storage references;
- seat status and versioned assignments;
- read/write and cross-journal communication policies;
- handoff references, provenance and audit history.

These are conceptual registry fields, not an approved database schema or migration.

## 6. What remains open

- Chapter Seat inventories for Research and Development.
- The exact Issue Journal / Chapter Seat decomposition of Editorial.
- Additional Editorial disciplines beyond Philosophy.
- Official seat identifiers and charters.
- Whether every planned seat is provisioned from the outset or created as activated.
- Neon branch topology and the actual permission model.
- The formal handoff contract and communication policy.

## 7. Related issues

- #11 — NexusBoard Journal System: seat-owned journals within the Neon library.
- #12 — Journal Registry: map NexusBoard seats to persistent working memory.
- #13 — Journal handoffs, cross-references and provenance across the collection.

## Status and boundaries

This is an architecture/documentation refinement only. No Neon branches, schemas, tables, permissions, chapter seats, agents or communication workflows have been provisioned or modified. No repository tests or deployments have been run. The hierarchy and mappings remain proposed pending governance review.

---

## GitHub discussion comments

_No issue comments were present at the time of capture._
