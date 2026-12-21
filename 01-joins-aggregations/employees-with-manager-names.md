# Employees with their manager's name

## Question

List each employee with their manager's name, keeping employees who have no manager. Return two columns named `employee_name` and `manager_name`.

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

| employee_name | manager_name |
|---|---|
| Asha | NULL |
| Ravi | Asha |
| Meena | Asha |
| John | Sara |
| Sara | NULL |
| Imran | NULL |
| Neha | Imran |
| Vikram | Asha |
| Priya | Asha |

## My answer

Try it yourself before opening this.

<details>
<summary>Show my answer</summary>

### SQL

**Approach:** Join `employees` to itself: `e` is the employee and `m` is the manager, matched on `e.manager_id = m.emp_id`. A left join keeps employees who have no manager.

**Watch out:** An inner join would drop Asha, Sara and Imran, whose `manager_id` is NULL.

```sql
SELECT e.name AS employee_name,
       m.name AS manager_name
FROM employees e
LEFT JOIN employees m
  ON e.manager_id = m.emp_id;
```

### PySpark

**Approach:** Use the same DataFrame twice under two aliases, `a` for the employee and `b` for the manager. Left join them on `a.manager_id == b.emp_id`.

**Watch out:** Without aliases, both sides have a `name` column and `F.col("name")` is ambiguous. `how="left"` is what keeps the employees with no manager.

```python
from pyspark.sql import functions as F

employees_df = spark.table("employees")

result = (
    employees_df.alias("a")
    .join(
        employees_df.alias("b"),
        F.col("a.manager_id") == F.col("b.emp_id"),
        how="left"
    )
    .select(
        F.col("a.name").alias("employee_name"),
        F.col("b.name").alias("manager_name")
    )
)

display(result)
```

</details>
