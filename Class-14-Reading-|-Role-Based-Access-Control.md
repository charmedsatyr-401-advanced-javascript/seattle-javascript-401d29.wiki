### RBAC - Role-Based Access Control
RBAC is the idea of assigning system access to users based on their role in an organization. It's important to remember that not every employee needs a starring role.

81% of hacking-related breaches involved compromised credentials! It seems simple to implement access controls, but it's not.

RBAC emerged as a way to give people access appropriate for their role at the company. Some roles can read/write/edit/delete, while others can only read a file.

Alternatives include Access Control Lists - each document has specific permissions - and Attribute-based access control, which can take account of many factors.

###### Three primary rules are defined for RBAC:
1. Role assignment: A subject can exercise a permission only if the subject has selected or been assigned a role.
2. Role authorization: A subject's active role must be authorized for the subject. With rule 1 above, this rule ensures that users can take on only roles for which they are authorized.
3. Permission authorization: A subject can exercise a permission only if the permission is authorized for the subject's active role. With rules 1 and 2, this rule ensures that users can exercise only permissions for which they are authorized.

###### When defining an RBAC model, the following conentions are useful:
* S = Subject = A person or automated agent
* R = Role = Job function or title which defines an authority level
* P = Permissions = An approval of a mode of access to a resource
* SE = Session = A mapping involving S, R and/or P
* SA = Subject Assignment
* PA = Permission Assignment
* RH = Partially ordered Role Hierarchy. RH can also be written: ≥ (The notation: x ≥ y means that x inherits the permissions of y.)
  * A subject can have multiple roles.
  * A role can have multiple subjects.
  * A role can have many permissions.
  * A permission can be assigned to many roles.
  * An operation can be assigned to many permissions.
  * A permission can be assigned to many operations.