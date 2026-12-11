# SQL Practice Solutions

SQL queries and problem-solving solutions using **MySQL**.

## Sample Schema

```sql
-- Sample tables used across the examples:
-- employees (emp_id, name, department_id, manager_id, salary, hire_date)
-- departments (department_id, department_name, location)
```

---

## 1. Basic SQL (`SELECT`, `WHERE`, `DISTINCT`)

```sql
-- Select all columns from employees
SELECT * FROM employees;

-- Find employees earning more than 50000
SELECT * FROM employees WHERE salary > 50000;

-- Get unique department IDs
SELECT DISTINCT department_id FROM employees;
```

---

## 2. Filtering (`AND`, `OR`, `LIKE`, `BETWEEN`)

```sql
-- Employees in department 10 earning more than 60000
SELECT name, salary
FROM employees
WHERE department_id = 10 AND salary > 60000;

-- Employees in department 10 or 20
SELECT name, department_id
FROM employees
WHERE department_id = 10 OR department_id = 20;

-- Employees whose name starts with 'A'
SELECT * FROM employees WHERE name LIKE 'A%';

-- Employees earning between 40000 and 70000
SELECT name, salary
FROM employees
WHERE salary BETWEEN 40000 AND 70000;
```

---

## 3. Aggregate Functions (`COUNT`, `SUM`, `AVG`, `MIN`, `MAX`)

```sql
-- Total number of employees
SELECT COUNT(*) AS total_employees FROM employees;

-- Total salary payout
SELECT SUM(salary) AS total_salary FROM employees;

-- Average, minimum, and maximum salary
SELECT AVG(salary) AS avg_salary, MIN(salary) AS min_salary, MAX(salary) AS max_salary
FROM employees;
```

---

## 4. Grouping (`GROUP BY`, `HAVING`)

```sql
-- Number of employees and average salary per department
SELECT department_id, COUNT(*) AS emp_count, AVG(salary) AS avg_salary
FROM employees
GROUP BY department_id;

-- Departments with more than 5 employees
SELECT department_id, COUNT(*) AS emp_count
FROM employees
GROUP BY department_id
HAVING COUNT(*) > 5;
```

---

## 5. Joins (`INNER`, `LEFT`, `RIGHT`, `FULL OUTER`, `SELF`, `CROSS`)

```sql
-- INNER JOIN: Employees with their matching department
SELECT e.name, d.department_name
FROM employees e
INNER JOIN departments d ON e.department_id = d.department_id;

-- LEFT JOIN: All employees, even if they have no department assigned
SELECT e.name, d.department_name
FROM employees e
LEFT JOIN departments d ON e.department_id = d.department_id;

-- RIGHT JOIN: All departments, even if they have no employees
SELECT e.name, d.department_name
FROM employees e
RIGHT JOIN departments d ON e.department_id = d.department_id;

-- FULL OUTER JOIN (MySQL equivalent using UNION)
SELECT e.name, d.department_name
FROM employees e
LEFT JOIN departments d ON e.department_id = d.department_id
UNION
SELECT e.name, d.department_name
FROM employees e
RIGHT JOIN departments d ON e.department_id = d.department_id;

-- SELF JOIN: Employees along with their manager's name
SELECT e.name AS employee_name, m.name AS manager_name
FROM employees e
LEFT JOIN employees m ON e.manager_id = m.emp_id;

-- CROSS JOIN: All possible employee-department pairs
SELECT e.name, d.department_name
FROM employees e
CROSS JOIN departments d;
```

---

## 6. Subqueries (Nested Queries)

```sql
-- Scalar Subquery: Employees earning more than the company average salary
SELECT name, salary
FROM employees
WHERE salary > (SELECT AVG(salary) FROM employees);

-- Subquery with IN: Employees working in departments located in 'New York'
SELECT name, department_id
FROM employees
WHERE department_id IN (
    SELECT department_id
    FROM departments
    WHERE location = 'New York'
);

-- Subquery with NOT IN: Departments with no employees
SELECT department_name
FROM departments
WHERE department_id NOT IN (
    SELECT DISTINCT department_id
    FROM employees
    WHERE department_id IS NOT NULL
);

-- Correlated Subquery: Employees earning more than their own department's average
SELECT e.name, e.department_id, e.salary
FROM employees e
WHERE e.salary > (
    SELECT AVG(e2.salary)
    FROM employees e2
    WHERE e2.department_id = e.department_id
);

-- Subquery with EXISTS: Departments that have at least one employee earning > 80000
SELECT d.department_name
FROM departments d
WHERE EXISTS (
    SELECT 1
    FROM employees e
    WHERE e.department_id = d.department_id AND e.salary > 80000
);

-- Subquery in FROM (Derived Table): Average of department maximum salaries
SELECT AVG(max_sal) AS avg_top_salary
FROM (
    SELECT department_id, MAX(salary) AS max_sal
    FROM employees
    GROUP BY department_id
) AS dept_max;
```

---

## 7. Interview Questions

```sql
-- Find the second highest salary
SELECT DISTINCT salary
FROM employees
ORDER BY salary DESC
LIMIT 1 OFFSET 1;

-- Alternative: Second highest salary using a subquery
SELECT MAX(salary) AS second_highest_salary
FROM employees
WHERE salary < (SELECT MAX(salary) FROM employees);

-- Find duplicate employee names
SELECT name, COUNT(*) AS occurrences
FROM employees
GROUP BY name
HAVING COUNT(*) > 1;
```

---

## 8. Advanced Basics (`LIMIT`, `OFFSET`)

```sql
-- Top 3 highest paid employees
SELECT name, salary
FROM employees
ORDER BY salary DESC
LIMIT 3;

-- Pagination: Skip first 10 rows and fetch next 5 rows
SELECT emp_id, name, salary
FROM employees
ORDER BY emp_id
LIMIT 5 OFFSET 10;
```
