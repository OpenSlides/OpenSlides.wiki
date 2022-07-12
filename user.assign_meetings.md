## Payload
```
{
   // Required
   id: Id;
   meeting_ids: Ids;
   group_name: string;
}
```

## Action
### General idea
Try to find a group with the `group_name` in the meetings (`meeting_ids`) and add the user to this group.
This feature should be used to add a user to many (100-1000?) different groups (and meetings).

### Detailed
Go thru all meetings:

* If it finds the group with the name `group_name` in the meeting, add user to that group, if the user isn't already member of this group.
* If it doesn't find the group with the name `group_name` in the meeting and the user is not in the meeting, add the user to the default group.
* If it doesn't find the group with the name `group_name` in the meeting and the user is already in the meeting, do nothing.

If it doesn't find the `group_name` in at least one meeting, throw an `ActionException`.
Returns dictionary with `"succeeded": [meeting_ids], "standard_group": [meeting_ids], "nothing": [meeting_ids]`.

## Permissions
Analogue to action `user.update` the request user must satisfy at least one of:
- the OML `can_manage_users`
- For each meeting:
  * `user.can_manage` for the meeting, OR
  * The CML `can_manage` for the committee of the meeting

 


 
   