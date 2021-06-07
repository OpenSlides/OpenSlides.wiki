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
}
```

## Action
Creates the committee.

## Permissions
The user needs to have the organization management level `can_manage_organization`.
