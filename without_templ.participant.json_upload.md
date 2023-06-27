# Draft version

## Payload

```
// required
meeting_id: ID, // current meeting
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
        vote_weight: decimal(6),
        groups: string[], // object possible states: WARNING, DONE
       }[],
}
```
TODO: is_present should be in the payload. Is it a meeting_ids field?

## Action
This action is the first part of the actions for the import of participants (mean: users in a meeting).
It should use the `JsonUploadMixin` and is a single payload action.

Das Groups feld soll lookuped, nicht gefunden warning, keine gefunden error=> Import kaputt, alle groups müssen aus dem meeting von meeting_id sein
See committee_managers in committtee.import. 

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
The headers information is derived from the payload. 
The statistics should be:
```
 Row errors: x
 Participants created: x
 Participants updated: x
```

TODO: Add steps to generate a row entry.

### User matching
Matching username,[first_name, last_name, email] must all match. On match done, else create

Entweder username oder die drei. Reihenfolge!

## Permission
permissions analogue to the user.create and user.update actions. In case of user update, remove fields from payload, that don't change the content compared to database for avoiding unnecessary permission errors. Don't forget the special permissions for default_passwort on user.update.
In case of user.update and a set saml_id defaul_password, password and can_change_own_password must be empty/False

The create_update_permission_mixins should be used. I need to discuss this.

TODO: clarify this. There is no normal way to implement is. The permissions of user create/update are complex. (see `CreateUpdatePermissionsMixin`)