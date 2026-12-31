# Code as a Contract (lean · v0.8.0)

Think of business logic as a contract between parties (explicit actors + implicit systems). Write it as normal, idiomatic code in the host repo — no legal jargon, no forced `contract/` or `precedents/` folders.

Prefer the two-way door: choose reversible changes (deactivate before delete, add before replace, expand-and-contract migrations so every deploy is rollback-safe).

## Rules
1. **List parties as scratch work first.** Explicit (user, admin, merchant) and implicit (DB, queue, cache, gateway, scheduler, LLM). Turn every real obligation into a rule, constant, constraint, or test, then delete the notes. Do **not** split files by party — organize by **vertical feature slice** (`refunds/`, `sla/`).
2. **Name every rule and value.** Pure functions (`facts + now → decision`, no I/O) and named constants (`RETURN_WINDOW_DAYS = 30`). No magic numbers or unnamed inline policy `if`s. Private helpers are `_private`.
3. **Keep the top-level decision flat.** One readable function calls the named rules and returns a frozen decision dataclass.
4. **Perform inside real boundaries.** Handler gathers facts, calls the pure decision, and acts only on decision fields — never re-derives a rule. For mutable state, run `gather → decide → persist` **inside a DB transaction** (`FOR UPDATE` / optimistic lock) and use idempotency keys + transactional outbox for external side effects.
5. **Behavioral tests, zero mocks for rules.** Full-sentence test names, literal expected values, public rule functions only. Pair with real integration tests at the DB/boundary layer. No AST coverage-theater tests.
6. **Skip "what" comments; keep "why" comments.** Don't restate code in docstrings, but do document regulatory links, incident context, or non-obvious trade-offs.
7. **Use real infra for operational policies.** Keep TTLs, retry limits, rate limits, and flag sunset dates declarative — don't build a bespoke `machinery/` framework. Alert on expired feature flags via cron/Slack, never fail CI. Use expand-and-contract for schema changes, never single-commit breaking migrations.
8. **Amend rule + tests together** in the same commit.

## Example
```python
# refunds/rules.py
RETURN_WINDOW_DAYS = 30

def is_refund_window_open(delivered_on: date, requested_on: date) -> bool:
    return requested_on <= delivered_on + timedelta(days=RETURN_WINDOW_DAYS)

def decide_refund(order: Order, requested_on: date) -> RefundDecision:
    if not order.settled or order.delivered_on is None:
        return RefundDecision(approved=False, reason=DenialReason.ORDER_NOT_SETTLED)
    if not is_refund_window_open(order.delivered_on, requested_on):
        return RefundDecision(approved=False, reason=DenialReason.WINDOW_CLOSED)
    return RefundDecision(approved=True, amount_cents=order.total_cents)

# refunds/handler.py — pure decision inside a real transaction
def handle_refund(order_id: str, requested_on: date) -> RefundDecision:
    with db.transaction():
        order = orders.get_for_update(order_id)               # gather + lock
        decision = decide_refund(order, requested_on)         # decide (pure)
        if decision.approved:                                 # perform
            outbox.enqueue_refund(order_id, decision.amount_cents)
        orders.save_refund_decision(order_id, decision)
    return decision

# tests/test_refunds.py — pure, zero mocks
def test_customer_can_request_a_refund_on_day_30():
    assert is_refund_window_open(date(2026, 7, 1), date(2026, 7, 31))

def test_customer_is_refused_a_refund_on_day_31():
    assert not is_refund_window_open(date(2026, 7, 1), date(2026, 8, 1))
```

## When not to use
Skip for plain CRUD, pure data pipelines/ETL, UI layout/styling, or throwaway prototypes where rules are still being discovered.

## Before done
- Pure rules in the host's vertical slice; `now` passed in; named constants.
- Handler never re-derives a rule; mutable state protected by transaction/lock + idempotency.
- Rule tests are pure (no mocks, full-sentence names); boundary has real integration coverage.
- Schema changes use expand-and-contract; expired flags warn, never block CI.
