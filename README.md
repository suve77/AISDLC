# AISDLC + BankUnited Feedback Engine

This repository has two parts:

- **`01-methodology/`** — AISDLC itself: the reusable execution architecture,
  governance documents, platform-layer reviews, and governing specifications.
  This is the product — it does not describe any one client.
- **`02-engagements/`** — client-specific work produced by running the
  methodology. Currently one engagement:
  [`bankunited-feedback-engine/`](02-engagements/bankunited-feedback-engine/README.md).

The primary example deliverable produced so far is the BankUnited engagement's
assembled business specification:
[`business-specification-bankunited-v1.md`](02-engagements/bankunited-feedback-engine/03-final-deliverables/current/business-specification-bankunited-v1.md).

## Naming convention

`{artifact-type}-{stage#}-{stage-slug}[-{engagement}][-{status}].md`, all
lowercase, hyphens only.

**Artifact-type prefixes**

| Prefix | Meaning |
|---|---|
| `exec-arch-` | reusable execution architecture package (Prompt+Contract+Validator) |
| `output-` | engagement-specific stage output |
| `pkh-` | platform knowledge hub output |
| `pf-` | platform registry output |
| `review-` | diagnostic/audit document, not a deliverable |
| `gov-` | methodology-level governance/closure document |
| `validation-` | independent validation report for a specific engagement output |
| `spec-` | governing specification/prompt document for a stage |
| `business-specification-` | the final customer-facing assembled artifact |

**Stage slugs**

| # | Slug | # | Slug | # | Slug |
|---|---|---|---|---|---|
| 01 | business-understanding | 08 | business-events | 15 | functional-decomposition |
| 02 | scope-confirmation | 09 | business-information | 16 | use-case-model |
| 03 | organizational-responsibility | 10 | business-decisions | 17 | business-services |
| 04 | canonical-vocabulary | 11 | business-exceptions | 18 | functional-traceability |
| 05 | business-capability | 12 | business-lifecycle | 19 | non-functional-requirements |
| 06 | business-process | 13 | business-constraints | 20 | architecture-resolution |
| 07 | business-rules | 14 | functional-requirements | 21 | living-master-spec |

**Status suffixes**: `-draft1-superseded`, `-draft2-superseded`,
`-v1-superseded` mark a file that a later version replaced. Current/final
files omit the suffix entirely.
