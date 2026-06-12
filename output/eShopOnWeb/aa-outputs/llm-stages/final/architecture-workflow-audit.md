# Application Architecture Workflow Audit (Stage 07)

## Scope

This audit reviews the AA extraction workflow itself — `AGENTS.md`, `architecture-prompts/00..06`, the analyzer tooling reference, and the artifacts present under `architecture-output/final/` — for enterprise readiness, internal consistency, and reuse across repositories. It does not re-derive architecture facts; it audits the *process* and *artifact quality* of stages 01-06.

## 1. Stage Completeness

| Stage | Prompt present | Outputs observed |
|---|---|---|
| 00 Global Rules | Yes | n/a |
| 01 Inventory | Yes (prompt only) | Not directly visible in this context (`architecture-output/inventory/*.json` not provided) |
| 02 Parser/Symbol | Yes (prompt only) | Not directly visible (`architecture-output/parsed/*.json` not provided) |
| 03 Evidence Packs | Yes (prompt only) | Not directly visible (`architecture-output/evidence-packs/*.json` not provided), but referenced by name from final-stage outputs |
| 04 Final Architecture | Yes | Present — but **two divergent versions** of the `final/` package exist (see Section 2) |
| 05 Forward Engineering | Yes | Present, in both package versions |
| 06 Quality Review | Yes | Present (`quality-review.md`, `executive-summary-for-review.md`, `final-sanity-check.md`), but reviews only the **older** package version |
| 07 Workflow Audit | Yes (this stage) | This document |

**Finding:** The prompt set (00-07) is structurally complete and each stage has a clearly scoped role. **PASS** for stage definitions.

## 2. Critical Finding — Two Inconsistent `final/` Packages, No Run History

This is the most significant issue found and should be treated as the top fix item.

The input context contains **two distinct, mutually inconsistent snapshots** of `architecture-output/final/`:

**Snapshot A (older, hedged)**:
- `business-capability-map.md/.json`, `module-consolidation-map.*`, `confidence-report.md`, `data-ownership-map.md`, `open-questions.md`, `quality-review.md`, `final-sanity-check.md`, etc.
- Treats `src/Infrastructure` and `src/BlazorShared` as **entirely undocumented** (confidence 0.2), blocking data-ownership and most decisions.
- Confidence scores throughout in the 0.2–0.75 range, heavy use of `unknown`.
- 6 of 7 Catalog endpoints listed as route/verb-unconfirmed (confidence 0.4).
- Component count, capability count, etc. are mostly absent or only 5-6 capabilities.

**Snapshot B (newer, high-confidence, `generated_at: 2026-06-11T07:26:52+00:00`)**:
- `application-architecture-summary.md`, `application-interface-catalogue.json`, `application-risk-register.json`, `architecture-violation-register.json`, `business-capability-map.json` (different schema — 13 capabilities, 310 components, 55 interfaces), `architecture-decision-inputs.md` (different schema — `ADR-INPUT-00x`), `api-contract-preservation-map.json` (different schema — `API-CONTRACT-00x`, 55 contracts, confidence 0.9).
- Cites specific `src/Infrastructure/Data/CatalogContext.cs`, `CatalogContextSeed.cs`, `Config/CatalogBrandConfiguration.cs` — i.e., **the same `src/Infrastructure` directory previously declared "entirely absent from evidence"** is now fully parsed with high confidence.
- All 7 Catalog endpoints now have confirmed `path_or_name`/`method`/line numbers at confidence 0.9 — directly contradicting Snapshot A's open-questions item 3.

**Problems this creates:**

1. **No run-history / versioning artifact.** Nothing under `final/` (or referenced) records that the pipeline was re-run, what changed between runs, or which snapshot is authoritative. A consumer dropped into `architecture-output/final/` today would see two schemas for `business-capability-map.json` and two schemas for `architecture-decision-inputs.md` with no way to tell which is current.
2. **Stage 06 (Quality Review) reviewed Snapshot A only.** `quality-review.md` and `final-sanity-check.md` make no mention of Snapshot B's files (`application-architecture-summary.md`, `application-interface-catalogue.json`, `application-risk-register.json`, `architecture-violation-register.json`) at all — these appear to be **outputs Stage 04 is supposed to produce per its own output list** but were never quality-reviewed.
3. **Open questions appear silently resolved without trace.** Snapshot A's `open-questions.md` item 1 (Infrastructure undocumented) and item 3 (6 Catalog routes unconfirmed) appear resolved in Snapshot B, but Snapshot B carries **no `open-questions.md` of its own**, and there is no changelog entry explaining how/when these were resolved (new parser pass? semantic extraction stage 02 enabled?). Per the hallucination-handling rule ("do not invent... if evidence is missing, write unknown"), a jump from confidence 0.2/"entirely absent" to confidence 0.9 with line-level citations needs an explicit evidence trail, not just a newer file.
4. **Risk register schema also diverges.** Snapshot A has no `application-risk-register.json` shown; Snapshot B's has a different ID scheme (`APP-RISK-001..005`) than what `data-ownership-map.md` (Snapshot A) cites (`APP-RISK-002`, `APP-RISK-004`) — the descriptions for those IDs do not match between snapshots (Snapshot A's APP-RISK-004 = "Infrastructure undocumented"; Snapshot B's APP-RISK-004 = "EfRepository high coupling").

**Verdict for this section:** **FAIL** — not because either snapshot is individually low quality, but because the workflow as currently operated has **no mechanism to detect, reconcile, or surface this kind of divergence** between pipeline runs. This is an enterprise-readiness blocker: re-running the one-command workflow against the same repo produced materially different, ID-incompatible artifacts, and nothing downstream (Stage 06, Stage 07) is wired to catch it.

## 3. Stage Input/Output Contracts

- Declared contracts (`AGENTS.md` "Required Discipline" section) are sound and form a clean DAG: inventory → chunking → parsing → semantic → evidence → final → forward-engineering → blueprint → quality.
- However, Stage 04's own output list (`04-final-architecture-agent.md`) includes files that, per Section 2, exist in Snapshot B but were evidently **not produced through the evidence-pack-only path described in Stage 04's rules** ("Use only evidence packs. Do not rescan the full repo.") — Snapshot B's specificity (line-level citations into `src/Infrastructure`) implies either a re-run of Stages 01-03 with broader parser coverage, or a rule violation (rescanning raw source directly into final claims). Without run history, it is **impossible to determine which**, which is itself the contract violation: Stage 04 must be traceable to a specific evidence-pack version.
- **PARTIAL.** Contracts are well-specified on paper but not enforced/verifiable in practice without versioned evidence-pack snapshots tied to final-output snapshots.

## 4. Source Modification Guard

- No evidence in either snapshot of legacy source files (`src/**`) being modified — all writes are scoped to `architecture-output/`.
- `open-questions.md` item 7 (Snapshot A) explicitly calls out a filename anomaly (`CachedCatalogLookupDataServiceDecorator .cs` trailing space) and explicitly defers fixing/renaming it, citing the "do not modify legacy source" rule. Snapshot B's `business-capability-map.json` repeats the same filename verbatim (`COMP-0056`), so the anomaly is preserved, not "fixed." Good adherence.
- **PASS.**

## 5. Schema Validation

- Snapshot A's `quality-review.md` already self-flags JSON validity as **PARTIAL** (truncated inputs, not parsed end-to-end) and recommends `python -m json.tool` over the actual files on disk.
- Snapshot B introduces at least three *new* JSON schemas (`application-interface-catalogue.json`, `application-risk-register.json`, `architecture-violation-register.json`, and a restructured `business-capability-map.json` / `api-contract-preservation-map.json` / `module-consolidation-map.json`) that were never run through Stage 06 at all.
- No JSON Schema (`.schema.json`) files exist anywhere in the referenced tooling/output to validate against programmatically — validation is currently "PASS/PARTIAL by eyeballing in Stage 06," which does not scale and did not catch the Snapshot A/B divergence.
- **PARTIAL → recommend FAIL for "schema validation" specifically** until a machine-checkable JSON Schema per output file is introduced and run automatically.

## 6. Run History

- **No run-history artifact exists** (e.g., `architecture-output/run-history.json` or per-run timestamped directories). Snapshot B has a `generated_at` timestamp embedded in several files, but Snapshot A's files have no equivalent timestamps, so even pairwise diffing by time is not possible from the artifacts alone.
- **FAIL.** This is the same root cause as Section 2 and should be fixed together.

## 7. Graph Normalization

- Snapshot A's diagrams (`component-view.mmd`, `container-view.mmd`, `dependency-view.mmd`, `system-context.mmd`, `call-flow-view.mmd`) use consistent node names across files; `final-sanity-check.md` confirms no dangling edges.
- Snapshot B's `business-capability-map.json` references 310 components and 534 dependency-graph edges (per `application-architecture-summary.md` Section 7) but **no corresponding `dependency-graph.json` or updated `.mmd` diagrams were included** in this context for Snapshot B — so graph-to-diagram normalization for Snapshot B cannot be checked, and per the "diagrams match JSON artifacts" quality-gate, this is unverified.
- **PARTIAL** (PASS for Snapshot A in isolation; unverifiable for Snapshot B).

## 8. Quality Gates

- The Stage 06 prompt's checklist is good and was applied conscientiously to Snapshot A (`quality-review.md` is thorough, with explicit PASS/PARTIAL marks and reasons).
- However, Stage 06 was **not re-run against Snapshot B**, so half of the current `final/` directory (by this audit's evidence) has never passed through a quality gate.
- **PARTIAL.**

## 9. No Repo-Specific Hardcoding

- Prompts (00-07) are written generically — no eShopOnWeb-specific paths or names appear in the *prompt* files themselves. Good.
- `tools/application_architecture_analyzer/` source was not included in this stage's input context, so parser-level hardcoding (e.g., assumptions about ASP.NET Minimal API conventions, `.csproj` layouts, Blazor folder structure) cannot be directly audited here. Given that Snapshot B's analyzer apparently gained the ability to parse `src/Infrastructure/Data/Config/*Configuration.cs` and Minimal API `Map*` calls (per `api_contracts[].evidence[].reason: "ASP.NET Minimal API Map* call"`), the parser appears **framework-aware (ASP.NET/EF Core/Blazor) by design**, which is reasonable for "parser breadth" but should be confirmed to degrade gracefully (i.e., produce `unknown`/medium-confidence candidates, not silence) for non-.NET repos.
- **UNKNOWN — recommend including `tools/application_architecture_analyzer/` source in the next audit run** to confirm extension points exist for other languages/frameworks (per Stage 02's "Use language/framework-specific parsing where available, then conservative regex/path heuristics as fallback").

## 10. Parser Breadth and Extension Points

- Cannot be directly assessed — analyzer source not provided to this stage. Indirect evidence (Snapshot B) shows ASP.NET attribute-route parsing, ASP.NET Minimal API parsing, EF Core configuration parsing, and Razor/Blazor component parsing all functioning with named `parser_strategy` values (`aspnet_attribute_route_parser`, `aspnet_minimal_api_parser`), which is a good sign of an extensible, strategy-based parser design — *if* this generalizes to a strategy-registry pattern rather than one monolithic .NET-specific parser.
- **UNKNOWN**, flagged for next audit with tooling source included.

## 11. Hallucination Handling

- Snapshot A is exemplary: confidence scores everywhere, `unknown` used liberally, explicit "do not invent" language repeated in `data-ownership-map.md`, `business-capability-map.md`, etc.
- Snapshot B is the concern: it asserts high-confidence (0.9), line-numbered facts about `src/Infrastructure` that Snapshot A says are **entirely absent from evidence**. Per Section 2, this is either (a) legitimate — a later pipeline run with broader source chunking/parsing that genuinely found this evidence — or (b) a hallucination/over-claim introduced by Stage 04/05 reasoning beyond evidence packs. The workflow as currently structured **cannot distinguish (a) from (b)** because there's no run history linking Snapshot B's final outputs back to a specific evidence-pack version.
- **PARTIAL → high-priority fix.** Hallucination *handling within a single run* looks good (Snapshot A); hallucination *detection across runs/regenerations* is absent.

## 12. Forward-Engineering Usefulness

- Both snapshots produce genuinely actionable forward-engineering artifacts: capability maps, consolidation candidates, migration waves, backlog items, decision-input framing for architects.
- Snapshot A's framing is more conservative and arguably more honest about the evidence gaps (Wave 0 documentation backlog is well-constructed and directly traceable to `open-questions.md`).
- Snapshot B's higher specificity (concrete `path_or_name`, `method`, `line` for 55 interfaces) would be **more useful to architects if trustworthy** — this is exactly why resolving Section 2 matters: the more specific package is the more valuable one, but it's currently the less-verified one.
- **PASS** for usefulness in isolation; net usefulness is reduced by the unresolved divergence (an architect cannot safely combine "Snapshot A's honest open-questions discipline" with "Snapshot B's higher specificity" without reconciliation).

## Summary Table

| Check | Status |
|---|---|
| Stage completeness | PASS |
| Stage input/output contracts | PARTIAL |
| Source modification guard | PASS |
| Schema validation | PARTIAL/FAIL |
| Run history | FAIL |
| Graph normalization | PARTIAL |
| Quality gates | PARTIAL |
| No repo-specific hardcoding | UNKNOWN (needs tooling source) |
| Parser breadth/extension points | UNKNOWN (needs tooling source) |
| Hallucination handling (within-run) | PASS |
| Hallucination handling (cross-run) | FAIL |
| Forward-engineering usefulness | PASS |

## Verdict

**MOSTLY READY WITH MINOR FIXES**

**Score: 64 / 100**

The per-stage prompt design (00-07) is sound, well-scoped, and evidence-disciplined when followed within a single run (Snapshot A demonstrates this well). The score is held down primarily by one structural gap — **no run history / output versioning / cross-run reconciliation** — which has already manifested as two incompatible `final/` packages with contradictory claims about `src/Infrastructure`, only one of which was quality-reviewed. This is fixable without changing the stage philosophy; see `missing-output-fixes.md` for specific, prioritized fixes.

---

# Audit Trail

- Reviewed: `AGENTS.md`, `architecture-prompts/00-global-rules.md` through `07-workflow-audit-agent.md`, and all files under `architecture-output/final/` provided in this stage's input context (two divergent snapshots, see Section 2).
- Not reviewed (not provided to this stage): `architecture-output/inventory/*`, `architecture-output/parsed/*`, `architecture-output/evidence-packs/*`, `tools/application_architecture_analyzer/*`.
- No legacy source files were read or modified by this audit.