# Total order amount per city

## Question

Show the total order amount per city, counting the duplicated order only once. Include only cities that have orders. Return two columns named `city` and `total_amount`.

## Sample data

Made-up data. Run this in a Databricks SQL cell before solving.

```sql
CREATE OR REPLACE TEMP VIEW orders AS
SELECT order_id, customer, CAST(order_date AS DATE) AS order_date, amount FROM VALUES
 (101,'Anil','2026-11-01',500),
 (102,'Bina','2026-11-01',900),
 (103,'Anil','2026-11-02',300),
 (104,'Chet','2026-11-03',700),
 (105,'Bina','2026-11-04',400),
 (106,'Anil','2026-11-05',800),
 (106,'Anil','2026-11-05',800),
 (107,'Chet','2026-11-08',200)
AS t(order_id, customer, order_date, amount);

CREATE OR REPLACE TEMP VIEW customers AS
SELECT * FROM VALUES
 ('Anil','Pune'), ('Bina','Delhi'), ('Chet','Pune'), ('Divya','Chennai')
AS t(customer, city);
```

## Expected output

Row order does not matter.

| city | total_amount |
|---|---|
| Pune | 2500 |
| Delhi | 1300 |

## My answer

Try it yourself before opening this.

<details>
<summary>Show my answer</summary>

### SQL

**Approach:** Remove the duplicate order with `DISTINCT` in a CTE, join to `customers` to get each order's city, then sum by city.

**Watch out:** Remove the duplicate before summing, or Pune comes to 3300. `SUM(DISTINCT amount)` is not a fix, because it also drops different orders that have the same amount.

```sql
WITH unique_orders AS (
  SELECT DISTINCT order_id, customer, order_date, amount
  FROM orders
)
SELECT c.city,
       SUM(o.amount) AS total_amount
FROM customers c
INNER JOIN unique_orders o
  ON o.customer = c.customer
GROUP BY c.city;
```

### PySpark

**Approach:** Keep one row per `order_id` with `dropDuplicates`, join to `customers`, then sum the amount by city.

**Watch out:** `dropDuplicates(["order_id"])` keeps one row per ID, but which one is not guaranteed. That is fine here because the two rows are identical. If they differed, choose the row to keep with `row_number`.

```python
from pyspark.sql import functions as F

orders_df = spark.table("orders")
customers_df = spark.table("customers")

result = (
    orders_df
    .dropDuplicates(["order_id"])
    .alias("o")
    .join(
        customers_df.alias("c"),
        F.col("o.customer") == F.col("c.customer"),
        "inner"
    )
    .groupBy(F.col("c.city"))
    .agg(F.sum(F.col("o.amount")).alias("total_amount"))
)

display(result)
```

</details>
