\# Software Design Document (SWD)



\## 1. System Architecture



The system uses a containerized architecture managed by Docker Compose.



Main components:



\- Odoo 19.0: ERP application and business logic.

\- PostgreSQL 15: Relational database.

\- Docker Compose: Service orchestration.

\- Custom Addons: Additional business functionality.



\### 1.1 Architecture Overview



```text

User Browser

&#x20;    |

&#x20;    v

Odoo Web Application

&#x20;    |

&#x20;    +----------------------+

&#x20;    |                      |

&#x20;    v                      v

Standard Odoo Apps     Custom Addons

&#x20;    |                      |

&#x20;    +----------+-----------+

&#x20;               |

&#x20;               v

&#x20;         PostgreSQL 15

```



\## 2. Deployment Design



The project contains two Docker services:



\### Database Service



\- Image: postgres:15

\- Stores application data.

\- Uses the named volume `db\_data`.



\### Odoo Service



\- Image: odoo:19.0

\- Provides the ERP web interface.

\- Uses the named volume `odoo\_data`.

\- Mounts custom addons from `./addons`.

\- Loads configuration from `./config/odoo.conf`.



\## 3. Custom Module Design



\### 3.1 lab\_equipment



Purpose: Manage equipment and equipment categories.



\#### Data Models



\*\*Model: lab.equipment.category\*\*



| Field | Type | Description |

|---|---|---|

| name | Char | Category name |

| active | Boolean | Active status |

| equipment\_ids | One2many | Equipment belonging to the category |



\*\*Model: lab.equipment\*\*



| Field | Type | Description |

|---|---|---|

| name | Char | Equipment name |

| code | Char | Unique equipment code |

| category\_id | Many2one | Equipment category |

| purchase\_date | Date | Purchase date |

| quantity | Integer | Equipment quantity |

| unit\_price | Monetary | Price per unit |

| currency\_id | Many2one | Currency |

| total\_value | Monetary | Computed total value |

| state | Selection | Equipment status |

| note | Text | Additional notes |

| active | Boolean | Active status |



\#### Business Rules



\- Equipment codes must be unique.

\- Category names must be unique.

\- Quantity must be greater than zero.

\- Unit price cannot be negative.

\- Total value equals quantity multiplied by unit price.

\- Equipment state can be Available, In Use or Maintenance.



\#### Main Operations



\- Create and update equipment.

\- Manage equipment categories.

\- Change equipment status.

\- Search and filter equipment.

\- Calculate total equipment value automatically.



\### 3.2 lab\_sale\_extension



Purpose: Extend the standard Sales Order model.



\#### Extended Model



Model: `sale.order`



Additional field:



| Field | Type | Description |

|---|---|---|

| lab\_project\_code | Char | Internal Project Code |



Business rules:



\- The field is displayed on the Sales Order form.

\- The project code is saved with the Sales Order.

\- The project code is not copied when duplicating a quotation (`copy=False`).



\## 4. Module Dependencies



\### lab\_equipment



\- Depends on: `base`



\### lab\_sale\_extension



\- Depends on: `sale\_management`



\## 5. Security Design



The `lab\_equipment` module defines access rights through `security/ir.model.access.csv`.



| Role | Read | Create | Write | Delete |

|---|---|---|---|---|

| Internal User | Yes | Yes | Yes | No |

| Portal User | No | No | No | No |



\## 6. Data Persistence



\- PostgreSQL database files are stored in `db\_data`.

\- Odoo application data and filestore are stored in `odoo\_data`.

\- Custom addon source code is stored in the project directory.

\- Database and filestore backups are exported as ZIP archives.



\## 7. Design Constraints



\- The project uses Odoo 19.0.

\- The database uses PostgreSQL 15.

\- The environment is managed by Docker Compose.

\- Custom functionality must remain separate from standard Odoo modules.

\- Sensitive configuration and backup files must not be committed to Git.

