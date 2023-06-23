# Draft version

## Payload

```
// required
data: {
        title: string,
        first_name: string,
        last_name: string,
        email: string,
        pronoun: string,
        gender: string,
        username: string,
        default_password: string,
        is_active: boolean,
        is_physical_person: boolean,
        structure_level: string,
        number: string,
        vote_weight: Decimal,
        // optional
        saml_id: string,
      }[],
```

## Action
This action is the first part of the actions for the import of participants (mean: users in a meeting).
It should use the `JsonUploadMixin`.
It checks the data and creates an action_worker with modified data (uses: `store_rows_in_the_action_worker`).

And returns (with `create_action_result_element`):
```
{
     "id": self.new_store_id, // action_worker id
     "headers": self.headers, // headers information
     "rows": self.rows, // modified data
     "statistics": self.statistics,  // some calculated int with description
     "state": self.state, // state
}
```
TODO: Add headers information

TODO: Add statistics information

TODO: Add steps to generate a row entry.

### User matching
Matching username, saml_id, [first_name, last_name, email must all match]. On match warning, else create

TODO: clarify this.

## Permission
permissions analogue to the user.create and user.update actions. In case of user update, remove fields from payload, that don't change the content compared to database for avoiding unnecessary permission errors. Don't forget the special permissions for default_passwort on user.update.

TODO: clarify this. There is no normal way to implement is. The permissions of user create/update are complex. (see `CreateUpdatePermissionsMixin`)