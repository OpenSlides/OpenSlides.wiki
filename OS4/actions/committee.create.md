## Payload
```
{
// Required
    name: string;
    organization_id: Id;

// Optional
    description: HTML;
    committee_$_management_level: {management_level: [user_id]};
    organization_tag_ids: Id[];
    forward_to_committee_ids: Id[];
    receive_forwardings_from_committee_ids: Id[];
}
```

## Action
Creates the committee.

## Permissions
The user needs to have the organization management level `can_manage_organization`.
