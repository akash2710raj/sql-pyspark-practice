# Customers with more than two orders

## Question

Find customers with more than two distinct orders. Return two columns named `customer` and `order_count`.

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
```

## Expected output

| customer | order_count |
|---|---|
| Anil | 3 |

## My answer

Try it yourself before opening this.

<details>
<summary>Show my answer</summary>

### SQL

**Approach:** Group orders by customer, count the distinct order IDs and keep the groups above 2 with `HAVING`.

**Watch out:** `COUNT(*)` counts the duplicated order 106 twice and gives Anil 4. Use `HAVING`, not `WHERE`, because the filter is on an aggregate.

```sql
SELECT customer,
       COUNT(DISTINCT order_id) AS order_count
FROM orders
GROUP BY customer
HAVING COUNT(DISTINCT order_id) > 2;
```

### PySpark

**Approach:** Keep one row per `order_id`, count the orders for each customer, then filter the counts above 2.

**Watch out:** Without `dropDuplicates`, the count includes order 106 twice. A `filter` after `agg` works like `HAVING` in SQL.

```python
from pyspark.sql import functions as F

orders_df = spark.table("orders")

result = (
    orders_df
    .dropDuplicates(["order_id"])
    .groupBy(F.col("customer"))
    .agg(F.count("order_id").alias("order_count"))
    .filter(F.col("order_count") > 2)
)

display(result)
```

</details>
