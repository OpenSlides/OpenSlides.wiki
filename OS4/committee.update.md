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

// Group B
    member_ids: Id[];
    manager_ids: Id[];
    forward_to_committee_ids: Id[];
}
```

## Action
Updates the committee.

## Permissions
The user must be manager of the committee to modify fields in group A. Else, the user needs to have the organization management level `can_manage_organisation` to modify fields in group A and group B.
