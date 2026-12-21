# Customers who never ordered

## Question

Find customers who have never placed an order. Return two columns named `customer` and `city`.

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

| customer | city |
|---|---|
| Divya | Chennai |

## My answer

Try it yourself before opening this.

<details>
<summary>Show my answer</summary>

### SQL

**Approach:** An anti join keeps only the rows of `customers` that have no matching row in `orders`.

**Watch out:** `ANTI JOIN` works in Databricks but not in most other databases, where `NOT EXISTS` does the same job. Only columns from `customers` can be selected.

```sql
SELECT c.customer AS customer,
       c.city AS city
FROM customers c
ANTI JOIN orders o
  ON o.customer = c.customer;
```

### PySpark

**Approach:** Anti join `customers` to `orders` on the customer name, which keeps the customers with no order.

**Watch out:** An anti join returns columns from the left DataFrame only, so nothing from `orders` can be selected. `"anti"` and `"left_anti"` mean the same.

```python
from pyspark.sql import functions as F

customers_df = spark.table("customers")
orders_df = spark.table("orders")

result = (
    customers_df.alias("c")
    .join(
        orders_df.alias("o"),
        F.col("c.customer") == F.col("o.customer"),
        "anti"
    )
    .select(F.col("c.customer"), F.col("c.city"))
)

display(result)
```

</details>
