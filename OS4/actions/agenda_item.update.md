## Payload
```
{
// Required
    id: Id;

// Optional
    item_number: string;
    comment: string;
    closed: boolean;
    type: number;
    duration: number; // in seconds
    weight: number;
    tag_ids: Id[];
}
```

## Action
Updates the agenda item. `tag_ids` must be from the same meeting.

## Permissions
The request user needs `agenda.can_manage`.
