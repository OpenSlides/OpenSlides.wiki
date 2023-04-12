## Payload
```
{
// required
    data: {  // all optional, but see rules below
      username: string,
      first_name: string,
      last_name: string,
      email: string,
      title: string,
      pronoun: string,
      gender: "male" | "female" | "diverse",
      default_password: string,
      is_active: boolean,
      is_physical_person: boolean,
      default_structure_level: string,
      default_number: string,
      default_vote_weight: Decimal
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
            property: string,  # field name/column title
            type: "boolean" | "number" | "string" | "object"
        }[],
        rows: {
            status: "create" | "update" | "error",  # could be expanded
            error: string[],
            data: {
                property: value,   # in case of type != object
                property: {        # in case of type == object
                    value: boolean | number | string,
                    info: "generated" | null,
                    type: "boolean" | "number" | "string"
                }
            }[],
        }[],
        statistics: {
            [text: string]: number  # currently, possible texts are "Total Number of Items", "Created", "Updated", "Errors"
        }[]
    }[]  
}  
```

## Action
The data will create or update users.

The data, enriched with building some field values and a first new column "state" from row state (`update`, `create`, `error`), is saved in an action worker. The action worker, its id and the preview data (without the new status column) are returned. For generating the preview data it is looked for errors.

### User matching

To decide whether to update an existing user with a row or to create a new one, the data is tried to match to the existing users analogously to the [`search_users` presenter](https://github.com/OpenSlides/OpenSlides/wiki/search_users#logic):
- If `username` is provided, it is only matched by username. All other data is ignored for the matching. If the username does not exist yet, a new user is created.
- If `username` is not provided, all of `first_name`, `last_name` and `email` must be provided instead. A user matches the row if all three fields are equal. If no user is found which matches the data, a new user is created and a username generated.

One of these cases must be true. If fewer fields are given than necessary (e.g. `first_name` is missing), no matching to existing users is done at all. Instead, a new user is created and a username generated. If both `first_name` and `last_name` are missing, the row is invalid since no username can be generated.

### Generated and updated fields

For most fields, the `info` section will be empty. The exceptions are as follows:
- If the `username` was generated (see above), it will get the info `generated`
- If no `default_password` is given, one will be generated analogously to a normal user creation and it will get the info `generated`

## Permission
Organization management level `can_manage_users`