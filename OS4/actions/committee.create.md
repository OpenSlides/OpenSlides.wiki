## Payload
```
{
// Required
    name: string;
    organization_id: Id;

// Optional
    description: HTML;
    user_ids: Id[];
    organization_tag_ids: Id[];
    template_meeting_id: Id;
    forward_to_committee_ids: Id[];
    receive_forwardings_from_committee_ids: Id[];
}
```

## Action
Creates the committee.

## Permissions
The user needs to have the organization management level `can_manage_organization`.
