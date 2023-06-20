## Payload:
```
{id: Id;}
```

## Action
Deletes the group. If the group has users or `default_group_for_meeting_id` or `admin_group_for_meeting_id` set, the deletion is not allowed.
The deletion also is not allowed, if there are users in he group.

## Permissions
The user needs `user.can_manage`.
