## Payload
```
{
// Required
    username: string;

// Optional
// Group A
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
    guest_meeting_ids: Id[];

// Group B
    number_$: string;
    structure_level_$: string;
    vote_weight_$: decimal;
    about_me_$: HTML;
    comment_$: HTML;

    vote_delegated_$_to_id: Id;
    vote_delegations_$_from_ids: Id[];
    is_present_in_meeting_ids: Id[];

// Group C
    group_$_ids: Id[];
}
```

## Action
Creates a user. 
* The `user/meeting_id` must be set to `null`. 
* The field `organisation_management_level` can only be set as high as the request users `organisation_management_level` and defaults to `null`.
* ~~The meetings in `group_$_ids` must all belong to committees given in `committee_as_member_ids` and `committee_as_manager_ids`.~~ Since 19.4.21 not necessary anymore.
* ~~The user can be either member of a committee (`user/committee_as_member_ids`) or manager (`user/committee_as_manager_ids`), `manager` includes `member`.~~ Subject to be unified in 1 field since 19.4.21
* The `username` must be unique within all users (regardless of temporary/non-temporary).
* If no `default_password` is given a random one is generated. The default password is hashed via the auth service and the hash is saved within `password`. A given `default_password`is also stored as hashed password. 

## Permissions
The request user needs the organisation management level can_manage_users to create fields of group A.

Group B and C:

All fields are meeting specific (via template replacements). For each meeting is decided: It is allowed, if the request user has user.can_manage in the meeting.

Group C:

This field is also updatable by committee managers of each meeting.
