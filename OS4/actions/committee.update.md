## Payload
```
 {
// Required
    id: number;

// Optional
// Group A
    name: string;
    description: HTML;
    template_meeting_id: Id;
    default_meeting_id: Id;
    organization_tag_ids: Id[];

// Group B
    user_ids: Id[];
    manager_ids: Id[];
    forward_to_committee_ids: Id[];
    receive_forwardings_from_committee_ids: Id[];
}
```

## Action
Updates the committee.

The `template_meeting_id` as well as the `default_meeting_id` must refer to a meeting of this committee.
Removing a user from user_ids (= removing him from committee) removes him also from manager_ids. Adding him to manager_ids, add him also to user_ids, because he has to be a member of the committee.

## Permissions
- Group A: The user needs the CML `can_manage` or the OML `can_manage_organization`
- Group B: The user needs the OML `can_manage_organization`
