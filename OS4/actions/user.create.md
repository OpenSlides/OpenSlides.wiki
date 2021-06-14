## Payload
```
{
// Optional
// Group A
    title: string;
    first_name: string;
    last_name: string;
    username: string;
    is_active: boolean;
    is_physical_person: boolean;
    default_password: string;
    can_change_own_password: boolean;
    gender: string;
    email: string;
    default_number: string;
    default_structure_level: string;
    default_vote_weight: decimal(6);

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

// Group D
    committee_ids: Id[];
    committee_$_management_level: string;

// Group E
    organization_management_level: string;
}
```

## Action
Creates a user. 
* The field `organization_management_level` can only be set as high as the request users `organization_management_level` and defaults to `null`.
* If no `default_password` is given a random one is generated. The default password is hashed via the auth service and the hash is saved within `password`. A given `default_password`is also stored as hashed password.
* If `username` is given, it has to be unique qithin all users. If there already exists a useer with the same username, an error must be returned. If the `username` is not given, it has to be generated (see [user.create#generate-a-username] below).

The user can be created in any case. There are three cases to consider:
- The user has at least the OML `can_manage_users`.
- `group_$_ids` is not empty. So there must be at least one group assigned.
- `committee_ids` is not empty.

If none of the above cases apply to a new user, it will be assigned to the default OML (`OML.default`).

The checks above in combination with the permission checks below assert, that the request user is allowed to create the user.

### Generate a username
If no username is given, it is generated from `first_name` and `last_name`. Join all non-empty values from these two fields in the given order. If both fields are empty, raise an error, that one of the fields is required (see [OS3](https://github.com/OpenSlides/OpenSlides/blob/master/server/openslides/users/serializers.py#L90)).

Check, if the generated username is unique. If not do the following in a loop:

Append a number starting at 1 to the username (append with a space). Check if the username is unique. If not increase the number. Do this until a free username is found.

## Permissions
The request user needs the basic permissions, see [[users#Permissions-for-altering-a-user]].

Group A:

No special permissions

Group B:

The request user needs `user.can_manage` in each referenced meeting.

Group C:

The request user must satisfy at least one of:
- the OML `can_manage_users`
- For each meeting:
  * `user.can_manage` for the meeting, OR
  * The CML `can_manage` for the committee of the meeting

Group D:

The request user must satisfy at least one of:
- the OML `can_manage_users`
- the CML `can_manage` for each referenced committee

Group E:

The request user needs the OML `can_manage_users`.
