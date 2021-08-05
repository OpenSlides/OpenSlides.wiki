## Payload

```js
{
  // Required fields
  meeting_id: Id;
  number: string;
}
```

## Action

This action switches the presence of a user identified by their number. If the user's presence is `True` it will switch to `False` by this action and vice versa. If the presence is `True` afterwards, the `meeting_id` is added to the user's list `is_present_in_meeting_ids` otherwise it is removed from this list.

## Permission

One of the following has to be true:
* The request user has the OML `can_manage_users`
* The request user has the CML `can_manage` in the given meeting's committee
* The request user has `user.can_manage` in the given meeting