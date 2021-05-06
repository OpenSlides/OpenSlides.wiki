## Payload
```
{
// Required
    name: string;
    organisation_id: Id;

// Optional
    description: HTML;
    user_ids: Id[];
    organisation_tag_ids: Id[];
}
```

## Action
Creates the committee.

## Permissions
The user needs to have the organisation management level `can_manage_organisation`.
