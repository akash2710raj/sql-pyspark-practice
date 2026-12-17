# Departments above the company average

## Question

Find departments whose average salary is above the company-wide average. Return two columns named `department` and `avg_salary`.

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

| department | avg_salary |
|---|---|
| Data | 103000 |

## My answer

Try it yourself before opening this.

<details>
<summary>Show my answer</summary>

### SQL

**Approach:** Find each department's average in a CTE, then keep the departments that beat the average of all employees, calculated in a subquery.

**Watch out:** Take the company average from the `employees` table, not from the CTE. Averaging the department averages gives every department equal weight, whatever its size (81,833 here instead of 88,889).

```sql
WITH cte1 AS (
  SELECT department, AVG(salary) AS avg_salary
  FROM employees
  GROUP BY department
)
SELECT *
FROM cte1
WHERE avg_salary > (SELECT AVG(salary) FROM employees);
```

### PySpark

**Approach:** Calculate the company average first and bring it back as a number with `collect`. Then average salary by department and keep the departments above that number.

**Watch out:** `agg` returns a DataFrame, not a number, so `collect()[0][0]` is needed to get the value. `collect` sends results to the driver, which is safe here only because there is one row.

```python
from pyspark.sql import functions as F

employees_df = spark.table("employees")

company_avg = employees_df.agg(F.avg("salary")).collect()[0][0]

result = (
    employees_df
    .groupBy("department")
    .agg(F.avg("salary").alias("avg_salary"))
    .filter(F.col("avg_salary") > company_avg)
)

display(result)
```

### PySpark without `collect`

**Approach:** Keep the company average as a one-row DataFrame, attach it to every department with `crossJoin`, filter, then select the two output columns.

**Watch out:** Cross joins are usually expensive because every row pairs with every row. This one is cheap because one side has a single row.

```python
from pyspark.sql import functions as F

employees_df = spark.table("employees")

company_df = employees_df.agg(F.avg("salary").alias("company_avg"))

result = (
    employees_df
    .groupBy("department")
    .agg(F.avg("salary").alias("avg_salary"))
    .crossJoin(company_df)
    .filter(F.col("avg_salary") > F.col("company_avg"))
    .select("department", "avg_salary")
)

display(result)
```

</details>
