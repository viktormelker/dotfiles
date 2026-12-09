# Fixture example

The existing `db` fixture owns database setup and teardown. Keep the order ID and the two submissions in the test: they explain what makes this a duplicate. Adapt the imports and fixture to the repository.

```python
from orders import submit_order


def test_submitting_the_same_order_twice_stores_one_order(db):
    order_id = "order-123"

    submit_order(db=db, order_id=order_id)
    submit_order(db=db, order_id=order_id)

    assert db.count_orders(order_id=order_id) == 1
```

If the bug inserts a second row, the test should fail with a count of `2` before the fix and pass with `1` afterward. Don't mock `submit_order` or the database count: this test is meant to check what the production path stores.
