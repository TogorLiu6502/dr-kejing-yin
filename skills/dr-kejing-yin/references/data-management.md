# Data management and SQL

## What one row represents

In class, the same instructor’s office and phone appear on every course row. Changing one copy can create inconsistent answers. Inserting an instructor who has no course yet is awkward. Removing the last course can lose the instructor’s details. Split the concepts into relations, store each fact once and join on keys when reading. These are the update, insertion and deletion anomalies of the original design. (Ninth class. L10, pp. 3–14.)

An entity is something represented in the database. A relation represents instances as rows (tuples) and attributes as columns. In the relational model each cell holds one value, rows are distinguishable, and their physical order carries no meaning. An SQL query needs ORDER BY to guarantee the requested order. The course separates users, applications, the database management system (DBMS) and the stored database. Metadata describe tables, columns and constraints. The DBMS enforces rules and manages access, concurrency and recovery. (L10, pp. 15–29.)

| Term | What to check on an actual row |
| --- | --- |
| Candidate key | A minimal set of attributes that uniquely identifies an entity. Removing a needed attribute loses uniqueness. |
| Primary key (PK) | The chosen candidate key. Values must be unique and non-null. A table can have one PK containing several columns. |
| Composite key | Use a combination when one component can repeat. In EmployeeSkill, (employee_id, skill_id) identifies a person’s record for one skill. Either component alone can recur. |
| Surrogate key | A generated identifier with no business meaning. A separate UNIQUE constraint can still be needed for a business rule. |
| Foreign key (FK) | A child attribute or combination references a key in a parent relation. Many children may share one parent. A nullable FK can represent an unassigned child. A non-null FK value must match an existing referenced row. |
| NULL | An unknown, missing or inapplicable value. Test it with IS NULL or IS NOT NULL. COUNT(column) skips NULL. |

For a many-to-many relationship, create a junction table with one FK to each parent and a key that prevents a repeated pairing if the business rule requires it. ON DELETE CASCADE propagates a parent deletion to referencing children. ON UPDATE CASCADE propagates changes of the referenced key. With a restrictive constraint, changing a referenced parent can be rejected until its children are handled. Trace the effect in the parent-to-child direction. (L10, pp. 30–41, 49–59.)

## Define or change the stored data

DDL changes structure (CREATE, ALTER, DROP). INSERT adds rows, UPDATE changes matching rows, and DELETE removes matching rows while retaining the table structure. Omitting WHERE in an UPDATE or DELETE targets every row. Use the following snippets as written exam examples on invented tables. (L10, pp. 43–66. L11, pp. 50–54.)

```sql
CREATE TABLE Department (
    dept_id INTEGER PRIMARY KEY,
    dept_name VARCHAR(40) NOT NULL
);

CREATE TABLE Employee (
    employee_id INTEGER PRIMARY KEY,
    employee_name VARCHAR(40) NOT NULL,
    dept_id INTEGER,
    salary DECIMAL(8,2) NOT NULL,
    FOREIGN KEY (dept_id) REFERENCES Department(dept_id)
);
```

To add a cross-table relationship with a composite key, the following independent example assumes Employee already exists.

```sql
CREATE TABLE Skill (
    skill_id INTEGER PRIMARY KEY,
    skill_name VARCHAR(40) NOT NULL
);

CREATE TABLE EmployeeSkill (
    employee_id INTEGER NOT NULL,
    skill_id INTEGER NOT NULL,
    skill_level INTEGER NOT NULL,
    PRIMARY KEY (employee_id, skill_id),
    FOREIGN KEY (employee_id) REFERENCES Employee(employee_id),
    FOREIGN KEY (skill_id) REFERENCES Skill(skill_id)
);
```

For example, `INSERT INTO Department (dept_id, dept_name) VALUES (40, 'Audit');` creates one department. `UPDATE Department SET dept_name = 'Internal Audit' WHERE dept_id = 40;` changes that department. `DELETE FROM Department WHERE dept_id = 40;` removes it if constraints permit. `ALTER TABLE Employee ADD COLUMN phone VARCHAR(24);` changes the schema. A phone number is text when leading zeros carry meaning.

## Build the result one stage at a time

Ask in this order. What must one output row mean? Which table has to survive even without a match? Which conditions apply to original rows and which apply to group totals? Which columns and order does the question request? The written clause order is SELECT, FROM with JOIN … ON, WHERE, GROUP BY, HAVING, ORDER BY, LIMIT. To trace the answer, first build the joined rows, then filter rows, form groups, filter groups, project results and sort/limit them. (Tenth class, both parts. L11, pp. 3–32, 53.)

- DISTINCT applies to the whole selected tuple. IN matches a list. BETWEEN includes both endpoints. LIKE uses % for any sequence and _ for one character. “Ends in 01” gives `LIKE '%01'`. AND binds more tightly than OR. Add parentheses to express the intended alternatives.
- COUNT(*) counts rows. COUNT(expr) counts non-null values. COUNT(DISTINCT expr) counts distinct non-null values. SUM, AVG, MIN and MAX work on the non-null values of their argument. Use AS to name a result.
- GROUP BY gives one row per group. Group on a stable ID when different entities may share a name. Include displayed nonaggregated fields in GROUP BY for a clear, portable exam answer. Use ORDER BY salary DESC, employee_id ASC for deterministic ranking with ties. The course’s MySQL `LIMIT 2, 3` skips two rows and takes up to three. Handle “all tied for highest” with a maximum comparison.
- An INNER JOIN keeps matches. A LEFT JOIN keeps every row from its left input and supplies NULLs for missing right-side columns. RIGHT JOIN reverses the preserved side. Conceptually a FULL OUTER JOIN preserves unmatched rows on both sides. For the MySQL lab, this last result can be expressed by combining a left join with the unmatched rows from the opposite side using UNION ALL.

## Work the same small database

These are original rows, with salary in thousands. Departments are (10, Retail), (20, Support) and (30, Design).

| employee_id | employee_name | dept_id | salary |
| --- | --- | --- | --- |
| 1 | Alia | 10 | 60 |
| 2 | Bo | 10 | 80 |
| 3 | Cal | 10 | 80 |
| 4 | Dee | 20 | 50 |
| 5 | Eli | NULL | 90 |

**Two conditions at two levels.** *List departments with at least two employees who each earn more than 60.* Retain Bo, Cal and Eli at the salary step. Eli has no department, so exclude that row. The two remaining rows form one qualifying group. The result is (10,2).

```sql
SELECT dept_id, COUNT(*) AS qualifying_staff
FROM Employee
WHERE salary > 60 AND dept_id IS NOT NULL
GROUP BY dept_id
HAVING COUNT(*) >= 2;
```

**Change one phrase.** *List every department and its count of employees earning more than 60, including a zero count.* Move the salary condition into ON to keep departments with no qualifying match. Count the child PK. The result is (Retail,2), (Support,0), (Design,0). COUNT(*) would count the NULL-extended row as one.

```sql
SELECT d.dept_name, COUNT(e.employee_id) AS qualifying_staff
FROM Department AS d
LEFT JOIN Employee AS e
    ON e.dept_id = d.dept_id AND e.salary > 60
GROUP BY d.dept_id, d.dept_name
ORDER BY d.dept_id;
```

**Classroom comparison.** *Find employees paid more than the mean of their own department.* The inner average refers to the outer employee’s department. Retail averages 220/3, so Bo and Cal qualify. Dee equals the Support mean. Eli has no department. A noncorrelated average over the entire Employee table would be 72 and would also select Eli.

```sql
SELECT e.employee_name
FROM Employee AS e
WHERE e.salary > (
    SELECT AVG(t.salary)
    FROM Employee AS t
    WHERE t.dept_id = e.dept_id
)
ORDER BY e.employee_id;
```

**Keep ties.** *List every employee with the maximum salary in their own department.* In the previous query, replace `>` with `=` and `AVG` with `MAX`. Both Retail employees earning 80 qualify, as does Dee in Support. A single LIMIT 1 for the whole result would lose departments and ties.

**Find absence.** *Which departments have no employees?* Return the parent when the correlated query finds no matching child. The result is Design. This tests a different condition from “no employees earning more than 60”, which also holds for Support.

```sql
SELECT d.dept_name
FROM Department AS d
WHERE NOT EXISTS (
    SELECT 1 FROM Employee AS e WHERE e.dept_id = d.dept_id
);
```

**Classroom constraint check.** If Employee.dept_id becomes both NOT NULL and an enforced FK, every employee must have a department. In an employee-to-department join on that key, INNER JOIN and an employee-preserving LEFT JOIN now return the same matched pairs. A department may still have zero employees. The displayed example deliberately permits Eli’s NULL department. (L11, pp. 33–49.)

**Historical paper and lab patterns.** Paper A asks for a short SQL keyword explanation plus a valid statement, then gives a school-application schema for creating, inserting, filtering and aggregating. The SQL lab uses listings, hosts and neighbourhoods. For a fresh exercise, change the schema and ask the learner to trace one unmatched row, one tie and one repeated parent. (2024/25 Paper A, Q3 and Q5. SQL lab, pp. 4–14.)
