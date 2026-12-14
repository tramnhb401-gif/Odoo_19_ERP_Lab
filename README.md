# Odoo 19 ERP Docker Custom Module Lab


A hands-on ERP implementation project using Odoo 19, PostgreSQL 15, Docker Compose, and custom Odoo addons.



\## 1. Project Overview



This project demonstrates how to deploy and configure an Odoo ERP environment, implement standard business workflows, develop custom modules, and verify backup and restoration.



\### Technology Stack



| Component | Technology |

|---|---|

| ERP Platform | Odoo 19.0 |

| Database | PostgreSQL 15 |

| Containerization | Docker |

| Orchestration | Docker Compose |

| Custom Modules | Python, XML, CSV |

| Documentation | Markdown |



\## 2. Features



\### Standard ERP Workflows



\- Purchase-to-Pay (P2P)

\- Order-to-Cash (O2C)

\- Inventory Management

\- Manufacturing

\- Customer Invoicing and Payments



\### Custom Modules



\#### lab\_equipment



Equipment management functionality:



\- Equipment categories and equipment records.

\- Unique equipment codes.

\- Automatic total equipment value calculation.

\- Equipment status management.

\- Data validation and access control.



\#### lab\_sale\_extension



Sales Order extension:



\- Adds an Internal Project Code field.

\- Saves the project code on Sales Orders.

\- Prevents the field from being copied when duplicating quotations.



\## 3. Project Structure



```text

Odoo\_lab/

├── addons/

│   ├── lab\_equipment/

│   └── lab\_sale\_extension/

├── config/

│   ├── odoo.conf

│   └── odoo.conf.example

├── data/

├── docs/

│   ├── SRS.md

│   ├── SWD.md

│   ├── TEST\_PLAN.md

│   ├── DATA\_DICTIONARY.md

│   ├── ROLE\_MATRIX.md

│   └── DEPLOYMENT.md

├── backups/

├── .env.example

├── .gitignore

├── compose.yaml

└── README.md

```



Sensitive configuration files and database backups are excluded from Git.



\## 4. Requirements



\- Windows with Docker Desktop, or another supported Docker environment.

\- Docker Compose.

\- Git.



\## 5. Getting Started



\### Step 1: Clone the repository



```powershell

git clone <repository-url>

cd Odoo\_lab

```



\### Step 2: Configure environment variables



```powershell

Copy-Item .env.example .env

```



Edit `.env` and configure the required database credentials.



\### Step 3: Configure Odoo



```powershell

Copy-Item .\\config\\odoo.conf.example .\\config\\odoo.conf

```



Set a secure Odoo master password in `config/odoo.conf`.



\### Step 4: Start services



```powershell

docker compose up -d

```



\### Step 5: Access Odoo



Open:



http://localhost:8069



For detailed deployment instructions, see \[DEPLOYMENT.md](docs/DEPLOYMENT.md).



\## 6. Testing



The project includes:



\- Equipment model automated tests.

\- Equipment SQL constraint tests.

\- Access control tests.

\- Sales extension persistence and duplication checks.

\- Backup and restore verification.



Automated equipment tests: \*\*4/4 passed\*\*.



See \[TEST\_PLAN.md](docs/TEST\_PLAN.md) for test cases and results.



\## 7. Backup and Restore



A ZIP backup containing the database dump and filestore was created and successfully restored into a separate database named `odoo\_restore\_test`.



The original `odoo\_lab` database was preserved.



\## 8. Documentation



| Document | Description |

|---|---|

| \[SRS.md](docs/SRS.md) | Software Requirements Specification |

| \[SWD.md](docs/SWD.md) | Software Design Document |

| \[TEST\_PLAN.md](docs/TEST\_PLAN.md) | Test Plan and Results |

| \[DATA\_DICTIONARY.md](docs/DATA\_DICTIONARY.md) | Data Models and Fields |

| \[ROLE\_MATRIX.md](docs/ROLE\_MATRIX.md) | User Access Permissions |

| \[DEPLOYMENT.md](docs/DEPLOYMENT.md) | Deployment Instructions |



\## 9. Security



Do not commit:



\- `.env`

\- `config/odoo.conf`

\- Database backups.

\- SQL dumps.

\- Filestore data.



Use `.env.example` and `config/odoo.conf.example` as configuration templates.



\## 10. Project Status



The main ERP workflows, custom modules, automated equipment tests, SQL constraints, and backup/restore verification have been completed.



One additional Sales workflow test (SO-T03) was not performed.

