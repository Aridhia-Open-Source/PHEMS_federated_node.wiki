The Federated Node employs Role Based Access Control (RBAC) to determine users permissions. This article details the roles and their associated permissions. 

## Roles:

The table below details the available roles and their associated permissions:

|Role|can_admin_dataset|can_exec_task|can_admin_task|can_access_dataset|can_transfer_token|can_do_admin|can_send_request|can_admin_request|
|-|-|-|-|-|-|-|-|-|
|Super Administrator|Yes|Yes|Yes|Yes|Yes|Yes|Yes|Yes|
|Administrator|Yes|Yes|Yes|Yes|Yes|Yes|Yes|Yes|
|System|Yes|Yes|Yes|Yes|Yes|No|Yes|Yes|
|User|No|No|Depends on data access request|No|Depends on data access request|Yes|No|No|


## Permissions

The table below provides a full description for each permission:

|Permission|Description|
|-|-|
|can_admin_dataset|Can edit/delete/add a dataset mapping|
|can_exec_task|Can run a task (admin can regardless, users need to have this permission linked to a dataset)|
|can_admin_task|Can access logs and cancel a task|
|can_access_dataset|Can access dataset mapping info (not the data)|
|can_transfer_token|Can retrieve the token after access granted to a dataset for a given user|
|can_do_admin|Can access the FN audit logs, service-info endpoint, create and list users in the FN.|
|can_send_request|Can submit a request to grant dataset access (not the data directly)|
|can_admin_request|(inactive) Can manage data access requests|


