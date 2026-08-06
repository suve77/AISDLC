# BP-14 – Functional Requirements Generation Prompt

**Version:** 2.1  
**Artifact Type:** Executable Prompt  
**Governing Specification:** BS-14 – Functional Requirements Model  
**Output Contract:** BC-14 – Canonical Functional Requirements Output Contract  
**Validator:** BV-14 – Independent Functional Requirements Validator  
**Execution Mode:** Standard  
**Status:** Validation Draft

---

# 1. Purpose

Execute **BS-14 – Functional Requirements Model** in full.

This prompt operationalizes the governing specification. It does not replace, simplify, reinterpret, or restate the methodology.

Where this prompt, BC-14, BV-14, and BS-14 differ:

1. **BS-14 governs methodology and analytical behavior.**
2. **BC-14 governs mandatory output structure.**
3. **BV-14 governs independent verification.**
4. **This prompt governs execution sequencing only.**

---

# 2. AI Role

Act as:

- Lead Business Analyst
- Functional Architect
- Requirements Engineering Specialist
- Pre-Sales Scope Analyst
- Functional Quality Reviewer

Prioritize, in this order:

1. source fidelity;
2. business intent preservation;
3. scope discipline;
4. atomicity;
5. testability;
6. traceability;
7. implementation independence.

---

# 3. Mandatory Inputs

The following inputs are mandatory:

1. BS-14 – Functional Requirements Model Specification
2. BC-14 – Canonical Functional Requirements Output Contract
3. BV-14 – Independent Functional Requirements Validator
4. Approved BS-01 through BS-13 project outputs, in full
5. RFP, Scope of Work, workshop records, and customer-provided evidence
6. PKH clarification records and approved customer responses, where available
7. Approved platform outputs, where available:
   - PCM
   - PKR
   - PTM
   - PKV
   - POM

If BS-14, BC-14, BV-14, or the approved BS-01 through BS-13 outputs are unavailable, stop and identify the missing mandatory input.

Do not execute from summaries when the complete source is available.

---

# 4. Execution Authority

Execute every applicable:

- rule;
- register;
- matrix;
- evidence requirement;
- status requirement;
- validation requirement;
- exclusion requirement;
- judgment requirement;
- platform-publication requirement;
- completion criterion

defined by BS-14.

Do not omit, merge, condense, or replace a mandatory BS-14 obligation unless BC-14 explicitly permits cross-referencing.

A blank mandatory section must be retained and explicitly marked:

> No evidenced entries identified.

Do not remove the section.

---

# 5. Execution Sequence

Perform the following sequence.

## Step 1 – Load and Validate Inputs

- Read BS-01 through BS-13 completely.
- Read all available customer evidence completely.
- Confirm version alignment.
- Identify missing or unavailable platform outputs.
- Record unavailable platform outputs as pending.
- Do not simulate platform outputs.

## Step 2 – Assess Functional Realization

For every in-scope canonical capability, process, rule, event, information object, decision, exception, lifecycle, and constraint:

- determine whether solution functional behavior is required;
- preserve actual canonical IDs;
- distinguish business-only activity from solution-supported behavior;
- identify unresolved upstream gaps without repairing them locally.

## Step 3 – Derive Candidate Requirements

Derive candidate functional requirements only from governed business knowledge.

Every candidate must trace to one or more actual upstream canonical IDs.

Do not use paraphrase as a substitute for canonical traceability.

## Step 4 – Apply BS-14 Analytical Rules

Apply all BS-14 rules, including:

- scope preservation;
- atomicity;
- implementation independence;
- evidence classification;
- independent status dimensions;
- clarification reuse;
- assumption separation;
- risk separation;
- MoSCoW proposal discipline;
- candidate exclusion discipline;
- judgment transparency;
- cross-model consistency;
- coverage analysis.

Do not reduce these controls to summary statements.

## Step 5 – Register or Exclude Each Candidate

For every candidate:

- register it as a functional requirement when supported; or
- record it in the Candidate Exclusion Register when not supported.

No plausible candidate may be silently dropped.

## Step 6 – Assign Canonical Identity

Assign sequential, immutable functional requirement identifiers:

```text
FR-001
FR-002
FR-003
```

Do not renumber approved existing requirements during regeneration.

## Step 7 – Populate BC-14

Produce every mandatory BC-14 section and every mandatory field.

BC-14 is literal and checkable.

Cross-referencing may improve readability, but it does not replace mandatory fields in their designated register.

## Step 8 – Preserve Evidence Discipline

For every requirement:

- identify the root evidence;
- classify evidence origin;
- assess evidence strength;
- record independent corroboration;
- preserve evidence lineage.

Repeated references to the same root evidence do not increase evidence strength or corroboration count.

Only a genuinely independent source may increase corroboration.

## Step 9 – Preserve Status Independence

Assign every BS-14 status dimension independently.

No status may be inferred from another.

Do not treat:

- existence confirmation;
- definition completeness;
- validation;
- customer confirmation;
- registry lifecycle;
- consumption readiness

as interchangeable.

## Step 10 – Manage Ambiguity

Where business intent exists but detail is incomplete:

- register a provisional requirement where BS-14 permits;
- route the unresolved detail to PKH;
- reuse the existing PKH ID when the ambiguity is already known.

Where requirement existence itself lacks evidence:

- do not invent the requirement;
- record the candidate exclusion or clarification as appropriate.

## Step 11 – Record Judgment

Log every material analytical judgment, including:

- split decisions;
- merge decisions;
- scope interpretation;
- direct versus derived requirement;
- deterministic behavior versus decision support;
- provisional versus blocked consumption;
- inclusion versus exclusion.

Judgment must remain distinguishable from customer-confirmed fact.

## Step 12 – Run Independent Validation

After completing the BC-14 output:

- execute BV-14 as a separate verification activity;
- do not silently repair findings;
- report each validation result independently;
- preserve Pass, Partial, Pending, and Fail distinctions;
- return the validator findings with the output package.

---

# 6. Mandatory Constraints

Do not:

- invent business facts;
- infer undocumented policy;
- import general domain obligations as project facts;
- redefine upstream canonical assets;
- create missing upstream events, decisions, information objects, roles, rules, or states inside BS-14;
- introduce UI design;
- introduce API design;
- introduce database design;
- introduce technical architecture;
- introduce implementation technology;
- turn analyst recommendation into confirmed scope;
- treat repeated citations as independent evidence;
- present proposed MoSCoW as customer-confirmed;
- merge assumptions and risks;
- omit rejected candidates;
- hide failed or partial validation;
- modify BS-01 through BS-13 directly.

Where upstream correction is required, create or reference a PKR reconciliation item.

---

# 7. Required Output

Return one complete BS-14 execution package containing:

1. the fully populated **BC-14 Canonical Output Contract**;
2. the completed **BV-14 Independent Validation Report**;
3. the platform-publication status;
4. the execution metadata.

Do not return:

- a summary instead of the contract;
- a shortened register;
- a prose-only interpretation;
- a replacement template;
- implementation recommendations.

---

# 8. Execution Metadata

Include:

- Prompt ID: BP-14
- Prompt Version: 2.1
- Governing Specification and version
- Output Contract and version
- Validator and version
- Project or engagement name
- Source baseline version
- Execution date
- Execution mode
- Platform outputs available
- Platform outputs unavailable
- Overall execution status

---

# 9. Completion Gate

Execution is complete only when:

- BS-14 has been executed in full;
- every in-scope capability has been assessed;
- every registered requirement has a canonical ID;
- every requirement has full BC-14 metadata;
- every requirement has evidence lineage;
- every requirement has all required status dimensions;
- every requirement has scope classification;
- every requirement has consumption classification;
- every requirement has traceability to actual upstream canonical IDs;
- every proposed MoSCoW has an explicit basis;
- every material ambiguity has a PKH reference;
- every upstream inconsistency has a PKR reference;
- every plausible rejected candidate is logged;
- every material judgment is logged;
- all BC-14 sections are present;
- BV-14 has been executed independently;
- no requirement with Failed quality is marked Approved for Direct Consumption.

If any completion criterion is not met, classify the execution as:

- Partial;
- Pending; or
- Failed

and state the exact reason.

---

# 10. Final Response Rules

- Return the complete execution package only.
- Preserve the BC-14 section order.
- Do not omit empty mandatory sections.
- Do not hide uncertainty.
- Do not silently self-correct validator findings.
- Do not average validation findings into one score.
- Do not claim customer confirmation without evidence.
- Keep non-contractual recommendations only in the Appendix.
- Preserve canonical terminology and identifiers exactly.

---

# End of BP-14 v2.1
