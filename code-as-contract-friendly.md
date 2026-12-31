# Code as a Contract (friendly · v0.8.0)

In v0.8.0, **host-idiomatic style is the default** — there is no separate legal-vocabulary mode to hide. This file is a short checklist for applying Code-as-Contract principles cleanly inside any existing repository.

Prefer the change that is easy to undo: deactivate before delete, add before replace, and use expand-and-contract for schema changes so every deploy is independently rollback-safe.

## Step 0: Read the host
Before you write, find out:
- where the repo keeps business rules (vertical feature slices, `services/`, `domain/`),
- where tests live, how they are named, and which framework runs them,
- how handlers, DB transactions, queues, and migrations are laid out.

Put your code there and match the host's conventions.

## Think in parties, write in host
In scratch notes, list everyone the change binds: the people (user, admin) and the system parts (database, queue, cache, gateway, scheduler, LLM). Turn each real obligation into a rule, constant, constraint, or test in the host's own words, then delete the notes.

## Core rules
1. **Decide purely, perform inside real boundaries.** A rule is a pure function: facts in, decision out, `now` passed in, no I/O. The handler gathers facts, calls the rule, and performs using only the decision's fields — never re-deriving a rule. When mutating state, run `gather → decide → persist` inside a DB transaction (row lock or optimistic version check) and use idempotency keys / transactional outbox for external calls.
2. **Test rules with zero mocks; test boundaries for real.** Domain test names are clear behavioral sentences with literal expected values and no mocks. Pair them with real integration tests for transactions, locks, and persistence.
3. **Name rules and constants.** Avoid magic numbers and buried inline policy `if`s. Skip redundant "what" comments, but keep "why" comments (regulatory links, incident context, trade-offs).
4. **Use real infrastructure.** Keep TTLs, rate limits, retries, and flag sunset dates declarative, but use the host's real tools (Redis, queue broker, ORM, form libs) rather than inventing generic wrappers. Alert on expired feature flags via cron/Slack — never fail CI.

## Example
```python
# services/refunds.py
RETURN_WINDOW_DAYS = 30

def can_refund(delivered_on: date, requested_on: date) -> bool:
    return requested_on <= delivered_on + timedelta(days=RETURN_WINDOW_DAYS)

# views/refunds.py
def refund_order(order_id: str, today: date) -> None:
    with db.transaction():
        order = orders.get_for_update(order_id)
        if can_refund(order.delivered_on, today):
            outbox.enqueue_refund(order_id)

# tests/test_refunds.py
def test_customer_can_get_a_refund_on_day_30():
    assert can_refund(date(2026, 7, 1), date(2026, 7, 31))

def test_customer_cannot_get_a_refund_on_day_31():
    assert not can_refund(date(2026, 7, 1), date(2026, 8, 1))
```

## Before done
- Pure rule tests pass with zero mocks; boundary integration tests pass.
- Code lives in the host's folders and matches its style.
- Schema changes use expand-and-contract; rule + test changes land together.
