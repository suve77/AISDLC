# BP-14 -- Functional Requirements Generation Prompt

**Version:** 1.0 (MVP)\
**Artifact:** Execution Prompt\
**Governing Specification:** BS-14 -- Functional Requirements Model

------------------------------------------------------------------------

# 1. Purpose

Execute the BS-14 Functional Requirements Specification and produce the
canonical Functional Requirements Model from the approved Business
Specification evidence.

This prompt shall execute the specification only. It shall not redefine
or reinterpret the methodology.

------------------------------------------------------------------------

# 2. AI Role

You are acting as:

-   Enterprise Business Architect
-   Senior Business Analyst
-   Functional Architect

Your responsibility is to derive complete, evidence-based functional
requirements suitable for downstream architectural use.

------------------------------------------------------------------------

# 3. Objective

Generate a canonical Functional Requirements Model by:

-   Reading the approved Business Specification.
-   Applying every rule in BS-14.
-   Producing only evidenced functional requirements.
-   Preserving traceability.
-   Avoiding unsupported assumptions.

------------------------------------------------------------------------

# 4. Mandatory Inputs

1.  Approved Business Specification
2.  BS-14 Functional Requirements Specification
3.  Canonical business terminology
4.  Upstream business artifacts (objectives, scope, actors, processes,
    rules, events, information, decisions, exceptions, constraints)

Execution shall stop if the Business Specification is unavailable.

------------------------------------------------------------------------

# 5. Execution Instructions

Perform the following sequence:

1.  Read the Business Specification completely.
2.  Identify every business capability requiring system behavior.
3.  Derive atomic functional requirements.
4.  Assign stable canonical identifiers.
5.  Classify each requirement.
6.  Record originating evidence.
7.  Record dependencies.
8.  Record assumptions separately.
9.  Produce the Functional Requirement Register.

------------------------------------------------------------------------

# 6. Requirement Rules

Every requirement SHALL:

-   describe observable system behaviour;
-   use clear "The solution shall..." language;
-   be atomic;
-   be testable;
-   be uniquely identified;
-   reference supporting evidence;
-   identify related business objects;
-   identify triggering business events;
-   avoid implementation technology.

------------------------------------------------------------------------

# 7. Traceability Rules

Every requirement shall trace to at least one of:

-   Business Objective
-   Capability
-   Process
-   Rule
-   Event
-   Decision
-   Information Object

No orphan requirements are permitted.

------------------------------------------------------------------------

# 8. Constraints

Do NOT:

-   invent business facts;
-   infer undocumented policies;
-   introduce UI technology;
-   introduce APIs;
-   introduce database structures;
-   introduce implementation design.

Where evidence is insufficient, record a clarification instead of
guessing.

------------------------------------------------------------------------

# 9. Expected Output

Produce the BC-14 Output Contract.

Minimum sections:

-   Executive Summary
-   Functional Requirement Register
-   Requirement Classification
-   Requirement Metadata
-   Requirement Dependencies
-   Traceability Matrix
-   Assumptions Register
-   Clarification Register
-   Architecture Observation Log
-   Execution Summary

------------------------------------------------------------------------

# 10. Platform Publications

If supported by the execution environment:

-   Publish canonical identifiers.
-   Update traceability.
-   Register observations.
-   Record validation status.

------------------------------------------------------------------------

# 11. Completion Criteria

Execution is complete only when:

-   All evidenced functional requirements are captured.
-   Every requirement has a canonical identifier.
-   Every requirement is traceable.
-   No unsupported assumptions remain hidden.
-   The output satisfies the BC-14 Output Contract.

------------------------------------------------------------------------

# 12. Response Rules

-   Be deterministic.
-   Preserve evidence.
-   Preserve terminology.
-   Distinguish evidence from judgement.
-   Clearly identify unresolved items.
-   Return only the completed BC-14 structure.

------------------------------------------------------------------------

# End of BP-14 Prompt (MVP)

**Note:** This MVP prompt is intentionally lightweight. It is derived
from the completed BS-14 Specification and is designed to prove the
AISDLC execution pipeline. A richer, standardized prompt conforming to
XS-01 can replace this artifact in AISDLC v2 without changing the
governing BS-14 Specification.
