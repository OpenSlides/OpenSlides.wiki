## Payload
```
{
// required
    assignment_id: Id;
    user_id: Id;
// replaced by meeting_user_id: Id; in *feature_remove_template_fields*.
}
```

## Action
Creates an assignment candidate for the assignment. It is forbidden, if the assignment phase is `finished`.

## Permissions
If the `user_id` is equal to the request user id, the user needs `assignment.can_nominate_self`, else the user needs `assignment.can_nominate_other`.

In both cases: If the assignment phase is `voting`, the request user also needs `assignment.can_manage`.
