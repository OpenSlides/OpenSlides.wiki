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
        groups: string[], // object possible states: WARNING, DONE. This allows add and remove to groups, i.e. a missing group here will remove the user from group
       }[],
}
```
TODO: is_present should be in the payload. Is it a meeting_ids field?

## Action
This action is the first part of the actions for the import of participants (mean: users in a meeting).
It should use the `JsonUploadMixin` and is a single payload action.

The `groups` field includes a list of group names. The group names will be looked up in the meeting.
If a group is found, info will be *done* and id is the id of the group. If no group is found, info will be *warning*.
If no group in groups is found at all, the entry state will be *error* and import shouldn't be possible.
(See committee_managers in the `committee.json_upload`) 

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
Matching username (if given) or [first_name, last_name, email], which must all match. On match done, else create

## Permission
permissions analogue to the user.create and user.update actions. In case of user update, remove fields from payload, that don't change the content compared to database for avoiding unnecessary permission errors. Don't forget the special permissions for default_passwort on user.update.
