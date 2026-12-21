# Top 3 salaries in each department

## Question

Find the employees with the top 3 distinct salaries in each department. Return three columns named `department`, `name` and `salary`.

## Sample data

Made-up data. Run this in a Databricks SQL cell before solving.

```sql
CREATE OR REPLACE TEMP VIEW employees AS
SELECT * FROM VALUES
 (1,'Asha','Data',90000,CAST(NULL AS INT)),
 (2,'Ravi','Data',120000,1),
 (3,'Meena','Data',120000,1),
 (4,'John','HR',60000,5),
 (5,'Sara','HR',75000,CAST(NULL AS INT)),
 (6,'Imran','Sales',80000,CAST(NULL AS INT)),
 (7,'Neha','Sales',70000,6),
 (8,'Vikram','Data',100000,1),
 (9,'Priya','Data',85000,1)
AS t(emp_id, name, department, salary, manager_id);
```

## Expected output

Row order does not matter.

| department | name | salary |
|---|---|---|
| Data | Ravi | 120000 |
| Data | Meena | 120000 |
| Data | Vikram | 100000 |
| Data | Asha | 90000 |
| HR | Sara | 75000 |
| HR | John | 60000 |
| Sales | Imran | 80000 |
| Sales | Neha | 70000 |

## My answer

Try it yourself before opening this.

<details>
<summary>Show my answer</summary>

### SQL

**Approach:** Rank salaries from highest to lowest within each department with `DENSE_RANK`, then keep ranks 1 to 3 in an outer query.

**Watch out:** `ROW_NUMBER` or `RANK` would drop Asha, because the two 120000 rows use up two positions. The filter needs an outer query, because `WHERE` runs before window functions.

```sql
WITH cte1 AS (
  SELECT department, name, salary,
         DENSE_RANK() OVER (PARTITION BY department ORDER BY salary DESC) AS dr
  FROM employees
)
SELECT department, name, salary
FROM cte1
WHERE dr <= 3;
```

### PySpark

**Approach:** Partition a window by department with salaries in descending order, add `dense_rank`, keep ranks 1 to 3 and drop the rank column.

**Watch out:** `desc` belongs on the salary column, not on the window. Use `<= 3`, because `< 3` keeps only the top 2.

```python
from pyspark.sql import functions as F, Window

employees_df = spark.table("employees")

win_fun = Window.partitionBy(F.col("department")).orderBy(F.col("salary").desc())

result = (
    employees_df
    .select(
        F.col("department"),
        F.col("name"),
        F.col("salary"),
        F.dense_rank().over(win_fun).alias("dr")
    )
    .filter(F.col("dr") <= 3)
    .drop("dr")
)

display(result)
```

</details>
