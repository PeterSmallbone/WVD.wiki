Welcome to the WVD wiki!

| Resource | Purpose | Logical Relationships |
| :-- | :-- | :-- |
| Published desktop | A Windows desktop environment running on WVD session host(s) and delivered to users over the network | Member of one and only one application group (1) |
| Application group | A logical grouping of published applications or a published desktop | •	Contains a published desktop (1) or one or more published applications<br>•	Assigned to one and only one host pool (2)<br>•	Member of one and only one workspace (2)<br>•	Assigned to one or more Azure AD user accounts and/or groups (3) |
| Azure AD user account/group | Identifies the user(s) who is/are permitted to launch published desktops and/or applications | One or more application groups are assigned to it (3) |
| Workspace | A logical grouping of application groups | Contains one or more application groups (4) |
| Host pool | A group of identical session hosts that serve a common purpose | Contains one or more session hosts (5)<br>One or more application groups are assigned to it (6) |
| Session host | A virtual machine that hosts published desktops and/or applications | Member of one and only one host pool |

(1) An application group that contains a published desktop cannot contain any other published resources and is called a desktop application group<br>
(2) In addition, application groups assigned to the same host pool must be members of the same workspace<br>
(3) An application group can be assigned to users either directly or via Azure AD groups; it's possible to assign an application group to no users but then it cannot service any<br>
(4) It's possible to have an empty workspace but it cannot service users<br>
(5) It's possible to have an empty host pool but it cannot service users<br>
(6) It's possible for a host pool not to have any application groups assigned to it but it cannot service users<br>

