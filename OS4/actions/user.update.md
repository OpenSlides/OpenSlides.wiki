## Payload
```
{
// Required
    id: Id;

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

// Group C
    group_$_ids: Id[];

// Group D
    committee_$_management_level: string;

// Group E
    organization_management_level: string;

// Group F
    is_demo_user: boolean;
}
```

## Action
Updates a user.
* The field `organization_management_level` can only be set as high as the request users `organization_management_level`.
* The `username` must be unique within all users.

Note: `is_present_in_meeting_ids` is not available in update, since there is no possibility to partially update this field. This can be done via [[user.set_present]].

## Permissions
If the OML of the request user is lower than the OML of the user to update, the request should fail.

Group A:

See [[users#Permissions-for-altering-a-user]].

Group B:

The request user needs `user.can_manage` in each referenced meeting.

Group C:

The request user must satisfy at least one of:
- the OML `can_manage_users`
- For each meeting:
  * `user.can_manage` for the meeting, OR
  * The CML `can_manage` for the committee of the meeting
- Special: Adding or removing a meeting by assigning a new group/removing a group is only possible with the permission for the new scope. **Proposal:Adding a meeting by assigning a new group is only possible with the permission for the new scope.** or **2.Proposal: We should remove the whole special. Using this condition on adding would prevent inviting a user to an other meeting and using it on removing, that one could remove a user from a meeting, where the actor don't have any rights.**

Group D:

The request user must satisfy at least one of:
- the OML `can_manage_users`
- the CML `can_manage` for each referenced committee

Group E:

The request user needs the OML `can_manage_users`.

Group F:

The request user needs the OML `superadmin`.
