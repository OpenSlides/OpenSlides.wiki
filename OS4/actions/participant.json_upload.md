## Payload
Because the data fields are all converted from CSV import file, **they are all of type `string`**. 
The types noted below are the internal types after conversion in the backend. See [here](https://github.com/OpenSlides/OpenSlides/wiki/preface_special_imports#internal-types) for the representation of the types.
```js
{
     // required
     meeting_id: Id,
     data: {
          // all optional, but see rules below
          username: string,  // unique username, info: generated (if generated from first_name, last_name or saml_id, if given without first-/last-name), done (used the given username)
          first_name: string,
          last_name: string,
          email: string,
          title: string,
          pronoun: string,
          gender: string, // as defined in organization/genders
          default_password: string,  // info: generated or done
          is_active: boolean,
          is_physical_person: boolean,
          structure_level: string,
          number: string,
          vote_weight: decimal(6),
          comment: string,
          is_present: boolean,
          groups: string[],  // info: 
          saml_id: string,  // unique saml_id, info: new (if the saml_id will be set newly in an existing or new account), warning (if the saml_id exist in an account. the saml_id will not be changed!) and error, if the saml_id would be not unique
     }[],
}
```
## Return value
Same as in [[account.json_upload#return-value]], with the following addition:

- `groups`: object with info "warning" or "done", depending on whether all group names were found or not.

## Action

Basically does the same as [[account.json_upload]] with a few different and
meeting-specific fields, such as groups.

**Important note**: The `groups` from the payload will override all current groups of the user in
the given meeting, meaning that this import can be used to remove users from groups. If no groups
are given, the user will be added to the default group of the meeting.

The field `is_present` is a boolean in the payload. When importing this data, the actual user field
`is_present_in_meeting_ids` will be modified based on its value.

### User matching
Same as in [[account.json_upload#user-matching]]

### Generated and updated fields

Same as in [[account.json_upload#generated-and-updated-fields]], with the following
addition (see also above):

- If one or more group names were not found in the meeting, `groups` will get the info `warning`.

## Backend interna
This action is the first part of the actions for the import of participants (mean: users in a meeting).
It should use the `JsonUploadMixin` and is a single payload action.

The `groups` field includes a list of group names. The group names will be looked up in the meeting.
If a group is found, info will be *done* and id is the id of the group. If no group is found, info will be *warning*.
If no group in groups is found at all, the entry state will be *error* and import shouldn't be possible.

It checks the data and creates an import_preview-collection with modified data (uses: `store_rows_in_the_import_preview`).

And returns (with `create_action_result_element`):
```python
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

## Permission
Permissions are analogue to `user.create` and `user.update`. In case of an update, remove fields
from the payload that don't change the content compared to database to avoid unnecessary
permission errors. Don't forget the special permissions for `default_password` on `user.update`.

