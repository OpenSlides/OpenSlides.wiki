## Payload
```
{
// Required
    id: Id;
}
```

## Action
revert the archiving of meeting by setting the is_active_in_organization_id to the current Organization-Id.
The reverting will only take place, if the `limit_of_meetings` in the organization is greater than the amount of active meetings. 

## Permissions
Reverting the archiving of a meeting is only allowed with OML Superadmin rights
