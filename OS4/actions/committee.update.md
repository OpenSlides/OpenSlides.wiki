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
    receive_forwardings_from_committee_ids: Id[];

// Group C
    organisation_tag_ids: Id[];
}
```

## Action
Updates the committee.

## Permissions
- Group A: The user must be manager of the committee
- Group B: The user needs the organisation management level `can_manage_organisation`
- Group C: The user must be manager of the committee or the user needs the organisation management level `can_manage_organisation`
