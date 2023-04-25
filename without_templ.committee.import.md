## Payload
```
{
// required
  id: Id; // action worker id
  command: string; // import or abort
}
```


## Action
If command is *import*, use the row as it is and check, if it is still to create (row state `new`) or update (row state `done`). Use the `id`s stored in the column objects to create the  necessary instances. On error don't import anything, but create data as in json_upload.
If command is *abort* or the *import* was successful, remove the action worker.

## Permission
OrganizationManagementLevel.`can_manage_organization`, but only allow importing data,if there are no errors in preview.