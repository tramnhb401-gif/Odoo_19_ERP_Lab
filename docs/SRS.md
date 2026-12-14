# Software Requirements Specification (SRS)



## 1. Project Overview



Project: Odoo 19 ERP Docker Custom Module Lab



Platform: Odoo 19.0



Database: PostgreSQL 15



Deployment: Docker Compose



The project demonstrates a small ERP environment using Odoo 19,

including standard ERP workflows and two custom modules.



## 2. Project Objectives



\- Configure a reproducible Odoo 19 environment using Docker.

\- Demonstrate Purchase-to-Pay (P2P).

\- Demonstrate Order-to-Cash (O2C).

\- Demonstrate Manufacturing and Inventory workflows.

\- Develop custom equipment management functionality.

\- Extend Sales Orders with an internal project reference.

\- Verify database backup and restoration.



## 3. System Scope



### 3.1 Standard Odoo Applications



The lab uses standard Odoo functionality for:



\- Purchase Management

\- Sales Management

\- Inventory Management

\- Invoicing and Payments

\- Manufacturing



### 3.2 Custom Modules



#### lab\_equipment



Provides equipment and equipment category management.



Functional requirements:



\- Create and manage equipment categories.

\- Create and manage equipment records.

\- Assign each equipment record to a category.

\- Store equipment code, name, purchase date, quantity,

&#x20; unit price, currency, state and notes.

\- Calculate total equipment value automatically.

\- Prevent duplicate equipment codes.

\- Prevent duplicate category names.

\- Require quantity greater than zero.

\- Prevent negative unit prices.

\- Support Available, In Use and Maintenance states.

\- Search, filter and group equipment records.



#### lab\_sale\_extension



Extends the standard Sales Order model.



Functional requirements:



\- Add an Internal Project Code field to Sales Orders.

\- Save and retrieve the project code.

\- Do not copy the project code when duplicating a quotation.



## 4. User Roles and Permissions



### Internal User



For lab equipment:



\- Read: Allowed

\- Create: Allowed

\- Write: Allowed

\- Delete: Denied



### Portal User



For lab equipment:



\- Read: Denied by the module access configuration.



## 5. Non-Functional Requirements



### Deployment



\- Odoo 19.0 runs in Docker.

\- PostgreSQL 15 runs in Docker.

\- Docker Compose manages the services.



### Data Persistence



\- PostgreSQL data is stored in a named Docker volume.

\- Odoo data and filestore are stored in a named Docker volume.

\- Database backup and restoration must be verifiable.



### Security



\- Environment secrets must not be committed to Git.

\- The real Odoo configuration must not be committed.

\- Database backups must not be committed.



### Maintainability



\- Custom modules must have separate directories.

\- Module manifests must declare dependencies and data files.

\- Documentation must describe setup, design and testing.



## 6. Acceptance Criteria



\- Standard P2P workflow is completed.

\- Standard O2C workflow is completed.

\- Manufacturing workflow is completed.

\- Equipment module is installed and functional.

\- Sales extension is installed and functional.

\- Equipment automated tests pass.

\- SQL constraints are verified.

\- Sales project code persistence and duplication behavior are verified.

\- Database backup and restoration are verified.

\- Restored database contains business records and filestore data.

\- Sensitive files are excluded from Git.


