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
    user_$_management_level: {`management_level`: string: Ids[] };
    forward_to_committee_ids: Id[];
    receive_forwardings_from_committee_ids: Id[];
}
```

## Action
Updates the committee.

The `template_meeting_id` as well as the `default_meeting_id` must refer to a meeting of this committee.
The `management_level` as replacement can be taken from the replacement_enum of the field user_$_management_level.

## Permissions
- Group A: The user needs the CML `can_manage` or the OML `can_manage_organization`
- Group B: The user needs the OML `can_manage_organization`
