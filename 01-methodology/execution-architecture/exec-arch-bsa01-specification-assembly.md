# BSA-01 — Business Specification Assembly Package

---

# Part A — BP-BSA-01: Assembly Prompt

*Adopted from ChatGPT's proposal, essentially as given — it's well-constructed and directly addresses known failure modes from this engagement.*

## Execution Rules
1. Load the approved Business Specification template.
2. Load all approved BO-01 through BO-21 outputs, in full — never from summary.
3. Load PKH and governance outputs (BS-20, BS-21).
4. Populate every template section.
5. Preserve source status exactly — never invent a more confident status than the source states.
6. Never invent missing content.
7. Mark unsupported sections as Unavailable or Partial, with the specific reason named.
8. **Carry BS-20/BS-21 freeze and certification statuses exactly** — this stage does not reassess Certification Deferred.
9. **Avoid replacing detailed canonical registers with unsupported summaries** — where BC-BSA-01 specifies Direct Content for a section, a one-sentence count is not a substitute for the actual register.

---

# Part B — BC-BSA-01: Business Specification Output Contract

*The section-by-section contract — for each of the master template's 22 sections: source, mandatory contents, and whether Direct Content, Derived Summary, or Unavailable is permitted.*

| # | Section | Source | Content Permission | Mandatory Contents |
|---|---|---|---|---|
| — | Document Information | BS-01, BS-21 | Direct | All fields, Pending marked explicitly where unconfirmed |
| 1 | Executive Summary | BS-01 | Direct | Purpose, Objectives, Success Criteria — including the quantification gap |
| 2 | Scope | BS-02, BS-20 | Direct (In/Out Scope); Derived Summary permitted (Assumptions, Dependencies) | Cross-referenced to DR-0002/0003/0004 |
| 3 | Business Context | BS-01, 06, 15, 17 | Derived Summary permitted | Narrative synthesis is appropriate here by the template's own design |
| 4 | Personas | BS-03, BS-16 | **Direct** | Confirmed vs. unconfirmed participation table — already thin; further summarizing loses information |
| 5 | Feature Overview | BS-05, BS-17 | Direct | Named features/services, not just a count |
| 6 | Business Rules | BS-07 | **Direct Content Required** | **All 12 rules, ID/Statement/Status — this is BS-07's own canonical register; summarizing it violates BP-BSA-01 Rule 9** |
| 7 | Functional Requirements | BS-14 | **Direct Content Required** | **All 22 requirements, at minimum ID/Name/Statement/Classification/MoSCoW/Evidence** |
| 8 | User Flows | BS-16 | Direct | Actual flow steps |
| 9 | Use Cases | BS-16 | Direct | Full UC register |
| 10 | Screen Specifications | None | Unavailable | No Solution Architecture phase exists |
| 11 | Validation Rules | BS-07, BS-16 | Derived Summary permitted | Source is genuinely thin (2 rules) — must name them explicitly |
| 12 | Reports | BS-15–18, 20 | Unavailable, with full citation | FC-005 finding cited by stage |
| 13 | Notifications | BS-17 | Direct | BSVC-002's realized notification |
| 14 | Security Requirements | BS-19, BS-07 | Direct | State the Missing finding plainly |
| 15 | Non-Functional Requirements | BS-19 | **Direct Content Required** | **The 1 registered NFR in full, AND all 14 excluded categories named individually — not just counted** |
| 16 | Integrations | BS-05 | Derived Summary permitted | Genuinely conceptual-only |
| 17 | Data Requirements | BS-09, BS-17 | **Direct Content Required** | **All 13 information objects named, not just counted** |
| 18 | Acceptance Criteria | BS-16 | Derived Summary permitted | Postconditions as proxy, explicitly flagged as not formal Given/When/Then |
| 19 | Risks | BS-20 | Direct for Critical/High items | At minimum the 2 Critical + high-severity items named individually |
| 20 | Open Issues | BS-20 | Direct (7 Decisions); Derived Summary permitted (50 clarifications) | Full Decision table mandatory |
| 21 | Traceability Matrix | BS-18 | **Direct Content Required** | Full 6-objective realization table |
| 22 | Appendices | BS-04, all | Either | — |

---

# Part C — BV-BSA-01: Independent Validator

1. Confirm every template section exists.
2. Confirm no supported section is incorrectly marked Unavailable.
3. Confirm no Unavailable section contains invented content.
4. **Confirm every count stated in prose matches the actual number of items listed or the canonical source** — a stated count and an enumerated list must agree with each other and with the source.
5. Confirm identifiers are preserved exactly.
6. Confirm freeze/certification status agrees with BS-20 and BS-21 verbatim.
7. Confirm unresolved gaps remain visible, not smoothed over.
8. Confirm no contradiction exists between the assembled document and its cited sources.
9. **Confirm every section marked "Direct Content Required" in BC-BSA-01 actually contains the register, not a summary sentence describing the register.**

---

# Part D — BV-BSA-01 Executed Against the Existing Business-Specification-COMPLETE-v2.md

*Honest result, same discipline as every prior validation in this engagement.*

| Check | Result |
|---|---|
| All 22 sections present | Pass |
| No section incorrectly marked Unavailable | Pass — Screen Specifications and Reports are both genuinely, correctly Unavailable |
| No Unavailable section has invented content | Pass |
| **Counts match enumerated lists** | **Fail — Section 15 (NFR)** |
| Identifiers preserved | Pass |
| Freeze/certification status matches BS-20/21 | Pass |
| Unresolved gaps visible | Pass |
| No contradiction with sources | Pass |
| **Direct-Content-Required sections actually contain the register** | **Fail — Sections 6, 7, and 17** |

## Specific Findings

**Section 15 (NFR) — counting error.** The prose states "fourteen categories were evaluated and explicitly excluded," then lists only thirteen: Performance, Availability, Reliability, Security, Compliance, Auditability, Usability, Accessibility, Scalability, Maintainability, Recoverability, Retention, Monitoring. Cross-checked against BS-19's original fifteen categories minus the two covered by NFR-001's dual-classification (Privacy, Data Quality), the list should contain thirteen names — meaning **the count "fourteen" is the actual error**, inherited from BS-19's own framing of NFR-001 as covering "one of fifteen" categories (treating a dual-tagged entry as one coverage instance) without adjusting the stated exclusion count to match. This is a genuine internal contradiction between a stated number and its own enumerated list, exactly the kind of thing BV-BSA-01's Check 4 exists to catch.

**Section 6 (Business Rules) — condensation violation.** Reduced to one sentence ("Twelve canonical rules (BS-07), unchanged since original derivation") with no table. This is a real regression — the *first* Business Specification assembly pass, several turns ago, actually contained the full rule table. This second pass compressed it away while adding everything else. A direct violation of BP-BSA-01 Rule 9, caught by applying the same rule to my own recent work that I'd apply to anyone else's.

**Section 7 (Functional Requirements) — same violation.** Twenty-two requirements reduced to two sentences. Same regression pattern as Section 6.

**Section 17 (Data Requirements) — same violation.** Thirteen information objects reduced to one sentence, none named.

**Overall: 6 of 9 checks Pass, 3 Fail.** This is not a clean result, and I'm not going to present it as one. The corrected, fully compliant version follows.
