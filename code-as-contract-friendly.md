# Code as a Contract (friendly)

Friendly mode blends the Code-as-Contract principles into the code that is already there. The quality bar is the same: the code does what it is meant to do, and a test proves it. It adds no folders and no vocabulary. A reviewer who never heard of the pattern sees clean code and good tests.

Prefer the change that is easy to undo. When two designs do the same job, deactivate before you delete, add before you replace, and keep the old path until the new one is proven. This is a preference, not a gate: keep going. If only an irreversible step will do, put it last and name it in your summary.

## Pick the mode
- The repo already uses Code as a Contract (it has `contract/` and `precedents/`): apply the full pattern. Use `code-as-contract-lean.md`, not this file.
- The repo does not use it, or it is not your repo: use this file.

## Step 0: read the host
Before you write, find out:
- where the repo keeps business rules (`services/`, `domain/`, model methods),
- where tests live, how they are named and which framework runs them,
- how a handler, view or job is laid out.

Put your code there and write it that way. The host's conventions win over this file, except for the two hard rules.

## Think in contract, write in host
In scratch notes, list everyone the change binds: the people (user, admin) and the system parts (database, queue, cache, gateway, scheduler, LLM). Write what each one promises. Each promise becomes a function and a test, in the host's words. Then delete the notes. Nothing of them goes into code, comments, commit messages or the PR text.

## Hard rules
1. **Decide purely, perform at the edge.** A rule is a pure function: facts in, decision out. Pass `now` in. No I/O. The handler gathers the facts, calls the rule and performs the result. It may branch on one field of the decision. It never works a rule out again. If it needs more data, add a field to the decision.
2. **A test is a claim.** Its name is a full sentence that a person could dispute, in the host's naming style. Expected values are literals. No mocks: the rule is pure, so it needs none. Test the rule function, not the handler.

## Do it when the host style allows
- Give each rule value a named constant.
- Give each rule a named function. Do not leave it as an inline `if`.
- Change a rule and its tests in the same commit.

## Example
The host keeps rules in `services/` and tests in `tests/`.

```python
# services/refunds.py
RETURN_WINDOW_DAYS = 30

def can_refund(delivered_on: date, requested_on: date) -> bool:
    return requested_on <= delivered_on + timedelta(days=RETURN_WINDOW_DAYS)

# views/refunds.py
def refund_order(order_id: str, today: date) -> None:
    order = orders.load(order_id)
    if can_refund(order.delivered_on, today):
        payments.refund(order_id)

# tests/test_refunds.py
def test_customer_can_get_a_refund_on_day_30():
    assert can_refund(date(2026, 7, 1), date(2026, 7, 31))

def test_customer_cannot_get_a_refund_on_day_31():
    assert not can_refund(date(2026, 7, 1), date(2026, 8, 1))
```

## Before done
- Both hard rules hold and the host's test command is green.
- The new code is in the host's folders and in the host's style.
- The added lines leave no trace of the pattern. This command prints nothing:
  `git diff -U0 <base> | grep '^+' | grep -iE 'clauses?|precedents?|rulings?|case[- ]law'`
  Ignore a hit only when the word belongs to the host's own domain.
