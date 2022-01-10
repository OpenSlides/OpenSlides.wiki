## Payload
```
{ 
    user_ids: [Id];
    meeting_id: Id;
}
```

## Action
1. Deletes all users with given user_ids, whose user_scope is the meeting with the given id. 
2. Otherwise the user will be removed from the given meeting by removing the user from all groups in the meeting. 

## Permissions
The request user needs at least one of:

    the OML can_manage_users
    the CML can_manage in the given meeting's committee
    user.can_manage in the given meeting

For more information see also [[users#Permissions-for-altering-a-user]].
