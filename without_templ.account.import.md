## Payload
```
{
// required
  id: Id; // action worker id
  command: string; // import or abort
}
```


## Action
If command is *import*, use the row as it is and check, if it is still to create (row state `new`) or update (row state `done`). All valid rows have a username. On row state `new` the username may not exist in the db. On row state `done` the record with the given Id should still have the same username. Don't build usernames or default_passwords. On error don't import anything, but create data as in json_upload. Do the  import with a bulk User.create and User.update action in one transaction.
If command is *abort* or the *import* was successful, remove the action worker.

## Permission
OrganizationManagementLevel.can_manage_users, but only allow importing data,if there are no errors in preview.