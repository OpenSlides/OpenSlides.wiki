## Payload

```js
{
  user_ids: Id[];
}
```

## Returns

```js
{
  [user_id: Id]: {
    organization_management_level: OML-String,
    committees: [{ id: Id; name: String; cml: CML-String; }],
    meetings: [{
      id: Id;
      name: String;
      is_active_in_organization_id: Id;
      submitter_ids: Id[];
      candidate_ids: Id[];
      speaker_ids: Id[];
    }]
  }
}
```

## Logic

It iterates over the given `user_ids`. For every id of `user_ids` all objects are searched, that are associated with that id. This means, every committee is checked, if the user (specified by the id) is a manager or member of the committee, and in every meeting, it is checked if the user is listed as a speaker of any `agenda_item` or as a submitter of any `motion` or as a candidate of any `assignment`.
The result is a dictionary, whose keys the `user_ids` are. The values are two arrays: one for the `committees` and one for the `meetings`. If a user is no member of any committee, then the `committees`-array is empty and omitted. The same applies to the `meetings`-array. The 3. value will be the organization_management_level of the user, which is omitted, if there is no.

Every committee is given by its name and id as well as the CML of the user (given by the `user_id`). Every meeting is given by its name, its id and its `is_active_in_organization_id` (to indicate if the meeting is archived).

## Permissions

The common usage of this presenter is the preview on deletion of users. Therefore the permissions are almost identical to that of the action [user.delete](https://github.com/OpenSlides/OpenSlides/wiki/user.delete):

See [[users#Permissions-for-altering-a-user]]. Additionally the OML-Level of the request user must be higher or equal than the requested user's one.
