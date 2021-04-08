## Payload
```
{
// Required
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
    default_number: string;
    default_structure_level: string;
    default_vote_weight: decimal(6);
    organisation_management_level: string;

    committee_as_member_ids: Id[];
    committee_as_manager_ids: Id[];

    number_$: string;
    structure_level_$: string;
    vote_weight_$: decimal;
    about_me_$: HTML;
    comment_$: HTML;

    is_present_in_meeting_ids: Id[];
    group_$_ids: Id[];
    guest_meeting_ids: Id[];
    vote_delegated_$_to_id: Id;
    vote_delegations_$_from_ids: Id[];
}
```

## Action
Creates a user. The `user/meeting_id` must be set to `null`. The field `organisation_management_level` can only be set as high as the request users `organisation_management_level` and defaults to `null`.

The meetings in `group_$_ids` must all belong to committees given in `committee_as_member_ids` and `committee_as_manager_ids`. The lists `committee_as_member_ids` and `committee_as_manager_ids` must be disjoint.

The `username` must be unique within all users (regardless of temporary/non-temporary).

If no `default_password` is given a random one is generated. The default password is hashed via the auth service and the hash is saved within `password`.

## Permissions
The request user needs the organisation management level `can_manage_users` to create a user.
