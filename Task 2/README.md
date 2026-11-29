# E-commerce Database Task 2

This task uses the [PostgreSQL schema from Task 1](../Task%201/schema_postgresql.sql).

## 1. Search for Products by Keyword

Find all products with `camera` in their name or description, ignoring letter case.

```sql
SELECT *
FROM Product
WHERE LOWER(name) LIKE '%camera%'
   OR LOWER(description) LIKE '%camera%';
```

The pattern matches `camera` anywhere in either field, including within a longer word such as `cameras`.

## 2. Recommend Popular Products
   
Question: Design a query to suggest popular products in the same category for the same author, excluding the purchased product from the recommendations.

Note on the Schema
The current schema (Task 1) has no author/seller column in the Product table, so the solution below relies on same category only, while excluding purchased products.

```sql
SELECT p.product_id,
       p.name,
       p.category_id,
       SUM(od.quantity) AS total_sold
FROM Product p
JOIN Order_details od ON od.product_id = p.product_id
WHERE p.category_id IN (
        SELECT p2.category_id
        FROM Product p2
        WHERE p2.product_id IN (
            SELECT od2.product_id
            FROM Order_details od2
            JOIN Orders o2 ON o2.order_id = od2.order_id
            WHERE o2.customer_id = 10
        )
      )
  AND p.product_id NOT IN (
        SELECT od3.product_id
        FROM Order_details od3
        JOIN Orders o3 ON o3.order_id = od3.order_id
        WHERE o3.customer_id = 10
      )
GROUP BY p.product_id, p.name, p.category_id
ORDER BY total_sold DESC;
```

### Solution 2 - Schema Update

The original schema (Task 1) has no `vendor`/`author` column in the `Product` table. To support the "same author/vendor" condition, a `Vendor` table and a `vendor_id` foreign key were added to `Product` (see the ALTER script above).

-- Add vendor_id column to Product
```sql
ALTER TABLE Product
ADD COLUMN vendor_id INT;
```

```sql
SELECT p.product_id,
       p.name,
       p.category_id,
       p.vendor_id,
       SUM(od.quantity) AS total_sold
FROM Product p
JOIN Order_details od ON od.product_id = p.product_id
WHERE EXISTS (
        SELECT 1
        FROM Order_details od2
        JOIN Orders o2   ON o2.order_id = od2.order_id
        JOIN Product p2  ON p2.product_id = od2.product_id
        WHERE o2.customer_id = 10
          AND p2.category_id = p.category_id
          AND p2.vendor_id   = p.vendor_id
      )
  AND p.product_id NOT IN (
        SELECT od3.product_id
        FROM Order_details od3
        JOIN Orders o3 ON o3.order_id = od3.order_id
        WHERE o3.customer_id = 10
      )
GROUP BY p.product_id, p.name, p.category_id, p.vendor_id
ORDER BY total_sold DESC;
```
