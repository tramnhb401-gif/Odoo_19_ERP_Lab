# Role Matrix



## 1. Overview



This document defines the access permissions for users of the `lab_equipment` custom module.



The module uses Odoo access control through:



`security/ir.model.access.csv`



## 2. User Groups



### 2.1 Internal User



Odoo group: `base.group_user`



Internal Users can access equipment and equipment category records.



### 2.2 Portal User



Odoo group: `base.group_portal`



Portal Users do not have access rights to the custom equipment models.



## 3. Access Control Matrix



| Model | User Group | Read | Create | Write | Delete |

|---|---|---|---|---|---|

| lab.equipment.category | Internal User | Yes | Yes | Yes | No |

| lab.equipment | Internal User | Yes | Yes | Yes | No |

| lab.equipment.category | Portal User | No | No | No | No |

| lab.equipment | Portal User | No | No | No | No |



## 4. Access Control Configuration



The module defines the following access control records:



| Access Record | Model | Group |

|---|---|---|

| access_equipment_category_user | lab.equipment.category | base.group_user |

| access_equipment_user | lab.equipment | base.group_user |



Permission values:



\- `perm_read = 1`: Read is allowed.

\- `perm_create = 1`: Create is allowed.

\- `perm_write = 1`: Write is allowed.

\- `perm_unlink = 0`: Delete is denied.



No Portal User access records are defined for these models.



## 5. Security Test Results



| Test ID | Test Description | Expected Result | Result |

|---|---|---|---|

| ACL-01 | Internal User reads equipment | Allowed | PASS |

| ACL-02 | Internal User creates equipment | Allowed | PASS |

| ACL-03 | Internal User updates equipment | Allowed | PASS |

| ACL-04 | Internal User deletes equipment | Denied | PASS |

| ACL-05 | Portal User reads equipment | Denied | PASS |



## 6. Security Notes



\- Access rights are defined at the model level.

\- Internal Users cannot delete equipment or equipment categories.

\- Portal Users have no model-level access rights to the custom equipment models.

\- Additional record rules may be required if access needs to be restricted by individual records.


