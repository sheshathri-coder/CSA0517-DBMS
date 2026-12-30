# DATABASE MANAGEMENT SYSTEMS
**Course Code:** CSA0517 | **Department:** AIML | **Year:** 2026  
**Name:** sheshathri | **Register No:** 1925260316

## Assignment 1.2 – CO1

### Task 4 – Construct the ER Diagram
The preferred model separates ownership, loan custody, placement and condition evidence. The following is a textual ER sketch; rectangles represent entities and arrows describe relationships.

- PERSON — owns (through OWNERSHIP_SHARE) — ARTIFACT
- PERSON — has roles — LENDER / EMPLOYEE
- LENDER (1) — (many) LOAN — (1..many) LOAN_OBJECT — (1) ARTIFACT
- LOAN_OBJECT (1) — (0..many) CONDITION_REPORT
- EXHIBITION (1) — (0..many) DISPLAY_SLOT
- LOAN_OBJECT (1) — (0..many) PLACEMENT — (1) DISPLAY_SLOT

Each loan has exactly one lender. Each loan object identifies one artifact in one loan. Each report belongs to one loan object. A placement must fall within the relevant custody period.

DISPLAY_SLOT is a weak entity owned by EXHIBITION. Its key is (ExhibitionID, SlotNo); SlotNo is the partial key. The identifying relationship is shown as EXHIBITION–DISPLAY_SLOT. Other links are ordinary relationships.

**Attribute catalog**
- PERSON: PersonID, name, contact details.
- LENDER: LenderID, PersonID or organisation reference.
- EMPLOYEE: EmployeeID, PersonID, Role.
- CURATOR and REGISTRAR: EmployeeID and role-specific details.
- ARTIFACT: ArtifactID, accession number, description, CollectionType, CollectionUnitID.
- COLLECTION_UNIT: CollectionUnitID, name.
- OWNERSHIP_SHARE: OwnershipID, ArtifactID, owner, share, start date, end date.
- LOAN: LoanID, LenderID, start date, expiry date.
- LOAN_OBJECT: LoanID, ArtifactID, custody start and end, line valuation.
- CONDITION_REPORT: ReportID, LoanID, ArtifactID, report date, findings.
- EXHIBITION: ExhibitionID, name, dates.
- DISPLAY_SLOT: ExhibitionID, SlotNo, location.
- PLACEMENT: PlacementID, LoanID, ArtifactID, ExhibitionID, SlotNo, start and end dates.

Legend: entity names denote rectangles; keys identify records; 1 and 0..many denote participation bounds. Repeated entity names refer to the same entity, not separate copies. Condition evidence is attached to the loan object, not merely the lender.

### Task 5 – Extend the Model to an EER Model
Generalize LENDER and EMPLOYEE into PERSON. Specialize EMPLOYEE into CURATOR and REGISTRAR. A curator can also be a lender, so PERSON role membership is overlapping. Employee specialization is partial unless the museum confirms that every employee is a curator or registrar.

The Role discriminator identifies eligible employee subtypes. If an employee can hold both roles, use a role membership relation rather than a single-valued discriminator. Loan custody and condition reports remain linked to the loan object regardless of the employee role.

NOTIFICATION_CONTACT is a union category drawn from PERSON or ORGANISATION. This allows either type to receive custody and condition notifications. A wide record with every lender, curator and registrar field creates nulls and duplicate identity data; subtype tables avoid these problems.

### Task 6 – Model Weak Entities and Complex Attributes
DISPLAY_SLOT depends on EXHIBITION. Its owner key is ExhibitionID and its local key is SlotNo. Together they identify a slot. The owner link is identifying; an ordinary foreign key alone does not make an entity weak.

Store telephone numbers in a separate PERSON_PHONE(PersonID, PhoneNumber) table, one number per row. Split a name into given name and family name where appropriate. Store custody start and end dates; calculate duration from those dates. Derive report counts from CONDITION_REPORT records.

An artifact’s general value belongs to ARTIFACT. A valuation agreed for a particular loan belongs to LOAN_OBJECT because it may differ between loans. Give coded concepts their own entity when they have independent attributes or relationships, such as COLLECTION_UNIT; a simple CollectionType code may remain an attribute.

**Result:** The model preserves changing ownership shares independently of custody periods and keeps condition evidence associated with the correct physical object and loan.
