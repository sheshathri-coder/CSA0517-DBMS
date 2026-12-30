# DATABASE MANAGEMENT SYSTEMS
**Course Code:** CSA0517 | **Department:** AIML | **Year:** 2026  
**Name:** sheshathri | **Register No:** 1925260316

## Assignment 1.1 – CO1

### Task 1 – Requirements and Alternative Designs
Meridian Museum must separate legal ownership, temporary custody, exhibition placement and condition evidence. Curators and loan officers create loan records using lender identity, artifact identifiers, custody dates and agreed terms.

**Alternative 1: Dated relationship**  
Represent custody as a dated relationship between LENDER and ARTIFACT. Attach condition evidence to each custody period. This is simple but makes a multi-artifact loan difficult to identify as one transaction.

**Alternative 2: Independent loan entity**  
LENDER → LOAN → LOAN_OBJECT → ARTIFACT. LOAN has its own LoanID and dates. LOAN_OBJECT records each artifact’s custody and condition reports. This handles multiple objects under one agreement and successive loans.

**Alternative 3: Shared person and historical ownership**  
PERSON → LENDER_ROLE / CURATOR_ROLE; PERSON → OWNERSHIP_SHARE → ARTIFACT. LOAN and LOAN_OBJECT represent custody independently of ownership. Ownership shares have effective dates. This handles a curator lending a privately owned object and ownership changes during a loan.

A renamed LOAN relationship is not a new model. The alternatives differ in identity and historical representation. Choose alternative 3 with independently identified loans: it preserves ownership history and object-specific evidence. Separate lender and employee records may duplicate the same person.

**Core ER sketches**
1. LENDER — dated custody — ARTIFACT — condition evidence
2. LENDER — LOAN — LOAN_OBJECT — ARTIFACT
3. PERSON — OWNERSHIP_SHARE — ARTIFACT; PERSON — roles; LOAN — LOAN_OBJECT — ARTIFACT

Failure example: two artifacts on the same loan have different condition reports. Filing reports only by lender cannot identify which object was damaged. Link each report to its LOAN_OBJECT.

### Task 2 – Entities, Attributes and Keys
Independent entities: PERSON, LENDER, CURATOR, ARTIFACT, LOAN, EXHIBITION and COLLECTION_UNIT. DISPLAY_SLOT depends on its exhibition. LOAN_OBJECT depends on a loan and artifact.

Contact information can be composite and multivalued. CollectionType is descriptive. Source dates are stored attributes; calculated summaries are derived. Exhibition names are not unique identifiers. Use database UNIQUE constraints and transaction-safe identity generation to prevent duplicate identifiers during concurrent registration.

### Task 3 – Relationships and Constraints
A binary relationship connects two entities. A ternary relationship can record which lender, curator and exhibition jointly coordinate an activity. Separate binary links may lose the meaning of the combination.

Placement must reference the composite key (ExhibitionID, SlotNo). A slot number alone is not unique. Validate placement dates against the relevant custody period. Loan dates belong to LOAN; object-specific condition and custody dates belong to LOAN_OBJECT. Ownership shares are recorded separately with effective dates.

**Ternary versus binary example**  
Suppose the valid triples are (L1,C1,E1), (L1,C2,E2), (L2,C1,E2). Their pairwise projections contain (L1,C1), (L1,E2) and (C1,E2), so joining the projections also produces (L1,C1,E2), which was not in the original relation. Therefore binary projections are not necessarily lossless. Retain the ternary association when the joint combination matters.

Missing LOAN_OBJECT evidence prevents reliable object-level condition tracking. Require the loan-object link and associate each condition report with it. A loan may be drafted before objects are assigned, but must contain at least one object before activation.

**Result:** The proposed schema separates ownership, custody, placement and condition evidence while preserving history and enforcing keys and relationships.

| Entity | Primary key | Other attributes / keys |
|---|---|---|
| PERSON | PersonID | Name, contact information |
| LENDER | LenderID | PersonID or organisation identity |
| CURATOR | CuratorID | Employee number (candidate key) |
| ARTIFACT | ArtifactID | Accession number (candidate key), CollectionType |
| LOAN | LoanID | LenderID, start and expiry dates |
| LOAN_OBJECT | LoanID + ArtifactID | Custody dates, condition evidence |
| EXHIBITION | ExhibitionID | Name, dates |
| DISPLAY_SLOT | ExhibitionID + SlotNo | SlotNo unique within exhibition |
| OWNERSHIP_SHARE | OwnershipID | ArtifactID, owner, share, effective dates |

| Relationship | Participation bounds |
|---|---|
| LENDER–LOAN | Lender: 0..many loans; loan: exactly 1 lender. |
| LOAN–LOAN_OBJECT | Loan: 1..many objects; loan object: exactly 1 loan. |
| ARTIFACT–LOAN_OBJECT | Artifact: 0..many loan occurrences; loan object: exactly 1 artifact. |
| EXHIBITION–DISPLAY_SLOT | Exhibition: 0..many slots; slot: exactly 1 exhibition. |
