# AISDLC Methodology

AISDLC (AI-assisted SDLC) is a spec-driven methodology for generating business
and functional analysis using AI, with independent validation built into every
stage. Each stage is defined by a reusable prompt, produces a governed output,
and is checked before the next stage consumes it.

## execution-architecture/

Holds the proven **Prompt + Contract + Validator** pattern for each Functional
Architecture stage (14–21) plus the final specification-assembly stage
(BSA-01). Each `exec-arch-*.md` file is the locked, reusable execution package
for that stage — this is the reusable product, independent of any one client
engagement.

`history/` keeps earlier draft attempts at the BS-14 execution package
(including an early ChatGPT-authored draft and the original execution-pack
skeleton) for provenance. They are superseded by the current `exec-arch-14-*`
package and are not meant to be used directly.

## governance/

Methodology-level status and closure documents: roadmap advisory, the V1
closure/completion report, and the orchestration runbook describing how
stages are sequenced and handed off.

## platform-reviews/

Diagnostic audits of the platform layer (PF-02, the Canonical Model
Registry). **Read these before trusting PF-02 as-is** — they document known
architectural, scalability, and concurrency defects that had not yet been
patched at the time of this snapshot, plus a compliance audit of BS-01
through BS-13 against PF-02 and a gap analysis of the BP-14 prompt.

## specifications/

The original governing specification/prompt documents that define each
stage's methodology rules (e.g. what BS-07 "Business Rules Model" must
produce, what PF-02 "Canonical Model Registry" must track) — distinct from
any engagement's actual output. Filenames follow `spec-{stage#}-{stage-slug}.md`;
a `-v1-superseded` suffix marks an earlier version of a spec that a later
version replaced.
