## Payload
```
{
    ids: Id[];
    parent_id: Id | null;
    meeting_id: Id;
}
```

## Action
All agenda items with `ids` should be added as children to `parent_id`. If `parent_id` is null, they are added to the root layer. Attention: With this operation it must be ensured, that no cycles are formed.

## Permissions
The request user needs `agenda.can_manage`.
