# Test Plan



## 1. Testing Overview



Project: Odoo 19 ERP Docker Custom Module Lab



Platform: Odoo 19.0



Database: PostgreSQL 15



Environment: Docker Compose



This document describes the manual and automated tests performed on the standard Odoo workflows and custom modules.



## 2. Test Environment



\- Odoo image: `odoo:19.0`

\- PostgreSQL image: `postgres:15`

\- Custom modules:

&#x20; - `lab\_equipment`

&#x20; - `lab\_sale\_extension`

\- Main database: `odoo\_lab`

\- Restore verification database: `odoo\_restore\_test`



## 3. Functional Test Cases



### 3.1 Purchase-to-Pay (P2P)



| Test ID | Test Description | Expected Result | Status |

|---|---|---|---|

| P2P-01 | Create a Purchase Order | Purchase Order is created | PASS |

| P2P-02 | Confirm Purchase Order | Order is confirmed | PASS |

| P2P-03 | Receive purchased products | Inventory is updated | PASS |



### 3.2 Order-to-Cash (O2C)



| Test ID | Test Description | Expected Result | Status |

|---|---|---|---|

| O2C-01 | Create Sales Order S00004 | Sales Order is created | PASS |

| O2C-02 | Confirm Sales Order | Order is confirmed | PASS |

| O2C-03 | Validate delivery | Delivery is completed | PASS |

| O2C-04 | Create and post customer invoice | Invoice is posted | PASS |

| O2C-05 | Register customer payment | Invoice status becomes Paid | PASS |



### 3.3 Manufacturing and Inventory



| Test ID | Test Description | Expected Result | Status |

|---|---|---|---|

| MFG-01 | Create BOM for KIT-01 | BOM is available | PASS |

| MFG-02 | Manufacture KIT-01 | Manufacturing Order is completed | PASS |

| INV-01 | Verify P001 inventory | Quantity is 2 | PASS |

| INV-02 | Verify P002 inventory | Quantity is 0 | PASS |

| INV-03 | Verify KIT-01 inventory | Quantity is 2 | PASS |



## 4. Custom Module Tests



### 4.1 lab\_equipment



| Test ID | Test Description | Expected Result | Status |

|---|---|---|---|

| EQ-01 | Create equipment categories | Categories are created | PASS |

| EQ-02 | Create equipment records | Equipment records are created | PASS |

| EQ-03 | Calculate total equipment value | Quantity Ã— Unit Price | PASS |

| EQ-04 | Change equipment state | State changes successfully | PASS |

| EQ-05 | Verify duplicate equipment code constraint | Duplicate code is rejected | PASS |

| EQ-06 | Verify duplicate category name constraint | Duplicate name is rejected | PASS |

| EQ-07 | Verify quantity constraint | Quantity must be greater than zero | PASS |

| EQ-08 | Verify unit price constraint | Negative price is rejected | PASS |



### 4.2 Access Control



| Test ID | Test Description | Expected Result | Status |

|---|---|---|---|

| ACL-01 | Internal User reads equipment | Access allowed | PASS |

| ACL-02 | Internal User creates equipment | Access allowed | PASS |

| ACL-03 | Internal User updates equipment | Access allowed | PASS |

| ACL-04 | Internal User deletes equipment | Access denied | PASS |

| ACL-05 | Portal User reads equipment | Access denied | PASS |



### 4.3 Automated Tests



| Test ID | Test Description | Expected Result | Status |

|---|---|---|---|

| AUTO-01 | Computed total value test | Calculation is correct | PASS |

| AUTO-02 | Equipment state transition test | State transitions work | PASS |

| AUTO-03 | Internal User access test | Delete operation is denied | PASS |

| AUTO-04 | Portal User access test | Read operation is denied | PASS |



Result: 4/4 automated tests passed.



### 4.4 lab\_sale\_extension



| Test ID | Test Description | Expected Result | Status |

|---|---|---|---|

| SO-01 | Enter Internal Project Code | Field is saved | PASS |

| SO-02 | Reopen Sales Order | Project Code persists | PASS |

| SO-03 | Duplicate quotation | Project Code is not copied | PASS |



Note: The additional SO-T03 workflow test was not performed.



## 5. Backup and Restore Tests



| Test ID | Test Description | Expected Result | Status |

|---|---|---|---|

| BAK-01 | Create database backup in ZIP format | ZIP backup is created | PASS |

| BAK-02 | Verify backup contents | Database dump and filestore are included | PASS |

| BAK-03 | Restore to `odoo\_restore\_test` | Restore succeeds without overwriting original database | PASS |

| BAK-04 | Verify restored business records | Business records are present | PASS |

| BAK-05 | Verify restored attachments | Filestore files match unique attachment paths | PASS |

| BAK-06 | Verify installed custom modules | Both custom modules are installed | PASS |

| BAK-07 | Verify custom Sales Order field | `lab\_project\_code` exists | PASS |



## 6. Restore Verification Results



The restored database `odoo\_restore\_test` was verified.



| Data | Verified Count |

|---|---:|

| Partners | 12 |

| Sales Orders | 4 |

| Deliveries | 6 |

| Invoices | 4 |

| Manufacturing Orders | 3 |

| Equipment records | 2 |

| Equipment categories | 3 |

| Filestore files | 463 |



The number of files in the restored filestore matches the number of unique stored attachment paths.



## 7. Test Summary



\- P2P workflow: Passed.

\- O2C workflow: Passed.

\- Manufacturing and inventory: Passed.

\- Equipment module: Passed.

\- Equipment SQL constraints: Passed.

\- Equipment access control: Passed.

\- Automated equipment tests: 4/4 passed.

\- Sales extension persistence and duplication checks: Passed.

\- Backup and restore verification: Passed.



One additional Sales workflow test (SO-T03) was not performed.



## 8. Conclusion



The main functional, automated, security, and backup/restore tests were completed successfully.



The Odoo 19 ERP lab demonstrates the required standard ERP workflows and custom module functionality. The restored database and filestore were also verified successfully.


