## Payload
```
{
// Required
    meeting_id: Id
    username: string;

// Optional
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
    vote_delegated_$_to_id: Id;
    vote_delegations_$_from_ids: Id[];
}
```

## Action
Creates a temporary user for the given meeting. The `user/meeting_id` must be set. Some notes:
- `is_present_in_meeting_ids` can only contain the given `meeting_id`
- `group_ids` will be written to `group_$<meeting_id>_ids`
- if no `group_ids` are given, the `meeting/default_group_id` will be set automatically.
- `vote_delegations_from_ids` will be written into `vote_delegations_$<meeting_id>_from_ids`
- `number`, `structure_level`, `vote_weight`, `about_me` and `comment` will be written in the template fields, not the `default_`-fields.
- `username` must be unique within all users (regardless of temporary/non-temporary).
- if no `default_password` is given a random one is generated. The default password is hashed via the auth service and the hash is saved within `password`. A given `default_password` is also stored as hashed password.

## Permissions
The request user needs `user.can_manage`.
