## Payload
```
{
// Required
    name: string;
    organization_id: Id;

// Optional
    description: HTML;
    user_ids: Id[];
    manager_ids: Id[];
    organization_tag_ids: Id[];
    forward_to_committee_ids: Id[];
    receive_forwardings_from_committee_ids: Id[];
}
```

## Action
Creates the committee. All users in `manager_ids` (can be empty) should gain the CML `can_manage` in the newly created committee and will be automatically inserted in `user_ids`.

## Permissions
The user needs to have the organization management level `can_manage_organization`.
