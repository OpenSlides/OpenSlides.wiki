## Payload
```
{
// Required
    id: Id;

// Optional
    name: string;
    prefix: string;
    motion_ids: Ids[];
}
```

## Action
Updates the category.

The prefix must be unique in the meeting.

## Permissions
The request user needs `motion.can_manage`.
