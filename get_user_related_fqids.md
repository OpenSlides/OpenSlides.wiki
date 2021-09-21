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
      submitter_ids: Id[];
      candidate_ids: Id[];
      speaker_ids: Id[];
    }]
  }
}
```

## Logic

It iterates over the given `user_ids`. For every id of `user_ids` all objects are searched, that are associated with that id. This means, every committee is checked, if the user (specified by the id) is a manager of the committee, and in every meeting, it is checked if the user is listed as a speaker of any `agenda_item` or as a submitter of any `motion` or as a candidate of any `assignment`.
The result is a dictionary, whose keys the `user_ids` are. The values are two arrays: one for the `committees` and one for the `meetings`. If a user is no manager of any committee, then the `committees`-array is empty and omitted. The same applies to the `meetings`-array. If a user is not associated as candidate or as speaker or as submitter, then the `meetings`-array is empty and omitted as well.

## Permissions

The requesting user needs at least permissions to manage users (this can be within a meeting: `user.can_manage` or on the orga-layer: `OML.can_manage_users`).