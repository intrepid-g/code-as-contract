# Code as a Contract — a pattern (v0.8.0)

Code is not just instructions to a machine that humans happen to read.
Code is a **contract between many parties** — the customer, the business,
the payment processor, the next developer, the on-call engineer at 3am —
that a machine happens to execute.

**Contract thinking is a design lens, not a folder or vocabulary mandate.**
Before writing code, think like a careful drafter: list every party (people
and systems), state what each party promises and relies on, turn every
business rule into a named pure function, and pin every claim with a fast,
mock-free test. Then write that code in **normal, idiomatic structure and
vocabulary** (`refunds/rules.py`, `tests/test_refunds.py`, `handlers/`) —
organized by **domain capability (vertical slice)**, not by party, and
without legal cosplay in identifiers, folders, or PRs.

**Prefer the two-way door.** When two designs satisfy the same rules, choose
the one that is easier to undo: deactivate before delete, add before replace,
keep the old path until the new one is proven, and use **expand-and-contract**
for database schema changes so every deploy is independently rollback-safe.
If only a one-way door will do, put it last and name it in your summary.

---

## The principles

1. **Think in parties first — organize code by capability.**
   Explicit parties are the actors everyone names (customer, merchant,
   support agent). Implicit parties are the parts of the system that make or
   rely on promises (database, queue, cache, payment gateway, scheduler,
   LLM). List both kinds and their obligations as design scratch work before
   writing code, then drop the notes.
   Do **not** create one module per party (`contract/customer.py`,
   `contract/cache.py`): real business rules live at the intersection of
   actors. Group code into cohesive **vertical slices** (`refunds/`, `sla/`,
   `pricing/`) so what changes together lives together, and types stay local
   to their slice instead of piling into a god `definitions.py`.

2. **Every business rule has a name.**
   A rule buried in an inline `if` is an unwritten agreement — hard to find,
   easy to break, and disputed later. Give every rule its own pure function
   and every threshold, window, or rate a named constant
   (`RETURN_WINDOW_DAYS = 30`).
   Rules come in two shapes:
   - **Decision rules:** `facts + now → decision` (approve/deny, price, route).
   - **Obligation rules:** `state + deadline/trigger + now → action due`
     (warn customer, escalate stale ticket).

3. **The top-level decision function reads top-to-bottom.**
   The entry point of a domain interaction has minimal branching: it calls
   named rule functions and returns a frozen decision dataclass. Anyone
   should be able to trace the policy in 30 seconds.

4. **Decide purely; perform inside real boundaries.**
   Deciding *what should happen* is a pure function of typed facts (`now`
   passed in, no I/O, no ORM models, no global state). *Performing* the
   decision (DB writes, payment API calls, emails) happens at the boundary,
   using only the decision's fields — the handler never re-derives a rule.
   When a decision depends on mutable state, run `gather → decide → persist`
   **inside a real database transaction** (with `SELECT ... FOR UPDATE` or
   optimistic concurrency checks) so concurrent requests cannot double-act.
   Use idempotency keys and a transactional outbox for external side effects
   so partial failures stay recoverable.

5. **Write behavioral tests with zero mocks for rules — and real integration tests at the boundary.**
   Each domain test states a disputable behavioral claim as a readable
   sentence, uses literal expected values, and calls public rule functions
   directly with zero mocks. Pair those with real integration tests against
   the database and transaction boundary so locks, queries, and outbox
   writes are verified for real. Do not add AST structural tests that force
   dummy functions or coverage theater.

6. **Apply recursively — without abuse.**
   Keep extracting named rules only while the new name makes the policy
   clearer than the body. Mark internal helpers `_private` so internals stay
   free to refactor while public behavior tests stay green.

7. **Forbid "what" comments; encourage "why" comments.**
   Never write docstrings or comments that restate what the code already
   says. *Do* write concise "why" comments for context a test name cannot
   carry: regulatory citations, payment-network rules, incident postmortem
   links, or non-obvious trade-offs.

8. **Keep operational policies declarative — use real infrastructure to enforce them.**
   TTLs, retry budgets, rate limits, retention periods, and feature-flag
   sunset dates should be named, visible, and reviewable in code or config.
   **Do not** build a bespoke `machinery/` inner-platform re-implementing
   Redis, Celery/SQS, Envoy, RBAC/ReBAC, React Hook Form, or ORM schema
   mirrors:
   - **Caching:** declare TTLs as named constants; enforce with Redis/CDN.
   - **Rate limits:** declare quotas declaratively; enforce with atomic token
     buckets at the API gateway or Redis — never by loading `list[datetime]`
     into application memory.
   - **Permissions:** use real ownership/tenant/ReBAC checks, not just flat
     role lists.
   - **Forms:** use standard form libraries and share pure validation
     schemas (Zod, Pydantic); do not build a generic `<ContractForm />`
     renderer.
   - **Feature flags:** require a sunset date on every flag, and alert on
     expired flags via a scheduled job (Slack/ticket) — **never fail CI**,
     so an unrelated expired flag never blocks a 2am hotfix.
   - **Persistence & migrations:** keep ORM models out of pure rule
     functions, and evolve schemas with multi-step **expand-and-contract**
     deploys — never single-commit breaking schema+code changes.

9. **Changes are legible diffs.**
   A business-rule change edits the rule function and its behavioral tests
   in the same commit.

---

## The pattern, in Python

**Layout.** Cohesive vertical slice — everything for refunds lives together:

```
refunds/
  types.py        frozen domain types (no ORM)
  rules.py        named constants + pure decision rules
  handler.py      transactional gather → decide → perform
tests/
  test_refund_rules.py        pure unit tests (zero mocks)
  test_refund_handler_int.py  real DB transaction & concurrency tests
```

**Types (`refunds/types.py`):**

```python
from dataclasses import dataclass
from datetime import date
from enum import Enum


class LiableParty(Enum):
    MERCHANT = "merchant"
    PROCESSOR = "payment_processor"


class DenialReason(Enum):
    ORDER_NOT_SETTLED = "order_not_settled"
    WINDOW_CLOSED = "window_closed"
    ALREADY_REFUNDED = "already_refunded"


@dataclass(frozen=True)
class Order:
    id: str
    total_cents: int
    settled: bool
    delivered_on: date | None
    damaged_on_arrival: bool
    already_refunded: bool = False


@dataclass(frozen=True)
class RefundRequest:
    requested_on: date


@dataclass(frozen=True)
class RefundDecision:
    approved: bool
    amount_cents: int = 0
    paid_by: LiableParty | None = None
    reason: DenialReason | None = None
```

**Pure rules (`refunds/rules.py`):**

```python
from datetime import timedelta

from refunds.types import DenialReason, LiableParty, Order, RefundDecision, RefundRequest

# Visa/Mastercard merchant agreement §4.2: 30-day post-delivery return window.
RETURN_WINDOW_DAYS = 30
RESTOCKING_FEE_PERCENT = 10


def is_order_refundable(order: Order) -> bool:
    return order.settled and order.delivered_on is not None


def is_refund_window_open(request: RefundRequest, order: Order) -> bool:
    if order.delivered_on is None:
        return False
    return request.requested_on <= order.delivered_on + timedelta(days=RETURN_WINDOW_DAYS)


def refundable_amount_cents(order: Order) -> int:
    if order.damaged_on_arrival:
        return order.total_cents
    fee = order.total_cents * RESTOCKING_FEE_PERCENT // 100
    return order.total_cents - fee


def liable_party(order: Order) -> LiableParty:
    return LiableParty.MERCHANT if order.damaged_on_arrival else LiableParty.PROCESSOR


def decide_refund(request: RefundRequest, order: Order) -> RefundDecision:
    if order.already_refunded:
        return RefundDecision(approved=False, reason=DenialReason.ALREADY_REFUNDED)
    if not is_order_refundable(order):
        return RefundDecision(approved=False, reason=DenialReason.ORDER_NOT_SETTLED)
    if not is_refund_window_open(request, order):
        return RefundDecision(approved=False, reason=DenialReason.WINDOW_CLOSED)
    return RefundDecision(
        approved=True,
        amount_cents=refundable_amount_cents(order),
        paid_by=liable_party(order),
    )
```

**Pure behavioral tests (`tests/test_refund_rules.py`):**

```python
from datetime import date

from refunds.rules import decide_refund, is_refund_window_open, refundable_amount_cents
from refunds.types import DenialReason, LiableParty, Order, RefundRequest


def _order(*, damaged: bool = False, settled: bool = True, refunded: bool = False) -> Order:
    return Order(
        id="ord_1",
        total_cents=10_000,
        settled=settled,
        delivered_on=date(2026, 7, 1),
        damaged_on_arrival=damaged,
        already_refunded=refunded,
    )


def test_customer_can_return_damaged_goods_for_a_full_refund():
    decision = decide_refund(RefundRequest(requested_on=date(2026, 7, 5)), _order(damaged=True))
    assert decision.approved
    assert decision.amount_cents == 10_000
    assert decision.paid_by is LiableParty.MERCHANT


def test_undamaged_return_withholds_the_restocking_fee():
    assert refundable_amount_cents(_order(damaged=False)) == 9_000


def test_refund_is_allowed_on_day_30_and_denied_on_day_31():
    assert is_refund_window_open(RefundRequest(requested_on=date(2026, 7, 31)), _order())
    assert not is_refund_window_open(RefundRequest(requested_on=date(2026, 8, 1)), _order())


def test_late_refund_request_is_denied_because_window_closed():
    decision = decide_refund(RefundRequest(requested_on=date(2026, 8, 1)), _order())
    assert not decision.approved
    assert decision.reason is DenialReason.WINDOW_CLOSED
```

**Transactional boundary (`refunds/handler.py`):**

```python
def handle_refund_request(order_id: str, request: RefundRequest) -> RefundDecision:
    with db.transaction():
        # Row lock prevents two concurrent requests from double-refunding.
        order = orders_repo.get_for_update(order_id)              # gather + lock
        decision = decide_refund(request, order)                  # decide (pure)
        if decision.approved:                                     # perform
            orders_repo.mark_refund_approved(order_id, decision)
            outbox.enqueue(
                "payments.credit",
                idempotency_key=f"refund:{order_id}",
                payload={
                    "order_id": order_id,
                    "amount_cents": decision.amount_cents,
                    "paid_by": decision.paid_by.value,
                },
            )
        outbox.enqueue("notifications.refund_outcome", payload={"order_id": order_id, "decision": decision})
    return decision
```

---

## Schema changes: expand-and-contract (real two-way doors)

Never couple a breaking schema change and application code in one commit.
For zero-downtime rolling deploys where old and new pods run side-by-side:

1. **Expand (PR 1):** Add the new column nullable or with a safe default.
2. **Code (PR 2):** Deploy code that reads and writes the new column (with
   pure rule tests + DB integration tests).
3. **Backfill / constrain (PR 3):** Backfill existing rows, then add
   `NOT NULL` / indexes concurrently.
4. **Contract (PR 4, later):** Drop obsolete columns only after no running
   version reads them.

Every step is independently revertible.

---

## Feature flags: sunset dates without blocking hotfixes

Every temporary feature flag should declare an owner and a sunset date:

```python
INSTANT_REFUNDS_FLAG = FeatureFlag(
    name="instant_refunds",
    owner="payments-team",
    sunset=date(2026, 10, 1),
)
```

Enforce sunset hygiene with a **scheduled daily/weekly job** (Slack alert or
auto-opened cleanup ticket) — **never fail CI on `today > sunset`**, or an
unrelated expired flag will block an urgent 2am production hotfix.

---

## The dispute test

When reviewing decision logic, ask:

- **Can you point to the rule?** "When do we charge the restocking fee?"
  resolves to one named function, not an archaeology dig.
- **Can you test it without production state?** If testing a rule needs a
  live DB or mock jungle, decision logic and I/O are entangled — split them.
- **Is the boundary safe under concurrency?** Can two concurrent requests
  read the same facts and double-act? Protect mutable state with row locks
  or optimistic concurrency + idempotency.
- **Is a change localized?** Tweaking one policy should touch one slice and
  its tests, not six files across the repo.
- **Counter-test:** *Does this function name a real rule, or just satisfy a
  metric?* If no one would cite it, inline it.

### When not to use it

Skip for plain CRUD, pure data pipelines/ETL, UI layout/styling, or
throwaway prototypes where the rules are still being discovered.

---

## What changed in v0.8.0

Based on production experience with long-lived codebases:

- **Dropped mandatory legal vocabulary and folder layout** (`contract/`,
  `precedents/`, `clauses`, `docket`, `grievances`, `recitals`). Host-idiomatic
  naming is now the default, eliminating the Full vs. Friendly split.
- **Replaced party-based file slicing with vertical capability slices** to
  prevent scattered features, circular imports, god `definitions.py` files,
  and fake modules for implicit infrastructure actors.
- **Retired the bespoke `Schedules` + `machinery/` inner-platform** (custom
  caching wrappers, in-memory `list[datetime]` rate limiters, `<ContractForm />`,
  `RecordTerms` ORM mirrors). Keep policy values declarative and use
  battle-tested infrastructure.
- **Fixed concurrency and migration contradictions:** pure decisions now run
  inside real DB transactions with outbox/idempotency; single-commit 3-part
  migrations are replaced by expand-and-contract deploys.
- **Changed feature-flag sunset enforcement** from CI failure to scheduled
  alerts so expired flags never block hotfixes.
- **Allowed "why" comments** and dropped AST coverage-theater structural
  tests in favor of real boundary integration tests.
