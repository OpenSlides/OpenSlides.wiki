## Payload
```
{
// Required
    id: number;

// Optional
    username: string;
    title: string;
    first_name: string;
    last_name: string;
    is_active: boolean;
    is_physical_person: boolean;
    default_password: string;
    gender: string;
    email: string;
    
    number: string;
    structure_level: string;
    vote_weight: decimal;
    about_me: HTML;
    comment: HTML;

    is_present_in_meeting_ids: Id[];
    group_ids: Id[];
    vote_delegated_$_to_id: Id; **Shouldn't there be a special right for delegation of own vote to other person?**
    vote_delegations_$_from_ids: Ids; 
}
```

## Action
If the user is not temporary an error must be raised.

Updates a temporary user for the given meeting. The same notes as for [[user.create_temporary]] are valid here, too.

## Permissions
The request user needs `user.can_manage`.
