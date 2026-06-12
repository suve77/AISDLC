# Architecture Decision Inputs

This document frames the key decisions architects need to make, with the inputs (evidence, options, and blockers) gathered in this stage. **No decisions are made here** — only inputs are organized.

## Decision 1: Which capability to extract/modernize first?

- **Inputs**: `final/business-capability-map.md` (CAP-001 through CAP-005), `final/service-boundary-options.md` (Options A-D), `final/migration-wave-plan.md` (Wave 1 vs. Wave 2).
- **Strongest option by evidence**: Catalog (CAP-001 / Option A / Wave 1), confidence 0.65-0.7.
- **Key trade-off**: Catalog has the cleanest boundary but Identity (CAP-002) has the highest coupling — delaying Identity work means later extractions may still be blocked by Identity dependencies.
- **Blocked by**: open-questions.md item 3 (Catalog endpoint routes/verbs).

## Decision 2: How to resolve the Basket/Orders coupling (ARCH-VIOL-001)?

- **Inputs**: `final/module-consolidation-map.md` (CONSOL-004), `final/preserve-redesign-retire-map.md` (`EmptyBasketOnCheckoutException` row), `final/migration-wave-plan.md` (Wave 3).
- **Question for architects**: Should the basket-snapshot contract be a new internal interface first (low-risk, in-process), or designed directly as a future cross-service contract (higher upfront cost, avoids rework)?
- **Blocked by**: FLOW-003 re-trace (confidence 0.45), `Checkout.cshtml` code-behind not in evidence.

## Decision 3: How to resolve `src/Web` vs `src/PublicApi` overlap (ARCH-VIOL-002)?

- **Inputs**: `final/module-consolidation-map.md` ("Do Not Consolidate" section), `final/api-contract-preservation-map.json` (API-009 to API-011), `final/service-boundary-options.md` (Option D).
- **Question for architects**: Once `OrderController`/`UserController`/`ManageController` actions are documented (Wave 0), should these move to PublicApi, remain in Web, or be split by audience (storefront vs. admin/external)?
- **Blocked by**: open-questions.md items 4 and 5 (entirely).

## Decision 4: How to partition `ApplicationCore` (ARCH-VIOL-004)?

- **Inputs**: `final/module-consolidation-map.md` (CONSOL-003), `final/diagrams/dependency-view.mmd`.
- **Question for architects**: Should partitioning be driven capability-by-capability as each is extracted (incremental), or done as a standalone upfront refactor (Wave 5)?
- **Blocked by**: Results of Waves 1-3, which will reveal actual per-module usage of `ApplicationCore` members.

## Decision 5: What to do about `src/Infrastructure` and `src/BlazorShared`?

- **Inputs**: `final/data-ownership-map.md`, `final/open-questions.md` (items 1, 2, 6, 9), APP-RISK-004, APP-RISK-002.
- **This is not really a "decision" yet** — it is a **mandatory documentation task** (Wave 0) that architects should prioritize above all other decisions, since it affects Decisions 1-4 indirectly (data ownership, Identity backing store, BlazorAdmin integration contract).

## Decision 6: BlazorAdmin's future role

- **Inputs**: `final/business-capability-map.md` (CAP-005), `final/preserve-redesign-retire-map.md` (BlazorAdmin row), `final/module-consolidation-map.md` (CONSOL-005).
- **Question for architects**: Once BlazorShared is documented (Wave 0/4), should BlazorAdmin's contract with PublicApi be formalized as a versioned public API, or remain an internal-only admin integration?
- **Blocked by**: open-questions.md items 2 and 6.

## Cross-Cutting Input: Evidence Gaps as Risk

For all six decisions above, the absence of test/runtime evidence (`final/test-runtime-evidence-map.md`) means **no decision can currently be risk-weighted by actual usage**. Architects should treat every option in this stage as carrying unquantified regression risk until test/runtime evidence is gathered.