## Payload
```
{
// Required
    name: string;
    organisation_id: Id;

// Optional
    description: HTML;
    member_ids: Id[];
    manager_ids: Id[];
}
```

## Action
Creates the committee.

## Permissions
The user needs to have the organization management level `can_manage_organisation`.
