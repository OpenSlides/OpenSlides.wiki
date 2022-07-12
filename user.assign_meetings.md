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

* If it finds the group with the name `group_name` in the meeting, add user to that group.
* If it doesn't find the group in the meeting and the user is not in the meeting, add the user to the default group.
* If it doesn't find the group in the meeting and the user is already in the meeting, do nothing.

If it doesn't the group in at least one meeting, throw an `ActionException`.
Return meeting_ids and what case it was the in result.

## Permissions
TODO
 


 
   