# Missing/Inconsistent Output Fixes (Stage 07)

Prioritized, specific fixes derived from `architecture-workflow-audit.md`. Ordered by blocking impact.

## Fix 1 (Critical): Introduce Run History / Output Versioning

**Problem:** Two incompatible snapshots of `architecture-output/final/` exist with no record of when/why each was generated, and with incompatible IDs/schemas for `business-capability-map.json`, `architecture-decision-inputs.md`, `api-contract-preservation-map.json`, `module-consolidation-map.json`, and `application-risk-register.json`.

**Fix:**
- Add `architecture-output/run-history.json`, append-only, one entry per pipeline execution:
  ```json
  {
    "runs": [
      {
        "run_id": "2026-06-11T07:26:52+00:00",
        "stages_executed": ["01","02","03","04","05","06"],
        "evidence_pack_hash": "<sha256 of evidence-packs/ tree>",
        "final_output_hash": "<sha256 of final/ tree>",
        "notes": "unknown - retro-fitted entry, predecessor run not recorded"
      }
    ]
  }
  ```
- Stamp every generated file in `final/` with `generated_at` and `run_id` (Snapshot B already does `generated_at`; extend to all files and add `run_id`).
- The one-command workflow (`run_architecture_extraction.py`) should refuse to silently overwrite a previous `final/` directory; instead write to `architecture-output/runs/<run_id>/final/` and update a `architecture-output/final` symlink/pointer (or copy) only after Stage 06 PASSES.

## Fix 2 (Critical): Reconcile or Re-run Stage 06 Against the Current `final/`

**Problem:** `quality-review.md`, `executive-summary-for-review.md`, and `final-sanity-check.md` only cover Snapshot A's file set. Snapshot B introduces `application-architecture-summary.md`, `application-interface-catalogue.json`, `application-risk-register.json`, `architecture-violation-register.json`, and restructured versions of `business-capability-map.json`, `architecture-decision-inputs.md`, `api-contract-preservation-map.json`, `module-consolidation-map.json` — none of which appear in Stage 06's review.

**Fix:**
- Re-run Stage 06 (`06-quality-review-agent.md`) against whichever snapshot is designated current (see Fix 3), covering the **full** file list actually present in `final/`.
- Update `06-quality-review-agent.md`'s "required files exist" check to be generated dynamically from Stage 04/05's declared output lists rather than a static list, so newly-introduced files are automatically picked up.

## Fix 3 (Critical): Resolve the Infrastructure Evidence Contradiction

**Problem:** Snapshot A (`open-questions.md` item 1, `data-ownership-map.md`, APP-RISK-004) states `src/Infrastructure` contents are **entirely absent from evidence** (confidence 0.2). Snapshot B cites specific files (`src/Infrastructure/Data/CatalogContext.cs`, `CatalogContextSeed.cs`, `Data/Config/CatalogBrandConfiguration.cs`) at confidence 0.9 with line numbers.

**Fix:**
- Determine which is true by checking `architecture-output/evidence-packs/*` and `architecture-output/parsed/*` for `src/Infrastructure/**` entries:
  - If evidence-pack entries for `src/Infrastructure/**` exist → Snapshot B is the valid, more-complete run; **retire Snapshot A's files** that it supersedes (`open-questions.md` item 1, `data-ownership-map.md`'s "blocked" framing, the old `confidence-report.md`) and regenerate them from current evidence packs so they're consistent with Snapshot B.
  - If no such evidence-pack entries exist → Snapshot B's `src/Infrastructure`-derived claims (CatalogContext, CatalogContextSeed, CatalogBrandConfiguration, and the 6 newly-"confirmed" Catalog API contracts) are **unsupported and must be downgraded to `unknown`/low confidence** or removed, per the hallucination-handling rule in `00-global-rules.md`.
- Either way, write the resolution explicitly into `architecture-output/final/open-questions.md` (or its successor) so the next audit can trace it.

## Fix 4 (High): Add JSON Schema Validation as an Automated Gate

**Problem:** `quality-review.md` self-reports JSON validity as PARTIAL due to truncated review input, and there is no machine-checkable schema for any output file — schema drift (Snapshot A vs B) went undetected.

**Fix:**
- Add `tools/application_architecture_analyzer/schemas/*.schema.json` for each `final/*.json` output (one schema per file type: `business-capability-map.schema.json`, `api-contract-preservation-map.schema.json`, `module-consolidation-map.schema.json`, `application-risk-register.schema.json`, `application-interface-catalogue.schema.json`, etc.).
- Run `jsonschema` (or equivalent) validation as part of Stage 06 / the one-command workflow, failing the run (PASS/PARTIAL/FAIL → FAIL) on schema mismatch.
- Version the schemas (`$id`/`version` field) so intentional schema evolution (e.g., Snapshot A → B's richer `business-capability-map.json`) is an explicit, recorded change rather than silent drift.

## Fix 5 (Medium): Cross-Reference ID Consistency Check

**Problem:** `APP-RISK-004` means different things in Snapshot A (Infrastructure undocumented) vs Snapshot B (EfRepository high coupling). `architecture-decision-inputs.md` has two entirely different schemas (`Decision N` narrative vs `ADR-INPUT-00N`).

**Fix:**
- Add a Stage 06 check: every `*-ID` referenced in any `final/*.md` (e.g., `APP-RISK-004`, `ARCH-VIOL-001`, `CAP-001`) must resolve to an entry with the same ID in the corresponding `final/*.json` register, and the `description`/`name` fields must match (or at least not contradict). Flag mismatches as FAIL, not PARTIAL.

## Fix 6 (Medium): Update Stage 04 Output List to Match Actual Outputs

**Problem:** Snapshot B's `application-architecture-summary.md`, `application-interface-catalogue.json`, `application-risk-register.json`, `architecture-violation-register.json` already match names in `04-final-architecture-agent.md`'s output list, but Snapshot A never produced some of these (or produced differently-named/shaped equivalents like `architecture-violation-register.json` not shown vs `architecture-pattern-report.md`'s violation list). Confirm Stage 04's output list is the single source of truth and both snapshots conform to it exactly (same filenames, same schema).

**Fix:**
- Treat `04-final-architecture-agent.md`'s "Output" block as the canonical file list; any stage-04 run that produces a different set (extra, missing, or renamed files) should fail Stage 06's "required files exist" check rather than passing as long as *a* file with a similar name exists.

## Fix 7 (Low): Document Parser Extension Points

**Problem:** Cannot confirm parser breadth/extension points without `tools/application_architecture_analyzer/` source (not provided to this stage).

**Fix:**
- Include a `tools/application_architecture_analyzer/PARSERS.md` (or similar) listing each registered parser strategy (e.g., `aspnet_attribute_route_parser`, `aspnet_minimal_api_parser`) and the language/framework it targets, plus the fallback heuristic used when no specific parser matches — so a future workflow audit can verify breadth and extension points without reading all analyzer source.

---

No fixes in this list have been applied as part of this stage (read-only audit). `final/fix-implementation-summary.md` is therefore not emitted.