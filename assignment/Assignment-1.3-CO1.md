# DATABASE MANAGEMENT SYSTEMS
**Course Code:** CSA0517 | **Department:** AIML | **Year:** 2026  
**Name:** sheshathri | **Register No:** 1925260316

## Assignment 1.3 – CO1

### Task 7 – Relational Mapping
Map each strong entity to a table with a primary key. Map 1:N links by placing the parent key on the many side. Use a separate table for M:N relationships and multivalued contacts. DISPLAY_SLOT uses the exhibition key and local slot number. Use a supertype table and subtype tables with shared primary keys for overlapping roles.

```sql
PERSON(PersonID PK, GivenName, FamilyName)
PERSON_PHONE(PersonID PK/FK, Phone PK)
LENDER(LenderID PK, PersonID FK)
EMPLOYEE(EmployeeID PK, PersonID FK)
CURATOR(EmployeeID PK/FK)
REGISTRAR(EmployeeID PK/FK)
ARTIFACT(ArtifactID PK, Description, UnitID FK)
LOAN(LoanID PK, LenderID FK, StartDate, Expiry, Status)
LOAN_OBJECT(LoanID PK/FK, ArtifactID PK/FK,
CustodyStart, CustodyEnd, Valuation)
CONDITION_REPORT(ReportID PK, LoanID FK, ArtifactID FK,
ReportDate, Findings)
EXHIBITION(ExhibitionID PK, Name)
DISPLAY_SLOT(ExhibitionID PK/FK, SlotNo PK)
PLACEMENT(PlacementID PK, LoanID FK, ArtifactID FK,
ExhibitionID FK, SlotNo FK)
OWNERSHIP_SHARE(OwnershipID PK, ArtifactID FK,
PersonID FK, Share, StartDate, EndDate)
```

A composite foreign key connects each report to its loan object and each placement to its slot. Historical loans should be protected with ON DELETE RESTRICT; close or archive them instead of deleting them. A person may be both a lender and an employee without duplicating identity.

### Task 8 – Implementation and Instances
Example MySQL 8.0.16+ implementation of the core loan workflow. Create the following tables in an empty database. Additional role, ownership and exhibition tables follow the mapping in Task 7.

```sql
CREATE TABLE lender (
id INT PRIMARY KEY, name VARCHAR(80) NOT NULL);
CREATE TABLE artifact (
id INT PRIMARY KEY, description VARCHAR(100) NOT NULL);
CREATE TABLE loan (
id INT PRIMARY KEY, lender_id INT NOT NULL,
start_date DATE NOT NULL, expiry DATE NOT NULL,
status ENUM('OPEN','CLOSED') NOT NULL,
CHECK(expiry >= start_date),
FOREIGN KEY(lender_id) REFERENCES lender(id));
CREATE TABLE loan_object (
loan_id INT, artifact_id INT,
custody_start DATE NOT NULL, custody_end DATE,
valuation DECIMAL(12,2) CHECK(valuation >= 0),
PRIMARY KEY(loan_id,artifact_id),
CHECK(custody_end IS NULL OR custody_end >= custody_start),
FOREIGN KEY(loan_id) REFERENCES loan(id),
FOREIGN KEY(artifact_id) REFERENCES artifact(id));
CREATE TABLE condition_report (
id INT PRIMARY KEY, loan_id INT NOT NULL,
artifact_id INT NOT NULL, report_date DATE NOT NULL,
findings VARCHAR(200) NOT NULL,
FOREIGN KEY(loan_id,artifact_id)
REFERENCES loan_object(loan_id,artifact_id));
```

**Reproducible loading procedure:** run the following script in a fresh database for each N (100, 1000, 10000, 100000). The fixed seed 4211 selects linked lenders using a deterministic hash. Each loan has two artifacts; every second loan has one report. Change @N and repeat on an empty schema.

```sql
SET @N = 100;
SET @seed = 4211;
SET SESSION cte_max_recursion_depth = 100001;
CREATE TEMPORARY TABLE seq (n INT PRIMARY KEY);
INSERT INTO seq
WITH RECURSIVE nums AS (
SELECT 1 AS n UNION ALL SELECT n+1 FROM nums WHERE n<@N
) SELECT n FROM nums;
INSERT INTO lender SELECT n, CONCAT('Lender ',n) FROM seq;
INSERT INTO artifact
SELECT 2*n-1, CONCAT('Artifact ',2*n-1) FROM seq
UNION ALL SELECT 2*n, CONCAT('Artifact ',2*n) FROM seq;
INSERT INTO loan
SELECT n, 1+MOD(CRC32(CONCAT(@seed,':',n)),@N),
'2026-01-01','2026-12-01','OPEN' FROM seq;
INSERT INTO loan_object
SELECT n,2*n-1,'2026-01-01',NULL,100 FROM seq
UNION ALL SELECT n,2*n,'2026-01-01',NULL,200 FROM seq;
INSERT INTO condition_report
SELECT n,n,2*n-1,'2026-01-02','Checked'
FROM seq WHERE MOD(n,2)=0;
```

Test invalid writes separately: duplicate lender ID, expiry before start, and a report referencing a nonexistent loan object. Record actual MySQL error messages after execution; these tests are expected to fail. Cross-table custody validity, overlapping loans and total ownership shares require transactional checks or triggers, not only row CHECK constraints.

### Task 9 – Design Validation
Run the eight queries below on each population. Record actual rows, counts and median execution time over repeated runs. The SQL below uses the core tables from Task 8.

```sql
-- 1. Open overdue loans (fixed reference date)
SELECT * FROM loan WHERE status='OPEN' AND expiry<'2026-12-30';
-- 2. Artifacts without any condition evidence
SELECT a.* FROM artifact a WHERE NOT EXISTS
(SELECT 1 FROM condition_report r WHERE r.artifact_id=a.id);
-- 3. Objects in each loan
SELECT loan_id,COUNT(*) FROM loan_object GROUP BY loan_id;
-- 4. Lender and loan details
SELECT l.id, d.name FROM loan l JOIN lender d ON d.id=l.lender_id;
-- 5. Reports with object descriptions
SELECT r.id,a.description,r.findings FROM condition_report r
JOIN artifact a ON a.id=r.artifact_id;
-- 6. Custody records still open
SELECT * FROM loan_object WHERE custody_end IS NULL;
-- 7. Loans with no reports
SELECT l.id FROM loan l WHERE NOT EXISTS
(SELECT 1 FROM condition_report r WHERE r.loan_id=l.id);
-- 8. Loan valuations by lender
SELECT l.lender_id,SUM(o.valuation) FROM loan l
JOIN loan_object o ON o.loan_id=l.id GROUP BY l.lender_id;
```

Explicit JOIN counts for queries 1–8: 0, 0, 0, 1, 1, 0, 0, 1. Queries 2 and 7 use subqueries. For even N, the generated data gives N overdue loans, 3N/2 artifacts without evidence, and N/2 loans without reports. These are expected counts, not measured outputs.

Flat LOAN file anomalies: inserting a new lender may require a loan; changing a lender name in only one row creates inconsistency; deleting the last loan may remove lender information. Separate tables avoid these problems.

**Validation record:** for each of 100, 1,000, 10,000 and 100,000 lenders, capture actual output, failure messages and median elapsed time from repeated executions. No execution measurements are claimed here.
