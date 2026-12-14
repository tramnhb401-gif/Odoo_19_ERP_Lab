# Data Dictionary



## 1. Overview



This document describes the data models and fields used by the custom modules:



\- `lab\_equipment`

\- `lab\_sale\_extension`



## 2. Module: lab\_equipment



### 2.1 Model: lab.equipment.category



| Field | Odoo Type | Required | Description |

|---|---|---|---|

| name | Char | Yes | Equipment category name |

| active | Boolean | No | Indicates whether the category is active |

| equipment\_ids | One2many | No | Equipment records belonging to this category |



\*\*Constraints:\*\*



\- Category name must be unique.



### 2.2 Model: lab.equipment



| Field | Odoo Type | Required | Description |

|---|---|---|---|

| name | Char | Yes | Equipment name |

| code | Char | Yes | Unique equipment identifier |

| category\_id | Many2one | Yes | Related equipment category |

| purchase\_date | Date | No | Equipment purchase date |

| quantity | Integer | Yes | Number of equipment units |

| unit\_price | Monetary | Yes | Price per unit |

| currency\_id | Many2one | No | Currency used for monetary values |

| total\_value | Monetary | No | Computed total equipment value |

| state | Selection | No | Equipment status |

| note | Text | No | Additional notes |

| active | Boolean | No | Indicates whether the record is active |



### 2.3 Business Rules



| Rule | Description |

|---|---|

| EQ-R01 | Equipment code must be unique |

| EQ-R02 | Category name must be unique |

| EQ-R03 | Quantity must be greater than zero |

| EQ-R04 | Unit price must be greater than or equal to zero |

| EQ-R05 | Total value = Quantity Ã— Unit Price |

| EQ-R06 | Equipment state must be Available, In Use or Maintenance |



### 2.4 Equipment State Values



| Technical Value | Display Label | Description |

|---|---|---|

| available | Available | Equipment is available |

| in\_use | In Use | Equipment is currently being used |

| maintenance | Maintenance | Equipment is under maintenance |



## 3. Module: lab\_sale\_extension



### 3.1 Extended Model: sale.order



The module inherits the standard Odoo Sales Order model.



| Field | Odoo Type | Required | Description |

|---|---|---|---|

| lab\_project\_code | Char | No | Internal project reference |



### 3.2 Field Properties



| Property | Value |

|---|---|

| Field Label | Internal Project Code |

| Technical Name | lab\_project\_code |

| Model | sale.order |

| Type | Char |

| copy | False |

| index | True |



### 3.3 Business Rules



\- The project code is stored on the Sales Order.

\- The project code is displayed on the Sales Order form.

\- The project code is not copied when duplicating a quotation.



## 4. Relationships



| Source Model | Field | Related Model | Relationship |

|---|---|---|---|

| lab.equipment | category\_id | lab.equipment.category | Many2one |

| lab.equipment.category | equipment\_ids | lab.equipment | One2many |

| lab.equipment | currency\_id | res.currency | Many2one |



## 5. Data Integrity



The equipment module uses database constraints to maintain data integrity:



\- UNIQUE constraint on equipment code.

\- UNIQUE constraint on equipment category name.

\- CHECK constraint requiring quantity > 0.

\- CHECK constraint requiring unit\_price >= 0.



The `total\_value` field is computed and stored by Odoo.


