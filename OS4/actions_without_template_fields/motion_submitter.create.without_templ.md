## Payload
```
{
// required
    user_id: Id;
    motion_id: Id;
// changed in feature_remove_template_fields
    meeting_user_id: Id;
    motion_id: Id;
    
}
```

## Action
Creates a new submitter. The user and motion must belong to the same meeting. The fields `user_id` and `motion_id` are unique together, so it must be checked, that the user doesn't already exists as a submitter. The `weight` must be set to `max+1` from all submitters of the motion.

(In feature_remove_template_fields: The fields `meeting_user_id` and `motion_id` are unique together.)

## Permissions
The request user needs `can_manage_metadata`.
