---
name: code-as-contract
description: Design and review business-logic code as a clear agreement between its parties (people and system actors like the database, queue, cache, or payment gateway). Use when writing a new domain/business-rule feature, untangling conditional-heavy decision logic (pricing, eligibility, refunds, SLAs, payouts), or separating pure decision logic from I/O, transactions, and side effects.
---

# Code as a Contract (v0.8.0)

Code is a **contract** between many parties — the customer, the business, the
payment processor, the next developer, the on-call engineer at 3am — that a
machine happens to execute.

**Contract thinking is a design lens, not a folder or vocabulary mandate.**
Think in parties, obligations, and testable claims; write normal, idiomatic
code in the host repo's own structure and vocabulary (`refunds/rules.py`,
`tests/test_refunds.py`, `handlers/`). No mandatory `contract/` or
`precedents/` folders, no legal jargon in identifiers or PRs.

**Prefer the two-way door.** When two designs satisfy the same rules, choose
the one that is easier to undo: deactivate before delete, add before replace,
expand-and-contract for database schemas so every deploy is independently
rollback-safe. If only a one-way door will do, put it last and name it in
your summary.

## Step 0: Read the host

Before writing code, check:
- where the repo keeps domain logic (vertical feature slices, `services/`, `domain/`),
- where tests live and how they are named,
- how handlers, transactions, queues, and migrations are structured.

Follow the host's layout and naming. Group code by **domain capability /
vertical slice** (what changes together — e.g. `refunds/`, `sla/`), not by
party.

## The rules

1. **Think in parties first (as design scratch work).** Before writing types
   or functions, list every party the change binds — explicit actors (user,
   admin, merchant) and implicit system actors (DB, queue, cache, payment
   gateway, scheduler, LLM) — and what each promises or relies on. Turn every
   real obligation into a rule, constant, constraint, or test, then drop the
   scratch notes. Do **not** create one module per party or invent fake
   functions for infrastructure actors.
2. **Every business rule has a name.** A rule buried in an inline `if` is an
   unwritten agreement. Extract it as a named pure function, and give every
   threshold or window a named constant (`RETURN_WINDOW_DAYS = 30`).
   Rules come in two shapes:
   - **Decision rules:** `facts in → decision out` (approve/deny, price, route).
   - **Obligation rules:** `state + deadline/trigger + now → action due`
     (e.g. warn customer, escalate stale ticket).
3. **The main decision function reads top-to-bottom.** Keep the entry-point
   rule function flat and linear: it calls named rule functions and returns a
   frozen decision value. Anyone should be able to trace it in 30 seconds.
4. **Decide purely; perform inside real boundaries.**
   - Rule functions are pure: pass `now` in, no I/O, no ORM objects, no global
     state.
   - The handler/service gathers facts, calls the pure decision function, and
     performs side effects using only the decision's fields — it never
     re-derives a business rule.
   - **Concurrency matters:** when a decision depends on mutable state, run
     `gather → decide → persist` **inside a real DB transaction** (row lock
     `SELECT ... FOR UPDATE` or optimistic concurrency check), and use
     idempotency keys + a transactional outbox for external side effects
     (payments, emails).
5. **Write behavioral tests with zero mocks for rules.** Each domain test
   states a clear, disputable behavioral claim in its name, uses literal
   expected values, and calls public rule functions directly — no mocks, no
   DB setup. Pair those with **real integration tests at the boundary**
   (real DB/transactions) so wiring, locks, and persistence are actually
   verified.
6. **Split recursively — without abuse.** Stop extracting helpers when the
   body is already plainer than another name. Keep private helpers `_private`
   so internals stay refactorable. Do not add AST/structural tests that force
   every helper to have a dummy test.
7. **Forbid "what" comments; encourage "why" comments.** Never repeat code
   mechanics in a docstring or comment, but *do* comment non-obvious
   rationale (regulatory citations, incident links, trade-offs) that a test
   name cannot carry.
8. **Use real infrastructure for operational policies.** Keep policy values
   (TTLs, retry budgets, rate limits, retention windows, flag sunset dates)
   visible and declarative — **do not** build a bespoke `machinery/`
   inner-platform re-implementing Redis, Celery, Envoy, RBAC/ReBAC, React
   Hook Form, or ORM schema mirrors.
   - **Feature flags:** require a sunset date, and alert on expired flags via
     a scheduled job/Slack notice — **never fail CI** so an expired flag
     cannot block an urgent hotfix.
   - **Schema changes:** use multi-step **expand-and-contract** deploys
     (additive migration → dual read/write code → backfill → cleanup), never
     single-commit breaking schema+code changes.
9. **Changes are legible diffs.** A rule change edits the rule function and
   its behavioral tests in the same commit.

## The dispute test

When drafting or reviewing decision logic, ask:
- **Can you point to the rule?** If someone asks "when do we charge the
  restocking fee?", is the answer one named function — or an archaeology dig
  through branches?
- **Can you test it without production state?** If deciding requires a live
  DB or mock jungle, decision logic and I/O are entangled — split them.
- **Is the boundary safe under concurrency?** Could two simultaneous requests
  gather the same facts and double-act? If yes, lock or use optimistic
  concurrency + idempotency.
- **Is the change localized?** If tweaking one policy touches six unrelated
  modules, the slice is fragmented.
- **Counter-test:** *Does this function name a real rule, or just satisfy a
  metric?* If no one would cite it, inline it.

## When not to use it

Skip for plain CRUD, pure data pipelines/ETL, UI layout/styling, or throwaway
prototypes where the rules are still being discovered.

## References

- [`EXAMPLE.md`](EXAMPLE.md) — worked Python examples (refunds with
  transactional boundary + support-ticket SLA).
- [`code-as-contract-lean.md`](code-as-contract-lean.md) — ~600-token
  agent quick-reference.
- [`code-as-contract-friendly.md`](code-as-contract-friendly.md) — short
  checklist for existing codebases.
- [`pattern/pattern.md`](pattern/pattern.md) — full pattern text (v0.8.0).
