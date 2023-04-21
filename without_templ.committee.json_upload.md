## Payload
```
{
// required
    data: {
      name: string,    // required 
      description: string,
      forward_to_committees: string[],  // names of committees to forward to, info: create, found
      organization_tags: string[],      // info: create, found
      committee_manager: string[],      // usernames, info: found, warning
      meeting_name: string,             // meeting name, will always be created
      start_time: date,                 // meeting start yyyy-mm-dd
      end_time: date,                   // meeting end yyyy-mm-dd
      meeting_admins: string[],         // usernames, states: found, warning
      meeting_template: string,         // name of meeting that will be used as template, state: found, warning
}
```
## Return value

```
{
    success: boolean,
    message: string,
    results: {
        id: number,  # number of action_worker to import
        headers: {
            is_list: boolean, optional, default = False
            property: string,  # field name/column title
            type: "boolean" | "number" | "string" | "object" | "date" 
        }[],
        rows: {
            status: "create" | "update" | "error" | "warning",  # could be expanded
            error: string[],
            data: {
                property: value,   # in case of type != object
                property: {        # in case of type == object
                    value: boolean | number | string | date
                    info: "generated" | null,
                    type: "boolean" | "number" | "string" | "date" | "list of strings"
                }
            }[],
        }[],
        statistics: {
            x of y Tags have been created
            x of y committees have been created
            x of y committees have been updated
            x of Y additional committees have been created, because they are mentioned in the forwardings
            x of y meetings have been created
            x of y meetings have been copied from template
            x of y users have been created
            x of y committee manager have been added
            x of y meeting administrator have been added
        }
    }  
}  
```

## Action
The data will create or update committees. The committees will be identified by their exact name.
The fields `description`, `forward_to_committees` and `organization_tags` belong toa committee and will be updated in an existing committee. This way you could add, but also remove forwardings and organization_tags.
The `admin`-user will be added to the list of existing committee managers.
Giving a `meeting_name` will always create a new meeting, if a `meeting_template` is given this will be used to copy from. 

The data, enriched with building some field values and a first new column "state" from row state (`update`, `create`, `error`), is saved in an action worker. The action worker, its id and the preview data (without the new status column) are returned. For generating the preview data it is looked for errors.

### User matching

The fields `committee_manager` and `meeting_admin` should set the initial manager of the committee or admin of the meeting to create.
It's name will be searched by the `saml_id` (defined if you are using Single Sign On) or `username` (defined as Open Slides local unique username).** MISSING ALGORITHM FOR `first_name, last_name` and storing a new user from this data.**
If only one user will be found this one will be used.
If no user can be found a new local Open Slides user will be created with `username` and `default_password`.
If there are more users found, there will be an error.

## Permission
Organization management level `can_manage_organization`