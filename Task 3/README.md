# E-commerce Database Task 3

This task uses the [PostgreSQL schema from Task 1](../Task%201/schema_postgresql.sql).

Both questions use row-level locking inside a transaction on the `Product` table.

## 1. Lock the quantity field of product 211

Question: Write a transaction query to lock the field quantity with product id = 211 from being updated.

PostgreSQL has no column-level locks, so the row of product 211 is locked, which also prevents `stock_quantity` from being updated.

```sql
BEGIN;

SELECT stock_quantity
FROM public.product
WHERE product_id = 211
FOR UPDATE;

COMMIT;
```

## 2. Lock the row of product 211

Question: Write a transaction query to lock row with product id = 211 from being updated.

```sql
BEGIN;

SELECT *
FROM public.product
WHERE product_id = 211
FOR UPDATE;

COMMIT;
```

## Testing

I tested the lock using two sessions:

1. In the first session I ran `BEGIN;` and the `SELECT ... FOR UPDATE` query without committing.
2. In the second session I ran `UPDATE public.product SET stock_quantity = 40 WHERE product_id = 211;`. It kept waiting and did not finish.
3. After running `COMMIT;` in the first session, the update in the second session completed (it had waited about 1 minute).
