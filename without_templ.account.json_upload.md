## Payload
```
{
// required
    data: {  // all optional, but see rules below
      username: string **# can't be changed, because needed to identify the user. Otherwise new user will be created**
      first_name: string **# can't be changed, because needed to identify the user. Otherwise new user will be created**
      last_name: string **# can't be changed, because needed to identify the user. Otherwise new user will be created**
      email: string **# can't be changed, because needed to identify the user. Otherwise new user will be created**
      title: string
      pronoun: string
      gender: string (male, female, diverse)
      default_password: string
      is_active: boolean
      is_physical_person: boolean
      default_structure_level: string
      default_number: string
      default_vote_weight: number
}
```
## Returns

```
{
    success: boolean,
    message: string,
    results: {
        id: number,            # number of action_worker to import
        headers: {
            property: string,  # field name/column title
            type: "boolean"|"number"|"string"|"object"
        }[],
        rows: {
            status: string,    # one of ["create", "update", "error"], could be expanded
            error: string[],
            data: {
                property: value,   # in case of type not object
                property: {        # in case of type is object
                    value: boolean|number|string,
                    info: string,      # one of 
                       - "updated" (used, if field value changed, example "username" extended with number to be unique
                       - "generated" (used, if field value generated example "username" build from first_name, last_name or default-password
                    type: "boolean"|"number"|"string"
            }[],
        }[],
        statistics: {
            text: number,     # texts are ["Total Number of Items","Created", "Updated", "Errors"]
        }[],
    }[]  
}  
```

## Action
The data will create or update users.
The data, enriched with building some field values and a first new column "state" from row state (update, create, error), is saved in an action_worker. And the action_worker, id and the preview data (without new status-column) are returned. For generating the preview data it is looked for errors.

Users are updated
- if the data from upload matches with fields username, first_name, last_name and email. **Therefore these fields can_t be changed by import, there will be a new user!**

Required fields:
There must be one of username, first_name or last_name. The username, if not given, will be build from first_name and last_name and made unique by appending numbers. If the username will be "generated", there is an object with info "generated" in the cell or "updated", if the username was extended to be unique. Otherwise there is just the value in the cell.

Password:
  The default-password will be generated, if not given. In this case the field will be shown in cell as object with info "generated". 

## Permission
Need OrganizationManagementLevel.can_manage_users