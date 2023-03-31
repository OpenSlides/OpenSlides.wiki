## Payload
```
{
// required
  id: Id; // action worker id
  command: string; // import or abort
}
```


## Action
If command is *import*, use the row as it is and check, if it is still to create or update. Don't build usernames or default_passwords. On error don't import anything, but create data as in json_upload. Do the  import with a bulk User.create and User.update action in one transaction.
If command is *abort*, remove the action worker.

## Permission
OrganizationManagementLevel.can_manage_users, but only allow importing data,if there are no errors in preview.