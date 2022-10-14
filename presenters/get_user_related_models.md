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
    committees?: [{ id: Id; name: String; cml: CML.can_manage; }],
    meetings?: [{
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
The result is a dictionary, whose keys the `user_ids` are. The values are two arrays: one for the `committees` and one for the `meetings`. If a user is no member of any committee, then the `committees`-array is empty and omitted. The same applies to the `meetings`-array. If a user is not associated as candidate or as speaker or as submitter in a meeting, then that meeting will be omitted. If the `meetings`-array is empty, it is omitted as well.

Every committee is given by its name and id as well as the CML of the user (given by the `user_id`). Every meeting is given by its name, its id and its `is_active_in_organization_id` (to indicate if the meeting is archived).

## Permissions

The requesting user needs at least permissions to manage users. This can be `OML.can_manage_users`. If the user has not the permission `OML.can_manage_users`, it is checked for every meeting (they are included), if the user has the permisssion `user.can_manage` in the meeting and for every committee, if the user has the permission `CommitteeManagementLevel.CAN_MANAGE` for every committee.