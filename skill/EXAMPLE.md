# Worked examples (v0.8.0)

Both examples use **vertical feature slices** in normal Python — pure decision
rules with zero-mock behavioral tests, paired with real transactional
boundaries at the edge.

---

## Example 1: Refund policy (decision-shaped)

### Design scratch work (dropped after drafting)
Before writing code, list every party and its obligations:
- **Customer:** may request a refund within 30 days of delivery.
- **Merchant:** pays full refund on damaged goods; otherwise withholds 10% restocking fee.
- **Payment processor:** order must be settled before refunding; bears cost of non-damaged refunds.
- **Database:** must prevent double-refunding under concurrent requests (row lock + `already_refunded` state).
- **Queue / Outbox:** at-least-once delivery, so payment credit must carry an idempotency key.

### Layout
```
refunds/
  types.py
  rules.py
  handler.py
tests/
  test_refund_rules.py
  test_refund_handler_int.py
```

### Types (`refunds/types.py`)
```python
from dataclasses import dataclass
from datetime import date
from enum import Enum


class LiableParty(Enum):
    MERCHANT = "merchant"
    PROCESSOR = "payment_processor"


class DenialReason(Enum):
    ALREADY_REFUNDED = "already_refunded"
    ORDER_NOT_SETTLED = "order_not_settled"
    WINDOW_CLOSED = "window_closed"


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

### Pure rules (`refunds/rules.py`)
```python
from datetime import timedelta

from refunds.types import DenialReason, LiableParty, Order, RefundDecision, RefundRequest

# Card-network merchant agreement §4.2: 30-day post-delivery return window.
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

### Behavioral tests (`tests/test_refund_rules.py`)
Pure unit tests — zero mocks, literal expected values, readable claims:

```python
from datetime import date

from refunds.rules import (
    decide_refund,
    is_order_refundable,
    is_refund_window_open,
    liable_party,
    refundable_amount_cents,
)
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


def test_customer_can_request_a_refund_on_day_30():
    assert is_refund_window_open(RefundRequest(requested_on=date(2026, 7, 31)), _order())


def test_customer_is_refused_a_refund_on_day_31():
    assert not is_refund_window_open(RefundRequest(requested_on=date(2026, 8, 1)), _order())


def test_unsettled_order_is_not_refundable():
    assert not is_order_refundable(_order(settled=False))


def test_merchant_withholds_restocking_fee_on_undamaged_return():
    assert refundable_amount_cents(_order(damaged=False)) == 9_000


def test_merchant_refunds_damaged_goods_in_full():
    assert refundable_amount_cents(_order(damaged=True)) == 10_000


def test_merchant_bears_damage_and_processor_bears_the_rest():
    assert liable_party(_order(damaged=True)) is LiableParty.MERCHANT
    assert liable_party(_order(damaged=False)) is LiableParty.PROCESSOR


def test_damaged_goods_return_is_approved_for_full_amount_from_merchant():
    decision = decide_refund(RefundRequest(requested_on=date(2026, 7, 5)), _order(damaged=True))
    assert decision.approved
    assert decision.amount_cents == 10_000
    assert decision.paid_by is LiableParty.MERCHANT


def test_already_refunded_order_is_denied():
    decision = decide_refund(RefundRequest(requested_on=date(2026, 7, 5)), _order(refunded=True))
    assert not decision.approved
    assert decision.reason is DenialReason.ALREADY_REFUNDED
```

### Transactional boundary (`refunds/handler.py`)
The pure decision runs *inside* the DB transaction under a row lock, and
external side effects go through a transactional outbox with an idempotency key:

```python
def handle_refund_request(order_id: str, request: RefundRequest) -> RefundDecision:
    with db.transaction():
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
        outbox.enqueue(
            "notifications.refund_outcome",
            payload={"order_id": order_id, "decision": decision},
        )
    return decision
```

---

## Example 2: Support-ticket SLA (obligation-shaped)

Not every domain is approve/deny. Here the system has recurring obligations:
warn the customer before breach, escalate overdue tickets, and record an audit
entry without duplicating alerts across sweeps.

### Layout
```
sla/
  types.py
  rules.py
  sweep.py
tests/
  test_sla_rules.py
```

### Types (`sla/types.py`)
```python
from dataclasses import dataclass
from datetime import datetime
from enum import Enum


class Severity(Enum):
    LOW = "low"
    HIGH = "high"


@dataclass(frozen=True)
class Ticket:
    id: str
    severity: Severity
    opened_at: datetime
    first_response_at: datetime | None
    warned: bool = False
    escalated: bool = False


@dataclass(frozen=True)
class SlaAction:
    warn_customer: bool = False
    escalate: bool = False
    in_breach: bool = False
```

### Pure rules (`sla/rules.py`)
```python
from datetime import datetime, timedelta

from sla.types import Severity, SlaAction, Ticket

RESPONSE_WINDOW = {
    Severity.LOW: timedelta(hours=24),
    Severity.HIGH: timedelta(hours=4),
}
WARNING_LEAD_TIME = timedelta(hours=1)


def response_deadline(ticket: Ticket) -> datetime:
    return ticket.opened_at + RESPONSE_WINDOW[ticket.severity]


def is_in_breach(ticket: Ticket, now: datetime) -> bool:
    if ticket.first_response_at is not None:
        return False
    return now > response_deadline(ticket)


def should_warn_customer(ticket: Ticket, now: datetime) -> bool:
    if ticket.first_response_at is not None or ticket.warned:
        return False
    warn_from = response_deadline(ticket) - WARNING_LEAD_TIME
    return warn_from <= now <= response_deadline(ticket)


def should_escalate(ticket: Ticket, now: datetime) -> bool:
    return is_in_breach(ticket, now) and not ticket.escalated


def evaluate_ticket_sla(ticket: Ticket, now: datetime) -> SlaAction:
    return SlaAction(
        warn_customer=should_warn_customer(ticket, now),
        escalate=should_escalate(ticket, now),
        in_breach=is_in_breach(ticket, now),
    )
```

### Behavioral tests (`tests/test_sla_rules.py`)
```python
from datetime import datetime

from sla.rules import evaluate_ticket_sla, is_in_breach, response_deadline, should_warn_customer
from sla.types import Severity, Ticket

OPENED = datetime(2026, 7, 14, 8, 0)


def _ticket(*, answered_at: datetime | None = None, warned: bool = False, escalated: bool = False) -> Ticket:
    return Ticket(
        id="t_1",
        severity=Severity.HIGH,
        opened_at=OPENED,
        first_response_at=answered_at,
        warned=warned,
        escalated=escalated,
    )


def test_high_severity_ticket_is_due_four_hours_after_opening():
    assert response_deadline(_ticket()) == datetime(2026, 7, 14, 12, 0)


def test_unanswered_ticket_breaches_one_minute_past_deadline():
    assert is_in_breach(_ticket(), datetime(2026, 7, 14, 12, 1))


def test_answered_ticket_is_never_in_breach():
    assert not is_in_breach(_ticket(answered_at=datetime(2026, 7, 14, 9, 0)), datetime(2026, 7, 14, 13, 0))


def test_customer_is_warned_within_one_hour_of_deadline_once():
    assert should_warn_customer(_ticket(warned=False), datetime(2026, 7, 14, 11, 30))
    assert not should_warn_customer(_ticket(warned=True), datetime(2026, 7, 14, 11, 30))


def test_missed_deadline_triggers_escalation():
    action = evaluate_ticket_sla(_ticket(), datetime(2026, 7, 14, 12, 1))
    assert action.in_breach
    assert action.escalate
```

### Sweep boundary (`sla/sweep.py`)
```python
from datetime import datetime

from sla.rules import evaluate_ticket_sla


def run_sla_sweep(now: datetime) -> None:
    for ticket_id in tickets_repo.open_ticket_ids():
        with db.transaction():
            ticket = tickets_repo.get_for_update(ticket_id)       # gather + lock
            action = evaluate_ticket_sla(ticket, now)             # decide (pure)
            if action.warn_customer:
                tickets_repo.mark_warned(ticket.id, now)
                outbox.enqueue("notifications.sla_warning", idempotency_key=f"sla-warn:{ticket.id}")
            if action.escalate:
                tickets_repo.mark_escalated(ticket.id, now)
                outbox.enqueue("escalations.page", idempotency_key=f"sla-esc:{ticket.id}")
```
