# Changelog

Versions refer to the pattern (`pattern/`). Each released version has a git tag `pattern-vX.Y.Z`. Tags before 0.2.1 are named `manifesto-vX.Y.Z` and their paths are under `manifesto/`.

## Unreleased
Planned (agent-native documentation):
- An agent entry point (`/agent`) and `llms.txt` index on the site.
- Versioned, normative spec with stable requirement IDs, valid/invalid examples and conformance tests.
- A machine-readable spec and a validator, so an agent can check its own output.
- An installable skill pointing at the versioned spec.

## 0.8.0 — 2026-12-31
- **Contract thinking as a design lens, not legal cosplay:** dropped mandatory `contract/` and `precedents/` folder layouts and legal jargon (`clauses`, `docket`, `grievances`, `recitals`) in code. Host-idiomatic naming is now the default across `pattern.md`, `SKILL.md`, `code-as-contract-lean.md`, and `code-as-contract-friendly.md`.
- **Vertical capability slices over party-sliced modules:** replaced one-file-per-party slicing (and forced implicit-party modules + AST `test_structure.py` checks) with cohesive vertical feature slices (`refunds/`, `sla/`) and local domain types.
- **Retired the bespoke `Schedules` + `machinery/` inner-platform:** keep operational policy values (TTLs, quotas, retry budgets, flag sunset dates) declarative, and enforce them with battle-tested infrastructure (Redis/Envoy, real RBAC/ReBAC, standard form libs + pure validation schemas, real ORM) instead of custom wrappers.
- **Concurrency & real boundaries:** pure decisions now run inside real DB transactions (`SELECT ... FOR UPDATE` / optimistic locking) with idempotency keys and transactional outboxes for external side effects, paired with real DB integration tests.
- **Hotfix-safe feature flags & two-way-door migrations:** expired feature-flag sunset dates alert via scheduled cron/Slack jobs instead of failing CI; single-commit 3-part schema+code migrations are replaced by multi-step **expand-and-contract** deploys.
- **"Why" comments allowed:** keep forbidding redundant "what" comments, but encourage concise "why" comments (regulatory citations, incident links, trade-offs).

## 0.7.0 — 2026-12-24
- **Prefer the two-way door:** the opening premise now says to choose the design that is easier to undo when two designs satisfy the same clauses. It is a guiding preference, not a principle with a check, and it never asks an agent to stop. A one-way door goes last and is named in the summary. Added to `pattern.md`, `code-as-contract-lean.md`, `skill/SKILL.md` and, in host words, `code-as-contract-friendly.md`. The ten principles keep their numbers.

## 0.6.0 — 2026-12-14
- **Friendly mode:** new `code-as-contract-friendly.md`. It blends the principles into an existing codebase that does not use the pattern: the host's folders and words, parties and duties as scratch notes only, and no trace of the pattern's vocabulary in the diff. Two rules stay hard: pure decisions with an impure handler, and tests as full-sentence claims with literal values and no mocks.
- **Mode choice:** a repo that already uses the pattern keeps the full pattern. `SKILL.md` opens with the choice; `pattern.md` points to the Friendly file after "When not to use it".

## 0.5.0 — 2026-11-29
- **Core vs. Optional Extensions:** Explicitly framed Parts I–III as the Core (complete on its own) and Parts IV–V (Schedules & Articles) as optional extensions to adopt incrementally.
- **Bilateral / interaction-owned clauses:** Principle 1 (and `SKILL.md`, `code-as-contract-lean.md`) now allows rules that bind multiple parties equally to live in the procedure/interaction module rather than forcing arbitrary single-party ownership.
- **Multi-step interactions (Part III):** Added a worked multi-step performance example (`TryGateway` / `Complete` / `EscalateRefund`) showing how a pure clause returns the next step owed while the performer runs a rule-free loop (also noting the same loop handles conditional fact-gathering).
- **When not to use it:** Added explicit non-goals (plain CRUD, pure data pipelines/ETL, UI layout/styling, throwaway prototypes) to `pattern.md`, `skill/SKILL.md`, and `code-as-contract-lean.md`.
- **Softened Schedule F & Schedule M** (in `pattern.md` and `pattern/papers/schedules.html`): Scoped Schedule F to pure validation rules and payload mapping (generic `<ContractForm />` renderer is optional for simple forms); framed `RecordTerms` in Schedule M as optional and exempted operational/audit columns (`created_at`, `updated_at`, `trace_id`) from needing a business clause.
- **Worked example fixes:** Guarded `order.delivered_on is None` inside `refund_window_is_open`, aligned `skill/EXAMPLE.md` with `CaC/CL-1` (`# Facts / # Claim / # Ruling` comments and party nouns in test names), removed rule-stating docstrings from Schedule/Article examples, and standardized `RETURN_WINDOW_DAYS = 30` across all docs.

## 0.4.0 — 2026-11-22
- Principle 1 is now "There are more parties than you first think": explicit parties (user, admin) and implicit parties (frontend, cache, database, subsystems). The duty list is scratch work; each duty becomes a constant, a clause and a precedent.
- No untested text. Rule text and clause citations leave docstrings. A party's chapter is a module (`contract/<party>.py`; procedures too, e.g. `contract/refund_procedure.py`). Rule values are named constants (`RETURN_WINDOW_DAYS = 30`). Claims a docstring made are now test names.
- `CONTRACT.md` is dropped. The human-readable spec is the test listing (`pytest --collect-only -q`), grouped by party module.
- Tests are now "precedents" (in legal terms: case law). Files are `precedents/test_<party>.py` (was `case_law/test_clause_<n>_<name>.py`). The convention ID `CaC/CL-1` is unchanged (CL = case law). "Ruling" keeps its meanings (the pure function a schedule consults; the assert step).
- A performer may hold one dispatch `if` on a decision field. Principle 8 and Part III now agree with Part I.
- "Article" now means only Part V architecture law. Per-party Articles are modules.
- Structural precedents replace the prose duties: `test_every_party_module_has_at_least_one_clause` and `test_every_clause_is_cited_by_some_precedent`, with a stdlib reference implementation in `skill/EXAMPLE.md`. New convention rule 8.
- Principle 10 is now "The docket is the test listing, never hand-written prose."
- `code-as-contract-lean.md`: an agent-ready distillation of the skill (about 800 tokens).
- `pattern/papers/vs-gherkin.html` code samples follow 0.4.0: no clause-citing docstrings, no `RefundPolicy`.
- MIT license.

## 0.3.0
Superseded in 0.4.0: the idea of a generated `CONTRACT.md` is dropped. The code is still the source. The spec is now the test listing.

Code and contract are two renderings of one source.
- Principle 10 amended: the code (clauses, docstrings, case law) is the source; the prose contract is generated from it; incoming prose is translated into code, not kept beside it.
- The skill no longer asks for a hand-written `CONTRACT.md`. It asks for code, and renders `CONTRACT.md` from it, marked as generated.
- `EXAMPLE.md` shows its `CONTRACT.md` excerpt as generated output.
- No generator tool exists yet. The docket comes from `pytest --collect-only -q`; clause text comes from docstrings.

## 0.2.1
Renamed "manifesto" to "pattern" (folder `manifesto/` → `pattern/`, file `manifesto.md` → `pattern.md`, tags `manifesto-v*` → `pattern-v*`, wording). No change to the principles.

## 0.2.0
Parties and case law over definitions.
- Principle 1 is now "Parties come first" (was "Definitions come first"). Definitions serve the clauses.
- Principle 5 adds: when prose and case law disagree, the case law wins.
- Intro and worked example reworded to match.
- Files renamed: `CODE_AS_A_CONTRACT.md` → `manifesto.md` (renamed to `pattern.md` in 0.2.1); `index.html` → `papers/vs-gherkin.html`;
  `internals.html` → `papers/schedules.html`. Cross-links are relative.

## 0.1.0
First published version: ten principles, case-law convention CaC/CL-1, schedules, articles.
Definitions came first.
