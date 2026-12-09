# Typed boundaries

An external payload uses strings, but the decision uses an `OrderStatus`. A named result gives each field meaning without relying on tuple order. Only the boundary deals in wire dictionaries. This example uses Python 3.11's `StrEnum`; use a version-compatible enum if the repo targets older Python.

```python
from collections.abc import Mapping
from dataclasses import dataclass
from enum import StrEnum


class OrderStatus(StrEnum):
    READY = "ready"
    HELD = "held"


@dataclass(frozen=True)
class QueueDecision:
    order_id: str
    should_queue: bool


def decide_queue(*, order_id: str, status: OrderStatus) -> QueueDecision:
    return QueueDecision(order_id=order_id, should_queue=status == OrderStatus.READY)


def handle_order(payload: Mapping[str, object]) -> dict[str, str | bool]:
    order_id = payload.get("order_id")
    status = payload.get("status")
    if not isinstance(order_id, str) or not isinstance(status, str):
        raise ValueError("order_id and status must be strings")

    decision = decide_queue(order_id=order_id, status=OrderStatus(status))
    return {"order_id": decision.order_id, "should_queue": decision.should_queue}
```

An unknown status raises `ValueError` during conversion. If the framework already validates a typed request model, reuse that validation rather than adding these checks again.
